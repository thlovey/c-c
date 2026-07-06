# 项目说明文档

本文档基于当前仓库源码整理，用于快速理解项目架构、核心模块职责和主要执行方法。当前项目根目录只包含 `src/` 源码和原有 `README.md`，未包含 `package.json`、构建脚本或 `.git` 元数据，因此本文重点说明代码结构与运行链路。

## 1. 项目定位

该项目是一套 TypeScript 编写的终端 AI 编程助手 CLI 源码。整体形态是：

- 运行时：Bun / Node 兼容风格，源码大量使用 `.js` 后缀导入 TypeScript 模块。
- UI：React + Ink 构建终端交互界面。
- 核心能力：终端对话、LLM 请求、工具调用、文件读写、命令执行、MCP 集成、插件/技能系统、远程桥接、多 Agent 任务、上下文压缩、权限控制等。
- 架构风格：入口快速分流 + 交互式 REPL + QueryEngine 会话生命周期 + query 循环 + tools/commands/services 分层。

## 2. 顶层结构

```text
src/
├── entrypoints/      # CLI、SDK、MCP 等入口适配层
├── main.tsx          # 主 CLI 初始化、参数解析、REPL/非交互模式启动
├── screens/          # REPL、Doctor、Resume 等完整终端界面
├── components/       # Ink UI 组件
├── hooks/            # React hooks 与权限、任务、输入、状态相关逻辑
├── commands/         # 用户斜杠命令实现
├── commands.ts       # 命令注册与命令合并
├── tools/            # 模型可调用工具实现
├── tools.ts          # 工具注册、筛选、工具池组装
├── Tool.ts           # 工具、权限、上下文、进度等核心类型定义
├── QueryEngine.ts    # 会话级查询引擎，面向 SDK/无头调用抽象
├── query.ts          # 单轮/多轮 LLM 查询循环与工具调用编排
├── services/         # API、MCP、OAuth、LSP、compact、analytics 等服务层
├── state/            # AppState 与 store
├── bridge/           # 远程控制 / IDE 桥接
├── remote/           # 远程会话管理
├── server/           # direct connect server/session
├── tasks/            # 本地任务、远程任务、多 Agent 任务
├── skills/           # 内置技能与用户技能加载
├── plugins/          # 内置插件入口
├── utils/            # 大量通用能力：配置、权限、消息、git、模型、文件等
├── context/          # React context 与运行指标/通知/语音等上下文
├── keybindings/      # 快捷键解析与绑定
├── vim/              # Vim 输入模式
├── memdir/           # 持久化 memory/CLAUDE.md 相关能力
├── migrations/       # 配置迁移
├── constants/        # 模型、提示词、限制、系统常量
├── types/            # 消息、权限、插件、日志等类型
└── native-ts/        # 少量原生 TS 工具实现
```

按文件数量看，`utils/`、`components/`、`commands/`、`tools/` 和 `services/` 是最大模块，也是阅读和修改时最常接触的区域。

## 3. 启动链路

### 3.1 `src/entrypoints/cli.tsx`

这是 CLI 的轻量 bootstrap 入口。它的设计目标是“先判断快速路径，必要时再加载完整 CLI”。

主要流程：

1. 设置少量环境变量，例如禁用 corepack 自动 pin。
2. 解析 `process.argv.slice(2)`。
3. 对特殊参数走快速路径：
   - `--version`
   - `--dump-system-prompt`
   - Chrome/MCP native host
   - bridge / remote-control
   - daemon / background sessions
   - template/self-hosted/environment runner
   - worktree + tmux
4. 没有命中特殊路径时，启动 early input capture，然后动态导入 `../main.js` 并执行 `main()`。

### 3.2 `src/main.tsx`

这是完整 CLI 主入口，负责：

- 启动性能埋点和预取：MDM 设置、keychain、GrowthBook、bootstrap 数据等。
- 读取配置、策略、远程托管设置、模型设置、插件、技能、MCP 配置。
- 使用 Commander 构建命令行参数和子命令。
- 初始化权限上下文、工具列表、命令列表、Agent 定义和 AppState。
- 根据模式进入：
  - 交互式 REPL；
  - headless/print/SDK 模式；
  - resume、remote、assistant、bridge 等特殊模式。

