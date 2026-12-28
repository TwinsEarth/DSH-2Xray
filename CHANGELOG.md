# Changelog

## 1.2.3 — 2026-12-28

### npm Trusted Publishing（GitHub Actions OIDC）验证版

- **发布认证切换为 npm Trusted Publishing**：`.github/workflows/release.yml` 移除长期 token 依赖，
  由 GitHub Actions OIDC（`permissions.id-token: write`）向 npm 交换短生命周期发布令牌；
  发布前显式升级 npm CLI 到 `^11.5.1`（最低要求 11.5.1）。
- **避免 `.npmrc` 占位符阻断 OIDC**：`actions/setup-node` 不再设置 `registry-url`，防止生成
  `_authToken=${NODE_AUTH_TOKEN}` 占位符被 npm 当成已配置认证而跳过 OIDC；发布仍走默认
  `https://registry.npmjs.org`，并自动生成 provenance（无需 `--provenance`）。
- **版本元数据同步**：`package.json`、`chrome-extension/manifest.json`、`market/index.json`、
  README 资产名与 healthz 示例统一为 `1.2.3`；功能与兼容性同 1.1.1
  （DSH `>=0.4.0-rc.1`；Node `^24.22.3 || >=26.13.1`）。
- **发布自检新增可信发布门禁**：`scripts/release-check.mjs` 校验 `id-token: write`、npm 升级步骤、
  `npm publish` 且工作流不含长期 token 或 `registry-url` 占位符。

## 1.1.1 — 2026-12-28

### 全面适配 DSH 0.4.0-rc.1

- **声明式版本门推进**：`engines.dsh` 提升到 `>=0.4.0-rc.1`；`engines.node` 对齐 DSH 0.4.0 的
  `^24.22.3 || >=26.13.1`；市场索引同步声明同一范围。
- **对 0.4.0-rc.1 发布树逐项复验**（`@deepseek-ai/dsh@0.4.0-rc.1` + 全量依赖，非 fake ctx）：
  cordis 4.3.x fiber 挂载/卸载、schemastery 3.21.0 settings schema、`cordis-plugin-include` 1.3.0 的
  `applyEntryPatches`（返回 `{ data, index }`）、`connection.fetch` 4 条路由注册/释放、`defineTool` 编译 7 个工具、
  `dsh-http-proxy` 的 `installProxyFromEnvironment`/`proxyRouteFor`、`dsh-subprocess-local` 启动规格、
  client bundle 的 `dsh.client` 声明 / 4 个 slot / React 19 运行时。**14/14 compat 探针通过**（新增 React 19 运行时一项）。
- **逐条复核 0.2.2-rc.2 → 0.4.0-rc.1 升级指南**：cordis 4.3 `ctx.on` 选项、关联服务键 `.` → `:`
  （本插件没有关联子服务键）、`timer` → `std:timer`（本插件不注入 timer）、工具执行器改为根注册表
  （本插件只调用 `ctx.tools.register(defineTool(...))`，不引用 `dsh-agent-tool-presentation`，不读 `ctx.tools.get()`）、
  React 19 客户端运行时（bundle 只请求 `react`，不使用已移除 API）、`settings.section`/`plugins.item` slot 存续，
  `applyEntryPatches` 新返回形状（探针已改读 `.data`）。插件源码无需改动。
- **真实 DSH 0.4.0-rc.1 CLI 验收**：在独立 `DSH_HOME` 的隔离 `web` profile 中
  `dsh plugin --profile web add <tgz>` 安装成功，`dsh --profile web --dump-config` 输出 `xray-proxy` 行
  （`name: '@twinsearth/dsh-2xray'`，默认 `enabled: false`）。
- 兼容性：DSH >= 0.4.0-rc.1；Node ^24.22.3 || >=26.13.1；Chrome >= 116。配置与 1.0.0 完全一致，升级无需改 profile。
- 单测 **208/208**；兼容探针 **14/14**；发布自检全绿。

## 1.0.0 — 2026-11-12

### 首个稳定版：全面适配 DSH 0.2.2-rc.2

