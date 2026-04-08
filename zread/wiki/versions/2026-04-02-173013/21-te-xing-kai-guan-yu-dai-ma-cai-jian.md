Claude Code 采用了一套精密的特性控制系统，通过**编译时特性标志**实现代码裁剪，通过**运行时特性门控**实现动态配置切换，两者协同构建了灵活的功能发布与代码隔离机制。这种双轨设计使得代码库可以在单一源码树中维护多种发布版本，并在运行时根据用户属性、环境变量和实验分组动态调整行为。

## 编译时特性标志系统

编译时特性标志基于 Bun 的 `bun:bundle` 模块提供的 `feature()` 函数。该机制在打包阶段静态解析特性条件，当特性未启用时，相关代码分支会被完全移除，从而实现零运行时开销的代码裁剪。

```typescript
import { feature } from 'bun:bundle'

// 静态条件编译 - 未启用的代码在打包时被完全移除
const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null

// 动态模块加载保护 - 未启用的模块永远不会被加载
const teamMemPaths = feature('TEAMMEM')
  ? require('../memdir/teamMemPaths.js')
  : null
```

Sources: [main.tsx](src/main.tsx#L1-L50), [config.ts](src/utils/config.ts#L30-L37)

### 特性标志定义与分类

系统当前定义了 88 个特性标志，涵盖功能模块、实验性特性、平台适配等多个维度：

| 特性标志 | 功能描述 | 典型应用场景 |
|---------|---------|------------|
| `VOICE_MODE` | 语音输入模式 | 终端语音交互 |
| `BUDDY` | 伴侣精灵界面 | 可视化交互增强 |
| `TEAMMEM` | 团队记忆系统 | 多用户记忆共享 |
| `TRANSCRIPT_CLASSIFIER` | 对话分类器 | 自动模式决策 |
| `BASH_CLASSIFIER` | Bash 命令分类 | 权限自动审批 |
| `WEB_BROWSER_TOOL` | 网页浏览器工具 | 内嵌浏览器面板 |
| `MCP_SKILLS` | MCP 技能系统 | 外部技能集成 |
| `COORDINATOR_MODE` | 协调器模式 | 多智能体协调 |
| `ULTRAPLAN` | 超级规划模式 | 高级任务规划 |
| `DAEMON` | 守护进程模式 | 后台长期运行 |

完整的特性标志清单可通过代码库全局搜索 `feature('FLAG_NAME')` 模式获取，所有标志均以大写字母和下划线命名。

Sources: [commands.ts](src/commands.ts#L1-L50), [AgentTool.tsx](src/tools/AgentTool/AgentTool.tsx#L1-L50)

### 代码裁剪机制与效果

当 `feature('FLAG')` 返回 `false` 时，Bun 打包器会在编译时执行死代码消除：

```typescript
// 编译前
if (feature('TEAMMEM')) {
  return teamMemPaths!.getTeamMemEntrypoint()
}
return ''

// 编译后（TEAMMEM=false）
return ''
```

这种机制的优势在于：
- **零运行时开销**：条件判断在编译期完成，不存在运行时分支预测
- **完全隔离**：未启用特性的代码、依赖和资源不会被打包
- **类型安全**：TypeScript 编译器会根据特性标志进行类型收窄

实际应用案例：

```typescript
// 组件级别隔离
{feature('BUDDY') && companionVisible ? (
  <CompanionSprite />
) : null}

// 工具注册过滤
const mcpSkills = feature('MCP_SKILLS')
  ? mcpCommands.filter(cmd => cmd.type === 'prompt')
  : []

// 条件导入保护
const ccrAutoConnect = feature('CCR_AUTO_CONNECT')
  ? require('../bridge/bridgeEnabled.js')
  : null
```

Sources: [config.ts](src/utils/config.ts#L41-L44), [commands.ts](src/commands.ts)

## 运行时特性门控系统

运行时特性门控通过 **GrowthBook SDK** 实现，支持动态特性开关、A/B 测试和渐进式发布。与编译时标志不同，运行时门控允许在不重新打包的情况下调整特性状态。

### GrowthBook 架构设计

系统通过 `checkStatsigFeatureGate_CACHED_MAY_BE_STALE` 和 `getFeatureValue_CACHED_MAY_BE_STALE` 两类函数访问运行时特性：

```typescript
import { 
  checkStatsigFeatureGate_CACHED_MAY_BE_STALE,
  getFeatureValue_CACHED_MAY_BE_STALE 
} from 'src/services/analytics/growthbook.js'

// 布尔型特性门控
const strictToolsEnabled = checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_tool_pear')

// 配置型特性值
const config = getFeatureValue_CACHED_MAY_BE_STALE<{allowModels?: string[]}>(
  'tengu_auto_mode_config', 
  {}
)
```

Sources: [betas.ts](src/utils/betas.ts#L1-L50), [growthbook.ts](src/services/analytics/growthbook.ts#L200-L300)

### 特性值解析优先级

运行时特性的解析遵循严格的多级缓存优先级：

```mermaid
graph TD
    A[特性请求] --> B{环境变量覆盖?}
    B -->|是| C[返回环境变量值]
    B -->|否| D{用户配置覆盖?}
    D -->|是| E[返回配置值]
    D -->|否| F{内存缓存可用?}
    F -->|是| G[返回缓存值]
    F -->|否| H{磁盘缓存可用?}
    H -->|是| I[加载磁盘缓存]
    H -->|否| J[返回默认值]
    I --> G
    E --> G
    C --> G
```

具体实现逻辑：

```typescript
// 优先级1: 环境变量覆盖
const overrides = getEnvOverrides()
if (overrides !== null && feature in overrides) {
  return overrides[feature]
}

// 优先级2: 用户配置覆盖（仅限内部用户）
if (process.env.USER_TYPE === 'ant') {
  const configOverrides = getGlobalConfig().growthBookOverrides
  if (configOverrides?.[feature]) {
    return configOverrides[feature]
  }
}

// 优先级3: 内存缓存（远程评估结果）
if (remoteEvalFeatureValues.size > 0) {
  return remoteEvalFeatureValues.get(feature)
}

// 优先级4: 磁盘缓存
return getGlobalConfig().cachedGrowthBookFeatures?.[feature] ?? defaultValue
```

Sources: [growthbook.ts](src/services/analytics/growthbook.ts#L200-L260)

### 用户类型与特性隔离

系统通过 `process.env.USER_TYPE` 区分内部用户（`'ant'`）和外部用户，实现特性隔离：

```typescript
// 内部专属特性
if (process.env.USER_TYPE === 'ant') {
  // 仅内部用户可访问的配置覆盖
  if (CLI_INTERNAL_BETA_HEADER) {
    betaHeaders.push(CLI_INTERNAL_BETA_HEADER)
  }
}

// 内部 Beta 头注入
const antOptedIntoToolClearing =
  isEnvTruthy(process.env.USE_API_CONTEXT_MANAGEMENT) &&
  process.env.USER_TYPE === 'ant'
```

这种设计确保了内部测试特性不会意外泄露到生产环境，同时允许对内部用户开放实验性功能。

Sources: [betas.ts](src/utils/betas.ts#L210-L225), [betas.ts](src/utils/betas.ts#L300-L320)

## Beta 头管理系统

Beta 头是 Claude Code 与 Claude API 之间协商实验性特性的关键机制。系统通过精心设计的 Beta 头管理策略，在不同 API 提供商和模型之间安全地启用前沿特性。

### Beta 头定义与分类

系统定义了 14 个核心 Beta 头，涵盖从对话增强到工具优化等多个维度：

| Beta 头 | 功能 | 提供商限制 |
|--------|------|-----------|
| `claude-code-20250219` | Claude Code 核心特性 | 全平台 |
| `interleaved-thinking-2025-05-14` | 交错思维链 | Haiku 外全平台 |
| `context-1m-2025-08-07` | 1M 上下文 | 支持 1M 的模型 |
| `context-management-2025-06-27` | 上下文管理 | Claude 4+ |
| `structured-outputs-2025-12-15` | 结构化输出 | First Party |
| `tool-search-tool-2025-10-19` | 工具搜索 | Vertex/Bedrock |
| `advanced-tool-use-2025-11-20` | 高级工具使用 | First Party |
| `effort-2025-11-24` | 努力等级 | 全平台 |
| `token-efficient-tools-2026-03-28` | 令牌高效工具 | 内部测试 |
| `redact-thinking-2026-02-12` | 思维链重编 | First Party |

Sources: [betas.ts](src/constants/betas.ts#L1-L53)

### 动态 Beta 头组装策略

Beta 头的组装遵循模型能力、提供商限制和用户环境三重约束：

```typescript
export const getAllModelBetas = memoize((model: string): string[] => {
  const betaHeaders = []
  const provider = getAPIProvider()
  const includeFirstPartyOnlyBetas = shouldIncludeFirstPartyOnlyBetas()

  // 1. 基础能力协商
  if (!isHaiku) {
    betaHeaders.push(CLAUDE_CODE_20250219_BETA_HEADER)
  }

  // 2. 模型能力检测
  if (modelSupportsISP(model)) {
    betaHeaders.push(INTERLEAVED_THINKING_BETA_HEADER)
  }

  // 3. 提供商特定限制
  if (provider === 'vertex' && vertexModelSupportsWebSearch(model)) {
    betaHeaders.push(WEB_SEARCH_BETA_HEADER)
  }

  // 4. 实验性特性门控
  if (includeFirstPartyOnlyBetas && modelSupportsStructuredOutputs(model)) {
    betaHeaders.push(STRUCTURED_OUTPUTS_BETA_HEADER)
  }

  // 5. 环境变量注入
  if (process.env.ANTHROPIC_BETAS) {
    betaHeaders.push(...process.env.ANTHROPIC_BETAS.split(','))
  }

  return betaHeaders
})
```

Sources: [betas.ts](src/utils/betas.ts#L200-L300)

### Bedrock 特殊处理

由于 AWS Bedrock 对 Beta 头的支持存在限制，系统实施了特殊处理：

```typescript
// Bedrock 不支持的 Beta 头通过 extraBodyParams 传递
export const BEDROCK_EXTRA_PARAMS_HEADERS = new Set([
  INTERLEAVED_THINKING_BETA_HEADER,
  CONTEXT_1M_BETA_HEADER,
  TOOL_SEARCH_BETA_HEADER_3P,
])

// 分离 Beta 头
export const getModelBetas = memoize((model: string): string[] => {
  const modelBetas = getAllModelBetas(model)
  if (getAPIProvider() === 'bedrock') {
    return modelBetas.filter(b => !BEDROCK_EXTRA_PARAMS_HEADERS.has(b))
  }
  return modelBetas
})
```

Sources: [betas.ts](src/constants/betas.ts#L20-L27), [betas.ts](src/utils/betas.ts#L330-L345)

## 最佳实践与设计模式

### 条件编译模式

**模式1：模块懒加载**
```typescript
// 正确：延迟加载避免打包未使用模块
const voiceModule = feature('VOICE_MODE')
  ? require('./voice/index.js')
  : null

// 错误：会在打包时引入所有模块
import { voiceModule } from './voice/index.js'
```

**模式2：组件条件渲染**
```typescript
// 组件级别的特性隔离
{feature('BUDDY') && <CompanionSprite />}

// 避免在 JSX 外部创建未启用特性的对象
const companionConfig = feature('BUDDY')
  ? { visible: true, mode: 'narrow' }
  : null
```

**模式3：类型收窄**
```typescript
// TypeScript 会根据特性标志进行类型收窄
if (feature('TEAMMEM')) {
  // teamMemPaths 被收窄为非空类型
  return teamMemPaths!.getTeamMemEntrypoint()
}
```

Sources: [commands.ts](src/commands.ts), [config.ts](src/utils/config.ts#L30-L44)

### 运行时门控模式

**模式1：实验分组**
```typescript
const isEnabled = checkStatsigFeatureGate_CACHED_MAY_BE_STALE('experiment_name')
if (isEnabled) {
  // 实验组逻辑
}
```

**模式2：配置驱动**
```typescript
const config = getFeatureValue_CACHED_MAY_BE_STALE(
  'feature_config',
  { defaultValue: 'default' }
)
```

**模式3：用户类型过滤**
```typescript
const isInternalUser = process.env.USER_TYPE === 'ant'
if (isInternalUser && feature('INTERNAL_FEATURE')) {
  // 内部用户专属逻辑
}
```

Sources: [betas.ts](src/utils/betas.ts#L1-L50), [growthbook.ts](src/services/analytics/growthbook.ts#L200-L300)

### 调试与测试策略

**环境变量覆盖**
```bash
# 强制启用特性
CLAUDE_CODE_ENABLE_FEATURE_VOICE_MODE=1 claude

# 覆盖 Beta 头
ANTHROPIC_BETAS=experimental-feature-2025-01-01 claude

# 禁用实验性 Beta
CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1 claude
```

**配置文件覆盖**（仅内部用户）
```json
{
  "growthBookOverrides": {
    "tengu_tool_pear": true,
    "tengu_auto_mode_config": {
      "allowModels": ["claude-opus-4-6"]
    }
  }
}
```

Sources: [betas.ts](src/utils/betas.ts#L220-L240), [growthbook.ts](src/services/analytics/growthbook.ts#L220-L260)

## 架构演进与权衡

### 编译时 vs 运行时选择准则

| 维度 | 编译时标志 | 运行时门控 |
|------|----------|-----------|
| **性能** | 零运行时开销 | 缓存查找开销 |
| **灵活性** | 需重新打包 | 即时生效 |
| **适用场景** | 大型特性模块 | 参数微调 |
| **回滚速度** | 分钟级（需重新部署） | 秒级（远程配置更新） |
| **包体积影响** | 完全移除未使用代码 | 所有代码均打包 |

设计原则：
1. **大型特性模块**（如 `VOICE_MODE`、`BUDDY`）：使用编译时标志
2. **参数配置**（如模型选择、阈值调整）：使用运行时门控
3. **渐进式发布**：先用运行时门控验证，稳定后迁移到编译时标志
4. **内部测试特性**：编译时标志 + `USER_TYPE` 双重保护

Sources: [README.md](README.md#L180-L200)

### 未来演进方向

当前系统已展现出良好的扩展性，但仍存在优化空间：

1. **特性标志类型化**：将字符串标志迁移到枚举或常量，增强类型安全
2. **自动文档生成**：从代码中提取特性定义，生成特性清单文档
3. **依赖关系可视化**：构建特性依赖图，辅助发布决策
4. **A/B 实验自动化**：集成实验平台 API，自动分流和分析

这套特性控制系统使得 Claude Code 能够在保持代码库统一的同时，支持多样化的发布策略和用户群体，是现代 CLI 工具架构设计中的关键基础设施。