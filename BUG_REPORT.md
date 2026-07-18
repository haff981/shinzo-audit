# Shinzō 节点客户端代码审计发现

> 审计范围：基于 2026-07-16 changelog 点名的 7 个 PR（Generator #293/#287/#302，Host #319/#314/#316/#317），并对照 `main` 分支源码静态审计。
> 审计方式：拉取 PR diff + 通读相关源码（无 Go 编译器，未实跑 `go test`；结论来自代码逻辑与 diff 比对）。
> 仓库：`shinzonetwork/shinzo-generator-client`、`shinzonetwork/shinzo-host-client`

---

## 🔴 高优先级

### Bug 1 — Host pruning retry：失败批次 re-queue 到队头 + 整批重排 → 永久失败阻塞队列、数据泄漏
- **位置**：`shinzo-host-client/pkg/pruner/pruner.go` `purgeFromDrainResult`；`pkg/pruner/event_queue.go` `Requeue`
- **来源 PR**：#316（Failed pruning jobs are now automatically retried）
- **现象 / 根因**：
  1. `purgeFromDrainResult` 在 `purgeByDocIDs` 返回 error 时调用 `q.Requeue(colName, docIDs)`，把**整批原始 docIDs** 重新插到队列**头部**（`append(entries, q.entries...)`）。
  2. 若 `purgeByDocIDs` 因**永久错误**（如 `GetCollectionByName` 失败、DefraDB 连接问题、PruneHistory 配置异常）持续失败，这批 doc 会无限 re-queue 且永远排在队列最前 → 正常的、可成功 prune 的 doc 永远排在其后无法被 `DrainDocs` 取到 → **datastore 无限增长（资源泄漏）+ 空转**。
  3. `Requeue` 使用 `extractUUID(docID)` 解析，而 `purgeByDocIDs` 使用 `client.NewDocIDFromString(docID)` 解析，**两套解析逻辑不一致**；`Requeue` 对解析失败的 docID 静默 `continue` 丢弃 → 部分 doc 既没被删、也没被重试，永久泄漏且丢失追踪。
  4. `purgeByDocIDs` 在 DefraDB `PurgeByDocIDs` **部分成功但返回 error** 时，已删的 doc 会被整批 re-queue，下一轮对已删 doc 再尝试（可能再次 error），无法收敛。
- **影响**：生产环境一旦出现持续性 purge 错误（磁盘/连接/配置），队列被失败 doc 占满且不断重试，健康数据永不 prune，磁盘最终写满。
- **修复建议**：
  - re-queue 到队列**尾部**而非头部；
  - `Requeue` 与 `purgeByDocIDs` 使用**同一** docID 解析函数；
  - `purgeByDocIDs` 应返回「成功/失败的具体 docID 列表」，re-queue 只重排真正失败的 doc；
  - 对连续失败设最大重试上限并告警/降级，避免无限循环。
- **证据**：`event_queue.go:211-234`（`Requeue` 插队头 + `extractUUID`）、`pruner.go:214-241`（`purgeFromDrainResult` 整批 re-queue）。

---

## 🟠 中优先级

### Bug 2 — Host billing 改为信任请求内的 pool 地址，并删除 pool 一致性 golden test
- **位置**：`shinzo-host-client/pkg/acp/middleware.go`、`pkg/accounting/recorder.go`、`pkg/pool/*`（已删除）
- **来源 PR**：#314（Host Billing now validates against the pool included in each signed request）
- **现象 / 根因**：
  1. 计费池从「host 用 View 地址本地推导并校验与 hub 链上一致」改为「信任请求签名里的 `PoolAddress`」。zero-pool 已被拒绝（好），但**若链上 `shinzo-querysig` 合约不校验 payer↔pool 归属关系，payer 可把任意查询的费用记到任意 pool**（污染/薅羊毛面）。
  2. 删除了原本校验 `pool_id` 与 hub 链上一致的 golden test（`TestPoolID_MatchesHubAndReconstruction` 及 `pkg/pool`），本地不再验证 pool 一致性 → 测试退化。
- **影响**：计费归集可能被滥用；回归时缺少 pool 一致性本地保护。
- **修复建议**：保留/恢复 pool 一致性校验（即使不再本地推导，也可在测试网验证签名 pool 与 view 的绑定）；在合约/文档层明确 payer 必须属于所填 pool。
- **证据**：`middleware.go` 新增 zero-pool 拒绝 + `recorder.go` 改用 `req.Pool`；`pkg/pool/pool.go`、`pkg/pool/bytecode.go`、`pkg/pool/pool_test.go` 整包删除。

