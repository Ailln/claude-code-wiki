Claude Code 是 Anthropic 开发的终端交互式 AI 编程助手，它将 Claude 大语言模型的能力集成到开发者的日常工作流中，支持文件编辑、命令执行、代码库搜索、Git 操作等完整软件开发任务。本文档将帮助您快速理解项目架构并开始使用 Claude Code。

## 系统架构概览

Claude Code 采用 **Bun 运行时 + React/Ink 终端UI + Commander.js CLI框架** 的技术栈，整体架构遵循分层设计原则：入口层负责命令解析与路由，服务层处理认证与外部集成，工具层实现具体操作逻辑，UI层提供交互界面。

```mermaid
graph TB
    subgraph Entry["入口层"]
        CLI["cli.tsx<br/>命令行入口"]
        Main["main.tsx<br/>主程序编排"]
        Init["init.ts<br/>初始化流程"]
    end
    
    subgraph Core["核心层"]
        QueryEngine["QueryEngine.ts<br/>LLM查询引擎"]
        Context["context.ts<br/>上下文收集"]
        Tools["tools.ts<br/>工具注册"]
        Commands["commands.ts<br/>命令注册"]
    end
    
    subgraph Services["服务层"]
        API["api/<br/>Anthropic API客户端"]
        Auth["auth.ts<br/>认证管理"]
        MCP["mcp/<br/>MCP协议集成"]
        Compact["compact/<br/>上下文压缩"]
    end
    
    subgraph UI["界面层"]
        REPL["REPL.tsx<br/>交互式界面"]
        Ink["ink/<br/>React渲染器"]
        Components["components/<br/>UI组件库"]
    end
    
    CLI --> Main --> Init
    Main --> QueryEngine
    Main --> Tools
    Main --> Commands
    QueryEngine --> API
    QueryEngine --> Context
    Main --> REPL
    REPL --> Ink
    REPL --> Components
    Tools --> MCP
    Context --> Compact
```

**核心设计理念**：项目采用模块化的工具注册机制，每个工具独立定义输入schema、权限模型和执行逻辑；命令系统通过统一注册表管理，支持交互式命令（`local-jsx`类型）和纯函数命令（`local`类型）；特性开关通过 `bun:bundle` 的 `feature()` 函数实现编译时代码裁剪，确保不同构建版本仅包含必要代码。