- **声明式 DSH 版本门**：`package.json` 新增 `engines.dsh: ">=0.2.2-rc.2"`。DSH 的 app-boot 与插件管理器会在安装、
  升级、启动前按该范围拒绝不兼容的运行时（`includePrerelease` 语义），不再靠「装上才发现不能用」；市场索引同步声明同一范围。
- **对 0.2.2-rc.2 逐项复验**（真实安装树，非 fake ctx）：插件 fiber 挂载/卸载、settings schema（schemastery 3.19.0：
  `volatile` 路径与默认值）、`cordis.patch.yml` 的 include 应用、`connection.fetch` 四条路由注册与释放、
  `defineTool` 参数编译（7 个工具）、`dsh-http-proxy` 的 `installProxyFromEnvironment`/`proxyRouteFor`、
  `ctx.subprocess` 启动规格校验、client bundle 的 `dsh.client` 声明与 4 个 slot、以及 `main` 侧 `engines.dsh` 门。
  **13/13 compat 探针通过**（rc.1 交付时为 12 项，新增 engines.dsh 门这一项）。
- 复核 0.2.2-rc.1 → rc.2 的升级指南全部条目：本插件不读取 `pluginManager.listBundles()`/`BundleInfo.updatable`
  （自己的更新走 npm registry），没有自定义 Client 浮层覆盖可拖动页头（`window-drag-regions` 仅 macOS 且不适用），
  其余（账号通知、Forge、Session、Terminal、web-search 计费、CUA）均不涉及本插件，无需迁移。
- 兼容性：DSH >= 0.2.2-rc.2；Node >= 24.9.0；Chrome >= 116。配置与 0.9.0 完全一致，升级无需改 profile。
- 单测 **208/208**；发布自检全绿。

## 0.9.0 — 2026-11-11

### 设置页「保存即生效」——修「2Xray 无法激活启动」

0.8.x 所有可编辑字段都是 Schemastery `volatile`：设置页保存只提交值、不重挂 fiber，而插件只在 apply 时读一次配置。
于是「在设置页打开启用」不重启 DSH 就永远不生效；就算重启，如果入站端口撞上另一份 xray（典型是独立版 2Xray 占着
`127.0.0.1:20808`），启动会直接 `failed(port-busy)`，用户看到的就是「无法激活」。0.9.0 把这两条链路一起修好：

- Host 监听 `loader/volatile-update`，用同一份 raw config 重新归一化后应用到运行中的 supervisor：
  - `启用` 关→开：立即启动 xray（写配置 → 端口探测 → 功能探测 → 接管 dispatcher）；开→关：立即停止并恢复原路由；
  - 端口 / 节点 / `takeover` / 路由 / 控制面改动：**热重启子进程**，不重启 DSH；
  - 更新开关、规则数据周期等字段：只刷新状态，不重启。
- 新增 `xray_start` / `xray_stop` / `xray_restart` 工具；`enabled=false` 时返回可读的 `reason` 与 `hint`，不再静默。
- `port-busy` 的 detail 带占用进程的 PID 与镜像名（Windows：`netstat -ano` + `tasklist`；macOS：`lsof`；Linux：`ss`），
  并提示「改 `inbound.port` 保存即生效」。
- 单测 199 → **208/208**：新增 `test/reload.test.js`（reloadPlan 状态映射、applyConfig 的 start / hot-restart / stop /
  再次启动、port-busy 占用者诊断），更新 tools 与 index 用例。

### 兼容性

- DSH >= 0.2.2-rc.1；Node >= 24.9.0；Chrome >= 116。无破坏性配置变更，0.8.x 的 profile 可直接升级。

## 0.8.0 — 2026-11-05

### 二维码导入不再依赖 BarcodeDetector

- DSH 设置页的「本地二维码图片」与「扫描屏幕二维码」改为 **BarcodeDetector → jsQR** 双解码：原生 `BarcodeDetector` 存在时优先使用；不存在（尤其是 Windows Chromium）或原生识别失败时，自动回退到内置 jsQR。
- jsQR（Apache-2.0，256 KB）随 `lib/client.js` 打包，设置页无需打开外部 `tools/scanner.html`，图片和屏幕共享扫码都能直接识别。
- 新增 `test/qr-fallback.test.js`：用仓库内 QR 编码器生成二维码栅格，再由内置 jsQR 解码，验证无 `BarcodeDetector` 的路径。
- 单测 199/199；Chrome 扩展、`tools/scanner.html` 行为不变。

