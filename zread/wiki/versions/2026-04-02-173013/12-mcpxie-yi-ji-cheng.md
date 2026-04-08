**MCP协议集成**是Claude Code与外部工具服务通信的核心桥梁，实现了双向的服务调用能力——既可作为MCP客户端连接外部MCP服务器，也可作为MCP服务器向其他应用暴露工具能力。该架构基于**Model Context Protocol SDK**构建，支持多种传输协议、配置作用域和认证机制，为工具生态提供了标准化的扩展接口。

## 架构概览

MCP集成采用**分层架构设计**，从底层的传输协议到顶层的UI组件，形成了完整的服务栈。核心架构包含配置管理、连接生命周期、工具注册、认证流程四个关键子系统，通过React Context与AppState实现状态同步，确保多服务器并发连接的稳定性。

```mermaid
graph TB
    subgraph "应用层"
        UI[MCP设置界面<br/>MCPSettings.tsx]
        Tools[工具系统<br/>MCPTool.ts]
        Commands[命令系统<br/>MCP Commands]
    end
    
    subgraph "服务层"
        CM[连接管理器<br/>MCPConnectionManager]
        Auth[认证服务<br/>auth.ts]
        Config[配置服务<br/>config.ts]
    end
    
    subgraph "客户端层"
        Client[MCP客户端<br/>client.ts]
        Transport[传输层<br/>Stdio/SSE/HTTP/WS]
    end
    
    subgraph "SDK层"
        SDK[@modelcontextprotocol/sdk]
    end
    
    subgraph "外部服务"
        External[外部MCP服务器]
        ClaudeAI[Claude.ai代理]
        Enterprise[企业配置源]
    end
    
    UI --> CM
    Tools --> Client
    Commands --> Client
    CM --> Client
    Client --> Transport
    Transport --> SDK
    SDK --> External
    Client --> Auth
    Config --> CM
    Auth --> ClaudeAI
    Config --> Enterprise
```

## 配置系统

配置系统采用**多作用域层级管理**，支持从本地项目到企业级的配置继承链。每个作用域对应不同的配置来源和优先级，确保配置的灵活性与安全性。

### 配置作用域与来源

配置作用域定义了MCP服务器配置的加载优先级和管理方式。`local`作用域指向项目根目录的`.mcp.json`文件，适合团队共享配置；`user`作用域存储于用户全局配置目录，为个人开发环境提供默认服务器；`project`作用域继承自项目配置系统，支持项目级别的覆盖；`dynamic`作用域由运行时动态注入，适用于临时连接；`enterprise`作用域从企业管理的`managed-mcp.json`加载，实现组织级别的统一管控；`claudeai`作用域专用于Claude.ai代理服务器的配置同步；`managed`作用域由平台托管配置，用于受控环境。

