# IE 改善平台接入统一身份认证（Keycloak SSO）操作手册

> 面向对象：不熟悉 Keycloak / IIS 的运维人员。每一步均给出操作位置、可复制命令、成功判断标准与失败排查方向。
> 编写口径：按执行顺序组织；同一事实只说明一次；无法预先确定的内容统一标注「需现场确认」，并附核查命令，汇总见附录 A。

---

## 0. 目标与原理（只读一遍）

- 现状：Keycloak（`https://iame.ap.inalfa.local:8443`，realm `inalfa`）是唯一认证中枢，MSIA（:8078）、BOL（:8090）、Capacity（:8000）均为其 OIDC client；Keycloak 通过 alias 为 `oidc` 的 Identity Provider 上联微软云 Entra ID，实现微软账号登录。
- 本次目标：IE 改善平台（后端 NestJS `127.0.0.1:3001` + 前端 React SPA）作为第 4 个应用接入。**平台代码不改动**，只做三件事：
  1. Keycloak 新建 client（`ie-platform`）+ 准入组（`/app-ie`）；
  2. IE 平台 `.env` 增加OIDC 配置 + 服务级证书信任环境变量；
  3. IIS 新增 HTTPS 端口 `8091` 并反代到 `127.0.0.1:3001`。
- 平台自带 OIDC 模块（v3.57 起：`auth/oidc/`、`t_sso_*` 身份映射表、前端 `OidcCallbackPage`），登录令牌始终由 Keycloak 签发，微软云认证由 broker 自动完成。

### 端口规划表（先看一遍，后面不再解释）

| 端口 | 用途 | 状态 |
|---|---|---|
| 8443 | Keycloak（HTTPS） | 已占用 |
| 8078 / 8090 / 8000 | MSIA / BOL / Capacity | 已占用 |
| 3001 | IE 平台后端（仅回环监听） | 已占用 |
| **8091** | IE 平台 IIS HTTPS 入口 | **本次新增** |

---

## 1. 开工前准备

### 1.1 环境健康核对（只读，不做任何修改）

操作位置：IE 平台所在服务器 PowerShell（管理员）。

```powershell
# Keycloak realm 可达性（预期 HTTP 200，返回 JSON）
Invoke-WebRequest "https://iame.ap.inalfa.local:8443/realms/inalfa/.well-known/openid-configuration" -UseBasicParsing | Select-Object StatusCode
```

- 成功判断：`StatusCode 200`。
- 失败排查：先确认 Keycloak 服务在运行（服务管理器查看 Keycloak 服务状态），再检查本机对 `iame.ap.inalfa.local:8443` 的证书信任；**未通过不得开工**。

```powershell
# 8091 端口未被占用（预期无输出）
netstat -ano | findstr ":8091"
```

- 失败排查：若有输出，说明 8091 被占用，另选空闲端口并全文同步替换本手册中的 8091。

### 1.2 五项现场确认（每项先跑核查命令，把结果填进附录 A，再继续第 2 章）

| # | 确认项 | 核查命令 / 位置 | 影响 |
|---|---|---|---|
| 1 | IE 平台 OIDC 配置键名与格式 | `Select-String -Path <平台仓库>\app\api\src\core\config\configuration.ts -Pattern "OIDC"` | 决定 3.1 节 `.env` 键名 |
| 2 | OIDC 回调路径与 redirect URI 口径 | 通读 `<平台仓库>\docs\identity\SSO-INTEGRATION-PLAN.md` | 决定 Keycloak `Valid Redirect URIs` 逐字值（含尾斜杠） |
| 3 | Node 进程常驻方式（NSSM / pm2 / 计划任务） | `Get-CimInstance Win32_Service | Where-Object { $_.PathName -match "node|pm2" }` | 决定 3.2 节环境变量写入方式与重启方式 |
| 4 | 平台是否内置组校验（类似 Capacity 的 `OIDC_REQUIRE_GROUP`） | `Select-String -Path <平台仓库>\app\api\src -Pattern "REQUIRED_GROUP|require_group|groups"`（递归） | 决定 2.3 节组校验落点 |
| 5 | 平台账号口径（本地 `t_user` + `t_sso_*` 映射的匹配键） | SSO-INTEGRATION-PLAN.md 中 sso-identity 一节 | 决定首次登录建档与 Entra 邮箱账号口径是否兼容 |

> 以上任何一项不确定时，停留在该节并把问题记录在附录 A，**不要凭猜测填写配置**。

