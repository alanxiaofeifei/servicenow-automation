# servicenow-automation v0.1.0 代码审查

**结论：渐进重构。** 五个共享包已有清晰、无环的依赖方向，值得保留。优先修复 Electron 主进程对调用来源、QA 目标和本地文件的授权，再拆分工作台。单纯把 `App.tsx` 切成小文件，解决不了填错工单或打开越界文件的问题。证据见 `packages/*/package.json`、`apps/desktop/electron/main.ts:73`、`apps/desktop/electron/worktree-ipc.ts:73`、`packages/adapters/src/qa-autofill-runtime.ts:1159`。

审查基线为当前 HEAD `1ed4d83`。`v0.1.0` 标签指向 `4626cf4`，两者的 `apps/`、`packages/`、`scripts/`、根包配置和锁文件一致。隐私检查还覆盖了本地全部引用所及的 278 个提交。全程只读，未安装依赖，未提交或推送。实际运行了两个只读 Python 检查，结果列在第 2 节。

## 1. 架构

| 单元 | 职责及实际依赖方向 | 证据 |
|---|---|---|
| `core` | 定义草稿、上下文和配置的 Zod schema，承载工作流、字段计划和真实动作审批规则。没有反向依赖其他工作区包。 | `packages/core/package.json`、`packages/core/src/schemas/index.ts:47`、`packages/core/src/real-action-gate.ts:91` |
| `profiles` | 把示例配置与映射组装成领域对象，解析环境并校验目标 URL。依赖 `core`。 | `packages/profiles/src/profile-service.ts:10`、`packages/profiles/src/service-now-environments.ts:104`、`packages/profiles/src/target-url.ts:22` |
| `ai`、`kb` | `ai` 提供模拟草稿、外部模型接口和脱敏审批；`kb` 提供文章加载与本地检索。两包各自依赖 `core`。 | `packages/ai/src/index.ts`、`packages/ai/src/deepseek-provider.ts:63`、`packages/kb/src/local-directory.ts`、`packages/kb/src/search/index.ts` |
| `adapters` | 接收手工输入，管理专用浏览器会话，通过 CDP 检查和填充字段。依赖 `core`、`profiles`。浏览器端有单独入口。 | `packages/adapters/package.json`、`packages/adapters/src/browser.ts`、`packages/adapters/src/browser-session.ts`、`packages/adapters/src/qa-autofill-runtime.ts` |
| `apps/cli`、`apps/desktop` | 两个应用组合上述五包。CLI 有独立命令入口；桌面 renderer 使用 `adapters/browser` 和 `kb/browser`，特权操作经 preload 交给 main。 | `apps/cli/src/main.ts:3`、`apps/cli/src/cli.ts:5`、`apps/desktop/src/App.tsx:3`、`apps/desktop/electron.vite.config.ts:14` |

**`App.tsx` 的拆分顺序。** 该文件有 8,859 行。翻译、草稿转换、组件、IPC 类型、超时和导出都在同一模块；一些测试还会读取这个文件的源码。建议分三步，每步都能单独验收。

1. **先移出纯逻辑。** 按语言拆翻译资源，将草稿模板、队列转换、验证记录导出移入各自模块。保留原输出，先用现有测试验证翻译键、草稿字段和导出格式。证据见 `apps/desktop/src/App.tsx:1674`、`:2959`、`:6402`、`:7479`，以及 `apps/desktop/src/App.test.ts:11`。
2. **再集中管理 QA 会话。** 用一个控制器管理启动、验证、待确认、填充和结束状态。当前 90 秒超时只更新界面并丢弃迟到结果，已经发给 main 的动作仍可能完成。应让 main 持有操作状态，界面重试前能查明上次动作是否结束。证据见 `apps/desktop/src/App.tsx:3542`、`:3694`、`:3708`，以及 `apps/desktop/electron/main.ts:245`。
3. **最后拆视图。** 沿现有组件拆出设置、来源与草稿、QA 操作、运行时诊断四块，让 `App` 负责布局和选择状态。把依赖单文件源码字符串的断言改为用户行为或 IPC 契约断言，避免移动代码就破坏测试。证据见 `apps/desktop/src/App.tsx:3035`、`:5226`、`:5894`、`:7904`、`:8229`，以及 `apps/desktop/src/App.test.ts:287`。

