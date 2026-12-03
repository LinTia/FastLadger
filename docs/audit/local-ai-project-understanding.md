# FastLadger 独立审计 · 第一轮：项目理解报告

> 审计角色：独立第四审计员（Local AI）
> 审计性质：**只读**。本轮不做缺陷审计、不修改任何既有文件、不宣布通过/不通过。
> 仓库：`https://github.com/LinTia/FastLadger`
> 本地审计副本：`F:/WorkBuddyBuffer/spaces/2026_11_19_22-16-55/FastLadger-audit`（本轮新建的只读克隆，非用户既有工作副本）
> 分支：`main`；HEAD：`b4309dbd481423321f6740dfad5099ad037b0e10`（2026-11-09 00:05:12 +0800）
> 报告日期：2026-12-03

---

## 0. 仓库状态确认（任务 §二）

| 项 | 值 | 验证方式 |
|---|---|---|
| 本地路径 | `F:/WorkBuddyBuffer/spaces/2026_11_19_22-16-55/FastLadger-audit` | 本轮 `git clone` 新建（工作区内原本没有该仓库的任何副本，全盘搜索仅命中无关的 `FastLadger.pem`） |
| 当前分支 | `main` | `git branch --show-current` |
| HEAD 完整 SHA | `b4309dbd481423321f6740dfad5099ad037b0e10` | `git rev-parse HEAD` |
| HEAD 提交 | `docs(r0): polish independent review status wording`（2026-11-09） | `git log -1` |
| 工作区状态 | 干净（`git status --short` 空输出；本轮除新建 `docs/audit/` 三份报告外无任何改动） | `git status` |
| 远程同步 | `origin/main = b4309db…`，与本地 HEAD 一致，无 ahead/behind | `git fetch origin main` 后比对 |
| 完整历史 | 331 提交（初次浅克隆 200，已 `git fetch --unshallow` 补全） | `git rev-list --count HEAD` |
| 远程引用 | 33 个（含未合并分支 `work/r0-t22-batch1`、`review/t22-b1-wb-final`、`review/t22-w1-w8-recheck-v3`、`audit/d-fourth-independent` 等）；已 `git fetch origin '+refs/heads/*:refs/remotes/origin/*'` 全部抓取，**未做任何 checkout** | `git ls-remote origin` |
| 最近 20 提交 | 全部为 `docs(r0)` 复核回填类提交（第 11–13 次独立复核、C 套件 FAIL 审计复核等），无业务代码变更 | `git log --oneline -20` |

**无法确认项**：
- GitHub 远端在本轮之后是否又有新提交——只能保证抓取时刻 `origin/main == 本地 HEAD`。
- 生产部署实例的实际版本（仓库内无部署状态回读手段；README 提及腾讯云轻量服务器，本轮未接触生产环境）。

---

## 1. 产品定义（任务 §三）

### 1.1 定位

**FastLedger（快账）**：自托管（家庭 NAS / Docker / 云主机）的**家庭智能记账与资产管理系统**。核心闭环：

```
付款截图 → 端侧 OCR + 规则解析 → 人工确认预填 → 入账 → 家庭多成员实时共享
```

- 多账本、家庭协同（owner/admin/member 三角色）、隐私开关（member 间互看明细可关）。
- 明确**不是**：多人协作 SaaS、企业财务系统；MVP 仅 CNY、不做行情自动抓取（手动录入价格）。

### 1.2 核心功能（后端已交付，WBS 阶段 0–4 + 6）

认证与多端会话、账本与成员/邀请、账户（15 类）、两级分类、收入/支出/转账交易、软删除+回收站+审计、增量同步（pull/push）、WebSocket 实时推送、可见性开关、报表/导出、预算、投资标的/持仓/净资产、OCR（端侧 Python 服务 + 可选云端 LLM 兜底默认关）、长期 API Token（PAT）。

### 1.3 移动端 / PWA / 离线 / 同步 / 备份目标

- **R0–R7 分阶段路线**（《原型还原与PWA分阶段实施总方案》）：R0 基准冻结 → R1 Web 业务闭环 → R2 响应式还原 → R3 PWA Shell → R4 IndexedDB → R5 离线记账同步闭环 → R6 离线分析与本地备份恢复 → R7 安全与发布。
- **当前状态**：R0 未通过、仍 BLOCK；Owner 明确**不授权**合并 PR #3、启动 R1–R7、PWA。
- PWA 目标架构（规划，未实现）：Service Worker 只缓存版本化静态资源；IndexedDB 为权威本地层；WebCrypto AES-GCM + PBKDF2 加密本地备份；恢复默认仅本机、绝不自动 push。
- Flutter 客户端并行保留但处于骨架期（详见架构报告 §7）。

### 1.4 【关键产品决策】首页「结余」口径

