Claude Code 的终端 UI 交互系统基于 Ink 框架构建，实现了复杂的文本输入、虚拟滚动、自动补全和键盘快捷键等核心交互功能。这些组件协同工作，在有限的终端渲染能力下提供流畅的用户体验。

## 整体架构概览

终端交互组件采用分层架构设计，从底层的输入处理到顶层的业务组件，每层都有明确的职责边界。核心设计原则包括**性能优化**（虚拟滚动、增量渲染）、**用户体验**（即时反馈、智能补全）和**可扩展性**（插件式快捷键系统）。

```mermaid
graph TB
    subgraph "应用层组件"
        PromptInput[PromptInput<br/>主输入组件]
        Dialog[Dialog<br/>对话框系统]
        MessageList[VirtualMessageList<br/>消息列表]
        FuzzyPicker[FuzzyPicker<br/>模糊搜索]
        CustomSelect[CustomSelect<br/>选择器]
    end
    
    subgraph "交互层 Hooks"
        useTextInput[useTextInput<br/>文本输入逻辑]
        useTypeahead[useTypeahead<br/>自动补全]
        useKeybinding[useKeybinding<br/>快捷键绑定]
        useArrowKeyHistory[useArrowKeyHistory<br/>历史导航]
        useVirtualScroll[useVirtualScroll<br/>虚拟滚动]
    end
    
    subgraph "基础层组件"
        BaseTextInput[BaseTextInput<br/>基础输入框]
        SearchBox[SearchBox<br/>搜索框]
        ScrollBox[ScrollBox<br/>滚动容器]
    end
    
    subgraph "核心系统"
        KeybindingContext[KeybindingContext<br/>快捷键上下文]
        CursorSystem[Cursor系统<br/>光标管理]
        NotificationSystem[Notification系统<br/>通知提示]
    end
    
    PromptInput --> useTextInput
    PromptInput --> useTypeahead
    PromptInput --> useArrowKeyHistory
    PromptInput --> useKeybinding
    
    BaseTextInput --> useTextInput
    BaseTextInput --> CursorSystem
    
    MessageList --> useVirtualScroll
    MessageList --> ScrollBox
    
    Dialog --> useKeybinding
    Dialog --> KeybindingContext
    
    FuzzyPicker --> SearchBox
    FuzzyPicker --> useTextInput
    
    CustomSelect --> useTextInput
    
    useTextInput --> CursorSystem
    useKeybinding --> KeybindingContext
    useTypeahead --> NotificationSystem
    useArrowKeyHistory --> NotificationSystem
```

交互流程遵循**单向数据流**原则：用户输入通过 `useInput` Hook 捕获，经业务逻辑处理后更新状态，最终渲染到终端。性能关键路径（如虚拟滚动）采用增量计算和缓存策略，避免完整重渲染。

