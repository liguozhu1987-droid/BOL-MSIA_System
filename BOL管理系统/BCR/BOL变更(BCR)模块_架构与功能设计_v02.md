# BOL 变更（BCR）模块 — 需求总结、现状评估与架构设计（v02 评审稿）

| 项目 | 内容 |
|---|---|
| 文档版本 | v02.1（评审稿，在 v02 基础上回写业务方最终确认口径） |
| 编制日期 | 2026-11-30 |
| 范围 | 将现“高 BOL 跟踪”模块改造为“BOL 变更（BCR）”模块 |
| 需求依据 | `BCR/项目立项报告-中国区BOL变更管理_BCR.pdf` / `.docx`、`BCR/BCR(BOL+Change+Request)+Process.png`、`BCR/BCM Tracking List v01 20251015.xlsx`、`BCR/中国区BCR系统结项汇总报告_20251029_v01.pptx`、业务方提供的 BCR 登记页截图（Create New BCR）及本轮文字澄清 |

## 版本变更记录

| 版本 | 变更内容 |
|---|---|
| v01 | 首版：需求提炼、现状评估、架构与功能设计 |
| v02 | ① 按登记页截图补齐字段与必填规则，新增 Program Code / Line Name 多选、QWS BOL 手工录入、Before BOL 公式计算；② Change Type 改为 ECR / PCR 多选，ECR No 支持多个（逗号分隔）；③ 附件按类别建模（MSD / ECR 截图 / 付费证据 / 审批记录 / 其他）；④ 审批角色合并：CMC BOL 负责人 = CMC AME；⑤ 工厂编码统一使用 CJ，弃用 CC；⑥ 编号按前缀永久递增、不按年度重置、999 之后暂不扩展；⑦ Before BOL 采用用户录入实际 CT/HC 计算；⑧ 非 ECR 的 BOL Tracking 纳入 BCR 登记与审批，改善执行仍走改善跟踪；⑨ FineReport 历史数据暂不导入 |
| v02.1 | 回写业务方最终口径：① BOL 增加时必须进入 BOL Tracking 进行跟踪管理（强制联动，不再是可选项）；② MSD 仅在 Impact BOL = BOL 增加 时必填；③ 多 Program/多 Line 时 BOL 为单据级汇总，且仅允许 BOL 一致（相同或几乎相同）的项目合并提交，增加一致性校验；④ 资料提交阶段保留“按版本一键回填”（可手工覆盖）；⑤ `operating_time_added` 单位统一为 min/件；⑥ 用户群参照 `CN_AME.dbo.CN_AME_SSO_User`（经 `CN_AME_SSO_UserMap` 映射到本地 `Employee`），审批人从本地员工主数据选取 |
| v02.2 | 新增审批人公司化配置与用户工作台：① 审批人配置按公司（Plant）分配，每个公司每个审批角色可配置多名员工，由管理员从 SSO 同步的本地员工中选择；② 申请人在提交时从本公司已配置审批人中选择具体审批人（未选择则按公司审批池全量路由，任一审批人可处理）；③ 新增系统级“用户工作台”，登录后可查看待我审批、待我提交资料、我的申请、已办任务等；④ 新增轻量 `apps/workbench` 聚合层，v1 仅聚合 BCR，接口预留多模块扩展 |

---

## 0. 评审摘要

**核心结论：现有“高 BOL 跟踪”只具备“问题 → 改善 → 验证 → 关闭”的改善闭环骨架，缺少 BCR 的登记编号、审批流、变更前后 BOL 快照、MSD 与证明材料、BOL 版本关联、BOL 增加报送六项能力，不能简单改名，需新增独立 BCR 领域模型与审批工作流。**

本轮已确认的关键决策：

| # | 决策 |
|---|---|
| D1 | CMC BOL 负责人与 CMC AME 为同一角色，审批链简化为：ME 经理 → CMC（AME）→ 资料提交 → CMC（AME）终审 |
| D2 | 编号按 `E/N + C/I + 工厂` 前缀永久递增，不按年度重置；999 溢出后暂不增加扩展规则（达到上限即阻断新单并提示管理员） |
| D3 | 工厂编码统一使用 `CJ`（长春），彻底弃用 `CC` |
| D4 | Before BOL 由用户录入实际 CT(s) 与 Head Count，按固定公式计算；不强制从 BOL 系统抓取 |
| D5 | 非 ECR 的 BOL Tracking 也纳入 BCR 登记与审批（N 开头），改善动作继续由改善跟踪模块闭环 |
| D6 | FineReport 版 BCR 历史数据暂不导入 |
| D7 | BOL 增加（Impact BOL = BOL 增加）的 BCR，必须进入 BOL Tracking 进行跟踪管理，终审通过时强制生成/关联改善跟踪记录 |
| D8 | MSD 仅在 Impact BOL = BOL 增加 时必填 |
| D9 | 多 Program / 多 Line 允许合并提交，但 BOL 数值仍为单据级汇总，且仅允许 BOL 一致（相同或几乎相同）的项目合并；服务端提交前做一致性校验 |
| D10 | 资料提交阶段保留“按 BOL 版本一键回填”，回填值允许手工覆盖 |
| D11 | `operating_time_added` 单位统一为 min/件；年化新增工时 = `operating_time_added × annual_volume / 60` |
| D12 | 用户群参照 `CN_AME.dbo.CN_AME_SSO_User` / `CN_AME_SSO_UserMap`，经 OIDC/SSO 映射到本地 `CN_IE_BOL_Employee`；BCR 申请人、审批人均从本地员工主数据选取 |
| D13 | 审批人配置按公司（Plant）分配：每个公司、每个审批角色（ME 经理 / CMC AME）可配置多名员工，任一在岗审批人可处理；管理员在配置页从员工主数据选择 |
| D14 | 申请人在提交时从本公司已配置的审批人中选择具体审批人；未选择时按公司审批池全量路由（任一可审） |
| D15 | 系统新增“用户工作台”：登录后可查看待我审批、待我提交资料、我的申请、已办任务、快捷新建 BCR；工作台为系统级入口，v1 聚合 BCR，接口预留多模块扩展 |

**开工前置条件（已完成，2026-11-30）：** 已从 HEAD 基线恢复 `backend/bol_platform/settings.py`、`backend/apps/users`（含 `models.py`、`auth_views.py`、`auth_urls.py`、`oidc.py`、`oidc_views.py`、`scheduler.py`、`sync_sso_status.py` 及迁移/测试）、`frontend/src/api/index.js`、`frontend/src/router/index.js`、`frontend/src/composables/useAuth.js`、`frontend/src/views/OidcCallback.vue`。验证结果：`manage.py check` 通过（0 issues），`npm run build` 通过。SSO 用户链路为 `CN_AME_SSO_User` + `CN_AME_SSO_UserMap`（`system_code='bol'`）→ OIDC 登录 → 本地 `Employee`；`sync_sso_status` 每小时把中央表停用状态回写本地并清除令牌。

---

## 1. 需求总结

### 1.1 业务背景与目标

中国区各公司 BOL 因 ECR 或过程变更等原因经常出现增加，但增加未及时得到中国区 BOL 管理负责人确认，增加是否合理未经过有效评估，导致预算时人工成本偏高。目标是实现中国区 BOL 变更细节管理，对变更进行充分评估（尤其 BOL 增加项），建立“原因 — 评估 — Action”关联档案，所有决策留痕、可追溯、可复盘，避免 BOL 随意增加导致人工成本上涨。

### 1.2 纳入管理的两类事项

| 事项 | 纳入范围 | 管理重点 | 单据形态 |
|---|---|---|---|
| ECR Tracking | 所有因工程变更（ECR、过程变更 PCR 等）对 BOL 造成影响的事项 | 充分分析外部变更对 BOL 的影响，恰当安排以降低影响 | BCR 登记 + 审批（Change Type 含 ECR 时编号首字符 E） |
| BOL Tracking | 新项目量产未达到 QWS 要求、BOL 超出 QWS 的事项 | 制定改进计划，逐步达成目标 | BCR 登记 + 审批（编号首字符 N，触发源 = BOL Tracking）；改善 Action 继续在改善跟踪模块闭环 |

