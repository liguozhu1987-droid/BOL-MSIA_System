# BOL 变更（BCR）模块 — 需求总结、现状评估与架构设计

| 项目 | 内容 |
|---|---|
| 文档版本 | v01（评审稿） |
| 编制日期 | 2026-11-30 |
| 范围 | 将现“高 BOL 跟踪”模块改造为“BOL 变更（BCR）”模块 |
| 需求依据 | `BCR/项目立项报告-中国区BOL变更管理_BCR.pdf` / `.docx`、`BCR/BCR(BOL+Change+Request)+Process.png`、`BCR/BCM Tracking List v01 20251015.xlsx`、`BCR/中国区BCR系统结项汇总报告_20251029_v01.pptx` |
| 现状依据 | 当前仓库 `backend/apps/tracking`、`frontend/src/views/TrackingView.vue`、`CODE_WIKI.md` 及 HRDB 动态 BOL 模型 |

---

## 0. 评审摘要

**核心结论：现有“高 BOL 跟踪”只具备“问题 → 改善 → 验证 → 关闭”的改善闭环骨架，缺少 BCR 的六项核心能力——变更登记编号、两级审批流、变更前后 BOL 快照、MSD 附件、BOL 版本联动、BOL 增加报送。因此不能简单改名，必须新增独立的 BCR 领域模型与审批工作流。**

建议方案：

1. 新增 Django 应用 `apps/bcr`，承载 BCR 主单、审批日志、附件、编号序列、审批人配置、邮件日志。
2. 保留 `apps/tracking` 现有表作为“BOL 超标改善跟进”能力；BCR 判定为 BOL 增加时，自动生成一条 follow-up 跟踪记录，复用现有状态机与改善日志。
3. 前端路由 `/tracking` 替换为 `/bcr`，门户卡片更名为“BOL 变更”，保留现有 `TrackingView.vue` 的图表、表单、时间线等可复用组件。
4. 历史 `HighBolTracking` 数据**不做破坏性迁移**，以只读“历史记录”入口保留；新业务全部走 BCR。
5. 需求与交互以 FineReport 版 BCR 结项报告为准，在 Django/Vue 平台复刻并增强，不重新发明流程。

**开工前置条件（当前工作区不满足）：**

- `backend/bol_platform/settings.py`、`backend/apps/users/models.py`、`auth_views.py`、`auth_urls.py`、`frontend/src/api/index.js`、`frontend/src/router/index.js`、`frontend/src/composables/useAuth.js` 在当前工作区处于**已删除**状态（SSO 改造未合并），项目当前无法启动与构建。
- 必须先恢复 HEAD 基线或完成 SSO 改造合并，再开始 BCR 开发；否则任何新增迁移与前端路由都无法验证。

---

## 1. 需求总结

### 1.1 业务背景与目标

中国区各公司 BOL 因 ECR 或过程变更等原因经常出现增加，但增加未及时得到中国区 BOL 管理负责人确认，增加是否合理未经过有效评估，导致预算时人工成本偏高。项目目标是：

- 实现中国区 BOL 变更细节管理；
- 对变更进行充分评估，尤其对 BOL 增加项进行有效评估，避免 BOL 随意增加导致人工成本上涨；
- 建立“原因 — 评估 — Action”的关联档案，所有决策留痕、可追溯、可复盘。

### 1.2 纳入管理的两类事项

| 事项 | 纳入范围 | 管理重点 | 对应单据 |
|---|---|---|---|
| ECR Tracking | 所有因工程变更（ECR、过程变更等）对 BOL 造成影响的事项 | 充分分析外部变更对 BOL 的影响，恰当安排以降低影响 | BCR（首字符 E） |
| BOL Tracking | 新项目量产未达到 QWS 要求、BOL 超出 QWS 的事项 | 制定改进计划，逐步达成目标 | BCR（首字符 N）或改善跟踪 |

> 本次改造以 **ECR Tracking 的 BCR 审批流**为主线；BOL Tracking 的改善闭环继续由现有 `HighBolTracking` 承载，并可由 BCR 联动生成。

### 1.3 端到端业务流程（依据流程图）

```
创建 BCR
  ├─ 选择触发源：ECR / 过程变更
  ├─ 选择成本承担方：customer paid / internal
  ├─ 判断变更类型：design / quality / VAVE / manufacturing
  ├─ 变更背景描述（5W：WHEN/WHERE/WHAT/WHY）
  ├─ 操作变化描述（对产线作业/任务的变化，逐条列明）
  ├─ 作业分析（额外动作、更优操作方式、能否在非瓶颈工位完成）
  └─ BOL 影响判定
       ├─ 不影响 BOL
       │    └─ 分析增加多少制造工时
       └─ 影响 BOL
            ├─ 提交 MSD 分析文档
            ├─ BOL 更新（在 BOL 系统进行；注意按整线分析，不能只关注事发本工位）
            ├─ BOL 审批（涉及 BOL 增加，需报 CMC AME 批准）
            ├─ 录入更新后的 BOL 系统版本号（BOL Version Nr）
            └─ 自动抓取 BOL 系统数值，并自动计算差值
  ├─ BOL 报送：将 BOL 增加的数据报给触发源
  └─ BCR 完结：在 BCR 系统记录，完成本次 BCR
```

### 1.4 审批流程（依据结项报告 PPT）

```
申请人创建 BCR
   ↓ 邮件
ME 经理审批 ──驳回──→ 申请人（可修改后重提，或结束提交）
   ↓ 通过，邮件
CMC BOL 负责人审批 ──驳回──→ 同上
   ↓ 通过，邮件（附 BOL 审批系统链接 + BCR 系统链接）
申请人提交变更后资料
   ├─ BOL 无增加：仅填 Operating Time Added
   └─ BOL 有增加：先在 BOL 审批系统完成 BOL 更新并批准，再回 BCR 填写
        （After Change 下 CT / HC / BOL / Increased BOL 等）
   ↓ 邮件
CMC BOL 负责人终审 ──驳回──→ 申请人（可修改后重提，或结束）
   ↓ 通过
流程结束，BCR 归档
```

补充规则（PPT 明确）：

- 所有审批均通过邮件链接进入；驳回必须填写驳回原因。
- 所有人可查看 BCR 基本信息；仅提交人可删除/取消本次申请（本设计改为“软取消”）。
- 审批流程节点以“●”标记已完成，最后一个已完成为当前待审节点。

