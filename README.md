# Claude Code 源码解读

基于 [ZRead CLI](https://zread.ai/cli) 生成的 [Claude Code](https://github.com/anthropics/claude-code) 源码深度解读文档，涵盖 23 个专题，从入门指南到高级特性，系统性地剖析了 Claude Code 的架构设计与实现细节。

## 文档目录

### 入门指南

| # | 标题 | 难度 |
|---|------|------|
| 1 | 项目概述 | Beginner |
| 2 | 快速上手 | Beginner |
| 3 | 环境诊断工具 | Beginner |

### 深度解析

| # | 标题 | 分组 | 难度 |
|---|------|------|------|
| 4 | 整体架构概览 | - | Intermediate |
| 5 | QueryEngine 核心引擎 | - | Intermediate |
| 6 | 工具定义与注册机制 | 工具系统架构 | Intermediate |
| 7 | 权限控制模型 | 工具系统架构 | Intermediate |
| 8 | 工具实现最佳实践 | 工具系统架构 | Advanced |
| 9 | 命令注册与类型系统 | 命令系统设计 | Intermediate |
| 10 | 常用命令解析 | 命令系统设计 | Intermediate |
| 11 | API 客户端与认证流程 | 服务层集成 | Intermediate |
| 12 | MCP 协议集成 | 服务层集成 | Intermediate |
| 13 | 上下文压缩服务 | 服务层集成 | Intermediate |
| 14 | Ink 渲染器核心 | 终端 UI 框架 | Intermediate |
| 15 | 主题与样式系统 | 终端 UI 框架 | Intermediate |
| 16 | 关键交互组件 | 终端 UI 框架 | Intermediate |
| 17 | AppState 架构设计 | 状态管理 | Intermediate |
| 18 | React Hooks 体系 | 状态管理 | Intermediate |
| 19 | 远程控制主循环 | Bridge 通信架构 | Advanced |
| 20 | 会话管理与 JWT 认证 | Bridge 通信架构 | Advanced |
| 21 | 特性开关与代码裁剪 | 高级特性 | Advanced |
| 22 | 多智能体协作模式 | 高级特性 | Advanced |
| 23 | Vim 模式实现 | 高级特性 | Advanced |

## 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/Ailln/claude-code-wiki.git
cd claude-code-wiki
```

### 2. 重命名 zread 目录

项目中的 `zread` 目录需要重命名为 `.zread`（添加前缀点号），这是 ZRead CLI 识别数据的约定：

```bash
mv zread .zread
```

### 3. 安装 ZRead CLI

```bash
npm install -g zread_cli
```

### 4. 启动浏览器阅读

```bash
zread browse
```

执行后会在浏览器中打开文档界面，即可开始阅读 Claude Code 源码解读。

## 关于

- **源码版本**：基于 2026-04-02 的 Claude Code 源码生成
- **文档语言**：中文
- **生成工具**：[ZRead CLI](https://zread.ai/cli) — AI 驱动的代码库深度解读工具