> 本轮决策 D5 / D7：两类事项都进入 BCR 作登记与审批，BCR 只回答“变更是否合理、BOL 是否增加、是否批准”；凡是 BOL 增加（Impact BOL = BOL 增加）的 BCR，必须进入 BOL Tracking 跟踪管理，改善执行仍由改善跟踪模块负责，二者通过 `linked_tracking_id` 强制关联。

### 1.3 端到端业务流程（依据流程图）

```
创建 BCR（登记页）
  ├─ 触发源：ECR / PCR（可多选）→ 编号首字符 E / N
  ├─ 成本承担方：Customer / Internal → 编号第 2 位 C / I
  ├─ 变更类型：design / quality / VAVE / manufacturing / others（多选）
  ├─ 变更背景说明（何时、何地、何种变化、为何变化）
  ├─ 操作变化说明（Operating Changes）
  ├─ 操作分析（额外动作、是否有更妥当操作方式、能否在非瓶颈工位完成）
  ├─ BOL 影响判定：BOL 不变 / BOL 增加
  │    ├─ BOL 不变 → 分析并录入新增制造工时（Operating Time Added）
  │    └─ BOL 增加 → 上传 MSD（+ 其他证明材料）
  │                   → 在 BOL 审批系统完成 BOL 更新并按整线分析
  │                   → 录入 BOL 版本号（BOL Version Nr）
  │                   → 系统抓取/回填变更后数值并自动计算差值
  └─ 两级审批 + 资料提交 + 终审（见 1.4）
BOL 报送：BOL 增加数据报送触发源联系人
BCR 完结：完结信息在 BCR 系统留档
```

### 1.4 审批流程（决策 D1：CMC BOL 负责人 = CMC AME）

```
申请人提交 BCR
   ↓ 邮件
ME 经理审批 ──驳回──→ 申请人（修改后重提，或结束本次申请）
   ↓ 通过，邮件
CMC（BOL 负责人 / AME）审批 ──驳回──→ 同上
   ↓ 通过，邮件（附 BOL 审批系统链接 + BCR 资料提交链接）
申请人提交变更后资料
   ├─ BOL 不变：填写 Operating Time Added
   └─ BOL 增加：先在 BOL 审批系统完成更新并批准，再回 BCR 填写变更后 CT / HC / BOL / 增加量 / BOL 版本号
   ↓ 邮件
CMC（BOL 负责人 / AME）终审 ──驳回──→ 申请人（修改后重提，或结束）
   ↓ 通过
流程结束，BCR 归档；BOL 增加项向触发源报送
```

补充规则：

- 所有审批经邮件链接进入；驳回必须填写驳回原因。
- 所有人可查看 BCR 基本信息；仅提交人可取消本次申请（软取消并留痕）。
- 审批节点以“●”标记已完成，最后一个已完成为当前待审节点。

### 1.5 登记页字段规格（依据 Create New BCR 截图）

**A. 基本信息（Basic Information）**

| 字段 | 必填 | 来源 / 规则 |
|---|---|---|
| BCR Code | 系统生成 | 7 位编码，按 §1.6 规则自动生成，只读展示 |
| Plant | 是 | 工厂缩写下拉：CJ / BJ / SH / CQ / GZ / WH（决策 D3，统一 CJ） |
| Program Code | 是 | 可手工输入，也可从 `cbco_records` 选择；**支持多选**。仅允许 BOL 一致（相同或几乎相同）的项目合并提交（决策 D9） |
| Program Name | 是 | 从 `cbco_records` 按 Program Code 自动代入（多选时按序合并展示）；代码为手工录入且库中无匹配时允许手工填写 |
| Line Name | 否 | 来源 `[CMC].[dbo].[production_lines]` 的 `Code` 字段；**支持多选**，按 Plant 过滤 |
| QWS BOL (mins) | 是 | 手工录入（数值，分钟/件） |

**B. Before Changes（变更前）**

| 字段 | 必填 | 来源 / 规则 |
|---|---|---|
| CT (s) | 是 | 手工录入（秒） |
| Head Count | 是 | 手工录入 |
| BOL (min) | 系统计算 | `CT × HC × (1 + 1/15) / 0.85 / 60`（OEE 固定 0.85），只读 |

**C. Change Information（变更信息）**

| 字段 | 必填 | 来源 / 规则 |
|---|---|---|
| Change Type | 是 | 二值多选：**ECR**、**PCR** |
| ECR No | 条件必填 | 选中 ECR 时必填；支持多个，用英文逗号 `,` 分隔 |
| Paid By | 是 | Internal / Customer（决定编号第 2 位 I / C） |
| Caused Type | 是 | 多选：design / quality / VAVE / manufacturing / others |
| Operating Changes | 是 | 文本：变化对产线或工位操作上的变更 |
| Description | 是 | 文本：变更背景描述（何时发生何种变化、为何变化） |
| Change Date | 是 | 日期选择 |
| Operating Analysis | 是 | 文本：基于操作变化说明额外动作、是否有妥当操作方式、能否在非瓶颈工位完成 |
| Impact BOL | 是 | 二选一：**BOL 不变** / **BOL 增加** |
| MSD Upload | 条件必填 | Impact BOL = BOL 增加 时必填（见 §1.7） |

**D. 附件（上传）**

登记页仅展示 MSD 上传框，但系统需支持多类别证明材料，见 §1.7。

### 1.6 编号规则（决策 D2、D3）

- 7 位编码：`[E|N][C|I][工厂2位][001~999]`。
  - 第 1 位：Change Type 含 ECR → `E`；仅 PCR / BOL Tracking → `N`；
  - 第 2 位：Paid By = Customer → `C`；Internal → `I`；
  - 第 3–4 位：工厂码 `CJ / BJ / SH / CQ / GZ / WH`（长春统一为 CJ，不使用 CC）；
  - 第 5–7 位：同前缀递增序号 001–999。
- 示例：`EICJ001` = CJ 工厂、有 ECR、内部买单的第 1 个 BCR；`NCBJ012` = BJ 工厂、无 ECR（PCR）、客户买单的第 12 个 BCR。
- 按前缀永久递增，**不按年度重置**。
- 999 之后暂不扩展：达到上限时创建接口返回明确错误并提示联系管理员（不在本期引入位数扩展规则）。
- 编号在创建时生成；生成后触发源、Paid By、Plant 锁定不可改（改动会破坏编码含义）；取消的单据不回收号码。
- 并发安全：数据库行锁 + 唯一索引兜底（见 §3.5）。

### 1.7 附件与证明材料

| 类别 | 代码 | 必填条件 | 说明 |
|---|---|---|---|
| MSD 分析文档 | `MSD` | Impact BOL = BOL 增加 时必填（已确认 D8） | 文件名规范：`<ProgramCode>_<YYYYMMDD>_MSD.xlsx`（如 `T5546_20251020_MSD.xlsx`），系统校验命名格式 |
| ECR 截图 | `ECR_SCREENSHOT` | 否 | 证明变更来源 |
| 客户付费证据 | `PAYMENT_EVIDENCE` | 否 | Paid By = Customer 时建议上传（不强制，见 §7 待确认） |
| 审批通过记录 | `APPROVAL_RECORD` | 否 | BOL 系统审批通过凭证（资料提交阶段） |
| 其他说明材料 | `OTHER` | 否 | 补充证明 |

- 同一 BCR 每类可上传多个文件，重传按版本号保留历史。
- 上传阶段：创建/驳回重提阶段可传 MSD 与证明材料；资料提交阶段可传审批记录与补充材料。
- 文件白名单：`.pdf / .doc / .docx / .xls / .xlsx / .png / .jpg / .jpeg`；单文件 ≤ 50 MB；每单 ≤ 20 个文件。
- 下载需登录鉴权，不直接暴露静态目录。

