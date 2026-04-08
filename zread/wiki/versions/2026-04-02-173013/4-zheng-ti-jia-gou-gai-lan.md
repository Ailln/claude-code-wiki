Claude Code 是 Anthropic 开发的命令行工具，用于在终端环境中与 Claude AI 模型进行交互，执行软件工程任务如文件编辑、命令运行、代码搜索和工作流协调。本节将从第一性原则出发，系统性地解析该项目的核心架构模式。

## 架构总览

Claude Code 采用**模块化的分层架构设计**，基于 Bun 运行时和 React+Ink 终端 UI 框架构建。整体架构可划分为五个核心层次：入口层、引擎层、服务层、UI层和状态管理层，各层通过明确的契约接口进行通信。

```mermaid
graph TB
    subgraph 入口层
        CLI[cli.tsx<br/>命令行入口]
        Init[init.ts<br/>初始化系统]
        Bootstrap[bootstrap/state.ts<br/>全局状态]
    end
    
    subgraph 引擎层
        QueryEngine[QueryEngine.ts<br/>LLM查询引擎]
        Task[Task.ts<br/>任务系统]
        Tool[Tool.ts<br/>工具定义]
        Commands[commands.ts<br/>命令注册]
    end
    
    subgraph 服务层
        API[services/api<br/>API客户端]
        MCP[services/mcp<br/>MCP协议]
        Analytics[services/analytics<br/>分析遥测]
        Compact[services/compact<br/>上下文压缩]
    end
    
    subgraph UI层
        Ink[ink.ts<br/>Ink渲染器]
        Components[components/<br/>140+ UI组件]
        Screens[screens/<br/>全屏界面]
    end
    
    subgraph 状态管理
        AppState[state/AppState.tsx<br/>应用状态]
        Hooks[hooks/<br/>React Hooks]
    end
    
    CLI --> Init
    Init --> Bootstrap
    CLI --> QueryEngine
    QueryEngine --> Task
    QueryEngine --> Tool
    QueryEngine --> Commands
    QueryEngine --> API
    QueryEngine --> MCP
    AppState --> Hooks
    Hooks --> Components
    Components --> Ink
    QueryEngine --> AppState
```

