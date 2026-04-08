Claude Code 的命令系统采用三层架构：**类型定义层**、**注册中心层**和**执行层**。该架构支持三种命令类型（`prompt`、`local`、`local-jsx`），实现了从静态声明到动态加载的完整生命周期管理，并通过多源加载机制整合内置命令、技能、插件和 MCP 扩展。

## 核心类型系统

命令类型系统定义在 `src/types/command.ts` 中，采用 TypeScript 联合类型构建可扩展的命令模型。**Command** 类型是整个系统的核心抽象，它通过交叉类型将基础元数据与三种执行策略组合：

```typescript
export type Command = CommandBase & (PromptCommand | LocalCommand | LocalJSXCommand)
```

**CommandBase** 定义所有命令共享的元数据字段：`name`（命令名称）、`description`（描述文本）、`aliases`（别名列表）、`isHidden`（是否隐藏）、`isEnabled`（启用条件函数）、`availability`（认证环境限制）等。其中 `availability` 字段支持细粒度的访问控制，例如 `['claude-ai', 'console']` 表示仅对 claude.ai 订阅用户和直接 API 密钥用户可见，从而将第三方服务用户（Bedrock/Vertex）排除在外。
Sources: [command.ts](src/types/command.ts#L158-L170) [command.ts](src/types/command.ts#L71-L92)

三种命令类型体现不同的执行模式和生命周期：

**PromptCommand** 代表"提示词命令"，其核心职责是生成发送给 AI 模型的内容块。它通过 `getPromptForCommand` 异步函数接收用户参数和上下文，返回 `ContentBlockParam[]` 数组。该类型支持"内联执行"（context: 'inline'）和"子代理执行"（context: 'fork'）两种模式，后者会在独立上下文中运行技能以避免污染主对话。`allowedTools` 字段可限制命令可用的工具集，`effort` 字段指定推理努力级别，`hooks` 字段注册命令触发时的钩子函数。

**LocalCommand** 代表"本地命令"，直接在本地执行而不涉及 AI 模型交互。它返回 `LocalCommandResult` 类型，可以是文本输出（`{ type: 'text', value: string }`）、压缩操作（`{ type: 'compact', compactionResult: CompactionResult }`）或跳过标记（`{ type: 'skip' }`）。`/compact` 命令就是典型的本地命令，它压缩对话历史以释放上下文空间。

**LocalJSXCommand** 代表"本地 JSX 命令"，用于需要渲染 React 组件的交互式命令。它通过 `LocalJSXCommandCall` 函数返回 React 节点，支持复杂的终端 UI 交互。`/config`、`/help` 等命令都采用此类型。
Sources: [command.ts](src/types/command.ts#L32-L62) [command.ts](src/types/command.ts#L62-L77) [command.ts](src/types/command.ts#L125-L148)

命令注册采用**延迟加载**模式以优化启动性能。每个命令模块仅导出元数据对象，实际的实现代码通过动态 `import()` 按需加载。例如 `/help` 命令的注册如下：

```typescript
const help = {
  type: 'local-jsx',
  name: 'help',
  description: 'Show help and available commands',
  load: () => import('./help.js'),
} satisfies Command
```

这种设计将命令定义与实现解耦，使得初始化时无需加载所有命令的依赖代码。对于条件性命令，`isEnabled` 函数在运行时决定命令是否可用，例如 `/doctor` 命令通过环境变量控制启用状态：
Sources: [help/index.ts](src/commands/help/index.ts#L1-L11) [doctor/index.ts](src/commands/doctor/index.ts#L1-L13)

```typescript
const doctor: Command = {
  name: 'doctor',
  description: 'Diagnose and verify your Claude Code installation and settings',
  isEnabled: () => !isEnvTruthy(process.env.DISABLE_DOCTOR_COMMAND),
  type: 'local-jsx',
  load: () => import('./doctor.js'),
}
```

## 注册中心架构

命令注册中心位于 `src/commands.ts`，通过**多源聚合**和**层级过滤**构建最终命令列表。注册中心的核心数据结构是 `COMMANDS` 备忘录函数，它返回内置命令数组：

```typescript
const COMMANDS = memoize((): Command[] => [
  addDir, advisor, agents, branch, btw, chrome, clear, color, compact, config, ...
])
```

备忘录模式确保命令列表只计算一次，同时条件性命令（如 `bridge`、`voiceCommand`）通过特性开关在数组构造时动态加入：
Sources: [commands.ts](src/commands.ts#L263-L329) [commands.ts](src/commands.ts#L118-L197)

```typescript
const bridge = feature('BRIDGE_MODE')
  ? require('./commands/bridge/index.js').default
  : null

const COMMANDS = memoize((): Command[] => [
  // ... 静态命令
  ...(bridge ? [bridge] : []),
  ...(voiceCommand ? [voiceCommand] : []),
])
```

**loadAllCommands** 函数实现多源加载逻辑，按优先级合并五种命令来源：bundled skills（内置技能）、builtin plugin skills（内置插件技能）、skill directory commands（项目技能文件）、plugin commands/skills（外部插件）、workflow commands（工作流脚本）、内置命令。这种层级确保用户自定义命令能够覆盖内置实现：

```typescript
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const [skills, plugins, workflows] = await Promise.all([...])
  return [
    ...bundledSkills,
    ...builtinPluginSkills,
    ...skillDirCommands,
    ...workflowCommands,
    ...pluginCommands,
    ...pluginSkills,
    ...COMMANDS(),
  ]
})
```

**getCommands** 导出函数应用双层过滤：首先通过 `meetsAvailabilityRequirement` 检查认证环境匹配（如 claude.ai 订阅状态），然后执行 `isCommandEnabled` 运行时检查（如特性开关状态）。这种设计支持动态认证状态变化，例如用户执行 `/login` 后命令列表会立即更新：
Sources: [commands.ts](src/commands.ts#L461-L506) [commands.ts](src/commands.ts#L403-L459)

```typescript
export async function getCommands(cwd: string): Promise<Command[]> {
  const allCommands = await loadAllCommands(cwd)
  const dynamicSkills = getDynamicSkills()
  
  return allCommands.filter(
    _ => meetsAvailabilityRequirement(_) && isCommandEnabled(_)
  )
}
```

**命令缓存管理**提供细粒度失效策略。`clearCommandMemoizationCaches` 仅清除命令列表缓存（用于特性开关刷新），而 `clearCommandsCache` 同时清除插件和技能缓存（用于文件变更）。`useSkillsChange` Hook 监听两种变更事件：文件监视器触发的完整重载，以及 GrowthBook 特性刷新触发的部分重载：
Sources: [commands.ts](src/commands.ts#L536-L559) [useSkillsChange.ts](src/hooks/useSkillsChange.ts#L1-L63)

```typescript
export function useSkillsChange(
  cwd: string | undefined,
  onCommandsChange: (commands: Command[]) => void,
): void {
  useEffect(() => skillChangeDetector.subscribe(handleChange), [handleChange])
  useEffect(() => onGrowthBookRefresh(handleGrowthBookRefresh), [handleGrowthBookRefresh])
}
```

## 命令执行生命周期

命令执行流程从用户输入解析开始。`parseSlashCommand` 函数将输入字符串分解为命令名称和参数，同时识别 MCP 命令格式（如 `/mcp:tool (MCP) args`）：
Sources: [slashCommandParsing.ts](src/utils/slashCommandParsing.ts#L1-L61)

```typescript
export function parseSlashCommand(input: string): ParsedSlashCommand | null {
  const trimmedInput = input.trim()
  if (!trimmedInput.startsWith('/')) return null
  
  const withoutSlash = trimmedInput.slice(1)
  const words = withoutSlash.split(' ')
  
  let commandName = words[0]
  let isMcp = words[1] === '(MCP)'
  let argsStartIndex = isMcp ? 2 : 1
  
  return {
    commandName,
    args: words.slice(argsStartIndex).join(' '),
    isMcp,
  }
}
```

**命令查找和验证**通过 `findCommand` 函数完成，它支持别名解析和精确匹配。命令建议系统使用 Fuse.js 进行模糊搜索，索引字段包括命令名称、名称分段、别名和描述，并设置不同的权重（名称权重 3，别名权重 2，描述权重 0.5）：
Sources: [commandSuggestions.ts](src/utils/suggestions/commandSuggestions.ts#L1-L150)

```typescript
const fuse = new Fuse(commandData, {
  includeScore: true,
  threshold: 0.3,
  location: 0,
  distance: 100,
  keys: [
    { name: 'commandName', weight: 3 },
    { name: 'partKey', weight: 2 },
    { name: 'aliasKey', weight: 2 },
    { name: 'descriptionKey', weight: 0.5 },
  ],
})
```

**执行分发器**在 `processSlashCommand` 中实现，根据命令类型路由到不同处理路径：

1. **PromptCommand 路径**：检查 `context` 字段决定执行模式。`'fork'` 模式创建独立子代理，通过 `prepareForkedCommandContext` 构建隔离上下文；`'inline'` 模式直接调用 `getPromptForCommand` 生成内容块并注入当前对话。对于 forked 命令，系统会在后台启动子代理并异步返回结果，避免阻塞用户输入。

2. **LocalCommand 路径**：调用 `load()` 动态导入实现模块，执行 `call(args, context)` 函数，根据返回类型处理结果。`compact` 类型触发对话压缩流程，`text` 类型显示文本输出，`skip` 类型静默处理。

3. **LocalJSXCommand 路径**：调用 `load()` 导入 JSX 组件模块，执行 `call(onDone, context, args)` 函数，返回 React 节点并通过 Ink 框架渲染终端 UI。`onDone` 回调支持命令完成后触发后续操作，如刷新消息列表或启动查询。

Sources: [processSlashCommand.tsx](src/utils/processUserInput/processSlashCommand.tsx#L1-L100) [compact.ts](src/commands/compact/compact.ts#L22-L200)

命令生命周期通知通过 `notifyCommandLifecycle` 函数实现，支持外部监听器订阅命令的开始和完成事件。这种设计使得性能监控、日志记录等功能可以非侵入式地集成：
Sources: [commandLifecycle.ts](src/utils/commandLifecycle.ts#L1-L22)

```typescript
export function notifyCommandLifecycle(
  uuid: string,
  state: CommandLifecycleState,
): void {
  listener?.(uuid, state)
}
```

## 扩展机制与多源整合

**技能系统**通过 `loadSkillsDir.ts` 实现文件系统扫描和 frontmatter 解析。技能文件支持 YAML frontmatter 定义元数据（`name`、`description`、`allowedTools` 等），内容主体作为提示词模板。`estimateSkillFrontmatterTokens` 函数仅计算 frontmatter 的 token 估算值，避免加载完整内容：
Sources: [loadSkillsDir.ts](src/skills/loadSkillsDir.ts#L1-L150)

```typescript
export function estimateSkillFrontmatterTokens(skill: Command): number {
  const frontmatterText = [skill.name, skill.description, skill.whenToUse]
    .filter(Boolean)
    .join(' ')
  return roughTokenCountEstimation(frontmatterText)
}
```

**捆绑技能**（Bundled Skills）通过 `registerBundledSkill` 函数以编程方式注册，这些技能编译到 CLI 二进制文件中，对所有用户可用。技能可以声明 `files` 字段，首次调用时自动提取到磁盘供模型读取：
Sources: [bundledSkills.ts](src/skills/bundledSkills.ts#L1-L100)

```typescript
export function registerBundledSkill(definition: BundledSkillDefinition): void {
  const command: Command = {
    type: 'prompt',
    name: definition.name,
    description: definition.description,
    source: 'bundled',
    loadedFrom: 'bundled',
    getPromptForCommand: definition.getPromptForCommand,
    // ...
  }
  bundledSkills.push(command)
}
```

**插件命令加载器**在 `loadPluginCommands.ts` 中实现递归目录扫描，支持命名空间层级（如 `plugin:namespace:command`）。插件技能文件（`SKILL.md`）使用父目录名作为命令名，支持变量替换和 Shell 命令执行：
Sources: [loadPluginCommands.ts](src/utils/plugins/loadPluginCommands.ts#L1-L100)

```typescript
function getCommandNameFromFile(
  filePath: string,
  baseDir: string,
  pluginName: string,
): string {
  const isSkill = isSkillFile(filePath)
  
  if (isSkill) {
    const skillDirectory = dirname(filePath)
    const commandBaseName = basename(skillDirectory)
    // 构建命名空间：plugin:namespace:command
    return namespace
      ? `${pluginName}:${namespace}:${commandBaseName}`
      : `${pluginName}:${commandBaseName}`
  }
}
```

**动态技能发现**机制允许在运行时添加技能而不重新扫描磁盘。`getDynamicSkills` 函数返回文件操作期间发现的技能，通过 `clearCommandMemoizationCaches` 失效缓存后，新技能会插入到内置命令之前的位置。这种设计支持上下文感知的技能推荐：
Sources: [commands.ts](src/commands.ts#L508-L534)

```typescript
export async function getCommands(cwd: string): Promise<Command[]> {
  const dynamicSkills = getDynamicSkills()
  const insertIndex = baseCommands.findIndex(c => builtInNames.has(c.name))
  
  return [
    ...baseCommands.slice(0, insertIndex),
    ...uniqueDynamicSkills,
    ...baseCommands.slice(insertIndex),
  ]
}
```

**命令可用性过滤**通过 `meetsAvailabilityRequirement` 实现细粒度访问控制。该函数在 `isEnabled` 检查之前运行，确保即使特性开关启用，不满足认证环境的命令仍然隐藏。例如 `claude-ai` 可用性要求检查 `isClaudeAISubscriber()`，`console` 可用性要求验证用户使用原生 API 端点而非第三方代理：
Sources: [commands.ts](src/commands.ts#L403-L437)

```typescript
export function meetsAvailabilityRequirement(cmd: Command): boolean {
  if (!cmd.availability) return true
  
  for (const a of cmd.availability) {
    switch (a) {
      case 'claude-ai':
        if (isClaudeAISubscriber()) return true
        break
      case 'console':
        if (!isClaudeAISubscriber() && 
            !isUsing3PServices() && 
            isFirstPartyAnthropicBaseUrl())
          return true
        break
    }
  }
  return false
}
```

命令注册系统通过类型安全的架构设计、延迟加载优化、多源聚合机制和细粒度过滤策略，实现了从简单内置命令到复杂插件技能的无缝扩展，为 Claude Code 的交互式命令系统提供了坚实的工程基础。