**Electron 分层。** 三个构建入口已经分开。main 创建窗口、保存 CDP 端点、注册处理器；preload 用固定通道暴露操作；renderer 发起请求。建议保留这个方向，把 QA 会话、运行时安装、工作树管理拆成三组处理器，共用主进程的来源校验和请求解析。开发工作树操作只在明确的维护模式注册，尤其是能移动文件的归档操作。证据见 `apps/desktop/electron.vite.config.ts:14`、`apps/desktop/electron/main.ts:45`、`:115`、`:288`、`:328`、`apps/desktop/electron/preload.ts:3`。

## 2. 测试与 CI

| 检查 | 本次结果 | 能说明什么 |
|---|---|---|
| Vitest | 静态清点 **32 个测试文件**：桌面 9、CLI 2、core 10、profiles 3、adapters 3、AI 3、KB 2。当前克隆没有安装工作区依赖，未运行 Vitest、类型检查或构建。 | 已有领域规则、URL、审批、脱敏、浏览器驱动和 CLI 子进程入口测试。没有实测行或分支覆盖率。证据见 `apps/cli/src/bin.test.ts:9`、`packages/adapters/src/qa-autofill-runtime.test.ts:205`、`packages/ai/src/redaction-gate.test.ts`、根 `package.json`。 |
| Python 桥接测试 | **3 项通过**。 | 验证本地桥接的目标主机规则。根 `pnpm test` 仅递归执行工作区脚本，需要在 CI 中单列这组测试。证据见 `scripts/local-cdp-bridge.test.py:13`、`package.json`。 |
| 仓库隐私扫描 | **通过，枚举 535 个跟踪文件**。 | 脚本按既定模式扫描当前跟踪文本，跳过部分目录、二进制和读取失败项。第 4 节的命中说明，绿灯不能证明公开内容已匿名化。证据见 `scripts/privacy_scan_tracked.py:46`、`:58`、`:74`。 |

**可以接入 CI，当前仓库没有可复现的 CI 门禁。** 根目录已固定 `pnpm@9.15.4`，有锁文件及 `typecheck`、`test`、`build`、`privacy:scan` 入口；当前跟踪树中没有 `.github/workflows/` 或其他常见流水线配置。建议 PR 上执行冻结锁文件安装、类型检查、Vitest、Python 桥接测试、隐私扫描和构建。Windows 增设打包后启动测试，验证实际 preload 加载、桥接可用和错误来源被拒绝，可用本地模拟页面完成。证据见 `package.json`、`pnpm-lock.yaml`、`apps/desktop/electron/packaging-config.test.ts:8`、`docs/test/windows-clean-machine-validation-2026-06-07.md`。

当前最大的覆盖缺口是**真实窗口里的权限和交互**。`App.test.ts` 主要依靠服务端静态渲染，也读取源码检查字符串；工作树测试模拟了 Electron、文件系统和子进程。优先补三个回归场景：非主窗口请求被拒绝、同一实例打开两张工单时停止填充、界面超时后重试不会与旧动作重叠。证据见 `apps/desktop/src/App.test.ts:45`、`:295`、`apps/desktop/electron/worktree-ipc.test.ts:4`、`packages/adapters/src/qa-autofill-runtime.test.ts:418`。

## 3. 安全

