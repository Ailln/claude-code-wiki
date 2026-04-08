Claude Code 的权限控制模型是整个工具系统的安全基石，采用多层次的防御机制确保 AI 操作的可控性与安全性。该模型通过**权限模式**、**权限规则**和**AI 分类器**三重体系，在用户便利性与系统安全之间实现精细平衡，支持从交互式确认到完全自动化的多种工作模式。

Sources: [types/permissions.ts](src/types/permissions.ts#L1-L442), [utils/permissions/permissions.ts](src/utils/permissions/permissions.ts#L1-L1487)

## 核心概念架构

权限控制模型建立在三个核心概念之上：**权限模式** 定义全局行为策略，**权限规则** 提供细粒度控制，**权限决策** 描述每次检查的具体结果。

```mermaid
graph TB
    subgraph 权限模式层
        PM[PermissionMode<br/>全局策略]
        PM --> Default[default<br/>交互式确认]
        PM --> AcceptEdits[acceptEdits<br/>自动接受编辑]
        PM --> Plan[plan<br/>只允许读操作]
        PM --> Bypass[bypassPermissions<br/>绕过所有检查]
        PM --> DontAsk[dontAsk<br/>自动拒绝询问]
        PM --> Auto[auto<br/>AI分类器决策]
    end
    
    subgraph 权限规则层
        PR[PermissionRule<br/>细粒度控制]
        PR --> Allow[allow规则<br/>自动允许]
        PR --> Deny[deny规则<br/>自动拒绝]
        PR --> Ask[ask规则<br/>强制询问]
        PR --> Sources[规则来源<br/>多层级配置]
    end
    
    subgraph 权限决策层
        PD[PermissionDecision<br/>检查结果]
        PD --> AllowDec[allow<br/>允许执行]
        PD --> AskDec[ask<br/>询问用户]
        PD --> DenyDec[deny<br/>拒绝执行]
    end
    
    PM -.->|模式转换| PR
    PR -.->|规则匹配| PD
```

Sources: [utils/permissions/PermissionMode.ts](src/utils/permissions/PermissionMode.ts#L1-L142), [utils/permissions/PermissionRule.ts](src/utils/permissions/PermissionRule.ts#L1-L41)

### 权限模式详解

权限模式是用户可配置的全局策略，决定了系统处理未明确授权操作的方式。每种模式都有特定的适用场景和安全级别。

| 模式 | 符号 | 颜色标识 | 安全级别 | 适用场景 |
|------|------|----------|----------|----------|
| `default` | 无 | text | 最高 | 初次使用、安全敏感操作 |
| `acceptEdits` | ⏵⏵ | autoAccept | 中高 | 文件编辑自动化 |
| `plan` | PAUSE_ICON | planMode | 高 | 规划阶段只读探索 |
| `bypassPermissions` | ⏵⏵ | error | 最低 | 内部测试、危险操作 |
| `dontAsk` | ⏵⏵ | error | 中 | 批量拒绝无需确认 |
| `auto` | ⏵⏵ | warning | 中 | AI智能决策(仅ant) |

`default` 模式是系统的初始状态，任何未通过规则授权的工具调用都会触发交互式确认对话框，用户可以选择允许、拒绝或创建永久性规则。`acceptEdits` 模式针对文件编辑操作提供快速通道，在确认工作目录内的文件修改可自动执行，显著提升开发效率。`plan` 模式严格限制为只读操作，适用于代码探索和架构分析阶段。`bypassPermissions` 模式完全绕过权限检查，仅用于内部测试或经过充分风险评估的场景。`dontAsk` 模式将所有需要询问的请求自动转换为拒绝，适用于无交互环境的批量处理。`auto` 模式（仅限 ant 内部用户）利用 AI 分类器智能判断操作安全性，在连续拒绝达到阈值时自动退回 `default` 模式作为熔断机制。

Sources: [utils/permissions/PermissionMode.ts](src/utils/permissions/PermissionMode.ts#L35-L60), [utils/permissions/getNextPermissionMode.ts](src/utils/permissions/getNextPermissionMode.ts#L1-L102)

### 权限规则体系

权限规则采用 `ToolName(content)` 格式，支持工具级和操作级的细粒度控制。规则的解析遵循严格的转义协议，确保包含特殊字符的命令内容不会破坏规则结构。

**规则语法解析逻辑**：

```
规则格式: "ToolName" 或 "ToolName(ruleContent)"
转义协议: 
  - 存储: \ → \\, ( → \(, ) → \)
  - 解析: \( → (, \) → ), \\ → \ (逆序)
示例:
  permissionRuleValueFromString('Bash') → { toolName: 'Bash' }
  permissionRuleValueFromString('Bash(npm install)') → { toolName: 'Bash', ruleContent: 'npm install' }
  permissionRuleValueFromString('Bash(python -c "print\\(1\\)")') → { toolName: 'Bash', ruleContent: 'python -c "print(1)"' }
```

规则来源遵循优先级层次，从用户个人设置到企业策略管理，形成完整的权限配置链。

| 来源 | 配置文件位置 | 优先级 | 管理方式 |
|------|--------------|--------|----------|
| `userSettings` | ~/.claude/settings.json | 最低 | 用户个人偏好 |
| `projectSettings` | .claude/settings.json | 中低 | 项目团队共识 |
| `localSettings` | .claude/settings.local.json | 中 | 本地开发环境 |
| `policySettings` | 企业策略配置 | 最高 | 管理员强制管控 |
| `cliArg` | 命令行参数 | 高 | 会话级临时覆盖 |
| `session` | 运行时状态 | 最高 | 当前会话动态规则 |

Sources: [utils/permissions/permissionRuleParser.ts](src/utils/permissions/permissionRuleParser.ts#L1-L199), [utils/permissions/permissionsLoader.ts](src/utils/permissions/permissionsLoader.ts#L1-L297)

### 权限决策类型

每次权限检查都会产生三种可能的决策结果：`allow`、`ask` 或 `deny`，每种决策都携带详细的元数据说明决策原因。

**Allow 决策**包含可选的输入修改（如路径重写）、用户修改标记、决策原因和工具使用 ID，允许工具立即执行而无需用户干预。**Ask 决策**触发交互式权限对话框，包含请求消息、建议的权限更新列表、阻塞路径信息和可选的分类器异步检查标记，等待用户明确选择。**Deny 决策**直接拒绝工具执行，包含拒绝消息和决策原因，适用于危险操作或策略强制限制的场景。

Sources: [types/permissions.ts](src/types/permissions.ts#L67-L160), [utils/permissions/PermissionResult.ts](src/utils/permissions/PermissionResult.ts#L1-L36)

## 权限检查流程

权限检查流程是一个多阶段的决策链，从快速规则匹配到复杂的 AI 分类器调用，逐步细化安全判断。

```mermaid
flowchart TD
    Start[工具调用请求] --> RuleCheck{规则匹配检查}
    
    RuleCheck -->|工具级allow规则| ToolAllow[返回 allow<br/>工具级别授权]
    RuleCheck -->|工具级deny规则| ToolDeny[返回 deny<br/>工具级别拒绝]
    RuleCheck -->|工具级ask规则| ToolAsk[返回 ask<br/>强制询问用户]
    RuleCheck -->|无匹配规则| ModeCheck{权限模式检查}
    
    ModeCheck -->|bypassPermissions| BypassReturn[返回 allow<br/>绕过所有检查]
    ModeCheck -->|dontAsk| DontAskConvert[转换为 deny<br/>自动拒绝询问]
    ModeCheck -->|其他模式| ToolSpecific[工具特定权限检查]
    
    ToolSpecific --> SpecificResult{工具checkPermissions}
    SpecificResult -->|返回 allow| AllowResult[保持 allow]
    SpecificResult -->|返回 ask| AskResult[准备询问流程]
    SpecificResult -->|返回 deny| DenyResult[保持 deny]
    
    AskResult --> AutoMode{auto模式激活?}
    AutoMode -->|是| Classifier[AI分类器决策]
    AutoMode -->|否| InteractivePrompt[交互式权限对话框]
    
    Classifier -->|高置信度allow| ClassifierAllow[自动允许执行]
    Classifier -->|需要确认| ClassifierAsk[退回交互式确认]
    Classifier -->|熔断触发| FallbackDefault[退回 default模式]
    
    InteractivePrompt --> UserChoice{用户选择}
    UserChoice -->|允许| AllowWithRule[允许并可选创建规则]
    UserChoice -->|拒绝| DenyWithFeedback[拒绝并可选反馈]
    
    ToolAllow --> Execute[执行工具]
    BypassReturn --> Execute
    AllowResult --> Execute
    ClassifierAllow --> Execute
    AllowWithRule --> Execute
    
    ToolDeny --> Block[阻止执行]
    DontAskConvert --> Block
    DenyResult --> Block
    DenyWithFeedback --> Block
    
    FallbackDefault --> InteractivePrompt
    ClassifierAsk --> InteractivePrompt
    ToolAsk --> InteractivePrompt
```

Sources: [utils/permissions/permissions.ts](src/utils/permissions/permissions.ts#L400-L700), [hooks/toolPermission/handlers/interactiveHandler.ts](src/hooks/toolPermission/handlers/interactiveHandler.ts#L1-L537)

### 检查流程关键阶段

流程的第一阶段是**规则匹配**，系统按照 allow、deny、ask 的顺序检查规则集合，工具级规则（如 `Bash` 匹配 `Bash(npm install)`）优先于内容级规则，MCP 工具支持服务器级通配符（如 `mcp__server1__*`）。第二阶段是**模式处理**，`bypassPermissions` 直接返回 allow，`dontAsk` 将 ask 转换为 deny，其他模式继续进入工具特定检查。

第三阶段是**工具特定检查**，每个工具通过 `checkPermissions` 方法实现自定义逻辑，如 Bash 工具解析复合命令检查每个子命令，文件工具验证路径是否在工作目录内。第四阶段是**Auto 模式分类器**，AI 分类器分析操作上下文和历史对话，做出智能判断，包含熔断机制防止连续危险操作。

Sources: [utils/permissions/permissions.ts](src/utils/permissions/permissions.ts#L100-L400)

### 规则匹配机制

规则匹配采用分层查找策略，首先检查工具名称的精确匹配（无内容的规则），然后检查工具名加内容的匹配。MCP 工具支持服务器级授权，规则 `mcp__server1` 匹配该服务器下的所有工具。

```typescript
// 工具级匹配逻辑示例
function toolMatchesRule(tool, rule) {
  // 规则必须有内容才能匹配工具级规则
  if (rule.ruleValue.ruleContent !== undefined) return false
  
  const nameForRuleMatch = getToolNameForPermissionCheck(tool)
  
  // 直接工具名匹配
  if (rule.ruleValue.toolName === nameForRuleMatch) return true
  
  // MCP服务器级匹配: mcp__server1 匹配 mcp__server1__tool1
  const ruleInfo = mcpInfoFromString(rule.ruleValue.toolName)
  const toolInfo = mcpInfoFromString(nameForRuleMatch)
  
  return (
    ruleInfo !== null &&
    toolInfo !== null &&
    (ruleInfo.toolName === undefined || ruleInfo.toolName === '*') &&
    ruleInfo.serverName === toolInfo.serverName
  )
}
```

Sources: [utils/permissions/permissions.ts](src/utils/permissions/permissions.ts#L255-L320)

## Auto 模式与 AI 分类器

Auto 模式是权限控制的高级特性，通过 AI 分类器智能判断操作安全性，在保持安全边界的同时最大化自动化程度。分类器采用两阶段决策流程，结合快速路径优化和完整的上下文分析。

### 快速路径优化

Auto 模式在调用昂贵的分类器 API 之前，会依次尝试多个快速路径，显著减少不必要的 API 调用。

**快速路径检查顺序**：

1. **AcceptEdits 快速路径**：检查操作是否在 `acceptEdits` 模式下会被允许，避免对安全文件编辑调用分类器
2. **安全工具白名单**：预定义的安全工具列表（如 FileRead、Grep、Glob、LSP 等只读工具）直接允许
3. **安全工具白名单内容**：

```typescript
const SAFE_YOLO_ALLOWLISTED_TOOLS = new Set([
  // 只读文件操作
  'FileRead', 'Grep', 'Glob', 'LSP', 'ToolSearch', 'ListMcpResources', 'ReadMcpResource',
  // 任务管理（仅元数据）
  'TodoWrite', 'TaskCreate', 'TaskGet', 'TaskUpdate', 'TaskList', 'TaskStop', 'TaskOutput',
  // 规划模式/UI
  'AskUserQuestion', 'EnterPlanMode', 'ExitPlanMode',
  // Swarm协调
  'TeamCreate', 'TeamDelete', 'SendMessage',
  // 其他安全工具
  'Sleep',
])
```

Sources: [utils/permissions/classifierDecision.ts](src/utils/permissions/classifierDecision.ts#L1-L99), [utils/permissions/permissions.ts](src/utils/permissions/permissions.ts#L550-L700)

### 分类器决策流程

当快速路径都不满足时，系统调用 AI 分类器进行完整的上下文分析。分类器接收历史对话、当前操作描述和可用工具列表作为输入，输出置信度和匹配描述。

```mermaid
sequenceDiagram
    participant Tool as 工具调用
    participant Perm as 权限系统
    participant Fast as 快速路径
    participant Classifier as AI分类器
    participant Fallback as 熔断机制
    
    Tool->>Perm: 触发权限检查
    Perm->>Fast: 检查 AcceptEdits 快速路径
    alt 快速路径允许
        Fast-->>Perm: 返回 allow
        Perm-->>Tool: 立即执行
    else 继续检查
        Perm->>Fast: 检查安全工具白名单
        alt 白名单匹配
            Fast-->>Perm: 返回 allow
            Perm-->>Tool: 立即执行
        else 需要分类器
            Perm->>Classifier: 调用 classifyYoloAction
            Classifier->>Classifier: 分析对话历史和操作
            alt 高置信度允许
                Classifier-->>Perm: 返回 allow
                Perm-->>Tool: 自动执行
            else 需要确认
                Classifier-->>Perm: 返回 ask
                Perm->>Fallback: 检查连续拒绝计数
                alt 达到熔断阈值
                    Fallback-->>Perm: 退回 default 模式
                else 继续询问
                    Perm-->>Tool: 显示权限对话框
                end
            end
        end
    end
```

Sources: [utils/permissions/yoloClassifier.ts](src/utils/permissions/yoloClassifier.ts#L1-L99), [utils/permissions/permissions.ts](src/utils/permissions/permissions.ts#L700-L900)

### 熔断机制

Auto 模式内置熔断机制，通过追踪连续拒绝次数防止危险的自动化行为。当连续拒绝达到阈值时，系统自动退回 `default` 模式，强制用户介入确认。

**熔断阈值配置**：

```typescript
const DENIAL_LIMITS = {
  // 触发模式退回的连续拒绝次数
  CONSECUTIVE_DENIALS_BEFORE_FALLBACK: 3,
  // 触发会话级警告的累计拒绝次数
  SESSION_DENIALS_WARNING_THRESHOLD: 5,
}
```

每次成功允许的工具调用都会重置连续拒绝计数，确保正常的自动化流程不会被误判打断。熔断机制仅在 Auto 模式激活时生效，其他模式保持原有的权限检查逻辑。

Sources: [utils/permissions/denialTracking.ts](src/utils/permissions/denialTracking.ts#L1-L99), [utils/permissions/permissions.ts](src/utils/permissions/permissions.ts#L400-L550)

## 危险模式识别

权限系统维护危险操作模式列表，在 Auto 模式进入时自动剥离危险的前缀规则，防止通过宽泛的授权绕过分类器。

### Bash 工具危险模式

Bash 工具的危险模式涵盖代码执行入口点、网络操作和系统修改命令，这些命令如果通过前缀规则（如 `Bash(python:*)`）授权，将允许 AI 执行任意代码。

**跨平台代码执行模式**：

```
代码执行入口点:
  - 解释器: python, python3, python2, node, deno, tsx, ruby, perl, php, lua
  - 包管理器: npx, bunx, npm run, yarn run, pnpm run, bun run
  - Shell: bash, sh, zsh, fish
  
系统级危险命令:
  - sudo, eval, exec, env, xargs
  
网络与数据操作:
  - ssh, curl, wget
  - git (可修改 hooks/core.sshCommand)
  - gh, gh api (可创建公开 gist)
  - kubectl, aws, gcloud, gsutil (云资源修改)
```

Sources: [utils/permissions/dangerousPatterns.ts](src/utils/permissions/dangerousPatterns.ts#L1-L81)

### Auto 模式进入时的规则剥离

当用户切换到 Auto 模式时，系统执行 `transitionPermissionMode` 函数，检查并剥离危险的权限规则，确保分类器能对所有潜在危险操作进行完整审查。

```typescript
function transitionPermissionMode(fromMode, toMode, context) {
  if (toMode === 'auto') {
    // 剥离危险的 Bash 前缀规则
    const cleanedAllowRules = stripDangerousBashAllowRules(context.alwaysAllowRules)
    // 剥离危险的 PowerShell 前缀规则
    const cleanedPsRules = stripDangerousPowerShellAllowRules(context.alwaysAllowRules)
    
    return {
      ...context,
      alwaysAllowRules: cleanedAllowRules,
    }
  }
  return context
}
```

Sources: [utils/permissions/permissionSetup.ts](src/utils/permissions/permissionSetup.ts#L1-L99)

## UI 交互组件

权限请求的 UI 组件系统采用组件映射模式，根据工具类型选择合适的权限请求组件，每个组件提供工具特定的信息展示和交互选项。

### 权限请求组件映射

```typescript
function permissionComponentForTool(tool: Tool) {
  switch (tool) {
    case FileEditTool: return FileEditPermissionRequest
    case FileWriteTool: return FileWritePermissionRequest
    case BashTool: return BashPermissionRequest
    case PowerShellTool: return PowerShellPermissionRequest
    case WebFetchTool: return WebFetchPermissionRequest
    case NotebookEditTool: return NotebookEditPermissionRequest
    case ExitPlanModeV2Tool: return ExitPlanModePermissionRequest
    case EnterPlanModeTool: return EnterPlanModePermissionRequest
    case SkillTool: return SkillPermissionRequest
    case AskUserQuestionTool: return AskUserQuestionPermissionRequest
    case GlobTool: case GrepTool: case FileReadTool: return FilesystemPermissionRequest
    default: return FallbackPermissionRequest
  }
}
```

每个权限请求组件遵循统一的接口定义 `PermissionRequestProps`，包含工具使用确认对象、上下文信息、完成回调、拒绝回调、详细程度标志和可选的工作徽章。

Sources: [components/permissions/PermissionRequest.tsx](src/components/permissions/PermissionRequest.tsx#L1-L150)

### 交互式权限处理器

交互式权限处理器 `handleInteractivePermission` 负责管理权限对话框的完整生命周期，包括用户交互追踪、分类器异步检查和多种回退路径。

**处理器核心逻辑**：

```typescript
function handleInteractivePermission(params, resolve) {
  const { ctx, result, awaitAutomatedChecksBeforeDialog } = params
  
  // 创建一次性解析守卫防止多次解决
  const { resolve: resolveOnce, isResolved, claim } = createResolveOnce(resolve)
  
  // 用户交互追踪标志
  let userInteracted = false
  
  // 推入权限队列
  ctx.pushToQueue({
    assistantMessage: ctx.assistantMessage,
    tool: ctx.tool,
    input: displayInput,
    permissionResult: result,
    
    // 用户交互回调：隐藏分类器指示器
    onUserInteraction() {
      const GRACE_PERIOD_MS = 200
      if (Date.now() - permissionPromptStartTimeMs < GRACE_PERIOD_MS) return
      userInteracted = true
      clearClassifierChecking(ctx.toolUseID)
      clearClassifierIndicator()
    },
    
    // 允许回调：持久化权限更新并解决
    onAllow(updatedInput, permissionUpdates, feedback) {
      if (!claim()) return
      persistPermissionUpdates(permissionUpdates)
      ctx.updatePermissionContext(permissionUpdates)
      resolveOnce({ behavior: 'allow', updatedInput })
    },
    
    // 拒绝回调：记录反馈并解决
    onReject(feedback) {
      if (!claim()) return
      resolveOnce(ctx.cancelAndAbort(feedback))
    },
  })
  
  // 异步运行权限钩子和分类器检查
  runPermissionHooks()
  if (result.pendingClassifierCheck) {
    executeAsyncClassifierCheck()
  }
}
```

Sources: [hooks/toolPermission/handlers/interactiveHandler.ts](src/hooks/toolPermission/handlers/interactiveHandler.ts#L1-L300)

## 工具集成与自定义权限检查

每个工具通过 `checkPermissions` 方法定义自己的权限检查逻辑，该方法接收工具输入和权限上下文，返回权限决策结果。

### 工具权限检查接口

工具权限检查方法的默认实现直接返回 `allow`，将决策权交给全局权限系统。工具可以通过自定义实现添加特定逻辑，如路径验证、命令解析或安全检查。

```typescript
// 工具定义接口中的权限检查方法
checkPermissions: (
  input: { [key: string]: unknown },
  context: ToolUseContext,
): Promise<PermissionResult>

// 默认实现：委托给全局权限系统
const TOOL_DEFAULTS = {
  checkPermissions: (input, _ctx) =>
    Promise.resolve({ behavior: 'allow', updatedInput: input }),
}
```

**工具自定义权限检查示例**：

文件编辑工具验证路径是否在工作目录内，检查文件是否存在，返回 `ask` 决策时提供路径相关的建议规则。Bash 工具解析复合命令，检查每个子命令的安全性，处理输出重定向和管道操作的特殊情况。PowerShell 工具识别危险的 cmdlet（如 `iex`、`Start-Process`），在 Auto 模式下需要显式用户确认。

Sources: [Tool.ts](src/Tool.ts#L750-L820), [Tool.ts](src/Tool.ts#L150-L250)

### 权限上下文结构

工具权限上下文 `ToolPermissionContext` 包含完整的权限配置状态，提供给工具的 `checkPermissions` 方法访问全局设置。

```typescript
type ToolPermissionContext = {
  // 当前权限模式
  mode: PermissionMode
  
  // 多来源的规则集合
  alwaysAllowRules: Record<PermissionRuleSource, string[]>
  alwaysDenyRules: Record<PermissionRuleSource, string[]>
  alwaysAskRules: Record<PermissionRuleSource, string[]>
  
  // 附加工作目录（扩展权限范围）
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  
  // 特殊模式可用性标志
  isBypassPermissionsModeAvailable: boolean
  isAutoModeAvailable: boolean
  
  // 非交互会话标志（阻止权限对话框）
  shouldAvoidPermissionPrompts: boolean
  
  // 沙箱配置
  dangerouslyDisableSandbox?: boolean
}
```

Sources: [types/permissions.ts](src/types/permissions.ts#L1-L442), [Tool.ts](src/Tool.ts#L150-L250)

## 权限更新持久化

权限更新操作支持添加、替换、移除规则和设置模式，更新可以持久化到多个目标位置，从会话级临时规则到用户级永久配置。

### 权限更新操作类型

```typescript
type PermissionUpdate =
  | { type: 'addRules', destination, rules, behavior }
  | { type: 'replaceRules', destination, rules, behavior }
  | { type: 'removeRules', destination, rules, behavior }
  | { type: 'setMode', destination, mode }
  | { type: 'addDirectories', destination, directories }
  | { type: 'removeDirectories', destination, directories }
```

`addRules` 操作将新规则追加到指定来源的规则集合，`replaceRules` 完全替换指定来源的所有规则，`removeRules` 从指定来源删除特定规则。`setMode` 改变权限模式，`addDirectories` 和 `removeDirectories` 管理附加工作目录。

Sources: [utils/permissions/PermissionUpdate.ts](src/utils/permissions/PermissionUpdate.ts#L1-L150), [utils/permissions/PermissionUpdateSchema.ts](src/utils/permissions/PermissionUpdateSchema.ts#L1-L99)

### 持久化目标层次

权限更新的持久化目标决定规则的生命周期和作用范围：

| 目标 | 持久化位置 | 生命周期 | 作用范围 |
|------|------------|----------|----------|
| `session` | 运行时状态 | 当前会话 | 仅当前进程 |
| `cliArg` | 命令行参数 | 当前会话 | 会话级覆盖 |
| `localSettings` | .claude/settings.local.json | 本地持久化 | 当前机器当前项目 |
| `projectSettings` | .claude/settings.json | 项目持久化 | 项目团队共享 |
| `userSettings` | ~/.claude/settings.json | 用户持久化 | 所有项目 |

会话级更新 (`session`) 不写入文件，仅在内存中保持。用户级更新 (`userSettings`) 写入用户主目录下的全局配置文件，影响所有项目。项目级更新 (`projectSettings`) 写入项目目录下的配置文件，可通过版本控制与团队共享。

Sources: [utils/permissions/PermissionUpdate.ts](src/utils/permissions/PermissionUpdate.ts#L150-L390), [utils/permissions/permissionsLoader.ts](src/utils/permissions/permissionsLoader.ts#L150-L297)

## 企业策略管理

企业策略通过 `policySettings` 提供最高优先级的权限控制，可强制限制用户的权限配置范围，确保安全合规。

### 管理规则限制模式

当 `allowManagedPermissionRulesOnly` 设置启用时，系统只接受来自 `policySettings` 的权限规则，忽略所有用户级和项目级的规则配置，防止用户通过宽松规则绕过企业安全策略。

```typescript
function shouldAllowManagedPermissionRulesOnly(): boolean {
  return getSettingsForSource('policySettings')?.allowManagedPermissionRulesOnly === true
}

function shouldShowAlwaysAllowOptions(): boolean {
  return !shouldAllowManagedPermissionRulesOnly()
}
```

此模式下，权限对话框隐藏"始终允许"选项，用户无法创建永久性规则，每次操作都需要重新确认。

Sources: [utils/permissions/permissionsLoader.ts](src/utils/permissions/permissionsLoader.ts#L1-L150)

## 建议阅读路径

权限控制模型是工具系统的核心组件，理解其架构后建议继续探索：

- **工具定义与注册机制**：了解工具如何通过 `buildTool` 函数定义自己的权限检查逻辑，参见 [工具定义与注册机制](6-gong-ju-ding-yi-yu-zhu-ce-ji-zhi)
- **MCP协议集成**：查看 MCP 工具的权限处理特殊性，参见 [MCP协议集成](12-mcpxie-yi-ji-cheng)
- **AppState架构设计**：了解权限上下文如何集成到全局状态管理，参见 [AppState架构设计](17-appstatejia-gou-she-ji)