`main.tsx` 是系统的“装配层”，依赖很多，但业务执行通常下沉到 `screens/REPL.tsx`、`QueryEngine.ts`、`query.ts`、`tools/` 和 `services/`。

## 4. 核心对话数据流

一次典型交互式请求大致如下：

```text
用户输入
  ↓
PromptInput / REPL.tsx
  ↓
handlePromptSubmit / message queue / history
  ↓
query()
  ↓
services/api/claude.ts 发起流式 LLM 请求
  ↓
模型返回文本或 tool_use
  ↓
StreamingToolExecutor 或 runTools()
  ↓
权限检查 useCanUseTool / hooks / policy
  ↓
具体 Tool 执行
  ↓
tool_result 追加到 messages
  ↓
继续 query loop，直到 stop / max turns / compact / error
  ↓
REPL 渲染 Messages、任务状态、费用、通知等
```

无头/SDK 调用时，`QueryEngine` 承担会话级状态管理：

- 保存 `mutableMessages`；
- 保存文件读取缓存；
- 累计 usage/cost；
- 管理 abort controller；
- 将 prompt 转成消息并调用 `query()`；
- 把内部消息映射成 SDK 消息流。

## 5. 核心模块说明

### 5.1 命令系统：`commands/` 与 `commands.ts`

命令系统对应用户输入的斜杠命令，例如 `/help`、`/config`、`/mcp`、`/review`、`/compact`、`/memory` 等。

关键文件：

- `src/commands.ts`
  - 导入内置命令。
  - 定义 `INTERNAL_ONLY_COMMANDS`。
  - 使用 `COMMANDS = memoize(() => Command[])` 延迟生成命令列表。
  - `getCommands(cwd)` 合并内置命令、技能命令、插件命令和动态命令。
  - `filterCommandsForRemoteMode(commands)` 根据远程模式过滤安全命令。
- `src/types/command.ts`
  - 定义命令类型。
  - 命令通常分为 prompt command、local command、local JSX command 等。

新增命令一般需要：

1. 在 `src/commands/<name>/` 或 `src/commands/<name>.ts` 实现命令对象。
2. 在 `src/commands.ts` 中导入并加入 `COMMANDS()`。
3. 若命令涉及 UI，通常返回 Ink JSX 或进入对应组件。
4. 若命令只生成提示词，则实现 `getPromptForCommand`。

### 5.2 工具系统：`tools/`、`tools.ts` 与 `Tool.ts`

工具系统是模型可调用能力的核心，例如读文件、写文件、执行 shell、搜索、WebFetch、MCP、Agent、Todo 等。

关键文件：

- `src/Tool.ts`
  - 定义 `Tool`、`Tools`、`ToolUseContext`、`ToolPermissionContext`、`ToolResult`、`ToolProgress` 等核心类型。
  - `ToolUseContext` 包含命令、工具、MCP clients、AppState getter/setter、通知、权限相关回调等，是工具执行时的上下文入口。
  - `ToolPermissionContext` 保存当前权限模式、allow/deny/ask 规则和工作目录授权等信息。
- `src/tools.ts`
  - `getAllBaseTools()` 返回当前环境可能可用的基础工具。
  - `getTools(permissionContext)` 根据权限模式、环境变量、feature flag、MCP/Agent/Worktree 状态过滤工具。
  - `filterToolsByDenyRules()` 在暴露给模型前剔除被规则整体拒绝的工具。
  - `assembleToolPool()` 组装基础工具、MCP 工具、插件工具等完整工具池。
- `src/services/tools/toolExecution.ts`
  - 负责单个工具调用的校验、权限检查、hook、执行、错误归类、遥测和 tool_result 生成。
- `src/services/tools/toolOrchestration.ts`
  - 编排一批 tool_use blocks 的执行。
- `src/services/tools/StreamingToolExecutor.ts`
  - 支持流式工具执行和进度更新。

常见工具目录：

