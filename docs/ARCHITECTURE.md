# Gemini CLI 架构设计文档

> 版本：0.36.x | 技术栈：TypeScript + Node.js + React/Ink | 许可证：Apache 2.0

---

## 一、项目简介

Gemini CLI 是一个开源的 AI Agent 终端工具，将 Google Gemini 大模型的能力直接带入命令行。它采用 **Monorepo** 架构，基于 **TypeScript** 构建，使用 **React/Ink** 渲染终端 UI，支持交互式和非交互式（Headless）两种运行模式。核心能力包括：代码理解与生成、自动化工具调用、MCP（Model Context Protocol）扩展集成、多 Agent 协作等。

---

## 二、系统架构总览

### 2.1 整体架构图

```mermaid
graph TB
    subgraph 用户层["👤 用户层"]
        Terminal["终端 Terminal"]
        VSCode["VS Code IDE"]
        Scripts["脚本/CI Pipeline"]
        ACP["ACP 客户端"]
    end

    subgraph CLI包["📦 packages/cli — 表示层"]
        Entry["index.ts<br/>全局入口"]
        GeminiMain["gemini.tsx<br/>主启动函数"]
        InteractiveCLI["interactiveCli.tsx<br/>交互模式"]
        NonInteractiveCLI["nonInteractiveCli.ts<br/>Headless 模式"]
        UILayer["ui/<br/>React/Ink 组件"]
        Commands["commands/<br/>斜杠命令"]
        ConfigCLI["config/<br/>CLI 配置"]
        Services["services/<br/>命令加载器"]
    end

    subgraph Core包["⚙️ packages/core — 核心引擎"]
        CoreClient["core/client.ts<br/>GeminiClient"]
        GeminiChat["core/geminiChat.ts<br/>会话管理"]
        Turn["core/turn.ts<br/>轮次处理"]
        ContentGen["core/contentGenerator.ts<br/>内容生成器"]

        AgentSystem["agents/<br/>Agent 系统"]
        ToolSystem["tools/<br/>工具系统"]
        Scheduler["scheduler/<br/>调度器"]
        HookSystem["hooks/<br/>Hook 系统"]
        MCPSystem["mcp/<br/>MCP 集成"]
        PolicyEngine["policy/<br/>策略引擎"]
        ConfigCore["config/<br/>核心配置"]
        Prompts["prompts/<br/>提示词构建"]
        Telemetry["telemetry/<br/>遥测"]
    end

    subgraph 外部服务["☁️ 外部服务"]
        GeminiAPI["Gemini API<br/>Google AI Studio"]
        VertexAI["Vertex AI"]
        MCPServers["MCP Servers"]
        GoogleSearch["Google Search"]
    end

    subgraph 其他包["📦 其他包"]
        SDK["packages/sdk<br/>编程 SDK"]
        A2AServer["packages/a2a-server<br/>Agent-to-Agent"]
        DevTools["packages/devtools<br/>开发者工具"]
        VSCodeExt["packages/vscode-ide-companion<br/>VS Code 扩展"]
    end

    Terminal --> Entry
    VSCode --> VSCodeExt
    Scripts --> Entry
    ACP --> A2AServer

    Entry --> GeminiMain
    GeminiMain --> InteractiveCLI
    GeminiMain --> NonInteractiveCLI
    InteractiveCLI --> UILayer
    UILayer --> Commands
    NonInteractiveCLI --> CoreClient

    CoreClient --> GeminiChat
    GeminiChat --> Turn
    GeminiChat --> ContentGen
    CoreClient --> AgentSystem
    CoreClient --> Scheduler
    Scheduler --> ToolSystem
    CoreClient --> HookSystem
    ToolSystem --> MCPSystem
    CoreClient --> PolicyEngine
    CoreClient --> Prompts
    CoreClient --> Telemetry

    ContentGen --> GeminiAPI
    ContentGen --> VertexAI
    MCPSystem --> MCPServers
    ToolSystem --> GoogleSearch

    SDK --> CoreClient
    A2AServer --> CoreClient
    DevTools --> CoreClient
    VSCodeExt -.-> CoreClient
```

