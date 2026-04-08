本文档深入解析 Claude Code 的常用命令实现机制，涵盖命令分类、参数处理、状态管理和最佳实践。通过典型命令案例，展示不同命令类型的实现模式，帮助开发者理解命令系统的运作原理，并为自定义命令开发提供参考范式。

## 命令分类与架构概览

Claude Code 的命令系统采用**类型驱动架构**，根据命令执行方式分为三大类型，每类命令拥有独特的执行路径、返回值结构和适用场景。命令注册中心在 [commands.ts](src/commands.ts) 中集中管理，通过懒加载机制和条件编译实现启动性能优化与功能裁剪。

```mermaid
graph TB
    A[命令系统架构] --> B[命令类型分类]
    B --> C[local-jsx<br/>React组件命令]
    B --> D[local<br/>本地命令]
    B --> E[prompt<br/>提示命令]
    
    C --> F[返回 React UI]
    D --> G[返回文本结果]
    E --> H[生成模型提示]
    
    F --> I[交互式界面]
    G --> J[即时反馈]
    H --> K[触发模型推理]
    
    A --> L[命令注册中心]
    L --> M[静态命令列表]
    L --> N[动态命令加载<br/>Skills/Plugins/MCP]
    
    M --> O[内置命令]
    N --> P[条件加载<br/>Feature Flags/Auth]
    
    style C fill:#e1f5ff
    style D fill:#f0f8f0
    style E fill:#fff4e1
```

### 命令类型定义与特性对比

| 类型 | 执行方式 | 返回值 | 适用场景 | 典型示例 |
|------|---------|--------|---------|---------|
| **local-jsx** | 渲染 React 组件 | `React.ReactNode` | 需要复杂交互界面的命令 | `/help`, `/config`, `/mcp`, `/model` |
| **local** | 直接执行本地逻辑 | `LocalCommandResult` | 快速反馈、非交互式操作 | `/cost`, `/compact`, `/clear` |
| **prompt** | 生成提示文本给模型 | `ContentBlockParam[]` | 需要模型理解并执行的任务 | `/init`, `/review`, `/statusline` |

