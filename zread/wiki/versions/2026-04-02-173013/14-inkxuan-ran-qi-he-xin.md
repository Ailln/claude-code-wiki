Ink渲染器是一个专为终端环境设计的React渲染引擎，它将React组件树转换为ANSI终端输出序列。该系统基于React Fiber协调器架构，集成Yoga Flexbox布局引擎，并通过双缓冲屏幕管理实现高效的增量渲染。整个渲染管道遵循**声明式组件 → DOM树 → 布局计算 → 屏幕缓冲区 → ANSI序列 → 终端输出**的数据流模型。

## 系统架构概览

整个Ink渲染器由六大核心子系统构成，它们协同工作将React组件转换为终端可视化输出：

```mermaid
graph TB
    subgraph 输入层
        React[React组件树]
    end
    
    subgraph 协调层
        Reconciler[React协调器<br/>reconciler.ts]
        DOM[虚拟DOM树<br/>dom.ts]
    end
    
    subgraph 布局层
        Yoga[Yoga布局引擎<br/>layout/yoga.ts]
        Engine[布局引擎接口<br/>layout/engine.ts]
    end
    
    subgraph 渲染层
        Renderer[帧渲染器<br/>renderer.ts]
        RenderNode[节点渲染器<br/>render-node-to-output.ts]
        Output[输出缓冲区<br/>output.ts]
    end
    
    subgraph 屏幕层
        Screen[屏幕缓冲区<br/>screen.ts]
        Frame[帧管理<br/>frame.ts]
        LogUpdate[差异计算<br/>log-update.ts]
    end
    
    subgraph 输出层
        Terminal[终端写入<br/>terminal.ts]
        Optimizer[补丁优化<br/>optimizer.ts]
    end
    
    React --> Reconciler
    Reconciler --> DOM
    DOM --> Yoga
    Yoga --> Engine
    Engine --> Renderer
    Renderer --> RenderNode
    RenderNode --> Output
    Output --> Screen
    Screen --> Frame
    Frame --> LogUpdate
    LogUpdate --> Optimizer
    Optimizer --> Terminal
```