### 2.2 包依赖关系

```mermaid
graph LR
    CLI["@google/gemini-cli<br/>(cli)"] --> Core["@google/gemini-cli-core<br/>(core)"]
    SDK["@google/gemini-cli-sdk<br/>(sdk)"] --> Core
    A2A["@google/gemini-cli-a2a-server<br/>(a2a-server)"] --> Core
    DevTools["@google/gemini-cli-devtools<br/>(devtools)"] --> Core
    VSCode["vscode-ide-companion"] --> Core
    TestUtils["@google/gemini-cli-test-utils<br/>(test-utils)"] --> Core

    Core --> GenAI["@google/genai"]
    Core --> MCP_SDK["@modelcontextprotocol/sdk"]
    CLI --> Ink["ink (React CLI)"]
    CLI --> React["react"]
```

---

## 三、核心模块设计

### 3.1 packages/cli — 表示层

CLI 包负责用户交互、UI 渲染和命令处理，不包含业务逻辑。

| 文件/目录 | 职责 | 关键类/函数 |
|-----------|------|------------|
| `index.ts` | 全局入口，进程错误处理 | `main()` |
| `gemini.tsx` | 主启动函数，模式分发 | `main()` → 加载配置 → 分发到交互/非交互模式 |
| `interactiveCli.tsx` | 交互模式启动，React/Ink 渲染 | `startInteractiveCli()` |
| `nonInteractiveCli.ts` | Headless 模式，流式输出 | `runNonInteractive()` |
| `ui/AppContainer.tsx` | 主 UI 容器组件 | React 组件树根节点 |
| `commands/` | 斜杠命令 UI 层 (`/mcp`, `/skills`, `/hooks`) | 各命令组件 |
| `config/settings.ts` | CLI 层设置加载与合并 | `loadSettings()` |
| `config/extension-manager.ts` | 扩展管理器 | `ExtensionManager` |
| `services/` | 命令加载器（内置/文件/MCP/Skill） | `CommandService`, `SlashCommandResolver` |
| `acp/acpClient.ts` | ACP 协议客户端 | `runAcpClient()` |

### 3.2 packages/core — 核心引擎

Core 包是整个系统的大脑，包含所有业务逻辑，**无 UI 依赖**。

#### 3.2.1 核心交互层 (`core/`)

```mermaid
classDiagram
    class GeminiClient {
        -chat: GeminiChat
        -config: Config
        -sessionTurnCount: number
        +sendMessageStream(request, signal, prompt_id, turns)
        +resumeChat(history, sessionData)
        -processTurn(request, signal, prompt_id, boundedTurns)
        -tryCompressChat()
        -tryMaskToolOutputs()
    }

    class GeminiChat {
        -context: AgentLoopContext
        -systemInstruction: string
        -tools: Tool[]
        -history: Content[]
        +sendMessageStream(modelConfigKey, req, prompt_id, signal)
        +addHistory(content)
        +getHistory()
        +resumeChat(history)
    }

    class Turn {
        -chat: GeminiChat
        -pendingToolCalls: ToolCallRequestInfo[]
        +run(modelConfigKey, req, signal) AsyncGenerator~ServerGeminiStreamEvent~
    }

    class ContentGenerator {
        +generateContent()
        +generateContentStream()
        +countTokens()
    }

    GeminiClient --> GeminiChat : 管理
    GeminiChat --> Turn : 创建
    GeminiChat --> ContentGenerator : 调用 API
    Turn --> GeminiChat : 发送消息
```

