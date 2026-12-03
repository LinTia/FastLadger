# FastLadger 独立审计 · 第一轮：架构地图

> 基于 main HEAD `b4309dbd481423321f6740dfad5099ad037b0e10` 的**实际代码**梳理。
> 每项机制均给出文件/函数定位；找不到的写明「未找到明确实现」，不做常见架构推测。
> 审计性质：只读。本报告不构成缺陷结论。

---

## 1. 技术栈（代码验证）

| 层 | 事实 | 证据 |
|---|---|---|
| 后端 | Go 1.22 + Gin + xorm + SQLite（`mattn/go-sqlite3`，需 CGO）；module 根在 `server/` | `server/go.mod`、`deploy/Dockerfile`（gcc+musl）、`.github/workflows/ci.yml` |
| Web 前端 | **手写原生 HTML/JS/CSS 单页**（app.js 2241 行），Go `//go:embed` 内嵌同源托管；无 npm 构建链、无可独立启动的前端进程 | `server/web/embed.go`、`api/router.go` L105 `NoRoute` SPA 兜底 |
| Flutter 客户端 | Dart 骨架（登录/记账/账户等页面 + api_client），本地存储仅内存实现 | `client/lib/**` |
| OCR | Python FastAPI 侧车（`server/ocr_service/app.py`）+ 可选云端 LLM 兜底（默认关，需 consent=true） | `api/ocr_handler.go`、路由 `/ocr/*` |
| 数据库 | SQLite：WAL + `synchronous=FULL` + `foreign_keys=on` + `busy_timeout=5000` + **`MaxOpenConns=1`（单写者）**；数据目录 0700、db/WAL/SHM 0600；启动自检 PRAGMA | `internal/database/database.go` L51–76、L153–174 |
| Schema | v8：迁移 `0001–0008`（users / books / book_members / book_versions / invites / accounts / categories / transactions / idempotency_records / audit_logs / instruments / instrument_prices / holdings / budgets / token_sessions / auth_tokens / schema_migrations） | `internal/migrate/migrations/*.sql`；CI 指纹守卫禁止修改已发布迁移 |
| 部署 | `deploy/Dockerfile` + `docker-compose.yml`（含 Caddy tls profile）**已写好但非生产实际形态**；生产为裸机/云主机 + systemd + Caddy 反代 | `deploy/*`、`docs/FastLedger-部署交接-腾讯云轻量应用服务器.md` |

## 2. 目录结构与页面模块

```
server/
  cmd/server/main.go        # CLI: serve | db migrate|purge | user * | instance bump
  internal/api/             # Gin handler 层（HTTP + WS 装配、广播适配 broadcast.go）
  internal/service/         # 业务层（auth/book/member/account/category/tx/sync/report/
                            #   budget/invest/ocr/token/session/visibility/recycle/ttl…）
  internal/model/           # xorm 模型（表结构唯一权威 = 迁移文件）
  internal/migrate/         # 迁移执行 + verify
  internal/database/        # 打开连接、PRAGMA、文件权限收紧
  internal/instance/        # instance.meta（restore_epoch）读写与 bump CLI
  internal/version/         # 版本号唯一实现 Repo.Next
  internal/ws/              # Hub / Client / ServeWS
  internal/authzreview/     # 独立复审证据包（红灯即缺陷的用例）
  web/dist/                 # 内嵌前端三件套（index.html / app.js / style.css）
client/                     # Flutter 骨架
deploy/  tools/r0/  gpt/  workbuddy/  docs/  prototype*/
```

Web 页面（app.js 渲染函数，`route()` L2200 统一分发）：login、books、home（首页）、billStream（账单流水）、txDetail、txns（交易总表）、accounts、accountDetail、recycle（回收站）、report、export、budget、invest、settings、members、categories、mine。

## 3. 核心数据模型与财务口径