### 兼容性

- DSH >= 0.2.2-rc.1；Node >= 24.9.0；Chrome >= 116。

## 0.7.3 — 2026-11-05

### 全面适配 DSH 0.2.2-rc.1

- 宿主/客户端兼容：对照 DSH 0.2.2-rc.1（cordis 4.1.0、Node 24.21.0、schemastery 3.19.0）逐项验证；`cordis.patch.yml`、`ctx.effect/ctx.inject`、settings schema、client bundle、`connection.fetch`、工具注册、subprocess 均无破坏性变化。
- `engines.node` 提升到 `>=24.9.0`（0.2.2-rc.1 的实际门槛；桌面内置 24.21.0）。
- `/api/xray/healthz` 补 `requestBody: 'buffered'`，与另外三条 API 一致。
- `@deepseek-ai/schemastery` 改为可选 peer（`>=3.18.0 <4`）；schema 不可解析时记录 warning，并按 YAML 配置继续运行。
- 新增 `test/compat/` 12 项真机探针（真实 cordis 4.1 fiber、dsh-http-proxy、subprocess、client-modules、工具 schema）；本机 12/12 通过；没有 DSH 树时整体 skip。
- CI：Node 24 × Ubuntu/Windows/macOS；同时运行 process isolation 与 `--test-isolation=none`；新增 compat 探针 lane。

### 发布流程收紧（0.7.0 教训）

- `release.yml`：tag↔版本断言；缺 `NPM_TOKEN` 且版本未发布时 fail-closed；`npm pack` 先于发布；发布后轮询 `dist-tags.latest`；`--provenance`。
- 可复现产物：`.gitattributes` 固定 LF；扩展/独立版 zip 使用 UTC + `SOURCE_DATE_EPOCH`（tag commit time），同一 tag 两次构建同 SHA。
- `healthz.json` 冻结为 `{ok, service, version}` 三字段（去掉 `releasedAt`），可与 tag 字节复现。
- Release 资产固定为：npm tgz、Chrome zip、standalone zip、`healthz.json`、`SHA256SUMS`；standalone 由 CI 下载并校验官方 Xray 后构建，资产可由 tag 派生。
- `release-check` 增加：tag/版本、engines、可选 peer、compat 探针、`.gitattributes`、healthz `requestBody`、market latest/engines 一致性。

### 2Xray 独立版（Windows，无需 DSH）

- `standalone/windows/`：`install.cmd` + `install.ps1`，支持粘贴 VLESS 链接、生成 Xray 配置、复制内核、创建隐藏登录启动项、启动并做 HTTP 204 探测；`uninstall.ps1` 可停止内核并清理。
- `scripts/build-standalone.mjs`：把 Xray 26.9.30 官方 Windows 二进制、规则数据、安装脚本和 `2xray-chrome-v0.7.3.zip` 打成 `dist/2xray-standalone-win64-v0.7.3.zip`。
- 独立版仅监听 `127.0.0.1:20808`，不改系统代理、不安装服务；默认 `cn-direct` 分流，登录启动项可关闭。
- 第三方许可：Xray-core MPL-2.0 全文与扩展内 qrcode/jsQR 许可写入 `standalone/THIRD-PARTY-NOTICES.txt`。

### 发布修复

- 补发 npm `0.7.0`（此前 GitHub Release 已发但 registry 缺失），随后发布 `0.7.3` 并成为 `latest`；市场 0.7.0/0.7.3 条目均可安装。

### 兼容性

- DSH >= 0.2.2-rc.1；Node >= 24.9.0；Chrome >= 116。
- 旧 DSH（0.2.1 及以前）请使用 0.7.0。

## 0.7.0 — 2026-11-02

### 双版本发布：DSH 插件 + Chrome 扩展

