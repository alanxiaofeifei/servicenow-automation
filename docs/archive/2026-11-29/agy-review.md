# `servicenow-automation`（v0.1.0）独立只读代码审查报告

> 审查基线：`HEAD` `1ed4d83`（tag `v0.1.0` 为 `4626cf4`），MIT，pnpm + Electron 单体仓库，静态只读审查（未修改文件、未联网安装）。

---

## 1. 架构

### 1.1 包职责与依赖方向

仓库采用 `apps/*` + `packages/*` 工作区布局（[pnpm-workspace.yaml](pnpm-workspace.yaml)），当前共有 7 个工作区包，包间依赖为**严格单向无环图（DAG）**：

| 包 | 职责 | 内部依赖 | 外部/运行环境依赖 |
| --- | --- | --- | --- |
| `@servicenow-automation/core` | 领域模型、Zod Schema、输入清洗、工作流预览、QA 填表与写入门禁（[packages/core/src/index.ts](packages/core/src/index.ts)） | 无 | `zod` |
| `@servicenow-automation/ai` | `MockAIProvider`、`DeepSeekProvider`（仅抽象桩）与外发脱敏门禁（[packages/ai/src/index.ts](packages/ai/src/index.ts)） | `core` | 无 |
| `@servicenow-automation/kb` | 演示知识库、关键词检索（`./browser`）与本地目录 Markdown 加载（[packages/kb/package.json](packages/kb/package.json)） | `core` | `node:fs/promises`, `node:path` |
| `@servicenow-automation/profiles` | 项目配置、ServiceNow 环境配置与目标 URL 白名单校验（[packages/profiles/src/index.ts](packages/profiles/src/index.ts)） | `core` | 无 |
| `@servicenow-automation/adapters` | 手动粘贴场景（`./browser`）、受控 Chromium 启动与 CDP/PowerShell 填表运行时（[packages/adapters/package.json](packages/adapters/package.json)） | `core`, `profiles` | `node:child_process`, `node:fs`, `node:path` |
| `@servicenow-automation/cli` | 无头 CLI 入口与演示/QA 命令编排（[apps/cli/src/cli.ts](apps/cli/src/cli.ts)，1,536 行） | 上述 5 个包 | `tsx`, `node:*` |
| `@servicenow-automation/desktop` | Electron 桌面应用（主进程 + Preload + React 19 渲染进程，[apps/desktop/package.json](apps/desktop/package.json)） | 上述 5 个包 | `electron`, `react`, `react-dom`, `node:*` |

