Claude Code的会话管理系统是Bridge通信架构的核心组件，负责远程会话的生命周期管理、JWT token自动刷新以及WebSocket连接维护。该系统通过分层设计实现了高可用性的远程控制能力，支持多会话并行执行和权限请求流转。

## JWT认证机制

JWT认证是整个会话管理系统的安全基石，采用主动刷新策略避免token过期导致的服务中断。系统通过`createTokenRefreshScheduler`创建刷新调度器，在token过期前5分钟自动触发刷新操作，确保会话持续可用。

### Token解码与验证

JWT解码采用无签名验证的payload提取方式，适用于会话ingress token的快速解析：

```typescript
export function decodeJwtPayload(token: string): unknown | null {
  const jwt = token.startsWith('sk-ant-si-')
    ? token.slice('sk-ant-si-'.length)
    : token
  const parts = jwt.split('.')
  if (parts.length !== 3 || !parts[1]) return null
  try {
    return jsonParse(Buffer.from(parts[1], 'base64url').toString('utf8'))
  } catch {
    return null
  }
}
```

解码逻辑首先剥离`sk-ant-si-`前缀（会话ingress标识），然后提取payload部分进行base64url解码。`decodeJwtExpiry`函数专门用于获取`exp`声明，计算刷新触发时间：

```mermaid
flowchart LR
    A[JWT Token] --> B{检查前缀}
    B -->|sk-ant-si-| C[剥离前缀]
    B -->|无前缀| D[直接解析]
    C --> E[分割三段]
    D --> E
    E --> F[提取Payload]
    F --> G[Base64URL解码]
    G --> H[JSON解析]
    H --> I[返回Payload对象]
```

