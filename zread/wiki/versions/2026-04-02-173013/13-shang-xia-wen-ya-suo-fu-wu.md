上下文压缩服务是 Claude Code 中用于管理长对话上下文的核心机制，通过智能摘要和token优化策略确保长会话能够在模型上下文窗口限制内持续运行，同时保留关键信息以保证工作连续性。

## 架构概览

上下文压缩服务采用分层架构设计，从底层的消息处理到上层的触发策略形成完整的压缩流水线。核心架构包含五个主要模块：**主压缩引擎**负责生成对话摘要，**自动压缩管理器**监控token使用并自动触发压缩，**微压缩器**执行轻量级优化，**会话记忆压缩**处理特殊记忆类型，以及**命令层**提供用户交互入口。

```mermaid
graph TB
    subgraph "触发层"
        A1[手动压缩命令] --> B1
        A2[自动压缩监控] --> B1
        A3[PTL响应压缩] --> B1
    end
    
    subgraph "压缩引擎层"
        B1[compactConversation] --> C1
        B2[sessionMemoryCompact] --> C1
        B3[microCompact] --> C1
    end
    
    subgraph "核心处理层"
        C1[消息分组器] --> D1
        D1[消息预处理] --> D2
        D2[图片/附件过滤] --> D3
        D3[Hook执行] --> D4
        D4[摘要生成] --> D5
        D5[后处理清理]
    end
    
    subgraph "辅助系统"
        E1[Token预算管理] --> B1
        E2[压缩提示生成] --> D4
        E3[上下文分析] --> A2
    end
```

## 核心压缩流程

主压缩函数 `compactConversation` 是整个服务的核心入口，它接收消息数组并生成压缩后的上下文摘要。该流程首先验证消息数量，然后执行一系列预处理操作：剥离图片和文档块以避免压缩请求本身触发长度限制，移除会在压缩后重新注入的附件类型（如技能发现和技能列表），最后通过forked agent机制调用模型生成摘要。