- `BashTool/`、`PowerShellTool/`：本地命令执行。
- `FileReadTool/`、`FileWriteTool/`、`FileEditTool/`：文件读写和编辑。
- `GrepTool/`、`GlobTool/`：代码搜索。
- `WebFetchTool/`、`WebSearchTool/`：网络内容获取和搜索。
- `AgentTool/`：子 Agent 创建与执行。
- `MCPTool/`、`ListMcpResourcesTool/`、`ReadMcpResourceTool/`：MCP 集成。
- `TaskCreateTool/`、`TaskUpdateTool/`、`TaskListTool/`、`TodoWriteTool/`：任务/待办。
- `EnterPlanModeTool/`、`ExitPlanModeTool/`：计划模式切换。

新增工具通常需要：

1. 在 `src/tools/<ToolName>/` 中实现工具对象。
2. 定义输入 schema、名称、描述、权限策略、执行函数和 UI。
3. 在 `src/tools.ts` 中注册。
4. 如涉及权限，补充 `utils/permissions` 或 hook 逻辑。
5. 如涉及模型提示，维护对应 `prompt.ts`。

### 5.3 查询引擎：`QueryEngine.ts` 与 `query.ts`

`QueryEngine` 是会话级抽象，`query()` 是 turn 级循环。

`src/QueryEngine.ts`：

- `QueryEngineConfig` 描述会话运行所需依赖：cwd、tools、commands、MCP clients、agents、权限函数、AppState getter/setter、初始消息、模型配置、预算等。
- `QueryEngine.submitMessage()` 是主要方法，接收用户 prompt，构建上下文并产出 SDK 消息流。
- 管理跨 turn 状态：消息数组、权限拒绝、文件缓存、usage、nested memory 等。

`src/query.ts`：

- `query(params)` 是 async generator，产出流式事件、消息、工具摘要、终止状态。
- `queryLoop()` 是核心循环，处理：
  - 用户消息和系统提示词；
  - token 预算；
  - auto compact / reactive compact；
  - LLM 请求；
  - tool_use 解析；
  - 工具执行；
  - stop hooks；
  - max turns / max output tokens 恢复；
  - terminal 状态。

### 5.4 API 服务：`services/api/`

`src/services/api/claude.ts` 是主要模型请求层，负责：

- 组装 Anthropic Beta Messages 请求参数。
- 合并系统提示词、用户上下文、工具 schema、MCP/Agent 上下文。
- 处理模型、thinking、effort、betas、cache scope、structured output、task budget 等参数。
- 流式读取 API 事件并转成内部 `StreamEvent` / `Message`。
- 统计 token、usage、cost、quota 和错误状态。

同目录还包括：

- `client.ts`：API client 构建。
- `errors.ts`：API 错误归类。
- `withRetry.ts`：重试逻辑。
- `bootstrap.ts`：启动数据。
- `filesApi.ts`：文件 API。
- `logging.ts`、`usage.ts` 等统计相关模块。

### 5.5 交互式 UI：`screens/REPL.tsx` 与 `components/`

`src/screens/REPL.tsx` 是交互式终端主界面，职责很重：

- 管理输入、消息列表、搜索、选择、复制、导出。
- 调用 `query()` 处理用户提交。
- 渲染权限弹窗、MCP elicitations、hook prompts、任务列表、Agent 视图。
- 连接 IDE、bridge、remote session、voice、插件提醒等外围能力。
- 维护 session history、file history、cost、compact、todos、background tasks。

UI 组件集中在 `src/components/`，典型组件：

- `PromptInput/`：输入框、footer、模式提示、队列命令。
- `messages/`：不同消息类型的渲染。
- `permissions/`：工具权限确认 UI。
- `mcp/`：MCP 设置和工具列表。
- `diff/`：diff 展示。
- `agents/`、`teams/`：Agent/团队相关界面。

底层终端渲染能力位于 `src/ink/`，这是对 Ink 渲染、布局、事件、文本测量等能力的封装。

### 5.6 状态层：`state/`

`src/state/AppStateStore.ts` 定义核心 `AppState`：