Sources: [src/entrypoints/cli.tsx](src/entrypoints/cli.tsx#L1-L100), [src/main.tsx](src/main.tsx#L1-L150), [src/entrypoints/init.ts](src/entrypoints/init.ts#L1-L200), [src/Tool.ts](src/Tool.ts#L1-L150)

## 启动流程解析

Claude Code 的启动流程经过精心优化，采用多阶段初始化策略以最小化模块加载延迟。**阶段一**处理快速路径检测（`--version`、`--dump-system-prompt` 等零依赖命令）；**阶段二**加载启动分析器并执行配置初始化；**阶段三**异步预加载认证信息与远程配置；**阶段四**渲染 REPL 交互界面。

| 启动阶段 | 关键操作 | 性能优化策略 |
|---------|---------|-------------|
| 快速路径 | 检测 `--version`/`-v` | 零模块加载，MACRO.VERSION 直接输出 |
| 配置初始化 | `enableConfigs()` + `init()` | 并行预加载 MDM 配置与 Keychain 凭证 |
| 认证预取 | `startKeychainPrefetch()` | 65ms 同步操作异步化 |
| 界面渲染 | `launchRepl()` | React Compiler + Ink 虚拟列表 |

**关键优化点**：`cli.tsx` 入口通过动态 `import()` 延迟加载主程序模块，确保快速路径命令在 ~50ms 内完成；`main.tsx` 在导入前启动 `startMdmRawRead()` 和 `startKeychainPrefetch()` 两个异步进程，将原本阻塞的 100-200ms TLS 握手和 65ms Keychain 读取与后续模块评估并行执行。

Sources: [src/entrypoints/cli.tsx](src/entrypoints/cli.tsx#L1-L100), [src/main.tsx](src/main.tsx#L1-L50), [src/setup.ts](src/setup.ts#L1-L100)

## 基础使用流程

### 交互式会话启动

启动 Claude Code 后进入 REPL（Read-Eval-Print Loop）交互界面，您可以直接输入自然语言指令，Claude 会根据任务性质自动选择合适的工具执行：

```mermaid
flowchart LR
    A["用户输入指令"] --> B{"任务类型判断"}
    B -->|文件操作| C["FileEditTool<br/>FileWriteTool"]
    B -->|命令执行| D["BashTool"]
    B -->|代码搜索| E["GrepTool<br/>GlobTool"]
    B -->|网络请求| F["WebFetchTool<br/>WebSearchTool"]
    B -->|子任务创建| G["AgentTool"]
    C --> H["权限检查"]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I["执行并返回结果"]
    I --> J["更新对话历史"]
    J --> A
```

**交互示例**：输入 `帮我重构 utils/format.ts 中的日期格式化函数`，Claude 会自动调用 `FileReadTool` 读取文件内容，分析代码结构后调用 `FileEditTool` 进行重构，必要时通过 `BashTool` 运行测试验证修改正确性。

Sources: [src/screens/REPL.tsx](src/screens/REPL.tsx#L1-L150), [src/tools.ts](src/tools.ts#L1-L100)

### 常用命令速查表

Claude Code 提供丰富的斜杠命令系统，通过 `/` 前缀快速访问特定功能：

| 命令 | 功能描述 | 典型使用场景 |
|------|---------|-------------|
| `/init` | 创建项目配置文件 | 新项目初始化，生成 CLAUDE.md 指导文件 |
| `/doctor` | 系统诊断工具 | 检查环境配置、认证状态、依赖完整性 |
| `/commit` | Git 提交助手 | 自动生成提交消息，创建规范的 Git commit |
| `/review` | 代码审查 | 分析代码质量，提供改进建议 |
| `/compact` | 上下文压缩 | 当对话历史过长时压缩历史记录节省 token |
| `/mcp` | MCP 服务器管理 | 配置和管理外部 MCP 工具服务器 |
| `/config` | 配置管理 | 查看/修改全局和项目级配置 |
| `/memory` | 持久化记忆管理 | 管理跨会话的持久化知识存储 |
| `/cost` | 成本查询 | 查看当前会话的 token 使用成本 |
| `/help` | 命令帮助 | 显示所有可用命令及说明 |

**命令类型区分**：`local-jsx` 类型命令（如 `/doctor`、`/help`）返回 React 组件渲染交互式界面；`local` 类型命令（如 `/commit`）直接执行逻辑并返回结果文本；部分命令通过 `feature()` 条件编译仅在内部版本启用。

Sources: [src/commands.ts](src/commands.ts#L1-L100), [src/commands/help/index.ts](src/commands/help/index.ts#L1-L11), [src/commands/doctor/index.ts](src/commands/doctor/index.ts#L1-L13)

### 项目初始化流程

使用 `/init` 命令可为项目创建定制化的配置文件，该命令采用三阶段智能流程：

```mermaid
flowchart TB
    subgraph Phase1["阶段一:需求确认"]
        A1["询问配置文件类型<br/>CLAUDE.md / CLAUDE.local.md"]
        A2["询问是否创建 Skills 和 Hooks"]
    end
    
    subgraph Phase2["阶段二:代码库分析"]
        B1["子代理扫描项目结构"]
        B2["读取关键文件<br/>package.json / README / CI配置"]
        B3["检测构建/测试/格式化命令"]
    end
    
    subgraph Phase3["阶段三:交互补充"]
        C1["AskUserQuestion 补充信息"]
        C2["生成配置提案"]
        C3["用户确认后写入文件"]
    end
    
    Phase1 --> Phase2 --> Phase3
    B3 --> C1
    C2 --> C3
```

**配置文件作用**：`CLAUDE.md` 是项目级指导文件，包含团队共享的架构知识、编码规范、常用工作流，Claude Code 在每个会话启动时自动加载该文件；`CLAUDE.local.md` 是个人级偏好文件（gitignored），存储用户特定的角色信息、沙箱URL、测试数据路径；`Skills` 提供按需调用的可复用工作流；`Hooks` 实现确定性的事件触发脚本（如文件编辑后自动格式化）。

Sources: [src/commands/init.ts](src/commands/init.ts#L1-L100)

## 工具系统概览

Claude Code 的核心能力通过工具系统实现，每个工具定义清晰的责任边界和权限控制机制：

| 工具类别 | 核心工具 | 输入Schema示例 | 权限级别 |
|---------|---------|---------------|---------|
| 文件操作 | `FileReadTool`<br/>`FileWriteTool`<br/>`FileEditTool` | `filePath: string`<br/>`content: string` | 目录白名单校验 |
| 命令执行 | `BashTool` | `command: string`<br/>`timeout: number` | 可执行命令过滤 |
| 搜索工具 | `GrepTool`<br/>`GlobTool` | `pattern: string`<br/>`path: string` | 无敏感操作 |
| 网络工具 | `WebFetchTool`<br/>`WebSearchTool` | `url: string` | 外部访问需确认 |
| 智能体工具 | `AgentTool`<br/>`SkillTool` | `prompt: string` | 子任务权限继承 |
| 任务管理 | `TaskCreateTool`<br/>`TaskUpdateTool` | `description: string` | 用户确认创建 |

**权限控制模型**：工具执行前经过 `ToolPermissionContext` 检查，根据配置的 `PermissionMode`（`default`、`plan`、`auto`、`bypassPermissions`）决定是否弹出确认对话框或自动执行；`alwaysAllowRules` 和 `alwaysDenyRules` 提供细粒度的规则配置，可针对特定工具或文件路径设置固定策略。

Sources: [src/tools.ts](src/tools.ts#L1-L100), [src/Tool.ts](src/Tool.ts#L1-L150)

## 认证与配置管理

### 认证方式

Claude Code 支持多种认证方式，优先级顺序为：OAuth 令牌 → API Key Helper → 环境变量 → 配置文件存储：

```mermaid
flowchart TB
    A["启动认证检查"] --> B{"是否受管OAuth上下文?"}
    B -->|是| C["使用 CLAUDE_CODE_REMOTE<br/>或 claude-desktop 令牌"]
    B -->|否| D{"是否有 OAuth 令牌?"}
    D -->|有| E["验证并刷新 OAuth 令牌"]
    D -->|无| F{"是否配置 API Key Helper?"}
    F -->|有| G["执行 helper 命令获取密钥"]
    F -->|无| H{"检查环境变量?"}
    H -->|ANTHROPIC_API_KEY| I["使用环境变量密钥"]
    H -->|无| J["尝试 Keychain 存储"]
    E --> K["认证成功"]
    G --> K
    I --> K
    J --> K
    C --> K
```

**配置优先级**：全局配置存储在 `~/.claude/settings.json`，项目配置存储在 `.claude/settings.local.json`；配置合并采用分层覆盖策略，项目配置优先于全局配置；`getGlobalConfig()` 函数通过 `memoize` 缓存避免重复解析。

Sources: [src/utils/auth.ts](src/utils/auth.ts#L1-L100), [src/utils/config.ts](src/utils/config.ts#L1-L150)

### 系统诊断工具

当遇到配置问题或环境异常时，使用 `/doctor` 命令进行全面诊断：

| 诊断类别 | 检查项 | 失败时的建议操作 |
|---------|-------|----------------|
| 运行环境 | Node.js 版本 ≥ 18 | 升级 Node.js 或使用 Bun |
| 认证状态 | OAuth/API Key 有效性 | 运行 `/login` 重新认证 |
| Git 配置 | `.git` 目录检测 | 确认在 Git 仓库中运行 |
| MCP 服务 | 已配置服务器连通性 | 检查 MCP 配置文件语法 |
| 文件权限 | 工作目录读写权限 | 调整目录权限或切换目录 |
| 依赖完整性 | 关键模块加载状态 | 检查安装完整性 |

**诊断流程**：`/doctor` 命令加载 `screens/Doctor.tsx` 组件，通过一系列检查函数收集环境状态，将问题分类展示并提供修复建议；诊断结果同时记录到内部日志系统用于问题追踪。

Sources: [src/commands/doctor/index.ts](src/commands/doctor/index.ts#L1-L13), [src/screens/Doctor.tsx](src/screens/Doctor.tsx#L1-L50)

## 下一步学习建议

完成快速上手后，建议按以下顺序深入学习 Claude Code 的核心机制：

- **环境诊断深入**：阅读 [环境诊断工具](3-huan-jing-zhen-duan-gong-ju) 了解完整的诊断能力和配置修复策略
- **架构全景理解**：查阅 [整体架构概览](4-zheng-ti-jia-gou-gai-lan) 掌握分层设计的完整细节
- **核心引擎原理**：研读 [QueryEngine核心引擎](5-queryenginehe-xin-yin-qing) 理解 LLM 交互的底层实现
- **工具系统精通**：依次学习 [工具定义与注册机制](6-gong-ju-ding-yi-yu-zhu-ce-ji-zhi)、[权限控制模型](7-quan-xian-kong-zhi-mo-xing)、[工具实现最佳实践](8-gong-ju-shi-xian-zui-jia-shi-jian)
- **命令系统定制**：探索 [命令注册与类型系统](9-ming-ling-zhu-ce-yu-lei-xing-xi-tong) 和 [常用命令解析](10-chang-yong-ming-ling-jie-xi)

Claude Code 的设计遵循"简单上手、深度可控"原则，您可以在日常使用中逐步探索高级功能，同时本 wiki 提供完整的源码解析帮助您理解每个模块的实现细节。