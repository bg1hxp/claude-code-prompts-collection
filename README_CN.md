# Claude Code — 泄露源码 (2026-03-31)

> **2026年3月31日，Anthropic 的 Claude Code CLI 完整源码通过其 npm 注册表中暴露的 `.map` 文件被泄露。**

---

## 项目概述

Claude Code 是 Anthropic 官方的命令行工具，让您可以直接在终端中与 Claude 交互，执行软件工程任务——编辑文件、运行命令、搜索代码库、管理工作流等。

本仓库包含泄露的 `src/` 目录。

- **泄露时间**：2026-03-31
- **开发语言**：TypeScript
- **运行时**：Bun
- **终端 UI**：React + [Ink](https://github.com/vadimdemedes/ink) (CLI 版 React)
- **规模**：约 1,900 个文件，512,000+ 行代码

---

## 目录结构

```
src/
├── main.tsx                 # 入口文件（Commander.js CLI 解析器）
├── commands.ts              # 命令注册
├── tools.ts                 # 工具注册
├── Tool.ts                  # 工具类型定义
├── QueryEngine.ts           # LLM 查询引擎（核心 Anthropic API 调用器）
├── context.ts               # 系统/用户上下文收集
├── cost-tracker.ts          # 令牌成本跟踪
│
├── commands/                # 斜杠命令实现（约 50 个）
├── tools/                   # 智能体工具实现（约 40 个）
├── components/              # Ink UI 组件（约 140 个）
├── hooks/                   # React Hooks
├── services/                # 外部服务集成
├── screens/                 # 全屏 UI（诊断、REPL、恢复）
├── types/                   # TypeScript 类型定义
├── utils/                   # 工具函数
│
├── bridge/                  # IDE 集成桥接（VS Code, JetBrains）
├── coordinator/             # 多智能体协调器
├── plugins/                 # 插件系统
├── skills/                  # 技能系统
├── keybindings/             # 按键绑定配置
├── vim/                     # Vim 模式
├── voice/                   # 语音输入
├── remote/                  # 远程会话
├── server/                  # 服务器模式
├── memdir/                  # 内存目录（持久化记忆）
├── tasks/                   # 任务管理
├── state/                   # 状态管理
├── migrations/              # 配置迁移
├── schemas/                 # 配置模式（Zod）
├── entrypoints/             # 初始化逻辑
├── ink/                     # Ink 渲染器包装
├── buddy/                   # 伴生精灵（彩蛋）
├── native-ts/               # 原生 TypeScript 工具
├── outputStyles/            # 输出样式
├── query/                   # 查询管道
└── upstreamproxy/           # 代理配置
```

---

## 核心架构

### 1. 工具系统 (`src/tools/`)

Claude Code 可以调用的每个工具都作为独立模块实现。每个工具定义其输入模式、权限模型和执行逻辑。

| 工具 | 描述 |
|---|---|
| `BashTool` | Shell 命令执行 |
| `FileReadTool` | 文件读取（支持图片、PDF、笔记本） |
| `FileWriteTool` | 文件创建/覆盖 |
| `FileEditTool` | 部分文件修改（字符串替换） |
| `GlobTool` | 文件模式匹配搜索 |
| `GrepTool` | 基于 ripgrep 的内容搜索 |
| `WebFetchTool` | 获取 URL 内容 |
| `WebSearchTool` | 网络搜索 |
| `AgentTool` | 子智能体生成 |
| `SkillTool` | 技能执行 |
| `MCPTool` | MCP 服务器工具调用 |
| `LSPTool` | 语言服务器协议集成 |
| `NotebookEditTool` | Jupyter 笔记本编辑 |
| `TaskCreateTool` / `TaskUpdateTool` | 任务创建和管理 |
| `SendMessageTool` | 智能体间消息传递 |
| `TeamCreateTool` / `TeamDeleteTool` | 团队智能体管理 |
| `EnterPlanModeTool` / `ExitPlanModeTool` | 计划模式切换 |
| `EnterWorktreeTool` / `ExitWorktreeTool` | Git 工作树隔离 |
| `ToolSearchTool` | 延迟工具发现 |
| `CronCreateTool` | 定时触发器创建 |
| `RemoteTriggerTool` | 远程触发器 |
| `SleepTool` | 主动模式等待 |
| `SyntheticOutputTool` | 结构化输出生成 |

### 2. 命令系统 (`src/commands/`)

用户通过 `/` 前缀调用的斜杠命令。

| 命令 | 描述 |
|---|---|
| `/commit` | 创建 Git 提交 |
| `/review` | 代码审查 |
| `/compact` | 上下文压缩 |
| `/mcp` | MCP 服务器管理 |
| `/config` | 设置管理 |
| `/doctor` | 环境诊断 |
| `/login` / `/logout` | 身份验证 |
| `/memory` | 持久化记忆管理 |
| `/skills` | 技能管理 |
| `/tasks` | 任务管理 |
| `/vim` | Vim 模式切换 |
| `/diff` | 查看变更 |
| `/cost` | 检查使用成本 |
| `/theme` | 更改主题 |
| `/context` | 上下文可视化 |
| `/pr_comments` | 查看 PR 评论 |
| `/resume` | 恢复之前的会话 |
| `/share` | 分享会话 |
| `/desktop` | 桌面应用交接 |
| `/mobile` | 移动应用交接 |

### 3. 服务层 (`src/services/`)

| 服务 | 描述 |
|---|---|
| `api/` | Anthropic API 客户端、文件 API、引导程序 |
| `mcp/` | 模型上下文协议服务器连接和管理 |
| `oauth/` | OAuth 2.0 身份验证流程 |
| `lsp/` | 语言服务器协议管理器 |
| `analytics/` | 基于 GrowthBook 的功能开关和分析 |
| `plugins/` | 插件加载器 |
| `compact/` | 对话上下文压缩 |
| `policyLimits/` | 组织策略限制 |
| `remoteManagedSettings/` | 远程管理设置 |
| `extractMemories/` | 自动记忆提取 |
| `tokenEstimation.ts` | 令牌计数估算 |
| `teamMemorySync/` | 团队记忆同步 |

### 4. 桥接系统 (`src/bridge/`)

连接 IDE 扩展（VS Code、JetBrains）与 Claude Code CLI 的双向通信层。

- `bridgeMain.ts` — 桥接主循环
- `bridgeMessaging.ts` — 消息协议
- `bridgePermissionCallbacks.ts` — 权限回调
- `replBridge.ts` — REPL 会话桥接
- `jwtUtils.ts` — 基于 JWT 的身份验证
- `sessionRunner.ts` — 会话执行管理

### 5. 权限系统 (`src/hooks/toolPermission/`)

检查每个工具调用的权限。根据配置的权限模式（`default`、`plan`、`bypassPermissions`、`auto` 等）提示用户批准/拒绝或自动解决。

### 6. 功能开关

通过 Bun 的 `bun:bundle` 功能开关实现死代码消除：

```typescript
import { feature } from 'bun:bundle'

// 非活动代码在构建时完全剥离
const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null
```

主要开关：`PROACTIVE`、`KAIROS`、`BRIDGE_MODE`、`DAEMON`、`VOICE_MODE`、`AGENT_TRIGGERS`、`MONITOR_TOOL`

---

## 关键文件详解

### `QueryEngine.ts`（约 46K 行）

LLM API 调用的核心引擎。处理流式响应、工具调用循环、思考模式、重试逻辑和令牌计数。

### `Tool.ts`（约 29K 行）

定义所有工具的基础类型和接口——输入模式、权限模型和进度状态类型。

### `commands.ts`（约 25K 行）

管理所有斜杠命令的注册和执行。使用条件导入按环境加载不同的命令集。

### `main.tsx`

Commander.js CLI 解析器 + React/Ink 渲染器初始化。启动时，并行化 MDM 设置、密钥链预取和 GrowthBook 初始化以加快启动速度。

---

## 技术栈

| 类别 | 技术 |
|---|---|
| 运行时 | [Bun](https://bun.sh) |
| 语言 | TypeScript（严格模式） |
| 终端 UI | [React](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink) |
| CLI 解析 | [Commander.js](https://github.com/tj/commander.js)（extra-typings） |
| 模式验证 | [Zod v4](https://zod.dev) |
| 代码搜索 | [ripgrep](https://github.com/BurntSushi/ripgrep)（通过 GrepTool） |
| 协议 | [MCP SDK](https://modelcontextprotocol.io)、LSP |
| API | [Anthropic SDK](https://docs.anthropic.com) |
| 遥测 | OpenTelemetry + gRPC |
| 功能开关 | GrowthBook |
| 身份验证 | OAuth 2.0、JWT、macOS Keychain |

---

## 显著设计模式

### 并行预取

通过并行预取 MDM 设置、密钥链读取和 API 预连接来优化启动时间——在重型模块评估开始之前。

```typescript
// main.tsx — 在其他导入之前作为副作用触发
startMdmRawRead()
startKeychainPrefetch()
```

### 延迟加载

重型模块（OpenTelemetry ~400KB、gRPC ~700KB）通过动态 `import()` 延迟加载，直到真正需要时才加载。

### 智能体集群

子智能体通过 `AgentTool` 生成，`coordinator/` 处理多智能体编排。`TeamCreateTool` 支持团队级别的并行工作。

### 技能系统

在 `skills/` 中定义并通过 `SkillTool` 执行的可重用工作流。用户可以添加自定义技能。

### 插件架构

内置和第三方插件通过 `plugins/` 子系统加载。

---

## 开发指南

### 本地开发

```bash
# 克隆仓库
git clone <仓库地址>
cd claude-code-source-code-full-backup

# 安装依赖（推荐使用 Bun）
bun install

# 启动开发模式
bun run dev
```

### 构建

```bash
# 构建生产版本
bun run build

# 运行测试
bun run test
```

### 代码规范

- 使用 TypeScript 严格模式
- 遵循 ESLint 和 Biome 配置
- 使用 Zod 进行模式验证
- 遵循 React 和 Ink 组件模式

---

## 许可证

本仓库存档了从 Anthropic npm 注册表泄露的源代码（**2026-03-31**）。所有原始源代码均为 [Anthropic](https://www.anthropic.com) 的财产。如有任何意见，请联系 [nichxbt](https://www.x.com/nichxbt)。

---

## 相关资源

- [Claude Code 官方文档](https://docs.anthropic.com/claude-code)
- [Anthropic 官方网站](https://www.anthropic.com)
- [Ink 文档](https://github.com/vadimdemedes/ink)
- [Bun 文档](https://bun.sh/docs)