### 1.5 明确功能要求（立项报告 2.1–2.4）

1. **自动编号**：7 位编码。
   - 第 1 位：是否有 ECR，`E` / `N`；
   - 第 2 位：成本承担方，客户 `C` / 内部 `I`；
   - 第 3–4 位：工厂，`CC / BJ / SH / CQ / GZ / WH`；
   - 第 5–7 位：编号 `001~999`；
   - 示例：`EICC001` = CC 工厂、有 ECR、内部买单的第 1 个 BCR。
2. **工厂范围**：CC、BJ、SH、WH、CQ、GZ。
3. **与 BOL 审批系统数据关联**：填写 BOL Version Nr。
4. **中国区 AME 审批**：BOL 增加时，需中国区 AME BOL 管理角色在系统内确认批准或驳回；驳回必须填写原因。
5. **邮件通知**：创建、每一级审批、驳回、变更后资料提交、终审均需邮件。
6. **BOL 报送**：将 BOL 增加的数据报给触发源。
7. **BCR 完结记录**：完结信息在 BCR 系统留档。

### 1.6 字段需求（依据 BCM Tracking List）

**ECR Tracking List 列结构：**

| 分组 | 字段 |
|---|---|
| 标识 | No.、BCR Code、Plant、Program Code、Program Name、Line |
| 变更前（Before） | QWS BOL、CT、HC、BOL |
| 变更描述 | Changing Type、Description、Analysis、Paid by、Caused Type、Date |
| 变更后（After） | CT、HC、BOL、Increased BOL |
| 评估与闭环 | MSD、Action、Comment、Status |

**BOL Tracking List 列结构：**

| 分组 | 字段 |
|---|---|
| 标识 | No.、Plant、Program Code、Program Name、Process、SOP Date |
| 基准 | Baseline BOL |
| 分阶段数据 | CT1/HC1/BOL1、CT2/HC2/BOL2、CT3/HC3/BOL3 |
| 结果 | BOL、Gap |
| 闭环 | Plan、Action、Comment、Status |

> 设计上，ECR 单据采用 Before/After 快照；BOL Tracking 的分阶段 CT/HC/BOL 继续由改善跟踪承载，不在 BCR 主单中重复建模。

### 1.7 需求中需要确认的点（详见 §7）

- ME 经理、CMC BOL 负责人、CMC AME 是同一角色还是两个独立审批角色；
- BOL 增加的阈值与“必须 AME 审批”的判定口径；
- 编号是否按 `E/N + C/I + 工厂` 永久递增、不按年度重置；超过 999 如何扩展；
- 工厂代码 `CC` 与系统内部 `CJ`（Changchun）的统一口径；
- Before BOL 的取数口径（最新 Approved / 指定版本 / QWS 同版本）；
- “增加制造工时”的计算方式与工时单价来源；
- 现有 FineReport BCR 历史数据是否需要导入。

---

## 2. 当前系统现状评估

### 2.1 系统架构（现状）

- 后端：Django 4.2 + DRF + SQL Server，双库路由 `BolDbRouter`。
  - `default`（CMC，读写，Django 管理建表）：`users`、`budget_bol`、`tracking`、`reports` 等；
  - `hrdb`（HRDB，只读，表已存在）：`projects`、`dynamic_bol`、`actual_ct`。
  - 跨库不允许 JOIN，均在 Python 层按键合并。
- 前端：Vue 3 + Element Plus + ECharts + Vite，history 路由，Token 认证。
- 部署：开发态 Vite 5173 + Django 8000；生产态 waitress 单端口托管 SPA；支持 PyInstaller 单 exe。
- 认证权限：自实现 `Employee` + `AuthToken`，角色 `ADMIN / IE / MGR / ENGINEER / VIEWER / GUEST`。
- 邮件：`django.core.mail` SMTP 已配置，报告模块已有发送附件邮件的实现。
- 定时任务：APScheduler，每周二 12:00 改善报告。

### 2.2 “高 BOL 跟踪”模块现状

| 维度 | 现状 |
|---|---|
| 数据模型 | `HighBolTracking`（`CN_IE_BOL_HighBolTracking`）：项目/工艺/产线、问题类型、当前 BOL、目标 BOL、BOL 差值、年产量、工时单价、年化成本差异、优先级、变更类型（ECR/过程变更）、费用承担方（customer/internal）、变更原因（design/quality/VAVE/manufacturing）、根本原因、改善措施/计划/类型、负责人、目标日期、状态、进度、流转时间、验证/关闭审计字段 |
| 日志模型 | `ImprovementLog`（`CN_IE_BOL_ImprovementLog`）：CREATE/ASSIGN/START/PROGRESS/ACHIEVE/VERIFY/CLOSE/REOPEN 八类节点 |
| 状态机 | `OPEN → IN_PROGRESS → ACHIEVED → VERIFIED → CLOSED`，支持 `REOPENED`；状态只能通过 action 流转 |
| API | `high-bol-tracking` 的 CRUD + `assign / start / achieve / verify / close / reopen / add-log / timeline / search-programs` |
| 自动计算 | `bol_gap = current_bol − target_bol`；`cost_gap = bol_gap × annual_volume × labor_rate / 60` |
| 项目主数据 | `search-programs` 从 CMC `cbco_records` 检索并回填项目名称、客户、工厂、年产量 |
| 列表 UI | 筛选项：状态/问题类型/工厂/负责人/优先级；KPI 图表：Top10 当前 vs 目标 BOL、状态分布、优先级分布；表格含 BOL 差异、年化成本差异、操作按钮 |
| 表单 UI | 分组表单：基本信息、问题与目标、变更属性、改善方案；项目编号自动补全；状态流转弹窗；时间线弹窗；日志弹窗 |
| 导出 | 无 Excel 导出 |
| 权限 | 仅全局登录校验，无工厂范围、无审批人角色、无对象级权限；`ModelViewSet` 允许任意登录用户 DELETE |

### 2.3 可复用的能力

