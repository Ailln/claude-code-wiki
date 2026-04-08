Claude Code的多智能体协作模式是一个层次化的分布式任务执行架构，通过Coordinator-Worker模型实现复杂任务的并行分解与协同处理。该架构支持三种后端执行环境（tmux、iTerm2、in-process），采用AsyncLocalStorage隔离并发上下文，并通过文件邮箱系统实现跨进程的队友通信，为大规模软件工程任务提供了高效的编排与执行能力。

Sources: [coordinatorMode.ts](src/coordinator/coordinatorMode.ts#L1-L370), [AgentTool.tsx](src/tools/AgentTool/AgentTool.tsx#L1-L1398), [types.ts](src/tasks/types.ts#L1-L47)

## 架构全景图

多智能体协作模式的核心架构采用分层设计，Coordinator位于顶层负责任务分解与编排，Worker层执行具体任务并通过异步通知机制汇报结果。该架构通过任务状态管理、后端抽象和上下文隔离三大机制实现高效并发与精准控制。

Sources: [coordinatorMode.ts](src/coordinator/coordinatorMode.ts#L1-L370), [types.ts](src/tasks/types.ts#L1-L47), [backends/types.ts](src/utils/swarm/backends/types.ts#L1-L312)

```mermaid
graph TB
    subgraph "Coordinator Layer"
        C[Coordinator<br/>Task Orchestrator]
        AT[AgentTool<br/>Worker Spawner]
        SM[SendMessageTool<br/>Worker Continuation]
        TS[TaskStopTool<br/>Worker Termination]
    end
    
    subgraph "Task State Management"
        TS_Mgr[Task Framework<br/>Register/Update]
        LAT[LocalAgentTask<br/>In-Process Workers]
        RAT[RemoteAgentTask<br/>Cloud Workers]
        IPT[InProcessTeammateTask<br/>Swarm Members]
        LST[LocalShellTask<br/>Background Bash]
    end
    
    subgraph "Backend Execution Layer"
        TMUX[tmux Backend<br/>Pane Management]
        ITERM[iTerm2 Backend<br/>Native Split Panes]
        INPROC[in-process Backend<br/>Isolated Context]
    end
    
    subgraph "Communication Layer"
        MBX[Mailbox System<br/>File-based Messaging]
        TC[TeammateContext<br/>AsyncLocalStorage]
        PBR[Permission Bridge<br/>Leader-Worker Auth]
    end
    
    subgraph "Agent Context Isolation"
        AC[agentContext.ts<br/>AsyncLocalStorage]
        SC[SubagentContext<br/>Agent Tool Workers]
        TC_CTX[TeammateContext<br/>Swarm Teammates]
    end
    
    C --> AT
    C --> SM
    C --> TS
    
    AT --> TS_Mgr
    TS_Mgr --> LAT
    TS_Mgr --> RAT
    TS_Mgr --> IPT
    TS_Mgr --> LST
    
    LAT --> INPROC
    IPT --> INPROC
    RAT -.->|Cloud| INPROC
    
    IPT --> MBX
    IPT --> TC
    IPT --> PBR
    
    LAT --> AC
    IPT --> AC
    AC --> SC
    AC --> TC_CTX
    
    MBX --> TC
    PBR --> TC
```

## Coordinator模式：编排与调度

Coordinator模式通过环境变量开关控制，定义了明确的角色分工：Coordinator作为顶层编排者不直接执行文件操作，而是通过AgentTool创建Worker代理具体任务，并通过异步通知机制接收执行结果。这种设计实现了任务分解与执行的解耦，Coordinator专注于策略决策与结果合成，Worker专注于技术实现。

Sources: [coordinatorMode.ts](src/coordinator/coordinatorMode.ts#L51-L370), [AgentTool.tsx](src/tools/AgentTool/AgentTool.tsx#L1-L200), [prompt.ts](src/tools/AgentTool/prompt.ts#L1-L288)

**核心职责划分**：
- **Coordinator**：任务分解、Worker调度、结果合成、用户交互，通过`AGENT_TOOL_NAME`、`SEND_MESSAGE_TOOL_NAME`、`TASK_STOP_TOOL_NAME`三工具实现控制闭环
- **Worker**：技术调研、代码实现、验证测试等实质性工作，通过`<task-notification>` XML格式的用户角色消息异步汇报结果
- **权限隔离**：Worker无法访问`TEAM_CREATE_TOOL_NAME`、`TEAM_DELETE_TOOL_NAME`等内部工具，避免跨Worker干扰

**Worker工具集配置**：
```typescript
const INTERNAL_WORKER_TOOLS = new Set([
  TEAM_CREATE_TOOL_NAME,
  TEAM_DELETE_TOOL_NAME,
  SEND_MESSAGE_TOOL_NAME,
  SYNTHETIC_OUTPUT_TOOL_NAME,
])

export function getCoordinatorUserContext(
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
): { [k: string]: string } {
  const workerTools = Array.from(ASYNC_AGENT_ALLOWED_TOOLS)
    .filter(name => !INTERNAL_WORKER_TOOLS.has(name))
    .sort()
    .join(', ')
  
  let content = `Workers spawned via the ${AGENT_TOOL_NAME} tool have access to these tools: ${workerTools}`
  
  if (scratchpadDir && isScratchpadGateEnabled()) {
    content += `\n\nScratchpad directory: ${scratchpadDir}\nWorkers can read and write here without permission prompts.`
  }
  
  return { workerToolsContext: content }
}
```

**异步通知机制**：Worker完成后通过`<task-notification>` XML块通知Coordinator，包含任务ID、状态、摘要、结果及资源消耗统计，Coordinator通过匹配`<task-id>`值继续对应Worker或终结任务。该机制避免了Coordinator轮询等待，实现了真正的异步协作。

Sources: [coordinatorMode.ts](src/coordinator/coordinatorMode.ts#L157-L273), [LocalAgentTask.tsx](src/tasks/LocalAgentTask/LocalAgentTask.tsx#L200-L400)

## 任务系统：状态管理与生命周期

任务系统定义了七种任务类型，通过统一的`TaskState`联合类型和`TaskStateBase`基础接口实现状态管理的标准化。每种任务类型拥有独立的状态字段，但共享基础生命周期（pending→running→completed/failed/killed）和后台任务判断逻辑。

Sources: [types.ts](src/tasks/types.ts#L1-L47), [LocalAgentTask.tsx](src/tasks/LocalAgentTask/LocalAgentTask.tsx#L1-L200), [RemoteAgentTask.tsx](src/tasks/RemoteAgentTask/RemoteAgentTask.tsx#L1-L200)

| 任务类型 | 执行环境 | 核心职责 | 关键状态字段 |
|---------|---------|---------|------------|
| **LocalAgentTask** | In-Process | Coordinator创建的Worker，执行调研/实现任务 | `agentId`, `prompt`, `progress`, `pendingMessages`, `retain` |
| **RemoteAgentTask** | Cloud (CCR) | 远程执行的任务（PR审查、自动修复） | `sessionId`, `remoteTaskType`, `remoteTaskMetadata`, `pollStartedAt` |
| **InProcessTeammateTask** | In-Process | Swarm队友，与Leader协同工作 | `identity`, `awaitingPlanApproval`, `permissionMode`, `isIdle` |
| **LocalShellTask** | Background | 后台Bash命令执行 | `command`, `shellTaskState`, `output` |
| **LocalWorkflowTask** | Workflow | 工作流编排（预留） | `workflowId`, `currentStep` |
| **MonitorMcpTask** | MCP | MCP服务器监控（预留） | `serverName`, `status` |
| **DreamTask** | Proactive | 主动建议生成（预留） | `suggestionType`, `context` |

**后台任务判定逻辑**：任务需同时满足运行/等待状态且未被明确前台化（`isBackgrounded !== false`）才会显示在后台任务指示器中。该机制避免了前台Worker与后台任务的混淆。

```typescript
export function isBackgroundTask(task: TaskState): task is BackgroundTaskState {
  if (task.status !== 'running' && task.status !== 'pending') {
    return false
  }
  if ('isBackgrounded' in task && task.isBackgrounded === false) {
    return false
  }
  return true
}
```

**LocalAgentTask进度追踪**：通过`ProgressTracker`实时记录工具调用次数、token消耗和最近活动，Coordinator可通过`AgentProgress`获取Worker执行状态，UI层通过`CoordinatorTaskPanel`展示实时进度。

Sources: [LocalAgentTask.tsx](src/tasks/LocalAgentTask/LocalAgentTask.tsx#L40-L150), [types.ts](src/tasks/types.ts#L28-L47)

```typescript
export type AgentProgress = {
  toolUseCount: number;
  tokenCount: number;
  lastActivity?: ToolActivity;
  recentActivities?: ToolActivity[];
  summary?: string;
}

export type ToolActivity = {
  toolName: string;
  input: Record<string, unknown>;
  activityDescription?: string;
  isSearch?: boolean;
  isRead?: boolean;
}
```

## 后端执行层：进程隔离与环境适配

后端执行层通过`PaneBackend`接口抽象了三种执行环境的差异，实现了统一的Pane创建、命令发送、样式设置和生命周期管理。该设计允许Swarm系统在不同终端环境（tmux、iTerm2、in-process）下无缝运行，并通过后端检测机制自动选择最优环境。

Sources: [backends/types.ts](src/utils/swarm/backends/types.ts#L1-L200), [constants.ts](src/utils/swarm/constants.ts#L1-L34)

| 后端类型 | 执行环境 | Pane管理方式 | 适用场景 | 关键特性 |
|---------|---------|-------------|---------|---------|
| **tmux** | tmux会话/独立 | tmux命令（split-window、break-pane） | 终端复用、远程SSH | 支持隐藏/显示Pane、外部会话隔离 |
| **iterm2** | iTerm2.app | it2 CLI（split-pane、join-pane） | macOS本地开发 | 原生分割、图形化标题、支持it2自动安装 |
| **in-process** | Node.js进程 | AsyncLocalStorage上下文隔离 | 资源受限环境、单进程调试 | 零进程开销、内存共享、快速启动 |

**PaneBackend接口核心方法**：

Sources: [backends/types.ts](src/utils/swarm/backends/types.ts#L74-L165)

```typescript
export type PaneBackend = {
  readonly type: BackendType
  readonly displayName: string
  readonly supportsHideShow: boolean
  
  isAvailable(): Promise<boolean>
  isRunningInside(): Promise<boolean>
  
  createTeammatePaneInSwarmView(
    name: string,
    color: AgentColorName,
  ): Promise<CreatePaneResult>
  
  sendCommandToPane(paneId: PaneId, command: string, useExternalSession?: boolean): Promise<void>
  setPaneBorderColor(paneId: PaneId, color: AgentColorName, useExternalSession?: boolean): Promise<void>
  setPaneTitle(paneId: PaneId, name: string, color: AgentColorName, useExternalSession?: boolean): Promise<void>
  
  hidePane(paneId: PaneId, useExternalSession?: boolean): Promise<boolean>
  showPane(paneId: PaneId, targetWindowOrPane: string, useExternalSession?: boolean): Promise<boolean>
  killPane(paneId: PaneId, useExternalSession?: boolean): Promise<boolean>
  
  rebalancePanes(windowTarget: string, hasLeader: boolean): Promise<void>
}
```

**后端检测与自动选择**：系统通过`BackendDetectionResult`结构返回最优后端及是否需要it2安装提示，优先选择iTerm2原生环境，其次tmux，最后降级到in-process。检测逻辑考虑终端类型、CLI可用性和环境变量配置。

Sources: [backends/detection.ts](src/utils/swarm/backends/detection.ts#L1-L100), [constants.ts](src/utils/swarm/constants.ts#L1-L34)

**Swarm会话命名与Socket隔离**：外部Swarm会话使用独立Socket（`claude-swarm-${process.pid}`）避免与用户tmux会话冲突，Swarm视图窗口命名标准化为`swarm-view`，隐藏会话用于后台Pane管理。

```typescript
export function getSwarmSocketName(): string {
  return `claude-swarm-${process.pid}`
}

export const SWARM_SESSION_NAME = 'claude-swarm'
export const SWARM_VIEW_WINDOW_NAME = 'swarm-view'
export const HIDDEN_SESSION_NAME = 'claude-hidden'
```

## 通信机制：邮箱系统与权限同步

队友通信基于文件邮箱系统实现跨进程消息传递，每个队友拥有独立inbox文件（`.claude/teams/{team_name}/inboxes/{agent_name}.json`），通过文件锁保证并发写入的一致性。邮箱消息包含发送者身份、文本内容、颜色标识和摘要预览，支持已读/未读状态管理。

Sources: [teammateMailbox.ts](src/utils/teammateMailbox.ts#L1-L150), [teamHelpers.ts](src/utils/swarm/teamHelpers.ts#L1-L150)

**邮箱消息结构**：

```typescript
export type TeammateMessage = {
  from: string           // 发送者agent名称
  text: string           // 消息内容（JSON字符串）
  timestamp: string      // ISO时间戳
  read: boolean          // 已读标记
  color?: string         // 发送者颜色标识
  summary?: string       // 5-10词摘要预览
}
```

**空闲通知与队友生命周期**：队友完成当前任务后发送`idle_notification`到Leader邮箱，Leader通过轮询或回调机制感知队友可用状态，并可发送新任务指令。该机制避免了Leader主动轮询所有队友的开销。

Sources: [teammateInit.ts](src/utils/swarm/teammateInit.ts#L1-L130), [teammateMailbox.ts](src/utils/teammateMailbox.ts#L150-L400)

```typescript
export function initializeTeammateHooks(
  setAppState: (updater: (prev: AppState) => AppState) => void,
  sessionId: string,
  teamInfo: { teamName: string; agentId: string; agentName: string },
): void {
  const { teamName, agentId, agentName } = teamInfo
  const teamFile = readTeamFile(teamName)
  
  // 应用团队级路径权限
  if (teamFile.teamAllowedPaths && teamFile.teamAllowedPaths.length > 0) {
    for (const allowedPath of teamFile.teamAllowedPaths) {
      setAppState(prev => ({
        ...prev,
        toolPermissionContext: applyPermissionUpdate(
          prev.toolPermissionContext,
          {
            type: 'addRules',
            rules: [{ toolName: allowedPath.toolName, ruleContent: `/${allowedPath.path}/**` }],
            behavior: 'allow',
            destination: 'session',
          },
        ),
      }))
    }
  }
  
  // 注册Stop钩子发送空闲通知
  addFunctionHook(setAppState, sessionId, 'Stop', '', async (messages) => {
    await setMemberActive(teamName, agentName, false)
    const notification = createIdleNotification(agentName, {
      idleReason: 'available',
      summary: getLastPeerDmSummary(messages),
    })
    await writeToMailbox(leadAgentName, {
      from: agentName,
      text: jsonStringify(notification),
      timestamp: new Date().toISOString(),
      color: getTeammateColor(),
    })
    return true
  })
}
```

**权限同步与Leader代理**：队友的权限请求通过`leaderPermissionBridge`转发到Leader UI，Leader审批后通过mailbox返回结果，队友通过轮询机制获取权限决策。该机制实现了队友权限的集中管控，避免了每个队友独立请求权限的用户打扰。

Sources: [leaderPermissionBridge.ts](src/utils/swarm/leaderPermissionBridge.ts#L1-L150), [permissionSync.ts](src/utils/swarm/permissionSync.ts#L1-L100), [inProcessRunner.ts](src/utils/swarm/inProcessRunner.ts#L1-L150)

## Agent上下文隔离：并发执行保障

Agent上下文通过AsyncLocalStorage实现异步调用链的上下文隔离，避免了AppState全局状态在并发Agent间的污染。每个Agent（Subagent或Teammate）拥有独立的上下文对象，包含agentId、teamName、颜色标识和计划模式标记，所有异步操作自动继承该上下文。

Sources: [agentContext.ts](src/utils/agentContext.ts#L1-L179)

**上下文类型定义**：

```typescript
export type SubagentContext = {
  agentId: string
  parentSessionId?: string
  agentType: 'subagent'
  subagentName?: string
  isBuiltIn?: boolean
  invokingRequestId?: string
  invocationKind?: 'spawn' | 'resume'
  invocationEmitted?: boolean
}

export type TeammateAgentContext = {
  agentId: string           // "researcher@my-team"
  agentName: string         // "researcher"
  teamName: string
  agentColor?: string
  planModeRequired: boolean
  parentSessionId: string
  isTeamLead: boolean
  agentType: 'teammate'
  invokingRequestId?: string
  invocationKind?: 'spawn' | 'resume'
  invocationEmitted?: boolean
}

export type AgentContext = SubagentContext | TeammateAgentContext
```

**上下文API设计**：`runWithAgentContext`封装AsyncLocalStorage.run，`getAgentContext`返回当前上下文，`consumeInvokingRequestId`实现一次性消费语义（首次调用返回request_id，后续调用返回undefined），用于遥测边缘事件追踪。

```typescript
const agentContextStorage = new AsyncLocalStorage<AgentContext>()

export function getAgentContext(): AgentContext | undefined {
  return agentContextStorage.getStore()
}

export function runWithAgentContext<T>(context: AgentContext, fn: () => T): T {
  return agentContextStorage.run(context, fn)
}

export function consumeInvokingRequestId():
  | { invokingRequestId: string; invocationKind: 'spawn' | 'resume' | undefined }
  | undefined {
  const context = getAgentContext()
  if (!context?.invokingRequestId || context.invocationEmitted) {
    return undefined
  }
  context.invocationEmitted = true
  return {
    invokingRequestId: context.invokingRequestId,
    invocationKind: context.invocationKind,
  }
}
```

**并发隔离机制原理**：当多个Agent被后台化（ctrl+b）后并发执行，AppState作为单一共享状态会被覆盖（Agent A的事件可能使用Agent B的上下文），AsyncLocalStorage通过异步调用链的栈帧隔离保证每个Agent的上下文独立，避免了并发污染。

Sources: [agentContext.ts](src/utils/agentContext.ts#L18-L45), [teammateContext.ts](src/utils/teammateContext.ts#L1-L100)

## In-Process队友执行：生命周期与权限管理

In-process队友通过`inProcessRunner`封装`runAgent`函数，实现了完整生命周期管理：启动、进度追踪、空闲通知、计划模式审批和终止清理。该模块通过`runWithTeammateContext`注入队友上下文，通过`createInProcessCanUseTool`实现权限代理，通过mailbox机制接收Leader指令。

Sources: [inProcessRunner.ts](src/utils/swarm/inProcessRunner.ts#L1-L1553), [types.ts](src/tasks/InProcessTeammateTask/types.ts#L1-L122)

**队友身份与状态结构**：

```typescript
export type TeammateIdentity = {
  agentId: string           // "researcher@my-team"
  agentName: string         // "researcher"
  teamName: string
  color?: string
  planModeRequired: boolean
  parentSessionId: string
}

export type InProcessTeammateTaskState = TaskStateBase & {
  type: 'in_process_teammate'
  identity: TeammateIdentity
  
  prompt: string
  model?: string
  selectedAgent?: AgentDefinition
  abortController?: AbortController
  currentWorkAbortController?: AbortController
  
  awaitingPlanApproval: boolean
  permissionMode: PermissionMode
  
  messages?: Message[]
  pendingUserMessages: string[]
  
  isIdle: boolean
  shutdownRequested: boolean
  onIdleCallbacks?: Array<() => void>
}
```

**权限代理实现**：`createInProcessCanUseTool`函数创建权限检查钩子，当队友请求权限时：
1. 通过Leader的ToolUseConfirm队列展示权限对话框（带Worker徽章）
2. Leader审批后结果写入队友mailbox
3. 队友通过轮询（500ms间隔）获取决策
4. 如果桥接不可用，降级到mailbox请求机制

Sources: [inProcessRunner.ts](src/utils/swarm/inProcessRunner.ts#L68-L150), [leaderPermissionBridge.ts](src/utils/swarm/leaderPermissionBridge.ts#L1-L100)

**进度追踪与UI同步**：队友通过`ProgressTracker`记录工具调用和token消耗，UI通过`CoordinatorTaskPanel`实时展示进度条，通过`AgentProgressLine`展示当前活动。消息历史限制在50条（`TEAMMATE_MESSAGES_UI_CAP`）避免内存膨胀。

```typescript
export const TEAMMATE_MESSAGES_UI_CAP = 50

export function appendCappedMessage<T>(
  prev: readonly T[] | undefined,
  item: T,
): T[] {
  if (prev === undefined || prev.length === 0) {
    return [item]
  }
  if (prev.length >= TEAMMATE_MESSAGES_UI_CAP) {
    const next = prev.slice(-(TEAMMATE_MESSAGES_UI_CAP - 1))
    next.push(item)
    return next
  }
  return [...prev, item]
}
```

## 工作流示例：并行调研与代码审查

以下展示Coordinator如何并行调度多个Worker完成调研与审查任务，并通过异步通知机制合成结果：

Sources: [prompt.ts](src/tools/AgentTool/prompt.ts#L150-L288), [coordinatorMode.ts](src/coordinator/coordinatorMode.ts#L157-L273)

```mermaid
sequenceDiagram
    participant User
    participant Coordinator
    participant Worker1 as Worker: Bug Investigator
    participant Worker2 as Worker: Token Storage Researcher
    participant TS as Task Framework
    participant MBX as Mailbox
    
    User->>Coordinator: "Fix auth bug and secure token storage"
    
    Coordinator->>Worker1: AgentTool({description: "Investigate auth bug", prompt: "..."})
    Coordinator->>Worker2: AgentTool({description: "Research secure token storage", prompt: "..."})
    Coordinator->>User: "Investigating both issues in parallel"
    
    Worker1->>TS: Register task (agent-a1b)
    Worker2->>TS: Register task (agent-a2c)
    
    par Worker Execution
        Worker1->>Worker1: Read src/auth/validate.ts
        Worker1->>Worker1: Grep for "confirmTokenExists"
        Worker1->>TS: Update progress (toolUseCount: 3, tokenCount: 1200)
    and
        Worker2->>Worker2: WebSearch for "secure token storage"
        Worker2->>Worker2: Read docs/security.md
        Worker2->>TS: Update progress (toolUseCount: 2, tokenCount: 800)
    end
    
    Worker1->>MBX: Send <task-notification> (agent-a1b, completed, "Found null pointer in validate.ts:42")
    Worker2->>MBX: Send <task-notification> (agent-a2c, completed, "Recommend encrypted env vars")
    
    MBX->>Coordinator: Receive notification (agent-a1b)
    Coordinator->>User: "Found bug in validate.ts. Waiting on token storage research."
    Coordinator->>Worker1: SendMessage({to: "agent-a1b", message: "Fix the null pointer in src/auth/validate.ts:42"})
    
    MBX->>Coordinator: Receive notification (agent-a2c)
    Coordinator->>User: "Both complete. Bug fixed in validate.ts. Token storage: use encrypted env vars."
    
    Coordinator->>TS: Complete both tasks
    Coordinator->>User: "Auth bug fixed. Token storage secured with encrypted environment variables."
```

**关键协作模式**：
- **并行启动**：Coordinator在单个消息中调用两次AgentTool，Worker并行执行不阻塞
- **异步通知**：Worker完成后发送`<task-notification>`，Coordinator不轮询等待
- **上下文继续**：Coordinator通过SendMessage继续已完成的Worker，利用其加载的上下文执行后续任务
- **结果合成**：Coordinator汇总多个Worker的结果后向用户报告，不预判或伪造Worker输出

Sources: [coordinatorMode.ts](src/coordinator/coordinatorMode.ts#L157-L273), [AgentTool.tsx](src/tools/AgentTool/AgentTool.tsx#L1-L200)

## 最佳实践：高效协作原则

基于Coordinator模式的设计哲学，以下是高效使用多智能体协作的关键原则：

Sources: [prompt.ts](src/tools/AgentTool/prompt.ts#L1-L288), [coordinatorMode.ts](src/coordinator/coordinatorMode.ts#L157-L370)

### 1. 任务分解策略
- **独立性优先**：将可独立完成的任务并行调度，避免串行依赖造成等待
- **层次化委托**：Coordinator分解高层目标，Worker分解技术细节，形成任务树
- **上下文最小化**：Worker间不共享上下文，避免结果污染和依赖循环

### 2. 上下文传递规范
- **完整背景**：向Worker提供任务背景、已尝试方法、约束条件，避免浅层指令
- **范围明确**：明确指定文件路径、行号、具体修改内容，避免模糊委托
- **理解验证**：避免"基于你的发现修复bug"式委托，Coordinator需理解Worker结果后合成方案

### 3. Fork与Subagent选择
- **Fork场景**：调研类任务、中间输出不值得保留的任务、可继承Coordinator缓存的任务
- **Subagent场景**：需要完全独立上下文的任务、代码审查等需要客观性的任务
- **模型一致性**：Fork使用默认模型继承缓存，不设置model参数

### 4. 结果处理机制
- **异步等待**：Coordinator不读取Worker的output_file或tail输出，等待通知到达
- **结果非预测**：Coordinator不预判Worker结果格式或内容，通知到达后再处理
- **状态透明**：Worker执行中用户询问时Coordinator提供状态而非伪造结果

### 5. 后端环境适配
- **iTerm2优先**：macOS本地开发优先选择iTerm2后端，利用原生分割Pane
- **tmux兜底**：远程SSH或Linux环境使用tmux后端，保证终端复用能力
- **in-process降级**：资源受限环境或单进程调试使用in-process后端，零开销启动

Sources: [prompt.ts](src/tools/AgentTool/prompt.ts#L73-L150), [backends/detection.ts](src/utils/swarm/backends/detection.ts#L1-L100)

## 技术实现细节：关键代码路径

**AgentTool调用流程**：

Sources: [AgentTool.tsx](src/tools/AgentTool/AgentTool.tsx#L1-L1398), [runAgent.ts](src/tools/AgentTool/runAgent.ts#L1-L100)

```typescript
export const AgentTool = buildTool({
  async prompt({ agents, tools, getToolPermissionContext, mcpClients, ... }) {
    // 检查Coordinator模式开关
    if (isCoordinatorMode()) {
      return getCoordinatorSystemPrompt()
    }
    
    // 检查Swarm模式开关
    if (isAgentSwarmsEnabled()) {
      return getSwarmPrompt(agents, tools)
    }
    
    // 默认Agent工具Prompt
    return getPrompt(agents, tools)
  },
  
  async call({ input, toolUseContext, ... }) {
    // 解析输入参数
    const { description, prompt, subagent_type, model, isolation, ... } = input
    
    // Fork子Agent路径（继承上下文）
    if (isForkSubagentEnabled() && !subagent_type) {
      return runForkedAgent({ prompt, description, ... })
    }
    
    // Swarm队友路径（团队协作）
    if (isAgentSwarmsEnabled() && input.name) {
      return spawnTeammate({ name, team_name, prompt, ... })
    }
    
    // 远程Agent路径（云端执行）
    if (isolation === 'remote') {
      return registerRemoteAgentTask({ description, prompt, ... })
    }
    
    // 本地Agent路径（in-process执行）
    return registerAsyncAgent({ description, prompt, agentType, ... })
  },
})
```

**任务状态更新机制**：

Sources: [LocalAgentTask.tsx](src/tasks/LocalAgentTask/LocalAgentTask.tsx#L200-L400), [framework.ts](src/utils/task/framework.ts#L1-L100)

```typescript
export function updateTaskState<T extends TaskState>(
  taskId: string,
  setAppState: SetAppState,
  updater: (task: T) => T,
): void {
  setAppState(prev => {
    const task = prev.tasks[taskId]
    if (!task) return prev
    const updatedTask = updater(task as T)
    return {
      ...prev,
      tasks: {
        ...prev.tasks,
        [taskId]: updatedTask,
      },
    }
  })
}

export function registerTask(
  task: TaskState,
  setAppState: SetAppState,
): string {
  const taskId = task.id || generateTaskId()
  setAppState(prev => ({
    ...prev,
    tasks: {
      ...prev.tasks,
      [taskId]: {
        ...task,
        id: taskId,
        status: 'pending',
        startTime: Date.now(),
      },
    },
  }))
  return taskId
}
```

## 扩展阅读与相关页面

多智能体协作模式是Claude Code整体架构的顶层编排层，建议结合以下页面深入理解相关组件：

- **[QueryEngine核心引擎](5-queryenginehe-xin-yin-qing)**：理解Coordinator如何集成QueryEngine实现任务分解
- **[工具系统架构](6-gong-ju-ding-yi-yu-zhu-ce-ji-zhi)**：深入AgentTool、SendMessageTool、TaskStopTool的实现细节
- **[AppState架构设计](17-appstatejia-gou-she-ji)**：理解Task状态管理在AppState中的位置与更新机制
- **[React Hooks体系](18-react-hooksti-xi)**：分析CoordinatorTaskPanel如何通过Hooks实现实时进度展示
- **[Bridge通信架构](19-yuan-cheng-kong-zhi-zhu-xun-huan)**：了解RemoteAgentTask与云端CCR环境的通信机制