| 文件 | 职责 |
|------|------|
| `client.ts` | **GeminiClient** — 核心客户端，管理会话生命周期、轮次处理、上下文压缩、循环检测 |
| `geminiChat.ts` | **GeminiChat** — 封装与 Gemini API 的对话，管理历史记录、流式响应、重试逻辑 |
| `turn.ts` | **Turn** — 单轮对话处理，解析模型响应中的工具调用请求 |
| `contentGenerator.ts` | **ContentGenerator** — 抽象的内容生成接口，封装 `@google/genai` SDK |
| `logger.ts` | 日志系统 |
| `prompts.ts` | 系统提示词加载 |

#### 3.2.2 Agent 系统 (`agents/`)

```mermaid
classDiagram
    class AgentProtocol {
        <<interface>>
        +send(payload) Promise
        +subscribe(callback) Unsubscribe
        +abort() Promise
        +events: readonly AgentEvent[]
    }

    class AgentSession {
        -protocol: AgentProtocol
        +sendStream(payload) AsyncIterable~AgentEvent~
        +stream(options) AsyncIterable~AgentEvent~
    }

    class LocalAgentExecutor {
        -definition: LocalAgentDefinition
        -toolRegistry: ToolRegistry
        -context: AgentLoopContext
        +static create(definition, context) Promise
        +run(inputs, signal) AsyncGenerator
    }

    class AgentRegistry {
        +registerAgent(definition)
        +getAgent(name)
        +getAllAgentNames()
    }

    AgentProtocol <|.. AgentSession
    LocalAgentExecutor --> ToolRegistry : 使用隔离的工具注册表
    LocalAgentExecutor --> AgentRegistry : 查询可用 Agent
```

| 文件 | 职责 |
|------|------|
| `local-executor.ts` | **LocalAgentExecutor** — 子 Agent 执行器，运行独立的 Agent 循环，拥有隔离的工具注册表 |
| `local-invocation.ts` | **LocalSubagentInvocation** — 子 Agent 作为工具调用的封装 |
| `registry.ts` | **AgentRegistry** — Agent 注册与发现 |
| `agentLoader.ts` | Agent 定义加载器 |
| `codebase-investigator.ts` | 代码库调查 Agent |
| `memory-manager-agent.ts` | 记忆管理 Agent |
| `browser/` | 浏览器自动化 Agent |

#### 3.2.3 工具系统 (`tools/`)

```mermaid
classDiagram
    class DeclarativeTool~TParams, TResult~ {
        <<abstract>>
        +name: string
        +displayName: string
        +kind: Kind
        +getSchema(modelId) FunctionDeclaration
        +build(params) ToolInvocation
        +validateBuildAndExecute(params, signal) ToolResult
    }

    class BaseDeclarativeTool~TParams, TResult~ {
        +build(params) ToolInvocation
        #createInvocation(params, messageBus) ToolInvocation*
    }

    class ToolInvocation~TParams, TResult~ {
        <<interface>>
        +params: TParams
        +getDescription() string
        +shouldConfirmExecute(signal) ToolCallConfirmationDetails|false
        +execute(signal, updateOutput) Promise~TResult~
    }

    class ToolRegistry {
        -allKnownTools: Map~string, AnyDeclarativeTool~
        +registerTool(tool)
        +getTool(name) AnyDeclarativeTool
        +getActiveTools() AnyDeclarativeTool[]
        +discoverAllTools()
        +discoverMcpTools()
    }

    class DiscoveredMCPTool {
        +serverName: string
        +serverToolName: string
    }

    DeclarativeTool <|-- BaseDeclarativeTool
    BaseDeclarativeTool <|-- DiscoveredMCPTool
    DeclarativeTool ..> ToolInvocation : 创建
    ToolRegistry o-- DeclarativeTool : 管理
```

**内置工具清单：**