Sources: [ink.tsx](src/ink/ink.tsx#L1-L200), [reconciler.ts](src/ink/reconciler.ts#L1-L200), [renderer.ts](src/ink/renderer.ts#L1-L179)

## 核心协调器实现

Ink通过自定义React协调器实现React组件与终端DOM树的同步。协调器基于`react-reconciler`包构建，实现了完整的Fiber架构宿主配置，包括节点创建、更新、删除、插入等生命周期操作。

**宿主配置核心操作映射表：**

| React操作 | 协调器宿主方法 | DOM节点操作 | Yoga节点联动 |
|---------|-------------|-----------|------------|
| 创建元素 | `createInstance` | `createNode()` | `createLayoutNode()` |
| 插入子节点 | `appendChild` | `appendChildNode()` | `insertChild(index)` |
| 删除子节点 | `removeChild` | `removeChildNode()` | `removeChild()` + `freeRecursive()` |
| 更新属性 | `commitUpdate` | `setAttribute()` | `applyStyles()` (仅style属性) |
| 设置文本 | `commitTextUpdate` | `setTextNodeValue()` | 触发父节点`markDirty()` |

协调器采用**增量更新标记机制**，当组件属性或子节点发生变化时，通过`markDirty()`向上传播脏标记至DOM树根节点，驱动下一帧的局部重渲染而非全量计算。对于Yoga节点的清理，系统采用双重保护策略：先调用`unsetMeasureFunc()`清除测量函数引用，再调用`clearYogaNodeReferences()`清空所有关联指针，最后才执行`freeRecursive()`释放WASM内存，防止并发访问已释放的内存区域。

Sources: [reconciler.ts](src/ink/reconciler.ts#L1-L200), [dom.ts](src/ink/dom.ts#L1-L200)

## 虚拟DOM树结构

Ink的虚拟DOM树采用轻量级节点表示，每个节点携带样式属性、布局节点引用和渲染状态标记。DOM节点类型包括容器节点（`ink-box`）、文本节点（`ink-text`）、虚拟文本节点（`ink-virtual-text`）以及特殊节点（`ink-link`、`ink-raw-ansi`等）。

**DOM节点核心属性结构：**

```typescript
type DOMElement = {
  nodeName: ElementNames           // 节点类型标识
  attributes: Record<string, DOMNodeAttribute>  // 组件属性集合
  childNodes: DOMNode[]            // 子节点列表
  parentNode: DOMElement | undefined  // 父节点引用
  
  yogaNode?: LayoutNode            // Yoga布局节点（可选）
  style: Styles                    // 样式属性集合
  textStyles?: TextStyles          // 文本样式集合
  
  dirty: boolean                   // 脏标记（需要重渲染）
  isHidden?: boolean               // 隐藏状态（协调器控制）
  _eventHandlers?: Record<string, unknown>  // 事件处理器映射
  
  // ScrollBox滚动状态（仅滚动容器）
  scrollTop?: number               // 滚动偏移量
  scrollHeight?: number            // 内容总高度
  scrollViewportHeight?: number    // 可视区域高度
  stickyScroll?: boolean           // 自动吸附底部
}
```

节点创建时自动初始化Yoga布局节点，对于文本节点还设置测量函数`measureTextNode`，该函数根据可用宽度和文本内容计算节点的自然宽高。样式更新通过`applyStyles`将CSS-like样式转换为Yoga布局属性（如`setWidth`、`setFlexDirection`等）。

Sources: [dom.ts](src/ink/dom.ts#L1-L200), [styles.ts](src/ink/styles.ts#L1-L1)

## Yoga布局引擎集成

Ink采用Facebook的Yoga跨平台Flexbox布局引擎作为底层布局计算核心，通过`native-ts/yoga-layout`模块绑定Yoga的WebAssembly实现。布局引擎接口层提供类型安全的API适配，将Yoga的原生C接口转换为JavaScript友好接口。

**Yoga布局属性映射表：**

| CSS Flexbox属性 | Yoga API方法 | 值类型 | 计算时机 |
|---------------|-------------|--------|---------|
| `width` | `setWidth(value)` | number | 布局计算前 |
| `height` | `setHeight(value)` | number | 布局计算前 |
| `flexDirection` | `setFlexDirection(dir)` | enum | 样式应用时 |
| `justifyContent` | `setJustifyContent(justify)` | enum | 样式应用时 |
| `alignItems` | `setAlignItems(align)` | enum | 样式应用时 |
| `flexGrow` | `setFlexGrow(value)` | number | 样式应用时 |
| `flexShrink` | `setFlexShrink(value)` | number | 样式应用时 |
| `padding` | `setPadding(edge, value)` | number | 样式应用时 |
| `margin` | `setMargin(edge, value)` | number | 样式应用时 |

布局计算在渲染帧的`resetAfterCommit`阶段执行，协调器完成DOM树更新后调用`rootNode.yogaNode.calculateLayout(width)`，从根节点向下递归计算所有子节点的最终位置和尺寸。计算完成后，`getComputedLeft/Top/Width/Height`等方法返回像素级坐标，供渲染器定位元素边界。

Sources: [layout/yoga.ts](src/ink/layout/yoga.ts#L1-L200), [layout/engine.ts](src/ink/layout/engine.ts#L1-L7), [layout/node.ts](src/ink/layout/node.ts#L1-L1)

## 帧渲染管道

帧渲染器是Ink的核心渲染管道入口，它接收DOM树根节点和渲染选项，输出包含屏幕缓冲区和元数据的帧对象。渲染过程分为三个阶段：**布局验证 → 屏幕缓冲区初始化 → 节点树遍历渲染**。

**渲染管道流程图：**

```mermaid
flowchart TD
    Start[开始渲染] --> Validate{验证布局节点}
    Validate -->|无效布局| Empty[返回空帧<br/>height=0]
    Validate -->|有效布局| Init[初始化输出缓冲区]
    
    Init --> CheckBuffer{检查后缓冲区}
    CheckBuffer -->|存在| Reset[重置输出缓冲区]
    CheckBuffer -->|不存在| Create[创建新屏幕]
    
    Reset --> ResetFlags[重置布局/滚动标记]
    Create --> ResetFlags
    
    ResetFlags --> CheckContaminate{检查帧污染}
    CheckContaminate -->|污染/绝对定位移除| NoPrevScreen[prevScreen=undefined<br/>强制全量渲染]
    CheckContaminate -->|清洁| UsePrevScreen[prevScreen=frontFrame.screen<br/>增量渲染]
    
    NoPrevScreen --> RenderNode[节点树渲染]
    UsePrevScreen --> RenderNode
    
    RenderNode --> DrainScroll[处理滚动缓冲]
    DrainScroll --> BuildFrame[构建帧对象]
    BuildFrame --> Return[返回帧]
    Empty --> Return
```

渲染器处理Alt-screen模式时采用特殊的视口伪造策略：将`viewport.height`设置为`terminalRows + 1`，使`shouldClearScreen()`的溢出检查永远不会触发，避免不必要的全屏清除。同时，光标Y坐标被限制在`Math.min(screen.height, terminalRows) - 1`范围内，防止光标恢复序列在最后一行触发LF滚动，破坏Alt缓冲区的坐标系统。

Sources: [renderer.ts](src/ink/renderer.ts#L1-L179), [render-node-to-output.ts](src/ink/render-node-to-output.ts#L1-L200)

## 屏幕缓冲区管理

屏幕缓冲区是Ink的核心数据结构，存储每帧渲染的终端单元格状态。每个单元格包含字符内容、样式ID、宽度标记和可选的超链接信息。缓冲区通过三个共享池实现内存优化：样式池、字符池和超链接池。

**屏幕缓冲区核心数据结构：**

| 组件 | 类型 | 功能 | 内存策略 |
|-----|------|-----|---------|
| `cells` | `Uint32Array[]` | 每行单元格数组 | 行级动态分配 |
| `charPool` | `CharPool` | 字符字符串池化 | ASCII直接映射，Unicode哈希表 |
| `stylePool` | `StylePool` | ANSI样式码池化 | 位打包ID + 过渡缓存 |
| `hyperlinkPool` | `HyperlinkPool` | OSC8链接池化 | 简单哈希表 |

样式池采用**位打包ID编码**，将样式ID的最低位（bit 0）用于标记该样式是否对空白字符有可视效果（背景色、反色、下划线等）。渲染器通过单次位掩码检查`styleId & 1`即可跳过不可见空白单元格，避免冗余ANSI序列输出。样式过渡通过`(fromId, toId)`组合键缓存，零次字符串分配后实现快速ANSI序列拼接。

字符池针对ASCII字符（0-127）使用`Int32Array`直接映射，通过单次数组索引查找替代哈希表查询；对于Unicode字符，则通过`Map<string, number>`进行字符串interning。这种混合策略使常见ASCII字符的池化操作接近O(1)时间复杂度。

Sources: [screen.ts](src/ink/screen.ts#L1-L200), [output.ts](src/ink/output.ts#L1-L200)

## 输出缓冲区操作

输出缓冲区充当渲染操作的收集器，它接收来自节点树的写入、剪切、清除、拷贝等操作指令，在`get()`方法调用时统一应用到屏幕缓冲区。操作队列采用**延迟执行模式**，允许多次操作重叠合并后再最终渲染。

**输出操作类型表：**

| 操作类型 | 结构定义 | 功能说明 | 使用场景 |
|---------|---------|---------|---------|
| `write` | `{x, y, text, softWrap[]}` | 文本写入指定坐标 | 文本节点渲染 |
| `blit` | `{src, x, y, width, height}` | 从源屏幕拷贝区域 | 节点缓存复用 |
| `clear` | `{region, fromAbsolute}` | 清除指定矩形区域 | 节点移除/布局变化 |
| `clip` | `{clip{x1,x2,y1,y2}}` | 设置裁剪边界 | ScrollBox边界限制 |
| `shift` | `{top, bottom, n}` | 行位移操作 | DECSTBM滚动优化 |

输出缓冲区维护`charCache`缓存每行文本的图素聚类结果，通过`tokenize()`解析ANSI序列并使用`getGraphemeSegmenter()`进行Unicode图素边界分割。缓存以原始文本字符串为键，存储`ClusteredChar[]`数组，避免每帧重复进行图素分割和宽度计算。

Sources: [output.ts](src/ink/output.ts#L1-L200), [render-node-to-output.ts](src/ink/render-node-to-output.ts#L1-L200)

## 增量差异计算

LogUpdate是Ink的增量渲染核心，它通过逐单元格对比前后帧屏幕缓冲区，生成最小化的ANSI补丁序列。差异计算遵循**相对坐标移动原则**，假设光标位于前一帧内容底部，仅使用相对位移指令而非绝对定位。

**差异计算流程图：**

```mermaid
flowchart TD
    Start[开始差异计算] --> CheckResize{检查视口变化}
    CheckResize -->|高度减少/宽度变化| FullReset[全屏重置序列]
    CheckResize -->|视口稳定| ScrollCheck{检查滚动提示}
    
    ScrollCheck -->|有DECSTBM提示| ApplyScroll[硬件滚动<br/>CSI top;bot r + CSI n S]
    ScrollCheck -->|无滚动提示| DiffStart[开始单元格对比]
    ApplyScroll --> ShiftRows[位移前一帧屏幕]
    ShiftRows --> DiffStart
    
    DiffStart --> LoopRow[逐行遍历]
    LoopRow --> LoopCol[逐列对比单元格]
    LoopCol --> CheckSame{单元格相同?}
    
    CheckSame -->|相同| Skip[跳过]
    CheckSame -->|不同| RecordChange[记录差异补丁]
    
    RecordChange --> CheckOverflow{溢出检查}
    CheckOverflow -->|行在scrollback| FullReset
    CheckOverflow -->|行在视口内| NextCol[下一列]
    
    Skip --> NextCol
    NextCol --> CheckColEnd{列遍历完成?}
    CheckColEnd -->|未完成| LoopCol
    CheckColEnd -->|完成| NextRow[下一行]
    
    NextRow --> CheckRowEnd{行遍历完成?}
    CheckRowEnd -->|未完成| LoopRow
    CheckRowEnd -->|完成| BuildPatches[构建补丁序列]
    
    FullReset --> Return[返回差异]
    BuildPatches --> Return
```

差异计算支持**DECSTBM硬件滚动优化**，当ScrollBox的scrollTop变化且布局未发生其他位移时，系统生成`setScrollRegion(top, bottom) + scrollUp/down(delta)`序列替代全区域重绘，使终端硬件完成内容位移，差异计算仅需处理新滚入的边缘行。该优化要求DEC 2026 BSU/ESU原子输出支持（`SYNC_OUTPUT_SUPPORTED`），在tmux等不支持原子输出的环境中自动降级为全量差异模式。

Sources: [log-update.ts](src/ink/log-update.ts#L1-L200), [frame.ts](src/ink/frame.ts#L1-L125)

## 补丁优化器

优化器对差异补丁序列应用合并规则，减少最终写入终端的字节数和操作数。优化在单次遍历中应用所有规则，时间复杂度为O(n)。

**补丁优化规则表：**

| 规则名称 | 输入模式 | 输出结果 | 应用条件 |
|---------|---------|---------|---------|
| 空输出移除 | `{type:'stdout', content:''}` | 移除 | content为空字符串 |
| 光标移动合并 | `{type:'cursorMove', x:a, y:b}` + `{type:'cursorMove', x:c, y:d}` | `{type:'cursorMove', x:a+c, y:b+d}` | 连续cursorMove补丁 |
| 光标移动去重 | `{type:'cursorMove', x:0, y:0}` | 移除 | 无效位移 |
| 样式字符串合并 | `{type:'styleStr', str:a}` + `{type:'styleStr', str:b}` | `{type:'styleStr', str:a+b}` | 连续样式过渡 |
| 超链接去重 | `{type:'hyperlink', uri:a}` + `{type:'hyperlink', uri:a}` | 移除第二个 | URI相同 |
| 光标显隐取消 | `{type:'cursorHide'}` + `{type:'cursorShow'}` | 移除两者 | 成对出现 |
| 空清除移除 | `{type:'clear', count:0}` | 移除 | count为零 |

优化器保留样式过渡字符串的完整性（不丢弃首个），因为每个`styleStr`是`diffAnsiCodes(from, to)`计算的结果，包含从前一样式到目标样式的完整ANSI序列。丢弃可能破坏样式栈的语义正确性。

Sources: [optimizer.ts](src/ink/optimizer.ts#L1-L94)

## 事件调度系统

Ink实现了完整的终端事件系统，采用React DOM的两阶段事件传播模型：**捕获阶段 → 目标阶段 → 冒泡阶段**。事件调度器`Dispatcher`负责收集事件监听器、控制传播流程并与React调度优先级集成。

**事件传播流程图：**

```mermaid
flowchart LR
    Target[事件目标节点] --> WalkUp[向上遍历至根]
    
    WalkUp --> CollectCap[收集捕获监听器<br/>prepend到队列头部]
    CollectCap --> CollectBub[收集冒泡监听器<br/>append到队列尾部]
    
    CollectBub --> Queue[监听器队列<br/>root-cap → parent-cap → target-cap → target-bub → parent-bub → root-bub]
    
    Queue --> Dispatch[执行监听器循环]
    Dispatch --> CheckStop{检查传播停止}
    CheckStop -->|stopPropagation| BreakLoop[中断循环]
    CheckStop -->|正常执行| NextHandler[下一个监听器]
    
    NextHandler --> CheckEnd{队列结束?}
    CheckEnd -->|未结束| Dispatch
    CheckEnd -->|结束| Cleanup[清理事件状态]
    BreakLoop --> Cleanup
    
    Cleanup --> Return[返回defaultPrevented状态]
```

事件优先级映射遵循React DOM的约定：离散事件（键盘、点击、焦点）映射`DiscreteEventPriority`触发高优先级更新；连续事件（滚动、鼠标移动）映射`ContinuousEventPriority`；其他事件使用`DefaultEventPriority`。

Sources: [events/dispatcher.ts](src/ink/events/dispatcher.ts#L1-L200), [events/event-handlers.ts](src/ink/events/event-handlers.ts#L1-L1)

## 用户输入处理Hook

`useInput` Hook提供便捷的用户输入处理接口，自动管理终端原始模式并注册输入事件监听器。Hook内部通过`useStdin`访问Ink实例的stdin控制器和事件发射器。

**Hook生命周期管理：**

1. **原始模式设置**：在`useLayoutEffect`中同步启用终端原始模式（而非异步的`useEffect`），确保协调器commit完成后立即生效，避免在cooked模式下用户输入产生回显和光标可见问题
2. **监听器注册**：使用稳定的`useEventCallback`保持监听器在监听器数组中的位置固定，避免`isActive`状态切换导致监听器重排序，破坏`stopImmediatePropagation()`的调用顺序
3. **退出处理**：默认情况下Ctrl+C触发程序退出，除非通过`internal_exitOnCtrlC`配置禁用

Sources: [hooks/use-input.ts](src/ink/hooks/use-input.ts#L1-L93), [hooks/use-stdin.ts](src/ink/hooks/use-stdin.ts#L1-L1)

## 搜索渲染隔离

`renderToScreen`函数提供隔离渲染能力，将单个React元素渲染到独立的屏幕缓冲区，用于消息搜索等需要预渲染的场景。函数复用全局容器、样式池和字符池避免重复创建开销，单次调用耗时约1-3ms。

**隔离渲染流程：**

```mermaid
flowchart TD
    Start[接收React元素] --> CheckRoot{全局容器存在?}
    CheckRoot -->|不存在| Init[初始化容器/池]
    CheckRoot -->|存在| Update[更新容器内容]
    
    Init --> SyncUpdate[同步更新容器]
    Update --> SyncUpdate
    
    SyncUpdate --> FlushSync[刷新同步工作队列]
    FlushSync --> CalcLayout[计算Yoga布局]
    
    CalcLayout --> CreateScreen[创建独立屏幕]
    CreateScreen --> ResetOutput[重置输出缓冲区]
    
    ResetOutput --> RenderNode[节点树渲染]
    RenderNode --> GetScreen[获取屏幕结果]
    
    GetScreen --> Unmount[卸载元素]
    Unmount --> Return[返回屏幕+高度]
```

该函数在协调器层面采用`LegacyRoot`而非`ConcurrentRoot`，确保所有更新工作同步完成无调度延迟，避免并发调度器的backlog在不同根容器间泄漏。每次调用后立即卸载元素，保持容器清洁为下次调用做准备。

Sources: [render-to-screen.ts](src/ink/render-to-screen.ts#L1-L150)

## Alt-Screen特殊处理

Alt-screen模式（全屏交互界面）需要特殊的渲染和状态管理策略，与主屏幕的日志流模式有根本差异。Ink通过`<AlternateScreen>`组件触发Alt-screen激活，设置`altScreenActive`标记改变渲染行为。

**Alt-Screen vs Main-Screen对比表：**

| 特性 | Alt-Screen模式 | Main-Screen模式 |
|-----|---------------|----------------|
| 终端缓冲区 | 专用Alt缓冲区 | 主缓冲区+scrollback |
| 视口高度 | 固定为`terminalRows` | 动态随内容增长 |
| 光标位置 | 每帧锚定到(0,0) | 跟踪内容底部 |
| 滚动支持 | ScrollBox虚拟滚动 | 自然终端滚动 |
| 文本选择 | 支持鼠标选择+复制 | 无选择功能 |
| 帧污染检测 | SIGCONT后强制重置 | 无污染检测 |
| DECSTBM优化 | 启用硬件滚动 | 禁用 |

Alt-screen激活时，系统每帧在差异计算前通过CSI H序列锚定物理光标到(0,0)，防止外部光标扰动（如tmux状态栏刷新、Cmd+K清除）导致相对位移指令漂移。文本选择状态通过`SelectionState`对象管理，覆盖层通过修改屏幕缓冲区的单元格样式ID实现高亮，差异计算将其视为普通单元格变化处理。

Sources: [ink.tsx](src/ink/ink.tsx#L400-L599), [components/AlternateScreen.tsx](src/ink/components/AlternateScreen.tsx#L1-L1)

## 总结

Ink渲染器核心通过React协调器、Yoga布局引擎和精心优化的屏幕缓冲区管理，实现了高效的终端React组件渲染。系统采用增量渲染策略，仅输出变化单元格的ANSI序列，配合硬件滚动优化和补丁合并规则，最小化终端写入开销。双缓冲帧管理、样式池化、字符池化等内存优化技术确保长时间运行的会话不会产生内存泄漏或性能退化。事件系统的两阶段传播模型与React调度优先级集成，提供与浏览器DOM一致的事件处理体验。