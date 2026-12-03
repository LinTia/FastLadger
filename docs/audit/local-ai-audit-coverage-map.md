# FastLadger 独立审计 · 第一轮：审计覆盖地图

> 基于 main HEAD `b4309dbd481423321f6740dfad5099ad037b0e10`。
> 「理解程度」为第一轮结束时的自评：★=只读过名字 / ★★=读过结构与关键函数 / ★★★=逐行读并有证据定位。
> ⚑ = 涉及用户数据写入 / 网络请求 / 离线同步 / 已有测试的重点标记维度。
> 本轮不做缺陷判断；「下一轮重点」仅为排序建议。

## 1. 模块清单

| # | 模块 | 主要文件 | 关键函数/端点 | 上游入口 | 下游依赖 | 数据实体 | ⚑ | 已有测试 | 理解程度 | 下一轮重点方向 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **账目写入（交易创建/转账）** ⚑⚑ | `service/tx.go`(~1100行) | `TxService.Create`、`createTransferInTx`、幂等记录写入 | `POST /books/:id/transactions`、`POST /sync/push`(op=create) | version.Repo.Next、idempotency_records、audit_logs、WS广播 | transactions(转账双行)、idempotency_records | 写入+同步+幂等+转账原子性 | 有（含守卫用例 TestQAS3SingleCreateEntry） | ★★★ | 幂等键占位窗口（导读§8自认风险）、重放/并发竞态、符号取反边界（负债↔资产）、409 各分支 |
| 2 | **账目删除/恢复/回收站** ⚑⚑ | `service/tx.go`(mutate段)、`service/recycle.go`、`service/ttl.go` | `Mutate(delete/restore)`、`ListRecycle`、`PurgeExpiredTransactions` | `DELETE /transactions/:id`、`POST .../restore`、`GET /recycle`、CLI `db purge` | 软删标记、idempotency(op=delete/restore)、audit_logs、book_versions | transactions.deleted_at、audit_logs | 写入+同步墓碑+30天硬清除 | 有 | ★★★ | **墓碑30天硬清除 vs 离线>30天客户端**；Purge 不检查是否已被拉取（已确认代码无此检查）；转账禁单边恢复 |
| 3 | **同步引擎（服务端）** ⚑⚑ | `service/sync.go`、`internal/version/version.go` | `Pull(afterVersion)`、`Push(batch)`、`Repo.Next` | `GET /sync/pull`、`POST /sync/push` | book_versions、全部业务表、幂等表 | book_versions、sync_version 各实体 | 离线同步核心 | 有 | ★★★ | pull 分页与版本水位一致性、push 批量内部分失败语义、restore_epoch 传播时机 |
| 4 | **备份与恢复** ⚑⚑ | `deploy/backup.sh`、`internal/instance/meta.go`、`cmd/server/main.go`(instance bump) | `.backup` 快照、7份轮转、`meta.Bump()` | cron/systemd timer、运维 CLI | SQLite 文件、instance.meta、审计(0哨兵) | db 文件、instance.meta | 恢复语义+审计best-effort | 脚本无单测 | ★★ | backup.sh 错误处理/磁盘满、恢复演练是否真实执行过、epoch 未 bump 的后果链 |
| 5 | **认证与会话** ⚑ | `service/auth.go`、`service/session.go`、`api/middleware` | 登录/注册/JWT签发、token_sessions、限流 | `POST /auth/login|register|logout`、`GET /auth/sessions` | users、token_sessions、auth_tokens、audit_logs | users、token_sessions | 登录审计时序（导读自认点） | 有 | ★★ | bcrypt 72字节截断、注册开关竞态、会话撤销与 WS 4003 联动 |
| 6 | **权限与隐私（visibility）** ⚑ | `service/visibility.go`、`api/guard.go` | 统一读路径条件注入、成员角色校验 | 所有 book 下读端点 | books/book_members | book_members | 撤权竞态（generation） | 有（守卫用例） | ★★ | 读路径遗漏扫描（守卫用例覆盖面）、guard JOIN 后错误码归属（T22 A-1 曾指错过） |
| 7 | **成员与账本管理** ⚑ | `service/book.go`、`service/member.go` | 邀请/加入/改角色/移除 | `POST/PUT/DELETE /books/:id/members*` | book_members、invites、WS协调事件 | books、book_members、invites | 成员上限20、并发冲突409 | 有 | ★★ | ErrConcurrentConflict/ErrBookFull 归属（历史复核重点）、member_removed 三段顺序 |
| 8 | **财务计算（报表/净资产/预算）** ⚑ | `service/report.go`、`service/invest.go`、`service/budget.go` | `NetWorth()`(invest.go L544附近)、月度聚合 | `GET /reports/*`、`/invest/net-worth`、`/budgets` | accounts、transactions、holdings、instrument_prices | 只读聚合 | 口径正确性（整数分、负债符号） | 有 | ★★ | 转账不计收支的SQL条件、持仓市值为0/陈旧价、首页结余偏差(R0-E-20)属前端 |
| 9 | **Web 前端 SPA** ⚑ | `web/dist/app.js`(2241行)、index.html、style.css | `route()` L2200、`renderHome()` L1928、各 render* | 浏览器；全部 REST/WS 调用汇聚点 | 后端 API | 无本地持久化 | 零离线（现状）；写路径含 login/register | 无前端单测（仅 R0 E2E 截图） | ★★ | 已知的结余口径偏差、错误码展示、路由契约与后端一致性 |
| 10 | **WebSocket Hub** ⚑ | `ws/hub.go`、`api/broadcast.go` | Register/Unregister/BroadcastToBook/DeliverToUser | `GET /ws`（同端口升级） | JWT、权限 generation | 无（内存态） | 锁序 Hub.mu→Client.mu | 有(竞态用例) | ★★ | 慢客户端背压、断线期间事件丢失由 pull 兜底的闭环验证 |
| 11 | **OCR 侧车** | `ocr_service/app.py`、`api/ocr_handler.go` | 截图解析、LLM 兜底(默认关) | `POST /ocr/*` | Python 进程、可选 LLM API | 无落库（结果走创建入口） | 网络请求 | 少量 | ★ | 输入校验/SSRF/文件大小限制；本轮仅确认存在 |
| 12 | **迁移与数据库底座** | `internal/migrate/*`、`database/database.go` | migrate/verify、PRAGMA 自检、权限收紧 | CLI `db migrate`、启动时 | schema_migrations | 全部表 | CI 指纹守卫 | 有 | ★★ | 0006 回填顺序依赖（导读自认点）、v8→v9 演进兼容 |
| 13 | **审计日志** ⚑ | `service/audit.go`（经各 service 调用） | Append(append-only)、retention purge | 领域写路径内嵌 | audit_logs | audit_logs | 写入不可绕过性 | 部分 | ★★ | 是否存在绕过 audit 的写路径（结合 #1/#2 扫描） |
| 14 | **Flutter 客户端** | `client/lib/**` | InMemoryLocalStore、内存 Outbox、api_client | App 生命周期 | REST/WS | 内存态 | 离线能力=骨架 | 极少 | ★★ | 低优先级（README：并行保留、非当前交付主线）；4xx丢弃逻辑若复用需重审 |
| 15 | **部署与运维** | `deploy/*`、`.github/workflows/*`、`tools/r0/*` | backup.sh、compose、CI 流水线 | GitHub push / 生产 systemd | — | — | 双形态并存（Docker vs 裸机） | CI 本身 | ★★ | 现行生产链路确认、备份 cron 实际安装状态（仓库外，无法验证） |