| 工具名 | Kind | 说明 |
|--------|------|------|
| `read_file` | Read | 读取文件内容 |
| `write_file` | Edit | 写入文件 |
| `replace` | Edit | 搜索替换编辑文件 |
| `read_many_files` | Read | 批量读取文件 |
| `list_directory` | Read | 列出目录内容 |
| `glob` | Search | 文件模式匹配搜索 |
| `grep_search` | Search | 正则表达式搜索 |
| `run_shell_command` | Execute | 执行 Shell 命令 |
| `google_web_search` | Fetch | Google 搜索 |
| `web_fetch` | Fetch | 获取网页内容 |
| `save_memory` | Other | 保存记忆到 GEMINI.md |
| `ask_user` | Communicate | 向用户提问 |
| `activate_skill` | Other | 激活技能 |
| `write_todos` | Other | 写入待办事项 |
| `enter_plan_mode` / `exit_plan_mode` | Plan | 进入/退出计划模式 |

#### 3.2.4 调度器 (`scheduler/`)

```mermaid
sequenceDiagram
    participant Client as GeminiClient
    participant Scheduler as Scheduler
    participant StateManager as StateManager
    participant Executor as ToolExecutor
    participant Tool as DeclarativeTool
    participant Policy as PolicyEngine

    Client->>Scheduler: schedule([toolCall1, toolCall2, toolCall3], signal)
    Scheduler->>StateManager: addToolCalls(calls)

    Note over Scheduler: 波次调度策略

    rect rgb(200, 230, 200)
        Note over Scheduler: Wave 1: 并行执行只读工具
        Scheduler->>Executor: execute(readTool1)
        Scheduler->>Executor: execute(readTool2)
        Executor->>Policy: 检查策略
        Policy-->>Executor: allow/deny/ask_user
        Executor->>Tool: build(params) → invocation
        Tool-->>Executor: ToolInvocation
        Executor->>Tool: invocation.execute(signal)
        Tool-->>Executor: ToolResult
    end

    rect rgb(230, 200, 200)
        Note over Scheduler: Wave 2: 顺序执行写入工具
        Scheduler->>Executor: execute(writeTool)
        Executor->>Tool: invocation.shouldConfirmExecute()
        Tool-->>Executor: ConfirmationDetails
        Note over Executor: 等待用户确认
        Executor->>Tool: invocation.execute(signal)
        Tool-->>Executor: ToolResult
    end

    Scheduler-->>Client: CompletedToolCall[]
```

**调度策略：**
- **只读工具**（Read/Search/Fetch）：同一波次内**并行**执行
- **写入工具**（Edit/Delete/Execute）：**顺序**执行
- `wait_for_previous: true`：强制等待前序工具完成
- `wait_for_previous: false`：允许非只读工具也并行执行

#### 3.2.5 Hook 系统 (`hooks/`)

```mermaid
graph LR
    subgraph Hook事件["Hook 事件类型"]
        BT["BeforeTool"]
        AT["AfterTool"]
        BA["BeforeAgent"]
        AA["AfterAgent"]
        BM["BeforeModel"]
        AM["AfterModel"]
        BTS["BeforeToolSelection"]
        SS["SessionStart"]
        SE["SessionEnd"]
        PC["PreCompress"]
        NT["Notification"]
    end

    subgraph Hook组件["Hook 组件"]
        Registry["HookRegistry<br/>注册与加载"]
        Planner["HookPlanner<br/>匹配与规划"]
        Runner["HookRunner<br/>执行"]
        Aggregator["HookAggregator<br/>结果聚合"]
        EventHandler["HookEventHandler<br/>事件总线"]
        System["HookSystem<br/>门面"]
    end

    subgraph 配置源["配置源 (优先级)"]
        Runtime["Runtime (最高)"]
        Project["Project (.gemini/)"]
        User["User (~/.gemini/)"]
        SystemCfg["System"]
        Extensions["Extensions (最低)"]
    end

    System --> EventHandler
    EventHandler --> Planner
    Planner --> Registry
    EventHandler --> Runner
    EventHandler --> Aggregator

    Runtime --> Registry
    Project --> Registry
    User --> Registry
    SystemCfg --> Registry
    Extensions --> Registry
```

