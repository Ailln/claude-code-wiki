Claude Code 的远程控制系统采用了**双轨架构**：既支持嵌入式 REPL 单会话模式，也支持独立服务器多会话模式。这种设计实现了从轻量级本地开发到大规模并发管理的平滑过渡，核心在于环境轮询机制、传输协议抽象、容量信号控制三大技术支柱的精密协作。

## 架构概览：双轨模式与核心循环

远程控制系统本质上是一个**环境-会话映射引擎**。在多会话服务器模式下，它作为持久进程轮询后端环境 API，将分配的工作项转换为本地 Claude 进程；在 REPL 模式下，它直接连接已创建的会话，将 REPL 消息流实时同步到云端。两种模式的差异在于**环境生命周期管理**的归属：前者由轮询循环主动获取工作，后者由 REPL 主动创建会话。

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L141-L152), [replBridge.ts](src/bridge/replBridge.ts#L85-L100)

### 主循环状态转换图

```mermaid
stateDiagram-v2
    [*] --> EnvironmentRegistration: 启动
    
    state EnvironmentRegistration {
        [*] --> CheckOAuth
        CheckOAuth --> CreateEnvironment: OAuth有效
        CheckOAuth --> [*]: OAuth缺失/401
        CreateEnvironment --> VerifySecret
        VerifySecret --> ActivePolling: 成功
        VerifyEnvironment --> [*]: 失败(重试)
    }
    
    state ActivePolling {
        [*] --> CapacityCheck
        CapacityCheck --> SleepAtCapacity: 达到上限
        CapacityCheck --> PollWork: 有空闲槽位
        
        SleepAtCapacity --> CapacityCheck: 容量唤醒信号
        
        PollWork --> ProcessWork: 收到工作项
        PollWork --> HeartbeatMaintenance: 空轮询
        
        HeartbeatMaintenance --> CapacityCheck: 心跳完成
        
        ProcessWork --> SpawnSession: 新会话
        ProcessWork --> ReconnectSession: 恢复会话
        
        SpawnSession --> TrackSession: 进程创建成功
        ReconnectSession --> TrackSession: JWT刷新
        
        TrackSession --> MonitorSessionActivity: 开始监控
        
        MonitorSessionActivity --> SessionCompleted: 自然结束
        MonitorSessionActivity --> SessionInterrupted: 用户中断
        MonitorSessionActivity --> SessionTimeout: 超时
        
        SessionCompleted --> CleanupSession
        SessionInterrupted --> CleanupSession
        SessionTimeout --> CleanupSession
        
        CleanupSession --> ArchiveSession: 归档记录
        ArchiveSession --> CapacityCheck: 释放槽位
    }
    
    ActivePolling --> GracefulShutdown: 外部中断/SIGTERM
    ActivePolling --> FatalError: 严重错误(404/410)
    
    state GracefulShutdown {
        [*] --> StopActiveSessions
        StopActiveSessions --> DeregisterEnvironment
        DeregisterEnvironment --> [*]
    }
    
    GracefulShutdown --> [*]
    FatalError --> [*]
```

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L202-L270), [replBridge.ts](src/bridge/replBridge.ts#L700-L836)

### 核心架构分层

```mermaid
graph TB
    subgraph "应用层"
        MultiSession[BridgeMain - 多会话服务器]
        REPL[ReplBridge - REPL嵌入模式]
        EnvLess[RemoteBridgeCore - 无环境层直连]
    end
    
    subgraph "传输抽象层"
        V1Transport[V1: HybridTransport<br/>WebSocket读 + POST写]
        V2Transport[V2: SSETransport + CCRClient<br/>SSE读 + CCR写]
        TransportInterface[ReplBridgeTransport接口]
    end
    
    subgraph "会话管理层"
        SessionSpawner[SessionRunner - 进程创建器]
        FlushGate[FlushGate - 消息刷新队列]
        CapacityWake[CapacityWake - 容量唤醒信号]
        JWTScheduler[JWT刷新调度器]
    end
    
    subgraph "消息处理层"
        Messaging[BridgeMessaging - 消息路由器]
        Inbound[InboundMessages - 入站处理]
        Dedup[BoundedUUIDSet - 去重机制]
    end
    
    subgraph "协议适配层"
        BridgeAPI[BridgeApi - 环境API客户端]
        WorkSecret[WorkSecret - 工作密钥解码]
        SessionCompat[SessionIdCompat - ID兼容层]
    end
    
    MultiSession --> TransportInterface
    REPL --> TransportInterface
    EnvLess --> TransportInterface
    
    TransportInterface --> V1Transport
    TransportInterface --> V2Transport
    
    MultiSession --> SessionSpawner
    MultiSession --> CapacityWake
    REPL --> FlushGate
    REPL --> JWTScheduler
    EnvLess --> JWTScheduler
    
    REPL --> Messaging
    EnvLess --> Messaging
    Messaging --> Inbound
    Messaging --> Dedup
    
    MultiSession --> BridgeAPI
    REPL --> BridgeAPI
    EnvLess --> WorkSecret
    BridgeAPI --> WorkSecret
    BridgeAPI --> SessionCompat
```

Sources: [replBridgeTransport.ts](src/bridge/replBridgeTransport.ts#L23-L70), [types.ts](src/bridge/types.ts#L81-L115)

## 轮询循环核心：环境工作分配机制

多会话服务器的核心在于 `runBridgeLoop` 函数实现的**环境轮询循环**。这个循环并非简单的 HTTP 请求重复，而是包含容量控制、心跳维护、错误退避、会话生命周期管理的复杂状态机。其设计哲学是**永不主动退出**：只有在致命错误（404/410环境不存在）或外部中断（SIGTERM）时才会终止，其他错误全部通过退避重试机制恢复。

### 轮询循环代码骨架

```typescript
export async function runBridgeLoop(
  config: BridgeConfig,
  environmentId: string,
  environmentSecret: string,
  api: BridgeApiClient,
  spawner: SessionSpawner,
  logger: BridgeLogger,
  signal: AbortSignal,
  backoffConfig: BackoffConfig = DEFAULT_BACKOFF,
): Promise<void> {
  const controller = new AbortController()
  const loopSignal = controller.signal
  
  // 会话状态集合：进程句柄、JWT令牌、Worktree路径、兼容ID映射
  const activeSessions = new Map<string, SessionHandle>()
  const sessionWorkIds = new Map<string, string>()
  const sessionIngressTokens = new Map<string, string>()
  const sessionWorktrees = new Map<string, WorktreeInfo>()
  const sessionCompatIds = new Map<string, string>()
  
  // 容量唤醒信号：当会话完成时立即唤醒睡眠的轮询
  const capacityWake = createCapacityWake(loopSignal)
  
  // 错误退避状态：连接错误和一般错误独立管理
  let connBackoff = 0
  let generalBackoff = 0
  let connErrorStart = null
  let generalErrorStart = null
  
  // JWT刷新调度器：主动刷新即将过期的会话令牌
  const tokenRefresh = getAccessToken 
    ? createTokenRefreshScheduler({ getAccessToken, onRefresh, label: 'bridge' })
    : null
}
```

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L141-L195), [bridgeMain.ts](src/bridge/bridgeMain.ts#L322-L332)

### 容量控制与并发管理

容量控制通过**双重检查机制**确保并发安全：首先检查当前活跃会话数是否达到 `maxSessions` 上限，其次在达到上限时进入**容量睡眠状态**等待唤醒信号。唤醒信号由 `CapacityWake` 工具类实现，它合并了外部中断信号（用户关闭）和内部容量释放信号（会话完成）。

```typescript
const capacityWake = createCapacityWake(loopSignal)

// 轮询前容量检查
if (activeSessions.size >= config.maxSessions) {
  logger.logVerbose('At capacity, sleeping until slot opens')
  const { signal: sleepSignal, cleanup } = capacityWake.signal()
  
  try {
    await sleep(HEARTBEAT_INTERVAL_MS, sleepSignal)
  } catch (err) {
    if (sleepSignal.aborted) {
      // 外部中断或容量释放，立即重新检查
      continue
    }
    throw err
  } finally {
    cleanup()
  }
  continue
}

// 会话完成时触发容量唤醒
function onSessionDone(sessionId: string) {
  const handle = activeSessions.get(sessionId)
  if (handle) {
    activeSessions.delete(sessionId)
    sessionWorkIds.delete(sessionId)
    sessionIngressTokens.delete(sessionId)
    capacityWake.wake() // 立即唤醒轮询
  }
}
```

Sources: [capacityWake.ts](src/bridge/capacityWake.ts#L28-L56), [bridgeMain.ts](src/bridge/bridgeMain.ts#L371-L400)

### 心跳维护与JWT刷新策略

心跳机制是轮询循环的**生命维持系统**。每个活跃会话每 60 秒发送一次心跳请求，延长服务器端的租约时间。如果心跳失败返回 401/403（JWT 过期），系统立即调用 `reconnectSession` API 触发服务器重新分发工作，这确保了会话不会因令牌过期而意外中断。

```typescript
async function heartbeatActiveWorkItems(): Promise<'ok' | 'auth_failed' | 'fatal' | 'failed'> {
  let anySuccess = false
  let authFailedSessions: string[] = []
  
  for (const [sessionId] of activeSessions) {
    const workId = sessionWorkIds.get(sessionId)
    const ingressToken = sessionIngressTokens.get(sessionId)
    
    try {
      await api.heartbeatWork(environmentId, workId, ingressToken)
      anySuccess = true
    } catch (err) {
      if (err instanceof BridgeFatalError) {
        if (err.status === 401 || err.status === 403) {
          authFailedSessions.push(sessionId)
        } else if (err.status === 404 || err.status === 410) {
          return 'fatal' // 环境已删除，必须退出
        }
      }
    }
  }
  
  // JWT过期会话触发服务器重新分发
  for (const sessionId of authFailedSessions) {
    await api.reconnectSession(environmentId, sessionId)
  }
  
  return authFailedSessions.length > 0 ? 'auth_failed' : (anySuccess ? 'ok' : 'failed')
}
```

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L202-L270), [jwtUtils.ts](src/bridge/jwtUtils.ts)

### 错误退避与重试策略

轮询循环的错误处理采用了**双轨退避策略**：连接错误（网络故障、环境不存在）和一般错误（临时服务器错误）分别维护独立的退避计数器和开始时间。这种分离确保了网络问题的快速恢复（初始 2 秒退避，上限 120 秒）和服务器问题的保守恢复（初始 500ms，上限 30 秒），同时两者都有 10 分钟的最终放弃阈值。

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L59-L79), [bridgeMain.ts](src/bridge/bridgeMain.ts#L322-L332)

## 传输协议抽象：V1与V2的统一接口

传输层的设计核心是**协议隔离**。`ReplBridgeTransport` 接口定义了统一的读写操作表面，而底层实现可以是 V1 的 HybridTransport（WebSocket + HTTP POST）或 V2 的 SSETransport + CCRClient（SSE + CCR 写入）。这种隔离使得上层的 REPL Bridge 和无环境层 Bridge 可以无缝切换协议版本。

### 传输接口定义

```typescript
export type ReplBridgeTransport = {
  // 基础写入操作
  write(message: StdoutMessage): Promise<void>
  writeBatch(messages: StdoutMessage[]): Promise<void>
  
  // 连接管理
  close(): void
  connect(): void
  isConnectedStatus(): boolean
  getStateLabel(): string
  
  // 回调设置
  setOnData(callback: (data: string) => void): void
  setOnClose(callback: (closeCode?: number) => void): void
  setOnConnect(callback: () => void): void
  
  // V2特有能力
  getLastSequenceNum(): number // SSE序号高水位
  readonly droppedBatchCount: number // 批次丢弃计数
  reportState(state: SessionState): void // PUT /worker状态
  reportMetadata(metadata: Record<string, unknown>): void // PUT /worker元数据
  reportDelivery(eventId: string, status: 'processing' | 'processed'): void // 事件投递确认
  flush(): Promise<void> // 写入队列清空
}
```

Sources: [replBridgeTransport.ts](src/bridge/replBridgeTransport.ts#L23-L70)

### V1与V2协议差异对比

| 特性 | V1 (HybridTransport) | V2 (SSETransport + CCRClient) |
|------|---------------------|----------------------------|
| **读取路径** | WebSocket实时流 | SSE持久连接（支持`from_sequence_num`恢复） |
| **写入路径** | HTTP POST到Session-Ingress | CCRClient写入到`/worker/*`端点 |
| **认证方式** | OAuth令牌 | JWT worker令牌（包含session_id claim） |
| **序号机制** | 无序号（依赖服务器消息游标） | SSE序号（断线恢复从高水位继续） |
| **状态报告** | 无 | PUT `/worker/state`通知权限等待状态 |
| **心跳维护** | WebSocket内置心跳 | 独立心跳循环（默认20秒间隔） |
| **批量写入** | 逐条POST（已await） | SerialBatchEventUploader批量上传 |
| **连接恢复** | 服务器重放历史 | SSE `Last-Event-ID`防止重放 |

Sources: [replBridgeTransport.ts](src/bridge/replBridgeTransport.ts#L78-L103), [replBridgeTransport.ts](src/bridge/replBridgeTransport.ts#L119-L200)

### V2传输创建流程

V2传输的创建需要先调用 `registerWorker` 获取 worker epoch，然后同时初始化 SSETransport（读取流）和 CCRClient（写入客户端）。这个过程封装了完整的认证握手：JWT令牌写入环境变量或通过 `getAuthHeaders` 回调提供，确保多会话场景下不会相互覆盖。

```typescript
export async function createV2ReplTransport(opts: {
  sessionUrl: string
  ingressToken: string
  sessionId: string
  initialSequenceNum?: number
  epoch?: number
  heartbeatIntervalMs?: number
  outboundOnly?: boolean
  getAuthToken?: () => string | undefined
}): Promise<ReplBridgeTransport> {
  const epoch = opts.epoch ?? (await registerWorker(sessionUrl, opts.ingressToken))
  
  // 构造SSE流URL
  const sseUrl = new URL(sessionUrl)
  sseUrl.pathname = sseUrl.pathname.replace(/\/$/, '') + '/worker/events/stream'
  
  const sse = new SSETransport(
    sseUrl,
    {},
    sessionId,
    undefined,
    opts.initialSequenceNum,
    opts.getAuthHeaders,
  )
  
  const ccrClient = new CCRClient(
    sessionUrl,
    sessionId,
    epoch,
    opts.heartbeatIntervalMs,
    opts.getAuthHeaders,
  )
  
  return { write, writeBatch, close, connect, getLastSequenceNum, ... }
}
```

Sources: [replBridgeTransport.ts](src/bridge/replBridgeTransport.ts#L119-L200)

## 消息处理流水线：去重、路由与刷新队列

消息处理层是远程控制的**数据总线核心**。入站消息需要经过严格的类型检查、UUID去重、控制请求路由；出站消息需要经过可传输性过滤、批量写入、刷新队列管理。整个流水线设计为**纯函数式**：所有状态（transport、sessionId、UUID集合）都作为参数传入，确保模块可被多种场景复用。

### 入站消息处理流程

```typescript
export function handleIngressMessage(
  data: string,
  recentPostedUUIDs: BoundedUUIDSet,
  recentInboundUUIDs: BoundedUUIDSet,
  onInboundMessage: ((msg: SDKMessage) => void | Promise<void>) | undefined,
  onPermissionResponse?: ((response: SDKControlResponse) => void) | undefined,
  onControlRequest?: ((request: SDKControlRequest) => void) | undefined,
): void {
  const parsed: unknown = normalizeControlMessageKeys(jsonParse(data))
  
  // 优先处理控制响应（权限决策）
  if (isSDKControlResponse(parsed)) {
    onPermissionResponse?.(parsed)
    return
  }
  
  // 处理控制请求（set_model, initialize, can_use_tool）
  if (isSDKControlRequest(parsed)) {
    onControlRequest?.(parsed)
    return
  }
  
  if (!isSDKMessage(parsed)) return
  
  const uuid = parsed.uuid
  
  // 去重1：忽略自己发送的消息回声
  if (uuid && recentPostedUUIDs.has(uuid)) {
    logForDebugging(`[bridge:repl] Ignoring echo: type=${parsed.type} uuid=${uuid}`)
    return
  }
  
  // 去重2：忽略已处理的重复投递（SSE序号失败时的服务器重放）
  if (uuid && recentInboundUUIDs.has(uuid)) {
    logForDebugging(`[bridge:repl] Ignoring re-delivered inbound: uuid=${uuid}`)
    return
  }
  
  if (parsed.type === 'user') {
    recentInboundUUIDs.add(uuid)
    void onInboundMessage?.(parsed) // 异步处理（附件可能需要网络下载）
  }
}
```

Sources: [bridgeMessaging.ts](src/bridge/bridgeMessaging.ts#L132-L200)

### FlushGate：历史消息刷新队列管理

当Bridge会话启动时，历史消息需要通过单次 HTTP POST 刷新到服务器。在这个刷新期间，新产生的消息不能直接发送，否则会与历史消息交错导致顺序混乱。`FlushGate` 类实现了一个**状态机队列**：刷新开始时队列激活，新消息入队；刷新结束时返回队列内容供发送。

```typescript
export class FlushGate<T> {
  private _active = false
  private _pending: T[] = []
  
  get active(): boolean {
    return this._active
  }
  
  get pendingCount(): number {
    return this._pending.length
  }
  
  /** 标记刷新开始，后续消息将入队 */
  start(): void {
    this._active = true
  }
  
  /** 结束刷新，返回队列消息供发送 */
  end(): T[] {
    this._active = false
    return this._pending.splice(0)
  }
  
  /** 尝试入队，返回true表示已入队，false表示应直接发送 */
  enqueue(...items: T[]): boolean {
    if (!this._active) return false
    this._pending.push(...items)
    return true
  }
  
  /** 清空队列（传输永久关闭） */
  drop(): number {
    this._active = false
    const count = this._pending.length
    this._pending.length = 0
    return count
  }
  
  /** 仅清除激活标志（传输替换场景） */
  deactivate(): void {
    this._active = false
  }
}
```

Sources: [flushGate.ts](src/bridge/flushGate.ts#L16-L71)

### 消息可传输性过滤

并非所有 REPL 消息都应传输到远程会话。系统定义了严格的**可传输性规则**：用户消息、助手消息、本地命令系统事件可以传输；工具结果、进度消息、虚拟消息（REPL内部调用）被过滤。这种过滤避免了远程端接收到冗余的技术细节，保持了会话视图的简洁性。

```typescript
export function isEligibleBridgeMessage(m: Message): boolean {
  // 虚拟消息（REPL内部工具调用）仅用于显示，远程端看工具调用摘要
  if ((m.type === 'user' || m.type === 'assistant') && m.isVirtual) {
    return false
  }
  return (
    m.type === 'user' ||
    m.type === 'assistant' ||
    (m.type === 'system' && m.subtype === 'local_command')
  )
}
```

Sources: [bridgeMessaging.ts](src/bridge/bridgeMessaging.ts#L77-L88)

## 会话生命周期管理：创建、监控与清理

会话的生命周期从 `spawnSession` 开始，到 `onSessionDone` 结束，中间经历了活动监控、JWT刷新、超时检查、异常中断等多个阶段。每个阶段都有明确的**状态转换边界**和**资源清理责任**，确保会话结束时不会留下孤立进程、Worktree泄漏或未归档的数据库记录。

### 会话进程创建流程

会话创建通过 `SessionSpawner` 接口抽象，具体实现在 `sessionRunner.ts` 中。创建流程包含三个关键步骤：构造进程参数（包括SDK URL、JWT令牌、CCR v2环境变量）、启动子进程、建立活动监控管道。Worktree模式下还需要额外的Git Worktree创建步骤。

Sources: [sessionRunner.ts](src/bridge/sessionRunner.ts), [types.ts](src/bridge/types.ts#L178-L190)

### 会话活动监控与状态更新

每个会话维护一个**环形缓冲区**记录最近10个活动事件（工具启动、文本输出、结果、错误）。轮询循环每秒检查所有活跃会话的 `currentActivity`，将最新状态推送到日志器的多会话显示。这种监控确保了用户可以实时看到每个并发会话的执行进度。

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L371-L400), [types.ts](src/bridge/types.ts#L55-L61)

### 会话完成与资源清理

会话完成触发 `onSessionDone` 回调，执行以下清理序列：

1. **释放容量槽位**：删除 `activeSessions` 映射，触发 `capacityWake.wake()`
2. **停止Worktree进程**：如果是Worktree模式，执行 `git worktree remove`
3. **归档会话记录**：调用 `api.archiveSession` 在服务器端标记会话结束
4. **清理定时器**：移除会话超时定时器

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L317-L321), [types.ts](src/bridge/types.ts#L53)

### 超时与会话中断处理

会话超时通过**独立定时器**管理：每个会话启动时设置 `setTimeout(sessionTimeoutMs)`，到期时将会话ID加入 `timedOutSessions` 集合并调用 `handle.forceKill()`。这个集合帮助 `onSessionDone` 区分自然完成、用户中断和超时杀死三种状态，避免超时杀死被误报为服务器主动中断。

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L174-L188), [types.ts](src/bridge/types.ts#L2)

## 无环境层直连：简化架构的新协议

无环境层Bridge（EnvLess Bridge）是针对 REPL 场景的**协议简化版**。它直接调用 `POST /v1/code/sessions/{id}/bridge` 获取 worker JWT，跳过了整个环境注册、轮询、ACK、心跳、取消注册生命周期。这种简化减少了网络往返次数，降低了系统复杂度，特别适合单会话、用户主动创建的场景。

### 无环境层Bridge初始化流程

```typescript
export async function initEnvLessBridgeCore(params: EnvLessBridgeParams): Promise<ReplBridgeHandle | null> {
  // 1. 创建会话（POST /v1/code/sessions，无env_id）
  const sessionId = await createCodeSession(baseUrl, accessToken, title, timeout)
  
  // 2. 获取Bridge凭证（POST /bridge → worker_jwt, expires_in, api_base_url）
  const credentials = await fetchRemoteCredentials(sessionId, baseUrl, accessToken, timeout)
  
  // 3. 创建V2传输（每次/bridge调用返回新epoch）
  const transport = await createV2ReplTransport({
    sessionUrl: credentials.api_base_url,
    ingressToken: credentials.worker_jwt,
    sessionId,
    epoch: credentials.worker_epoch,
  })
  
  // 4. 创建JWT刷新调度器（主动调用/bridge获取新令牌）
  const tokenRefresh = createTokenRefreshScheduler({
    sessionId,
    workerJwtExpiresIn: credentials.expires_in,
    onRefresh: async () => {
      const newCreds = await fetchRemoteCredentials(sessionId, ...)
      transport.updateCredentials(newCreds.worker_jwt, newCreds.worker_epoch)
    }
  })
}
```

Sources: [remoteBridgeCore.ts](src/bridge/remoteBridgeCore.ts#L140-L200), [remoteBridgeCore.ts](src/bridge/remoteBridgeCore.ts#L1-L29)

### 无环境层与传统Bridge对比

| 特性 | 传统环境层Bridge | 无环境层Bridge |
|------|----------------|---------------|
| **会话创建** | 轮询分发 → 接收工作项 | 直接POST `/v1/code/sessions` |
| **令牌获取** | WorkSecret解码（轮询返回） | POST `/bridge` 直接返回worker JWT |
| **生命周期** | 注册→轮询→ACK→心跳→取消注册 | 仅JWT刷新（每次/bridge返回新epoch） |
| **适用场景** | 多会话服务器、无人值守模式 | REPL单会话、用户主动控制 |
| **认证复杂度** | OAuth + EnvironmentSecret + JWT | OAuth → JWT（一步转换） |
| **网络往返** | 每次工作项需5步握手 | 会话创建2步，后续仅刷新 |

Sources: [remoteBridgeCore.ts](src/bridge/remoteBridgeCore.ts#L10-L29), [replBridge.ts](src/bridge/replBridge.ts#L85-L100)

## 下一步建议

基于当前对远程控制主循环的理解，建议按以下顺序深入相关主题：

1. **会话管理与JWT认证机制**：深入理解JWT刷新调度器、WorkSecret解码、Session-Ingress认证流程，参见[会话管理与JWT认证](20-hui-hua-guan-li-yu-jwtren-zheng)

2. **多智能体协作模式**：了解如何在多会话服务器上扩展Agent群体，参见[多智能体协作模式](22-duo-zhi-neng-ti-xie-zuo-mo-shi)

3. **MCP协议集成**：理解远程控制如何与MCP服务器交互，参见[MCP协议集成](12-mcpxie-yi-ji-cheng)

4. **整体架构概览**：回到顶层视角理解所有子系统如何协作，参见[整体架构概览](4-zheng-ti-jia-gou-gai-lan)