### 1.8 计算规则（决策 D4）

- 变更前 BOL：`before_bol = CT × HC × (1 + 1/15) / 0.85 / 60`，CT 秒、结果分钟，OEE 固定 0.85。
- 变更后 BOL（资料提交阶段）：同公式由 `after_ct` / `after_hc` 计算；资料提交时提供“按 BOL 版本抓取”按钮，从 HRDB 已批准版本回填 CT/HC（可手工覆盖）。
- BOL 增加量：
  - ECR / PCR 单据：`increased_bol = after_bol − before_bol`；
  - BOL Tracking 单据：`gap_vs_qws = before_bol − qws_bol`（表示当前实际超出 QWS 的幅度）。
- 与 QWS 的差距 `gap_vs_qws = before_bol − qws_bol` 对所有单据始终计算并展示。
- 年化成本影响：`cost_impact = increased_bol（或 gap_vs_qws）× 年产量 × 工时单价 / 60`，正值为成本上升。
- 新增制造工时（Operating Time Added）：单位统一为 **min/件**（决策 D11），仅 Impact BOL = BOL 不变 时录入；年化新增工时 = `operating_time_added × annual_volume / 60`。
- 年产量来自 `cbco_records.volume` 自动回填；工时单价取配置或手工录入。
- 所有计算字段只读，服务端计算，前端仅预览。

### 1.9 其余功能要求（立项报告 2.1–2.4）

- 自动编号（§1.6）；工厂集合（§1.5A）；与 BOL 审批系统关联并填写 BOL Version Nr；中国区 AME（= CMC BOL 负责人）在系统内批准/驳回、驳回必填原因；邮件通知；BOL 增加报送触发源；BCR 完结记录留档。

### 1.10 审批人配置与用户工作台（本轮新增）

**审批人配置（决策 D13 / D14）**

- 配置维度：公司（Plant）+ 审批角色（ME 经理 / CMC AME）。每个公司、每个角色可配置 1..n 名审批人。
- 人员来源：本地 `Employee`（由 `CN_AME_SSO_User` / `UserMap` 同步），配置页由 ADMIN 从在职员工中选择。
- 路由规则：BCR 按自身 Plant 归属确定审批池；ME 阶段路由到本公司 ME 经理池，CMC/终审阶段路由到本公司 CMC AME 池。
- 申请人选择：提交时从本公司已配置审批人中选择具体审批人；未选择则按公司审批池全量路由，任一审批人可处理（先处理者生效，状态机防重复）。
- 同一员工可同时配置到多家公司；员工停用后不可被新选择，已配置的在审批时再次校验状态，失败则退回“审批人未配置/已停用”提示。
- 仅 ADMIN 可维护配置；配置变更写操作日志。

**用户工作台（决策 D15）**

- 定位：系统级个人工作台，登录后默认进入（可在配置中关闭默认跳转），门户首页与右上角用户菜单均可进入 `/workbench`。
- 内容：
  - 待我审批：当前用户为审批人且处于待审阶段的 BCR（按公司、审批阶段分组）；
  - 待我提交资料：当前用户为申请人、CMC 已通过且等待资料提交的 BCR；
  - 我的申请：草稿 / 驳回待修改 / 审批中 / 已完成；
  - 我已办：本人处理过的审批记录（含通过、驳回、资料提交、终审）；
  - KPI：待办数、超期未处理数、本月已办、我的 BCR 总数；
  - 快捷操作：新建 BCR、查看全部 BCR。
- 任务行点击直接进入 `/bcr/{id}` 并定位到可操作区域。
- 扩展性：后端按“任务适配器”聚合，v1 仅接入 BCR；后续可接入改善跟踪、报告审批等模块而不改工作台主体。

---

## 2. 当前系统现状评估

### 2.1 系统架构（现状）

- 后端 Django 4.2 + DRF + SQL Server；双库路由 `BolDbRouter`：`default`（CMC 读写）与 `hrdb`（HRDB 只读），跨库不 JOIN、Python 层合并。
- 前端 Vue 3 + Element Plus + ECharts + Vite，history 路由，Token 认证。
- 部署：开发态 Vite 5173 + Django 8000；生产态 waitress 单端口托管 SPA；支持 PyInstaller 单 exe。
- 认证权限：自实现 `Employee` + `AuthToken`，角色 `ADMIN / IE / MGR / ENGINEER / VIEWER / GUEST`。
- 邮件：`django.core.mail` SMTP 已配置，报告模块已有附件邮件实现。
- 定时任务：APScheduler（每周二 12:00 改善报告）。

### 2.2 “高 BOL 跟踪”模块现状

| 维度 | 现状 |
|---|---|
| 主表 `HighBolTracking` | 项目/工艺/产线、问题类型、当前/目标 BOL、BOL 差值、年产量、工时单价、年化成本差异、优先级、变更类型（ECR/过程变更）、费用承担方、变更原因、根本原因、改善措施/计划/类型、负责人、目标日期、状态、进度、流转时间、验证/关闭审计 |
| 日志 `ImprovementLog` | CREATE/ASSIGN/START/PROGRESS/ACHIEVE/VERIFY/CLOSE/REOPEN 八类节点 |
| 状态机 | `OPEN → IN_PROGRESS → ACHIEVED → VERIFIED → CLOSED`，可 `REOPENED`；状态仅通过 action 流转 |
| API | CRUD + `assign / start / achieve / verify / close / reopen / add-log / timeline / search-programs` |
| 计算 | `bol_gap = current − target`；`cost_gap = bol_gap × 年产量 × 工时单价 / 60` |
| 项目主数据 | `search-programs` 从 CMC `cbco_records` 检索回填项目名称、客户、工厂、年产量 |
| 列表/表单 UI | 筛选 + 三张 KPI 图；分组表单、项目编号自动补全、状态流转/时间线/日志弹窗 |
| 缺失 | 无编号序列、无审批人、无审批日志、无附件、无 BOL 版本关联、无多选字段、无生产线路主数据、无导出、无对象级权限，DELETE 开放给任意登录用户 |

### 2.3 可复用能力

| 能力 | 现状 | 对 BCR 的价值 |
|---|---|---|
| HRDB `BolOverView` | `program_code / process / line_nr / version / qws_bol / ct / hc / bol / bol_overall / submit_date / final_approve_status` | BOL 版本选择、资料提交阶段回填 After 数值 |
| `cbco_records` | 项目编号、名称、客户、SOP/EOP、年产量 | 项目自动补全、年产量 |
| 计算工具 | `calc_bol(ct, hc, oee)`、`calc_bol_gap`、`calc_labor_cost_gap` | BOL 与成本计算（OEE 传 0.85 即满足登记页公式） |
| 邮件 | SMTP 配置 + 附件邮件 + `FRONTEND_BASE_URL` | 审批通知、报送 |
| 权限 | `Employee` / `AuthToken` / `HasRole` | 新增 BCR 审批权限类与审批人配置 |
| 改善闭环 | `HighBolTracking` + `ImprovementLog` + `timeline` | BOL 增加的 Action 跟进 |
| 前端组件 | `PageHeader`、`ChartCard`、`echartsTheme`、格式化工具 | 列表、看板、时间线 |
| 状态机范式 | 状态 + action 端点 + 日志表 | BCR 审批流沿用 |

### 2.4 需求与现状差距（v02 更新）