#### 3.2.6 MCP 集成 (`mcp/`)

| 文件 | 职责 |
|------|------|
| `mcp-client.ts` | MCP 客户端，管理与 MCP 服务器的连接、工具/提示/资源发现 |
| `mcp-tool.ts` | 将 MCP 工具转换为内部 `DiscoveredMCPTool` |
| `oauth-provider.ts` | MCP OAuth 认证提供者 |
| `google-auth-provider.ts` | Google ADC 认证提供者 |
| `token-storage/` | Token 持久化存储 |

#### 3.2.7 策略引擎 (`policy/`)

策略引擎控制工具执行的权限决策：

```mermaid
graph TD
    ToolCall["工具调用请求"] --> PE["PolicyEngine"]
    PE --> Rules["策略规则匹配"]
    Rules --> |"匹配到 allow"| Allow["✅ 直接执行"]
    Rules --> |"匹配到 deny"| Deny["❌ 拒绝执行"]
    Rules --> |"无匹配 / ask_user"| Confirm["🔔 请求用户确认"]
    Confirm --> |"用户选择 Always Allow"| UpdatePolicy["更新策略规则"]
    Confirm --> |"用户选择 Allow Once"| Allow
    Confirm --> |"用户选择 Deny"| Deny
```

---

## 四、核心调用链路

### 4.1 主流程：用户输入 → 模型响应 → 工具执行

```mermaid
sequenceDiagram
    actor User as 用户
    participant CLI as CLI (gemini.tsx)
    participant Config as Config
    participant Client as GeminiClient
    participant Chat as GeminiChat
    participant API as Gemini API
    participant Scheduler as Scheduler
    participant Tool as Tool System
    participant Hook as Hook System

    User->>CLI: 输入消息
    CLI->>Config: 加载配置 & 认证
    CLI->>Client: sendMessageStream(message, signal)

    Client->>Hook: fireBeforeAgentEvent(prompt)
    Hook-->>Client: additionalContext (可选)

    Client->>Chat: sendMessageStream(request)
    Chat->>API: generateContentStream()
    API-->>Chat: 流式响应 (文本 + 工具调用)

    Chat-->>Client: ServerGeminiStreamEvent (TEXT_DELTA)
    Client-->>CLI: 流式文本输出

    Chat-->>Client: ServerGeminiStreamEvent (TOOL_CALL)
    Client->>Scheduler: schedule(toolCallRequests, signal)

    loop 每个工具调用
        Scheduler->>Tool: build(params) → invocation
        Tool->>Tool: shouldConfirmExecute()
        alt 需要确认
            Tool-->>CLI: ConfirmationDetails
            CLI-->>User: 显示确认对话框
            User-->>CLI: 确认/拒绝
        end
        Scheduler->>Hook: fireBeforeToolEvent(toolName, input)
        Scheduler->>Tool: invocation.execute(signal)
        Tool-->>Scheduler: ToolResult
        Scheduler->>Hook: fireAfterToolEvent(toolName, input, response)
    end

    Scheduler-->>Client: CompletedToolCall[]
    Client->>Chat: 发送工具结果到模型
    Chat->>API: generateContentStream() (带工具结果)
    API-->>Chat: 最终响应

    Client->>Hook: fireAfterAgentEvent()
    Client-->>CLI: 完成
    CLI-->>User: 显示最终结果
```

### 4.2 启动流程

```mermaid
flowchart TD
    A["node index.ts"] --> B["main()"]
    B --> C["加载 Settings"]
    C --> D{"Sandbox 模式?"}
    D -->|是| E["启动 Sandbox 容器"]
    D -->|否| F{"ACP 模式?"}
    F -->|是| G["runAcpClient()"]
    F -->|否| H["loadCliConfig()"]
    H --> I["config.initialize()"]
    I --> J["initializeApp()<br/>认证 + IDE 连接"]
    J --> K{"交互模式?"}
    K -->|是| L["startInteractiveCli()<br/>React/Ink 渲染"]
    K -->|否| M["runNonInteractive()<br/>Headless 输出"]
    L --> N["AppContainer 组件"]
    M --> O["GeminiClient.sendMessageStream()"]
```

