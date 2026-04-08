环境诊断工具（`/doctor` 命令）是 Claude Code 提供的系统健康检查工具，用于诊断和验证安装状态、配置问题、上下文使用情况等关键运行环境信息。该工具通过全面的检查帮助开发者快速定位配置错误、性能瓶颈和潜在的运行问题。

Sources: [index.ts](src/commands/doctor/index.ts#L1-L13), [doctor.tsx](src/commands/doctor/doctor.tsx#L1-L7)

## 核心架构

环境诊断系统采用分层检测架构，从安装验证到运行时上下文分析，层层递进地收集诊断信息：

```mermaid
graph TB
    A["/doctor 命令入口"] --> B["Doctor.tsx 屏幕"]
    B --> C["安装诊断<br/>doctorDiagnostic.ts"]
    B --> D["上下文警告<br/>doctorContextWarnings.ts"]
    B --> E["沙箱状态<br/>SandboxDoctorSection"]
    B --> F["配置验证<br/>ValidationErrorsList"]
    
    C --> C1["安装类型检测"]
    C --> C2["多实例检测"]
    C --> C3["配置问题检测"]
    C --> C4["Ripgrep 状态"]
    
    D --> D1["CLAUDE.md 文件检查"]
    D --> D2["Agent 描述检查"]
    D --> D3["MCP 工具检查"]
    D --> D4["权限规则检查"]
    
    E --> E1["依赖检测"]
    E --> E2["沙箱状态"]
    
    F --> F1["MCP 配置解析"]
    F --> F2["键绑定验证"]
    F --> F3["环境变量验证"]
    F --> F4["插件错误"]
    F --> F5["设置验证"]
```

Sources: [Doctor.tsx](src/screens/Doctor.tsx#L1-L200), [doctorDiagnostic.ts](src/utils/doctorDiagnostic.ts#L1-L200)

## 安装诊断系统

### 安装类型检测

诊断工具首先识别当前运行的安装类型，这是后续所有诊断逻辑的基础：

| 安装类型 | 说明 | 检测方法 |
|---------|------|---------|
| `npm-global` | 全局 npm 安装 | 检查标准 npm 全局路径 |
| `npm-local` | 本地 npm 安装 | 检查 `~/.claude/local` 路径 |
| `native` | 原生编译安装 | 检查 bundled mode 标志 |
| `package-manager` | 包管理器安装 | 检测 Homebrew、winget、mise 等 |
| `development` | 开发模式 | `NODE_ENV === 'development'` |

检测逻辑通过检查进程执行路径、环境变量和包管理器签名来确定安装类型。系统会区分原生安装（通过 `claude install` 安装的可执行文件）与 npm 安装，因为它们的更新机制和权限模型完全不同。

Sources: [doctorDiagnostic.ts](src/utils/doctorDiagnostic.ts#L48-L120)

### 多实例检测与冲突警告

当系统中存在多个 Claude Code 安装时，诊断工具会报告所有检测到的实例：

```mermaid
flowchart LR
    A[开始检测] --> B{检查本地安装}
    B --> C[~/.claude/local]
    A --> D{检查 npm 全局}
    D --> E[npm prefix/bin/claude]
    A --> F{检查原生安装}
    F --> G[~/.local/bin/claude]
    A --> H{检测包管理器}
    H --> I[Homebrew/winget 等]
    C --> J[汇总所有实例]
    E --> J
    G --> J
    I --> J
    J --> K{实例数量 > 1?}
    K -->|是| L[发出警告]
    K -->|否| M[继续诊断]
```

系统会检测以下位置的安装：
- **npm 本地安装**：`~/.claude/local` 目录
- **npm 全局安装**：通过 `npm config get prefix` 获取全局路径
- **原生安装**：`~/.local/bin/claude` 可执行文件
- **包管理器安装**：检测 Homebrew、winget、mise、asdf、pacman、deb、rpm、apk 等包管理器签名

Sources: [doctorDiagnostic.ts](src/utils/doctorDiagnostic.ts#L123-L218)

### 配置问题检测

诊断工具会针对不同的安装类型检测特定的配置问题：

**PATH 配置检测**：对于原生安装，系统检查 `~/.local/bin` 是否在 PATH 环境变量中。如果缺失，会根据操作系统类型提供不同的修复建议——Unix 系统建议修改 shell 配置文件（如 `.zshrc`、`.bashrc`），Windows 系统则提供系统属性路径设置指导。

**安装方法配置一致性**：检查 `config.installMethod` 是否与实际安装类型匹配。例如，运行原生安装但配置中记录的是 `npm-local`，系统会建议运行 `claude install` 更新配置。

**遗留安装清理**：当检测到原生安装与 npm 安装并存时，会提示用户卸载不需要的 npm 全局包或删除孤立目录，避免命令冲突。

Sources: [doctorDiagnostic.ts](src/utils/doctorDiagnostic.ts#L219-L356)

### 搜索工具状态

Ripgrep 是 Claude Code 的核心搜索依赖，诊断工具会检查其工作状态：

| 模式 | 描述 | 触发条件 |
|-----|------|---------|
| `system` | 系统安装的 rg | `USE_BUILTIN_RIPGREP` 为假且系统 PATH 中有 rg |
| `builtin` | 内置供应商版本 | 非 bundled mode，使用 `vendor/ripgrep` 目录下的二进制 |
| `embedded` | 嵌入式编译 | bundled mode，通过 argv0 调用 |

诊断界面显示搜索状态为 "OK" 或 "Not working"，并在括号中注明具体来源（bundled/vendor/系统路径）。如果用户设置了 `USE_BUILTIN_RIPGREP=false` 但系统未安装 rg，工具会自动回退到内置版本。

Sources: [ripgrep.ts](src/utils/ripgrep.ts#L1-L100), [doctorDiagnostic.ts](src/utils/doctorDiagnostic.ts#L590-L600)

## 上下文警告系统

### CLAUDE.md 文件大小检查

CLAUDE.md 文件是项目级记忆文件，会被注入到每次对话的上下文中。诊断工具会检测所有 CLAUDE.md 文件（包括项目级和用户级），并标记超过 40,000 字符的大文件：

当检测到大文件时，系统会：
1. 列出所有超过阈值的文件及其字符数
2. 按文件大小降序排列
3. 提供明确的警告信息，指出这些文件会占用大量上下文空间

Sources: [doctorContextWarnings.ts](src/utils/doctorContextWarnings.ts#L31-L70)

### Agent 描述 Token 检查

自定义 Agent 的 `whenToUse` 描述会被加载到系统提示中。诊断工具会估算所有活跃 Agent 的描述 token 总数：

阈值设置为 15,000 tokens（约 60,000 字符）。超过阈值时，系统会：
- 显示总 token 估算值
- 列出 token 占用最多的前 5 个 Agent
- 标注剩余未显示的 Agent 数量

这帮助开发者识别可能拖慢启动速度或占用上下文空间的过度详细的 Agent 定义。

Sources: [doctorContextWarnings.ts](src/utils/doctorContextWarnings.ts#L72-L115)

### MCP 工具上下文检查

MCP (Model Context Protocol) 服务器提供的工具描述会占用大量上下文空间。诊断工具会：

1. 统计所有 MCP 工具的 token 占用
2. 按服务器分组显示工具数量和 token 占用
3. 按占用大小降序排列服务器列表
4. 对超过 25,000 tokens 的 MCP 工具集发出警告

```mermaid
pie title MCP 工具 Token 阈值分布
    "安全区域" : 25000
    "警告阈值" : 10000
```

由于 MCP 连接是异步建立的，doctor 命令运行时可能无法检测到所有工具。如果 token 计数失败，系统会回退到基于字符数的估算方法。

Sources: [doctorContextWarnings.ts](src/utils/doctorContextWarnings.ts#L117-L200)

### 不可达权限规则检测

权限规则可能因定义顺序或优先级导致某些规则永远不会被执行。诊断工具会检测这类"影子规则"：

检测场景包括：
- **特定允许规则被全局询问规则覆盖**：例如先定义了 "所有 bash 命令需要询问"，后定义的 "允许 npm install" 规则将不可达
- **沙箱自动允许与手动规则的冲突**：当沙箱自动允许已启用，手动定义的 bash 权限规则可能被忽略

诊断结果会显示不可达规则的数量、具体规则内容以及修复建议。

Sources: [doctorContextWarnings.ts](src/utils/doctorContextWarnings.ts#L218-L266)

## 配置验证系统

### MCP 配置解析诊断

MCP 服务器配置文件可能存在语法错误或无效配置。诊断工具会检查四个配置作用域：

| 作用域 | 配置路径 |
|-------|---------|
| User | `~/.config/claude/mcp.json` |
| Project | `<project>/.claude/mcp.json` |
| Local | `<project>/.claude/mcp.local.json` |
| Enterprise | 企业管理配置路径 |

对于每个作用域，系统会显示：
- **解析错误**（红色标记）：配置文件无法正确解析
- **警告**（黄色标记）：配置有效但存在潜在问题
- 服务器名称（如果错误与特定 MCP 服务器相关）
- 配置文件具体路径

Sources: [McpParsingWarnings.tsx](src/components/mcp/McpParsingWarnings.tsx#L1-L150)

### 键绑定配置验证

当键绑定自定义功能启用时，诊断工具会验证键绑定配置文件的有效性：

检查内容包括：
- 快捷键格式是否正确
- 是否存在重复绑定
- 是否引用了不存在的命令
- 是否使用了保留的快捷键

验证结果分为错误（阻止配置加载）和警告（可加载但不推荐）两个级别。每个问题都会提供具体的修复建议。

Sources: [KeybindingWarnings.tsx](src/components/KeybindingWarnings.tsx#L1-L55)

### 环境变量验证

某些环境变量接受整数值但有上限约束。诊断工具会验证这些变量：

| 变量名 | 默认值 | 上限 |
|-------|-------|------|
| `BASH_MAX_OUTPUT_LENGTH` | 32,000 | 10,000,000 |
| `TASK_MAX_OUTPUT_LENGTH` | 32,000 | 10,000,000 |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | 模型默认 | 模型上限 |

验证结果分为三种状态：
- **valid**：值有效或未设置（使用默认值）
- **capped**：值超过上限，已被限制到上限值
- **invalid**：值无法解析为正整数，使用默认值

Sources: [envValidation.ts](src/utils/envValidation.ts#L1-L39), [Doctor.tsx](src/screens/Doctor.tsx#L75-L85)

### 设置验证错误

诊断工具会汇总所有设置验证错误，按配置文件分组显示：

错误显示采用树形结构，将扁平的路径（如 `mcpServers.github.command`）转换为嵌套层级显示。如果错误包含无效值，会在对应节点显示实际值；如果错误包含修复建议或文档链接，会在错误下方显示额外信息。

Sources: [ValidationErrorsList.tsx](src/components/ValidationErrorsList.tsx#L1-L80)

## 沙箱依赖检查

对于支持沙箱功能的平台，诊断工具会检查沙箱依赖的完整性：

```mermaid
flowchart TD
    A[沙箱诊断] --> B{平台支持?}
    B -->|否| C[不显示]
    B -->|是| D{设置中启用?}
    D -->|否| C
    D -->|是| E[检查依赖]
    E --> F{有错误?}
    F -->|是| G[显示缺失依赖]
    F -->|否| H{有警告?}
    H -->|否| C
    H -->|是| I[显示警告]
    G --> J[提示运行 /sandbox]
```

检查内容包括：
- **错误**：沙箱运行所需的核心依赖缺失，沙箱无法启用
- **警告**：可选功能依赖缺失，部分功能受限

如果存在错误，会提示用户运行 `/sandbox` 命令获取安装指导。

Sources: [SandboxDoctorSection.tsx](src/components/sandbox/SandboxDoctorSection.tsx#L1-L46)

## 插件与 Agent 错误报告

### 插件加载错误

插件系统在加载过程中可能遇到各种错误。诊断工具会报告所有插件错误：

每条错误信息包含：
- 错误来源（内置或插件名称）
- 具体错误消息
- 错误总数

这帮助开发者快速定位是哪个插件导致了问题，便于禁用或修复。

Sources: [Doctor.tsx](src/screens/Doctor.tsx#L160-L167)

### Agent 解析错误

自定义 Agent 定义文件（位于 `~/.claude/agents/` 或 `<project>/.claude/agents/`）可能因语法错误或格式问题无法加载。诊断工具会：

1. 检查用户级和项目级 Agent 目录是否存在
2. 报告所有解析失败的文件
3. 显示每个失败文件的路径和具体错误

常见的 Agent 解析错误包括：
- YAML/JSON 语法错误
- 缺少必需字段（如 `agentType`、`whenToUse`）
- 无效的字段类型

Sources: [Doctor.tsx](src/screens/Doctor.tsx#L153-L159)

## 版本锁状态

对于启用 PID 锁定机制的安装，诊断工具会显示版本锁状态：

```mermaid
stateDiagram-v2
    [*] --> 锁定启用
    锁定启用 --> 清理陈旧锁
    清理陈旧锁 --> 显示活动锁
    显示活动锁 --> [*]: 无锁
    显示活动锁 --> [*]: 有运行中进程
    显示活动锁 --> [*]: 有陈旧进程
```

显示内容包括：
- 清理的陈旧锁数量（进程已终止但锁文件未删除）
- 当前活动锁列表，包含：
  - 版本号
  - 进程 PID
  - 进程状态（running 或 stale）

陈旧锁可能表示异常终止的进程，帮助用户识别潜在的版本冲突。

Sources: [Doctor.tsx](src/screens/Doctor.tsx#L99-L119)

## 使用方式

### 命令调用

```bash
/doctor
```

命令执行后会立即开始诊断，显示一个加载提示"Checking installation status…"。诊断完成后，所有结果按类别组织显示。

Sources: [index.ts](src/commands/doctor/index.ts#L5-L8)

### 禁用诊断命令

在特殊环境（如 HFI 环境）中，可以通过设置环境变量禁用诊断命令：

```bash
DISABLE_DOCTOR_COMMAND=1
```

此设置会完全隐藏 `/doctor` 命令，使其无法被调用。

Sources: [index.ts](src/commands/doctor/index.ts#L6)

## 阅读建议

完成环境诊断学习后，建议继续阅读：

- **[整体架构概览](4-zheng-ti-jia-gou-gai-lan)**：了解 Doctor 命令在整个系统架构中的位置
- **[命令注册与类型系统](9-ming-ling-zhu-ce-yu-lei-xing-xi-tong)**：深入理解 `/doctor` 命令的注册机制
- **[MCP协议集成](12-mcpxie-yi-ji-cheng)**：理解 MCP 配置诊断的完整上下文