Sources: [jwtUtils.ts](src/bridge/jwtUtils.ts#L19-L35)

### Token刷新调度器

刷新调度器采用generation计数器机制防止异步刷新冲突，每个会话维护独立的定时器和失败计数器：

```typescript
export function createTokenRefreshScheduler({
  getAccessToken,
  onRefresh,
  label,
  refreshBufferMs = TOKEN_REFRESH_BUFFER_MS,
}): {
  schedule: (sessionId: string, token: string) => void
  scheduleFromExpiresIn: (sessionId: string, expiresInSeconds: number) => void
  cancel: (sessionId: string) => void
  cancelAll: () => void
}
```

调度器核心特性：

| 配置参数 | 默认值 | 作用 |
|---------|--------|------|
| `refreshBufferMs` | 5分钟 (300,000ms) | 过期前多久触发刷新 |
| `FALLBACK_REFRESH_INTERVAL_MS` | 30分钟 | 无法解码JWT时的回退间隔 |
| `MAX_REFRESH_FAILURES` | 3次 | 最大连续失败次数 |
| `REFRESH_RETRY_DELAY_MS` | 60秒 | 无token时的重试延迟 |

Sources: [jwtUtils.ts](src/bridge/jwtUtils.ts#L61-L90)

### OAuth集成与多源认证

认证系统支持多种token来源的优先级调度，确保在各种环境下都能获取有效凭证：

```typescript
export function getAuthTokenSource() {
  // 裸模式(--bare): 仅允许apiKeyHelper
  if (isBareMode()) {
    if (getConfiguredApiKeyHelper()) {
      return { source: 'apiKeyHelper' as const, hasToken: true }
    }
    return { source: 'none' as const, hasToken: false }
  }
  
  // 检查环境变量token
  if (process.env.ANTHROPIC_AUTH_TOKEN && !isManagedOAuthContext()) {
    return { source: 'ANTHROPIC_AUTH_TOKEN' as const, hasToken: true }
  }
  
  // 检查文件描述符传递的OAuth token
  const oauthTokenFromFd = getOAuthTokenFromFileDescriptor()
  if (oauthTokenFromFd) {
    if (process.env.CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR) {
      return {
        source: 'CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR' as const,
        hasToken: true,
      }
    }
    return { source: 'CCR_OAUTH_TOKEN_FILE' as const, hasToken: true }
  }
  
  // 检查OAuth存储
  const oauthTokens = getClaudeAIOAuthTokens()
  // ...
}
```

Token来源优先级从高到低：环境变量 → 文件描述符 → OAuth存储 → apiKeyHelper。`isManagedOAuthContext()`函数检测CCR和Claude Desktop等受管环境，防止这些环境意外使用用户的本地API key配置。

Sources: [auth.ts](src/utils/auth.ts#L48-L127)

## 会话生命周期管理

会话生命周期从创建到销毁经历完整的阶段流转，每个阶段都有明确的状态转换和清理机制。

### 会话创建流程

Bridge会话通过`createBridgeSession`函数创建，支持预填充对话历史和Git仓库上下文：

```typescript
export async function createBridgeSession({
  environmentId,
  title,
  events,
  gitRepoUrl,
  branch,
  signal,
  baseUrl: baseUrlOverride,
  getAccessToken,
  permissionMode,
}): Promise<string | null>
```

创建流程构建包含Git元数据的请求体：

```mermaid
sequenceDiagram
    participant Bridge as Bridge客户端
    participant API as API服务器
    participant Git as Git仓库
    
    Bridge->>Git: 解析远程URL
    Git->>Bridge: 返回仓库信息
    Bridge->>Bridge: 构建GitSource/GitOutcome
    Bridge->>API: POST /v1/sessions
    API->>Bridge: 返回session_id
    Bridge->>Bridge: 存储session_id和compat_id
```

`session_context`字段包含sources（Git仓库源）和outcomes（预期分支信息），模型配置通过`getMainLoopModel()`动态获取：

```typescript
const requestBody = {
  ...(title !== undefined && { title }),
  events,
  session_context: {
    sources: gitSource ? [gitSource] : [],
    outcomes: gitOutcome ? [gitOutcome] : [],
    model: getMainLoopModel(),
  },
  environment_id: environmentId,
  source: 'remote-control',
  ...(permissionMode && { permission_mode: permissionMode }),
}
```

Sources: [createSession.ts](src/bridge/createSession.ts#L49-L144)

### 会话运行器架构

`SessionRunner`负责子进程生命周期管理，通过`spawn`方法启动Claude CLI进程并注入必要的认证参数：

```typescript
export type SessionHandle = {
  sessionId: string
  done: Promise<SessionDoneStatus>
  kill(): void
  forceKill(): void
  activities: SessionActivity[]
  currentActivity: SessionActivity | null
  accessToken: string
  lastStderr: string[]
  writeStdin(data: string): void
  updateAccessToken(token: string): void
}
```

SessionHandle提供完整的进程控制能力：

| 方法 | 作用 |
|------|------|
| `kill()` | 发送SIGTERM优雅终止 |
| `forceKill()` | 发送SIGKILL强制终止 |
| `writeStdin()` | 直接写入子进程stdin |
| `updateAccessToken()` | 更新运行中的token |

活动提取函数`extractActivities`解析assistant消息中的工具使用和文本输出，构建实时状态摘要：

```typescript
const TOOL_VERBS: Record<string, string> = {
  Read: 'Reading',
  Write: 'Writing',
  Edit: 'Editing',
  Bash: 'Running',
  Glob: 'Searching',
  Grep: 'Searching',
  WebFetch: 'Fetching',
  WebSearch: 'Searching',
  Task: 'Running task',
}
```

Sources: [sessionRunner.ts](src/bridge/sessionRunner.ts#L40-L111)

### 会话ID兼容性层

CCR v2引入了session ID的tagged格式转换，`sessionIdCompat`模块处理基础设施层（`cse_*`）和兼容API层（`session_*`）之间的映射：

```typescript
export function toCompatSessionId(id: string): string {
  if (!id.startsWith('cse_')) return id
  if (_isCseShimEnabled && !_isCseShimEnabled()) return id
  return 'session_' + id.slice('cse_'.length)
}

export function toInfraSessionId(id: string): string {
  if (!id.startsWith('session_')) return id
  return 'cse_' + id.slice('session_'.length)
}
```

转换逻辑保留底层UUID不变，仅替换前缀。`sameSessionId`函数用于比较不同tagged格式的session ID：

```typescript
export function sameSessionId(a: string, b: string): boolean {
  if (a === b) return true
  const aBody = a.slice(a.lastIndexOf('_') + 1)
  const bBody = b.slice(b.lastIndexOf('_') + 1)
  return aBody.length >= 4 && aBody === bBody
}
```

Sources: [sessionIdCompat.ts](src/bridge/sessionIdCompat.ts#L27-L58)

## 远程会话连接管理

远程会话通过WebSocket建立双向通信通道，`RemoteSessionManager`协调消息收发和权限请求流转。

### WebSocket连接建立

`SessionsWebSocket`类实现标准的连接-认证-订阅流程：

```typescript
export class SessionsWebSocket {
  constructor(
    private readonly sessionId: string,
    private readonly orgUuid: string,
    private readonly getAccessToken: () => string,
    private readonly callbacks: SessionsWebSocketCallbacks,
  ) {}
  
  async connect(): Promise<void> {
    const baseUrl = getOauthConfig().BASE_API_URL.replace('https://', 'wss://')
    const url = `${baseUrl}/v1/sessions/ws/${this.sessionId}/subscribe?organization_uuid=${this.orgUuid}`
    
    const headers = {
      Authorization: `Bearer ${accessToken}`,
      'anthropic-version': '2023-06-01',
    }
    // WebSocket连接建立...
  }
}
```

连接参数说明：

| 参数 | 来源 | 作用 |
|------|------|------|
| `sessionId` | 会话创建响应 | 标识订阅的会话 |
| `orgUuid` | OAuth profile | 组织隔离 |
| `accessToken` | Token刷新器 | 连接认证 |

Sources: [SessionsWebSocket.ts](src/remote/SessionsWebSocket.ts#L75-L105)

### 消息类型与处理

WebSocket接收的消息分为四类，通过类型守卫`isSDKMessage`区分：

```typescript
function isSDKMessage(
  message: SDKMessage | SDKControlRequest | SDKControlResponse | SDKControlCancelRequest,
): message is SDKMessage {
  return (
    message.type !== 'control_request' &&
    message.type !== 'control_response' &&
    message.type !== 'control_cancel_request'
  )
}
```

消息处理流程：

```mermaid
flowchart TD
    A[WebSocket消息] --> B{消息类型}
    B -->|SDKMessage| C[转发给onMessage回调]
    B -->|control_request| D[权限请求处理]
    B -->|control_cancel_request| E[取消待处理权限]
    B -->|control_response| F[确认响应]
    D --> G[存入pendingPermissionRequests]
    G --> H[触发onPermissionRequest回调]
    E --> I[删除pending条目]
    I --> J[触发onPermissionCancelled回调]
```

`RemoteSessionManager`维护`pendingPermissionRequests` Map存储等待用户决策的权限请求，key为`request_id`：

Sources: [RemoteSessionManager.ts](src/remote/RemoteSessionManager.ts#L1-L75)

### 权限请求响应机制

权限请求采用异步响应模式，用户决策通过`sendPermissionDecision`回传：

```typescript
async sendPermissionDecision(
  requestId: string,
  response: RemotePermissionResponse,
): Promise<void> {
  const permissionResponse: PermissionResponseEvent = {
    type: 'control_response',
    response: {
      subtype: 'success',
      request_id: requestId,
      response: response.behavior === 'allow'
        ? { behavior: 'allow', updatedInput: response.updatedInput }
        : { behavior: 'deny', message: response.message },
    },
  }
  
  await sendEventToRemoteSession(
    this.config.sessionId,
    permissionResponse,
    this.config.getAccessToken(),
    this.config.orgUuid,
  )
}
```

响应结构包含`behavior`字段（`allow`或`deny`）以及相应的payload。`sendEventToRemoteSession`函数通过HTTP POST将事件发送到CCR后端。

Sources: [RemoteSessionManager.ts](src/remote/RemoteSessionManager.ts#L195-L215)

## Bridge主循环与多会话调度

Bridge主循环是整个远程控制系统的协调核心，负责工作轮询、会话调度、token刷新和异常处理。

### 工作轮询机制

`runBridgeLoop`函数实现长时间运行的轮询循环，采用退避策略处理连接错误：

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
  initialSessionId?: string,
  getAccessToken?: () => string | undefined | Promise<string | undefined>,
): Promise<void>
```

退避配置参数：

```typescript
const DEFAULT_BACKOFF: BackoffConfig = {
  connInitialMs: 2_000,
  connCapMs: 120_000,      // 连接错误上限: 2分钟
  connGiveUpMs: 600_000,   // 连接放弃阈值: 10分钟
  generalInitialMs: 500,
  generalCapMs: 30_000,
  generalGiveUpMs: 600_000,
}
```

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L1-L90)

### 多会话并行调度

系统通过`activeSessions` Map管理并行会话，每个会话维护独立的超时定时器和活动追踪：

```typescript
const activeSessions = new Map<string, SessionHandle>()
const sessionStartTimes = new Map<string, number>()
const sessionWorkIds = new Map<string, string>()
const sessionCompatIds = new Map<string, string>()
const sessionIngressTokens = new Map<string, string>()
const sessionTimers = new Map<string, ReturnType<typeof setTimeout>>()
const v2Sessions = new Set<string>()
```

会话完成回调`onSessionDone`执行清理流程：

```typescript
function onSessionDone(
  sessionId: string,
  startTime: number,
  handle: SessionHandle,
): (status: SessionDoneStatus) => void {
  return (rawStatus: SessionDoneStatus): void => {
    activeSessions.delete(sessionId)
    sessionStartTimes.delete(sessionId)
    sessionWorkIds.delete(sessionId)
    sessionIngressTokens.delete(sessionId)
    const compatId = sessionCompatIds.get(sessionId) ?? sessionId
    sessionCompatIds.delete(sessionId)
    v2Sessions.delete(sessionId)
    
    // 清除定时器和刷新器
    const timer = sessionTimers.get(sessionId)
    if (timer) {
      clearTimeout(timer)
      sessionTimers.delete(sessionId)
    }
    tokenRefresh?.cancel(sessionId)
    
    // 触发容量唤醒
    capacityWake.wake()
  }
}
```

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L200-L430)

### Token刷新与心跳维护

系统在两个层面维护token有效性：OAuth层面的主动刷新和JWT层面的心跳检测：

```typescript
async function heartbeatActiveWorkItems(): Promise<
  'ok' | 'auth_failed' | 'fatal' | 'failed'
> {
  for (const [sessionId] of activeSessions) {
    const workId = sessionWorkIds.get(sessionId)
    const ingressToken = sessionIngressTokens.get(sessionId)
    if (!workId || !ingressToken) continue
    
    try {
      await api.heartbeatWork(environmentId, workId, ingressToken)
      anySuccess = true
    } catch (err) {
      if (err instanceof BridgeFatalError) {
        if (err.status === 401 || err.status === 403) {
          authFailedSessions.push(sessionId)
        }
      }
    }
  }
  
  // JWT过期会话通过reconnectSession重新排队
  for (const sessionId of authFailedSessions) {
    await api.reconnectSession(environmentId, sessionId)
  }
}
```

CCR v2会话使用`reconnectSession`触发服务器重新分发，v1会话直接通过`handle.updateAccessToken(oauthToken)`更新token：

Sources: [bridgeMain.ts](src/bridge/bridgeMain.ts#L200-L280)

## Bridge API客户端

`BridgeApiClient`封装所有与后端API的交互，实现OAuth认证重试和环境管理。

### 环境注册与重连

环境注册发送机器名、目录、分支等元数据：

```typescript
async registerBridgeEnvironment(
  config: BridgeConfig,
): Promise<{ environment_id: string; environment_secret: string }> {
  const response = await axios.post(`${deps.baseUrl}/v1/environments/bridge`, {
    machine_name: config.machineName,
    directory: config.dir,
    branch: config.branch,
    git_repo_url: config.gitRepoUrl,
    max_sessions: config.maxSessions,
    metadata: { worker_type: config.workerType },
    ...(config.reuseEnvironmentId && {
      environment_id: config.reuseEnvironmentId,
    }),
  })
}
```

`reuseEnvironmentId`字段支持会话恢复场景，允许重新连接到已有环境而非创建新环境。

Sources: [bridgeApi.ts](src/bridge/bridgeApi.ts#L68-L115)

### OAuth重试机制

API客户端在401响应时触发token刷新并重试请求：

```typescript
async function withOAuthRetry<T>(
  fn: (accessToken: string) => Promise<{ status: number; data: T }>,
  context: string,
): Promise<{ status: number; data: T }> {
  const accessToken = resolveAuth()
  const response = await fn(accessToken)
  
  if (response.status !== 401) return response
  
  if (!deps.onAuth401) return response
  
  // 尝试token刷新
  const refreshed = await deps.onAuth401(accessToken)
  if (refreshed) {
    const newToken = resolveAuth()
    const retryResponse = await fn(newToken)
    if (retryResponse.status !== 401) return retryResponse
  }
  
  return response
}
```

`onAuth401`回调注入点由调用方提供，避免bridgeApi模块直接依赖config.ts的循环导入。

Sources: [bridgeApi.ts](src/bridge/bridgeApi.ts#L38-L72)

### 工作密钥解码

`decodeWorkSecret`函数解析服务器返回的base64url编码密钥：

```typescript
export function decodeWorkSecret(secret: string): WorkSecret {
  const json = Buffer.from(secret, 'base64url').toString('utf-8')
  const parsed: unknown = jsonParse(json)
  
  if (!parsed || typeof parsed !== 'object' || parsed.version !== 1) {
    throw new Error(`Unsupported work secret version`)
  }
  
  if (typeof obj.session_ingress_token !== 'string') {
    throw new Error('Invalid work secret: missing session_ingress_token')
  }
  
  return parsed as WorkSecret
}
```

`WorkSecret`结构包含：

| 字段 | 类型 | 作用 |
|------|------|------|
| `session_ingress_token` | string | JWT认证token |
| `api_base_url` | string | API服务地址 |
| `sources` | array | Git仓库源 |
| `auth` | array | 认证token列表 |
| `use_code_sessions` | boolean | CCR v2模式标识 |

Sources: [workSecret.ts](src/bridge/workSecret.ts#L1-L30)

## OAuth客户端集成

OAuth客户端处理完整的认证流程，包括code exchange、token刷新和profile获取。

### 授权URL构建

`buildAuthUrl`函数构造OAuth授权请求URL：

```typescript
export function buildAuthUrl({
  codeChallenge,
  state,
  port,
  isManual,
  loginWithClaudeAi,
  inferenceOnly,
  orgUUID,
  loginHint,
  loginMethod,
}): string {
  const authUrl = new URL(authUrlBase)
  authUrl.searchParams.append('code', 'true')
  authUrl.searchParams.append('client_id', getOauthConfig().CLIENT_ID)
  authUrl.searchParams.append('response_type', 'code')
  authUrl.searchParams.append('redirect_uri', redirectUri)
  authUrl.searchParams.append('scope', scopesToUse.join(' '))
  authUrl.searchParams.append('code_challenge', codeChallenge)
  authUrl.searchParams.append('code_challenge_method', 'S256')
  
  if (orgUUID) {
    authUrl.searchParams.append('orgUUID', orgUUID)
  }
  if (loginHint) {
    authUrl.searchParams.append('login_hint', loginHint)
  }
  if (loginMethod) {
    authUrl.searchParams.append('login_method', loginMethod)
  }
  
  return authUrl.toString()
}
```

PKCE参数（`code_challenge`和`code_verifier`）防止授权码拦截攻击。`login_hint`预填充用户邮箱，`login_method`指定认证方式（SSO、magic_link、Google等）。

Sources: [client.ts](src/services/oauth/client.ts#L28-L85)

### Token交换流程

`exchangeCodeForTokens`完成授权码到token的交换：

```typescript
export async function exchangeCodeForTokens(
  authorizationCode: string,
  state: string,
  codeVerifier: string,
  port: number,
  useManualRedirect: boolean = false,
  expiresIn?: number,
): Promise<OAuthTokenExchangeResponse> {
  const requestBody: Record<string, string | number> = {
    grant_type: 'authorization_code',
    code: authorizationCode,
    redirect_uri: redirectUri,
    client_id: getOauthConfig().CLIENT_ID,
    code_verifier: codeVerifier,
    state,
  }
  
  if (expiresIn !== undefined) {
    requestBody.expires_in = expiresIn
  }
  
  const response = await axios.post(getOauthConfig().TOKEN_URL, requestBody)
  return response.data
}
```

Sources: [client.ts](src/services/oauth/client.ts#L87-L125)

## 架构演进建议

基于当前实现的分析，以下是架构优化方向：

| 当前痛点 | 改进方向 | 技术方案 |
|---------|---------|---------|
| Token刷新失败的永久中断 | 自愈式重连 | 增加服务器主动推送新token机制 |
| 多Map结构的状态散布 | 统一状态管理 | 引入SessionStateManager类 |
| WebSocket重连的固定退避 | 智能退避策略 | 根据错误类型动态调整退避参数 |
| 权限请求的单点处理 | 分布式权限 | 支持批量权限请求和预设策略 |

建议阅读下一章节[特性开关与代码裁剪](21-te-xing-kai-guan-yu-dai-ma-cai-jian)了解如何通过Feature Gate控制这些新特性的渐进式部署。