| BCR 需求 | 现状 | 差距 |
|---|---|---|
| 7 位编号（CJ 码、永久递增） | 无 | 新增 `BcrSequence` + 行锁 |
| Plant / Program Code（多选）/ Line Name（多选） | 单项目单线、手工或检索 | 主单改为列表字段；新增 `production_lines` 只读模型 |
| Program Name 自动代入 | 单选回填 | 多条代码→名称映射 |
| QWS BOL 手工录入 | 无此字段 | 新增 |
| Before CT/HC 手工 + BOL 公式 | 仅 current/target | 新增 before_ct/hc/bol 与公式服务 |
| Change Type = ECR / PCR 多选 | 单选 ECR / 过程变更 | 改多选、枚举改为 PCR |
| ECR No 多值逗号分隔、条件必填 | 无 | 新增字段 + 校验 |
| Caused Type 多选 | 单选 change_reason | 改多选 |
| Impact BOL 二值 | issue_type 不等价 | 新增 `impact_bol` |
| MSD + 多类证明材料、命名规范 | 无上传能力、无 MEDIA 配置 | 新增附件模型、存储、校验、鉴权下载 |
| 审批流（ME → CMC → 资料 → CMC 终审） | 仅改善状态机 | 新增审批状态机 + 审批日志 + 审批人配置 |
| 邮件通知与深链 | 基础设施有 | 新增通知服务与模板 |
| BOL 版本回填与增加量计算 | 无 | 新增 after 快照、版本回填按钮、计算服务 |
| BOL 增加报送触发源 | 无 | 新增报送服务（邮件 + Excel） |
| BOL Tracking 纳入 BCR | 仅改善跟踪 | 新增 N 类 BCR 登记路径 + 关联改善记录 |
| 审批角色（AME = CMC BOL 负责人） | 角色无审批含义 | 新增 `BcrApproverConfig`（按公司配置 ME 与 CMC，每个角色可多名） |
| 取消取代硬删除 | DELETE 开放 | 软取消 + 审计 |
| 历史数据 | `HighBolTracking` 存量 | 不迁移（D6），保留只读入口 |
| 工程基线 | 关键文件被删除 | P0 阻断项，先恢复 |

---

## 3. 架构设计

### 3.1 模块边界

```
┌──────────────────────────────────────────────────────────────────────┐
│ BOL 变更（BCR）模块                                                  │
│  BcrRequest（登记主单）                                              │
│    ├─ 基本信息：BCR Code / Plant / Program Code(s) / Line Name(s)   │
│    │            / Program Name(s) / QWS BOL                          │
│    ├─ Before：CT / HC / BOL（公式计算）                             │
│    ├─ 变更信息：Change Type(多) / ECR No(多) / Paid By / Caused     │
│    │            Type(多) / Operating Changes / Description /        │
│    │            Change Date / Operating Analysis / Impact BOL        │
│    ├─ After：CT / HC / BOL / 增加量 / BOL Version Nr / 工时增加     │
│    ├─ 审批工作流：ME 经理 → CMC（AME）→ 资料提交 → CMC（AME）终审  │
│    ├─ 附件：MSD / ECR 截图 / 付费证据 / 审批记录 / 其他             │
│    └─ 完结：状态、审批日志、时间线、报送                             │
│  联动：BOL 增加 → 生成/关联改善跟踪（HighBolTracking）              │
└──────────────────────────────────────────────────────────────────────┘
     │ 读 HRDB（只读）                     │ 读 CMC                │ 读写 CMC
     ▼                                     ▼                      ▼
  BolOverView（版本/QWS/CT/HC/BOL）  cbco_records、production_lines  BcrRequest / BcrApprovalLog
                                                                   BcrAttachment / BcrSequence
                                                                   BcrApproverConfig / BcrEmailLog
                                                                   HighBolTracking（关联）
```

边界原则：

- BCR 不写 HRDB、不替代 BOL 审批系统；BOL 更新仍在原系统完成，BCR 只引用版本并回填快照。
- 项目与产线主数据不重复建设：项目取 `cbco_records`，产线取 `production_lines`。
- 改善执行仍由 `HighBolTracking` 负责；BCR 只做登记、评估与审批。

### 3.2 分层

| 层 | 组件 | 职责 |
|---|---|---|
| 表现层 | `WorkbenchView.vue`、`BcrView.vue`、`BcrCreateView.vue`、`BcrDetailView.vue`、`BcrSettingsView.vue` | 个人工作台、列表/看板、登记页、详情审批、审批人配置 |
| API 层 | `apps/bcr/views.py`、`serializers.py`、`urls.py`；`apps/workbench/views.py`、`urls.py` | REST 端点、状态守卫、对象级权限；工作台聚合查询 |
| 服务层 | `apps/bcr/services/`：`code_service`、`workflow_service`、`bol_service`、`attachment_service`、`notify_service`、`report_service`；`apps/workbench/services/`：`task_registry`、`bcr_adapter` | 编号、审批流转、BOL 计算与回填、附件校验、邮件、导出；用户任务聚合 |
| 模型层 | `apps/bcr/models.py` | 主单、审批日志、附件、编号序列、审批人配置、邮件日志、产线只读模型（工作台不建表） |
| 集成层 | `dynamic_bol`（HRDB）、`budget_bol.CbcoRecord`（CMC）、`tracking.HighBolTracking`、`users.Employee` | 只读/联动 |
| 基础设施 | `bol_platform`（路由/认证/权限/分页/异常/邮件/Media） | 复用与少量扩展 |

### 3.3 领域模型

```
BcrRequest (1) ──< BcrApprovalLog (n)
     │
     ├──< BcrAttachment (n)          按类别多文件
     ├── 0..1 HighBolTracking         仅 BOL 增加/BOL Tracking
     └── 0..n BcrEmailLog

BcrSequence                          prefix（4 位）→ last_seq
BcrApproverConfig                    plant + role_type → employee
ProductionLine (managed=False)       CMC.production_lines（只读）
Employee / CbcoRecord / BolOverView  只读引用
```

#### 3.3.1 `BcrRequest` 字段

| 分组 | 字段 | 类型 / 规则 |
|---|---|---|
| 标识 | `bcr_code` | Char(7)，唯一，创建时生成，只读 |
| | `plant` | Char(2)：CJ/BJ/SH/CQ/GZ/WH |
| | `program_codes` | JSON 列表（字符串数组），至少 1 个 |
| | `program_names` | JSON 列表，与 codes 按序对应；手工代码可手填名称 |
| | `line_names` | JSON 列表，`production_lines.Code`，可空 |
| | `customer` | 由 `cbco_records` 回填（首个项目），可空 |
| Before | `qws_bol` | Decimal(10,4)，手工 |
| | `before_ct` / `before_hc` | Decimal，手工 |
| | `before_bol` | Decimal(10,4)，公式计算，只读 |
| | `gap_vs_qws` | Decimal(10,4)，`before_bol − qws_bol`，只读 |
| 变更信息 | `change_types` | JSON 列表：`ECR` / `PCR`，至少 1 个 |
| | `ecr_nos` | Char(200)，英文逗号分隔；含 ECR 时必填 |
| | `paid_by` | `CUSTOMER` / `INTERNAL` |
| | `caused_types` | JSON 列表：DESIGN/QUALITY/VAVE/MANUFACTURING/OTHERS |
| | `operating_changes` | Text，必填 |
| | `description` | Text，必填 |
| | `change_date` | Date，必填 |
| | `operating_analysis` | Text，必填 |
| | `impact_bol` | `NO_CHANGE`（BOL 不变）/ `INCREASE`（BOL 增加） |
| | `trigger_contact_email` | EmailField，触发源联系人（用于报送），可空 |
| After | `after_ct` / `after_hc` | Decimal，资料提交阶段录入或版本回填 |
| | `after_bol` | Decimal(10,4)，公式计算 |
| | `bol_version_nr` | Char(10)，BOL 系统版本号 |
| | `increased_bol` | Decimal(10,4)：ECR/PCR = `after_bol − before_bol`；BOL Tracking = `gap_vs_qws` |
| | `operating_time_added` | Decimal，BOL 不变时新增制造工时，单位 **min/件**（决策 D11） |
| | `after_captured_at` | 时间戳 |
| 成本 | `annual_volume` | Decimal，`cbco_records.volume` 回填 |
| | `labor_rate` | Decimal，配置/手工 |
| | `cost_impact` | Decimal(14,2)，公式计算 |
| 闭环 | `action_plan` / `owner_username` / `owner_name` / `target_date` | 改善 Action（BOL 增加或 BOL Tracking 时填写） |
| | `linked_tracking_id` | Int，关联 `HighBolTracking.id`，可空 |
| 状态 | `status` | DRAFT / SUBMITTED / ME_APPROVED / CMC_APPROVED / MATERIALS_SUBMITTED / COMPLETED / REJECTED / CANCELLED |
| | `last_reject_stage` | 驳回所在阶段（ME / CMC / FINAL） |
| 审批路由 | `me_approver_username` / `me_approver_name` | 提交时从本公司 ME 审批池选择，可空（空 = 全池路由，任一可审） |
| | `cmc_approver_username` / `cmc_approver_name` | 提交时从本公司 CMC 审批池选择，可空（空 = 全池路由） |
| 审计 | `created_by_username` / `created_by_name` / `created_at` / `submitted_at` / `closed_at` / `updated_at` / `remark` | 申请人快照 |