### 4.3 子 Agent 执行流程

```mermaid
sequenceDiagram
    participant Main as 主 Agent
    participant Registry as AgentRegistry
    participant Executor as LocalAgentExecutor
    participant SubChat as 子 Agent GeminiChat
    participant SubTool as 子 Agent 工具

    Main->>Registry: 查找子 Agent 定义
    Registry-->>Main: LocalAgentDefinition

    Main->>Executor: create(definition, context)
    Note over Executor: 创建隔离的 ToolRegistry<br/>克隆父级工具（排除其他 Agent）

    Executor->>SubChat: 初始化独立会话
    Executor->>SubChat: 发送 Agent 指令 + 用户输入

    loop Agent 循环
        SubChat->>SubChat: 模型生成响应
        alt 调用 complete_task
            SubChat-->>Executor: 任务完成，返回结果
        else 调用工具
            Executor->>SubTool: 执行工具
            SubTool-->>Executor: 工具结果
            Executor->>SubChat: 发送工具结果
        else 超过最大轮次
            Executor-->>Main: 超时终止
        end
    end

    Executor-->>Main: ToolResult (子 Agent 输出)
```

---

## 五、数据模型

### 5.1 核心数据结构

```mermaid
classDiagram
    class AgentEvent {
        +id: string
        +streamId: string
        +timestamp: string
        +type: AgentEventType
        +threadId?: string
    }

    class Message {
        +role: user|agent|developer
        +content: ContentPart[]
    }

    class ContentPart {
        +type: text|thought|media|reference
    }

    class ToolRequest {
        +requestId: string
        +name: string
        +args: Record
    }

    class ToolResponse {
        +requestId: string
        +name: string
        +content?: ContentPart[]
        +isError?: boolean
    }

    class ToolResult {
        +llmContent: PartListUnion
        +returnDisplay: ToolResultDisplay
        +error?: ErrorInfo
        +data?: Record
    }

    class ToolCall {
        +request: ToolCallRequestInfo
        +status: Status
        +tool?: AnyDeclarativeTool
        +invocation?: AnyToolInvocation
    }

    AgentEvent <|-- Message
    AgentEvent <|-- ToolRequest
    AgentEvent <|-- ToolResponse
    Message --> ContentPart
    ToolCall --> ToolResult : 产生
```

### 5.2 工具调用状态机

```mermaid
stateDiagram-v2
    [*] --> Scheduled: 调度器接收请求
    Scheduled --> Validating: 开始验证参数
    Validating --> Waiting: 需要用户确认
    Validating --> Executing: 参数有效 & 策略允许
    Waiting --> Executing: 用户确认
    Waiting --> Cancelled: 用户拒绝
    Executing --> Success: 执行成功
    Executing --> Error: 执行失败
    Executing --> Cancelled: 被中止

    Success --> [*]
    Error --> [*]
    Cancelled --> [*]
```

---

## 六、扩展性设计

### 6.1 MCP 扩展机制

```mermaid
graph LR
    Settings["settings.json<br/>MCP 服务器配置"] --> Manager["McpClientManager"]
    Manager --> Client1["MCP Client A<br/>(stdio)"]
    Manager --> Client2["MCP Client B<br/>(SSE/HTTP)"]

    Client1 --> Server1["MCP Server A"]
    Client2 --> Server2["MCP Server B"]

    Server1 --> |"发现"| Tools1["工具 A1, A2"]
    Server1 --> |"发现"| Prompts1["提示 A1"]
    Server1 --> |"发现"| Resources1["资源 A1"]

    Server2 --> |"发现"| Tools2["工具 B1"]

    Tools1 --> Registry["ToolRegistry<br/>统一注册"]
    Tools2 --> Registry
    Prompts1 --> PromptReg["PromptRegistry"]
    Resources1 --> ResReg["ResourceRegistry"]
```