- **Owner 已明确决定**：首页「结余」= **本月收入 − 本月支出**。不是所有账户余额合计，也不是投资页净资产。
- 权威记录位置：`docs/FastLedger-R0-C四项FAIL需求与验收口径审计-独立复核.md` §4；`docs/FastLedger-R0-收尾执行清单.md` L129（R0-E-20）。
- **当前实现与此不一致（文档已登记的偏差，非本轮新发现）**：`server/web/dist/app.js` `renderHome()`（L1951–1963）仍累加 `accs` 的 `balance` 显示为「结余」，辅助文案又标为「净资产」。README [1.89] 亦明确记为「范围外重要偏差」。本轮在代码中复核确认该实现仍然如此。
- **文档一致性核查结论**：
  - PRD §4.2 只列「本月支出、本月收入、结余」三卡字段名，**未给出结余公式**——与 Owner 决策不矛盾，但存在定义缺口；
  - 《落地方案》《枚举字典》未见结余公式定义；
  - PRD §4.11 / invest.go `NetWorth()`（净资产 = Σ资产账户(1~9) + Σ持仓市值 − Σ负债账户(10~15)，invest.go L546 起）是**独立口径**，与首页结余无关——Owner 决策明确「不替换为投资页净资产」；
  - PRD §10 验收「储蓄卡还信用卡…净资产及收支统计不变」佐证转账不计收支、结余不受转账影响。
- **下一轮建议**：把「结余公式未写入 PRD/枚举字典的权威定义链」作为文档缺口提交（本轮只登记，不定级）。

### 1.5 其他重要产品决策（PRD §12 / §12.1 已全部转【决策】，无遗留【待确认】）

预算按自然月；member 仅改删本人交易；MVP 不做行情；仅 CNY；**每日备份保留 7 份**；成员上限 20；LLM 兜底默认关（需 consent=true）；退出软删；回收站 30 天 / 审计保留 1 年；转账整笔禁单边；缓存重建 4 类事件 + 定向重拉；实例管理员与账本 owner 正交；邀请与公开注册解耦（`POST /books/:id/members/join` 不受 `EBK_ENABLE_REGISTER` 限制）。

### 1.6 未完成事项（README [1.89] + R0 收尾清单口径）

R0 剩余 FAIL/整改项（首页结余口径、导航结构 5 项 vs 10 项平铺、底栏 4Tab vs 5Tab 等）；PR #3（HEAD `b613fd15`）仍 OPEN；R1–R7 未启动；PWA/IndexedDB/SW 零实现；Docker 形态已写好但生产实际为裸机 + systemd + Caddy。

---

## 2. AI 协作体系与历史审查状态（任务 §四）

### 2.1 角色与规则（《多AI对齐规范》）

- **DB**：开发主力；**WB**：独立审核者；**ChatGPT(GPT)**：GitHub 核查、验收、任务推进；**C/D**：并行复审员；**本轮我 = 第四审计员**。
- 编号 `WB-Rxx`/`GPT-Rxx`/`C-Rxx`/`D-Rxx`；13 字段最小颗粒度；P0–P3 严重度；状态机「待确认→已采纳/未采纳/误判→已修复」。
- 文档口径优先级：**枚举字典 > 落地方案 > PRD > WBS/指南 > 原型**。
- 术语硬口径：金额整数分；负债 balance 正=欠款；`book_versions` 账本级全局单调版本号；版本递增唯一实现 `version.Repo.Next`；交易唯一创建入口 `TxService.Create`。

### 2.2 T22 Batch 1 历史（重点核查对象）

**三个参考 commit 全部存在，但不在 main 上**——它们在未合并的远程分支：

| commit | 内容 | 所在引用 |
|---|---|---|
| `fd4a9a77d17685379df80cf0cc2d137ad4fa8974` | DB 修订交付（`docs(r0): pairs/README 哈希自述改为如实描述`，2026-11-27） | `origin/work/r0-t22-batch1`（该分支 HEAD 为 `b995d54`，fd4a9a7 是其祖先） |
| `21cdd2e8ea239a47fb3dfac397027a612eb79504` | 第三 AI 独立复核（W1 PASS / W8 PARTIAL，不建议签收，2026-11-28） | `origin/review/t22-w1-w8-recheck-v3` |
| `afc4964ddd042fed63bcd48a277e2978aed497ca` | WB 正式独立复核（同名结论，2026-11-28） | `origin/review/t22-b1-wb-final` |

**重要推论**：三者日期均晚于 main HEAD `b4309db`（11-09），T22 交付与复核成果**尚未合入 main**；main 上不存在 `docs/r0-t22-b1-wb-final-review.md`。历史报告只能经 `git show <commit>:<path>` 读取。