| 能力 | 现状 | 对 BCR 的价值 |
|---|---|---|
| HRDB 动态 BOL 数据 | `BolOverView` 含 `program_code / process / line_nr / version / qws_bol / ct / hc / bol / bol_overall / submit_date / final_approve_status` | 直接支撑 BOL 版本选择、Before/After 自动抓取、ΔBOL 计算 |
| 项目主数据 | `cbco_records` 含客户、SOP/EOP、年产量 | 创建单据时自动回填 |
| BOL 计算 | `calc_bol`、`calc_bol_gap`、`calc_labor_cost_gap` | 差值、年化成本计算 |
| 邮件基础设施 | 报告模块 `EmailMessage` + SMTP 配置 + `FRONTEND_BASE_URL` | 审批通知复用 |
| 权限基础设施 | `Employee`、`AuthToken`、`HasRole`、`IsAdmin` | 新增 BCR 审批权限类 |
| 改善闭环 | `HighBolTracking` + `ImprovementLog` + `timeline` | BOL 增加后的 Action 跟进 |
| 前端组件 | `PageHeader`、`ChartCard`、`echartsTheme`、格式化工具、设计令牌 | 列表、看板、时间线复用 |
| 状态机范式 | 数据状态 + action 端点 + 日志表 | BCR 审批流沿用同一工程范式 |

### 2.4 需求与现状差距矩阵

| BCR 需求 | 现状 | 差距 |
|---|---|---|
| 7 位 BCR 自动编号 | 无 | 新增序列与唯一约束 |
| 触发源（ECR/过程变更） | `change_type` 已含 ECR/过程变更 | 可直接复用，需增加“BOL Tracking”类型 |
| 费用承担方（客户/内部） | `paid_by` 已含 CUSTOMER/INTERNAL | 复用 |
| 变更类型（design/quality/VAVE/manufacturing） | `change_reason` 已含 | 复用 |
| 5W 变更背景、操作变化描述、作业分析 | 仅有 `root_cause` / `improvement_action` | 需新增结构化字段 |
| BOL 影响判定（影响/不影响） | `issue_type` 不能等价表达 | 需新增 `bol_impact` |
| MSD 分析文档上传 | 无文件字段、无 MEDIA 配置 | 需新增附件模型与文件存储 |
| BOL Version Nr 关联 | HRDB 有 `version`，未接入 | 新增版本查询与选择 |
| BOL 数值自动抓取、自动算差值 | 仅有 current/target | 新增 Before/After 快照与 ΔBOL |
| Before/After CT/HC/BOL | 仅有当前/目标 BOL | 需改造为变更前后快照 |
| 两级审批 + 终审 | 仅有改善状态机，无审批人 | 新增审批工作流 |
| 邮件通知与深链 | 基础设施有，BCR 未接入 | 新增通知服务与模板 |
| BOL 报送触发源 | 无 | 新增报送动作与邮件/导出 |
| BCR 完结记录 | `CLOSED` 状态 | 复用状态并新增完结快照 |
| 审批角色/工厂范围 | 角色有，无审批人配置 | 新增审批人配置与对象级权限 |
| 时间线与操作留痕 | `ImprovementLog` + `timeline` | 复用范式，新建审批日志 |
| 列表与 KPI | 已有 | 复用并改造指标 |
| Excel 导出/BCM 模板兼容 | 无 | 新增导出 |
| 历史数据 | `HighBolTracking` | 保留只读，不做破坏性迁移 |

### 2.5 工程基线风险

1. **工作区文件缺失**：`settings.py`、`users` 认证模型/视图、前端 `api/router/useAuth` 被删除，项目不可运行（见 §0）。
2. **无 MEDIA 配置**：上传 MSD 前需新增 `MEDIA_ROOT/MEDIA_URL`，并处理 PyInstaller 单 exe 下的可写目录。
3. **无通用工作流引擎**：现有状态机是“单一状态 + action”，BCR 需要“多级审批人 + 角色 + 驳回重提”，需新增轻量审批日志，不引入重型 BPM。
4. **无审批人主数据**：`Employee` 无工厂归属、无“ME 经理/CMC BOL 负责人”标识，需要配置表而不是硬编码。
5. **编号并发**：BCR 编号必须原子生成，需数据库行锁 + 唯一索引，不能前端计算。
6. **删除语义**：现模块允许 DELETE；BCR 需改为软取消，保留审计。
7. **工厂代码不一致**：系统标准码为 `CJ`（Changchun），BCR 规范为 `CC`，需显式映射，不能直接截取。

---

## 3. 总体架构设计

### 3.1 模块定位与边界

```
┌─────────────────────────────────────────────────────────────────────┐
│ BOL 变更（BCR）模块                                                  │
│                                                                     │
│  BcrRequest（变更主单）                                             │
│    ├─ 变更登记：触发源 / 费用承担 / 变更类型 / 5W / 作业分析        │
│    ├─ BOL 影响判定：不影响 → 新增制造工时；影响 → MSD + BOL 更新    │
│    ├─ Before/After 快照：CT / HC / BOL / QWS / Version / BOL Nr     │
│    ├─ 审批工作流：ME 经理 → CMC BOL/AME → 资料提交 → CMC 终审       │
│    ├─ 通知与报送：邮件、BOL 增加报送、Excel                        │
│    └─ 完结归档：状态、审批日志、附件、时间线                        │
│                                                                     │
│  联动：BCR BOL 增加 → 生成 HighBolTracking 改善跟进（可选）         │
└─────────────────────────────────────────────────────────────────────┘
        │ 读 HRDB（只读）                │ 读写 CMC（Django 管理）
        ▼                                ▼
  BolOverView / BolOverView_byProcess   BcrRequest / BcrApprovalLog
  （BOL 版本、QWS、CT/HC/BOL、审批状态）  BcrAttachment / BcrSequence
                                        BcrApproverConfig / BcrEmailLog
                                        Employee / cbco_records / HighBolTracking
```

**边界原则：**

- BCR 不写 HRDB，不替代 BOL 审批系统；BOL 更新仍在原系统完成，BCR 只引用版本并抓取快照。
- BCR 不重复建设项目主数据，统一从 `cbco_records` 回填。
- 改善执行仍由 `HighBolTracking` 承载，BCR 只负责“变更是否合理、BOL 是否增加、是否批准”。

### 3.2 分层架构

| 层 | 组件 | 职责 |
|---|---|---|
| 表现层 | `BcrView.vue`、`BcrCreateView.vue`、`BcrDetailView.vue`、`BcrSettingsView.vue` | 列表、向导、详情/审批、配置 |
| API 层 | `apps/bcr/views.py`、`serializers.py`、`urls.py` | REST 端点、状态守卫、对象级权限 |
| 领域服务层 | `apps/bcr/services/`：`code_service`、`workflow_service`、`bol_service`、`notify_service`、`report_service` | 编号、审批流转、BOL 抓取、邮件、导出 |
| 模型层 | `apps/bcr/models.py` | 主单、审批日志、附件、序列、审批人配置、邮件日志 |
| 集成层 | `dynamic_bol` 模型（HRDB 只读）、`budget_bol.CbcoRecord`、`tracking.HighBolTracking`、`users.Employee` | 跨模块只读/联动 |
| 基础设施 | `bol_platform`（路由、认证、权限、分页、异常、邮件） | 复用 |

