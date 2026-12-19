# servicenow-automation 代码审查与开发路线（讨论稿）

> 生成：两份独立审查——主审 Codex CLI（gpt-6.2-astra，reasoning high），第二意见 agy（gemini-4-neon-high，一次性副本中只读运行）。整合与关键点人工复核：Grok Bot。2026-11-29（UTC+7）。原定主审 Claude Code Opus 5.5 max 在 20:33 触顶 5 小时限额（22:30 UTC+7 恢复）。两份原文见 `reviews/`。只读产出，未改仓库。

审查基线：`HEAD 1ed4d83`（11-28，Create LICENSE）；`v0.1.0` 标签指向 `4626cf4`，代码树与 HEAD 一致。150 个提交，34 个远程分支，535 个跟踪文件。

## 结论：渐进重构，不推倒重写

两位审查者**各自独立**得出同一结论。

- **保留**：`core / ai / kb / profiles / adapters` 五个共享包职责清楚，依赖单向无环。已有约 32 个 Vitest 文件（约 460 个用例），覆盖审批门、URL 白名单、脱敏和 CLI。重写会丢掉这些安全约束的回归保护。
- **不能维持现状**：主进程是最后一道安全边界，现在有几处没守住（见下文 P0）。另外 Electron 35 已停止支持，开着 `sandbox:false`，`App.tsx` 有 8,859 行，公开仓库还在泄露隐私。
- **顺序**：先修主进程授权和公开仓库隐私，再加 CI，再升级 Electron、开沙箱，最后拆 `App.tsx`。只拆文件解决不了填错工单或越界打开文件的问题。

## P0 必修（已人工核对代码）

| # | 问题 | 位置 | 谁发现 | 修法 / 验收 |
|---|---|---|---|---|
| 1 | **主进程写死审批短语**：`execute: true` 和 `approvalPhrase: getRequiredQaAutofillApprovalPhrase("qa")` 在 main 里直接填好。core 层的“操作员输入短语”审批门，在桌面端等于不存在 | `apps/desktop/electron/main.ts:263-272` | agy（Codex 未提；Grok 已核实） | 改为由渲染层传入操作员当次输入的短语，在 main 里校验。补一个负例测试：不带短语或短语错误时拒绝 |
| 2 | **打开文件接口没有目录边界**：`join(projectRoot, relativePath)` 后直接 `shell.openPath`。注释写着“路径不是用户输入”，但 IPC 并没有强制这一点 | `apps/desktop/electron/worktree-ipc.ts:68-83`、`preload.ts:17-30` | 两者 | 改传白名单文档 ID，由 main 映射成路径，再用 `resolve` 校验在根目录内。9 个 worktree 维护通道不进生产包 |
| 3 | **IPC 不校验来源**：设置了 renderer URL 环境变量就能改加载的页面，所有 `ipcMain.handle` 都不检查 `senderFrame` | `main.ts:63-81`、`:303`、`:328` | 两者 | 打包版固定加载本地 UI，拦截 `will-navigate` 和 `setWindowOpenHandler`，每个处理器统一校验来源 |
| 4 | **QA 实例校验的依据来自请求本身**：请求里的目标 URL 可以覆盖环境 URL，后续校验又以这个 URL 的主机为准 | `main.ts:94`、`packages/profiles/src/service-now-environments.ts:118-128`、`target-url.ts:33` | Codex | 从独立配置读取批准的实例。验收：同一域名体系下未经批准的实例被拒绝 |
| 5 | **draft 未做 schema 校验**：只检查是不是对象，就当作 `TicketDraft` 用 | `apps/desktop/electron/operator-ipc-safety.ts:37` | 两者 | 用已有的 `TicketDraftSchema.safeParse` |
| 6 | **公开仓库隐私**：示例配置含真实公司名和个人网盘本地路径；构建脚本、`App.tsx`、`App.test.ts` 和约 163 份 `docs/status` 含本机路径；构建产物的元数据也会带出构建机路径；Git 历史里还有真实 QA 实例域名 | `packages/profiles/demo-*/profile.json`、`scripts/packaging/build-windows-rc.sh:30`、`scripts/generate-release-metadata.sh:102`、`apps/desktop/package.json:67`；历史提交 `bdb182d`、`8e9ad77`、`badbc22`、`1a38028`、`c292e7a` 等 | 两者 | 见下节。另外，`privacy_scan_tracked.py` 显示通过，不代表内容已经匿名，需要扩展规则 |