本版本同时发布两个安装形态，共享同一套 VLESS 节点、分流默认值与 Xray 配置语义：

- **DSH 插件** `@twinsearth/dsh-2xray@0.7.0`：托管 xray-core、接管 DSH 进程流量（既有能力）。
- **Chrome 扩展** `2Xray for Chrome 0.7.0`：把 Chrome 流量接到同一本地入站，含三卡片面板、PAC 分流、VLESS 二维码导入与配置生成。

#### Chrome 扩展（首次发布）

- Manifest V3，固定扩展 ID `jcalgojagadmmjeolgahhmhnmhdkecna`，无远程代码、无遥测。
- 三卡片面板：连接状态（延迟/出口 IP/分流模式）、当前 VLESS 节点（REALITY/TLS 字段 + 分享二维码）、路由与最近日志。
- PAC 分流：`global` / `whitelist` / `cn-direct`（`.cn` + 常见国内站点近似）；黑名单永远直连，优先级最高；探测域名强制走代理以反映真实隧道。
- VLESS 链接解析（与插件同语义）、二维码生成、二维码图片 / 摄像头扫码导入；生成独立 xray-core 客户端配置。
- 设置导入导出、定时探测、`Alt+Shift+X` 快捷键、ON/! 徽章；打包产物可复现。
- 真机冒烟修复：移除 Chrome App 专用的 `videoCapture` 清单权限；PAC 严格 ASCII（去除 em dash + `asciiJson` 转义），并新增 PAC 纯 ASCII 断言。
- 扩展源码随 npm 包携带（`chrome-extension/`），Release 同时提供独立 zip。

#### 发布物

- npm：`@twinsearth/dsh-2xray@0.7.0`
- GitHub Release：`.tgz`、`2xray-chrome-v0.7.0.zip`、`healthz.json`、`SHA256SUMS`
- 市场索引：`market/index.json` 增加 0.7.0

#### 兼容性

- DSH >= 0.2.1；Node 22/24 测试矩阵；Chrome >= 116（MV3 service worker + PAC）。
- 扩展与插件版本对齐为 0.7.0，便于双版本排障。

## 0.6.0 — 2026-10-31

### 黑名单支持完整 URL

- 黑名单/白名单条目现在接受完整 URL（如 `https://registry.npmjs.org/`），统一归一为主机名并去重。
- 默认黑名单加入 `https://registry.npmjs.org/`；它与既有 `registry.npmjs.org` 归一为同一主机，只保留一条。
- 新增单测覆盖 URL 归一与去重。

## 0.5.0 — 2026-10-30

### 里程碑：TUN 与全平台依赖

- Windows 内置 `wintun.dll`（0.14.1 x64，GPL-2.0），启用 TUN 时自动复制到 xray 目录，不再依赖 v2rayN。
- macOS/Linux TUN 使用系统 utun/tun，仅需 root；缺核心时按平台自动下载官方 Xray（`.dgst` SHA2-256 校验）。
- 汇总既有能力：全局/国内直连/白名单分流、黑白名单、三卡片面板、设置页 2Xray 标签、链接/二维码导入、更新中心、geodata 72h 自动更新、healthz。
- 无破坏性配置变更；0.4.x 的 profile 可直接升级。

## 0.4.3 — 2026-10-30

### TUN 依赖打包

- 插件自带 `bin/wintun.dll`（Wintun 0.14.1 x64，GPL-2.0 + 许可证/来源说明）；启用 TUN 时自动复制到 xray 目录，无需用户安装 v2rayN。
- macOS/Linux 的 TUN 使用系统 utun/tun，不需要 wintun，仅需 root。
- 新增 `binary.autoInstall`（默认 true）：找不到 xray 时自动下载当前平台官方核心，校验 `.dgst` SHA2-256 后放入数据目录；覆盖 macOS arm64/x64、Linux x64/arm64、Windows。
- release-check 允许 `bin/wintun.dll` 与其许可证，仍禁止提交 xray 可执行文件。

## 0.4.2 — 2026-10-30

### TUN 模式（参考 v2rayN）