---

## 2. Keycloak 侧配置（管理控制台操作）

操作位置：浏览器打开 `https://iame.ap.inalfa.local:8443` → Administration Console → 左上角切换到 realm **inalfa**。

### 2.1 新建 client

操作位置：Manage → Clients → **Create client**。逐项填写：

| 配置项 | 值 |
|---|---|
| Client type | OpenID Connect |
| Client ID | `ie-platform` |
| Client authentication | **On**（confidential，后端换码必须） |
| Standard flow | On；Direct access grants | Off |
| Authentication flow | 仅 Standard 勾选 |

创建后进入 Settings 页继续：

- **Valid Redirect URIs**：填 1.2-#2 确认出的精确值（形如 `https://iame.ap.inalfa.local:8091/`）。禁止通配符 `*`；必须与平台回调地址逐字完全一致，含尾斜杠。
- **Valid post logout redirect URIs**：同样精确填写（可与上相同）。**此项必须配置**，遗漏会导致登录后退出报 `Invalid redirect uri`。
- Web Origins：仅当 1.2-#5 确认为「前端直连 Keycloak 换码」时才填 `https://iame.ap.inalfa.local:8091`；后端换码模式留空。

- 成功判断：Credentials 页能复制到 **Client Secret**（复制后立即记入附录 A，secret 禁止写入任何文档）。
- 失败排查：保存后若提示 redirect URI 格式错误，逐字符核对（大小写、尾斜杠、端口）。

### 2.2 新建准入组 `/app-ie`

操作位置：Manage → Groups → **Create group**：Name 填 `app-ie`，**不选任何父组**（必须为顶层组，禁止嵌套，否则按嵌套组匹配会出现应用侧 403）。

- 成功判断：组列表出现路径为 `/app-ie` 的顶层组。

### 2.3 给 client 添加 groups 声明（应用判定准入的依据）

操作位置：Clients → `ie-platform` → Client scopes → `ie-platform-dedicated` → Add mapper → **By configuration → Group Membership**：

| 配置项 | 值 |
|---|---|
| Name | `groups` |
| Token Claim Name | `groups` |
| Full group path | **Off** |
| Add to ID token / access token / userinfo | 三项均 **On** |

- 成功判断：第 5.4 节验证时令牌中能解出 `groups` 数组。

### 2.4 向 `/app-ie` 拉入用户（按现场账号口径二选一）

- 口径 A（中央表/工号口径仍在维护）：用现有批量脚本，先演练后执行：

```powershell
cd <统一身份认证仓库>\scripts\powershell
powershell -ExecutionPolicy Bypass -File .\assign_groups_from_ledger.ps1 -GroupPath /app-ie -EmployeeNos "工号1,工号2" -DryRun
# DryRun 结果核对无误后，去掉 -DryRun 正式执行；按提示输入 kcadmin 凭据
```

- 口径 B（已切换 Entra 邮箱账号口径，中央表同步通道已停用）：控制台 Groups → `app-ie` → **Add member**，按用户名搜索逐个添加。
- 成功判断：脚本输出「新增 / 已在组 / 未找到」三类统计；未找到清单单独核对。
- 失败排查：`-GroupPath` 校验失败退出码 2 → 检查组是否顶层、是否同名嵌套；退出码 3 → 认证或 API 致命错误，核对 kcadmin 凭据。

---

## 3. IE 平台应用侧配置

### 3.1 修改 `.env`（先备份再改）

操作位置：平台后端 `.env` 所在目录（按 1.2-#3 确认的部署形态定位）。

```powershell
Copy-Item .\.env ".\.env.bak_$(Get-Date -Format yyyyMMdd_HHmmss)"
```

按下表追加/修改配置，**键名以 1.2-#1 确认结果为准**，下表仅为含义对照：

| 含义 | 值 |
|---|---|
| Issuer | `https://iame.ap.inalfa.local:8443/realms/inalfa` |
| Client ID | `ie-platform` |
| Client Secret | 现场从 Keycloak Credentials 页复制，**禁止写入本文档** |
| Redirect URI | 与 2.1 节 Valid Redirect URIs 逐字一致 |
| 可信代理 | `127.0.0.1`（平台已有 `TRUSTED_PROXIES`，核对即可） |

- 成功判断：平台自己的配置校验/启动日志无 OIDC 配置报错。
- 失败排查：值不得含反引号或首尾多余字符（Capacity 同类问题的教训），修改后逐行检查。