> 表名：`CN_IE_BOL_BcrRequest`（沿用现有 `CN_IE_BOL_` 前缀），CMC 库、Django 管理建表。

#### 3.3.2 `BcrApprovalLog` 审批日志

字段：`bcr`、`stage`（SUBMIT / ME / CMC / MATERIALS / FINAL / CANCEL / RESUBMIT）、`decision`（SUBMIT/APPROVE/REJECT/SUBMIT_MATERIALS/RESUBMIT/CANCEL）、`actor_username` / `actor_name` / `actor_role`、`comment`（驳回必填）、`from_status` / `to_status`、`acted_at`。只追加，不修改、不删除；时间线直接读该表。

#### 3.3.3 `BcrAttachment`

字段：`bcr`、`category`（MSD / ECR_SCREENSHOT / PAYMENT_EVIDENCE / APPROVAL_RECORD / OTHER）、`file`（FileField）、`original_name`、`size`、`content_type`、`revision_no`、`upload_stage`（CREATE / REJECT_RETRY / MATERIALS）、`uploaded_by_username` / `uploaded_by_name` / `uploaded_at`。

#### 3.3.4 `BcrSequence`

字段：`prefix` Char(4) 唯一、`last_seq` Int、`updated_at`。

#### 3.3.5 `BcrApproverConfig`

字段：`plant` Char(2)（必填，公司/工厂码 CJ/BJ/SH/CQ/GZ/WH）、`role_type`（ME_MANAGER / CMC_BOL_OWNER）、`employee` FK `users.Employee`、`is_active`、`created_by_username` / `created_at` / `updated_at`。

- 唯一约束：`(plant, role_type, employee)`；同一公司同一角色可配置多名审批人（1..n），任一在岗审批人可处理该阶段。
- CMC_BOL_OWNER 即 CMC AME（D1），但按公司分别配置；若同一人负责多公司，则为其建立多条公司记录。
- 配置人员必须 `Employee.status='ACTIVE'`；停用员工在审批动作时再次校验，失败则提示“审批人已停用，请联系管理员重新配置”。
- 仅 ADMIN 可维护；每次变更写操作日志（后续可复用 `BcrApprovalLog` 或独立配置日志表）。

#### 3.3.6 `BcrEmailLog`

字段：`bcr`、`stage`、`recipients`、`subject`、`status`（SENT/FAILED）、`error`、`sent_at`。

#### 3.3.7 `ProductionLine`（CMC 只读）

`managed=False`，`db_table='production_lines'`，`app_label='bcr'`（走 default 库）。字段按实际表结构确认（至少 `Code`；预期含名称、所属工厂/公司、状态）。仅用于 Line Name 下拉，不写。

### 3.4 状态机与审批动作

```
DRAFT ──submit──> SUBMITTED ──me-approve──> ME_APPROVED ──cmc-approve──> CMC_APPROVED
                     │                          │                          │
              me-reject                    cmc-reject              materials（资料提交）
                     ▼                          ▼                          ▼
                 REJECTED <────────────────────┘                  MATERIALS_SUBMITTED
                     │                                                     │
              resubmit（按 last_reject_stage 回到对应阶段）          final-approve
                     │                                                     ▼
                     └── cancel ──> CANCELLED                       COMPLETED（归档）

任意未完结状态 ──cancel（仅提交人/ADMIN）──> CANCELLED（软取消，留痕）
```

| 动作 | 前置状态 | 目标状态 | 操作角色 |
|---|---|---|---|
| `submit` | DRAFT / REJECTED | SUBMITTED（或按驳回阶段回到 ME/CMC） | 申请人 |
| `me-approve` | SUBMITTED | ME_APPROVED | 该 Plant 的 ME_MANAGER |
| `me-reject` | SUBMITTED | REJECTED | 该 Plant 的 ME_MANAGER |
| `cmc-approve` | ME_APPROVED | CMC_APPROVED | CMC_BOL_OWNER |
| `cmc-reject` | ME_APPROVED | REJECTED | CMC_BOL_OWNER |
| `submit-materials` | CMC_APPROVED / REJECTED(last=FINAL) | MATERIALS_SUBMITTED | 申请人 |
| `final-approve` | MATERIALS_SUBMITTED | COMPLETED | CMC_BOL_OWNER |
| `final-reject` | MATERIALS_SUBMITTED | REJECTED | CMC_BOL_OWNER |
| `cancel` | 非 COMPLETED | CANCELLED | 提交人 / ADMIN |

规则：

- **审批资格（D13 / D14）**：审批人必须同时满足 ① 属于 `BcrApproverConfig` 中 `(plant = BCR.plant, role_type = 当前阶段)` 的在岗员工；② 若 BCR 在提交时指定了该阶段审批人，则指定人必须与当前用户一致；未指定则池内任一在岗审批人均可处理。
- **先处理者生效**：同一阶段配置多名审批人时，任一通过/驳回即完成该阶段状态迁移，其余人的待办自动失效（工作台按状态实时过滤）。
- **提交前校验审批池**：提交时校验 ME 与 CMC 两个阶段在该公司均存在至少 1 名在岗审批人，否则阻断并提示管理员配置；申请人指定的审批人必须属于对应池。
- **终审通过（`final-approve`）为组合事务**：`COMPLETED` 状态写入 + `BOL 增加` 时强制创建/关联 `HighBolTracking`（决策 D7）+ 报送记录；跟踪创建失败则终审失败并回滚，不允许出现“已批准但未进入 BOL Tracking”的单据。
- 驳回必填 `comment`；驳回后单据仅提交人可编辑，改动字段不改变 BCR Code（Plant/Paid By/Change Type 含 ECR 相关编码位在提交后锁定，确保编号语义不变）。
- COMPLETED 后所有业务字段只读；如业务需修正，由 ADMIN 走“重开”：COMPLETED → DRAFT，保留全部历史日志（可后续版本增加）。
- 状态字段只能由服务端动作变更；PATCH 中 status、审计字段、计算字段一律只读。
- 审批通知收件人：指定审批人优先；未指定则发送至该公司该阶段整个审批池。

### 3.5 编号服务

```
prefix = ('E' if 'ECR' in change_types else 'N') + ('C' if paid_by=='CUSTOMER' else 'I') + plant
事务内：SELECT ... FOR UPDATE BcrSequence WHERE prefix=%s
       last_seq += 1；若 > 999 → 抛错“该前缀编号已用尽，请联系管理员”，不返回新号
       生成 bcr_code = prefix + f'{last_seq:03d}'
       bcr_code 唯一索引兜底
```

- 创建即占用号码；取消/删除不回收。
- 前端提供 `next-code` 预览（只读、不占用）。
- 提交后 Plant / Paid By / Change Type 中的 ECR 与否锁定，禁止修改（避免编码与实际不符）。