**MCP 传输协议支持：**
- **stdio**：通过子进程的标准输入/输出通信
- **SSE (Server-Sent Events)**：HTTP 长连接
- **Streamable HTTP**：HTTP 流式传输

**MCP 认证支持：**
- OAuth 2.0 + PKCE（自动发现 + 动态客户端注册）
- Google ADC（Application Default Credentials）
- 服务账号模拟（Service Account Impersonation）

### 6.2 Hook 扩展机制

Hook 通过 `settings.json` 或 `.gemini/settings.json` 配置，支持在 Agent 生命周期的关键节点注入自定义逻辑：

```json
{
  "hooks": {
    "BeforeTool": [
      {
        "matcher": "write_file",
        "hooks": [{ "type": "command", "command": "./hooks/lint-check.sh" }]
      }
    ],
    "AfterAgent": [
      {
        "hooks": [{ "type": "command", "command": "./hooks/notify.sh" }]
      }
    ]
  }
}
```

### 6.3 Skills 技能系统

技能是可复用的指令集，通过 `SKILL.md` 文件定义，可包含自定义工具：

```
.gemini/skills/
  my-skill/
    SKILL.md          # 技能元数据和指令
    tools/            # 可选的自定义工具
      my-tool.js
```

### 6.4 Extensions 扩展系统

扩展是更高级的模块化封装，可以包含工具、技能、Hook、Agent 等：

```
extensions/
  my-extension/
    extension.json    # 扩展清单
    tools/
    skills/
    hooks/
    agents/
```

### 6.5 配置层级与优先级

```mermaid
graph TD
    CLI["CLI 参数 (最高优先级)"] --> Env["环境变量"]
    Env --> Project["项目配置<br/>.gemini/settings.json"]
    Project --> User["用户配置<br/>~/.gemini/settings.json"]
    User --> Default["默认配置 (最低优先级)"]
```

---

## 七、非功能性设计

### 7.1 错误处理策略

| 层级 | 策略 |
|------|------|
| **API 调用** | 指数退避重试 + 模型降级（Pro → Flash） |
| **工具执行** | 错误封装为 `ToolResult.error`，返回给模型自行修正 |
| **MCP 连接** | 连接失败不阻塞启动，工具不可用时优雅降级 |
| **上下文溢出** | 自动压缩历史对话 + 工具输出遮蔽（masking） |
| **循环检测** | `LoopDetector` 检测重复的工具调用模式，自动恢复 |

### 7.2 安全设计

- **策略引擎**：所有工具调用经过 `PolicyEngine` 审批，支持 allow/deny/ask_user
- **沙箱执行**：支持 Docker/Podman 容器沙箱隔离 Shell 命令
- **信任文件夹**：`trustedFolders` 机制控制不同目录的执行权限
- **GEMINI.md 安全**：防止通过项目文件注入恶意指令
- **MCP OAuth**：支持 PKCE 流程，Token 安全存储在 Keychain

### 7.3 遥测与监控

- **Clearcut Logger**：结构化事件日志
- **Session 遥测**：会话开始/结束、模型使用、Token 消耗
- **Hook 遥测**：Hook 执行时间和结果
- **DevTools**：内置开发者工具面板（Network/Console Inspector）

### 7.4 性能优化

| 优化点 | 实现 |
|--------|------|
| **Token 缓存** | 利用 Gemini API 的上下文缓存减少重复 Token 消耗 |
| **并行工具执行** | 只读工具自动并行，写入工具顺序执行 |
| **流式输出** | 全链路流式处理，首字节延迟最小化 |
| **上下文压缩** | 自动检测上下文窗口溢出并压缩历史 |
| **工具输出遮蔽** | 大型工具输出自动截断，减少 Token 消耗 |
| **启动性能** | `startupProfiler` 追踪各阶段耗时 |