Sources: [compact.ts](src/services/compact/compact.ts#L387-L399)

压缩结果包含多个组件：边界标记用于在消息流中标识压缩点，摘要消息包含生成的对话总结，附件消息保留重要上下文，hook结果执行用户自定义的后压缩操作。这种设计确保压缩过程既减少token消耗，又保持工作状态的完整性。

Sources: [compact.ts](src/services/compact/compact.ts#L299-L310)

### 消息分组策略

消息分组采用**API轮次边界**策略，以每个独立的assistant响应作为分割点。这种分组方式确保压缩操作不会破坏tool_use和tool_result的配对关系，符合API协议约束。分组器跟踪最近看到的assistant消息ID，当检测到新ID时触发组边界，保证每组的API调用完整性。

Sources: [grouping.ts](src/services/compact/grouping.ts#L24-L56)

## 自动压缩机制

自动压缩管理器持续监控会话的token使用情况，当达到配置的阈值时自动触发压缩流程。系统维护多个阈值层级：**警告阈值**（距离上下文窗口边界20K tokens）触发用户提醒，**自动压缩阈值**（距离边界13K tokens）触发静默压缩，**错误阈值**和**阻塞阈值**防止超出模型限制。

Sources: [autoCompact.ts](src/services/compact/autoCompact.ts#L62-L66)

### 阈值计算策略

有效上下文窗口大小通过从模型上下文窗口中减去输出token预留量计算得出。系统保留最多20K tokens用于摘要输出，这个数值基于p99.99统计数据的17,387 tokens得出。环境变量`CLAUDE_CODE_AUTO_COMPACT_WINDOW`允许覆盖计算出的上下文窗口大小，用于测试和调试。

Sources: [autoCompact.ts](src/services/compact/autoCompact.ts#L28-L48)

自动压缩包含多层防护机制：连续失败计数器在连续三次失败后停止重试，避免无效API调用浪费资源；递归防护机制确保压缩agent自身不会触发压缩导致死锁；特定查询源（如session_memory和marble_origami）被排除在自动压缩之外，防止破坏特殊会话状态。

Sources: [autoCompact.ts](src/services/compact/autoCompact.ts#L169-L200)

## 微压缩优化

微压缩器提供轻量级的token优化策略，专注于清理不再需要的tool结果内容。它识别可压缩的工具类型（文件读取、Shell命令、搜索工具等），并在这些工具结果超过时间和token阈值时将其替换为占位符文本`[Old tool result content cleared]`。

Sources: [microCompact.ts](src/services/compact/microCompact.ts#L36-L50)

### 缓存微压缩

系统实现了缓存感知的微压缩机制，通过`cache_edits`块在API请求中直接修改缓存的tool结果内容。这种设计避免了重建整个消息历史，而是在缓存命中点插入编辑指令，显著减少token传输开销。缓存状态在多次API调用间持久化，通过pin机制绑定到特定的用户消息位置。

Sources: [microCompact.ts](src/services/compact/microCompact.ts#L52-L118)

## 压缩提示工程

压缩提示模板采用结构化格式指导模型生成高质量摘要。**基础提示**（BASE_COMPACT_PROMPT）覆盖整个对话历史，要求模型分析用户意图、技术决策、代码模式和错误修复过程。提示强调保留完整代码片段、文件名和函数签名等细节，确保压缩后仍能无缝继续开发工作。

Sources: [prompt.ts](src/services/compact/prompt.ts#L61-L143)

**部分压缩提示**（PARTIAL_COMPACT_PROMPT）用于保留部分最近消息的场景，摘要范围限定在新增的对话部分。两种提示都包含`<analysis>`起草块，让模型在生成最终摘要前组织思路，然后通过格式化函数提取`<summary>`块内容。

Sources: [prompt.ts](src/services/compact/prompt.ts#L145-L200)

提示模板包含详细的输出结构示例，规定九个必填部分：主要请求和意图、关键技术概念、文件和代码章节、错误和修复、问题解决、所有用户消息、待处理任务、当前工作和可选下一步。这种严格的格式约束确保摘要的一致性和完整性。

## 压缩类型对比

系统支持多种压缩策略，根据场景和性能需求选择合适的压缩路径：

| 压缩类型 | 触发条件 | 压缩范围 | 性能开销 | 信息保留度 |
|---------|---------|---------|---------|-----------|
| **会话记忆压缩** | 无自定义指令时优先尝试 | 会话记忆特定格式 | 低 | 完整保留核心记忆 |
| **传统压缩** | 标准压缩路径 | 整个对话历史 | 中高 | 生成摘要 |
| **微压缩** | 压缩前预处理 | 旧tool结果 | 极低 | 仅清理冗余内容 |
| **反应式压缩** | API返回prompt_too_long | 按需裁剪 | 按需 | 尽量保留关键上下文 |

Sources: [compact.ts](src/commands/compact/compact.ts#L55-L109)

## 用户交互与命令

用户通过`/compact`命令手动触发压缩流程。命令处理首先尝试会话记忆压缩（不需要自定义指令），失败后回退到传统压缩路径。压缩完成后清理缓存状态，重置摘要消息ID追踪，并抑制压缩警告通知。

Sources: [compact.ts](src/commands/compact/compact.ts#L40-L137)

压缩命令支持自定义指令参数，用户可以指定摘要的关注重点，例如"focus on test output and code changes"或"remember the mistakes and fixes"。这些指令会与hook提供的指令合并，用户指令优先放置。

Sources: [compact.ts](src/services/compact/compact.ts#L374-L381)

## 上下文分析

上下文分析工具提供token使用统计功能，帮助理解对话的资源消耗。分析器遍历消息流，分类统计各类内容的token分布：用户消息、assistant消息、tool请求、tool结果、附件和重复文件读取。

Sources: [contextAnalysis.ts](src/utils/contextAnalysis.ts#L27-L96)

分析器特别关注重复文件读取场景，通过追踪Read tool的文件路径参数，识别同一文件被多次读取的情况，计算因重复读取导致的额外token开销。这些统计信息用于诊断上下文膨胀问题，指导优化策略。

Sources: [contextAnalysis.ts](src/utils/contextAnalysis.ts#L99-L147)

## 后处理与状态清理

压缩完成后执行一系列清理操作：重置文件状态缓存，清除已读文件列表，重置技能发现状态，清理工具搜索结果。这些操作确保压缩后的会话状态与新的消息历史保持一致，避免陈旧缓存导致的不一致问题。

Sources: [postCompactCleanup.ts](src/services/compact/postCompactCleanup.ts)

## UI展示

压缩摘要通过专门的React组件`CompactSummary`在界面中展示。组件区分两种显示模式：**摘要模式**显示压缩的消息数量和方向（"up to this point"或"from this point"），**展开模式**在transcript视图中显示完整的摘要文本。用户可以通过快捷键（默认Ctrl+O）在两种模式间切换。

Sources: [CompactSummary.tsx](src/components/CompactSummary.tsx#L14-L117)

## 相关阅读

压缩服务与多个系统紧密交互：[AppState架构设计](17-appstatejia-gou-she-ji)管理压缩状态的全局共享，[React Hooks体系](18-react-hooksti-xi)提供压缩进度和状态的响应式更新，[API客户端与认证流程](11-apike-hu-duan-yu-ren-zheng-liu-cheng)处理压缩请求的API调用。理解这些关联系统的设计原理有助于深入掌握压缩服务的完整工作机制。