### 3.6 BOL 计算与回填服务

- `calc_bcr_bol(ct, hc) = calc_bol(ct, hc, oee=0.85)`（复用 `bol_platform/bol_calc.py`）。
- Before：由录入 CT/HC 计算；QWS BOL 手工。
- After：资料提交阶段由 `after_ct` / `after_hc` 计算；提供“按版本回填”：
  - 入参：program_code + line_nr + version；
  - 查询 HRDB `BolOverView`（`final_approve_status='Approved'`、版本精确匹配）或 `BolOverView_byProcess`，按项目编码归一化（`normalize_project_code`）与产线匹配；
  - 命中唯一记录 → 回填 CT/HC/版本；命中 0 或多条 → 返回候选列表让申请人自行选择，不静默兜底。
- `increased_bol` 与 `cost_impact` 由服务端计算并存储，前端只读。
- 多 Program / 多 Line 合并提交（决策 D9）：提交前按每个 `(program_code, line_nr)` 查询 HRDB 最新 Approved BOL，要求各组合 BOL 一致（默认容差 0.01 min，可配置）；不一致则阻断提交并返回具体差异，提示拆分单据。BOL 数值仍为单据级汇总（单组 Before/After），不按行拆分。

### 3.7 附件与存储

- 新增 `MEDIA_ROOT` / `MEDIA_URL`；生产（PyInstaller）放在 exe 同级可写目录，与 `settings_prod.py` 外部路径策略一致；启动时检查可写性。
- 路径：`media/bcr/{yyyy}/{bcr_code}/{category}/{uuid8}_{sanitized_name}`。
- 校验：扩展名白名单、50 MB 上限、每单 20 个上限；MSD 校验文件名 `<ProgramCode>_<YYYYMMDD>_MSD.xlsx`（ProgramCode 取主单任一代码；日期为 8 位数字）。
- 下载：`GET /api/bcr/attachments/{id}/download/`，登录 + 对象权限校验后 `FileResponse`，不挂静态目录。
- 备份：纳入 CMC 库与 media 目录统一备份；单 exe 部署时在文档说明备份路径。

### 3.8 邮件与报送

| 事件 | 收件人 | 内容 |
|---|---|---|
| 提交 | 该 Plant 的 ME_MANAGER | BCR 摘要、Program、Change Type、Impact BOL、审批链接 |
| ME 通过 | CMC_BOL_OWNER | 摘要、MSD/证明材料链接、审批链接 |
| 驳回（任一阶段） | 申请人 | 驳回阶段、原因、修改链接 |
| CMC 通过 | 申请人 | BOL 审批系统链接 + BCR 资料提交链接；BOL 增加时提示先完成 BOL 更新 |
| 资料提交 | CMC_BOL_OWNER | Before/After 对比、increased BOL、附件 |
| 终审通过 | 申请人、触发源联系人、CMC | 完结摘要；BOL 增加时附报送 Excel |
| 取消 | 相关方 | 取消说明 |

- 复用 SMTP 与 `DEFAULT_FROM_EMAIL`；正文内联 CSS（Outlook 兼容）。
- 深链：`FRONTEND_BASE_URL + /login?redirect=/bcr/{id}`，不携带 Token。
- 失败写 `BcrEmailLog` 不阻断状态流转，管理员可重发。
- BOL 报送：COMPLETED 且 `increased_bol > 0`（或 BOL Tracking 单据 `gap_vs_qws > 0`）→ 向 `trigger_contact_email` 发送摘要 + Excel；未填写联系人时记 FAILED 并在详情页提示补录后重发。

### 3.9 权限模型

| 角色（按人） | 列表 | 创建 | 编辑 | 审批 | 配置/导出 |
|---|---|---|---|---|---|
| 申请人（任意在职员工，GUEST 除外） | 全部只读 + 本人可编辑 | 是 | 仅本人 DRAFT/REJECTED | 否 | 否 |
| ME_MANAGER | 全部只读 | 是 | 本人单据 | 本 Plant 的 ME 步骤 | 否 |
| CMC_BOL_OWNER（= AME） | 全部 | 是 | 本人单据 | CMC / 终审 | 否 |
| ADMIN | 全部 | 是 | 全部 | 全部（代审留痕） | 是 |
| VIEWER | 全部只读 | 否 | 否 | 否 | 否 |
| GUEST | 无 BCR 访问 | 否 | 否 | 否 | 否 |

实现：新增 `CanManageBcrConfig`（ADMIN）、服务层审批校验（配置匹配）、提交人校验；前端按钮显隐仅体验层，服务端必须复校验。DELETE 接口仅 ADMIN 且默认停用（业务用软取消）。

用户来源（决策 D12 / D13）：申请人、审批人不允许页面自由输入，统一从本地 `Employee`（`CN_IE_BOL_Employee`）选择；该表由 OIDC 登录与 `CN_AME.dbo.CN_AME_SSO_UserMap`（`system_code='bol'`）映射自动维护，`sync_sso_status` 每小时把 `CN_AME_SSO_User.status` 传导为本地 `INACTIVE` 并清除令牌。`BcrApproverConfig` 按公司（Plant）+ 角色配置，每个角色可配多名在岗员工；仅允许选择 `status='ACTIVE'` 的员工，审批时再次校验状态。

工作台权限：每个登录用户只能看到与自己相关的任务（待我审批 = 本人为当前阶段审批人；待我提交资料/我的申请 = 本人为申请人；我已办 = 本人为审批日志操作人）。ADMIN 可查看工作台但不能替他人处理任务（代审需走 BCR 详情页，且留痕）。

### 3.10 API 设计（`/api/bcr/`）

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `requests/` | 列表：plant / status / impact_bol / change_type / program_code / created_by / 日期区间 / 关键字；分页 50 |
| POST | `requests/` | 创建（自动编号；保存草稿或直接提交由 `action=submit` 控制） |
| GET/PATCH | `requests/{id}/` | 详情 / 编辑（仅提交人且 DRAFT/REJECTED/MATERIALS 阶段对应字段） |
| POST | `requests/{id}/submit/` | 提交或驳回重提 |
| POST | `requests/{id}/me-approve/` | ME 通过 |
| POST | `requests/{id}/me-reject/` | ME 驳回（comment 必填） |
| POST | `requests/{id}/cmc-approve/` | CMC 通过 |
| POST | `requests/{id}/cmc-reject/` | CMC 驳回 |
| POST | `requests/{id}/submit-materials/` | 资料提交（after_ct/hc/version/operating_time_added + 附件） |
| POST | `requests/{id}/final-approve/` | 终审通过（归档 + 报送） |
| POST | `requests/{id}/final-reject/` | 终审驳回 |
| POST | `requests/{id}/cancel/` | 软取消 |
| GET | `requests/{id}/timeline/` | 审批与操作时间线 |
| GET/POST | `requests/{id}/attachments/` | 附件列表/上传（category 参数） |
| GET | `attachments/{aid}/download/` | 鉴权下载 |
| GET | `program-options/` | `cbco_records` 检索（多选补全） |
| GET | `line-options/` | `production_lines` Code 列表（支持 ?plant=） |
| GET | `bol-versions/` | 按 program_code + line 列出已批准版本 |
| GET | `bol-lookup/` | 按版本回填 CT/HC |
| GET | `next-code/` | 编号预览 |
| GET | `stats/` | 看板 KPI |
| GET | `export/` | Excel 导出（兼容 BCM Tracking List 列） |
| GET | `approvers/` | 审批人配置列表（支持 ?plant=&role_type=） |
| POST | `approvers/` | 新增配置（plant + role_type + employee） |
| PATCH/DELETE | `approvers/{id}/` | 启停用 / 删除配置（ADMIN，写操作日志） |
| GET | `approver-candidates/` | 提交时按 ?plant=&role_type= 返回可选审批人（在岗、已配置） |
| GET | `/api/workbench/summary/` | 工作台 KPI：待我审批、待我提交资料、我的草稿/驳回、本月已办 |
| GET | `/api/workbench/tasks/` | 工作台任务列表：`tab=pending_approval / pending_materials / my_requests / processed`，支持分页与模块筛选 |
| GET | `/api/workbench/recent/` | 最近动态（本人相关 BCR 的状态变更） |