- **金额**：整数分存储（`Transaction.Amount int64` 恒正），展示 ÷100。
- **交易类型**：1 收入 / 2 支出 / 3 转账；转账双行 `related_id` 互指、按资产/负债账户符号取反、不计入收支。
- **账户**：type 1–9 资产、10–15 负债；负债 balance 正数 = 欠款。
- **净资产**（后端权威口径）：Σ资产账户 + Σ持仓市值 − Σ负债账户，`service/invest.go` `NetWorth()`（L544 附近）。
- **首页「结余」**：Owner 已定口径 = 本月收入 − 本月支出；**当前 `renderHome()`（app.js L1928 起）仍累加 `accs[].balance` 显示为「结余」且辅助文案标「净资产」**——已知偏差 R0-E-20，本轮只记录不审计。
- **软删除**：`transactions.deleted_at` + 回收站 30 天 TTL（`EBK_RECYCLE_TTL_DAYS`）；`audit_logs` append-only 保留 1 年（`EBK_AUDIT_RETENTION_DAYS=365`）。

## 4. 数据流（请求 → 落库 → 广播）

```
HTTP(Gin, api/router.go) → middleware(auth/jwt、ownership guard.go、限流)
  → service 层业务方法（事务边界在此层）
    → xorm → SQLite(WAL, MaxOpenConns=1)
    → 写事务内 version.Repo.Next 原子递增 book_versions + 实体 sync_version
  → 提交后 api/broadcast.go 适配器向 ws.Hub 投递 data_changed / 协调事件
客户端（Web）WS 收 data_changed → 重拉对应 REST 接口刷新。
```

- 认证：JWT HS256（拒 `alg=none`，24h）+ bcrypt；登录失败限流 + 审计；`token_sessions`（迁移0007）支持多端会话查看与单设备撤销（WS 关闭码 4003）。
- 权限：`guard.go` book 归属/成员校验 JOIN 实现；隐私 visibility 条件由 `service/visibility.go` 统一注入所有读路径（有架构守卫用例）。

## 5. 离线与同步架构（本轮最重要）

### 5.1 服务端（main 分支，已实现且经代码验证）

| 机制 | 实现 | 定位 |
|---|---|---|
| 数据版本 | 账本级 `book_versions.version` 全局单调递增 + 实体 `sync_version`；写事务内原子 +1 并回写；**唯一实现 `version.Repo.Next`**（ON CONFLICT DO UPDATE + SELECT 回读） | `internal/version/version.go`、迁移0001 `book_versions` |
| 同步 API | `GET /api/v1/sync/pull?afterVersion=`（增量含墓碑，返回 latestVersion）；`POST /api/v1/sync/push`（离线队列批量上行） | `api/router.go`、`service/sync.go` |
| 幂等 | `idempotency_records` 唯一键 `(book_id, uid, op, client_uuid)`，op ∈ {create, delete, restore}；push 与 HTTP 创建复用同一领域入口 | `service/tx.go`、迁移0005 |
| 单一写入口 | `TxService.Create(ctx, uid, bookID, req) (*CreateResult, error)` 是唯一公开领域入口；HTTP 创建与 sync/push 共用；架构守卫用例 `TestQAS3SingleCreateEntry` | `service/tx.go`、`api/sync_handler`（经 router 装配） |
| 冲突策略 | 服务端权威 + 版本号；冲突返回 409，客户端「覆盖/放弃/另存副本」三选一；**不做 CRDT** | `service/sync.go`、落地方案 §3.5 |
| 恢复检测 | `GET /api/v1/meta`（或 pull 响应）暴露 `restore_epoch`（`data/instance.meta` 文件）；客户端发现变化即全量重建 | `internal/instance/meta.go`、`cmd/server/main.go` `instance bump` |
| 实时协调 | WS `data_changed` + 4 类协调事件（visibility_changed / member_removed / member_role_changed / book_deleted）；`DeliverToUser` 定向投递 | `internal/ws/hub.go`、`api/broadcast.go` |

### 5.2 Web 前端（server/web/dist/app.js）

- **无 Service Worker、无 manifest、无 IndexedDB、无 localStorage 持久层、无离线 outbox**——grep 全部为 0 命中。
- 结论：**Web 端当前完全在线，零离线能力**。PWA/离线是 R3–R6 规划目标（总方案），main 上未开始实现。这是设计现状，不是实现缺失的 bug。