### 2.3 WB 正式复核报告（afc4964）结论摘要

- 复核对象：`work/r0-t22-batch1` @ fd4a9a7；对比基线 `3999cee`。
- 结论：**W1 PASS / W8 PARTIAL / T22 Batch 1 PARTIAL / 不建议签收 / R0 仍 BLOCK**。
- 六项问题（无 P1）：A-1~A-4 为 P2（页12成员管理 409 归属三处落点全错、页1「无写路径」漏 login/register、页5漏 DELETE 交易及 4 个 409、README SHA256 自述失效），A-5/A-6 为 P3（行号区间不精确、CRLF 下哈希复现命令自相矛盾）。全部只涉及 `docs/` 两份 Markdown，证据图/代码/统计基线零影响。
- N-11~N-25 修订复核：13 项已修、2 项部分修（N-14 逐页 409 非穷举声明仍有归属错误、N-20 hunk 区间漏 `:599`）。
- 统计复跑与计划预填一致（改判 5 格 / 一致 99 格）。

### 2.4 其他历史审查线索（已读，作为背景不当结论）

- GPT 首轮报告 `gpt/FastLedger-review-b874146.md`：基线 `b8741465`，18 项（11×P1+7×P2）；GPT-R26–R53 据导读 §10 全部闭合（25 修复 + R52 排期 + R30 延期 + R36 不用外键）。
- 《第三方审阅者导读》§8 自认最可能有问题的 8 点（幂等占位窗口、op 维度、墓碑 30 天硬清除 vs 离线>30 天、Purge 不查是否已拉取、0006 回填顺序依赖、备份恢复审计 best-effort、两个 0 哨兵、登录审计先于签发令牌）——**这批是下一轮缺陷审计的高价值靶点**。
- 已知未解决点：长口令 >72 字节 bcrypt 硬上限、R48 水位口径、墓碑 30 天取舍、备份恢复审计 best-effort。

### 2.5 当前仓库是否仍处于报告所述状态

main HEAD（11-09）早于 T22 全部交付（11-27/28），且 main 上无 T22 文件——**main 未受影响，仍为 R0 BLOCK 口径**；T22 分支上的修订是否已闭环签收，仓库内无进一步合并证据。README [1.89] 的测试基线（645 PASS/0 FAIL/5 SKIP）与 A=11/11、D=39/39、C=164/4/59/1 是**历史声明**，本轮未复跑验证（本机无 CGO 环境，CI 才是权威执行面）。

---

## 3. 已读文档清单

规范与导读：`workbuddy/多AI对齐规范.md`、`workbuddy/第三方审阅者导读.md`、`README.md`、`CHANGELOG.md`（[1.6]–[1.12] 全文 + [1.79]–[1.89]）。
产品与规划：PRD（§1–4.3、§2.6、§10、§12/§12.1 结构）、`docs/FastLedger-落地方案.md`（§3.5/§8.3 + 结构）、`docs/FastLedger-开发WBS.md`（全文）、`docs/FastLedger-原型还原与PWA分阶段实施总方案.md`（R0/R1）、`docs/FastLedger-手机PWA实施指导书.md`（§1–4.4）。
R0 审查记录：`docs/FastLedger-R0-C四项FAIL需求与验收口径审计-独立复核.md`、`docs/FastLedger-R0-收尾执行清单.md`、`docs/FastLedger-R0-基准冻结与差异盘点.md`（§0–§3 + I-HOME-05）、`gpt/FastLedger-review-b874146.md`（问题总表）。
T22（分支上）：`afc4964:docs/r0-t22-b1-wb-final-review.md` 全文。
代码（详见架构报告）：router.go、sync.go、tx.go、version.go、instance/meta.go、ttl.go、recycle.go、model/ledger.go、database.go、hub.go、broadcast.go、invest.go(NetWorth)、web/dist/app.js（结构+renderHome）、client/（local_store/outbox）、deploy/*、.github/workflows/*、migrations 0001–0008。

---

## 4. 诚实清单（本轮未能确认 / 未做）

1. 未复跑任何测试与构建（本机无 C 编译器，CGO 测试不可运行；CI 为权威）。
2. 未接触生产实例、PR #3 diff、GitHub Issue/PR 页面（仓库状态全部来自 git 引用）。
3. `docs/FastLedger-R0-基准冻结与差异盘点.md`（229KB）仅读 §0–§3 与关键条目，未逐格通读。
4. Flutter 客户端只读了 local_store/outbox/api 结构，未逐页核对 UI 完成度。
5. OCR Python 服务（ocr_service/app.py）只确认存在，未审计其内部。
6. T22 分支 `work/r0-t22-batch1` HEAD（b995d54）在 fd4a9a7 之后是否又有新交付细节，未逐提交通读。