Sources: [TextInput.tsx](src/components/TextInput.tsx#L1-L124), [useTextInput.ts](src/hooks/useTextInput.ts#L1-L200), [VirtualMessageList.tsx](src/components/VirtualMessageList.tsx#L1-L150), [useKeybinding.ts](src/keybindings/useKeybinding.ts#L1-L197)

## 文本输入系统

文本输入是终端应用最核心的交互组件。Claude Code 的输入系统支持**多行编辑**、**光标移动**、**历史导航**和**Kill-ring 操作**，实现了接近桌面编辑器的完整功能。

### 核心架构

`TextInput` 组件采用**组合模式**设计：外层组件负责**主题集成**、**语音模式**和**剪贴板提示**，内层 `BaseTextInput` 处理**渲染逻辑**和**输入分发**。`useTextInput` Hook 封装所有键盘交互逻辑，通过 `Cursor` 工具类管理文本状态。

**TextInput 组件职责分层**：

| 层级 | 组件/Hook | 核心职责 | 关键特性 |
|------|-----------|----------|----------|
| 表现层 | TextInput | 主题集成、语音波形光标 | 动态光标样式、剪贴板图片提示 |
| 渲染层 | BaseTextInput | 文本渲染、占位符处理 | 高亮显示、粘贴检测、参数提示 |
| 逻辑层 | useTextInput | 键盘映射、光标操作 | Emacs 快捷键、历史导航、多行编辑 |
| 数据层 | Cursor | 文本状态管理 | 偏移量计算、行包装、文本操作 |

语音录制模式下，光标显示为**动态波形条**，通过 `useAnimationFrame` 以 50ms 间隔更新音频级别，使用平滑因子 (0.7) 减少抖动。音频级别低于阈值时显示灰色静音条。

Sources: [TextInput.tsx](src/components/TextInput.tsx#L28-L66), [BaseTextInput.tsx](src/components/BaseTextInput.tsx#L1-L136)

### 键盘交互映射

`useTextInput` 实现了完整的 Emacs 风格快捷键集，通过 `mapInput` 函数将按键映射到光标操作。**Ctrl 组合键**处理基础导航和编辑，**Meta（Alt）组合键**处理单词级操作和 Kill-ring。

**核心快捷键映射表**：

| 快捷键 | 功能 | 实现函数 | 状态影响 |
|--------|------|----------|----------|
| Ctrl+A | 行首 | `cursor.startOfLine()` | 偏移量归零 |
| Ctrl+E | 行尾 | `cursor.endOfLine()` | 偏移量至末尾 |
| Ctrl+K | 删除至行尾 | `killToLineEnd()` | 文本截断，Kill-ring 更新 |
| Ctrl+Y | 粘贴 Kill-ring | `yank()` | 插入文本，记录 Yank 起点 |
| Meta+Y | Yank-pop 循环 | `handleYankPop()` | 替换上次 Yank 文本 |
| Ctrl+W | 删除前词 | `killWordBefore()` | Kill-ring prepend 模式 |
| Meta+F/B | 前后跳词 | `cursor.nextWord/prevWord()` | 偏移量移至词边界 |
| Ctrl+D | 删除后字符/退出 | `handleCtrlD()` | 空输入时触发双击退出 |

**历史导航**通过 Up/Down 键实现，优先尝试**包装行移动**（处理长文本换行），无法移动时触发历史记录导航。多行模式下还支持**逻辑行移动**（段落边界）。历史索引通过 Ref 同步追踪，避免 React 状态更新的延迟问题。

Sources: [useTextInput.ts](src/hooks/useTextInput.ts#L200-L400)

### 双击退出机制

空输入状态下的 Ctrl+C/D/Esc 采用**双击确认**机制，防止误触发退出。`useDoublePress` Hook 管理提示显示和确认逻辑，通过 `onExitMessage` 回调显示"Press X again to exit"提示。

**双击退出流程**：

```mermaid
sequenceDiagram
    participant User
    participant useDoublePress
    participant Notification
    participant App
    
    User->>useDoublePress: 第一次按键 (Ctrl+C)
    useDoublePress->>Notification: addNotification("Ctrl-C again to exit")
    Notification-->>User: 显示提示 (1000ms timeout)
    
    User->>useDoublePress: 第二次按键 (Ctrl+C)
    useDoublePress->>Notification: removeNotification
    useDoublePress->>App: onExit()
    App-->>User: 退出应用
    
    Note over User,App: 超时或输入文本时取消双击状态
```

Esc 双击行为略有不同：**第一次 Esc** 显示"Esc again to clear"提示并保存当前输入到历史；**第二次 Esc** 清空输入框并重置历史索引。输入非空时，Esc 不触发双击逻辑。

Sources: [useTextInput.ts](src/hooks/useTextInput.ts#L82-L119), [useDoublePress.ts](src/hooks/useDoublePress.ts)

### 光标管理系统

`Cursor` 工具类是文本状态管理的核心，基于**偏移量**（offset）和**列宽**（columns）计算包装后的行/列位置。支持**双向转换**：逻辑偏移量 ↔ 包装后的屏幕坐标。

**Cursor 核心方法**：

| 方法类别 | 关键方法 | 功能说明 | 返回类型 |
|----------|----------|----------|----------|
| 导航 | `left/right/up/down` | 单字符/包装行移动 | 新 Cursor 实例 |
| 词操作 | `prevWord/nextWord` | 跳转至词边界 | 新 Cursor 实例 |
| 编辑 | `insert/delete/backspace` | 文本操作 | 新 Cursor 实例 |
| 删除 | `deleteToLineEnd/Start` | 删除至边界 | Cursor + deleted 文本 |
| 状态 | `startOfLine/endOfLine` | 行边界定位 | 新 Cursor 实例 |

Kill-ring 操作通过 `pushToKillRing`、`getLastKill`、`yankPop` 等函数实现，支持**累积删除**（连续 Ctrl+W 合并为一个条目）和**循环粘贴**（Meta+Y 遍历历史删除内容）。

Sources: [Cursor.ts](src/utils/Cursor.ts)

## 虚拟滚动系统

长对话历史需要**虚拟滚动**避免内存溢出。Claude Code 的实现结合 Ink 的渲染优化和 React 层的组件卸载，在 1000+ 条消息场景下保持稳定内存占用。

### 虚拟化策略

`useVirtualScroll` Hook 采用**固定估算高度**策略：未测量项目使用 3 行估算值，首次渲染后通过 Yoga 计算实际高度并缓存。**过度扫描**（80 行）确保滚动平滑，避免空白区域。

**虚拟滚动参数配置**：

| 参数 | 默认值 | 设计原理 | 性能影响 |
|------|--------|----------|----------|
| DEFAULT_ESTIMATE | 3 行 | 低估优于高估（避免底部空白） | 过度扫描吸收误差 |
| OVERSCAN_ROWS | 80 行 | 处理极端高度差异（工具结果 10x 估算） | 确保无空白滚动 |
| SCROLL_QUANTUM | 40 行 | 量化滚动事件，减少 React commit | 50% 过度扫描为最小批次 |
| MAX_MOUNTED_ITEMS | 300 | 上限纤维分配，防止退化情况 | 极端长消息保护 |
| PESSIMISTIC_HEIGHT | 1 行 | 覆盖计算保守假设 | 确保内容到达视口底部 |

**增量装载机制**：滚动进入新区域时，单次 commit 最多装载 25 个项目（`SLIDE_STEP`），避免同步阻塞。`scrollClampMin/Max` 在装载期间锁定视口，防止空白闪烁。

Sources: [useVirtualScroll.ts](src/hooks/useVirtualScroll.ts#L1-L150), [VirtualMessageList.tsx](src/components/VirtualMessageList.tsx#L1-L150)

### 高度缓存与测量

`measureRef` 回调在每个渲染项目的根 Box 上注册，Yoga 布局后读取 `computedHeight` 并缓存。**列宽变化**时通过比例缩放（`oldCols/newCols`）更新缓存，避免完全清空导致的 190 项目重装载。

**测量流程**：

```mermaid
sequenceDiagram
    participant React
    participant measureRef
    participant Yoga
    participant HeightCache
    
    React->>measureRef: 渲染项目，注册回调
    measureRef->>Yoga: DOMElement attached
    Yoga->>Yoga: 计算布局
    
    Yoga->>measureRef: computedHeight 可用
    measureRef->>HeightCache: cache.set(itemKey, height)
    
    Note over HeightCache: 下次滚动使用缓存高度
    
    React->>HeightCache: columns 变化
    HeightCache->>HeightCache: scaledHeight = oldHeight * (newCols/oldCols)
```

`spacerRef` 监听顶部 spacer Box 的 `computedTop`，获取**列表原点**（listOrigin）——渲染内容在 ScrollBox 中的绝对起点。这个值用于偏移量计算的坐标转换，避免累加误差。

Sources: [useVirtualScroll.ts](src/hooks/useVirtualScroll.ts#L150-L400)

### 搜索与跳转

`VirtualMessageList` 内置**增量搜索**（incsearch）机制，支持 `/` 键实时搜索、`n/N` 跳转匹配项。搜索文本通过 `extractSearchText` 预先提取并缓存，避免每次查询重新计算。

**搜索状态管理**：

| 状态字段 | 类型 | 功能说明 | 更新时机 |
|----------|------|----------|----------|
| searchQuery | string | 当前搜索词 | `/` 输入时实时更新 |
| matchPositions | array | 匹配位置索引数组 | 查询变化时重新计算 |
| currentMatchIdx | number | 当前高亮匹配（1-based） | `n/N` 跳转时更新 |
| anchorScrollTop | number | 搜索起始锚点 | `/` 开始时记录 |

`warmSearchIndex` 方法预热搜索缓存，提取所有消息文本并返回耗时，用于显示"Indexed in Xms"提示。后续 `/` 调用直接使用缓存，零延迟。

`jumpToIndex` 方法实现精确跳转：设置 `scrollTop` 为目标项目的 Yoga 位置，触发重新渲染后，通过 `getItemTop` 获取精确位置并再次调整，确保项目可见。

Sources: [VirtualMessageList.tsx](src/components/VirtualMessageList.tsx#L150-L400)

## 自动补全系统

`useTypeahead` Hook 实现多源智能补全，支持**文件路径**、**命令**、**Shell 历史**和**Slack 频道**等多种类型。采用**统一建议架构**，不同源通过 `SuggestionItem` 接口标准化。

### 补全触发机制

补全基于**触发模式**检测：`@` 符号触发文件补全，`/` 触发命令补全，`#` 触发 Slack 频道补全。正则表达式匹配光标前文本，提取触发词并计算替换范围。

**触发模式正则表**：

| 触发符 | 正则表达式 | 补全类型 | 替换策略 |
|--------|------------|----------|----------|
| `@` | `^@[\p{L}\p{N}\p{M}_\-./\\()[\]~:]*` | 文件路径 | `@"quoted"` 或 `@path` |
| `/` | 命令起始位置检测 | Slash 命令 | `/command args` |
| `#` | `(^|\s)#([a-z0-9][a-z0-9_-]*)$` | Slack 频道 | `#channel-name` |
| Bash | 光标在 bash 模式词末 | Shell 补全 | 变量/命令补全 |

`inlineGhostText` 提供实时建议预览：在输入后显示最佳匹配的剩余部分（灰色），Tab 接受补全。参数提示（`commandArgumentHint`）显示命令参数模板，如 `/commit <message>`。

Sources: [useTypeahead.tsx](src/hooks/useTypeahead.tsx#L1-L200)

### 建议生成流程

**统一建议架构**通过 `generateUnifiedSuggestions` 调度多源查询，结果合并为单一列表。每个源返回 `SuggestionItem` 对象，包含显示文本、替换值和元数据。

```mermaid
flowchart TB
    Input[用户输入<br/>@src/hooks/u]
    
    subgraph "触发检测"
        TriggerMatch{触发符匹配}
        TokenExtract[提取补全词<br/>src/hooks/u]
        RangeCalc[计算替换范围<br/>光标前至词起点]
    end
    
    subgraph "源调度"
        FileSource[文件补全源<br/>fileSuggestions]
        CommandSource[命令补全源<br/>commandSuggestions]
        ShellSource[Shell补全源<br/>shellHistoryCompletion]
        SlackSource[Slack补全源<br/>slackChannelSuggestions]
    end
    
    subgraph "结果处理"
        Merge[合并建议列表]
        Rank[排序<br/>按匹配度]
        Select[高亮首选<br/>selectedSuggestion=0]
    end
    
    Input --> TriggerMatch
    TriggerMatch -->|@| TokenExtract
    TriggerMatch -->|/| TokenExtract
    TriggerMatch -->|#| TokenExtract
    
    TokenExtract --> RangeCalc
    
    RangeCalc --> FileSource
    RangeCalc --> CommandSource
    RangeCalc --> ShellSource
    RangeCalc --> SlackSource
    
    FileSource --> Merge
    CommandSource --> Merge
    ShellSource --> Merge
    SlackSource --> Merge
    
    Merge --> Rank
    Rank --> Select
    Select --> Display[显示建议列表]
```

文件补全通过**后台索引**优化：`startBackgroundCacheRefresh` 在应用启动时预热文件索引，后续补全直接查询缓存。索引完成后调用 `onIndexBuildComplete` 通知 UI。

Sources: [useTypeahead.tsx](src/hooks/useTypeahead.tsx#L200-L400), [fileSuggestions.ts](src/hooks/fileSuggestions.ts), [unifiedSuggestions.ts](src/hooks/unifiedSuggestions.ts)

### 建议应用逻辑

`applyFileSuggestion` 处理文件路径替换，支持**引号自动添加**（包含空格时）和**尾随空格**（完整补全时）。`applyCommandSuggestion` 填充命令模板，保留参数占位符。

**替换逻辑决策表**：

| 场景 | 输入模式 | 引号需求 | 替换格式 | 示例 |
|------|----------|----------|----------|------|
| 文件含空格 | prompt | 需要 | `@"file path" ` | `@"src/utils/file.ts" ` |
| 文件含空格 | bash | 需要 | `"file path" ` | `"file with spaces.txt" ` |
| 文件无空格 | prompt | 无需 | `@filepath ` | `@src/hooks/useFile.ts ` |
| 文件无空格 | bash | 无需 | `filepath ` | `src/utils/helper.ts ` |
| Slack 频道 | any | 无需 | `#channel ` | `#general-channel ` |
| Shell 变量 | bash | 无需 | `$VAR ` | `$HOME ` |

Tab 键接受建议时，`handleKeyDown` 检测当前选择索引，调用对应源的替换函数并更新光标位置。Shift+Tab 反向遍历建议列表。

Sources: [useTypeahead.tsx](src/hooks/useTypeahead.tsx#L400-L600)

## 选择器组件系统

选择器组件提供多选、单选和模糊搜索功能，用于权限确认、命令选择和对话恢复等场景。采用**状态机模式**管理输入模式切换。

### Select 组件架构

`CustomSelect` 组件支持三种布局：**compact**（单行显示）、**expanded**（多行带分隔）和**compact-vertical**（描述在标签下方）。输入选项（`type: 'input'`）允许用户自定义值，通过 Tab 键切换输入模式。

**Select 状态管理**：

| 状态字段 | 类型 | 功能说明 | 更新触发 |
|----------|------|----------|----------|
| focusedIndex | number | 当前聚焦项索引 | Up/Down 键 |
| inputValue | string | 输入选项的当前值 | 文本输入 |
| isInputMode | boolean | 是否处于输入模式 | Tab 键切换 |
| selectedValue | T | 已选值 | Enter 键确认 |

`useSelectInput` Hook 处理键盘交互：Enter 选择聚焦项，Tab 切换输入模式（进入/退出），Escape 取消。`useSelectNavigation` 管理导航逻辑，支持边界回绕和外部回调（`onUpFromFirstItem`）。

Sources: [select.tsx](src/components/CustomSelect/select.tsx#L1-L200), [use-select-input.ts](src/components/CustomSelect/use-select-input.ts)

### FuzzyPicker 模糊搜索

`FuzzyPicker` 实现类 Atuin 的模糊搜索界面，支持**向上布局**（`direction: 'up'`）——输入框在底部，结果列表向上延伸。实时过滤通过外部回调（`onQueryChange`）处理，组件不内置过滤逻辑。

**FuzzyPicker 关键参数**：

| 参数 | 类型 | 默认值 | 功能说明 |
|------|------|--------|----------|
| visibleCount | number | 8 | 可见结果数量，自动适配终端高度 |
| previewPosition | 'bottom' \| 'right' | 'bottom' | 预览面板位置 |
| direction | 'down' \| 'up' | 'down' | 列表布局方向 |
| matchLabel | string | undefined | 状态提示（如"42 matches"） |
| onTab | PickerAction | undefined | Tab 键自定义操作 |

`useSearchInput` Hook 管理搜索输入状态，支持**初始查询**（`initialQuery`）和**空输入退出控制**（`backspaceExitsOnEmpty`）。FuzzyPicker 禁用空输入退出，避免误操作。

预览面板通过 `renderPreview` 回调渲染，`onFocus` 回调在聚焦项变化时触发，用于异步加载预览内容（如文件内容、对话摘要）。

Sources: [FuzzyPicker.tsx](src/components/design-system/FuzzyPicker.tsx#L1-L200), [useSearchInput.ts](src/hooks/useSearchInput.ts)

## 快捷键系统

快捷键系统采用**上下文优先级**机制，支持**和弦序列**（如 `Ctrl+K Ctrl+S`）和**动态绑定**。通过 `KeybindingContext` 管理全局状态，避免冲突。

### 上下文优先级解析

`KeybindingContext` 维护**活跃上下文集合**（`activeContexts`），解析时按优先级顺序检查：注册上下文 > 当前上下文 > Global。`resolve` 方法返回匹配结果类型：`match`（已匹配）、`chord_started`（和弦开始）、`unbound`（明确禁绑）。

**解析结果类型表**：

| 结果类型 | 触发条件 | 状态更新 | 后续处理 |
|----------|----------|----------|----------|
| match | 完整匹配（单键或和弦完成） | 清空 pendingChord | 执行 handler，停止传播 |
| chord_started | 和弦第一键匹配 | 设置 pendingChord | 停止传播，等待后续键 |
| chord_cancelled | Escape 或无效后续键 | 清空 pendingChord | 停止传播，取消和弦 |
| unbound | 明确禁绑的按键 | 清空 pendingChord | 停止传播，拦截按键 |
| none | 无匹配 | 无状态变化 | 继续传播至其他 handler |

和弦状态通过 `pendingChordRef` 管理，避免 React 状态更新的延迟。`ChordInterceptor` 组件监听所有输入，检测和弦后续键并调用 `invokeAction` 执行 handler。

Sources: [KeybindingContext.tsx](src/keybindings/KeybindingContext.tsx#L1-L100), [useKeybinding.ts](src/keybindings/useKeybinding.ts#L1-L197)

### Handler 注册机制

`useKeybinding` Hook 通过 `registerHandler` 将 handler 注册到上下文，返回注销函数。Effect 生命周期管理注册/注销，确保组件卸载时清理绑定。

**Handler 注册流程**：

```mermaid
sequenceDiagram
    participant Component
    participant useKeybinding
    participant KeybindingContext
    participant HandlerRegistry
    
    Component->>useKeybinding: useKeybinding('app:toggle', handler)
    useKeybinding->>KeybindingContext: registerHandler({action, context, handler})
    KeybindingContext->>HandlerRegistry: registry.set(action, Set<Handler>)
    
    Note over HandlerRegistry: Map<action, Set<HandlerRegistration>>
    
    KeybindingContext-->>useKeybinding: unregister 函数
    useKeybinding-->>Component: Effect cleanup
    
    Note over Component: 按键触发时
    
    Component->>KeybindingContext: input event
    KeybindingContext->>KeybindingContext: resolve(input, key, contexts)
    KeybindingContext->>HandlerRegistry: invokeAction(action)
    HandlerRegistry->>HandlerRegistry: 遍历 Set 执行 handler
```

`useKeybindings` 支持批量注册，减少 `useInput` 调用次数。所有 handler 在同一个输入回调中处理，通过结果类型统一管理传播控制。

Sources: [useKeybinding.ts](src/keybindings/useKeybinding.ts#L97-L197)

### 快捷键显示系统

`useShortcutDisplay` Hook 获取快捷键的可读显示文本（如 "Ctrl+T"），支持**平台适配**（macOS 显示 "⌃T"）。`KeyboardShortcutHint` 组件渲染提示文本，`ConfigurableShortcutHint` 显示可配置的快捷键。

**显示适配规则**：

| 平台 | Ctrl 显示 | Meta 显示 | Shift 显示 | 示例 |
|------|-----------|-----------|------------|------|
| macOS | ⌃ | ⌥ | ⇧ | ⌃⌥T |
| Linux/Windows | Ctrl | Alt | Shift | Ctrl+Alt+T |

默认绑定通过 `defaultBindings.ts` 定义，用户可通过 `loadUserBindings` 加载自定义配置。`reservedShortcuts` 列表保护系统快捷键（如 Ctrl+C）不被覆盖。

Sources: [useShortcutDisplay.ts](src/keybindings/useShortcutDisplay.ts), [defaultBindings.ts](src/keybindings/defaultBindings.ts)

## Dialog 对话框系统

`Dialog` 组件提供统一的对话框框架，处理**取消逻辑**、**退出提示**和**快捷键集成**。支持自定义标题、子标题和输入提示。

### Dialog 核心功能

Dialog 自动处理 **Ctrl+C/D** 双击退出和 **Escape/n** 取消快捷键。通过 `useExitOnCtrlCDWithKeybindings` 管理退出状态，显示"Press X again to exit"提示。

**Dialog Props 配置表**：

| Prop | 类型 | 默认值 | 功能说明 |
|------|------|--------|----------|
| title | ReactNode | 必需 | 对话框标题 |
| subtitle | ReactNode | undefined | 副标题（灰色显示） |
| color | keyof Theme | 'permission' | 主题颜色 |
| hideInputGuide | boolean | false | 隐藏输入提示 |
| hideBorder | boolean | false | 隐藏 Pane 边框 |
| inputGuide | function | undefined | 自定义输入提示渲染 |
| isCancelActive | boolean | true | 是否激活取消快捷键 |

`isCancelActive` 控制快捷键激活状态，嵌入文本编辑器时设为 `false`，让键盘事件传递到编辑器。Dialog 不处理内部输入的 Ctrl+C/D，依赖编辑器的自有逻辑。

Sources: [Dialog.tsx](src/components/design-system/Dialog.tsx#L1-L138), [useExitOnCtrlCDWithKeybindings.ts](src/hooks/useExitOnCtrlCDWithKeybindings.ts)

### Pane 容器组件

`Pane` 组件提供带边框的容器，支持**主题颜色**边框和**内边距**。Dialog 默认使用 `Pane` 包裹内容，`hideBorder` 时直接渲染内容无边框。

**Pane 渲染结构**：

```
┌─ title (color) ─────────────────┐
│                                 │
│  children content               │
│                                 │
│  [input guide - dim italic]     │
└─────────────────────────────────┘
```

边框颜色通过主题系统获取，支持 `permission`、`primary`、`secondary` 等预设颜色。内边距默认为 1，确保内容与边框有视觉间隔。

Sources: [Pane.tsx](src/components/design-system/Pane.tsx)

## 历史导航系统

`useArrowKeyHistory` Hook 实现上下键历史导航，支持**增量加载**和**草稿保存**。历史记录按**模式过滤**（bash 模式只显示 bash 历史）。

### 增量加载机制

历史记录通过**分块加载**（`HISTORY_CHUNK_SIZE = 10`）避免大量磁盘读取。`loadHistoryEntries` 函数合并并发请求，多个快速按键共享单次磁盘读取。

**加载优化策略**：

| 优化机制 | 实现方法 | 性能影响 |
|----------|----------|----------|
| 分块加载 | 每次加载 10 条 | 减少磁盘 I/O |
| 请求合并 | pendingLoad Promise | 快速按键共享读取 |
| 模式过滤 | getHistory(modeFilter) | 只加载匹配模式 |
| 缓存复用 | historyCache.current | 避免重复加载 |

`historyCache` 缓存已加载条目，`historyCacheModeFilter` 追踪过滤模式。模式变化时清空缓存，重新加载。

Sources: [useArrowKeyHistory.tsx](src/hooks/useArrowKeyHistory.tsx#L1-L200)

### 草稿保存逻辑

第一次 Up 键时保存当前输入为**草稿**（`lastShownHistoryEntry`），Down 键回到索引 0 时恢复草稿。草稿包含**输入文本**、**粘贴内容**和**模式**，确保完整状态恢复。

**草稿保存流程**：

```mermaid
sequenceDiagram
    participant User
    participant useArrowKeyHistory
    participant HistoryCache
    participant Draft
    
    User->>useArrowKeyHistory: 当前输入: "git commit"
    User->>useArrowKeyHistory: 第一次 Up 键
    
    useArrowKeyHistory->>Draft: 保存草稿 {text: "git commit", mode: "prompt"}
    useArrowKeyHistory->>HistoryCache: loadHistoryEntries(10)
    HistoryCache-->>useArrowKeyHistory: 返回历史条目
    
    useArrowKeyHistory->>User: 显示历史: "git push"
    
    Note over User: 浏览多条历史
    
    User->>useArrowKeyHistory: Down 键回到索引 0
    useArrowKeyHistory->>Draft: 读取草稿
    useArrowKeyHistory->>User: 恢复输入: "git commit"
```

Ref 同步追踪 `currentInput`、`pastedContents` 和 `currentMode`，确保草稿保存时使用最新值，避免 React 状态延迟。

Sources: [useArrowKeyHistory.tsx](src/hooks/useArrowKeyHistory.tsx#L200-L229)

### 搜索提示机制

浏览 2 条历史后，显示 **Ctrl+R 搜索提示**（`showSearchHint`），引导用户使用高级搜索。提示通过 Notification 系统显示，`hasShownSearchHintRef` 确保每会话只显示一次。

提示内容通过 `ConfigurableShortcutHint` 组件渲染，显示可配置的快捷键文本（默认 "Ctrl+R"）。`FOOTER_TEMPORARY_STATUS_TIMEOUT` 控制提示显示时长。

Sources: [useArrowKeyHistory.tsx](src/hooks/useArrowKeyHistory.tsx#L119-L143)

## 后续阅读建议

交互组件系统与其他模块紧密集成，建议按以下顺序深入学习：

1. **[Ink渲染器核心](14-inkxuan-ran-qi-he-xin)**：了解底层渲染机制和 Yoga 布局引擎，理解虚拟滚动的测量原理。

2. **[主题与样式系统](15-zhu-ti-yu-yang-shi-xi-tong)**：学习 Dialog、Pane 等组件的主题集成方式，理解颜色系统设计。

3. **[AppState架构设计](17-appstatejia-gou-she-ji)**：深入了解状态管理如何驱动交互组件更新，理解单向数据流实现。

4. **[命令注册与类型系统](9-ming-ling-zhu-ce-yu-lei-xing-xi-tong)**：学习命令补全的触发检测和参数模板生成机制。

5. **[React Hooks体系](18-react-hooksti-xi)**：全面了解 Hooks 设计模式和最佳实践，理解自定义 Hook 的组合逻辑。