**架构亮点与主要坏味：**
- **正向**：核心领域逻辑与门禁规则沉淀在无副作用的 `packages/core`，并通过 `./browser` 子入口隔离浏览器/Node 边界（[packages/kb/package.json:6-9](packages/kb/package.json#L6-L9)、[packages/adapters/package.json:6-9](packages/adapters/package.json#L6-L9)）。
- **边界泄漏**：[packages/adapters/src/browser.ts:4](packages/adapters/src/browser.ts#L4) 导出的 [packages/adapters/src/wsl-utils.ts:12-17](packages/adapters/src/wsl-utils.ts#L12-L17) 直接无保护访问 `process.env`，破坏了“浏览器安全导出”契约；[apps/desktop/tsconfig.json:18-19](apps/desktop/tsconfig.json#L18-L19) 将 `electron`（Node）与 `src`（Renderer）混在同一份 tsconfig 且全局注入 `"types": ["node", ...]`，导致类型检查未能拦截渲染进程误用 Node 全局变量。
- **配置重复**：[apps/desktop/src/App.tsx:41-58](apps/desktop/src/App.tsx#L41-L58) 内联硬编码了一套 `ProjectProfile`，与 `@servicenow-automation/profiles` 脱节。
- **超大文件聚集**：除 `App.tsx`（8,859 行）与 `styles.css`（7,492 行）外，[packages/adapters/src/qa-autofill-runtime.ts](packages/adapters/src/qa-autofill-runtime.ts)（2,606 行）、[packages/adapters/src/browser-session.ts](packages/adapters/src/browser-session.ts)（1,754 行）和 [apps/cli/src/cli.ts](apps/cli/src/cli.ts)（1,536 行）也已出现明显职责膨胀。

### 1.2 `apps/desktop/src/App.tsx` 拆分方案

当前 [apps/desktop/src/App.tsx](apps/desktop/src/App.tsx) 共 **8,859 行**、单个 `App` 组件超过 2,160 行（L3035–L5201）并包含 **64 个 `useState`**，同时耦合了四语文案、演示数据、语音告警策略、工单草稿引擎、报告导出、Electron IPC 调用、以及 4 个仅供开发/发布验收使用的卡片（L4512–L5200），且渲染树缺乏 React `ErrorBoundary`。建议按以下 6 层目录渐进拆解（保持既有导出符号在过渡期 re-export，避免一次性打断测试）：

1. **`src/i18n/`（迁移 L272–L771、L837–L939、L1192–L2456、L2496–L2678，约 2,400 行）**
   - 拆分为 `types.ts`、`en-US.ts`、`zh-CN.ts`、`zh-TW.ts`、`es-ES.ts` 与 `templates.ts`，消除主文件近 30% 的静态文案体积。
2. **`src/ipc/`（迁移 L152–L257、L7411–L7418、L7724–L7850）**
   - `types.ts`（统一 Preload 桥接类型，与 `electron/preload.ts` 共享单一契约）、`operatorClient.ts`、`runtimeStatusMapper.ts`（错误与日志脱敏格式化）。
3. **`src/domain/`（迁移 L785–L1161、L2681–L2976、L6201–L6434、L7479–L7656）**
   - `highSeveritySpeech.ts`（P1/P2 语音提醒策略与 Web Speech 封装）、`demoQueue.ts`、`draftComposer.ts`（草稿构建、覆盖与模板应用）、`exporters.ts`（Markdown/CSV/ProductReview/Workbook 导出）。
4. **`src/hooks/`（拆解 `App()` 内 64 个 `useState` 与 4 个 `useEffect`）**
   - `useWorkbenchSettings.ts`（语言、主题、缩放、文本显示模式、环境 URL）、`useDraftWorkspace.ts`（队列选中、清洗、草稿覆盖、复核清单）、`useOperatorRuntime.ts`（启动/校验/填表状态机与超时控制，替代 L3656–L3730 手写定时器）。
5. **`src/components/`（按三栏工作台与业务区拆分，配合按模块拆分 [apps/desktop/src/styles.css](apps/desktop/src/styles.css)）**
   - `layout/`（Topbar、LeftNav/Intake/Queue、SettingsSidebar、RightRuntimeRail、`WorkbenchIcon.tsx`）；
   - `workbench/`（`SourceReviewPanel`、`DraftEditorPanel`、`ServiceDeskWorkflowPanel`、`KbRecommendationsPanel`、`MockServiceNowForm`、`FieldReviewChecklist`、`RiskControlGate`）；
   - `runtime/`（`QaOperatorRuntimePanel`、`QaTextFieldAutofillPanel`、`ControlledQaSingleTicketSmokePanel`、`StartupDiagnosticBanner`）。
6. **`src/dev-tools/`（隔离 L4512–L5200 的开发/发布验收卡片）**
   - 将 `release-readiness-handoff-card`、`p0-checklist-card`、`repo-hygiene-card`、`worktree-acceptance-card` 从面向服务台操作员的默认界面剥离，仅在 `import.meta.env.DEV` 或显式内部构建开关下加载。

### 1.3 Electron `main` / `preload` / IPC 架构

- **通道混杂**：[apps/desktop/electron/main.ts:80-332](apps/desktop/electron/main.ts#L80-L332) 注册了 14 个 `ipcMain.handle` 通道，其中 5 个为操作员运行时通道（`sdaOperator`），**多达 9 个为本地仓库/Git/构建产物管理通道（`worktreeApi`）**，通过 [apps/desktop/electron/preload.ts:17-30](apps/desktop/electron/preload.ts#L17-L30) 无条件暴露给生产打包后的渲染进程。
- **主进程阻塞**：[apps/desktop/electron/worktree-ipc.ts:24,114,269,340](apps/desktop/electron/worktree-ipc.ts#L24) 在主进程中同步执行 `execFileSync("git", ...)` 及同步 `readFileSync` 读入整个发布 ZIP 计算 SHA-256；[apps/desktop/electron/chromium-provisioner.ts:97-105](apps/desktop/electron/chromium-provisioner.ts#L97-L105) 同步调用 `powershell.exe Expand-Archive`（超时 120 秒），解压 150 MB 运行期间会冻结主进程事件循环。
- **状态管理与历史遗留**：`mainProcessCdpEndpoint` 为单进程全局可变变量（[apps/desktop/electron/main.ts:46-61](apps/desktop/electron/main.ts#L46-L61)），仅在 `sda:verify-current-incident` 捕获 `cdp-endpoint-denied` 时清理，浏览器退出或窗口重建时无生命周期同步；同时保留了已声明将被取代的旧通道 `sda:autofill-current-incident-defaults`（[apps/desktop/electron/main.ts:192-240](apps/desktop/electron/main.ts#L192-L240)）。
- **打包构建细节**：[apps/desktop/electron.vite.config.ts:8-16](apps/desktop/electron.vite.config.ts#L8-L16) 显式将三个内部工作区包打入主进程 bundle，但 `preload` 沿用 ESM 输出（`.mjs`），也是诱发 `sandbox: false` 的直接工程原因（[apps/desktop/electron/preload-path.ts:6-19](apps/desktop/electron/preload-path.ts#L6-L19)）。

---

## 2. 测试

### 2.1 现有覆盖

全仓共有 **33 个测试文件**（32 个 Vitest `.test.ts` + 1 个 Python `unittest`），合计约 **464 个测试用例**：
- 领域与安全门禁测试密度高：`packages/core`（10 文件，~84 用例）、`packages/ai`（3 文件，~34 用例）、`packages/profiles`（3 文件，~17 用例）、`packages/adapters`（3 文件，~82 用例）、`apps/cli`（2 文件，~53 用例）。
- Electron 辅助模块单元测试：`apps/desktop/electron/*.test.ts`（8 文件，~79 用例），`apps/desktop/src/App.test.ts`（1,933 行，~104 用例）。
- Python 桥接测试：[scripts/local-cdp-bridge.test.py](scripts/local-cdp-bridge.test.py)（3 用例，实测可离线通过）。

### 2.2 核心测试缺口

1. **桌面 UI 仅有静态 SSR 字符串测试**：[apps/desktop/src/App.test.ts:3,45-47](apps/desktop/src/App.test.ts#L3) 全部通过 `react-dom/server` 的 `renderToStaticMarkup` 生成 HTML 字符串后做 `toContain` 断言，**无 `jsdom`/Testing Library，无点击/输入/表单状态流转测试，无 `useEffect` 与 IPC 调用测试**。因为测试运行在 Node 环境，还直接掩盖了渲染进程访问 `process.env` 崩溃的真实缺陷。
2. **Electron 主进程与 Preload 零覆盖**：[apps/desktop/electron/main.ts](apps/desktop/electron/main.ts)（460 行）与 [apps/desktop/electron/preload.ts](apps/desktop/electron/preload.ts)（34 行）均无对应测试文件；[apps/desktop/electron/worktree-ipc.test.ts:34-42](apps/desktop/electron/worktree-ipc.test.ts#L34-L42) 亦未覆盖 `handleWorktreeOpenFile` 和 `handleWorktreeOpenWorkspaceRoot`。
3. **关键文件零测试**：[packages/kb/src/local-directory.ts](packages/kb/src/local-directory.ts)（154 行，递归读取本地目录）、[packages/adapters/src/wsl-utils.ts](packages/adapters/src/wsl-utils.ts)（18 行）、全部 4 个 `scripts/windows/*.ps1` 与 3 个构建/清理 Shell 脚本均无自动化测试。
4. **安全回归被反向锁定**：[apps/desktop/electron/window-preferences.test.ts:14-19](apps/desktop/electron/window-preferences.test.ts#L14-L19) 将 `sandbox: false` 写死为断言通过条件。
5. **无 Electron 端到端测试**：缺乏 Playwright Electron 启动测试以验证真实打包后 `preload` 加载、IPC 往返与首屏渲染。

### 2.3 能否进 CI

- **当前状态**：仓库**不存在 `.github/workflows/`**，所有质量门禁全靠本地手工执行。
- **CI 可行性**：**现有主体测试与校验已具备直接进入 Linux CI 的条件**——`pnpm typecheck`、`pnpm test`、`pnpm build`、`pnpm privacy:scan` 以及 `python3 -B scripts/local-cdp-bridge.test.py` 均为纯本地/mock 测试，不依赖外网或真实 ServiceNow 实例。
- **接入前需补齐 3 点**：
  1. 将 `scripts/local-cdp-bridge.test.py` 并入根 [package.json:7-14](package.json#L7-L14) 的 `test` 脚本或独立 CI step；
  2. [apps/desktop/package.json:11](apps/desktop/package.json#L11) 的 `package:windows` 依赖 [scripts/generate-release-metadata.sh:33-37](scripts/generate-release-metadata.sh#L33-L37) 读取 `dist/release/CURRENT.txt`，干净 CI runner 直接运行会报错，需解耦元数据生成或提供默认值；
  3. 需新增 `windows-latest` job 覆盖 PowerShell 语法检查（PSScriptAnalyzer）、`package:windows` 冒烟与 Electron 启动测试。

---

## 3. 安全

| 维度 | 现状与证据 | 风险评估 |
| --- | --- | --- |
| **`sandbox`** | [apps/desktop/electron/window-preferences.ts:18](apps/desktop/electron/window-preferences.ts#L18) 显式配置 `sandbox: false` | **高**：关闭 Chromium OS 级渲染沙箱，一旦渲染层被攻破将大幅降低横向利用成本。应改为 CJS Preload 并启用 `sandbox: true`。 |
| **`contextIsolation` / `nodeIntegration` / CSP** | [apps/desktop/electron/window-preferences.ts:16-17](apps/desktop/electron/window-preferences.ts#L16-L17) 已设置 `contextIsolation: true`、`nodeIntegration: false`；但 [apps/desktop/index.html:1-12](apps/desktop/index.html#L1-L12) 与 [apps/desktop/electron/main.ts:63-78](apps/desktop/electron/main.ts#L63-L78) **无 CSP**，也未拦截 `will-navigate` 与 `setWindowOpenHandler` | **中高**：缺少纵深防御；外部链接或注入脚本可触发非预期导航/弹窗。 |
| **`preload` 暴露面** | [apps/desktop/electron/preload.ts:9-14](apps/desktop/electron/preload.ts#L9-L14) 将渲染回调原样传入 `ipcRenderer.on`（向渲染进程泄露 `IpcRendererEvent`），且 `removeListener` 跨 `contextBridge` 代理对象不相等会导致监听泄漏；[apps/desktop/electron/preload.ts:17-27](apps/desktop/electron/preload.ts#L17-L27) 在生产包暴露 9 个 `worktreeApi` 开发者通道 | **高**：多余特权面暴露于生产客户端，事件订阅存在内存泄漏与 `event.sender` 泄露隐患。 |
| **IPC 校验与主进程门禁** | 1) [apps/desktop/electron/worktree-ipc.ts:68-83](apps/desktop/electron/worktree-ipc.ts#L68-L83) 接收 `relativePath` 未做类型/路径穿越/白名单校验，直接 `join` + `shell.openPath`（在 Windows 上可直接执行可执行文件或触发 UNC 路径）；<br>2) [apps/desktop/electron/operator-ipc-safety.ts:37](apps/desktop/electron/operator-ipc-safety.ts#L37) 仅对 `draft` 做 `isRecord` 后强转 `as TicketDraft`，未调用 `TicketDraftSchema.safeParse`；<br>3) [apps/desktop/electron/main.ts:263-272](apps/desktop/electron/main.ts#L263-L272) 在主进程直接硬编码 `execute: true` 与 `approvalPhrase: getRequiredQaAutofillApprovalPhrase("qa")`，绕过 `core` 层短语审批；<br>4) 所有 `ipcMain.handle` 未校验 `event.senderFrame` 来源；<br>5) [apps/desktop/electron/chromium-provisioner.ts:59-106](apps/desktop/electron/chromium-provisioner.ts#L59-L106) 下载 ~150 MB Chromium 压缩包未校验 SHA-256/签名，且不处理 HTTP 3xx 重定向 | **严重**：`openFile` 构成任意本地文件/程序触发原语；核心审批短语门禁在桌面主进程形同虚设；二进制下载缺完整性校验。 |
| **密钥存储与外发脱敏** | ServiceNow 登录采用受控 Chromium 独立 profile 人工登录，源码不存凭证（正向）；但桌面端**未接入 `electron.safeStorage` 或系统钥匙串**，[packages/ai/src/deepseek-provider.ts:95-106](packages/ai/src/deepseek-provider.ts#L95-L106) 仅从明文环境变量读取 API Key（且尚未接入实际传输层）；[packages/ai/src/redaction-gate.ts:84](packages/ai/src/redaction-gate.ts#L84) 正则仅匹配 `passwd` 而**漏掉 `password`**，也未覆盖 `Authorization: Bearer`、私钥块及常见密钥前缀 | **中**：当前外部 AI 默认关闭降低了直接暴露面，但一旦在后续版本启用，密钥存储与脱敏门禁都存在明显短板。 |
| **Electron 版本支持状态** | [apps/desktop/package.json:30](apps/desktop/package.json#L30) 声明 `"electron": "^35.2.1"`，[pnpm-lock.yaml](pnpm-lock.yaml) 锁定 `electron@35.7.5` | **高**：Electron 官方仅维护最新 3 个稳定主版本，Electron 35 已于 **2025 年 9 月（Electron 38 发布后）终止支持（EOL）**，目前已超过一年无上游 Chromium/V8/Node 安全补丁。 |

此外，[scripts/generate-release-metadata.sh:86-111](scripts/generate-release-metadata.sh#L86-L111) 通过双引号把 Shell 变量直接拼入内联 `python3 -c` 字符串（若路径或文件名含单引号可触发脚本注入），应改为通过环境变量或 `sys.argv` 传参。

---

## 4. 公开仓库隐私

> 以下仅列仓库路径、行号/提交哈希与敏感信息类型，不复述任何真实公司名、本地路径值、实例域名或邮箱值。

### 4.1 当前工作树（`HEAD` `1ed4d83`）中的敏感/隐私残留

| 路径与行号 | 敏感信息类型 |
| --- | --- |
| [packages/profiles/demo-yageo/profile.json:2-19](packages/profiles/demo-yageo/profile.json#L2-L19) | 目录名及配置字段含真实企业名称；`kbSources[1].path`（L18）含开发者个人云盘本地绝对路径与真实企业名称 |
| [packages/profiles/src/profile-service.ts:6-26](packages/profiles/src/profile-service.ts#L6-L26)、[packages/profiles/src/profile-service.test.ts:5-10](packages/profiles/src/profile-service.test.ts#L5-L10)、[packages/ai/src/mock-ai-provider.test.ts:7-9](packages/ai/src/mock-ai-provider.test.ts#L7-L9) | 函数名、导入路径及测试断言含真实企业名称 |
| [docs/architecture.md:35](docs/architecture.md#L35)、[docs/plans/2026-05-18-p0-implementation-plan.md:109-111](docs/plans/2026-05-18-p0-implementation-plan.md#L109-L111)、[docs/prompts/gpt-5.5-pro/next-architecture-review.md:54,83-84,120](docs/prompts/gpt-5.5-pro/next-architecture-review.md#L54)、[docs/status/phase-T3-rc-privacy-security-audit-2026-06-05.md:27](docs/status/phase-T3-rc-privacy-security-audit-2026-06-05.md#L27) | 文档含真实企业名称；其中 `next-architecture-review.md:120` 同含个人云盘本地绝对路径 |
| [docs/prompts/gpt-5.5-pro/legacy-aia-sd-tool-product-pattern-review.md:1,5,46](docs/prompts/gpt-5.5-pro/legacy-aia-sd-tool-product-pattern-review.md#L1)、[docs/prompts/gpt-5.5-pro/qa-post-login-read-only-exploration-review.md:47,49,51](docs/prompts/gpt-5.5-pro/qa-post-login-read-only-exploration-review.md#L47)、[docs/prompts/gpt-5.5-pro/windows-dedicated-chromium-runtime-review.md:25](docs/prompts/gpt-5.5-pro/windows-dedicated-chromium-runtime-review.md#L25)、[docs/research/legacy-aia-sd-tool-product-patterns.md:1,9,335](docs/research/legacy-aia-sd-tool-product-patterns.md#L1) | 文件名与正文含另一家真实企业简称（遗留内部工具调研文档） |
| [scripts/packaging/build-windows-rc.sh:30](scripts/packaging/build-windows-rc.sh#L30) | 默认参数硬编码开发者自定义 WSL 发行版名、本地用户名与项目 UNC 绝对路径（会写入发布包内 `START-HERE-WINDOWS.txt`） |
| [scripts/generate-release-metadata.sh:62,69,102-103](scripts/generate-release-metadata.sh#L62) + [apps/desktop/package.json:67-68](apps/desktop/package.json#L67-L68) | 构建时将构建机本地 Linux 路径与 WSL UNC 路径写入 `release-metadata.json` 并打包分发 |
| [apps/desktop/src/App.tsx:4724,4750](apps/desktop/src/App.tsx#L4724)、[apps/desktop/src/App.test.ts:1641,1714-1715,1726,1730](apps/desktop/src/App.test.ts#L1641) | 生产前端文案与测试夹具硬编码开发者本地主目录路径及自定义 WSL 发行版 UNC 路径 |
| [docs/video/servicenow-automation-intro-demo/README.md:25-27](docs/video/servicenow-automation-intro-demo/README.md#L25-L27)、[docs/test/windows-clean-machine-validation-2026-06-07.md:59](docs/test/windows-clean-machine-validation-2026-06-07.md#L59)、以及 `docs/status/` 下 **166 个阶段文档**（如 [docs/status/phase-AC1-alan-test-package-handoff-2026-06-07.md:28,36](docs/status/phase-AC1-alan-test-package-handoff-2026-06-07.md#L28)、[docs/status/phase-AD7-final-local-readiness-gate-2026-06-07.md:1,28-29](docs/status/phase-AD7-final-local-readiness-gate-2026-06-07.md#L1)） | 开发者本地主目录路径、用户名与自定义 WSL 发行版 UNC 路径 |

### 4.2 Git 历史中的同类残留（仅前向删除、未重写历史）

- **真实企业 ServiceNow QA 实例域名**：留存于历史提交 `8e9ad77`、`badbc22`、`1a38028`、`70729b8`、`bd2893c` 以及清洗提交自身的删除行 `6cccdf5`（此外 `6c73d1f`、`33f6d6a`、`bf12a6c` 等亦涉及相关历史演进）。公开仓库中任意用户通过 `git show` 即可直接还原。
- **真实企业名称与个人云盘路径**：留存于 `bdb182d`、`9415fb4`、`0bc7102`、`2f736e8`、`869314a`、`6c921ec`、`6c73d1f`、`34b36c6`、`313999a`、`8221784` 等 19 个提交；另一企业名称留存于 `7e0e323`、`cbe267c`、`7b161e8`、`c4dec3e`、`313999a`。
- **开发者本地路径与 WSL UNC 路径**：留存于 31+ 个提交（含 `a5a6ecf`、`1d0d485`、`e92ad0d`、`dfc6dcb`、`5c71a33`、`023ca00`、`883d6c6`、`b4397ee`、`4ec96f3`、`521503e` 等）。
- **原始发布 URL / 局域网私有 IP**：`dfc6dcb` 引入后仅于 `b8254b3` 前向脱敏；`111e814` 历史 diff 含局域网私有 IP 样本。
- **提交元数据中的个人邮箱**：全部 150 个提交的 Author 均使用非 GitHub noreply 的真实个人邮箱（覆盖 `0bc7102` 至 `a5a6ecf`、`1ed4d83`）。
- **扫描盲区**：[scripts/privacy_scan_tracked.py:21-43](scripts/privacy_scan_tracked.py#L21-L43) 仅校验 6 条窄正则且仅扫描 `git ls-files` 当前树，因此 `pnpm privacy:scan` 报 `PASS` 却完全漏报上述企业名称、本地绝对路径及历史提交残留。

---

## 5. 仓库卫生

1. **过程状态文档极度泛滥**：全仓 535 个已跟踪文件中，`docs/status/` 占 **314 个（58.7%，2.42 MB）**，`docs/prompts/` 另占 **19 个**内部大模型提示词，远超全部源码与测试文件之和，严重降低外部协作者信噪比。
2. **大体积二进制违规入库**：仓库体积约 49 MB（`.git` 23 MB）。[.gitignore:90,93](.gitignore#L90) 明确忽略 `*.mp3` 与 `*.mp4`，但仍被强制跟踪了 16.79 MB 视频（[docs/assets/video/servicenow-automation-v0.1.0-intro-demo.mp4](docs/assets/video/servicenow-automation-v0.1.0-intro-demo.mp4)）和 1.51 MB 音频（[docs/video/servicenow-automation-intro-demo/assets/sna-bg-music.mp3](docs/video/servicenow-automation-intro-demo/assets/sna-bg-music.mp3)）。应迁移至 GitHub Release Assets 或对象存储。
3. **资源重复与第三方字体许可缺失**：两张 UI 截图在 `docs/assets/ui/` 与 `docs/video/servicenow-automation-intro-demo/assets/` 重复提交；`docs/video/servicenow-automation-intro-demo/assets/fonts/` 入库了 3 个 DejaVu `.ttf` 字体（共 1.73 MB）但仓库未附对应第三方字体许可声明。
4. **基础工程配置缺失或漂移**：
   - 无 `.github/workflows/` CI、无 ESLint/Prettier/Biome、无 `SECURITY.md` 与 `CONTRIBUTING.md`；
   - [apps/desktop/tsconfig.json:19](apps/desktop/tsconfig.json#L19) 将 `electron.vite.config.ts` 误拼为 `electron-vite.config.ts`；
   - [LICENSE](LICENSE) 于 tag `v0.1.0`（`4626cf4`）之后才在 `1ed4d83` 补加，导致发布标签快照本身无许可证文件；
   - [README.en-US.md:3](README.en-US.md#L3) 仍称项目为“private, portfolio-grade prototype”，与 [README.md](README.md) 公开预览定位矛盾；
   - 根目录残留工具绑定文件 [.open-design.json](.open-design.json)；
   - 死代码与小缺陷：[apps/desktop/electron/main.ts:1-2,16,24](apps/desktop/electron/main.ts#L1-L24) 存在未使用的 `shell`/`execFileSync`/`existsSync`/`resolveDesktopResourcePath` 导入；[apps/desktop/electron/worktree-ipc.ts:11,429,589](apps/desktop/electron/worktree-ipc.ts#L589) 存在未使用变量，且 `extractPhasePrefix` 改为返回 `"generic"`（L523）后，L589 仍判断 `compPhase !== "unknown"` 导致回退分支永远失效。

---

## 6. 结论：重构 / 渐进重构 / 不重构及理由

**结论：采用「渐进重构（Incremental Refactoring）」。**

- **不建议推倒重写**：仓库底层的多包边界（`core` / `ai` / `kb` / `profiles` / `adapters`）本身设计清晰、无循环依赖，且已围绕“人工复核、禁止自动保存/提交/关闭、URL 白名单、CDP 仅限本机”沉淀了约 464 个有价值的单元测试。推倒重写不仅周期长，还极易回归已有安全约束。
- **不可维持现状**：当前存在高危 IPC 路径穿越执行面、`sandbox: false` + Electron 35 EOL、主进程绕过短语门禁、渲染进程 `process.env` 潜在白屏崩溃、公开仓库真实企业域名/本地路径持续泄露，以及 8,859 行单体 `App.tsx` 导致后续迭代寸步难行。
- **最优路径**：先以 **v0.1.x 紧急止血**（修补安全/隐私缺陷 + 接入 CI），再在 **v0.2** 完成 Electron 升级、沙箱启用、剥离生产包中的开发工具与 `App.tsx` 结构拆分，最后在 **v0.3** 补齐生产化能力。

---

## 7. 讨论用路线图（`v0.1.x` → `v0.2` → `v0.3`）

### `v0.1.x`（安全止血、公开仓库隐私清理与 CI 基线）
- **隐私治理**：重命名 `packages/profiles/demo-yageo` 为中性名称（如 `demo-generic`），清除 `profile.json`、`App.tsx`、`App.test.ts`、`build-windows-rc.sh`、`generate-release-metadata.sh` 与文档中的真实企业名称及开发者本地路径；评估对公开仓库执行 `git filter-repo` 历史清洗（重点清除 `8e9ad77`..`6cccdf5` 的真实企业实例域名与本地路径，并通知协作者重新 clone）；扩展 `scripts/privacy_scan_tracked.py` 覆盖路径模式、企业词表与历史提交检查。
- **高危安全修补**：从生产构建移除或用 `NODE_ENV=development` 门控全部 `worktreeApi` IPC；对任何保留的文件打开接口实施严格白名单与 `resolve()` 根目录边界校验；修正 [apps/desktop/electron/main.ts:268](apps/desktop/electron/main.ts#L268) 使其强制接收并校验操作员输入的审批短语，用 `TicketDraftSchema.safeParse` 校验 IPC `draft` 载荷；修复 [packages/adapters/src/wsl-utils.ts:13](packages/adapters/src/wsl-utils.ts#L13) 对 `process` 存在性的守卫。
- **CI 与卫生止血**：新增 `.github/workflows/ci.yml`（运行 `typecheck`、`test`、`build`、`privacy:scan`、Python 桥接测试）；将 18+ MB 视频/音频移出 Git 改挂 Release Assets，归档清理 314 份 `docs/status/` 与 19 份内部 `docs/prompts/`；统一 `README*.md`，确保新 tag 包含 `LICENSE`。

### `v0.2`（Electron 加固升级与 `App.tsx` 架构拆解）
- **Electron 升级与安全加固**：将 Electron 从 EOL 的 `35.7.5` 升级至当前官方受支持的稳定主版本；将 `preload` 构建为 CJS 并启用 `sandbox: true`（同步更新 `window-preferences.test.ts`）；添加严格 CSP、`will-navigate`/`setWindowOpenHandler` 拦截、`event.senderFrame` 校验；重构 `onProvisionProgress` 为包装回调并返回取消订阅函数；为 Chromium 自动下载补齐 SHA-256 校验、3xx 重定向处理与异步解压。
- **桌面前端拆分**：按 §1.2 方案将 8,859 行 `App.tsx` 与 7,492 行 `styles.css` 拆为 `i18n/`、`ipc/`、`domain/`、`hooks/`、`components/`，剥离开发/验收面板，补加 React `ErrorBoundary`；拆分 `apps/desktop/tsconfig.node.json` 与 `tsconfig.web.json` 并修正 `electron.vite.config.ts` 引用。
- **测试体系升级**：引入 `@testing-library/react` + `jsdom` 覆盖真实用户交互与 IPC 状态流；补齐 `main.ts`、`preload.ts`、`local-directory.ts`、`wsl-utils.ts` 单元测试；在 CI 引入 ESLint/Prettier 与 `windows-latest` 打包冒烟。

### `v0.3`（面向真实试点/生产的工程化能力）
- **凭证与外部 AI 闭环**：在主进程接入 `electron.safeStorage` 实现本地加密密钥保管（绝不回传渲染进程），补全 `DeepSeekProvider`（及可插拔企业内网 LLM 适配）的真实 HTTP 传输层；加固 `redaction-gate.ts`（补齐 `password`、`Authorization`、私钥、常见 token 前缀与可配置企业敏感词表）。
- **运行时与模块化收敛**：拆分 `qa-autofill-runtime.ts`（2,606 行）与 `browser-session.ts`（1,754 行）为独立子模块；以 Playwright Electron 建立核心链路 E2E 回归测试。
- **分发与运维**：配置 Windows 代码签名（替代 `signAndEditExecutable: false`）、标准化发布元数据与安全更新渠道，建立 `SECURITY.md` 与外部漏洞响应流程。

---

## 8. 最担心的 5 个具体缺陷

1. **IPC 路径穿越与任意本地文件/可执行程序触发（严重）**
   - **位置**：[apps/desktop/electron/worktree-ipc.ts:68-83](apps/desktop/electron/worktree-ipc.ts#L68-L83)、[apps/desktop/electron/main.ts:303-306](apps/desktop/electron/main.ts#L303-L306)、[apps/desktop/electron/preload.ts:21](apps/desktop/electron/preload.ts#L21)
   - **问题**：`sda:worktree-open-file` 信任渲染进程传入的 `relativePath`，未校验类型、未拦截 `..` 穿越、未验证路径是否落在 `projectRoot` 内、也未限制文件白名单或扩展名，直接执行 `shell.openPath(join(projectRoot, relativePath))`。在 Windows 上可被用于启动任意本地可执行文件或访问远程 UNC 路径；且该接口与其余 8 个开发者 `worktreeApi` 通道一起被打包进了生产应用。

2. **Electron 渲染沙箱关闭 + 运行时长期 EOL + 无 CSP 的复合提权风险（高）**
   - **位置**：[apps/desktop/electron/window-preferences.ts:18](apps/desktop/electron/window-preferences.ts#L18)、[apps/desktop/package.json:30](apps/desktop/package.json#L30)（锁定于 [pnpm-lock.yaml](pnpm-lock.yaml) 的 `electron@35.7.5`）、[apps/desktop/index.html:1-12](apps/desktop/index.html#L1-L12)、[apps/desktop/electron/main.ts:63-78](apps/desktop/electron/main.ts#L63-L78)
   - **问题**：Electron 35 已于 2025 年 9 月 EOL（超一年无 Chromium/V8/Node 安全更新），窗口又显式禁用 `sandbox: false` 且无 CSP 和导航拦截；一旦渲染进程出现任意脚本注入，结合缺陷 #1 可直接形成完整本地代码执行链。

3. **主进程硬编码审批短语，直接旁路 Core 层人工确认门禁（高）**
   - **位置**：[apps/desktop/electron/main.ts:263-272](apps/desktop/electron/main.ts#L263-L272)、[apps/desktop/electron/operator-ipc-safety.ts:37](apps/desktop/electron/operator-ipc-safety.ts#L37)
   - **问题**：`sda:text-field-autofill-current-incident` 在主进程固定传入 `execute: true` 与 `approvalPhrase: getRequiredQaAutofillApprovalPhrase("qa")`，无需操作员在当次请求中提供匹配短语即可通过 `core` 层的审批短语校验；同时 `operator-ipc-safety.ts` 未用 `TicketDraftSchema` 校验渲染进程传入的 `draft` 对象，削弱了主进程作为最终安全边界的作用。

4. **渲染进程无保护访问 `process.env` 引发运行时崩溃，且被 Node SSR 测试完全掩盖（中高）**
   - **位置**：[packages/adapters/src/wsl-utils.ts:12-17](packages/adapters/src/wsl-utils.ts#L12-L17)、[packages/adapters/src/browser.ts:4](packages/adapters/src/browser.ts#L4)、[apps/desktop/src/App.tsx:4542,8784](apps/desktop/src/App.tsx#L8784)、[apps/desktop/tsconfig.json:18](apps/desktop/tsconfig.json#L18)
   - **问题**：`resolveWslDistroName()` 作为浏览器安全子入口导出并在 `App.tsx` 渲染期间直接调用，但内部无条件读取 `process.env`。在启用 `nodeIntegration: false` 且未配置 `define` 注入的 Electron 渲染进程中，只要 `packageMetadata` 返回 `path` 而无 `displayPath`，即会抛出 `ReferenceError: process is not defined` 且因无 `ErrorBoundary` 导致整页崩溃；由于 [apps/desktop/src/App.test.ts:3](apps/desktop/src/App.test.ts#L3) 在 Node 中使用 `renderToStaticMarkup` 测试，该缺陷在 464 个用例全绿的情况下完全漏检。

5. **公开仓库工作树与 Git 历史持续泄露真实企业域名/名称与开发者本地路径（高）**
   - **位置**：[packages/profiles/demo-yageo/profile.json:2-19](packages/profiles/demo-yageo/profile.json#L2-L19)、[scripts/packaging/build-windows-rc.sh:30](scripts/packaging/build-windows-rc.sh#L30)、[apps/desktop/src/App.tsx:4724,4750](apps/desktop/src/App.tsx#L4724)、[apps/desktop/src/App.test.ts:1641,1714-1715](apps/desktop/src/App.test.ts#L1641)、以及未清洗历史的提交 `8e9ad77`、`badbc22`、`1a38028`、`70729b8`、`bd2893c`、`6cccdf5`
   - **问题**：尽管仓库内置了 [scripts/privacy_scan_tracked.py](scripts/privacy_scan_tracked.py) 且运行结果为通过，但当前树中仍有示例配置、构建脚本、生产前端及 166+ 份状态文档暴露真实企业名称与开发者本地路径，且公开 Git 历史完整保留真实企业 ServiceNow QA 实例域名，存在持续的组织信息与合规暴露风险。