- 新增 `tun.enabled`（默认 false）：生成 `protocol: tun` 入站，虚拟网卡接管全机流量，含内置 Chromium 浏览器。
- 顶层 `dns` 使用远程 DoH（1.1.1.1 / dns.google），`protocol: dns` 路由到 `dns-out`，避免本地 DNS 污染。
- 启动前检查：Windows 缺 `wintun.dll` → `tun-wintun-missing`；非管理员 → `tun-admin-required`，均给出可读原因。
- 设置页新增 TUN 开关与说明；状态快照新增 `tun`。
- 配置已用 Xray 26.9.30 `run -test` 验证通过。

## 0.4.1 — 2026-10-30

### 更新

- **更新/geodata 下载改走直连 HTTP**（node:http/https，不经过全局 undici dispatcher）：代理抖动或断开时仍能完成自更新。
- 安装失败时返回 `stage`（download/verify/extract/swap）与真实 `error`，设置页直接显示原因，不再只提示“未知错误”。
- Windows 下插件目录被占用无法 rename 时，回退为逐文件覆盖，避免 EPERM/EBUSY 直接失败。

## 0.4.0 — 2026-10-30

### 默认路由名单

- 默认白名单：github.com、google.com、youtube.com、x.com、facebook.com、api.github.com、raw.githubusercontent.com。
- 默认黑名单：deepseek.com、chat.deepseek.com、api.deepseek.com、download.deepseek.com、api-docs.deepseek.com、platform.deepseek.com、registry.npmjs.org。
- 默认值只影响未显式配置 routing.* 的 profile；已有配置需在设置页更新并重启。

## 0.3.6 — 2026-10-29

### 规则数据

- 自动更新周期从 24h/12h 调整为 **72 小时**：新鲜度阈值与定时检查间隔一致。
- 启动前仍会补缺（缺失时先下载再启动）；更新成功后重启 xray 加载新数据。
- 小于 100KB 的响应仍视为错误页，不覆盖现有文件。
- 设置页文案改为「每 72 小时更新规则数据」。

## 0.3.5 — 2026-10-29

### 规则数据

- 新增 `geodata.autoUpdate`（默认 true）：XTLS 主源 + jsDelivr 回退，下载 `geoip.dat`/`geosite.dat` 并原子替换。
- 首次缺失时在启动前下载；之后每 12 小时检查，更新后调用 `supervisor.restart()` 让 xray 重新加载。
- 小于 100KB 的响应视为错误页，不会覆盖现有文件。
- 设置页新增「每日更新规则数据」勾选框。
- 实测确认 Xray 的顶层 `geodata` 块只被解析、不执行 cron，因此由插件侧实现。

## 0.3.4 — 2026-10-29

### 修复

- 侧边栏标题不再写死「全局代理」：读取 `status.routing.mode`，显示「全局代理 / 国内直连 / 白名单代理」；geodata 缺失降级时追加「已降级全局」。
- 状态卡增加「路由：…」一栏，并同步显示降级原因。
- 状态快照新增 `routing` 字段（mode / whitelist / blacklist）。

## 0.3.3 — 2026-10-29

### 健康检查与发布

- 新增鉴权端点 `GET /api/xray/healthz`：返回 `v0.3.3`、运行状态与路由接管状态。
- Release 增加公开静态资产 `healthz.json`（`version: v0.3.3`），供部署流水线探针使用。
- 包含 0.3.1 的端口护栏与 geodata 降级修复（0.3.2 未单独发布）。

## 0.3.1 — 2026-10-29

### 修复

- **入站端口护栏覆盖所有平台**：`inbound.port < 1024` 或与节点远端端口相同（如 556）时自动回落到 20808 并告警，避免把远端端口当本地监听。
- **geodata 发现扩大**：当内核来自平台包、旁边没有 `geoip.dat`/`geosite.dat` 时，会扫描本机 v2rayN 安装目录并复制到数据目录，再设置 `XRAY_LOCATION_ASSET`。
- **缺 geodata 不再 config-rejected**：cn-direct / geosite 规则缺数据文件时临时降级为 global，代理仍可用；状态新增 `routingFallback` 说明原因。

