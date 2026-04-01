# 从 0 到 1 复刻 Claude Code 最小内核指南

> 目标：不是复刻完整产品，而是抽出 Claude Code 的最小可工作内核（minimal viable agent runtime），让你理解它真正不可少的部分。

---

## 1. 先说结论：最小内核不需要全量 Claude Code

如果你想自己做一个“Claude Code 风格”的 coding agent，最小内核其实只需要 6 个模块：

1. **入口层**
2. **会话层**
3. **Agent Loop**
4. **Tool 抽象**
5. **Tool 执行器**
6. **基础权限层**

也就是：

```text
main
→ session engine
→ query loop
→ tools
→ tool executor
→ permissions
```

这 6 个拼起来，已经能形成一个可工作的 coding agent。

---

## 2. 最小目录建议

```text
mini-claude-code/
├── src/
│   ├── main.ts
│   ├── session/QueryEngine.ts
│   ├── runtime/query.ts
│   ├── runtime/Tool.ts
│   ├── runtime/tools.ts
│   ├── runtime/ToolExecutor.ts
│   ├── permissions/permissions.ts
│   ├── tools/FileReadTool.ts
│   ├── tools/FileWriteTool.ts
│   ├── tools/FileEditTool.ts
│   ├── tools/BashTool.ts
│   └── api/claude.ts
└── package.json
```

你一开始不需要：

- 复杂 UI
- MCP
- plugins
- skills
- task swarm
- worktree
- telemetry
- resume
- compact

这些都属于第二阶段能力。

---

## 3. 第一步：定义 Tool 抽象

最核心的是先定义统一 Tool 接口，例如：

```ts
export interface Tool<I = any, O = any> {
  name: string
  description: string
  inputSchema: any
  isReadOnly?: boolean
  isConcurrencySafe?: (input: I) => boolean
  call(input: I, context: ToolUseContext): Promise<O>
}
```

然后定义 `ToolUseContext`：

```ts
export interface ToolUseContext {
  cwd: string
  abortController: AbortController
  canUseTool(toolName: string, input: unknown): Promise<boolean>
}
```

这一步的目标是：

- 模型工具调用有统一落点
- query loop 不直接依赖具体工具实现

---

## 4. 第二步：先做 4 个最小工具

建议一开始只做：

1. `FileReadTool`
2. `FileWriteTool`
3. `FileEditTool`
4. `BashTool`

为什么？

因为这 4 个已经足够覆盖绝大多数 coding agent 基础动作：

- 看代码
- 写代码
- 改代码
- 执行命令

---

## 5. 第三步：写最小 QueryEngine

最小版 QueryEngine 不需要太复杂，职责只保留：

- 保存 `messages[]`
- 接收用户 prompt
- 调用 `query()`
- 流式或非流式返回结果

示意：

```ts
class QueryEngine {
  messages = []

  async submitMessage(prompt: string) {
    this.messages.push({ role: 'user', content: prompt })
    return await query({ messages: this.messages })
  }
}
```

真实 Claude Code 更复杂，但最小内核先不用一步到位。

---

## 6. 第四步：实现 Agent Loop

真正的核心就是这个：

```ts
while (true) {
  const response = await callClaudeAPI(messages, tools)

  if (response.stop_reason !== 'tool_use') {
    messages.push(response.assistantMessage)
    return response
  }

  for (const toolUse of response.toolUses) {
    const result = await toolExecutor.run(toolUse)
    messages.push(result)
  }
}
```

这段伪代码就是整个 Claude Code 精神内核。

---

## 7. 第五步：加入基础权限层

哪怕是最小版，也不要省略权限层。

最低限度你也应该有：

- 对 `BashTool` 执行前确认
- 对写文件类工具可配置确认
- allow once / deny 的基础逻辑

一个最小权限接口可以这样：

```ts
async function canUseTool(toolName: string, input: unknown) {
  if (toolName === 'Bash') {
    return askUserForApproval(input)
  }
  return true
}
```

这比裸奔执行要安全得多。

---

## 8. 第六步：加 ToolExecutor，而不是在 query 里硬写

即使是最小版，也建议单独拆一个 ToolExecutor。

原因：

- query loop 应只负责控制流程
- tool 查找、校验、权限、执行不该混进 loop
- 以后要加并发、取消、progress 时不会推翻结构

最小版 ToolExecutor 至少做：

- 按名称查找工具
- 校验输入
- 调权限
- 执行 `tool.call()`
- 生成标准 `tool_result`

---

## 9. 到这里你已经复刻了什么

做到上面 6 步，你就已经拥有一个能工作的最小 coding agent：

- 用户输入需求
- 模型可以决定调用工具
- 系统可以实际读写文件、跑命令
- 结果能再反馈给模型继续推理
- 危险动作有最基本权限控制

这就是 Claude Code 最关键的骨架。

---

## 10. 第二阶段再补什么

等最小内核跑稳，再按优先级加：

### 第 2 阶段
- 流式输出
- transcript 持久化
- file cache
- 更完善的权限规则

### 第 3 阶段
- slash commands
- React/Ink UI
- session resume
- compact

### 第 4 阶段
- tasks
- sub-agents
- worktree
- MCP
- plugins / skills

这条路线会比一开始就想“完整复刻 Claude Code”更稳得多。

---

## 11. 你真正不能少的东西

如果再压缩到最核心，只剩一句：

```text
统一 Tool 抽象 + Agent Loop + Tool Result 回灌
```

没有这三样，就不是 Claude Code 风格的 agent runtime，只是“能聊天的模型 + 一些散乱脚本”。

---

## 12. 最短结论

如果你想从 0 到 1 做一个 Claude Code 风格系统，别先追 UI、插件、MCP、swarm。

先把下面这条链跑通：

```text
用户输入
→ QueryEngine
→ query loop
→ tool_use
→ ToolExecutor
→ tool_result
→ 再回模型
```

这条链一旦稳定，后面所有复杂能力都只是往这条主链上叠层。