- 当前设置和模型。
- 权限上下文。
- MCP clients/tools/commands/resources。
- 插件状态。
- Agent definitions。
- file history、attribution、todos。
- bridge/remote 状态。
- task 状态、前台任务、Agent 视图等。

`src/state/AppState.tsx`、`store.ts` 和 `selectors.ts` 提供 React context、store 创建和选择器。

### 5.7 权限系统

权限系统分散在以下位置：

- `src/Tool.ts`：权限上下文类型。
- `src/hooks/useCanUseTool.ts`：交互式工具权限判断入口。
- `src/hooks/toolPermission/`：权限 UI、日志、不同 handler。
- `src/utils/permissions/`：权限模式、规则匹配、更新和初始化。
- `src/components/permissions/`：权限确认弹窗。
- `src/services/tools/toolExecution.ts`：工具执行前后运行权限检查和 hooks。

权限模式包含默认、计划、自动、绕过权限等多种形态，并会结合 CLI 参数、配置文件、组织策略、hook、classifier、sandbox 状态进行最终决策。

### 5.8 MCP、插件与技能

MCP：

- `src/services/mcp/` 管理 MCP 连接、配置、OAuth、server allowlist、channel permissions、资源读取等。
- `src/tools/MCPTool/`、`ListMcpResourcesTool/`、`ReadMcpResourceTool/` 将 MCP 能力暴露给模型。
- `src/components/mcp/` 提供交互式管理界面。

插件：

- `src/plugins/` 包含内置插件入口。
- `src/services/plugins/` 和 `src/utils/plugins/` 负责插件安装、加载、缓存、CLI 管理、遥测和重载。
- 插件可以贡献命令、技能、MCP server 等能力。

技能：

- `src/skills/bundled/` 放内置技能。
- `src/skills/loadSkillsDir.ts` 加载用户技能目录。
- `src/tools/SkillTool/` 让模型调用技能。
- `commands.ts` 会把技能暴露出的命令合并到命令列表。

### 5.9 Bridge、Remote 与多 Agent

Bridge：

- `src/bridge/` 实现本地 CLI 与 IDE/远端控制界面的双向通信。
- 关键模块包括 `bridgeMain.ts`、`bridgeMessaging.ts`、`bridgePermissionCallbacks.ts`、`replBridge.ts`、`sessionRunner.ts`。

Remote：

- `src/remote/` 管理远程 session、WebSocket、SDK 消息适配和权限桥。
- `src/server/` 提供 direct connect session。

多 Agent / 任务：

- `src/tools/AgentTool/` 创建子 Agent。
- `src/tasks/` 管理本地 shell task、本地 Agent task、远程 Agent task、in-process teammate task。
- `src/tools/TeamCreateTool/`、`TeamDeleteTool/`、`SendMessageTool/` 支持团队/Agent 间协作。
- `src/coordinator/` 在 feature flag 打开时提供 coordinator mode。

### 5.10 上下文、记忆与压缩

上下文：

- `src/context.ts` 生成系统和用户上下文。
- `src/constants/prompts.ts` 构建系统提示词。
- `src/utils/queryContext.ts`、`utils/systemPrompt.ts` 参与最终上下文组装。

记忆：

- `src/memdir/` 处理 memory 文件、路径扫描和相关记忆查找。
- `src/utils/claudemd.js` 相关模块负责 `CLAUDE.md` 注入。

压缩：

- `src/services/compact/` 处理 compact、auto compact、micro compact、session memory compact、post compact cleanup 等。
- `query.ts` 会在上下文接近限制或触发策略时调用这些能力。

## 6. 主要接口和方法速查

