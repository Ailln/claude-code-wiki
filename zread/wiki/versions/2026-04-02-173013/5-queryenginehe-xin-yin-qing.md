QueryEngine是Claude Code的主查询引擎，负责管理整个对话生命周期、状态流转和消息处理。它采用**生成器架构**实现流式响应，通过状态机模式协调API调用、工具执行和上下文压缩等多个子系统，是整个系统运行的核心调度器。

## 架构概览

QueryEngine采用分层架构设计，将复杂的查询逻辑封装在三个核心层次中：

| 层级 | 核心模块 | 主要职责 |
|------|---------|---------|
| **引擎层** | QueryEngine.ts | 会话管理、消息状态持久化、SDK接口封装 |
| **查询循环层** | query.ts | 状态机驱动的主循环、消息流处理、工具编排 |
| **支撑层** | query/config、deps、stopHooks、tokenBudget | 配置快照、依赖注入、停止钩子、令牌预算 |

Sources: [QueryEngine.ts](src/QueryEngine.ts#L1-L200), [query.ts](src/query.ts#L100-L200)

### 核心架构流程图

```mermaid
graph TD
    A[用户输入] --> B[QueryEngine.submitMessage]
    B --> C[processUserInput<br/>处理用户输入]
    C --> D{是否需要API调用?}
    D -->|否<br/>本地命令| E[返回命令结果]
    D -->|是| F[query主循环]
    
    F --> G[构建查询配置<br/>buildQueryConfig]
    G --> H[令牌预算检查<br/>checkTokenBudget]
    H --> I[微压缩处理<br/>microcompact]
    I --> J[自动压缩决策<br/>autoCompactIfNeeded]
    
    J --> K[流式API调用<br/>queryModelWithStreaming]
    K --> L{响应类型判断}
    L -->|工具调用| M[工具执行编排]
    L -->|文本响应| N[生成最终结果]
    
    M --> O[StreamingToolExecutor<br/>并发工具执行]
    O --> P[工具结果收集]
    P --> Q[停止钩子处理<br/>handleStopHooks]
    
    Q --> R{继续条件判断}
    R -->|继续下一轮| F
    R -->|终止| S[返回Terminal状态]
    
    S --> T[记录会话状态<br/>recordTranscript]
    T --> U[清理资源<br/>flushSessionStorage]
```

Sources: [QueryEngine.ts](src/QueryEngine.ts#L200-L450), [query.ts](src/query.ts#L200-L500)

## QueryEngine类设计

### 类职责与生命周期

QueryEngine类封装了完整的对话会话生命周期，一个QueryEngine实例对应一个对话会话。每次`submitMessage`调用启动一个新轮次(turn)，会话状态(messages、usage、permission denials等)在轮次间持久化保持。

**核心职责包括**：
- **会话状态管理**：维护消息队列、文件缓存、权限拒绝记录等跨轮次状态
- **用户输入处理**：解析提示词、处理斜杠命令、注入系统上下文
- **查询循环调度**：调用底层query()函数执行主循环
- **SDK兼容层**：将内部消息流转换为SDK标准格式(SDKMessage)

Sources: [QueryEngine.ts](src/QueryEngine.ts#L200-L300)

### 关键数据结构

| 属性名 | 类型 | 作用域 | 说明 |
|-------|------|--------|------|
| `mutableMessages` | Message[] | 会话级 | 跨轮次累积的消息队列，用于上下文传递 |
| `totalUsage` | NonNullableUsage | 会话级 | 累积的API使用统计(令牌数、成本等) |
| `permissionDenials` | SDKPermissionDenial[] | 会话级 | 权限拒绝记录，用于SDK报告 |
| `readFileState` | FileStateCache | 会话级 | 文件读取缓存，避免重复读取相同文件 |
| `abortController` | AbortController | 会话级 | 中断控制器，支持查询取消和超时处理 |

Sources: [QueryEngine.ts](src/QueryEngine.ts#L300-L450)

### submitMessage方法流程

```mermaid
sequenceDiagram
    participant User as SDK调用者
    participant QE as QueryEngine
    participant PUI as processUserInput
    participant Query as query()
    participant API as Claude API
    
    User->>QE: submitMessage(prompt)
    QE->>QE: 初始化会话状态<br/>clear discoveredSkills
    QE->>PUI: 处理用户输入<br/>解析命令/附件
    PUI-->>QE: 返回处理后的消息<br/>和是否需要API调用
    
    alt 本地命令执行
        QE-->>User: yield命令输出结果
        QE->>QE: recordTranscript记录
    else 需要API调用
        QE->>QE: fetchSystemPromptParts<br/>构建系统提示词
        QE->>QE: 加载skills/plugins<br/>cache-only模式
        
        loop 查询主循环
            QE->>Query: query(params)
            Query->>Query: buildQueryConfig<br/>快照配置
            Query->>Query: checkTokenBudget<br/>令牌预算检查
            Query->>API: queryModelWithStreaming<br/>流式调用
            
            API-->>Query: 流式响应块
            Query-->>QE: yield StreamEvent
            
            alt 工具调用响应
                Query->>Query: StreamingToolExecutor<br/>并发执行工具
                Query-->>QE: yield工具结果
            end
            
            Query->>Query: handleStopHooks<br/>处理停止钩子
        end
        
        Query-->>QE: return Terminal状态
        QE-->>User: yield SDKResult
    end
```

Sources: [QueryEngine.ts](src/QueryEngine.ts#L450-L700), [query.ts](src/query.ts#L500-L700)

## Query主循环实现

### 状态机模式

query函数采用**状态机模式**驱动主循环，通过`State`结构体管理跨迭代的状态：

```typescript
type State = {
  messages: Message[]              // 当前消息队列
  toolUseContext: ToolUseContext   // 工具执行上下文
  autoCompactTracking: AutoCompactTrackingState | undefined  // 压缩追踪状态
  maxOutputTokensRecoveryCount: number  // 输出令牌恢复计数
  hasAttemptedReactiveCompact: boolean  // 是否尝试过反应式压缩
  maxOutputTokensOverride: number | undefined  // 输出令牌覆盖值
  pendingToolUseSummary: Promise<ToolUseSummaryMessage | null> | undefined  // 待处理工具摘要
  stopHookActive: boolean | undefined  // 停止钩子是否激活
  turnCount: number  // 当前轮次计数
  transition: Continue | undefined  // 上一轮次的继续原因
}
```

每次循环迭代开始时，从`state`解构出所需字段；继续循环时，通过`state = {...}`批量更新多个状态变量，避免散落在多处的单独赋值。

Sources: [query.ts](src/query.ts#L200-L250)

### 终止条件与继续条件

主循环通过返回**Terminal状态**终止，或通过更新**Continue transition**继续下一轮迭代：

| 返回reason | 触发条件 | 说明 |
|-----------|---------|------|
| `blocking_limit` | 令牌数超过阻塞阈值 | 上下文过大，需手动压缩 |
| `prompt_too_long` | API返回413错误 | 即使压缩也无法恢复，终止会话 |
| `image_error` | 图片处理失败 | 图片过大或格式错误 |
| `model_error` | 模型调用错误 | API错误无法恢复 |
| `completed` | 正常完成 | 无工具调用，流式响应正常结束 |
| `stop_hook_prevented` | 停止钩子阻止继续 | 外部钩子决定终止会话 |
| `max_turns` | 达到最大轮次限制 | 配置的maxTurns参数限制 |

Sources: [query.ts](src/query.ts#L1600-L1711)

### 消息处理流水线

每轮迭代执行完整的消息处理流水线：

```mermaid
graph LR
    A[getMessagesAfterCompactBoundary] --> B[applyToolResultBudget]
    B --> C[snipCompactIfNeeded]
    C --> D[microcompactMessages]
    D --> E[applyCollapsesIfNeeded]
    E --> F[autoCompactIfNeeded]
    F --> G[prependUserContext]
    G --> H[queryModelWithStreaming]
    
    style C fill:#f9f,stroke:#333
    style D fill:#f9f,stroke:#333
    style F fill:#f9f,stroke:#333
```

**压缩策略优先级**：
1. **Snip压缩**(HISTORY_SNIP特性)：快速裁剪历史，释放令牌空间
2. **微压缩**：针对特定模式的轻量压缩
3. **上下文折叠**(CONTEXT_COLLAPSE特性)：保留摘要的结构化压缩
4. **自动压缩**：全量摘要压缩，作为最后防线

Sources: [query.ts](src/query.ts#L400-L450), [query.ts](src/query.ts#L300-L400)

## 配置与依赖注入

### 配置快照机制

`QueryConfig`在query入口处**一次性快照**运行时配置，确保循环迭代期间配置不变：

```typescript
export type QueryConfig = {
  sessionId: SessionId  // 会话ID
  gates: {
    streamingToolExecution: boolean  // 流式工具执行特性开关
    emitToolUseSummaries: boolean    // 工具摘要发射开关
    isAnt: boolean                   // Ant用户标识
    fastModeEnabled: boolean         // 快速模式开关
  }
}
```

**设计意图**：
- **特性开关分离**：`feature()`函数返回值是**tree-shaking边界**，必须内联在受保护代码块中，不能快照
- **运行时门控分离**：Statsig/环境变量门控可以快照，因为已有缓存或过期容忍机制
- **可测试性**：纯函数可以接受`(state, event, config)`作为参数，便于提取step()函数

Sources: [query/config.ts](src/query/config.ts#L1-L47)

### 依赖注入模式

`QueryDeps`接口定义了query函数的外部依赖，支持测试注入伪造实现：

| 依赖名 | 实际实现 | 测试用途 |
|-------|---------|---------|
| `callModel` | queryModelWithStreaming | 模拟API响应，避免真实调用 |
| `microcompact` | microcompactMessages | 测试压缩逻辑 |
| `autocompact` | autoCompactIfNeeded | 测试自动压缩触发 |
| `uuid` | randomUUID | 固定UUID便于断言 |

**优势**：
- 避免模块级`spyOn`的样板代码，直接注入伪造函数
- 类型自动同步：使用`typeof fn`保持签名一致
- 作用域可控：仅4个核心依赖，避免过度抽象

Sources: [query/deps.ts](src/query/deps.ts#L1-L41)

## 令牌预算管理

### 预算追踪器设计

`BudgetTracker`管理整个会话的令牌预算消耗：

```typescript
export type BudgetTracker = {
  continuationCount: number      // 继续次数计数
  lastDeltaTokens: number        // 上次检查的令牌增量
  lastGlobalTurnTokens: number   // 上次全局轮次令牌数
  startedAt: number              // 开始时间戳
}
```

**核心算法**：
- **完成阈值**：90%预算消耗时触发继续决策
- **收益递减检测**：连续3次增量小于500令牌时判定为收益递减
- **自动停止**：收益递减或有继续历史时发出完成事件

Sources: [query/tokenBudget.ts](src/query/tokenBudget.ts#L1-L94)

### 预算决策流程

```mermaid
graph TD
    A[checkTokenBudget] --> B{有agentId或无效预算?}
    B -->|是| C[返回Stop决策<br/>completionEvent=null]
    B -->|否| D[计算消耗百分比pct]
    
    D --> E{收益递减检测}
    E -->|连续3次增量<500<br/>且上次增量<500| F[标记diminishingReturns]
    E -->|否则| G{消耗<90%?}
    
    G -->|是 且 无收益递减| H[返回Continue决策<br/>添加nudgeMessage]
    G -->|否 或 收益递减| I{有继续历史?}
    
    I -->|有| J[返回Stop决策<br/>发出completionEvent]
    I -->|无| K[返回Stop决策<br/>completionEvent=null]
    
    H --> L[增加continuationCount<br/>更新lastDeltaTokens]
```

Sources: [query/tokenBudget.ts](src/query/tokenBudget.ts#L47-L94)

## 停止钩子处理

### 停止钩子生命周期

停止钩子在每轮结束时执行，用于清理、分析和触发后台任务：

| 钩子阶段 | 执行内容 | 触发条件 |
|---------|---------|---------|
| **模板分类** | classifyAndWriteState | CLAUDE_JOB_DIR存在且主线程查询 |
| **提示建议** | executePromptSuggestion | 非bare模式且启用特性 |
| **记忆提取** | executeExtractMemories | EXTRACT_MEMORIES特性且提取模式激活 |
| **自动做梦** | executeAutoDream | 非bare模式且无agentId |
| **权限钩子** | executeStopHooks | 根据permissionMode执行配置的钩子 |

Sources: [query/stopHooks.ts](src/query/stopHooks.ts#L1-L200)

### 阻塞错误处理流程

```mermaid
sequenceDiagram
    participant Query as query主循环
    participant Hooks as handleStopHooks
    participant Executor as executeStopHooks
    participant Tools as 钩子工具
    
    Query->>Hooks: handleStopHooks(messages, assistantMsgs)
    Hooks->>Hooks: 构建stopHookContext
    Hooks->>Hooks: saveCacheSafeParams<br/>保存查询参数
    
    loop 执行钩子链
        Hooks->>Executor: executeStopHooks(permissionMode)
        Executor->>Tools: 执行钩子工具
        Tools-->>Executor: 返回HookProgress
        Executor-->>Hooks: yield进度消息
    end
    
    alt 有阻塞错误
        Executor-->>Hooks: 返回blockingErrors
        Hooks-->>Query: yield错误消息<br/>返回preventContinuation=true
        Query->>Query: 终止循环
    else 正常完成
        Executor-->>Hooks: 返回空错误列表
        Hooks-->>Query: yield钩子摘要<br/>返回preventContinuation=false
    end
```

Sources: [query/stopHooks.ts](src/query/stopHooks.ts#L200-L474)

## 流式工具执行器

### 并发控制模型

`StreamingToolExecutor`实现**并发安全的工具执行**，根据工具的`isConcurrencySafe`属性控制并发：

| 执行场景 | 并发规则 | 说明 |
|---------|---------|------|
| 无工具执行 | 空 | 不启动任何工具 |
| 仅并发安全工具 | 全并发 | 所有工具立即并行执行 |
| 有非并发工具 | 独占执行 | 必须单独执行，阻塞其他工具 |
| 混合场景 | 分组执行 | 并发安全组并行，非并发工具顺序执行 |

**核心机制**：
- **工具追踪**：`TrackedTool`结构记录工具状态(queued/executing/completed/yielded)
- **兄弟中断**：Bash工具错误时中断兄弟进程，避免继续运行到完成
- **丢弃机制**：流式降级时丢弃待执行工具，避免错误结果污染

Sources: [services/tools/StreamingToolExecutor.ts](src/services/tools/StreamingToolExecutor.ts#L1-L150)

### 工具执行流程

```mermaid
graph TD
    A[addTool] --> B{工具定义存在?}
    B -->|否| C[创建错误结果<br/>status=completed]
    B -->|是| D[解析输入schema]
    
    D --> E[检测isConcurrencySafe]
    E --> F[创建TrackedTool<br/>status=queued]
    F --> G[processQueue]
    
    G --> H{canExecuteTool检查}
    H -->|并发条件满足| I[executeTool<br/>status=executing]
    H -->|不满足 且 非并发工具| J[停止排队]
    
    I --> K[runToolUse执行]
    K --> L[收集结果与进度]
    L --> M[status=completed]
    
    M --> N[getRemainingResults]
    N --> O[按原始顺序yield结果]
    
    style I fill:#9ff,stroke:#333
    style J fill:#ff9,stroke:#333
```

Sources: [services/tools/StreamingToolExecutor.ts](src/services/tools/StreamingToolExecutor.ts#L90-L150)

## 性能优化特性

### 特性开关集成

QueryEngine深度集成多个性能优化特性，通过`feature()`函数实现**死代码消除**：

| 特性名 | 作用 | 集成点 |
|-------|------|--------|
| `HISTORY_SNIP` | 快速历史裁剪 | 消息处理流水线、QueryEngine snipReplay |
| `CONTEXT_COLLAPSE` | 结构化上下文折叠 | 压缩策略链 |
| `REACTIVE_COMPACT` | 反应式压缩 | API 413错误恢复 |
| `TOKEN_BUDGET` | 令牌预算追踪 | BudgetTracker创建 |
| `BG_SESSIONS` | 后台会话摘要 | 任务摘要生成 |
| `TEMPLATES` | 模板作业分类 | 停止钩子中的分类器 |

**设计原则**：
- 特性开关字符串必须内联在`feature()`调用中，不能提取为变量
- 受保护的模块使用`require()`动态加载，避免静态依赖
- 测试环境中`feature()`返回false，确保特性代码被tree-shaking

Sources: [QueryEngine.ts](src/QueryEngine.ts#L1-L50), [query.ts](src/query.ts#L100-L150)

### 预取与缓存机制

**内存预取**：在query入口启动`startRelevantMemoryPrefetch`，在工具执行期间并行加载相关记忆，避免阻塞主流程

**技能预取**：`startSkillDiscoveryPrefetch`在轮次迭代期间发现相关技能，下一轮次通过`collectSkillDiscoveryPrefetch`收集结果

**文件缓存**：`readFileState`在会话级缓存文件内容，`cloneFileStateCache`在ask()调用时创建副本，避免状态污染

Sources: [query.ts](src/query.ts#L250-L300), [QueryEngine.ts](src/QueryEngine.ts#L1200-L1250)

## 总结与架构洞察

QueryEngine通过**状态机+生成器**的组合模式，实现了复杂查询逻辑的清晰表达：

1. **分层职责清晰**：QueryEngine管理会话状态，query管理循环状态，支撑模块提供配置和依赖
2. **并发控制精细化**：StreamingToolExecutor根据工具特性动态调度执行
3. **压缩策略多级化**：从轻量Snip到全量自动压缩，形成渐进式防御
4. **特性集成可裁剪**：通过feature()函数实现零成本的特性开关集成

这种架构使得系统既能处理复杂的交互场景，又能通过配置裁剪适应不同运行环境。