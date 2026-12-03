# FastLadger 独立第四审计员 · 第一轮结论说明

> 审计角色：独立第四审计员（Local AI）
> 轮次性质：**第一轮 = 项目理解与架构梳理**，只读、不做缺陷审计、不宣布整体通过/不通过
> 仓库：`https://github.com/LinTia/FastLadger`
> 审计基线：分支 `main`，HEAD **`b4309dbd481423321f6740dfad5099ad037b0e10`**（2026-11-09 00:05:12 +0800）
> 本文档所在分支：`audit/local-ai-round1-conclusions`（基于上述 HEAD 新建，**不合并主分支**）
> 日期：2026-12-03

---

## 一、结论要点

### 1. 仓库状态结论
- 审计副本为本次克隆的独立目录，基线与 `origin/main` 完全同步（331 提交完整历史），工作区在交付前干净。
- 最近约 20 个提交全部为 `docs(r0)` 复核回填类提交，无业务代码变更——main 处于「R0 复核持续进行、BLOCK 未解除」状态。

### 2. 项目理解结论
FastLadger 定位准确、文档体系异常完整（PRD/落地方案/WBS/R0 盘点/PWA 总方案/多AI对齐规范 + 编号化审查记录），文档口径优先级明确（枚举字典 > 落地方案 > PRD > WBS > 原型）。产品核心闭环为「付款截图 → 端侧 OCR + 规则解析 → 人工确认预填 → 入账 → 家庭实时共享」，自托管单二进制交付。

### 3. 架构结论
- **后端阶段 0–4（认证/账本/交易CRUD/同步/回收站审计）在代码层面确实存在且结构清晰**：单一写入口 `TxService.Create`、版本号唯一实现 `version.Repo.Next`、幂等契约 `(book_id, uid, op, client_uuid)`、软删除+30天TTL+append-only 审计，均有代码与守卫测试佐证。
- **「有 API ≠ 功能完成」在本仓库得到验证**：Web 前端（内嵌 SPA）**完全零离线能力**——无 Service Worker、无 manifest、无 IndexedDB、无 outbox（grep 全部 0 命中）；Flutter 客户端本地存储仅 InMemory 实现。R3–R6（PWA/离线）在 main 上尚未开始实现，属规划目标而非实现缺失。
- **同步与备份机制是「服务端已实现、客户端未消费」的半程状态**：pull/push/restore_epoch 齐备，但唯一消费者是 Flutter 骨架；备份→恢复→epoch 传播全链无自动化测试。

### 4. 产品口径结论（结余）
Owner 已定口径「首页结余 = 本月收入 − 本月支出」在 R0 复核文档与收尾清单中有权威记录，但 **PRD §4.2 只列字段名未给公式**；`renderHome()`（app.js L1928 起）仍累加账户余额并误标「净资产」——该偏差已被登记为 R0-E-20 且在 CHANGELOG [1.89] 自述，属「已登记待修」而非新发现。

### 5. 历史审查状态结论
- T22 Batch 1 的交付与两份复核报告（`fd4a9a7`、`21cdd2e`、`afc4964`）**全部位于未合并远程分支**（`work/r0-t22-batch1`、`review/t22-w1-w8-recheck-v3`、`review/t22-b1-wb-final`），commit 日期（11-27/28）晚于 main HEAD（11-09）。**main 上不存在 `docs/r0-t22-b1-wb-final-review.md`**。
- WB 正式复核结论（W1 PASS / W8 PARTIAL / 不建议签收 / R0 BLOCK）只约束该分支上下文，本轮仅作为背景线索记录，未采信为当前代码结论。

### 6. 风险热点排序（供第二轮，非缺陷定论）
1. **幂等记录占位窗口**：唯一键插入与事务提交的可见性竞态（多份文档自认的第一风险点）。
2. **墓碑 TTL vs 离线窗口**：30 天硬清除 + `PurgeExpiredTransactions` 不检查客户端是否已拉取（代码复核确认无防护）；离线超 30 天的客户端收敛路径是未解设计问题。
3. **备份→恢复→epoch 传播链零自动化测试**：仅文档流程 + 人工演练要求。
4. **权限/隐私读路径遗漏与错误码归属**：`guard.go` JOIN 后的错误码映射曾被 T22 A-1 指错，守卫用例覆盖面待扫描。
5. **财务计算边界**：转账不计收支的 SQL 条件、负债符号取反、陈旧持仓价。
6. **双部署形态漂移**：Docker 链路存在但生产为裸机+systemd+Caddy，配置漂移无法从仓库内验证。