> 工作台接口由独立轻量应用 `apps/workbench` 提供，内部通过任务适配器读取 BCR；路由前缀 `/api/workbench/`。

错误约定：状态冲突 409 + `allowed_actions`；无权限 403；未配置审批人 422；编号耗尽 422；MSD 缺失/命名不合规 400；附件超限 400。

### 3.11 前端设计

**导航**：新增系统级“我的工作台”（→ `/workbench`），登录后默认进入（可配置关闭默认跳转）；门户首页新增/替换卡片“BOL 变更”（→ `/bcr`）；原高 BOL 跟踪保留为“BOL 改善跟踪”（→ `/tracking`），标题与描述更新。右上角用户菜单提供“我的工作台”入口。

**`/workbench` 我的工作台（D15）**

- 顶部 KPI：待我审批、待我提交资料、我的草稿/驳回待修改、本月已办；
- 标签：待我审批 / 待我提交资料 / 我的申请 / 我已办 / 最近动态；
- 任务列表：模块标识（BCR）、BCR Code、公司、项目、变更类型、当前阶段、状态、提交日期、停留时长（超期高亮）；
- 行操作：处理（跳转 `/bcr/{id}` 并定位操作区）、查看时间线；
- 快捷操作：新建 BCR、查看全部 BCR；
- 空态提示：无待办时显示“暂无任务”，并引导查看我的申请或新建 BCR。

**`/bcr` 列表与看板**

- KPI：本月新增、待我审批、BOL 增加项数、累计 increased BOL、年化成本影响；
- 标签：全部 / 我的申请 / 待我审批；
- 筛选：BCR Code、Plant、状态、Change Type、Impact BOL、Program Code、Caused Type、日期区间；
- 列：BCR Code、Plant、Program Code、Change Type、Paid By、QWS BOL、Before BOL、After BOL、Increased BOL、Impact BOL、状态、申请人、当前审批人、Change Date；
- 行操作：查看、审批、编辑（驳回）、取消、导出；
- 图表：状态分布、Plant 分布、月度趋势、Top Increased BOL。

**`/bcr/create` 登记页（与截图布局一致）**

- 基本信息区：BCR Code 预览、Plant、Program Code 多选（`el-select` remote + `multiple`，支持手工输入 `allow-create`；多选时前端即时提示“仅 BOL 一致的项目可合并提交”，提交时服务端校验）、Program Name 自动联动、Line Name 多选（按 Plant 拉取 `production_lines`）、QWS BOL；
- Before Changes 区：CT(s)、Head Count、BOL(min) 实时公式预览（0.85）；
- Change Information 区：Change Type 多选（ECR/PCR）、ECR No（选中 ECR 时显示必填，逗号分隔多值提示）、Paid By、Caused Type 多选、Operating Changes、Description、Change Date、Operating Analysis、Impact BOL 单选（BOL 不变 / BOL 增加）；
- 附件区：MSD 上传（Impact BOL = 增加时必填，带命名格式提示 `T5546_20251020_MSD.xlsx`）、其他类别上传入口（ECR 截图 / 付费证据 / 其他）；
- 审批人选择区（D14）：按所选 Plant 拉取本公司 ME 审批池与 CMC 审批池，申请人可选择具体审批人（可空；为空则提交后全池可审，先处理者生效）；Plant 变更时清空已选审批人并重新拉取；
- 资料提交区（CMC 通过后）：BOL 增加时录入 after CT/HC、BOL 版本号与“按版本一键回填”按钮、审批记录上传；BOL 不变时录入 Operating Time Added（单位 min/件，年化小时实时预览）；
- 底部：保存草稿 / 提交变更；提交前校验必填、附件规则与两阶段审批池非空，失败定位到具体字段。

**`/bcr/{id}` 详情与审批**

- 头部：BCR Code、状态标签、审批进度（提交 → ME → CMC → 资料 → 终审）、当前审批人；
- 分区：基本信息、Before/After 对比表（含 increased BOL 与 QWS 差距）、变更信息、操作分析、附件列表（按类别分组、可下载/预览）、Action、审批时间线；
- 按角色与状态渲染操作按钮：提交、通过、驳回（必填原因弹窗）、提交资料（after 值 + BOL 版本回填按钮 + 审批记录上传）、取消；
- 终审通过后展示“已报送”状态/失败重发入口。

**`/bcr/settings`（ADMIN）**

- 公司选择器（CJ/BJ/SH/CQ/GZ/WH）+ 角色标签（ME 经理 / CMC AME）；
- 每个公司每个角色以多选员工方式配置 1..n 名审批人；支持搜索姓名/工号、显示邮箱与在岗状态；
- 支持启停用、删除配置；保存时校验员工 `ACTIVE`，并写操作日志；
- 页面提示：未配置或全部停用的公司/角色会在 BCR 提交时被阻断；详情页对当前审批人展示“指定/池内”标识。

### 3.12 与改善跟踪的联动

- **决策 D7**：`impact_bol = INCREASE` 的 BCR，必须进入 BOL Tracking 跟踪管理。终审通过时在同一事务内生成 `HighBolTracking`（`issue_type` 取 QWS_GAP/BUDGET_GAP，`current_bol` = after BOL，`target_bol` = QWS BOL，`change_type` 映射 ECR/PCR，`paid_by`、`change_reason` 映射，`improvement_action` = action_plan），并写回 `linked_tracking_id`；生成失败则终审失败并回滚。
- 触发源为 BOL_TRACKING 的单据同样必须生成/关联改善跟踪记录。
- 非 BOL 增加（NO_CHANGE）的单据不强制生成；如业务需要，可在详情页手动“转改善跟踪”。
- 改善跟踪模块门户卡片保留，提供“关联 BCR”跳转。

### 3.13 用户工作台架构（D15）

- 新增轻量应用 `apps/workbench`（无业务表，走 CMC 库），只做“当前用户任务聚合”，不复制 BCR 数据。
- 任务适配器：`BcrTaskAdapter` 提供四类查询，后续模块可注册新 adapter，工作台主体不改：
  - `pending_approvals(user)`：`status ∈ {SUBMITTED, ME_APPROVED, MATERIALS_SUBMITTED}`，且当前阶段对应 `(plant, role_type)` 审批池含当前用户，且 `(指定审批人为空 or 指定审批人 = 当前用户)`；
  - `pending_materials(user)`：`status = CMC_APPROVED` 且 `created_by_username = user`；
  - `my_requests(user)`：`created_by_username = user`，按 DRAFT / REJECTED / 审批中 / COMPLETED / CANCELLED 分桶；
  - `processed(user)`：`BcrApprovalLog.actor_username = user` 的审批记录，按时间倒序。
- 统一任务结构：`{module, module_label, task_id, title, company, current_stage, status, submitted_at, waiting_days, actions[], deep_link}`，前端按同一结构渲染，点击 `deep_link` 进入 `/bcr/{id}`。
- 实时查询，不建物化任务表：数据量级小，直接命中 BCR 索引（`status`、`plant`、`created_by_username`）；邮件与工作台共用同一状态源，避免“邮件已通知但工作台无任务”。
- 默认入口：登录成功后可配置跳转 `/workbench`；未登录仍走 `/login?redirect=...`；邮件深链保持 `/bcr/{id}`，登录后直达详情。
- 扩展：后续改善跟踪待办、报告审批等接入时，仅新增适配器与模块标签，无需改数据库与工作台页面骨架。

---

## 4. 数据迁移与兼容