### 3.3 领域模型

```
BcrRequest (1) ──< BcrApprovalLog (n)
     │
     ├──< BcrAttachment (n)          MSD / 其他附件
     │
     ├── 0..1 HighBolTracking         BOL 增加后的改善跟进
     │
     └── 0..n BcrEmailLog             通知发送记录

BcrSequence                          prefix(E/N + C/I + 工厂2位) → last_seq
BcrApproverConfig                    plant + role_type → Employee
Employee                             申请人 / 审批人
CbcoRecord                          项目名称、客户、年产量（只读）
BolOverView / ByProcess             BOL 版本、QWS、CT/HC/BOL（HRDB 只读）
```

#### 3.3.1 `BcrRequest` 主单字段

| 分组 | 字段 | 类型 / 规则 |
|---|---|---|
| 标识 | `bcr_code` | Char(7)，唯一；自动生成，提交后不可改 |
| | `plant` | Char(2)，内部标准码 CJ/BJ/SH/CQ/GZ/WH |
| | `bcr_plant_code` | Char(2)，派生：CJ→CC，其余同名 |
| | `program_code` / `program_name` / `customer` / `line_nr` / `process` | 项目与产线；项目编号自动补全 |
| 变更属性 | `trigger_source` | ECR / PROCESS_CHANGE / BOL_TRACKING；ECR 时首字符 E，否则 N |
| | `ecr_no` | ECR 编号；`trigger_source=ECR` 时必填 |
| | `cost_bearing` | CUSTOMER / INTERNAL；决定第 2 位 C/I |
| | `change_type` | DESIGN / QUALITY / VAVE / MANUFACTURING |
| 变更说明 | `change_background` | 5W 文本（WHEN/WHERE/WHAT/WHY） |
| | `operation_change` | 操作变化描述 |
| | `work_analysis` | 作业分析（额外动作、更优方式、非瓶颈工位可行性） |
| | `offline_feasible` | Bool，是否可在非瓶颈工位完成 |
| BOL 影响 | `bol_impact` | YES / NO |
| | `added_labor_minutes_per_unit` | Decimal，无 BOL 影响时的手工新增工时/件 |
| | `added_annual_hours` | 自动：`added_labor_minutes_per_unit × annual_volume / 60` |
| Before 快照 | `before_bol_nr` / `before_version` | 提交时自动抓取，只读 |
| | `before_qws_bol` / `before_ct` / `before_hc` / `before_bol` / `before_oee` | 提交时快照，只读 |
| | `before_captured_at` | 时间戳 |
| After 快照 | `after_bol_nr` / `after_version` | 资料提交时选择 BOL 版本，只读 |
| | `after_ct` / `after_hc` / `after_bol` / `after_oee` | 自动抓取，只读 |
| | `after_captured_at` | 时间戳 |
| 计算结果 | `increased_bol` | 自动：`after_bol − before_bol` |
| | `annual_volume` / `labor_rate` | 年产量自动回填；工时单价取配置/可编辑 |
| | `cost_impact` | 自动：`calc_labor_cost_gap(increased_bol, annual_volume, labor_rate)` |
| 闭环 | `action_plan` / `owner_id` / `owner_name` / `target_date` | Action 与责任人 |
| | `followup_tracking_id` | 可选，关联 `HighBolTracking` |
| 报送 | `trigger_owner_email` | 触发源联系人，创建时填写，用于 BOL 报送 |
| 状态 | `status` | 见 §3.5 |
| | `last_rejected_stage` | 记录驳回阶段，决定重提回到哪一级 |
| 审计 | `created_by_id` / `created_by_name` / `created_at` / `submitted_at` / `closed_at` / `updated_at` / `remark` | 申请人快照，不随用户改名变化 |

#### 3.3.2 `BcrApprovalLog` 审批日志

| 字段 | 说明 |
|---|---|
| `bcr_id` | 关联主单 |
| `stage` | SUBMIT / ME_MGR / CMC / AFTER_DATA / CMC_FINAL / CANCEL / REOPEN / CLOSE |
| `decision` | SUBMIT / APPROVE / REJECT / RETURN / CANCEL / CLOSE |
| `actor_id` / `actor_name` / `actor_role` | 操作人快照 |
| `comment` | 审批意见；驳回必填 |
| `from_status` / `to_status` | 状态迁移 |
| `acted_at` | 操作时间 |

> 日志只追加、不修改、不删除；时间线直接读取该表，避免像现有模块那样同时维护状态时间戳与日志两份数据。

#### 3.3.3 `BcrAttachment` 附件

| 字段 | 说明 |
|---|---|
| `bcr_id` / `file` | 关联与文件 |
| `file_type` | MSD / OTHER |
| `original_name` / `size` / `content_type` | 原文件名、大小、类型 |
| `uploaded_by_id` / `uploaded_by_name` / `uploaded_at` | 上传审计 |
| `revision_no` | 同一 BCR 多次重传的版本号 |

#### 3.3.4 `BcrSequence` 编号序列

| 字段 | 说明 |
|---|---|
| `prefix` | Char(4)，如 `EICC`；唯一 |
| `last_seq` | Int，当前已用序号 |
| `updated_at` | 更新时间 |

生成逻辑：`transaction.atomic()` + `select_for_update()` 锁定 prefix 行，`last_seq += 1`，返回 `prefix + 001..999`；唯一索引兜底并发。

#### 3.3.5 `BcrApproverConfig` 审批人配置

| 字段 | 说明 |
|---|---|
| `plant` | 工厂；空表示全中国区 |
| `role_type` | ME_MGR / CMC_BOL / CMC_AME |
| `employee_id` | 关联 `Employee` |
| `is_active` | 启用状态 |

> 不硬编码邮箱；未配置时审批动作直接报错“审批人未配置”，不做静默兜底。

#### 3.3.6 `BcrEmailLog` 邮件日志