### Bug 3 — Generator & Host 状态页硬编码 testnet hub URL，且被打进 mainnet 二进制
- **位置**：`pkg/server/health_status_page.html`（`SHINZOHUB_REST_BASE = 'http://testnet.shinzo.network:1317'`），经 `//go:embed` 嵌入两个客户端的二进制
- **来源 PR**：#302（Generator）、#319（Host）—「Updated status pages to point to the correct hub」
- **现象 / 根因**：状态页（operator dashboard）用**硬编码** `http://testnet.shinzo.network:1317`，无环境切换逻辑。而发布镜像 tag 是 `ethereum-mainnet` → **mainnet 节点状态页永远查 testnet hub**，且用明文 http（非 https）。
- **影响**：mainnet 部署者的状态页显示错误/空数据，运维可观测性失效；明文 http 存在中间人风险。
- **修复建议**：从配置/环境变量读取 hub REST base（按部署环境注入），并改用 https。
- **证据**：`health.go:31`（`//go:embed health_status_page.html`）、`health_status_page.html:369/350`（`const SHINZOHUB_REST_BASE = 'http://testnet.shinzo.network:1317'`）。

---

## 🟡 潜在 / 观察（需进一步确认）

### Bug 4 — Generator 签名资格依赖「本地写入计数」，P2P 预填可能导致 block 不签名
- **位置**：`shinzo-generator-client/pkg/defra/block_handler.go` `createBlockBatched`
- **来源 PR**：#293（Blocks are now signed only after all required block data has been received）
- **现象 / 根因**：是否签名由 `len(allDocIDs) == expectedDocs` 决定。`allDocIDs` 来自本地 `AddManyDocuments` 结果；若某 batch 因 `ErrAlreadyExists`（P2P 已存在）被丢弃，其 doc 不计入 `allDocIDs`，但 `expectedDocs`（基于完整 `receiptMap`）仍数了它们 → `len(allDocIDs) < expectedDocs` → **即使数据完整（DB 里已有，来自 P2P），block 也不签名**。
- **影响**：在 P2P 重度复制场景（generator 先收到自身数据的 P2P 回声）下，会显著降低签名覆盖率，影响 attestation 可用性。这是 fail-safe（不签名优于错签名），但实际触发取决于 P2P 预填频率，generator 作为源头通常先写本地，触发概率可能较低。
- **修复建议**：以「DB 实际存在性 / CID 覆盖」判断完整性，而非「本地写入计数」；或显式区分「P2P 已存在（数据完整）」与「写入失败（数据缺失）」。
- **证据**：`createBlockBatched` 中 `allDocIDs` 构造 + `expectedBlockDocCount` 对比；`createLogBatch`/`createALEBatch` 在 `IsErrAlreadyExists` 时返回 `nil, nil` 不计入。

### Bug 5 — changelog PR #287 编号与内容不符（文档准确性）
- **现象**：changelog 07-16 把「Generator Pruning now skips invalid or incomplete records」关联到 PR #287，但 generator #287 的实际 diff 内容是 CI/workflow、docker-compose 端口、defradb 依赖升级，与 pruning 无关。skip-invalid 特性实际已在 `pkg/pruner/pruner.go:451` 主代码中实现（「a single corrupt doc must not stop the entire process」）。
- **影响**：误导审计/贡献者定位改动；可能是 changelog 标注错误。

### Bug 6 — Generator pruning skip-invalid：corrupt doc 永久不 prune
- **位置**：`shinzo-generator-client/pkg/pruner/pruner.go:451-480`
- **现象**：skip-invalid 实现为「跳过 corrupt doc 继续 prune 其余」，无 host 那样的 re-queue 重试循环（相对安全）。但被跳过的 corrupt doc 会**永久留在 store** 不被 prune，长期可能轻微增长。
- **影响**：轻微，属设计权衡；可作为健壮性改进点（对持续 corrupt 的 doc 加监控/告警）。

---

## 附：审计未覆盖 / 限制
- 无 Go 编译器，未实跑 `go test` / `go build`；上述结论基于静态阅读与 diff 比对，建议作者在本地 `go test ./...` 验证 Bug 1/2 的修复。
- DefraDB `PurgeByDocIDs` 的部分成功语义未查（外部依赖），Bug 1 的第 4 点依赖该语义，建议结合 DefraDB 源码确认。
- `shinzo-querysig` 合约端的 payer↔pool 校验未查（链上），Bug 2 的滥用面依赖合约实现。