| 数据/对象 | 策略 |
|---|---|
| `HighBolTracking` / `ImprovementLog` 存量 | 不改表、不迁移（D6）；改善跟踪页继续可查，提供“关联 BCR”为空的历史记录 |
| 存量操作入口 | `/tracking` 保留（更名“BOL 改善跟踪”），`/bcr` 为新入口；不重定向旧数据 |
| FineReport BCR 历史 | 暂不导入（D6）；如后续需要，预留导入映射说明（编号、附件、审批流水） |
| HRDB | 只读，不新增写路径 |
| 新增表 | 全部在 CMC 库，Django 迁移创建，可回滚（新增 app） |

---

## 5. 验收标准（建议）

1. **编号**：CJ 工厂 + ECR + Internal → `EICJ001`；连续创建递增；并发不重号；跨前缀独立；999 用尽返回明确错误；提交后 Plant/Paid By/是否 ECR 不可改。
2. **登记字段**：Program Code 多选可命中 `cbco_records` 并回填名称/年产量，也支持手工代码；多选项目 BOL 不一致时提交被阻断并提示拆分；Line Name 多选来源 `production_lines.Code`；Change Type 多选、选 ECR 后 ECR No 必填且支持逗号多值；Caused Type 多选；Impact BOL 二值。
3. **计算**：Before BOL = `CT*HC*(1+1/15)/0.85/60`；After 同公式；increased BOL 自动；cost impact 自动；Operating Time Added 单位 min/件且年化小时自动；全部只读。
4. **附件**：BOL 增加时未上传 MSD 不能提交；MSD 文件名不合规被拒并提示格式；其他类别可多文件上传；下载鉴权；驳回后重传版本可追溯。
5. **审批**：ME → CMC → 资料 → 终审全链路可流转；每步邮件到达；驳回必填原因；驳回后重提回到正确阶段并可再次提交资料；取消仅提交人可用且留痕。
6. **同一角色**：CMC_BOL_OWNER 单一配置即可完成两处审批；未配置时审批动作报错。
7. **BOL 版本**：资料提交可按版本回填 CT/HC，命中多条时返回候选让用户选择，不静默取第一条。
8. **上报**：BOL 增加单据终审后触发源收到报送邮件与 Excel；未配置联系人时记录失败并提示。
9. **BOL Tracking 联动（D7）**：Impact BOL = BOL 增加 的单据终审后必然生成 `HighBolTracking` 并回写 `linked_tracking_id`；生成失败时终审不通过、状态回滚；BOL Tracking 单据同样强制关联。
10. **权限**：非审批人不可审批；跨 Plant ME 不可审他厂；GUEST 不可访问；普通用户无硬删除；审批人来自本地 `Employee`（SSO 同步），停用员工不可被选中或审批。
11. **审计**：时间线覆盖创建、提交、各审批、驳回、资料提交、终审、取消。
12. **兼容**：改善跟踪历史照常可查；`/bcr` 与 `/tracking` 互不影响。

---

## 6. 实施计划（建议）

| 阶段 | 内容 | 预估 |
|---|---|---|
P0 基线修复（已完成） | 恢复/合并 SSO 改造（settings、users 认证、api/router/useAuth、OidcCallback）、`manage.py check`、`npm run build` 通过；待办：新增 MEDIA 配置、验证邮件与外部链接 | 已完成，剩余 1–2 天 |
P1 BCR 登记与审批 | `apps/bcr` 模型与迁移；编号服务；登记页与列表；Before 计算；ME/CMC 审批；邮件；权限与审批人配置 | 10–15 天 |
P2 资料提交与闭环 | After 回填（版本查询）、资料提交、附件全类别、终审、归档、BOL 报送、邮件日志重发 | 7–10 天 |
P3 看板/导出/上线 | KPI、Excel 导出（BCM 列）、改善跟踪联动、UAT、培训、打包部署 | 5–7 天 |

合计约 4–6 周（1 后端 + 1 前端；单人全栈适当延长）。

---

## 7. 已确认口径与剩余待确认项

### 7.1 已确认（v02.1 回写）

| # | 事项 | 结论 |
|---|---|---|
| C1 | BOL 增加是否进入 BOL Tracking | 必须进入；终审通过时强制生成/关联 `HighBolTracking`，失败则终审失败并回滚 |
| C2 | MSD 必填条件 | 仅 Impact BOL = BOL 增加 时必填 |
| C3 | 多 Program / 多 Line 的 BOL 口径 | 单据级汇总；仅 BOL 一致（默认容差 0.01 min）的项目可合并提交 |
| C4 | 资料提交按版本回填 | 保留“一键回填”，允许手工覆盖 |
| C5 | Operating Time Added 单位 | min/件；年化新增工时 = × 年产量 / 60 |
| C6 | 用户群来源 | `CN_AME.dbo.CN_AME_SSO_User` / `CN_AME_SSO_UserMap` → 本地 `Employee`；审批人从本地员工选取 |
| C7 | 审批角色 | CMC BOL 负责人 = CMC AME（单一角色配置） |
| C8 | 编号 | 按前缀永久递增、不按年度重置；999 之后暂不扩展 |
| C9 | 工厂编码 | 统一 `CJ`，弃用 `CC` |
| C10 | 历史数据 | FineReport 版 BCR 历史暂不导入 |

### 7.2 剩余待确认（不影响开工）

| # | 事项 | 当前设计取值 |
|---|---|---|
| Q1 | `production_lines` 实际列结构（除 `Code` 外是否有名称/工厂/启停用） | 先按 `Code + 可选 Plant` 建模，联调时按实际表结构校准 |
| Q2 | 触发源报送联系人由谁维护（申请人填写 / 审批人指定 / 后台配置） | 申请人创建时填写，可空；缺失时终审提示补录 |
| Q3 | 取消权限是否收紧（CMC 通过后是否仅 ADMIN 可取消） | 提交人可在未完结前取消；如需收紧再调整 |
| Q4 | 客户付费证据是否强制（Paid By = Customer 时） | 目前为可选建议上传 |
| Q5 | BOL 一致性容差 0.01 min 是否符合“几乎完全相同”口径 | 可配置，默认 0.01 |

## 附录 A 需求溯源

| 需求点 | 来源 |
|---|---|
| 背景、目标、纳入范围、编号规则、工厂、BOL Version、AME 审批 | 立项报告 pdf/docx §项目背景/目标/内容/系统功能要求 |
| 端到端流程与分支 | `BCR(BOL+Change+Request)+Process.png` |
| 登记页字段、必填、公式、MSD 命名、多选要求 | 业务方提供的 Create New BCR 截图 + 本轮文字澄清 |
| 两级审批、邮件、驳回、资料提交、查看/取消权限 | 结项汇总报告 pptx slide 1–8 |
| Before/After 与清单列结构 | `BCM Tracking List v01 20251015.xlsx` |

## 附录 B 改造清单

| 对象 | 动作 |
|---|---|
| `backend/apps/bcr/*` | 新增：models / serializers / views / urls / services / migrations / admin |
| `backend/apps/tracking/*` | 不改表结构；详情/列表增加“关联 BCR”只读字段（读 `linked_tracking_id` 反查） |
| `backend/bol_platform/settings.py` | 注册 `bcr`；新增 `MEDIA_ROOT/MEDIA_URL` |
| `backend/bol_platform/urls.py` | 新增 `path('api/bcr/', include('apps.bcr.urls'))` |
| `backend/bol_platform/db_router.py` | 无需改动（`bcr` 走 default） |
| `frontend/src/api/index.js` | 新增 `bcrApi` |
| `frontend/src/router/index.js` | 新增 `/bcr`、`/bcr/create`、`/bcr/:id`、`/bcr/settings` |
| `frontend/src/views/*` | 新增 4 个 BCR 页面；`TrackingView.vue` 文案更名 |
| `frontend/src/views/HomeView.vue` | 卡片“BOL 变更” + “BOL 改善跟踪” |
| 部署与打包 | 新增 media 目录与迁移；前端构建产物更新 |