| 文件 | 关键方法/类型 | 作用 |
|---|---|---|
| `src/entrypoints/cli.tsx` | `main()` | 轻量入口，特殊参数快速分流，最终动态加载完整 CLI |
| `src/main.tsx` | `main()` | 完整 CLI 初始化、Commander 参数解析、REPL/headless 启动 |
| `src/commands.ts` | `getCommands(cwd)` | 汇总内置命令、技能命令、插件命令 |
| `src/commands.ts` | `filterCommandsForRemoteMode(commands)` | 远程模式命令过滤 |
| `src/tools.ts` | `getAllBaseTools()` | 返回环境内所有基础工具 |
| `src/tools.ts` | `getTools(permissionContext)` | 根据权限和环境生成可用工具列表 |
| `src/tools.ts` | `assembleToolPool(...)` | 合并基础工具、MCP、插件等工具池 |
| `src/Tool.ts` | `Tool` | 工具对象核心类型 |
| `src/Tool.ts` | `ToolUseContext` | 工具执行上下文 |
| `src/Tool.ts` | `ToolPermissionContext` | 工具权限上下文 |
| `src/QueryEngine.ts` | `QueryEngine.submitMessage()` | 会话级提交用户消息，输出 SDK 消息流 |
| `src/query.ts` | `query(params)` | 一轮对话的 async generator |
| `src/query.ts` | `queryLoop(...)` | LLM 请求、工具调用、compact、停止条件主循环 |
| `src/services/tools/toolExecution.ts` | 工具执行相关函数 | 权限、hook、执行、错误、tool_result 处理 |
| `src/services/api/claude.ts` | 模型请求相关函数 | 组装请求、流式响应、usage/cost/error 处理 |
| `src/screens/REPL.tsx` | `REPL` 组件 | 交互式终端主界面 |
| `src/state/AppStateStore.ts` | `AppState` | 应用级状态结构 |

## 7. 阅读建议

如果是第一次读这个项目，建议按以下顺序：

1. `README.md`：了解项目背景和宏观目录。
2. `src/entrypoints/cli.tsx`：看 CLI 如何进入主程序。
3. `src/main.tsx`：看配置、权限、工具、命令、MCP、插件如何被装配。
4. `src/screens/REPL.tsx`：看交互式界面如何提交用户输入。
5. `src/query.ts`：看一轮模型请求和工具调用如何循环。
6. `src/services/api/claude.ts`：看模型请求如何组装。
7. `src/tools.ts` + `src/Tool.ts`：看工具如何注册和执行。
8. `src/commands.ts`：看斜杠命令如何注册和扩展。
9. 按需深入 `services/mcp/`、`services/compact/`、`utils/permissions/`、`tasks/`。

## 8. 修改入口建议

常见需求与入口：

- 添加一个斜杠命令：从 `src/commands.ts` 和 `src/types/command.ts` 开始。
- 添加一个模型工具：从 `src/Tool.ts`、`src/tools.ts` 和相邻工具目录开始。
- 调整模型请求参数：查看 `src/services/api/claude.ts`。
- 调整对话循环：查看 `src/query.ts`。
- 调整交互式 UI：查看 `src/screens/REPL.tsx` 和 `src/components/`。
- 调整权限策略：查看 `src/hooks/useCanUseTool.ts`、`src/hooks/toolPermission/`、`src/utils/permissions/`。
- 调整 MCP：查看 `src/services/mcp/` 和 `src/tools/MCPTool/`。
- 调整插件加载：查看 `src/services/plugins/`、`src/utils/plugins/`。
- 调整上下文压缩：查看 `src/services/compact/`。
- 调整 session/history：查看 `src/utils/sessionStorage.ts`、`src/history.ts`、`src/assistant/sessionHistory.ts`。

## 9. 注意事项

- 当前仓库不是完整可直接构建的工程快照：根目录未见 `package.json`、锁文件、配置文件和构建脚本。
- 很多源码文件末尾包含 source map data，直接 `Get-Content -Raw` 会非常大，阅读时建议用 `Get-Content -TotalCount` 或 `rg` 定位。
- 代码中大量使用 `feature('...')` 做构建期 dead code elimination，实际可用能力取决于构建时 feature flag 和运行时配置。
- 多处存在 ant-only、external build、remote、daemon、KAIROS、BRIDGE_MODE 等条件分支，分析行为时需要结合环境变量和 feature flag。
- 权限系统、MCP、插件、远程桥接和多 Agent 相互交织，修改时建议沿着调用链小步验证。