| 字段 | 说明 |
|---|---|
| `bcr_id` / `stage` | 关联与阶段 |
| `recipients` / `subject` | 收件人与标题 |
| `status` | SENT / FAILED |
| `error` / `sent_at` | 错误与发送时间 |

邮件发送失败不回滚业务状态，由日志支持人工重发。

### 3.4 关键业务规则

**R1 编号规则**

- 首字符：`ECR` → E；`PROCESS_CHANGE` / `BOL_TRACKING` → N。
- 第 2 位：`CUSTOMER` → C；`INTERNAL` → I。
- 第 3–4 位：工厂 BCR 码；`CJ` 必须映射为 `CC`。
- 第 5–7 位：同 prefix 递增 001–999，**不按年度重置**。
- 创建即生成，提交后 prefix 相关字段（触发源、费用承担、工厂）锁定不可改；草稿取消会消耗号码。
- 超过 999：返回明确错误并通知管理员；是否扩展为 4 位需业务确认（见 §7）。

**R2 BOL 快照与自动计算**

- **Before 快照在“提交”时抓取**，不在草稿创建时抓取，避免草稿放置过久导致数据过期。
- 取数：按 `normalize_project_code(program_code)` + `process` + `line_nr` 精确匹配 HRDB `BolOverView` 中 `final_approve_status='Approved'` 的最新 `submit_date` 记录；取不到则阻断提交并提示。
- After 快照在“变更后资料提交”时抓取：列出该项目的已批准版本，申请人选择 `version`，系统回填 CT/HC/BOL/QWS。
- `increased_bol = after_bol − before_bol`，由系统计算，不允许手工覆盖。
- `cost_impact = calc_labor_cost_gap(increased_bol, annual_volume, labor_rate)`；正值为增加成本。
- 无 BOL 影响时：只要求新增制造工时；`added_annual_hours = added_labor_minutes_per_unit × annual_volume / 60`。

**R3 审批触发规则**

- 所有 BCR 均需 ME 经理 + CMC 审批（与 PPT 一致）。
- `increased_bol > 0` 时，CMC 审批必须由 `CMC_AME` 角色完成（立项报告 2.4）；`increased_bol ≤ 0` 时由 `CMC_BOL` 完成。
- 若业务确认 AME 与 CMC BOL 为同一人，可将 `CMC_AME` 配置为同一 Employee，规则不变。

**R4 重提规则**

- 驳回后单据进入 `REJECTED`，申请人可编辑并重提；`last_rejected_stage` 决定重提回到 ME、CMC 或终审阶段。
- 申请人也可在 `REJECTED` / `DRAFT` 选择“结束提交” → `CANCELLED`。

**R5 完结与报送**

- 终审通过 → `CLOSED`，写入 `closed_at`，生成完结快照。
- 若 `increased_bol > 0`：向 `trigger_owner_email` 发送 BOL 增加报送邮件，附 BCR 摘要与 Excel；同时生成/关联 `HighBolTracking` 改善跟进（可选开关）。
- 报送失败记录 `BcrEmailLog`，支持重发；不阻断关闭。

### 3.5 状态机

```
DRAFT ──submit──> PENDING_ME_MGR ──me-approve──> PENDING_CMC
  ▲                    │                              │
  │              me-reject                       cmc-reject
  │                    ▼                              ▼
  │                 REJECTED <───────────────────────┘
  │                    │
  │                 resubmit（按 last_rejected_stage 回到对应审批阶段）
  │                    │
  └── cancel ──> CANCELLED

PENDING_CMC ──cmc-approve──> PENDING_AFTER_DATA（bol_impact=YES）
                          └─> PENDING_CMC_FINAL（bol_impact=NO）

PENDING_AFTER_DATA ──after-data──> PENDING_CMC_FINAL
PENDING_CMC_FINAL ──final-approve──> CLOSED
PENDING_CMC_FINAL ──final-reject──> REJECTED

CLOSED ──reopen（CMC/ADMIN）──> DRAFT
```

| 动作 | 允许状态 | 目标状态 | 操作角色 |
|---|---|---|---|
| `submit` | DRAFT / REJECTED | PENDING_ME_MGR 或按驳回阶段 | 申请人 |
| `me-approve` | PENDING_ME_MGR | PENDING_CMC | 该工厂 ME_MGR |
| `me-reject` | PENDING_ME_MGR | REJECTED | 该工厂 ME_MGR |
| `cmc-approve` | PENDING_CMC | PENDING_AFTER_DATA / PENDING_CMC_FINAL | CMC_BOL / CMC_AME |
| `cmc-reject` | PENDING_CMC | REJECTED | CMC_BOL / CMC_AME |
| `after-data` | PENDING_AFTER_DATA | PENDING_CMC_FINAL | 申请人 |
| `final-approve` | PENDING_CMC_FINAL | CLOSED | CMC_BOL / CMC_AME |
| `final-reject` | PENDING_CMC_FINAL | REJECTED | CMC_BOL / CMC_AME |
| `cancel` | DRAFT / REJECTED | CANCELLED | 申请人 / ADMIN |
| `reopen` | CLOSED | DRAFT | CMC / ADMIN |

> 所有状态字段只在服务端 action 中变更；`PATCH` 请求中的 `status`、审批审计字段、快照与计算字段一律只读。

### 3.6 权限模型

| 角色 | 列表 | 创建 | 编辑草稿 | 审批 | 配置/导出 |
|---|---|---|---|---|---|
| 申请人（IE/ENGINEER/MGR） | 本人 + 本工厂（可配置） | 是 | 仅 DRAFT/REJECTED 且本人 | 否 | 否 |
| ME_MGR | 本工厂 | 是 | 本人单据 | 本工厂 ME 审批 | 否 |
| CMC_BOL / CMC_AME | 全中国区 | 是 | 本人单据 | CMC / 终审 | 否 |
| ADMIN | 全部 | 是 | 全部 | 全部（可代审需明确） | 是 |
| VIEWER | 全部或本工厂只读 | 否 | 否 | 否 | 否 |
| GUEST | 不开放 BCR | 否 | 否 | 否 | 否 |

实现：

- 新增 `CanAccessBcr`、`CanApproveBcr`、`CanManageBcrConfig` 权限类；
- 对象级校验放在 service 层：审批人必须匹配 `BcrApproverConfig`，不能只凭角色；
- 前端按钮显隐只做体验，服务端必须再次校验；
- 删除接口仅 ADMIN，业务上只允许软取消。