## 2. 风险热点排序（基于文档自认 + 代码观察，非缺陷结论）

1. **墓碑 TTL vs 离线窗口**（#2/#3）：30 天硬清除 + Purge 不检查拉取状态——多份文档自认，代码复核确认无防护。离线超 30 天的客户端如何收敛是未解设计问题。
2. **幂等记录占位窗口**（#1）：唯一键在事务内插入与提交的可见性窗口；导读 §8 自认第一风险点。
3. **备份→恢复→epoch 传播链无自动化测试**（#4）：全链路只有文档流程 + 人工演练要求，脚本无错误注入测试。
4. **首页结余口径偏差**（#9/#8）：Owner 决策 vs `renderHome()` 实现不一致，已在 R0-E-20/[1.89] 登记；属"已登记待修"而非新发现。
5. **审计 best-effort 点**（#4/#13）：备份恢复类审计用 0 哨兵、可能丢失；登录审计置于签发令牌之前的时序问题。
6. **双部署形态漂移**（#15）：Docker 链路存在但生产是裸机，配置漂移风险无法从仓库内验证。

## 3. 覆盖度声明

- 已通读结构并定位关键函数：#1–#10、#12、#14；仅确认存在：#11、#15 的仓库外部分。
- 未审计（本轮范围外）：任何模块的缺陷结论、性能、依赖漏洞扫描、PR #3 diff、生产环境。
- 无法从仓库验证：生产 cron/备份实际执行、恢复演练记录、GitHub PR/Issue 页面状态。