| 边界 | 审查判断与处置 | 证据 |
|---|---|---|
| 窗口隔离 | `contextIsolation: true`、`nodeIntegration: false` 已生效；`sandbox: false` 也被测试固定。当前优先选择 `.mjs` preload。应先产出适配沙箱的 preload，再启用沙箱，并用打包产物验收。 | `apps/desktop/electron/window-preferences.ts:14`、`apps/desktop/electron/window-preferences.test.ts:14`、`apps/desktop/electron/preload-path.ts:7` |
| 页面与 IPC 来源 | 设置了 renderer URL 环境变量就会加载对应页面，打包模式没有独立限制。特权处理器也没有统一核对发送窗口、主 frame 和页面来源。应限制开发 URL、约束导航，并在 main 对每次调用做来源校验。 | `apps/desktop/electron/main.ts:63`、`:73`、`:81`、`:303`、`:328` |
| preload 暴露面 | 固定通道、未暴露通用 `invoke` 值得保留。但桥同时提供安装浏览器、打开文件和执行归档；进度订阅直接把 Electron 事件交给页面回调。应只转发校验后的进度数据，并由订阅方法返回注销函数。 | `apps/desktop/electron/preload.ts:4`、`:9`、`:17`、`:29` |
| 请求与目标校验 | 已拒绝非 QA 模式，URL 也校验 HTTPS、域名和落地路径。但 `draft` 只判断为对象就断言为 `TicketDraft`，请求还可影响用于校验的 QA 主机。应在 main 使用已有 `TicketDraftSchema.safeParse`，并从独立配置取得批准的实例。 | `apps/desktop/electron/operator-ipc-safety.ts:25`、`:37`、`packages/core/src/schemas/index.ts:47`、`packages/profiles/src/service-now-environments.ts:118`、`packages/profiles/src/target-url.ts:33` |
| 密钥与会话 | 外部 AI 默认关闭，启用时从调用选项或环境取得密钥，在内存中交给注入的传输层；该实现未见持久化密钥库。ServiceNow 采用手工登录，专用浏览器 profile 会持久化会话。main 保存 CDP 端点并从启动响应中剥离它。应分别管理 API 密钥与浏览器会话的生命周期。 | `packages/ai/src/deepseek-provider.ts:51`、`:68`、`:95`、`packages/profiles/src/service-now-environments.ts:56`、`packages/adapters/src/browser-session.ts:1256`、`apps/desktop/electron/main.ts:419` |
| Electron 与浏览器运行时 | 桌面声明 `^35.2.1`，锁定 **35.7.5**；35 系列已于 **2025-09-02** 结束支持，应升级至仍受支持的主版本。专用 Chromium 另走下载流程，安装时检查可执行文件存在，未见独立摘要或签名验证；两条更新链应分别验收。 | `apps/desktop/package.json:30`、`pnpm-lock.yaml:80`、`apps/desktop/electron/chromium-provisioner.ts:194`、`:219`。[Electron 官方支持时间表](https://releases.electronjs.org/schedule) |

## 4. 公开仓库隐私

下表仅列风险类型、仓库相对路径和确认含有该内容的提交。`demo-*` 遮蔽目录名中的组织标识。历史哈希表示可核对的快照。对其中一个开发者主目录特征的交叉检查，在 HEAD 匹配到 167 个跟踪文本，其中 163 个位于 `docs/status/`。下表对重复状态文档列代表路径；二进制画面和音轨未逐帧核验。

| 类型 | 路径 | 提交哈希 |
|---|---|---|
| 组织标识、Windows 本地知识库路径 | `packages/profiles/demo-*/profile.json` | `bdb182d`、`4626cf4`、`1ed4d83` |
| 组织标识出现在目录名 | `packages/profiles/demo-*/mappings/assignment-mappings.json`、`packages/profiles/demo-*/mappings/category-mappings.json` | `1ed4d83` |
| 组织标识出现在代码或测试 | `packages/profiles/src/profile-service.ts`、`packages/profiles/src/profile-service.test.ts`、`apps/cli/src/cli.ts`、`packages/ai/src/mock-ai-provider.test.ts` | `1ed4d83` |
| 组织标识出现在文档 | `docs/architecture.md`、`docs/plans/2026-05-18-p0-implementation-plan.md`、`docs/prompts/gpt-5.5-pro/next-architecture-review.md`、`docs/status/phase-T3-rc-privacy-security-audit-2026-06-05.md` | `1ed4d83` |
| 开发者主目录、工作区或 UNC 路径 | `scripts/packaging/build-windows-rc.sh`、`apps/desktop/src/App.test.ts`、`docs/test/windows-clean-machine-validation-2026-06-07.md` | `4626cf4`、`1ed4d83` |
| 开发者工作区路径 | `docs/status/overnight-current-state-2026-06-04.md` | `7287ba1`、`1ed4d83` |
| 开发者本地路径 | `docs/video/servicenow-automation-intro-demo/README.md` | `a5a6ecf`、`1ed4d83` |
| 历史组织或实例标识 | `apps/desktop/src/App.tsx`、`apps/desktop/src/App.test.ts`、`packages/profiles/src/service-now-environments.ts`、`packages/profiles/src/service-now-environments.test.ts`、`docs/field-trial/servicenow-environment-strategy.md` | `badbc22` |
| 历史组织标识 | `docs/field-trial/pr97-manual-acceptance-handoff.md`、`docs/field-trial/windows-operator-quickstart.md`、`packages/core/src/qa-incident-defaults.ts`、`packages/core/src/qa-incident-defaults.test.ts`、`packages/adapters/src/qa-autofill-runtime.test.ts` | `c292e7a` |

## 5. 仓库卫生

- **修复发布产物的路径来源。** 打包脚本有机器专属默认值；元数据生成器还会把构建机路径写入 JSON，桌面打包配置随后把 JSON 纳入安装包。即使清理已经提交的文档，下次构建仍可能重新带出本机信息。公开产物只需包名、相对位置和校验信息。证据见 `scripts/packaging/build-windows-rc.sh:30`、`scripts/generate-release-metadata.sh:102`、`apps/desktop/package.json:67`。
- **归档应尊重当前发布指针。** 元数据读取以 `CURRENT.txt` 为准，清理预览却按修改时间保留最新 ZIP。两者不一致时，归档可能移动当前包；同阶段配套文件的宽泛匹配也可能重新选中应保留的 ZIP。建议读同一指针、去重，再对固定清单执行归档。证据见 `apps/desktop/electron/worktree-ipc.ts:263`、`:557`、`:573`、`:627`。
- **收紧跟踪边界。** `.gitignore` 已覆盖环境文件、浏览器 profile、日志和多种录制产物，锁文件也已提交。仍有演示 MP4 和 MP3 被跟踪，其中 MP4 约 17.6 MB；535 个跟踪文件中有 314 个属于 `docs/status/`。建议明确公开媒体例外，把反复包含机器路径的交付日志移出公开发布流程。证据见 `.gitignore`、`pnpm-lock.yaml`、`docs/assets/video/`、`docs/video/servicenow-automation-intro-demo/assets/`、`docs/status/`。
- **补全类型检查入口。** 桌面 `tsconfig` 的 `include` 写作 `electron-vite.config.ts`，实际文件名是 `electron.vite.config.ts`。修正这一处即可让 `typecheck` 按预期覆盖构建配置。证据见 `apps/desktop/tsconfig.json`、`apps/desktop/electron.vite.config.ts`。

## 6. 重构决策

**采用渐进重构，保留 monorepo 和五个共享包。** 第一批修复主进程授权、QA 实例绑定和多工单选择，同时堵住发布元数据的隐私泄漏。第二批建立 CI 和打包态冒烟测试，升级 Electron、启用沙箱。第三批按第 1 节顺序拆分工作台。这样每批都有可观察的验收结果，也能保留已覆盖的领域规则、CLI 入口和模拟工作流。证据见 `packages/core/src/real-action-gate.test.ts`、`apps/cli/src/bin.test.ts`、`apps/desktop/electron/window-preferences.test.ts`、`apps/desktop/src/App.test.ts`。

## 7. 最担心的五个具体缺陷

| 优先级 | 缺陷、影响与验收条件 | 文件与行号 |
|---|---|---|
| 1 | **拥有桥接能力的页面缺少来源约束。** 环境变量可改变加载页面，main 又未验证请求来自受信主窗口的顶层 frame。验收时应证明打包版固定加载本地 UI，其他来源调用特权处理器会被拒绝。 | `apps/desktop/electron/main.ts:73`、`apps/desktop/electron/main.ts:303` |
| 2 | **打开文件接口没有目录边界。** main 将 renderer 提供的路径拼接后直接交给系统默认程序，允许请求指向工作区外。建议改传允许的文档 ID，由 main 映射并验证最终文件。 | `apps/desktop/electron/preload.ts:21`、`apps/desktop/electron/worktree-ipc.ts:73` |
| 3 | **QA 主机的校验依据也来自本次请求。** 符合格式要求的目标可覆盖环境 URL，后续校验又以该 URL 的主机为准。这样无法独立证明实例确属获准 QA 环境。验收时应保证同域名体系下未经批准的另一实例仍被拒绝。 | `apps/desktop/electron/main.ts:94`、`packages/profiles/src/service-now-environments.ts:128`、`packages/profiles/src/target-url.ts:33` |
| 4 | **多张工单同时打开时默认选第一张。** 即使页面指纹验证通过，也可能从最初就选错了操作者想处理的工单。现有测试明确接受这种选择。应在目标不唯一时停止，待操作者选定后再验证和填充。 | `packages/adapters/src/qa-autofill-runtime.ts:1159`、`packages/adapters/src/qa-autofill-runtime.test.ts:418` |
| 5 | **发布流程能把构建机路径带入交付包。** 元数据生成和打包配置共同形成泄漏路径，清理示例配置无法修复它。验收应检查实际构建产物中的元数据，只包含可公开的相对定位信息。 | `scripts/generate-release-metadata.sh:102`、`apps/desktop/package.json:67` |

模型：GPT-6（Codex）