## 0.3.0 — 2026-10-29

### 更新中心

- 设置页「检测更新 / 立即更新 / 自动更新」：npm registry 检测、sha512 校验、tarball 原子替换、重启生效；自动更新默认关闭。
- Host 鉴权接口 `GET/POST /api/xray/update`，状态并入 `xray_status.update`。

### 分流与内核

- 路由模式 global / cn-direct / whitelist，cn-direct 使用 `IPIfNonMatch` + geodata 自动复制。
- 黑名单最优先并并入 `noProxy`；白名单仅 whitelist 模式生效。
- 按平台内核包（`optionalDependencies`，已发布 win32-x64）+ 官方 zip 构建脚本 + CI workflow。
- macOS 发现路径、特权端口回落、探测 URL 修复。

### 界面

- 三卡片面板、节点切换、日志默认展开、设置页 2Xray 标签页、VLESS 链接/本地二维码/屏幕扫码导入。

## 0.2.10 — 2026-10-29

### 更新

- 设置页新增「检测更新 / 立即更新 / 自动更新」。
- 检测：读取 npm registry 的 `latest` 并做 semver 比较。
- 立即更新：下载 tarball、校验 sha512（或 sha1）、解压并以 rename + 回滚方式替换插件目录；返回「重启 DSH 生效」。
- 自动更新：`updates.auto` 开启后，启动 5 秒检查并安装；默认关闭，不自动重启应用。
- 新增鉴权接口 `GET/POST /api/xray/update`，状态同时出现在 `xray_status.update`。

## 0.2.9 — 2026-10-29

### 内核分发

- 新增按平台拆分的可选内核包（`@twinsearth/dsh-2xray-core-<os>-<arch>`），主包通过 `optionalDependencies` 引用，npm 只装当前平台。
- `resolveBinary()` 新增 `core-package` 来源；未安装时继续回退到插件 `bin/`、数据目录、v2rayN 发现与 PATH。
- 新增 `tools/build-core-packages.mjs`（官方 zip → npm 包）与 `.github/workflows/core-packages.yml`（下载、`.dgst` 校验、发布；无 `NPM_TOKEN` 时只上传 artifact）。

### 验证

- 真机 xray 26.9.30 对 global / cn-direct / whitelist 三种配置执行 `run -test` 全部通过（含 geodata 与 IPIfNonMatch）。

## 0.2.8 — 2026-10-29

### 修复

- `cn-direct` 模式设置 `routing.domainStrategy: IPIfNonMatch`：未被 `geosite:cn` 命中的域名会解析为 IP 再匹配 `geoip:cn`，国内站点不再漏判。
- `XRAY_LOCATION_ASSET` 显式传入 `run` 与 `run -test` 的 spawn 环境：服务启动器会清理环境，之前 geodata 路径可能丢失，导致 `geoip:cn`/`geosite:cn` 静默失效。
- 启动与 `xray_validate_config` 前都先复制 `geoip.dat`/`geosite.dat` 到数据目录；缺失时日志明确告警。

## 0.2.7 — 2026-10-29

### 新增

- **路由模式**：`global` / `cn-direct`（国内 IP、域名直连）/ `whitelist`（仅白名单走 2Xray）。
- **黑白名单**：白名单默认 github.com、google.com、youtube.com、x.com、facebook.com；黑名单默认 deepseek.com、api.deepseek.com。黑名单优先，并并入 `noProxy`。
- **内核安装脚本** `tools/install-xray-core.mjs`：官方 release + `.dgst` SHA2-256 校验 + 解压到数据目录。
- 侧边栏「实时连接信息」默认展开日志。

### 修复

- macOS 自动发现补充 `~/Library/Application Support/v2rayN`、`/Applications` 等路径。
- 路由验证 URL 改为保留域 `dsh-2xray-verify.invalid`，不再被 `noProxy: deepseek.com` 绕过（route-instance-mismatch 根因）。
- 非 Windows 下入站端口 <1024 自动回落到 20808（避免把远端 556 当本地端口导致 EACCES）。