### 3.2 配置 Node 证书信任（**与前三套系统的关键差异**）

前三套系统用 `SSL_CERT_FILE` 是 Python/JVM 的机制，**Node.js 不读它**。IE 平台必须使用：

```
NODE_EXTRA_CA_CERTS=C:\certs\ca-bundle.pem
```

写入方式按 1.2-#3 确认的常驻方式执行：

- NSSM 服务：沿用 `register-services-nssm.ps1 -Action SetEnv`（如需新增 App 代号，先在脚本中登记）；
- pm2 / 其他：把该键写入对应启动环境（pm2 ecosystem 文件或启动脚本），**不要依赖交互式终端变量**。

- 成功判断：3.3 重启后平台日志能完成 OIDC discovery（出现 issuer 相关正常输出，无证书报错）。
- 失败排查：报 `CERTIFICATE_VERIFY_FAILED` / `UNABLE_TO_VERIFY_LEAF_SIGNATURE` → 环境变量未生效（服务级变量必须重启服务才生效）；确认 `C:\certs\ca-bundle.pem` 存在且含完整链。

### 3.3 重启后端服务

按 1.2-#3 确认的方式重启（NSSM 服务用服务管理器重启对应服务）。

- 成功判断：`netstat -ano | findstr ":3001"` 仍为 LISTENING；日志无 OIDC 初始化错误。
- 失败排查：日志有 OIDC 相关输出是接入生效的判据（以日志为准，不以配置文件内容为准）；完全无输出 → 确认改的是运行实例实际加载的那份 `.env`。

---

## 4. IIS 侧配置（新增 8091 HTTPS 入口）

前提：IE 平台既有 IIS 站点已按平台部署文档就绪（静态 SPA + `/api` 反代 `127.0.0.1:3001`，ARR 已装、URL Rewrite 规则已配、`X-Real-IP` 已覆写）。本节只**新增** HTTPS 绑定，不动既有规则。

操作位置：IE 平台服务器 PowerShell（管理员）。`<站点名>` 替换为 1.2-#3 核对出的实际站点名。

```powershell
Import-Module WebAdministration
# 1) 新增 HTTPS 绑定
New-WebBinding -Name "<站点名>" -Protocol https -Port 8091 -HostHeader "iame.ap.inalfa.local" -SslFlags 0
# 2) 挂统一证书（与 MSIA/BOL/Capacity 同一张）
(Get-WebBinding -Name "<站点名>" | Where-Object protocol -eq "https").AddSslCertificate("A1FC2947BADE887B00E6C0BF4CC0E6FA7D59AC0A","my")
```

- 成功判断：
  - `netstat -ano | findstr ":8091"` 显示 LISTENING；
  - 客户端浏览器访问 `https://iame.ap.inalfa.local:8091` 能打开 SPA 且**无证书告警**。
- 失败排查：
  - 绑定冲突 → 8091 被 1.1 节遗漏的进程占用；
  - 证书告警 → 指纹输错或证书不含 `iame.ap.inalfa.local` SAN（本指纹不含 IP 属预期）；
  - 修改后务必确认**同一主机名下没有 http/https 混用入口**，浏览器书签统一指向 https。

---

## 5. 端到端验证（先验后放，测试账号先行）

> 用测试账号（如 `ligu`）先完成全部验证并加入 `/app-ie` 组后，再推广其他用户。

| # | 验证项 | 操作 | 成功判断 | 失败排查 |
|---|---|---|---|---|
| 5.1 | 回调配置一致 | 对比 Keycloak client 的 Redirect URIs 与 `.env` | 逐字一致（含尾斜杠） | 见 6 号故障表 |
| 5.2 | 登录链路 | 浏览器访问 `https://iame.ap.inalfa.local:8091` → 点登录（必要时 URL 加 `kc_idp_hint=oidc` 直达微软登录页）→ 完成微软认证 | 回到平台且已登录；Keycloak 端 Events 里出现该用户登录事件 | 见故障表 1/2/3 |
| 5.3 | 身份映射 | 核对平台 `t_sso_*` 是否按 1.2-#5 确认的匹配键建档 | 新增映射记录，字段符合 SSO-INTEGRATION-PLAN.md 口径 | 匹配键与 `preferred_username` 口径不符 → 回 1.2-#5 重新确认 |
| 5.4 | 组声明 | 解码登录令牌（jwt.io 或平台日志） | `groups` 含 `app-ie` | 空 → 检查 2.3 mapper 与 2.4 加组成员 |
| 5.5 | 准入拒绝 | 用**未加组**用户登录 | 被拒（平台内置组校验时 403） | 若平台无内置校验（1.2-#4 结果为否），本项改为「记录为待办」，组暂作台账，不得虚构拒绝效果 |
| 5.6 | 退出登录 | 平台内点退出 | 正常登出无 `Invalid redirect uri` | post logout URIs 未配 → 回 2.1 |