## P1 / P2

| 级别 | 问题 | 位置 |
|---|---|---|
| P1 | Electron `^35.2.1`（锁定 35.7.5）已于 2025-09 停止支持（[官方时间表](https://releases.electronjs.org/schedule)），需升级到受支持的主版本 | `apps/desktop/package.json:30` |
| P1 | `sandbox:false`，而且测试把它写死为期望值。根因是 preload 输出 `.mjs`，应改为 CJS preload 后再开沙箱 | `window-preferences.ts:14-18`、`.test.ts:14`、`preload-path.ts` |
| P1 | 下载的 Chromium（约 150MB）没有校验 SHA-256 或签名；主进程里同步执行 `execFileSync git` 和 `Expand-Archive`，会卡住主进程 | `chromium-provisioner.ts:59-106,194-219`、`worktree-ipc.ts` |
| P1 | 没有 CI：仓库里没有 `.github/workflows`；Python 桥接测试没接入 `pnpm test` | 根 `package.json` |
| P1 | 同时打开多张工单时默认选第一张，测试也接受这种行为，应改为要求操作员选定 | `packages/adapters/src/qa-autofill-runtime.ts:1159`、`.test.ts:418` |
| P1 | 浏览器子入口导出的 `wsl-utils` 直接读 `process.env`，渲染进程里可能白屏；用 Node 跑的 SSR 测试发现不了 | `packages/adapters/src/wsl-utils.ts:12-17`、`browser.ts:4` |
| P2 | 脱敏规则只匹配 `passwd`，漏掉 `password`、`Authorization: Bearer` 和私钥块（已核实） | `packages/ai/src/redaction-gate.ts:84` |
| P2 | 发布元数据脚本把 shell 变量拼进 `python3 -c` 字符串，有注入风险 | `scripts/generate-release-metadata.sh:86-111` |
| P2 | 桌面 tsconfig 的 include 写错文件名（`electron-vite` 应为 `electron.vite`）；node 和 web 共用一份 tsconfig | `apps/desktop/tsconfig.json` |
| P2 | 仓库卫生：34 个远程分支；`docs/status` 314 份文档；约 17.6MB 的 mp4 和 mp3 被跟踪 | — |

## 公开仓库隐私：怎么修

1. **当前树（必做，低风险）**：`demo-yageo` 改名为 `demo-generic`，换成中性示例，清理脚本、测试和文档里的本机路径。元数据生成器只写相对路径。扩展隐私扫描：加企业词表、`/home/*`、`C:\Users\*` 和 UNC 路径规则，并加入 CI。
2. **Git 历史（需要 Alan 决定）**：
   - 方案 A：用 `git filter-repo` 改写历史后强推。优点是公开历史里查不到。缺点是所有 SHA 和 `v0.1.0` 标签都会变，已有的 fork 和克隆仍保留旧历史，GitHub 缓存视图还需要联系支持清除。强推之前必须先做 `git clone --mirror` 备份。
   - 方案 B：不改历史，只修当前树。代价是信息仍可通过 `git show` 查到。
   - **建议**：仓库刚公开（LICENSE 11-28 才加），fork 很少，现在改写成本最低，**倾向方案 A**。如果 QA 实例域名属于公司敏感信息，更应该做。

## App.tsx 拆分顺序（两份审查合并）

1. **纯逻辑先出**：i18n 四种语言（约 2,400 行）、草稿模板、队列转换、导出器。先用现有测试锁定输出。
2. **QA 会话控制器**：用一个状态机统一管理启动、验证、确认、填充和结束。超时和迟到的结果由 main 持有，替换手写定时器（约 L3542–3730）。
3. **开发验收卡片隔离**：L4512–5200 的 4 张卡只在 DEV 构建里加载，和 worktree IPC 一起从生产包移除。
4. **视图拆分**：设置、来源与草稿、QA 操作、运行时诊断，加 ErrorBoundary。`styles.css`（7,492 行）同步按模块拆。
5. **测试改造**：把读取源码字符串的断言改成 Testing Library 加 jsdom 的行为断言。

## 讨论用路线图

| 阶段 | 范围 | 验收 | 估算 |
|---|---|---|---|
| **v0.1.1 止血** | P0 #1–#6（当前树部分）；worktree IPC 只在 DEV 开放；补 CI（冻结锁文件安装、typecheck、test、Python 桥接测试、privacy:scan、build） | 每个 P0 都有负例测试；CI 在 PR 上全绿；构建产物元数据里没有绝对路径 | 3–5 人日 |
| **v0.1.2 历史清理（若选方案 A）** | 先做镜像备份，再 filter-repo、强推、重打标签，清理 34 个分支，媒体文件移到 Release，`docs/status` 归档 | 新克隆的全部历史扫描为 0 命中 | 1 人日（另需 Alan 决定） |
| **v0.2 加固与拆分** | 升级 Electron，CJS preload，`sandbox:true`，CSP；Chromium 下载加摘要校验，改异步解压；按上节拆 App.tsx；tsconfig 分 node 和 web；windows-latest 打包冒烟 | 打包版 Electron 启动测试通过；App.tsx 不超过约 800 行；用例数不减少 | 8–12 人日 |
| **v0.3 试点化** | 用 safeStorage 保存密钥；DeepSeek 和可插拔 LLM 接入真实传输层；加强脱敏规则；拆分 `qa-autofill-runtime.ts`（2,606 行）和 `browser-session.ts`（1,754 行）；用 Playwright 测 Electron 端到端；代码签名；`SECURITY.md` | 端到端主链路回归通过；签名安装包可用 | 10–15 人日 |

## 建议的前 3 步

1. **先做隐私当前树清理和 P0 #1、#2**：工作量最小，风险最高。用 Codex 实现，Claude Code 审查（22:30 后），agy 做第二审查。
2. **补 CI 门禁**，让后续每个 PR 都过 typecheck、test、隐私扫描和 build。
3. **Alan 决定是否改写历史**。决定后先做镜像备份，再执行。

## 待 Alan 决定的问题

1. 公开历史是否用 filter-repo 改写（方案 A 或 B）？QA 实例域名是否属于公司敏感信息？
2. 产品定位：v0.3 的目标是在 Yageo/Chilisin 内部试点，还是做成通用开源工具？这决定 profile 和 KB 怎么设计。
3. 外部 AI 用哪家：DeepSeek，还是公司内网 LLM？
4. worktree、发布管理这类开发者功能，是移出桌面应用改成独立脚本，还是只在 DEV 构建保留？
5. 34 个分支和 314 份阶段文档，是否全部归档（打 tag 后删除分支）？

## 依据

- 代码：`1ed4d83`（2026-11-28）全树；关键文件见上表行号。Grok 已亲自核对 `main.ts:255-272`、`worktree-ipc.ts:60-83`、`redaction-gate.ts:80-90`。
- 历史：`bdb182d`、`8e9ad77`（05-18），`badbc22`、`1a38028`（05-19），`c292e7a`（05-24）。
- 外部：[Electron 发布时间表](https://releases.electronjs.org/schedule)（2026-11-29 查阅）。
- 原始审查：`reviews/servicenow-automation.codex-review.md`、`reviews/servicenow-automation.agy-review.md`；11-29 Claude 只读审查摘要 `/workspace/repo-review-20261129/_reviews/servicenow-automation.txt`。