## 二、关键依据

| 结论 | 证据定位 |
|---|---|
| 基线 SHA 与同步状态 | `git rev-parse HEAD` = `b4309db…`；`git fetch origin main` 后 `## main...origin/main` 无偏移 |
| Web 零离线 | `server/web/dist/app.js` grep `serviceWorker\|indexedDB\|localStorage\|outbox\|manifest` 全 0 命中 |
| 单一写入口/幂等契约 | `server/internal/service/tx.go`（`Create`、`createTransferInTx`）、迁移0005 `idempotency_records` 唯一键；守卫用例 `TestQAS3SingleCreateEntry` |
| 版本号唯一实现 | `server/internal/version/version.go`（`Repo.Next`：ON CONFLICT DO UPDATE + SELECT 回读） |
| 同步 API | `service/sync.go`、路由 `GET /sync/pull?afterVersion=`、`POST /sync/push` |
| restore_epoch | `internal/instance/meta.go`、CLI `instance bump`；落地方案 §8.3 |
| 备份脚本 | `deploy/backup.sh`（sqlite `.backup`、7 份轮转、chmod 600） |
| 净资产公式 | `service/invest.go` `NetWorth()` L544 附近 |
| 结余口径偏差 | `app.js` L1928 `renderHome()`；R0-C 四项 FAIL 独立复核 §4；收尾清单 R0-E-20；CHANGELOG [1.89] |
| T22 commit 分支归属 | `git ls-remote origin` + `git fetch '+refs/heads/*:refs/remotes/origin/*'` 后 `git cat-file -t` 三 commit 均可验证；`git log main --grep=t22` 无命中 |
| Purge 无拉取检查 | `service/ttl.go` `PurgeExpiredTransactions` 实现中无任何 pull/水位关联（与导读 §8 自认一致） |

详细版依据见同目录三份报告：
- `docs/audit/local-ai-project-understanding.md`（仓库状态、文档阅读记录、产品理解、历史审查状态）
- `docs/audit/local-ai-architecture-map.md`（技术栈/模块/数据流/离线同步/备份恢复/测试部署，含「未找到明确实现」清单）
- `docs/audit/local-ai-audit-coverage-map.md`（15 模块审计地图 + 风险热点排序 + 覆盖度声明）

## 三、相关限制（诚实清单）

1. **本轮不是缺陷审计**：所有「风险热点」是第二轮审计的优先级建议，不构成缺陷定论；本文档不宣布项目整体通过或不通过。
2. **测试未复跑**：本机无 C 编译器（CGO/SQLite 不可构建），仓库口径 645 PASS/0 FAIL/5 SKIP 仅为文档记录，未经本轮验证；CI 为权威。
3. **未接触外部系统**：生产实例版本、备份 cron 实际执行状态、恢复演练记录、PR #3 diff、GitHub Issue/PR 页面均未核查（仓库内无回读手段）。
4. **阅读覆盖度非全量**：R0 基准冻结盘点（229KB）读 §0–§3 与关键条目；CHANGELOG 按要求读完 [1.6]–[1.12]、近期条目为抽样；Flutter 逐页 UI 完成度、OCR Python 内部未审计。
5. **时间快照限制**：仓库状态为抓取时刻（2026-12-03）的 `origin/main`；此后远端新提交不在本文档范围内。T22 分支 `work/r0-t22-batch1` HEAD（b995d54）在 fd4a9a7 之后的提交未逐通读。
6. **历史报告只作线索**：WB/GPT/第三AI 的结论均未被本轮独立复现；本文档引用的历史判断已注明原始出处，供其他 AI 审核者可回溯验证。

---

*本分支仅新增 `docs/audit/` 下四个 Markdown 文件，未改动任何既有文件、未触碰业务代码；不合并主分支。*