Sources: [cli.tsx](src/entrypoints/cli.tsx#L1-L100), [init.ts](src/entrypoints/init.ts#L1-L100), [bootstrap/state.ts](src/bootstrap/state.ts#L1-L100), [QueryEngine.ts](src/QueryEngine.ts#L1-L100), [main.tsx](src/main.tsx#L1-L100)

## 核心组件解析

### 1. 入口层架构

入口层负责应用的生命周期管理和初始化流程，采用**多路径分支设计**以支持不同的执行模式。

**CLI入口点** (`src/entrypoints/cli.tsx`) 实现了智能路径分发机制：快速路径如 `--version` 零模块加载直接返回；`--dump-system-prompt` 用于提示词敏感性评估；`--daemon-worker` 支持后台守护进程模式；以及 MCP 服务器模式 (`--claude-in-chrome-mcp`, `--computer-use-mcp`)。这种设计显著优化了启动性能，通过延迟加载策略将启动时间压缩至最小。

**初始化系统** (`src/entrypoints/init.ts`) 采用备忘录模式 (`memoize`) 确保单次执行，执行关键初始化步骤：启用配置系统、应用环境变量、设置优雅关闭钩子、初始化遥测和事件日志、预连接 Anthropic API。该模块通过性能检查点 (`profileCheckpoint`) 进行细粒度的启动性能追踪。

**Bootstrap状态** (`src/bootstrap/state.ts`) 维护全局单例状态，包括会话ID、项目根目录、成本追踪、遥测计数器等。该模块严格限制全局状态的增长，采用 "DO NOT ADD MORE STATE HERE" 的防御性注释策略，确保状态管理的可维护性。

Sources: [cli.tsx](src/entrypoints/cli.tsx#L1-L42), [init.ts](src/entrypoints/init.ts#L57-L100), [bootstrap/state.ts](src/bootstrap/state.ts#L31-L100)

### 2. 引擎层核心

引擎层是 Claude Code 的**核心业务逻辑层**，负责 LLM 交互、任务编排和工具协调。

**QueryEngine** (`src/QueryEngine.ts`, 1296行) 是 LLM 查询的核心引擎，实现了完整的消息处理管道：系统提示词构建、用户输入处理、工具调用协调、响应流处理、成本追踪、会话存储等。该引擎通过 `query()` 函数驱动整个对话流程，集成了记忆加载 (`loadMemoryPrompt`)、文件历史快照 (`fileHistoryMakeSnapshot`)、工具权限检查等关键能力。

**Task系统** (`src/Task.ts`) 定义了六种任务类型：`local_bash` (本地Shell命令)、`local_agent` (本地智能体)、`remote_agent` (远程智能体)、`in_process_teammate` (进程内协作者)、`local_workflow` (本地工作流)、`monitor_mcp` (MCP监控)。每个任务具有标准化的生命周期状态：`pending → running → completed/failed/killed`。任务ID采用前缀+随机字节的设计（如 'b' + 8字节随机数），提供约2.8万亿种组合以抵抗暴力攻击。

**Tool定义** (`src/Tool.ts`, 792行) 提供了工具系统的类型契约，定义了工具输入JSON Schema、验证结果类型、权限上下文 (`ToolPermissionContext`)、工具进度数据等核心类型。权限上下文包含模式 (`mode`)、工作目录映射、允许/拒绝/询问规则集，以及旁路权限模式可用性标志。

Sources: [QueryEngine.ts](src/QueryEngine.ts#L1-L100), [Task.ts](src/Task.ts#L6-L100), [Tool.ts](src/Tool.ts#L1-L150)

### 3. 命令与工具系统

Claude Code 实现了**双轨制的可扩展架构**：命令系统用于用户交互入口，工具系统用于 LLM 执行能力。

| 系统 | 文件 | 数量 | 用途 | 注册机制 |
|------|------|------|------|----------|
| **命令系统** | [commands.ts](src/commands.ts#L1-L100) | ~50+ | 用户斜杠命令入口 | Commander.js 集成 |
| **工具系统** | [tools/](src/tools) | ~40+ | LLM 可调用能力 | 动态注册 + Schema验证 |

**命令系统**通过 [commands.ts](src/commands.ts#L1-L100) 注册所有斜杠命令，包括核心命令：`/init` (项目初始化)、`/commit` (Git提交)、`/review` (代码审查)、`/doctor` (诊断工具)、`/mcp` (MCP管理) 等，以及条件性命令（通过 `feature()` 特性开关控制）：`/bridge` (远程控制)、`/voice` (语音模式)、`/assistant` (助手模式)。命令模块位于 [commands/](src/commands) 目录，每个命令独立实现，支持清晰的模块边界。

**工具系统**位于 [tools/](src/tools) 目录，包含40+工具实现：文件操作类 (`FileReadTool`, `FileEditTool`, `FileWriteTool`)、代码搜索类 (`GrepTool`, `GlobTool`, `LSPTool`)、执行类 (`BashTool`, `PowerShellTool`)、网络类 (`WebFetchTool`, `WebSearchTool`)、协调类 (`AgentTool`, `TaskCreateTool`, `SendMessageTool`)、MCP类 (`MCPTool`, `ListMcpResourcesTool`)。每个工具遵循标准化结构：工具实现文件、UI组件、提示词定义、常量配置。

Sources: [commands.ts](src/commands.ts#L1-L100), [tools directory](src/tools)

### 4. 服务层集成

服务层提供**外部系统集成和业务能力支撑**，位于 [services/](src/services) 目录，包含20+服务模块。

| 服务类别 | 关键模块 | 核心功能 |
|----------|----------|----------|
| **API通信** | [services/api](src/services/api) | Claude API客户端、认证、错误处理、重试机制 |
| **MCP协议** | [services/mcp](src/services/mcp) | MCP服务器连接管理、资源列表、OAuth认证、通道权限 |
| **上下文管理** | [services/compact](src/services/compact) | 自动压缩、微压缩、时间压缩、会话记忆压缩 |
| **遥测分析** | [services/analytics](src/services/analytics) | Datadog集成、第一方事件日志、GrowthBook特性开关 |
| **记忆系统** | [services/SessionMemory](src/services/SessionMemory), [memdir](src/memdir) | 会话记忆、持久化记忆目录、团队记忆同步 |

**API客户端** ([services/api](src/services/api)) 实现了多层通信能力：[claude.ts](src/services/api/claude.ts) 提供核心 Claude API 调用能力；[bootstrap.ts](src/services/api/bootstrap.ts) 获取启动数据；[errors.ts](src/services/api/errors.ts) 实现错误分类和可重试错误判断；[withRetry.ts](src/services/api/withRetry.ts) 提供指数退避重试策略。

**MCP集成** ([services/mcp](src/services/mcp)) 实现了 Model Context Protocol 的完整支持：[client.ts](src/services/mcp/client.ts) 管理服务器连接；[types.ts](src/services/mcp/types.ts) 定义连接类型；[channelPermissions.ts](src/services/mcp/channelPermissions.ts) 实现通道权限控制；[officialRegistry.ts](src/services/mcp/officialRegistry.ts) 提供官方 MCP 服务器注册表。

Sources: [services directory](src/services)

### 5. UI层架构

UI层基于**React + Ink 框架**构建终端用户界面，采用组件化设计模式。

**Ink集成** ([ink.ts](src/ink.ts)) 封装了 Ink 渲染器，通过 `ThemeProvider` 包装所有渲染调用，提供统一的主题支持。导出核心组件：`Box`, `Text`, `Button`, `Link`, `Newline`，以及交互钩子：`useInput`, `useApp`, `useStdin`, `useSelection`。

**组件体系** ([components/](src/components)) 包含140+ React组件：核心布局组件 (`App.tsx`, `FullscreenLayout.tsx`)、消息渲染组件 (`Message.tsx`, `MessageRow.tsx`, `Messages.tsx`)、交互组件 (`TextInput.tsx`, `SearchBox.tsx`, `GlobalSearchDialog.tsx`)、状态显示组件 (`StatusLine.tsx`, `MemoryUsageIndicator.tsx`)、工具UI组件（每个工具配套的 UI.tsx）、以及复杂功能组件 (`Onboarding.tsx`, `Doctor.tsx`, `Diff相关组件`)。

**设计系统** ([components/design-system](src/components/design-system)) 提供主题基础设施：`ThemeProvider`, `ThemedBox`, `ThemedText`, 颜色系统，确保一致的视觉体验。

Sources: [ink.ts](src/ink.ts#L1-L80), [components directory](src/components)

### 6. 状态管理架构

状态管理采用**集中式状态存储 + React Hooks 访问模式**，实现可预测的状态流转。

**AppState架构** ([state/AppState.tsx](src/state/AppState.tsx#L1-L150)) 通过 `AppStateProvider` React Context 提供状态容器，使用 `createStore` 创建状态存储。`useAppState` 钩子允许组件订阅状态切片，通过 `Object.is` 比较确保仅在选中值变化时重渲染。该设计避免了返回新对象的常见陷阱，要求选择已存在的子对象引用。

**AppStateStore** ([state/AppStateStore.ts](src/state/AppStateStore.ts)) 定义完整的应用状态结构，包含：提示输入状态、消息列表、任务状态、工具权限上下文、UI状态标志、模型设置、会话配置等。状态更新通过 `store.setState` 函数进行，支持函数式更新以访问前状态。

**Hooks体系** ([hooks/](src/hooks)) 包含80+自定义钩子：核心交互钩子 (`useTextInput`, `useInputBuffer`, `useTypeahead`)、状态订阅钩子 (`useSettings`, `useMergedClients`, `useMergedCommands`)、工具能力钩子 (`useCanUseTool`, `useDirectConnect`)、外部集成钩子 (`useIDEIntegration`, `useReplBridge`)、性能钩子 (`useVirtualScroll`, `useDeferredHookMessages`)。

Sources: [AppState.tsx](src/state/AppState.tsx#L37-L150), [hooks directory](src/hooks)

## 数据流与交互模式

Claude Code 实现了**清晰的数据流架构**，遵循单向数据流原则。

```mermaid
sequenceDiagram
    participant User as 用户
    participant CLI as CLI入口
    participant QueryEngine as QueryEngine
    participant AppState as AppState
    participant Tool as Tool系统
    participant API as API服务
    
    User->>CLI: 输入命令/提示词
    CLI->>QueryEngine: processUserInput()
    QueryEngine->>AppState: 获取当前状态
    QueryEngine->>API: 发送Claude请求
    API-->>QueryEngine: 返回响应流
    QueryEngine->>Tool: 解析工具调用
    Tool->>AppState: 更新任务状态
    Tool->>User: 执行工具操作
    Tool-->>QueryEngine: 返回工具结果
    QueryEngine->>AppState: 更新消息列表
    QueryEngine->>User: 渲染响应
```

Sources: [QueryEngine.ts](src/QueryEngine.ts#L1-L100), [AppState.tsx](src/state/AppState.tsx#L37-L150)

## 特性开关与代码裁剪

项目采用 **Bun bundle 特性开关系统**实现编译时代码裁剪，通过 `feature()` 函数控制条件性代码的包含。

| 特性开关 | 功能模块 | 影响范围 |
|----------|----------|----------|
| `DAEMON` | 守护进程模式 | 后台任务执行 |
| `BRIDGE_MODE` | 远程控制桥接 | IDE集成、远程会话 |
| `KAIROS` | 助手模式 | 智能助手功能 |
| `VOICE_MODE` | 语音输入 | 语音转文字 |
| `COORDINATOR_MODE` | 协调器模式 | 多智能体协调 |
| `WORKFLOW_SCRIPTS` | 工作流脚本 | 自动化工作流 |

特性开关通过动态导入和条件性 `require` 实现，确保外部构建中不包含内部特性代码。例如：
```typescript
const bridge = feature('BRIDGE_MODE')
  ? require('./commands/bridge/index.js').default
  : null
```

Sources: [cli.tsx](src/entrypoints/cli.tsx#L86-L93), [commands.ts](src/commands.ts#L60-L95)

## Bridge通信架构

Bridge系统是 Claude Code 的**远程控制和IDE集成核心**，实现了复杂的会话管理和JWT认证机制。

[bridge/](src/bridge) 目录包含核心模块：[bridgeMain.ts](src/bridge/bridgeMain.ts#L1-L100) 实现主循环逻辑，包括会话创建、工作分配、状态轮询；[bridgeApi.ts](src/bridge/bridgeApi.ts) 提供API客户端封装；[jwtUtils.ts](src/bridge/jwtUtils.ts) 实现JWT令牌刷新调度；[sessionRunner.ts](src/bridge/sessionRunner.ts) 提供会话创建器；[types.ts](src/bridge/types.ts) 定义Bridge类型契约。

Bridge采用**轮询机制**定期检查会话状态，实现了指数退避配置：连接重试初始2秒，上限120秒，放弃600秒；通用重试初始500毫秒，上限30秒。多会话创建通过 GrowthBook 开关 `tengu_ccr_bridge_multi_session` 控制。

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L1-L100), [bridge directory](src/bridge)

## 目录结构总览

```text
src/
├── main.tsx (4683行)        # 主入口，Commander.js CLI编排
├── QueryEngine.ts (1295行)  # LLM查询引擎核心
├── commands.ts (754行)      # 命令注册表
├── tools.ts (389行)         # 工具注册表
├── Tool.ts (792行)          # 工具类型定义
├── Task.ts (125行)          # 任务系统定义
│
├── entrypoints/             # 入口系统
│   ├── cli.tsx             # CLI入口点
│   ├── init.ts             # 初始化逻辑
│   └── sdk/                # SDK入口
│
├── commands/                # 命令实现 (~50个)
├── tools/                   # 工具实现 (~40个)
├── components/              # UI组件 (~140个)
├── hooks/                   # React Hooks (~80个)
├── services/                # 服务层 (~20个模块)
├── utils/                   # 工具函数库 (~150个模块)
│
├── state/                   # 状态管理
│   ├── AppState.tsx        # React状态容器
│   ├── AppStateStore.ts    # 状态定义
│   └── store.ts            # 存储实现
│
├── bridge/                  # Bridge通信系统
├── ink/                     # Ink渲染器定制
├── bootstrap/               # 启动状态
├── memdir/                  # 持久化记忆
├── tasks/                   # 任务执行器
├── remote/                  # 远程会话管理
├── coordinator/             # 多智能体协调
├── keybindings/             # 键绑定系统
├── vim/                     # Vim模式
├── voice/                   # 语音输入
├── plugins/                 # 插件系统
├── skills/                  # 技能系统
├── migrations/              # 配置迁移
└── schemas/                 # Zod配置验证
```

Sources: [README.md](README.md#L54-L94), [src directory](src)

## 下一步阅读建议

基于本架构概览，建议按照以下顺序深入阅读：

1. **核心引擎理解**：阅读 [QueryEngine核心引擎](5-queryenginehe-xin-yin-qing) 理解 LLM 交互管道和消息处理流程

2. **工具系统深入**：
   - [工具定义与注册机制](6-gong-ju-ding-yi-yu-zhu-ce-ji-zhi) 理解工具类型系统和注册流程
   - [权限控制模型](7-quan-xian-kong-zhi-mo-xing) 理解工具权限的三级控制机制
   - [工具实现最佳实践](8-gong-ju-shi-xian-zui-jia-shi-jian) 学习工具实现的标准化模式

3. **命令系统探索**：
   - [命令注册与类型系统](9-ming-ling-zhu-ce-yu-lei-xing-xi-tong) 理解 Commander.js 集成模式
   - [常用命令解析](10-chang-yong-ming-ling-jie-xi) 分析关键命令的实现策略

4. **服务集成理解**：
   - [API客户端与认证流程](11-apike-hu-duan-yu-ren-zheng-liu-cheng) 理解 Claude API 通信机制
   - [MCP协议集成](12-mcpxie-yi-ji-cheng) 学习 MCP 服务器连接管理
   - [上下文压缩服务](13-shang-xia-wen-ya-suo-fu-wu) 理解会话上下文优化策略

5. **UI框架研究**：
   - [Ink渲染器核心](14-inkxuan-ran-qi-he-xin) 理解终端 React 渲染机制
   - [主题与样式系统](15-zhu-ti-yu-yang-shi-xi-tong) 学习设计系统架构
   - [关键交互组件](16-guan-jian-jiao-hu-zu-jian) 分析核心交互模式

6. **状态管理掌握**：
   - [AppState架构设计](17-appstatejia-gou-she-ji) 理解集中式状态存储模式
   - [React Hooks体系](18-react-hooksti-xi) 学习自定义钩子的设计模式

7. **Bridge通信深入**：
   - [远程控制主循环](19-yuan-cheng-kong-zhi-zhu-xun-huan) 理解 Bridge 轮询机制
   - [会话管理与JWT认证](20-hui-hua-guan-li-yu-jwtren-zheng) 学习会话生命周期管理

8. **高级特性研究**：
   - [特性开关与代码裁剪](21-te-xing-kai-guan-yu-dai-ma-cai-jian) 理解编译时优化策略
   - [多智能体协作模式](22-duo-zhi-neng-ti-xie-zuo-mo-shi) 学习智能体协调架构
   - [Vim模式实现](23-vimmo-shi-shi-xian) 理解编辑器模式集成