### 3.7 邮件与通知设计

| 事件 | 收件人 | 内容 |
|---|---|---|
| 提交 | 本工厂 ME_MGR | BCR 摘要、变更背景、链接 `/login?redirect=/bcr/{id}` |
| ME 通过 | CMC_BOL/AME | 摘要、MSD 链接、审批链接 |
| ME 驳回 | 申请人 | 驳回原因、修改链接 |
| CMC 通过 | 申请人 | BOL 审批系统链接、BCR 资料提交链接；提示“有 BOL 增加需先完成 BOL 更新” |
| CMC 驳回 | 申请人 | 驳回原因、修改链接 |
| 资料提交 | CMC_BOL/AME | Before/After 对比、ΔBOL、MSD |
| 终审通过 | 申请人、触发源联系人、CMC | 完结摘要、BOL 增加报送附件（Excel） |
| 终审驳回 | 申请人 | 驳回原因 |
| 取消/重开 | 相关方 | 变更说明 |

技术要点：

- 复用 Django SMTP 配置；发件人 `DEFAULT_FROM_EMAIL`。
- 邮件正文使用内联 CSS，兼容 Outlook（沿用报告模块风格）。
- 深链不带 Token，统一走 `/login?redirect=...`。
- 发送失败写 `BcrEmailLog`，状态流转不受影响；提供管理员“重发”入口。
- 可在邮件中附 MSD 下载链接（需登录）或直接把 MSD 作为附件（大小超限则只给链接）。

### 3.8 附件与文件存储

- 新增 `MEDIA_ROOT` / `MEDIA_URL`；生产环境放在 exe 同级可写目录（与 `FRONTEND_DIST` 的外部路径策略一致），不能写入只读的 `_internal`。
- 存储路径：`media/bcr/{yyyy}/{bcr_code}/{uuid}_{sanitized_name}`。
- 白名单：`.pdf / .doc / .docx / .xls / .xlsx / .png / .jpg / .jpeg`；单文件上限 50 MB；每单最多 10 个附件。
- 下载必须经过鉴权接口，不直接暴露静态目录，避免越权访问。
- 备份纳入 CMC 数据库与 media 目录的统一备份策略。

### 3.9 API 设计

基础路径：`/api/bcr/`

| 方法 | 路径 | 说明 | 权限/状态 |
|---|---|---|---|
| GET | `/requests/` | 列表，支持 plant/status/trigger/change_type/bol_impact/日期/关键字筛选 | 登录 |
| POST | `/requests/` | 创建草稿，自动生成 BCR Code | 申请人 |
| GET/PATCH | `/requests/{id}/` | 详情 / 编辑草稿 | 本人且 DRAFT/REJECTED |
| DELETE | `/requests/{id}/` | 管理员删除（建议仅测试环境） | ADMIN |
| POST | `/requests/{id}/submit/` | 提交，抓取 Before 快照 | 申请人 |
| POST | `/requests/{id}/me-approve/` | ME 审批通过 | ME_MGR |
| POST | `/requests/{id}/me-reject/` | ME 驳回，comment 必填 | ME_MGR |
| POST | `/requests/{id}/cmc-approve/` | CMC 审批通过 | CMC_BOL/AME |
| POST | `/requests/{id}/cmc-reject/` | CMC 驳回 | CMC_BOL/AME |
| POST | `/requests/{id}/after-data/` | 提交变更后资料，抓取 After 快照、算 ΔBOL | 申请人 |
| POST | `/requests/{id}/final-approve/` | 终审通过，关闭并报送 | CMC_BOL/AME |
| POST | `/requests/{id}/final-reject/` | 终审驳回 | CMC_BOL/AME |
| POST | `/requests/{id}/cancel/` | 软取消 | 申请人/ADMIN |
| POST | `/requests/{id}/reopen/` | 重开 | CMC/ADMIN |
| GET | `/requests/{id}/timeline/` | 审批与操作时间线 | 登录 |
| GET/POST | `/requests/{id}/attachments/` | 附件列表 / 上传 | 登录/申请人 |
| GET | `/attachments/{aid}/download/` | 鉴权下载 | 登录 |
| GET | `/bol-lookup/` | 按项目/工艺/产线抓取最新 Approved BOL | 登录 |
| GET | `/bol-versions/` | 可选 BOL 版本列表 | 登录 |
| GET | `/next-code/` | 编号预览（不占用序列） | 申请人 |
| GET | `/options/` | 工厂/类型/BOL影响等选项 | 登录 |
| GET | `/search-programs/` | 项目检索（cbco_records） | 登录 |
| GET | `/stats/` | 看板统计 | 登录 |
| GET | `/export/` | 导出 Excel（兼容 BCM 模板列） | 登录/ADMIN |
| GET/POST/PATCH | `/approvers/` | 审批人配置 | ADMIN |
| GET | `/history/` | 历史高 BOL 记录只读 | 登录 |

错误约定：状态冲突返回 `409` + `allowed_actions`；权限不足 `403`；审批人未配置 `422` + 明确原因。

### 3.10 前端设计

**路由与导航**

- `/bcr`：列表与看板（替换 `/tracking`）；
- `/bcr/create`：新建向导；
- `/bcr/{id}`：详情与审批；
- `/bcr/settings`：审批人配置（ADMIN）；
- `/bcr/history`：历史高 BOL 记录（只读）。
- 门户 `HomeView` 卡片：标题“BOL 变更”，副标题“变更登记 · BOL 影响评估 · 两级审批 · 闭环报送”，图标沿用或替换为变更类图标。

**列表页 `/bcr`**

- 顶部 KPI：本月新增、待我审批、BOL 增加项数、累计 ΔBOL、年化成本影响；
- 标签页：全部 / 我的申请 / 待我审批；
- 筛选：工厂、状态、触发源、变更类型、BOL 影响、日期区间、项目编号；
- 表格列：BCR Code、工厂、项目、触发源、变更类型、费用承担、BOL 影响、ΔBOL、状态、申请人、当前审批人、提交日期；
- 行操作：查看、审批、编辑（草稿/驳回）、取消；
- 图表：状态漏斗、工厂分布、月度趋势、Top ΔBOL（复用 `ChartCard`/`echartsTheme`）。

**新建向导 `/bcr/create`（三步）**