### 5.3 Flutter 客户端（client/lib）

| 机制 | 现状 |
|---|---|
| 本地存储 | `core/local_store.dart`：接口定义 + **InMemoryLocalStore**（进程内 Map，重启即丢）。磁盘持久化：**未找到明确实现** |
| 离线队列 | `queue/outbox.dart`：内存 Outbox，入队/重试逻辑存在；**4xx 直接丢弃**（指导书已标记 PWA 不可照搬）；持久化：**未找到明确实现** |
| 同步触发 | app 启动 / 网络恢复时 flush outbox → `POST /sync/push`；WS 断线重连后 pull。基于 REST 客户端 `core/api_client.dart` |
| 失败重试 | 5xx/网络错误按指数退避重试（内存队列内）；无死信持久化 |

### 5.4 「未找到明确实现」清单（服务端 + Web）

- Web 端本地存储机制：未找到（无任何浏览器持久化代码）
- Web 端离线操作 / 同步队列 / 网络恢复处理 / 失败重试：未找到
- Service Worker、manifest、PWA 安装：未找到
- 服务端推拉并发限流 / 单用户 pull 分页游标以外的节流：未找到明确实现（仅全局中间件）
- `PurgeExpiredTransactions` 与「客户端是否已拉取墓碑」的关联检查：**确认不存在**（导读 §8 自认风险，代码复核一致）

## 6. 备份与恢复架构

| 环节 | 实现 | 定位 |
|---|---|---|
| 每日备份 | `deploy/backup.sh`：sqlite3 `.backup`（在线安全备份）→ 保留 7 份轮转（PRD §12 决策#5）；cron/systemd timer 挂载 | `deploy/backup.sh` L1–80 |
| 备份权限 | 脚本产出文件 chmod 600；实例管理员专属下载路径 | backup.sh、路由 admin 端点 |
| 恢复流程 | 文档化流程：停服 → 替换 db → `server instance bump`（递增 `data/instance.meta` 的 `restore_epoch`）→ 启动；客户端检测 epoch 变化全量重建 | `internal/instance/meta.go`、`cmd/server/main.go`、落地方案 §8.3 |
| 恢复审计 | best-effort（实例级 audit_log，`book_id=0` / `actor_uid=0` 哨兵）| 导读 §8 已知点 |
| 本地备份（PWA 目标） | WebCrypto AES-GCM + PBKDF2 加密导出——**仅规划，未实现** | PWA 指导书 §4 |
| 按账本导出 | `GET /books/:id/export`（CSV），与整库备份是两条独立保护链 | `api/handler_export.go` |

## 7. 测试与部署架构

- **测试基线**：仓库口径 645 PASS / 0 FAIL / 5 SKIP（README 历史数字）；本轮未复跑（本机无 C 编译器，CGO 不可用）。
- 特色守卫用例：`TestQAS3SingleCreateEntry`（单一写入口）、`TestQAS3VisibilityCondWiredIntoAllReadPaths`、`TestQATransactionRoutesContract`（路由契约：禁 PUT / `/transfer` / `/batch`）。
- `internal/authzreview/`：独立复审证据包，红灯即缺陷。
- **CI**：`.github/workflows/ci.yml`（build + test + 迁移指纹守卫 + lint）；`r0-e2e.yml`（R0 截图/页面 E2E）。CI 为权威测试环境。
- **部署**：main 上无 Dockerfile 缺失问题——`deploy/Dockerfile`、`docker-compose.yml`、`Caddyfile` 均存在，但生产实际为裸机 + systemd + Caddy（交接文档）；两种形态并存需在第二轮核实哪条是现行有效链路。

## 8. 与历史报告口径的关系

本架构地图全部以 main HEAD 代码为准。T22 Batch 1 的交付与复核（fd4a9a7 / 21cdd2e / afc4964，2026-11-27/28）**均在未合并分支上**（`work/r0-t22-batch1`、`review/t22-*`），main 不含 `docs/r0-t22-b1-wb-final-review.md`；其结论（W1 PASS / W8 PARTIAL、不建议签收）仅作为背景线索，未采信为当前代码结论。