## 0.2.6 — 2026-10-29

### 内置浏览器支持

- 新增 `tools/launch-with-browser-proxy.cmd`：以 `--proxy-server=http://127.0.0.1:20808` 启动 DSH，让内置 Chromium 浏览器也走插件的 xray。
- 设置页与插件页卡片增加说明：Node 插件无法在运行时修改 Chromium 的 session 代理，必须带启动参数重启；系统代理/TUN 是另一条全机路径。
- 保留边界：插件仍只接管 DSH 进程内的 undici fetch。

## 0.2.5 — 2026-10-29

### 修复

- **binary-missing 自动恢复**：未配置 `binary.path` 时，会按 `V2RAYN_HOME/V2RAYN_PATH`、`%LOCALAPPDATA%`、桌面/下载、Program Files、盘符根目录做有界搜索（只进入名字含 v2ray 的目录，3s 预算），识别 v2rayN 7.x 的 `bin/xray/xray.exe` 并直接借用。
- 找不到时错误信息仍列出显式候选与 PATH，便于诊断。

## 0.2.4 — 2026-10-29

### 设置页与导入

- **设置页新增「2Xray」标签页**（`settings.section`）：VLESS 链接输入、本地二维码图片选择、屏幕扫码、启用/takeover/xray 路径/端口，保存后重启生效。
- 插件页卡片 `plugins.item` 的 id 改为 settings namespace（`xray-proxy`），并按页面真实契约使用 `{ state, mutate }`；写冲突（mutate=false）会显式报错，不再假装保存成功。
- 左侧「2Xray」面板保持三卡片（配置/实时信息/状态）。

### 兼容

- 路由直连规则从 `geoip:private` 改为显式私有网段（10/8、172.16/12、192.168/16、127/8、169.254/16、::1、fc00::/7、fe80::/10），不再依赖 xray 二进制旁的 `geoip.dat`——v2rayN 自带的 xray.exe 可 `-test` 通过。

## 0.2.3 — 2026-10-29

### 界面

- 主面板改为三卡片：①当前 VPN 配置（节点下拉、协议/安全/SNI、切换节点）②实时连接信息（运行时长、代理端口、Xray PID、入站类型，日志可折叠）③连接状态（状态点、延迟、出口 IP、节点名）。
- 新增 `POST /api/xray/switch`（鉴权围栏）驱动节点切换；切换依赖控制面与多节点，单节点会返回明确错误。
- 状态快照补充 `inbound`、`uptimeSec`、节点 `security/serverName/flow/network`。

## 0.2.2 — 2026-10-29

### 新增

- **界面三段式重做**：左侧「2Xray」面板改为「当前 VPN 配置 / 实时连接日志 / 状态栏（延迟 · VPN 名称 · 出口 IP）」。
- **设置页卡片**：客户端注册 `plugins.item` 卡片（分享链接、启用、takeover、xray 路径、端口），解决 DSH 不会自动渲染表单的问题；侧边栏面板与设置卡片共用同一配置。
- **Host 状态通道**：`/api/xray/status`（经 `ctx.connection.fetch` 鉴权围栏）返回快照 + 日志环 + 延迟/出口 IP；日志 1000 条环缓冲、按 cursor 增量拉取。
- **延迟/出口探测**：经本地入站 absolute-form 请求，仅接管后运行，30s/10min TTL，单飞。

### 修复

- 功能探测失败不再杀进程：改为 `degraded(probe-failed)`，健康循环重试并自动接管。
- 默认探测目标从 gstatic 改为 `cp.cloudflare.com/generate_204`，避免大陆网络误判。
- `xray_status` 增加 `settingsSchema`，可远程确认宿主是否加载了设置表单 schema。

## 0.2.1 — 2026-10-29

### 修复

- **设置页仍不显示**：Schemastery 改为优先通过 `createRequire(import.meta.url)` / profile 锚点解析文件后动态 import，绕开宿主模块加载器对裸 specifier 的受限解析；加载结果写入 `xray_status.settingsSchema`，可远程确认表单是否具备渲染条件。
- **侧边栏入口优先注册**：先注册 `sidebar.panellist`，再注册主面板；主面板失败不再连带隐藏入口。