1. 基本信息：BCR Code 实时预览、工厂、项目（自动补全）、产线、工艺、触发源、ECR 编号（ECR 时必填）、费用承担、变更类型、触发源联系人邮箱；
2. 变更说明与作业分析：5W 背景、操作变化、额外动作、更优方式、非瓶颈工位可行性、BOL 影响判定；
3. BOL 数据与附件：
   - Before 区：只读展示，提交时自动抓取；
   - After 区（BOL 影响=YES）：选择 BOL 版本，自动回填 CT/HC/BOL，展示 ΔBOL；
   - 无影响区：录入新增工时/件，自动算年化工时与成本；
   - MSD 上传（影响 BOL 时必填）、Action、责任人、目标日期；
   - 保存草稿 / 提交。

**详情页 `/bcr/{id}`**

- 头部：BCR Code、状态标签、审批进度条（提交 → ME → CMC → 资料 → 终审）、当前审批人；
- 分区：基本信息、变更说明、作业分析、BOL 影响、Before/After 对比表、附件、Action、审批时间线；
- 底部操作栏按状态与角色渲染：提交、通过、驳回、提交资料、取消、重开、导出 PDF；
- 审批弹窗：突出 Before/After、ΔBOL、MSD 下载/预览、意见输入（驳回必填）。

**配置页 `/bcr/settings`**

- 按工厂配置 ME_MGR；全中国区配置 CMC_BOL/CMC_AME；
- 显示员工姓名、邮箱、启用状态；禁止未配置状态下上线。

### 3.11 报表与看板

- BCR 列表 Excel 导出，列结构兼容 `BCM Tracking List` 的 ECR Tracking List；
- 月度 BOL 变更汇总：按工厂/变更类型/BOL 影响统计数量与 ΔBOL；
- BOL 增加报送：终审通过后向触发源发送摘要 + Excel；
- 并入现有周二改善报告：新增“本周 BOL 变更”章节（可选）；
- 分析中心可选增加 BCR 与 QWS/预算的联动对比（后续阶段）。

### 3.12 历史数据与兼容策略

| 数据 | 策略 |
|---|---|
| 现有 `HighBolTracking` / `ImprovementLog` | 保留原表与原 API；新入口不再新建；提供 `/bcr/history` 只读查询与导出 |
| 现有状态 | 不映射到 BCR 审批状态，避免语义失真 |
| BCR 产生的 BOL 增加 | 可选自动创建 `HighBolTracking`（OPEN），负责人=BCR owner，备注关联 BCR Code |
| FineReport BCR 历史数据 | 若可访问其库表，提供一次性只读导入/归档；否则仅保留链接（见 §7） |
| 路由兼容 | `/tracking` 301/前端重定向到 `/bcr`，避免书签失效 |

---

## 4. 功能设计（按角色）

### 4.1 申请人

- 创建 BCR：自动编号、项目自动补全、工厂/费用承担/变更类型选择、5W 与作业分析；
- BOL 影响判定：不影响时录新增工时；影响时上传 MSD、等待 BOL 系统更新后录入版本并抓取 After 数据；
- 查看本人单据与审批进度；驳回后修改重提或结束；
- 接收每一环节邮件；终审后可导出 PDF/Excel。

### 4.2 ME 经理

- 收到提交邮件，进入审批页；
- 查看变更背景、作业分析、MSD、Before BOL；
- 通过 → 流转 CMC；驳回 → 必填原因，退回申请人；
- 仅能审批本工厂单据（按配置）。

### 4.3 CMC BOL / AME

- 收到 ME 通过邮件，审批变更合理性与 MSD；
- BOL 增加时以 AME 角色审批；
- 审批通过后通知申请人提交变更后资料；
- 终审 Before/After 与 ΔBOL，通过后关闭并触发报送；
- 可重开已关闭单据（留痕）。

### 4.4 管理员

- 维护审批人配置（工厂 ME、CMC BOL/AME）；
- 维护工时单价等参数（可选配置表）；
- 导出全量数据、重发失败邮件、查看审计日志；
- 不提供业务硬删除。

### 4.5 看板与报表

- BCR 状态漏斗、工厂/类型分布、月度趋势、Top BOL 增加项目；
- 累计 BOL 增加与年化成本影响；
- 待审批超期提醒（可选，接入定时任务）。

### 4.6 验收标准（建议）

1. 编号：连续创建 3 条同 prefix 单据，编号为 001/002/003；并发创建不重号；跨工厂/费用承担/ECR 组合前缀正确；CJ 生成 CC。
2. 审批：ME → CMC → 资料 → 终审全链路可流转；每步收到邮件；驳回必填原因；驳回后可重提回到正确阶段。
3. BOL：Before 提交时自动抓取最新 Approved；After 可选版本并自动回填；ΔBOL 与成本自动计算且不可手工覆盖。
4. 附件：MSD 上传、鉴权下载、重传版本可追溯；BOL 影响=YES 时未上传不能提交。
5. 报送：终审通过后触发源收到 BOL 增加邮件与 Excel；失败可在日志中重发。
6. 权限：非审批人无法审批；跨工厂 ME 无法审批他厂；游客不可见 BCR；普通用户不能删除。
7. 审计：时间线完整记录创建、提交、每次审批、驳回、资料提交、关闭、重开、取消。
8. 兼容：历史高 BOL 记录可查询；`/tracking` 正确跳转 `/bcr`。

---

## 5. 非功能设计

| 维度 | 设计 |
|---|---|
| 数据一致性 | 编号行锁 + 唯一索引；状态迁移在事务内完成；日志与状态同事务写入 |
| 审计合规 | 审批日志只追加；软取消；快照字段不可变；记录操作人与时间 |
| 安全 | 服务端状态守卫；对象级审批权限；附件鉴权下载；文件名清洗；上传白名单与大小限制 |
| 性能 | 列表分页（沿用 50/页）；索引：`bcr_code` 唯一、`status`、`plant`、`program_code`、`created_at`、审批人配置 `(plant, role_type)` |
| 可用性 | 邮件失败不回滚业务；提供重发；BOL 系统不可读时阻断提交并给出明确提示，不静默填 0 |
| 部署 | 新增迁移在 CMC 库；media 目录外部可写；生产 SPA 路由新增 `/bcr` 回退；PyInstaller 打包包含新应用与静态资源 |
| 可维护性 | 业务规则集中在 service 层；状态常量与角色常量单点定义；不引入第三方 BPM |
| 兼容性 | 不改 HRDB；不改现有 tracking 表结构；新增独立表，可回滚 |