---

## 6. 常见故障排查表

| # | 症状 | 优先排查 | 命令/位置 |
|---|---|---|---|
| 1 | `CERTIFICATE_VERIFY_FAILED` / Node 证书错误 | `NODE_EXTRA_CA_CERTS` 是否写入服务环境变量并已重启 | `Get-ItemProperty` 或 NSSM `Dump` 查看服务环境；核对 `C:\certs\ca-bundle.pem` |
| 2 | Keycloak 报 `Invalid parameter: redirect_uri` | 两处 redirect URI 逐字比对 | Keycloak client Settings + 平台 `.env`，含尾斜杠、大小写、端口 |
| 3 | `Invalid client` / `invalid_client` | Client Secret 复制错误或带空白 | Keycloak Credentials 页重新复制粘贴 |
| 4 | 令牌无 `groups` | mapper 未加或加错 scope | 2.3 节逐项核对；用户是否真的在组 |
| 5 | 登录后 403 | **先查组，再查证书**（与 Capacity 同口径） | 2.4 组成员；再查 1 号证书问题 |
| 6 | 8091 打不开 | 绑定/防火墙/端口占用 | `netstat -ano | findstr ":8091"`、防火墙入站规则、IIS 绑定列表 |
| 7 | 静态页开但登录/接口异常 | ARR 反代上游写法 | 上游必须 `http://127.0.0.1:3001`，禁止 `localhost` |

---

## 7. 回滚方案

### 7.1 开工前备份清单（第 2~4 章动改前完成）

| 备份对象 | 方式 |
|---|---|
| 平台 `.env` | 3.1 节带时间戳 Copy-Item |
| Keycloak client 配置 | client 页 Export（或截图记录 Settings 全部字段原值） |
| IIS 配置 | `%windir%\system32\inetsrv\appcmd list site "站点名" /config` 输出存档 |

### 7.2 回滚动作（按顺序执行）

1. Keycloak：Clients → `ie-platform` → **删除**（或先 Settings 里临时停用观察）；
2. 平台：用备份 `.env` 覆盖回滚，重启后端服务；
3. IIS：移除 8091 绑定：

```powershell
Get-WebBinding -Name "<站点名>" | Where-Object { $_.protocol -eq "https" -and $_.bindingInformation -like "*8091*" } | Remove-WebBinding
```

4. 验证：平台回到接入前状态（原入口可访问、登录按原方式），Keycloak 无残留 client。
- 判定标准：上述四步全部完成后，5.2 节登录链路不再经 Keycloak，原登录入口行为与接入前一致。

---

## 附录 A：现场确认记录表（开工时填写）

| # | 确认项 | 核查结果 | 结论（填入对应章节） |
|---|---|---|---|
| 1 | OIDC 配置键名（configuration.ts） | | 3.1 |
| 2 | 回调路径 / redirect URI 精确值 | | 2.1 |
| 3 | Node 常驻方式（NSSM/pm2/计划任务） | | 3.2 / 3.3 |
| 4 | 平台是否内置组校验 | | 2.3 / 5.5 |
| 5 | sso-identity 匹配键口径 | | 5.3 |
| 6 | Client Secret | 仅现场临时粘贴，不落盘 | 3.1 |

## 附录 B：本次新增信息速查

| 项 | 值 |
|---|---|
| Client ID | `ie-platform` |
| Issuer | `https://iame.ap.inalfa.local:8443/realms/inalfa` |
| 准入组 | `/app-ie`（顶层） |
| 新 HTTPS 端口 | `8091` |
| 证书指纹 | `A1FC2947BADE887B00E6C0BF4CC0E6FA7D59AC0A` |
| Node 证书信任变量 | `NODE_EXTRA_CA_CERTS=C:\certs\ca-bundle.pem` |
| 反代上游 | `http://127.0.0.1:3001`（仅回环） |