命令类型定义在 [types/command.ts](src/types/command.ts#L1-L217)，通过类型系统确保每类命令实现其必需的接口规范。三种类型各有职责边界：local-jsx 处理用户界面交互，local 执行即时本地操作，prompt 将复杂任务委派给模型推理。

Sources: [types/command.ts](src/types/command.ts#L1-L217), [commands.ts](src/commands.ts#L1-L250)

## 核心命令实现解析

### 交互式界面命令

local-jsx 类型命令通过 React 组件实现复杂交互界面，这些命令通常涉及多步骤用户操作、状态切换或配置管理。命令实现遵循**组件分离模式**：元数据定义在 `index.ts`，UI 实现独立在组件文件中，通过 `load()` 懒加载避免启动时加载重型依赖。

#### `/help` - 帮助界面展示

帮助命令是最简洁的 local-jsx 实现，展示所有可用命令和操作指南。其实现直接返回预构建的帮助组件，无需参数处理：

```typescript
// src/commands/help/help.tsx
export const call: LocalJSXCommandCall = async (onDone, { options: { commands } }) => {
  return <HelpV2 commands={commands} onClose={onDone} />;
};
```

命令元数据定义仅包含类型、名称和懒加载声明：

```typescript
// src/commands/help/index.ts
const help = {
  type: 'local-jsx',
  name: 'help',
  description: 'Show help and available commands',
  load: () => import('./help.js'),
} satisfies Command
```

#### `/config` - 配置管理界面

配置命令同样采用简洁实现，直接渲染设置面板组件，并指定默认打开的配置标签页。命令上下文传递给组件以访问状态管理接口：

```typescript
// src/commands/config/config.tsx
export const call: LocalJSXCommandCall = async (onDone, context) => {
  return <Settings onClose={onDone} context={context} defaultTab="Config" />;
};
```

local-jsx 命令的通用实现模式为：接收 `onDone` 回调和 `context` 参数，返回 React 组件，组件内部通过回调通知命令完成。这种模式将命令生命周期控制权交给组件，支持异步交互和多步骤流程。

Sources: [help/index.ts](src/commands/help/index.ts#L1-L11), [help/help.tsx](src/commands/help/help.tsx#L1-L11), [config/config.tsx](src/commands/config/config.tsx#L1-L7)

### 即时反馈命令

local 类型命令直接执行本地逻辑，立即返回文本结果，不涉及 React UI 渲染。这类命令适合快速状态查询、简单操作触发，支持非交互模式运行。

#### `/cost` - 成本统计展示

成本命令检查用户订阅状态，返回当前会话成本统计或订阅使用提示。命令根据用户身份动态决定显示内容：

```typescript
// src/commands/cost/cost.ts
export const call: LocalCommandCall = async () => {
  if (isClaudeAISubscriber()) {
    // 订阅用户显示特殊提示
    let value = currentLimits.isUsingOverage 
      ? '使用超额额度' 
      : '使用订阅额度'
    return { type: 'text', value }
  }
  // API用户直接显示成本
  return { type: 'text', value: formatTotalCost() }
}
```

命令元数据包含条件隐藏逻辑，根据用户类型决定命令可见性：

```typescript
// src/commands/cost/index.ts
const cost = {
  type: 'local',
  name: 'cost',
  description: 'Show the total cost and duration of the current session',
  get isHidden() {
    // Ant用户始终可见，订阅用户隐藏
    return process.env.USER_TYPE === 'ant' ? false : isClaudeAISubscriber()
  },
  supportsNonInteractive: true, // 支持非交互模式
  load: () => import('./cost.js'),
} satisfies Command
```

#### `/compact` - 上下文压缩

压缩命令是最复杂的 local 实现，涉及多种压缩策略选择、钩子执行、状态清理。命令首先尝试 Session Memory 压缩，失败后回退到传统压缩流程：

```typescript
// src/commands/compact/compact.ts
export const call: LocalCommandCall = async (args, context) => {
  let { messages } = context
  messages = getMessagesAfterCompactBoundary(messages)
  
  const customInstructions = args.trim()
  
  // 优先尝试 Session Memory 压缩
  if (!customInstructions) {
    const sessionMemoryResult = await trySessionMemoryCompaction(messages, context.agentId)
    if (sessionMemoryResult) {
      return {
        type: 'compact',
        compactionResult: sessionMemoryResult,
        displayText: buildDisplayText(context),
      }
    }
  }
  
  // 回退到传统压缩流程
  const microcompactResult = await microcompactMessages(messages, context)
  // ... 执行完整压缩流程
}
```

压缩命令定义包含参数提示和条件启用：

```typescript
// src/commands/compact/index.ts
const compact = {
  type: 'local',
  name: 'compact',
  description: 'Clear conversation history but keep a summary in context',
  isEnabled: () => !isEnvTruthy(process.env.DISABLE_COMPACT), // 环境变量控制
  supportsNonInteractive: true,
  argumentHint: '<optional custom summarization instructions>',
  load: () => import('./compact.js'),
} satisfies Command
```

Sources: [cost/index.ts](src/commands/cost/index.ts#L1-L24), [cost/cost.ts](src/commands/cost/cost.ts#L1-L25), [compact/index.ts](src/commands/compact/index.ts#L1-L16), [compact/compact.ts](src/commands/compact/compact.ts#L1-L100)

### 模型驱动命令

prompt 类型命令生成提示文本发送给模型，让模型理解并执行复杂任务。这类命令将业务逻辑委派给模型推理能力，适合需要语义理解、多步骤决策的场景。

#### `/init` - 项目初始化

初始化命令是最复杂的 prompt 实现，包含多阶段交互流程、代码库探测、用户访谈。命令提示分为多个阶段：询问设置目标、探索代码库、填充信息缺口、编写配置文件：

```typescript
// src/commands/init.ts
const init: Command = {
  type: 'prompt',
  name: 'init',
  description: 'Set up a minimal CLAUDE.md (and optionally skills and hooks)',
  contentLength: 0,
  source: 'builtin',
  async getPromptForCommand() {
    // 返回长达数千行的提示文本
    return [{ type: 'text', text: NEW_INIT_PROMPT }]
  },
}
```

提示文本采用**阶段化设计**，明确定义每个阶段的目标、探测内容、决策约束。提示包含具体指令如"Phase 1: Ask what to set up"、"Phase 2: Explore the codebase"，让模型按照结构化流程执行。

#### `/review` - PR 代码审查

审查命令生成简洁的审查提示，指导模型执行 GitHub PR 分析：

```typescript
// src/commands/review.ts
const LOCAL_REVIEW_PROMPT = (args: string) => `
  You are an expert code reviewer. Follow these steps:
  1. If no PR number is provided, run \`gh pr list\`
  2. Run \`gh pr view <number>\` to get PR details
  3. Run \`gh pr diff <number>\` to get the diff
  4. Analyze changes and provide thorough review
  PR number: ${args}
`

const review: Command = {
  type: 'prompt',
  name: 'review',
  description: 'Review a pull request',
  progressMessage: 'reviewing pull request',
  async getPromptForCommand(args): Promise<ContentBlockParam[]> {
    return [{ type: 'text', text: LOCAL_REVIEW_PROMPT(args) }]
  },
}
```

prompt 命令通过 `getPromptForCommand` 方法接收参数字符串和上下文，返回 `ContentBlockParam[]` 数组传递给模型。提示文本通常包含任务描述、执行步骤、输出格式要求。

Sources: [init.ts](src/commands/init.ts#L1-L257), [review.ts](src/commands/review.ts#L1-L58), [statusline.tsx](src/commands/statusline.tsx#L1-L24)

## 参数处理与解析模式

命令参数通过 `args` 字符串传递，命令实现中自行解析。参数处理模式包括：无参数命令、可选参数命令、多参数命令、结构化参数命令。

### 参数提示系统

命令通过 `argumentHint` 元数据提供参数提示，在命令自动补全中显示：

```typescript
// 参数提示示例
argumentHint: '<optional custom summarization instructions>'  // compact
argumentHint: '[model]'                                       // model
argumentHint: '[enable|disable [server-name]]'              // mcp
argumentHint: '[conversation id or search term]'            // resume
```

参数提示遵循约定格式：`<required>` 表示必需参数，`[optional]` 表示可选参数，`option1|option2` 表示枚举选择。

### 参数解析实现

#### 简单参数解析

`/model` 命令解析可选模型名称参数：

```typescript
// src/commands/model/model.tsx
export const call: LocalJSXCommandCall = async (onDone, context, args) => {
  if (!args) {
    // 无参数：显示模型选择界面
    return <ModelPickerWrapper onDone={onDone} />
  }
  
  const model = args.trim()
  // 有参数：直接设置模型
  setAppState(prev => ({ ...prev, mainLoopModel: model }))
  onDone(`Set model to ${model}`)
}
```

#### 结构化参数解析

`/mcp` 命令解析多段参数，支持不同操作模式：

```typescript
// src/commands/mcp/mcp.tsx
export async function call(onDone, _context, args) {
  if (args) {
    const parts = args.trim().split(/\s+/)
    
    if (parts[0] === 'reconnect' && parts[1]) {
      return <MCPReconnect serverName={parts.slice(1).join(' ')} onComplete={onDone} />
    }
    
    if (parts[0] === 'enable' || parts[0] === 'disable') {
      const target = parts.length > 1 ? parts.slice(1).join(' ') : 'all'
      return <MCPToggle action={parts[0]} target={target} onComplete={onDone} />
    }
  }
  
  // 无参数：显示 MCP 设置界面
  return <MCPSettings onComplete={onDone} />
}
```

参数解析采用字符串分割、空白清理、分段提取模式。复杂参数（如服务器名称）使用 `join` 重组，避免因空格导致解析错误。

Sources: [model/model.tsx](src/commands/model/model.tsx#L1-L100), [mcp/mcp.tsx](src/commands/mcp/mcp.tsx#L1-L85)

## 命令状态管理与生命周期

### 命令完成回调机制

所有命令通过 `onDone` 回调通知执行完成。回调支持多种显示模式：

```typescript
type CommandResultDisplay = 'skip' | 'system' | 'user'

type LocalJSXCommandOnDone = (
  result?: string,
  options?: {
    display?: CommandResultDisplay  // 显示模式
    shouldQuery?: boolean           // 是否触发模型查询
    metaMessages?: string[]         // 额外元消息
    nextInput?: string              // 下一个输入
    submitNextInput?: boolean       // 是否提交下一个输入
  }
) => void
```

显示模式控制结果呈现方式：
- **skip**: 不显示，直接跳过
- **system**: 系统消息样式（灰色、不干扰）
- **user**: 用户可见消息（默认模式）

### 状态更新集成

命令执行中常需更新全局状态，通过 `context` 参数访问状态管理接口：

```typescript
// src/commands/login/login.tsx
export async function call(onDone, context: LocalJSXCommandContext) {
  return <Login onDone={async success => {
    context.onChangeAPIKey()           // 触发 API 密钥变更
    context.setMessages(stripSignatureBlocks)  // 清理消息签名
    
    if (success) {
      resetCostState()                 // 重置成本状态
      void refreshRemoteManagedSettings()  // 刷新远程设置
      void refreshPolicyLimits()       // 刷新策略限制
      
      // 更新状态版本，触发钩子刷新
      context.setAppState(prev => ({
        ...prev,
        authVersion: prev.authVersion + 1
      }))
    }
    
    onDone(success ? 'Login successful' : 'Login interrupted')
  }} />
}
```

命令通过 `setAppState`、`setMessages`、`onChangeAPIKey` 等接口修改状态，触发相关组件重新渲染或数据刷新。

Sources: [types/command.ts](src/types/command.ts#L1-L100), [login/login.tsx](src/commands/login/login.tsx#L1-L80)

## 命令注册与动态加载

### 静态命令注册

静态内置命令在 [commands.ts](src/commands.ts) 中集中导入和注册：

```typescript
// src/commands.ts
import help from './commands/help/index.js'
import cost from './commands/cost/index.js'
import compact from './commands/compact/index.js'
import config from './commands/config/index.js'
// ... 更多命令导入

const COMMANDS = memoize((): Command[] => [
  help,
  cost,
  compact,
  config,
  // ... 所有内置命令
])
```

命令列表使用 `memoize` 缓存，避免重复构建。静态命令通过顶层导入实现代码裁剪：未使用的命令不会打包到最终构建。

### 条件加载机制

部分命令通过条件加载实现功能裁剪，仅在特定条件下注册：

```typescript
// src/commands.ts
const bridge = feature('BRIDGE_MODE')
  ? require('./commands/bridge/index.js').default
  : null

const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null

const COMMANDS = memoize((): Command[] => [
  // ... 基础命令
  ...(bridge ? [bridge] : []),
  ...(voiceCommand ? [voiceCommand] : []),
])
```

条件加载依赖 `feature` 函数检查特性开关，未启用的命令返回 `null` 并在列表构建时过滤。

### 动态命令源加载

动态命令源包括 Skills、Plugins、MCP，通过异步加载获取：

```typescript
// src/commands.ts
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const [
    { skillDirCommands, pluginSkills, bundledSkills },
    pluginCommands,
    workflowCommands,
  ] = await Promise.all([
    getSkills(cwd),                // 加载 Skills
    getPluginCommands(),           // 加载 Plugins
    getWorkflowCommands?.(cwd),    // 加载 Workflows
  ])
  
  return [
    ...bundledSkills,
    ...skillDirCommands,
    ...pluginCommands,
    ...pluginSkills,
    ...workflowCommands,
    ...COMMANDS(),                 // 合并静态命令
  ]
})

export async function getCommands(cwd: string): Promise<Command[]> {
  const allCommands = await loadAllCommands(cwd)
  
  // 过滤可用性和启用状态
  return allCommands.filter(
    cmd => meetsAvailabilityRequirement(cmd) && isCommandEnabled(cmd)
  )
}
```

动态加载采用并行 Promise 提升性能，结果合并后过滤可用性。`meetsAvailabilityRequirement` 检查用户身份，`isCommandEnabled` 检查特性开关和环境条件。

Sources: [commands.ts](src/commands.ts#L100-L250), [commands.ts](src/commands.ts#L450-L600)

## 命令可用性控制

### 身份限制

命令通过 `availability` 元数据限制可用用户类型：

```typescript
type CommandAvailability = 'claude-ai' | 'console'

export type CommandBase = {
  availability?: CommandAvailability[]
  // ... 其他字段
}
```

可用性检查逻辑区分订阅用户和 Console API 用户：

```typescript
// src/commands.ts
export function meetsAvailabilityRequirement(cmd: Command): boolean {
  if (!cmd.availability) return true
  
  for (const a of cmd.availability) {
    switch (a) {
      case 'claude-ai':
        if (isClaudeAISubscriber()) return true
        break
      case 'console':
        // Console用户：非订阅、非第三方、第一方URL
        if (!isClaudeAISubscriber() && !isUsing3PServices() && isFirstPartyAnthropicBaseUrl())
          return true
        break
    }
  }
  return false
}
```

### 条件启用

命令通过 `isEnabled()` 函数动态控制启用状态：

```typescript
const doctor: Command = {
  name: 'doctor',
  description: 'Diagnose and verify your Claude Code installation',
  isEnabled: () => !isEnvTruthy(process.env.DISABLE_DOCTOR_COMMAND), // 环境变量控制
  type: 'local-jsx',
  load: () => import('./doctor.js'),
}

const compact: Command = {
  name: 'compact',
  isEnabled: () => !isEnvTruthy(process.env.DISABLE_COMPACT), // 环境变量控制
  // ...
}
```

启用检查在 `getCommands` 中执行，过滤禁用命令。启用逻辑可检查环境变量、特性开关、运行状态等动态条件。

Sources: [commands.ts](src/commands.ts#L350-L450), [doctor/index.ts](src/commands/doctor/index.ts#L1-L13)

## 常用命令实现模式总结

### 命令实现最佳实践

| 实践 | 描述 | 示例 |
|------|------|------|
| **懒加载分离** | 元数据定义与实现分离，通过 `load()` 懒加载实现代码 | 所有命令的 `index.ts` + 实现文件模式 |
| **参数提示** | 提供 `argumentHint` 指导用户输入格式 | `/compact`, `/model`, `/mcp` |
| **条件控制** | 使用 `isEnabled()` 和 `availability` 控制命令可见性 | `/doctor`, `/cost` |
| **非交互支持** | 设置 `supportsNonInteractive` 支持自动化场景 | `/cost`, `/compact` |
| **回调通知** | 使用 `onDone` 回调通知完成，支持多种显示模式 | 所有 local-jsx 命令 |
| **状态集成** | 通过 `context` 参数访问状态管理接口 | `/login`, `/model` |

### 命令开发参考流程

```mermaid
flowchart TD
    A[创建命令] --> B[确定命令类型]
    B --> C{需要UI交互?}
    C -->|是| D[选择 local-jsx]
    C -->|否| E{需要模型推理?}
    E -->|是| F[选择 prompt]
    E -->|否| G[选择 local]
    
    D --> H[创建 index.ts<br/>定义元数据]
    F --> H
    G --> H
    
    H --> I[创建实现文件<br/>call 函数]
    
    I --> J{需要参数?}
    J -->|是| K[添加 argumentHint]
    J -->|否| L[跳过]
    
    K --> M{需要条件控制?}
    L --> M
    M -->|是| N[添加 isEnabled/availability]
    M -->|否| O[跳过]
    
    N --> P[在 commands.ts 注册]
    O --> P
    
    P --> Q[测试命令功能]
    Q --> R[完成]
    
    style D fill:#e1f5ff
    style F fill:#fff4e1
    style G fill:#f0f8f0
```

Sources: [commands.ts](src/commands.ts#L700-L755), [types/command.ts](src/types/command.ts#L150-L217)

## 典型命令实现速查

### 交互式命令实现模板

```typescript
// index.ts
const myCommand = {
  type: 'local-jsx',
  name: 'my-command',
  description: 'Description for users',
  argumentHint: '[optional args]',
  isEnabled: () => feature('MY_FEATURE'), // 可选
  load: () => import('./myCommand.js'),
} satisfies Command

// myCommand.tsx
export const call: LocalJSXCommandCall = async (onDone, context, args) => {
  return <MyComponent onDone={onDone} context={context} args={args} />
}
```

### 本地命令实现模板

```typescript
// index.ts
const myCommand = {
  type: 'local',
  name: 'my-command',
  description: 'Description',
  supportsNonInteractive: true,
  load: () => import('./myCommand.js'),
} satisfies Command

// myCommand.ts
export const call: LocalCommandCall = async (args, context) => {
  // 执行本地逻辑
  const result = performOperation(args)
  return { type: 'text', value: result }
}
```

### 提示命令实现模板

```typescript
const myCommand: Command = {
  type: 'prompt',
  name: 'my-command',
  description: 'Description',
  progressMessage: 'executing task',
  contentLength: 0,
  source: 'builtin',
  async getPromptForCommand(args, context): Promise<ContentBlockParam[]> {
    return [{
      type: 'text',
      text: `Task prompt with args: ${args}`
    }]
  },
}
```

Sources: [commands.ts](src/commands.ts#L1-L100), [types/command.ts](src/types/command.ts#L1-L217)

---

**下一步阅读建议**：

- 了解命令注册机制：参见 [命令注册与类型系统](9-ming-ling-zhu-ce-yu-lei-xing-xi-tong)
- 探索状态管理架构：参见 [AppState架构设计](17-appstatejia-gou-she-ji)
- 研究工具集成：参见 [工具定义与注册机制](6-gong-ju-ding-yi-yu-zhu-ce-ji-zhi)