---

## 6. 实施计划（建议）

| 阶段 | 内容 | 交付物 | 预估 |
|---|---|---|---|
| P0 基线修复 | 恢复/合并 SSO 改造；补齐 settings、前端 api/router；新增 MEDIA 配置；确认邮件与外部链接可用 | 可运行基线 | 3–5 天 |
| P1 BCR 核心 | `apps/bcr` 模型与迁移；编号服务；创建/编辑/列表/详情；提交 + Before 抓取；ME/CMC 审批；审批日志；权限类；邮件通知 | 可完成“创建 → 两级审批” | 10–15 天 |
| P2 变更后闭环 | After 资料提交；BOL 版本选择与抓取；ΔBOL/成本；MSD 附件；终审；关闭；BOL 报送；邮件日志与重发 | 全流程可用 | 7–10 天 |
| P3 报表与上线 | 看板/统计；Excel 导出；历史记录入口；`/tracking` 重定向；UAT；培训；打包部署 | 上线版本 | 5–7 天 |

合计约 4–6 周（1 名后端 + 1 名前端，或 1 名全栈适当延长）。不含 FineReport 历史数据导入与 ECR 系统对接。

---

## 7. 风险与待评审决策点

### 7.1 风险

| 风险 | 影响 | 缓解 |
|---|---|---|
| 工作区基线缺失 | 无法开发/验证 | 先恢复 HEAD 或完成 SSO 合并，纳入 P0  gate |
| 审批角色未定义 | 流程无法上线 | 上线前完成 `BcrApproverConfig` 初始化并提供配置页 |
| HRDB 数据质量（项目编码变体/多版本/缺 QWS） | 抓取失败或错配 | 精确匹配 + 明确阻断；提供手工补录与原因字段（需确认） |
| 编号 999 溢出 | 新单无法创建 | 监控告警；提前确认扩展规则 |
| 邮件服务器/网络 | 审批通知不到位 | 邮件日志 + 重发 + 页面待办作为兜底 |
| MSD 文件合规与备份 | 审计缺失 | 白名单、大小限制、统一备份、鉴权下载 |
| BOL 系统在 BCR 关闭后再次变更 | 快照与现状不一致 | 保留版本快照；可重开并重新抓取 |
| PyInstaller 下 media 不可写 | 上传失败 | 明确外部 media 路径并做启动自检 |

### 7.2 待评审决策点

1. **审批角色**：ME 经理、CMC BOL 负责人、CMC AME 是三个独立角色还是后两者同一人？BOL 增加时是否必须 AME，减少/持平时是否只需 CMC BOL？
2. **BOL Tracking 是否纳入 BCR**：新项目未达 QWS 的事项是否也生成 N 开头 BCR，还是继续只走改善跟踪？
3. **编号口径**：是否确认按 `E/N + C/I + 工厂` 永久递增、不按年度重置？999 之后是否允许第 5–7 位扩展或改 8 位？
4. **工厂代码**：系统内部 `CJ` 对外统一显示/编码为 `CC` 是否可接受？还是全面把 `CJ` 改为 `CC`？
5. **Before 取数口径**：取“最新 Approved”还是“与 QWS 同版本/指定版本”？同一项目多产线/多工艺时按什么键匹配？
6. **新增制造工时口径**：无 BOL 影响时是录“每件新增分钟”还是“年度新增小时”？工时单价按工厂/年度配置还是每次手填？
7. **MSD 规范**：是否有强制文件名规则、模板、有效期？单文件大小上限 50 MB 是否合适？
8. **重提规则**：终审驳回后是回到终审、回到资料提交，还是必须重新走 ME/CMC 全流程？
9. **报送对象与格式**：触发源联系人是 ECR 发起人还是固定邮箱？报送是邮件正文、Excel 附件还是两者？
10. **历史数据**：FineReport BCR 历史数据能否提供库表/导出？现有高 BOL 记录是否需要迁入 BCR，还是只读保留？
11. **ECR 集成**：ECR 编号是否手工录入即可，还是需要对接 ECR 系统校验/自动带出？
12. **删除与合规**：是否同意取消“硬删除”，统一改为软取消 + 审计？是否需要电子签核或审计导出？

---

## 附录 A 需求溯源

| 需求点 | 来源 |
|---|---|
| 背景、目标、纳入范围、编号规则、工厂、BOL Version、AME 审批 | `项目立项报告-中国区BOL变更管理_BCR.pdf` / `.docx` §项目背景/目标/内容/系统功能要求 |
| 端到端流程与分支（ECR/过程变更、BOL 影响、MSD、BOL 更新、报送、完结） | `BCR(BOL+Change+Request)+Process.png` |
| Before/After 字段、MSD、Action、Status；ECR/BOL 两类清单 | `BCM Tracking List v01 20251015.xlsx`（ECR tracking list / BOL tracking list） |
| 创建、ME 审批、CMC 审批、资料提交、终审、查看/删除权限 | `中国区BCR系统结项汇总报告_20251029_v01.pptx` slide 1–8 |

## 附录 B 对现有代码的改造清单

| 对象 | 动作 |
|---|---|
| `backend/apps/tracking/models.py` | 保留；新增 `BcrRequest.followup_tracking` 关联；不修改现有字段 |
| `backend/apps/tracking/views.py` | 保留；新增只读历史入口所需接口（或由 bcr 直接查询） |
| `backend/apps/bcr/*` | 新增应用：models / serializers / views / urls / services / migrations / admin |
| `backend/bol_platform/settings.py` | 新增 `bcr` 到 `INSTALLED_APPS`；新增 `MEDIA_ROOT/MEDIA_URL` |
| `backend/bol_platform/urls.py` | 新增 `path('api/bcr/', include('apps.bcr.urls'))` |
| `backend/bol_platform/db_router.py` | `bcr` 走 default（CMC），无需改路由规则 |
| `frontend/src/api/index.js` | 新增 `bcrApi` |
| `frontend/src/router/index.js` | `/tracking` → `/bcr`，新增 create/detail/settings/history |
| `frontend/src/views/TrackingView.vue` | 保留为历史只读或重命名 `TrackingHistoryView.vue`；新建 `BcrView.vue` / `BcrCreateView.vue` / `BcrDetailView.vue` |
| `frontend/src/views/HomeView.vue` | 模块卡片更名与描述更新 |
| 部署脚本/打包 | 新增 media 目录、迁移、前端构建产物 |