---

## 八、目录结构速查

```
gemini-cli/
├── packages/
│   ├── cli/                    # 表示层：终端 UI + 命令处理
│   │   ├── src/
│   │   │   ├── gemini.tsx      # 主入口函数
│   │   │   ├── interactiveCli.tsx   # 交互模式
│   │   │   ├── nonInteractiveCli.ts # Headless 模式
│   │   │   ├── acp/            # ACP 协议客户端
│   │   │   ├── commands/       # 斜杠命令 UI
│   │   │   ├── config/         # CLI 配置 & 扩展管理
│   │   │   ├── services/       # 命令加载器
│   │   │   ├── ui/             # React/Ink 组件
│   │   │   └── utils/          # CLI 工具函数
│   │   └── index.ts            # 全局入口
│   │
│   ├── core/                   # 核心引擎：业务逻辑（无 UI 依赖）
│   │   ├── src/
│   │   │   ├── agent/          # Agent 会话协议
│   │   │   ├── agents/         # Agent 执行器 & 注册表
│   │   │   ├── availability/   # 模型可用性检查
│   │   │   ├── billing/        # 计费追踪
│   │   │   ├── code_assist/    # Code Assist OAuth & 服务
│   │   │   ├── commands/       # 核心命令逻辑
│   │   │   ├── config/         # 核心配置管理
│   │   │   ├── confirmation-bus/ # 用户确认消息总线
│   │   │   ├── core/           # LLM 客户端 & 会话管理
│   │   │   ├── fallback/       # 降级 & 重试策略
│   │   │   ├── hooks/          # Hook 系统
│   │   │   ├── ide/            # IDE 集成接口
│   │   │   ├── mcp/            # MCP 协议集成
│   │   │   ├── output/         # 输出格式化
│   │   │   ├── policy/         # 策略引擎
│   │   │   ├── prompts/        # 系统提示词
│   │   │   ├── routing/        # 模型路由
│   │   │   ├── safety/         # 安全过滤
│   │   │   ├── sandbox/        # 沙箱管理
│   │   │   ├── scheduler/      # 工具调度器
│   │   │   ├── services/       # 共享服务层
│   │   │   ├── skills/         # 技能系统
│   │   │   ├── telemetry/      # 遥测日志
│   │   │   ├── tools/          # 内置工具实现
│   │   │   ├── utils/          # 工具函数
│   │   │   └── voice/          # 语音支持
│   │   └── index.ts
│   │
│   ├── sdk/                    # 编程 SDK
│   ├── a2a-server/             # Agent-to-Agent 服务器
│   ├── devtools/               # 开发者工具
│   ├── test-utils/             # 共享测试工具
│   └── vscode-ide-companion/   # VS Code 扩展
│
├── integration-tests/          # 集成测试
├── evals/                      # 评估测试
├── docs/                       # 文档
├── schemas/                    # JSON Schema
└── scripts/                    # 构建脚本
```

---

## 九、关键设计模式

| 模式 | 应用场景 |
|------|---------|
| **Monorepo + Workspace** | 多包管理，共享依赖和构建配置 |
| **Builder 模式** | `DeclarativeTool.build()` — 参数验证与执行分离 |
| **观察者模式** | `MessageBus` — 工具确认、策略更新的发布/订阅 |
| **策略模式** | `PolicyEngine` — 可配置的工具执行权限策略 |
| **责任链模式** | Hook 系统 — 多个 Hook 按优先级链式执行 |
| **门面模式** | `HookSystem` — 统一的 Hook 操作入口 |
| **工厂模式** | `LocalAgentExecutor.create()` — 静态工厂创建 Agent |
| **AsyncIterable** | `AgentSession.stream()` — 异步迭代器消费事件流 |
| **波次调度** | `Scheduler` — 只读并行 + 写入顺序的智能调度 |
