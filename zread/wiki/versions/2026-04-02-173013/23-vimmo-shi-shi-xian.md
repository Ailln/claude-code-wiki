Claude Code实现了完整的Vim编辑器模式，采用**类型驱动的有限状态机架构**。该实现的核心特点是：所有状态转换逻辑由TypeScript类型系统约束，编译器强制穷举所有状态分支，确保实现的正确性和可维护性。整体架构分为三层：类型定义层（状态机模型）、执行层（操作符与移动命令）、集成层（React组件与Hook）。

## 状态机架构设计

Vim模式的实现基于严格的有限状态机模型。状态机定义在类型层面，通过TypeScript的联合类型确保所有状态转换都有明确定义，编译器会在每个转换函数中强制处理所有状态分支。

**状态机类型定义**展示了两种顶级模式：INSERT模式追踪插入文本（用于点重复功能），NORMAL模式通过嵌套的CommandState状态机解析命令序列。

```mermaid
stateDiagram-v2
    [*] --> INSERT: 初始化
    INSERT --> NORMAL: Escape
    NORMAL --> INSERT: i/I/a/A/o/O
    
    state NORMAL {
        [*] --> idle
        idle --> count: [1-9]
        idle --> operator: [d/c/y]
        idle --> find: [fFtT]
        idle --> g: g
        idle --> replace: r
        idle --> indent: [><]
        
        count --> operator: [d/c/y]
        count --> find: [fFtT]
        count --> idle: motion
        
        operator --> operatorCount: [0-9]
        operator --> operatorFind: [fFtT]
        operator --> operatorTextObj: [ia]
        operator --> idle: motion
        
        operatorCount --> idle: motion
        operatorFind --> idle: char
        operatorTextObj --> idle: textObj
        find --> idle: char
        g --> idle: [g/j/k]
        replace --> idle: char
        indent --> idle: motion
    }
```

状态转换函数`transition()`通过模式匹配分发到具体的状态处理函数，每个状态有独立的转换逻辑。这种设计使得状态转换表可直接扫描阅读——要理解任何状态下会发生什么，只需查看对应的状态处理函数。

