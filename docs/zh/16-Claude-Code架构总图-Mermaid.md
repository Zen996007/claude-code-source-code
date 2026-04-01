# Claude Code 架构总图（Mermaid）

> 目标：用图把启动、会话、Agent Loop、工具、权限、命令、扩展、任务、状态和 UI 串起来。

---

## 1. 总体分层图

```mermaid
flowchart TD
    A[CLI / Terminal Input] --> B[src/main.tsx]
    B --> C[Runtime Initialization]
    C --> C1[Settings / Managed Config]
    C --> C2[Model / Permissions]
    C --> C3[Telemetry / GrowthBook]
    C --> C4[MCP / Plugins / Skills]
    C --> C5[Session / Resume]

    B --> D[REPL / Interactive Shell]
    B --> E[Headless / SDK Entrypoint]

    D --> F[QueryEngine.submitMessage]
    E --> F

    F --> G[processUserInput]
    F --> H[fetchSystemPromptParts]
    F --> I[loadMemoryPrompt]
    F --> J[recordTranscript]
    F --> K[query.ts]

    K --> L[Claude Messages API]
    L --> M{stop_reason == tool_use?}
    M -- no --> N[Final Assistant Response]
    M -- yes --> O[StreamingToolExecutor]

    O --> P[Permission System]
    O --> Q[Tool Registry]
    Q --> R[Built-in Tools]
    Q --> S[MCP Tools]
    Q --> T[Skill Tool]
    Q --> U[Task / Agent Tools]

    P --> V[Allow Once / Always / Deny]
    O --> W[tool_result messages]
    W --> K

    N --> X[UI Rendering / SDK Stream]
```

---

## 2. 启动到 Agent Loop 时序图

```mermaid
sequenceDiagram
    participant User as User
    participant Main as main.tsx
    participant REPL as REPL
    participant QE as QueryEngine
    participant Loop as query.ts
    participant API as Claude API
    participant Exec as Tool Executor

    User->>Main: 启动 Claude Code
    Main->>Main: 初始化 settings / permissions / telemetry / MCP / plugins
    Main->>REPL: 启动交互式终端
    User->>REPL: 输入 prompt
    REPL->>QE: submitMessage(prompt)
    QE->>QE: processUserInput + system prompt + memory + transcript
    QE->>Loop: 开始 query loop
    Loop->>API: 发送 messages + tools + system
    API-->>Loop: assistant response
    alt 返回 tool_use
        Loop->>Exec: 调度工具执行
        Exec->>Exec: 校验输入 + 权限检查 + 执行工具
        Exec-->>Loop: tool_result
        Loop->>API: 带 tool_result 再次请求
    else 返回最终文本
        Loop-->>QE: final response
        QE-->>REPL: stream SDKMessage / text
        REPL-->>User: 渲染结果
    end
```

---

## 3. Command 与 Tool 分流图

```mermaid
flowchart LR
    A[User Input] --> B{Is Slash Command?}
    B -- Yes --> C[commands.ts]
    C --> C1[Built-in Commands]
    C --> C2[Plugin Commands]
    C --> C3[Skill Commands]
    C --> D[Local Command Handling / UI Actions]

    B -- No --> E[QueryEngine]
    E --> F[query.ts]
    F --> G[Tool Runtime]
```

---

## 4. Tool Runtime 结构图

```mermaid
flowchart TD
    A[tool_use block] --> B[Find Tool by Name]
    B --> C[Validate Input Schema]
    C --> D[Check Concurrency Safety]
    D --> E[Permission Evaluation]
    E --> F{Allowed?}
    F -- No --> G[Generate Error tool_result]
    F -- Yes --> H[tool.call]
    H --> I[Progress / Side Effects]
    I --> J[tool_result]
    G --> K[Append to messages[]]
    J --> K
    K --> L[Back to query.ts]
```

---

## 5. 权限系统图

```mermaid
flowchart TD
    A[Tool Request] --> B[ToolPermissionContext]
    B --> C[alwaysDenyRules]
    B --> D[alwaysAllowRules]
    B --> E[alwaysAskRules]
    B --> F[mode: default / auto / bypass / plan-related]

    C --> G{Match?}
    D --> H{Match?}
    E --> I{Match?}

    G -- Yes --> J[Deny]
    H -- Yes --> K[Allow]
    I -- Yes --> L[Ask User]

    G -- No --> M[Further Safety Checks]
    H -- No --> M
    E -- No --> M

    M --> N[Dangerous Bash/PowerShell Filters]
    N --> O[Interactive Prompt or Auto Decision]
    O --> P[tool.call or refusal result]
```

---

## 6. 扩展体系图

```mermaid
flowchart LR
    A[MCP Servers] --> D[Unified Runtime]
    B[Plugins] --> D
    C[Skills] --> D

    D --> E[commands.ts]
    D --> F[tools.ts]
    D --> G[QueryEngine / query.ts]
```

---

## 7. 任务与多 Agent 图

```mermaid
flowchart TD
    A[Main Agent] --> B[Task Tools]
    A --> C[AgentTool]
    A --> D[Team Tools]

    B --> B1[TaskCreate / Update / List / Stop]
    C --> C1[LocalAgentTask]
    C --> C2[RemoteAgentTask]
    C --> C3[InProcessTeammateTask]
    D --> D1[SendMessageTool]
    D --> D2[Swarm / Coordinator]
    C --> E[Worktree / Isolated Execution]
```

---

## 8. 状态与持久化图

```mermaid
flowchart TD
    A[User / Assistant / Tool Messages] --> B[messages[]]
    B --> C[QueryEngine Session State]
    C --> D[recordTranscript]
    D --> E[JSONL Session Logs]

    C --> F[AppState]
    F --> F1[Permissions]
    F --> F2[Model / Fast Mode]
    F --> F3[File History]

    B --> G[Compact / Snip]
    G --> H[Summary + Compact Boundary]
    H --> B
```

---

## 9. 一句话总结

Claude Code 的总体结构可以压缩成一句：

```text
main.tsx 装配运行时，QueryEngine 组织会话，query.ts 驱动 Agent Loop，Tool/Permission/Task/Extension 层负责执行能力，UI/State/Persistence 层负责长期可用性。
```