## 0.2.0 — 2026-10-29

### 新增

- **插件设置页表单**：导出 Schemastery `Config`，在 DSH 插件页可直接编辑启用开关、vless 分享链接、xray 路径、本地端口、takeover、功能探测与控制面开关；保存后写入 profile patch，重启 DSH 生效。高级配置（`nodes`、`routing`、`noProxy` 等）由 Schemastery 原样保留。
- **左侧菜单「2Xray」**：插件标签下方新增黑色地球图标入口，主面板内置二维码图片识别、屏幕共享扫码与链接复制。
- **二维码导入工具** `tools/scanner.html`：浏览器打开后可粘贴/复制链接、选择二维码图片、或共享屏幕实时扫码；优先用 `BarcodeDetector`，不可用时回退到内置 jsQR。

### 说明

- `Config` 的字段全部为 volatile；volatile-only 变更不会重挂插件，插件会记录「重启 DSH 后生效」。
- 设置页内的原生扫码按钮仍待客户端半边，当前扫码入口是 `tools/scanner.html`（结果复制回设置页）。

## 0.1.1 — 2026-10-29

### 修复

- 插件启用时报 `cannot get property "subprocess" without inject`：Cordis 会拦截未声明 `inject` 的服务属性读取。改为 `ctx.get('subprocess')` 反射查询，并把 launcher 改为首次 spawn 时惰性解析；服务晚挂载或缺失时分别使用服务 / `child_process` 兜底，不再阻断启用。

## 0.1.0 — 2026-10-29

首个发布版本（npm：`@twinsearth/dsh-2xray`）。

### 核心能力

- **xray-core 进程托管**：优先 `ctx.subprocess`（Windows Job Object），缺失时退化为 `child_process`；固定端口、占用即失败、不静默换端口。
- **进程内流量接管**：调用 DSH 的 `@deepseek-ai/dsh-http-proxy` 策略入口 `installProxyFromEnvironment()`，让全局 `fetch` 与 `web_fetch` 读取同一份策略；不可用时退回内置 undici dispatcher 并显式标记 `web_fetch` 未覆盖。
- **就绪门禁**：TCP 可连 → 经代理 204 功能探测 → 才安装 dispatcher；停止时先摘路由再 terminate。
- **状态机**：`idle/resolving/starting/ready/degraded/backoff/failed/stopped`，写入 `status.json`（0600，不含密钥）；退出码 23 与端口占用不自动重启。
- **VLESS + XTLS Vision + REALITY**：字段级校验（flow×security 组合、shortId、base64url 公钥、回环入站），`connIdle=600` 避免干净 FIN 导致的 `STREAM_CLOSED`。
- **多节点与运行时切换**：预置全部 outbound + balancer，切换走 `RoutingService.OverrideBalancerTarget`，不重启进程；零依赖 gRPC（`node:http2` + 手写 protobuf）。
- **模型工具**：`xray_status`、`xray_validate_config`、`xray_switch_node`、`xray_stats`（`ctx.inject(['tools'])` 可选注册）。
- **配置导入**：`vless://` 分享链接（`shareLink` / `shareLinks`）解析，支持二维码里同样的文本；`vmess/trojan/ss` 明确报不支持。

### 验证

- 单元测试 96/96（`node --test --test-isolation=none test/*.test.js`）。
- 真实 DSH 运行时：`fetch` 经代理（absolute-form）、回环直连（origin-form）、恢复后回到直连。
- 真实 xray 1.4.5：`StatsService.QueryStats` 调用成功；`RoutingService` 返回 `12 unknown service`（版本边界，需 2024-09+）。

### 已知限制

- 未与 Xray v26 真实二进制、真实服务端做过端到端验收；REALITY 字段靠源码规格保证。
- 设置页（含扫码导入）未实现；配置通过 `cordis.patch.yml`。
- 不下载 xray 二进制；可由发布物自带 `bin/xray`，但受 MPL-2.0 约束。
- builtin/SOCKS 模式下 `web_fetch` 不在接管范围。