Sources: [types.ts](src/vim/types.ts#L1-L200), [transitions.ts](src/vim/transitions.ts#L1-L88)

## 核心状态转换逻辑

NORMAL模式下的命令解析采用**累积计数器**模式。用户输入数字前缀时，状态从idle转换到count，累积数字字符并限制最大值为10000。当输入操作符（d/c/y）时，状态转换到operator并携带计数器值，此时等待motion或文本对象。

**共享输入处理**函数`handleNormalInput()`统一处理idle和count状态下的输入，避免代码重复。该函数按优先级检查输入类型：操作符键 → 简单移动 → 查找命令 → 特殊命令。返回的`TransitionResult`包含可选的下一状态或执行函数，让调用者决定是否立即执行或继续等待输入。

```typescript
// 状态转换返回结构
type TransitionResult = {
  next?: CommandState      // 转换到新状态（继续等待输入）
  execute?: () => void     // 立即执行命令
}
```

**操作符输入处理**函数`handleOperatorInput()`解析操作符后的motion、查找命令或文本对象作用域。关键设计点：操作符支持双重计数（如`3d2w`删除6个单词），通过`operatorCount`状态累积第二个计数器，最终计数为两者乘积。

Sources: [transitions.ts](src/vim/transitions.ts#L90-L333)

## Cursor游标抽象与移动命令

Cursor类是Vim模式的基础设施，封装了文本缓冲区的位置计算、显示宽度测量、Unicode规范化等底层细节。所有Vim移动命令最终转换为Cursor方法调用。

**Unicode规范化流程**确保混合NFD/NFC输入不会破坏游标移动。文本进入MeasuredText时规范化为NFC，所有游标操作使用规范化后的文本和偏移量，显示层使用规范化后的wrappedLines。这解决了组合字符（如👨‍👩‍👧‍👦）被当作单个单元处理的问题。

**Vim单词边界检测**使用正则表达式`\p{L}\p{N}\p{M}_`匹配单词字符、数字、标记字符和下划线。单词移动通过三类字符判断：word字符、标点、空白。`nextVimWord()`跳过当前字符类，然后跳过空白，定位到下一个不同字符类的起始位置。`endOfVimWord()`和`prevVimWord()`采用类似逻辑但方向相反。

| 移动命令 | Cursor方法 | 语义 |
|---------|-----------|-----|
| w/W | `nextVimWord()` / `nextWORD()` | 下一个单词/WORD开头 |
| b/B | `prevVimWord()` / `prevWORD()` | 上一个单词/WORD开头 |
| e/E | `endOfVimWord()` / `endOfWORD()` | 当前单词/WORD结尾 |
| f/F/t/T | `findCharacter()` | 查找字符（正向/反向/到字符前） |

**查找命令实现**`findCharacter()`支持计数前缀（如`3fx`找第三个x）。关键参数：`type`区分方向和停止位置，`count`指定目标出现次数。返回找到的字符偏移量，失败返回null。

Sources: [Cursor.ts](src/utils/Cursor.ts#L658-L772), [Cursor.ts](src/utils/Cursor.ts#L1062-L1100), [motions.ts](src/vim/motions.ts#L1-L83)

## 操作符执行引擎

操作符执行采用**纯函数架构**——所有操作符函数接收`OperatorContext`并返回void，不产生副作用。上下文对象提供文本操作的完整接口：获取/设置文本、游标移动、寄存器操作、模式切换。

**操作符-移动组合**通过`executeOperatorMotion()`实现，计算游标起始位置到目标位置的文本范围，应用操作符逻辑。关键点：移动命令分为inclusive（包含目标字符，如e/E/$）和linewise（按行操作，如j/k/G），影响范围计算方式。

```typescript
// 操作符上下文接口
type OperatorContext = {
  cursor: Cursor                    // 当前游标位置
  text: string                      // 文本缓冲区
  setText: (text: string) => void   // 设置文本
  setOffset: (offset: number) => void // 设置游标
  enterInsert: (offset: number) => void // 进入INSERT模式
  getRegister: () => string         // 获取寄存器内容
  setRegister: (content: string, linewise: boolean) => void // 设置寄存器
  recordChange: (change: RecordedChange) => void // 记录变更
}
```

**行操作处理**`executeLineOp()`实现dd/cc/yy命令。关键逻辑：计算逻辑行起始位置（按换行符计数），处理文件末尾边界情况（删除最后一行时移除前导换行符），change操作用单个空行替换多行并进入插入模式。

**文本对象操作**`executeOperatorTextObj()`委托给`findTextObject()`函数，根据对象类型分发到不同的查找算法。单词对象使用字符类扫描，引用对象使用配对匹配，括号对象使用深度计数器匹配嵌套结构。

Sources: [operators.ts](src/vim/operators.ts#L1-L166), [textObjects.ts](src/vim/textObjects.ts#L1-L187)

## 文本对象边界检测

文本对象查找实现Vim的`iw/aw/i"/a(/i{/a{`等命令。边界检测算法分为三类：单词对象、引用对象、括号对象。

**单词对象检测**`findWordObject()`首先使用Grapheme Segmenter将文本预分段为字形簇数组，避免在组合字符中间切割。然后根据光标位置确定当前字符类（单词/标点/空白），扩展到同类字符边界。`inner`作用域返回纯单词，`around`作用域包含周围空白（优先右侧，其次左侧）。

**引用对象检测**`findQuoteObject()`在当前逻辑行中定位所有引号位置，按序配对（位置0与1配对，2与3配对）。检查光标是否落在配对区间内，返回内部或外部边界。这种配对策略确保嵌套引号正确匹配。

**括号对象检测**`findBracketObject()`使用双向扫描：向后扫描累积深度直到找到匹配的开括号，向前扫描累积深度直到找到匹配的闭括号。深度计数器确保正确处理嵌套结构。

| 文本对象 | 匹配规则 | inner/around差异 |
|---------|---------|----------------|
| w/W | 字符类边界 | around包含周围空白 |
| " ' ` | 配对引号 | around包含引号本身 |
| () [] {} | 嵌套深度匹配 | around包含括号 |

Sources: [textObjects.ts](src/vim/textObjects.ts#L38-L186)

## React集成层

`useVimInput` Hook连接React组件和Vim引擎，管理Vim状态、持久化寄存器、处理点重复功能。Hook返回`VimInputState`接口，包含文本内容、光标偏移、当前模式等信息。

**模式切换逻辑**：`switchToInsertMode()`重置Vim状态为INSERT模式，记录insertedText用于点重复；`switchToNormalMode()`记录最后变更（如果当前在INSERT模式且插入了文本），并将光标左移一位（Vim标准行为）。

**点重复功能**`replayLastChange()`根据`RecordedChange`类型重放操作。关键设计：`createOperatorContext()`接受`isReplay`参数，重放时不记录变更（避免递归记录）。支持的变更类型包括insert、operator、operatorFind、operatorTextObj、replace、x、toggleCase、indent、join、openLine。

**输入处理流程**`handleVimInput()`首先应用inputFilter（支持状态过滤器，如pill后的惰性空格），然后在INSERT模式传递给基础文本输入处理器，在NORMAL模式通过状态转换引擎处理。Escape键在INSERT模式切换到NORMAL模式并记录变更，在NORMAL模式取消当前命令。

```typescript
// 持久化状态（跨命令保持）
type PersistentState = {
  lastChange: RecordedChange | null    // 点重复记录
  lastFind: { type: FindType; char: string } | null // ; 和 , 重复
  register: string                     // 未命名寄存器
  registerIsLinewise: boolean          // 寄存器行模式标记
}
```

**箭头键映射**：在NORMAL模式下，箭头键自动映射到hjkl移动命令，除非在需要motion的状态（idle/count/operator/operatorCount）下使用。这确保用户可以用箭头键导航，同时不破坏命令解析。

Sources: [useVimInput.ts](src/hooks/useVimInput.ts#L1-L317), [VimTextInput.tsx](src/components/VimTextInput.tsx#L1-L140)

## 架构设计原则

**类型即文档**：状态机类型定义包含了状态转换图注释，阅读类型定义即可理解系统行为。TypeScript编译器强制所有状态转换函数处理所有状态分支，新增状态时编译器会报错指出所有未处理的转换。

**纯函数与副作用分离**：移动命令和操作符执行都是纯函数，接收输入状态返回新状态。副作用（更新React状态、记录变更）集中在`OperatorContext`回调中，使核心逻辑易于测试和推理。

**分层层级清晰**：
1. **类型层**（`types.ts`）：定义状态机、常量、工厂函数
2. **转换层**（`transitions.ts`）：状态转换表，命令解析
3. **执行层**（`operators.ts`, `motions.ts`, `textObjects.ts`）：操作符、移动、文本对象
4. **集成层**（`useVimInput.ts`, `VimTextInput.tsx`）：React Hook和组件

这种分层使每层职责明确，修改一层不影响其他层。例如，添加新的移动命令只需在`motions.ts`和`types.ts`的`SIMPLE_MOTIONS`集合中添加；添加新操作符需在`operators.ts`实现执行逻辑，在`transitions.ts`添加状态转换。