Sources: [types.ts](src/services/mcp/types.ts#L10-L34), [config.ts](src/services/mcp/config.ts#L1-L150)

### 服务器配置类型

MCP支持**六种传输协议配置**，覆盖从本地进程到云端服务的各种场景。配置通过Zod Schema进行严格验证，确保类型安全与参数完整性。

| 配置类型 | 传输协议 | 典型场景 | 关键参数 |
|---------|---------|---------|---------|
| **Stdio** | `stdio` | 本地CLI工具集成 | `command`, `args`, `env` |
| **SSE** | `sse` | 服务器推送事件流 | `url`, `headers`, `oauth` |
| **SSE-IDE** | `sse-ide` | IDE扩展内部通信 | `url`, `ideName` |
| **HTTP** | `http` | 标准HTTP服务 | `url`, `headers`, `oauth` |
| **WebSocket** | `ws` | 双向持久连接 | `url`, `headers` |
| **SDK** | `sdk` | 嵌入式SDK集成 | `name` |
| **ClaudeAI Proxy** | `claudeai-proxy` | Claude.ai云代理 | `url`, `id` |

Stdio配置通过`command`指定可执行文件路径，`args`传递命令行参数，`env`定义环境变量注入；HTTP/SSE配置通过`url`指定服务端点，`headers`添加认证头，`oauth`配置OAuth 2.0流程；WebSocket配置提供持久化双向通信通道，适合实时交互场景。

Sources: [types.ts](src/services/mcp/types.ts#L36-L134)

### 配置文件管理

项目级配置通过`.mcp.json`文件管理，采用**原子写入机制**确保配置一致性。写入流程先创建临时文件，刷新到磁盘后再重命名，避免并发写入导致的配置损坏。配置文件读写过程中会保留原有文件权限，确保在多用户环境下的访问控制一致性。

```typescript
// 配置写入原子操作流程
async function writeMcpjsonFile(config: McpJsonConfig): Promise<void> {
  const mcpJsonPath = join(getCwd(), '.mcp.json')
  const tempPath = `${mcpJsonPath}.tmp.${process.pid}.${Date.now()}`
  
  // 读取现有权限
  const existingMode = await stat(mcpJsonPath).mode
  
  // 写入临时文件并刷新
  const handle = await open(tempPath, 'w', existingMode ?? 0o644)
  await handle.writeFile(jsonStringify(config, null, 2))
  await handle.datasync()
  
  // 原子重命名
  await rename(tempPath, mcpJsonPath)
}
```

Sources: [config.ts](src/services/mcp/config.ts#L78-L127)

## 连接管理架构

连接管理系统通过**React Context + 自定义Hook**模式实现，提供服务器生命周期管理、工具动态注册、错误恢复等核心能力。管理器采用指数退避重连策略，确保网络波动下的连接稳定性。

### MCPConnectionManager核心实现

`MCPConnectionManager`组件通过React Context向组件树注入`reconnectMcpServer`和`toggleMcpServer`方法，实现服务器连接的集中管控。该组件包装了`useManageMCPConnections` Hook，处理动态配置更新与服务器状态同步。

```typescript
interface MCPConnectionContextValue {
  reconnectMcpServer: (serverName: string) => Promise<{
    client: MCPServerConnection;
    tools: Tool[];
    commands: Command[];
    resources?: ServerResource[];
  }>;
  toggleMcpServer: (serverName: string) => Promise<void>;
}
```

连接管理器接收`dynamicMcpConfig`和`isStrictMcpConfig`两个关键参数：前者注入运行时动态配置（如远程注入的服务器），后者控制是否启用严格配置模式（仅允许显式配置的服务器连接）。这种设计支持企业环境下的配置管控策略。

Sources: [MCPConnectionManager.tsx](src/services/mcp/MCPConnectionManager.tsx#L1-L73)

### 连接生命周期与重连机制

`useManageMCPConnections` Hook实现了**指数退避重连策略**，最大重连次数为5次，初始退避时间1秒，最大退避时间30秒。每次重连失败后，退避时间翻倍并添加随机抖动，避免多个客户端同时重连导致的服务器压力峰值。

```typescript
const MAX_RECONNECT_ATTEMPTS = 5
const INITIAL_BACKOFF_MS = 1000
const MAX_BACKOFF_MS = 30000

// 指数退避计算
const backoffMs = Math.min(
  INITIAL_BACKOFF_MS * Math.pow(2, attempt),
  MAX_BACKOFF_MS
) + Math.random() * 1000 // 添加随机抖动
```

连接生命周期包含四个关键阶段：**初始化阶段**通过`fetchToolsForClient`、`fetchCommandsForClient`、`fetchResourcesForClient`获取服务器能力；**就绪阶段**将工具、命令、资源注册到AppState，触发UI更新；**错误处理阶段**捕获连接异常，展示错误信息到状态面板；**清理阶段**在服务器禁用或应用退出时，调用`cleanup`函数释放资源，注销工具与命令。

Sources: [useManageMCPConnections.ts](src/services/mcp/useManageMCPConnections.ts#L16-L99)

### 工具、命令、资源的动态注册

客户端连接成功后，系统通过**三个并行异步调用**获取服务器能力，并将结果合并到全局状态：

```typescript
const [tools, commands, resources] = await Promise.all([
  fetchToolsForClient(client, serverName),
  fetchCommandsForClient(client, serverName),
  fetchResourcesForClient(client, serverName),
])
```

工具注册采用**命名空间前缀模式**，格式为`mcp__<server>__<tool>`，通过`normalizeNameForMCP`函数将服务器名称标准化为符合API规范的格式（仅保留字母、数字、下划线和连字符）。命令注册支持两种命名模式：MCP提示使用`mcp__<server>__<prompt>`格式，MCP技能使用`<server>:<skill>`格式。

Sources: [utils.ts](src/services/mcp/utils.ts#L24-L99), [normalization.ts](src/services/mcp/normalization.ts#L1-L24)

## 客户端实现详解

MCP客户端基于**@modelcontextprotocol/sdk**构建，封装了传输层初始化、工具调用、资源访问、通知处理等核心逻辑。客户端实现支持多种传输协议的透明切换，通过统一的接口层屏蔽底层差异。

### 传输层初始化策略

客户端根据配置类型自动选择传输实现：**Stdio传输**通过`StdioClientTransport`启动子进程，捕获标准输入输出流；**SSE传输**通过`SSEClientTransport`建立服务器推送事件连接，支持OAuth认证；**HTTP传输**通过`StreamableHTTPClientTransport`支持流式响应；**WebSocket传输**通过自定义`WebSocketTransport`实现双向通信，支持TLS客户端证书。

```typescript
// 传输层选择逻辑
const transport = config.type === 'stdio'
  ? new StdioClientTransport({
      command: config.command,
      args: config.args,
      env: { ...subprocessEnv(), ...config.env }
    })
  : config.type === 'sse'
  ? new SSEClientTransport(new URL(config.url), sseOptions)
  : config.type === 'http'
  ? new StreamableHTTPClientTransport(new URL(config.url), httpOptions)
  : new WebSocketTransport(new URL(config.url), wsOptions)
```

传输层初始化完成后，客户端调用`client.connect(transport)`建立连接，并立即发起能力协商请求（`capabilities negotiation`），获取服务器支持的工具列表、资源列表和提示列表。

Sources: [client.ts](src/services/mcp/client.ts#L1-L100)

### 工具调用流程

工具调用遵循**请求-响应模式**，客户端通过`CallToolRequestSchema`发送调用请求，服务器返回`CallToolResult`结果。调用流程包含输入验证、权限检查、结果截断三个关键环节：

```mermaid
sequenceDiagram
    participant User as 用户/LLM
    participant Tool as MCPTool
    participant Client as MCP客户端
    participant Server as MCP服务器
    
    User->>Tool: 触发工具调用
    Tool->>Tool: 验证输入Schema
    Tool->>Client: 发送CallToolRequest
    Client->>Server: JSON-RPC请求
    Server->>Server: 执行工具逻辑
    Server->>Client: 返回CallToolResult
    Client->>Client: 内容大小估算
    alt 内容超限
        Client->>Client: 截断处理
    end
    Client->>Tool: 返回结果
    Tool->>Tool: 格式化输出
    Tool->>User: 展示结果
```

工具结果大小通过`getContentSizeEstimate`函数估算，超过`maxResultSizeChars`（默认100,000字符）时触发截断逻辑。截断策略优先保留文本内容的完整性，对二进制内容进行Base64编码后存储到临时文件，返回持久化路径。

Sources: [MCPTool.ts](src/tools/MCPTool/MCPTool.ts#L1-L78)

### OAuth 2.0认证流程

HTTP和SSE服务器支持**OAuth 2.0授权码流程**，通过`ClaudeAuthProvider`类实现Token管理。认证流程包含四个核心阶段：

**1. 服务器发现**：通过`discoverOAuthServerInfo`或`discoverAuthorizationServerMetadata`获取OAuth端点元数据，包括授权端点、令牌端点、注册端点等。

**2. 客户端注册**：若服务器支持动态客户端注册，通过`registerOAuthClient`获取`clientId`和`clientSecret`；否则使用预配置的客户端凭证。

**3. 授权码获取**：启动本地回调服务器监听端口，打开浏览器访问授权端点，用户授权后重定向回本地回调URL，提取授权码。

**4. 令牌交换**：使用授权码交换访问令牌，将Token持久化到安全存储。令牌过期后通过刷新令牌自动续期，刷新失败时触发重新授权流程。

```typescript
// OAuth令牌刷新逻辑
async function refreshTokens(
  serverName: string,
  config: McpSSEServerConfig | McpHTTPServerConfig
): Promise<OAuthTokens> {
  const authProvider = new ClaudeAuthProvider(serverName, config)
  const tokens = await authProvider.tokens()
  
  if (!tokens?.refresh_token) {
    throw new Error('No refresh token available')
  }
  
  const newTokens = await refreshAuthorization(
    authProvider.clientInfo,
    tokens.refresh_token
  )
  
  await authProvider.saveTokens(newTokens)
  return newTokens
}
```

认证系统实现了**跨应用访问(XAA)**扩展，允许通过Claude.ai身份提供者进行统一认证，适用于企业级SSO场景。

Sources: [auth.ts](src/services/mcp/auth.ts#L1-L100)

## 服务端能力暴露

Claude Code不仅可作为MCP客户端，还可作为**MCP服务器**向其他应用暴露工具能力。服务端实现位于`entrypoints/mcp.ts`，通过`StdioServerTransport`接收标准输入的JSON-RPC请求，返回工具调用结果。

### 服务器初始化与能力声明

服务器实例通过`@modelcontextprotocol/sdk/server`创建，声明支持`tools`能力：

```typescript
const server = new Server(
  { name: 'claude/tengu', version: MACRO.VERSION },
  { capabilities: { tools: {} } }
)
```

服务器注册两个核心请求处理器：**ListToolsRequestSchema**处理器返回所有可用工具的定义，包括工具名称、描述、输入Schema和输出Schema；**CallToolRequestSchema**处理器执行具体的工具调用逻辑。

Sources: [mcp.ts](src/entrypoints/mcp.ts#L1-L100)

### 工具暴露机制

工具暴露流程从全局工具注册表获取工具列表，过滤出适合MCP暴露的工具（排除MCP工具本身，避免循环调用），将Zod Schema转换为JSON Schema格式，返回给客户端：

```typescript
server.setRequestHandler(ListToolsRequestSchema, async () => {
  const tools = getTools(getEmptyToolPermissionContext())
  return {
    tools: await Promise.all(
      tools.map(async tool => ({
        name: tool.name,
        description: await tool.prompt(toolPermissionContext),
        inputSchema: zodToJsonSchema(tool.inputSchema),
        outputSchema: zodToJsonSchema(tool.outputSchema)
      }))
    )
  }
})
```

工具调用处理器接收工具名称和参数，从工具注册表查找对应工具，构建`ToolUseContext`上下文对象，执行`tool.call`方法，将结果封装为`CallToolResult`返回。调用上下文包含中止控制器、命令列表、工具列表、消息历史等关键对象，确保工具在独立环境中正确执行。

Sources: [mcp.ts](src/entrypoints/mcp.ts#L56-L197)

## UI组件集成

MCP集成通过**React组件库**提供完整的用户界面，涵盖服务器管理、工具浏览、认证授权等场景。组件采用**单向数据流**设计，通过AppState和Context获取连接状态，用户操作通过回调函数反馈到服务层。

### MCPSettings主界面

`MCPSettings`组件是MCP配置的**主入口界面**，根据连接状态动态展示服务器列表、工具详情、认证状态等信息。组件初始化时从AppState获取`mcp.clients`列表，过滤出已连接或失败的服务器，异步加载每个服务器的认证状态，构建`ServerInfo`数组用于渲染。

界面状态机包含三种视图模式：**列表视图**展示所有服务器及其健康状态；**详情视图**展示单个服务器的工具列表、命令列表、资源列表；**编辑视图**用于添加或修改服务器配置。

Sources: [MCPSettings.tsx](src/components/mcp/MCPSettings.tsx#L1-L150)

### 服务器菜单组件

针对不同传输类型，系统提供了**三个专用菜单组件**：`MCPStdioServerMenu`处理本地命令行工具配置，提供命令路径选择、参数配置、环境变量编辑；`MCPRemoteServerMenu`处理HTTP/SSE/WebSocket服务器配置，提供URL输入、Header配置、OAuth流程触发；`MCPAgentServerMenu`处理智能体服务器配置，展示智能体定义中的MCP服务器列表。

每个菜单组件实现了**配置验证逻辑**，在提交前检查必填字段格式、URL有效性、命令路径存在性等，避免无效配置导致的连接失败。

Sources: [MCPStdioServerMenu.tsx](src/components/mcp/MCPStdioServerMenu.tsx#L1-L1), [MCPRemoteServerMenu.tsx](src/components/mcp/MCPRemoteServerMenu.tsx#L1-L1)

### 工具列表与详情视图

`MCPToolListView`组件展示服务器提供的工具列表，每个工具项显示工具名称、描述摘要、输入Schema预览。点击工具项后，`MCPToolDetailView`组件展示完整的工具定义，包括参数Schema、输出Schema、示例调用等信息。

工具列表支持**搜索过滤**和**分类折叠**，用户可通过关键词快速定位工具。列表项状态反映工具的健康状况：绿色勾号表示工具可用，黄色警告表示权限受限，红色叉号表示工具不可用。

Sources: [MCPToolListView.tsx](src/components/mcp/MCPToolListView.tsx#L1-L1), [MCPToolDetailView.tsx](src/components/mcp/MCPToolDetailView.tsx#L1-L1)

## 高级特性

### Elicitation交互机制

MCP协议支持**服务端主动请求用户输入**的能力，称为Elicitation。当MCP服务器需要用户提供额外信息时（如API密钥、配置参数），通过`ElicitRequestSchema`发送请求，客户端弹出对话框收集用户输入，通过`ElicitResult`返回给服务器。

Elicitation处理器通过`registerElicitationHandler`注册到客户端，根据请求类型展示不同UI组件。当前支持的请求类型包括：文本输入、密码输入、确认对话框、选择列表等。

Sources: [elicitationHandler.ts](src/services/mcp/elicitationHandler.ts#L1-L1)

### 通道权限与通知系统

MCP集成了**通道权限控制**，允许用户为每个服务器配置访问权限级别（允许、拒绝、每次询问）。权限状态通过`ChannelPermissionNotificationSchema`通知到服务器，服务器据此调整功能可用性。

权限回调通过`createChannelPermissionCallbacks`创建，提供了权限检查、权限更新、权限持久化等方法的封装。当用户更改权限设置时，系统发送`CHANNEL_PERMISSION_METHOD`通知到服务器，触发服务器重新评估功能列表。

Sources: [channelPermissions.ts](src/services/mcp/channelPermissions.ts#L1-L1), [channelNotification.ts](src/services/mcp/channelNotification.ts#L1-L1)

### 技能与提示动态发现

MCP服务器除工具外，还可提供**技能**和**提示**两种能力。技能是预定义的提示模板，用户可通过斜杠命令快速调用；提示是结构化的对话模板，包含参数化输入和预设上下文。

技能发现通过`fetchMcpSkillsForClient`函数实现，解析服务器的`prompts/list`响应，提取`loadedFrom: 'mcp'`标记的提示转换为技能。技能命名采用`<server>:<skill>`格式，与插件技能命名空间保持一致。

Sources: [mcpSkillBuilders.ts](src/skills/mcpSkillBuilders.ts#L1-L1)

### Claude.ai代理集成

Claude.ai代理服务器是**特殊的MCP服务器类型**，通过`claudeai-proxy`配置连接。代理服务器允许Claude Code访问Claude.ai平台托管的工具生态，无需本地配置服务器。

代理服务器配置包含`url`（代理端点）和`id`（服务器标识），通过Claude.ai的OAuth流程完成认证。代理服务器支持**去重合并**，避免用户在本地配置了相同服务器时的重复显示。

Sources: [claudeai.ts](src/services/mcp/claudeai.ts#L1-L1), [types.ts](src/services/mcp/types.ts#L120-L134)

## 最佳实践与故障排除

### 配置管理建议

**1. 作用域选择策略**：团队共享服务器应配置在项目级`.mcp.json`文件中，个人开发环境服务器配置在用户级配置中，企业级管控服务器配置在`managed-mcp.json`中。作用域优先级从高到低为：`local > user > project > enterprise`。

**2. 环境变量注入**：Stdio服务器通过`env`字段注入环境变量，支持变量展开语法`${VAR_NAME}`。敏感信息（如API密钥）应通过环境变量传递，避免硬编码在配置文件中。

**3. OAuth配置优化**：HTTP/SSE服务器推荐配置OAuth认证，避免手动管理Token。配置时需确保`callbackPort`可用，防火墙允许本地回环连接。生产环境应使用`authServerMetadataUrl`指定OAuth元数据端点，避免硬编码授权端点。

### 连接问题诊断

**连接超时**：检查服务器URL可达性，验证网络代理配置，确认防火墙规则允许出站连接。SSE和HTTP传输支持代理配置，通过`headersHelper`字段指定代理脚本路径。

**认证失败**：检查OAuth Token是否过期，尝试删除本地Token缓存重新授权。Token存储位置在`~/.config/claude-code/oauth/<server-hash>/tokens.json`，删除该目录后重新连接触发完整OAuth流程。

**工具不显示**：验证服务器是否声明`tools`能力，检查工具Schema是否符合JSON Schema规范。工具名称需符合`^[a-zA-Z0-9_-]{1,64}$`正则表达式，超长或非法字符会被自动截断或替换。

### 性能优化建议

**资源列表缓存**：MCP客户端自动缓存资源列表，避免频繁调用`resources/list`接口。当服务器发送`resources/list_changed`通知时，客户端自动刷新缓存。

**并发连接限制**：建议同时连接的MCP服务器数量不超过10个，避免过多的子进程或HTTP连接占用系统资源。连接失败的服务器会自动退避重连，不影响其他服务器的正常工作。

**工具结果截断**：大型工具结果会自动截断到100KB，避免内存溢出。如需处理大型输出，考虑将结果写入临时文件，返回文件路径而非完整内容。

## 扩展阅读

MCP协议集成涉及多个子系统的协作，以下页面提供相关子系统的详细解析：

- **[工具定义与注册机制](6-gong-ju-ding-yi-yu-zhu-ce-ji-zhi)**：了解MCP工具如何注册到全局工具系统
- **[权限控制模型](7-quan-xian-kong-zhi-mo-xing)**：深入MCP服务器的权限检查流程
- **[AppState架构设计](17-appstatejia-gou-she-ji)**：查看MCP连接状态在AppState中的存储结构
- **[React Hooks体系](18-reacthooksti-xi)**：学习`useManageMCPConnections`等Hook的实现模式