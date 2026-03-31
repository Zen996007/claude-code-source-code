# Claude Code 启动流程与 Agent Loop 分析

> 基于仓库当前源码结构的阅读结论，聚焦 `src/main.tsx`、`src/QueryEngine.ts`、`src/query.ts`。

## 1. 结论先行

Claude Code 的主运行链路可以概括为：

```text
CLI 启动
→ src/main.tsx
→ 初始化环境 / 配置 / 权限 / telemetry / plugins / MCP
→ 组装 tools / commands / app state
→ 启动 REPL 或 headless QueryEngine
→ 用户输入进入 QueryEngine.submitMessage()
→ QueryEngine 组装上下文并调用 query()
→ query() 执行模型 / 工具 / 结果回灌循环
→ 直到 stop_reason 不再是 tool_use
→ 输出最终文本
```

一句话总结：

- `src/main.tsx`：装配整个运行时
- `src/QueryEngine.ts`：管理会话生命周期
- `src/query.ts`：驱动真正的 agent loop

---

## 2. 启动流程分析

## 2.1 入口文件：`src/main.tsx`

`src/main.tsx` 不是简单入口，而是整个应用的组合根（composition root）。

它承担的职责包括：

- 启动早期性能打点
- 预取系统配置 / keychain / 认证相关数据
- 加载 CLI、settings、permissions、telemetry、MCP、plugins、skills 等模块
- 解析运行模式（交互式 / headless / remote / resume 等）
- 构造 tools、commands、app state、session 上下文
- 最终拉起 REPL 或 QueryEngine

### 2.1.1 启动早期 side effects

文件最前面就执行了几项工作：

- `profileCheckpoint('main_tsx_entry')`
- `startMdmRawRead()`
- `startKeychainPrefetch()`

作用：

- 记录启动性能点
- 并发读取 MDM 配置
- 并发预取 keychain 中的认证信息

说明这个 CLI 非常重，因此启动阶段会主动并发预热 IO，减少后续阻塞。

### 2.1.2 全局能力初始化

从导入结构和 README 可以确认，启动过程中会接入这些核心能力：

- 全局配置与 managed settings
- telemetry / analytics / GrowthBook
- policy limits
- model 选择与 capability 初始化
- tool permission context
- MCP 配置与工具注册
- 插件与 bundled skills
- session 持久化与恢复
- git/worktree/remote/bridge 等上下文

可以理解为：

```text
把“当前机器 + 当前用户 + 当前目录 + 当前配置 + 当前功能开关”
装配成一个完整运行时
```

### 2.1.3 运行模式分发

`main.tsx` 同时是模式路由器，能够分发到：

- 交互式 REPL
- SDK / headless 模式
- remote / bridge 模式
- session resume
- setup / login / mcp 管理等命令模式

所以它本质上不是单一聊天入口，而是 Claude Code 整个程序的启动调度中心。

### 2.1.4 进入会话执行

完成上述装配后，程序最终会进入两类执行路径：

1. **交互式路径**：通过 `launchRepl()` 启动终端 REPL
2. **非交互 / SDK 路径**：进入 `QueryEngine`

无论走哪条路，真正的消息处理最终都会流向 QueryEngine 与 query loop。

---

## 3. 会话层：`src/QueryEngine.ts`

`QueryEngine` 负责的是**会话级 orchestrator**，不是单次 API 调用封装。

### 3.1 核心职责

从源码可见，它维护的状态包括：

- `mutableMessages`
- `abortController`
- `permissionDenials`
- `totalUsage`
- `readFileState`
- `discoveredSkillNames`
- `loadedNestedMemoryPaths`

这说明它负责持续维护整个会话，而不是每次请求都从零开始。

### 3.2 对外接口

其核心接口为：

```ts
submitMessage(
  prompt: string | ContentBlockParam[],
  options?
): AsyncGenerator<SDKMessage>
```

这个接口说明两件事：

1. 会话的基本执行单位是一条新消息（一个 turn）
2. 输出是流式的，而不是一次性返回完整结果

因此 QueryEngine 能逐步向上层发出：

- 文本增量
- progress 事件
- tool use/tool result 相关消息
- 最终 assistant 输出

### 3.3 `submitMessage()` 的主要工作

在进入 `query()` 之前，`submitMessage()` 会先完成：

1. **准备 turn 级状态**
   - 重置本轮临时状态
   - 更新 usage / abort / permission 等上下文

2. **处理用户输入**
   - 调用 `processUserInput()`
   - 识别普通 prompt、slash commands、meta 输入、结构化输出等情况

3. **组装 system prompt**
   - 调用 `fetchSystemPromptParts()`
   - 调用 `loadMemoryPrompt()`
   - 将 tools、commands、memory、cwd 等因素拼接成最终上下文

4. **写 session transcript**
   - 通过 `recordTranscript()` 等机制持久化消息
   - 支持后续 resume / continue

5. **进入 `query()`**
   - 将本轮已经准备好的上下文交给主 agent loop

---

## 4. 核心循环：`src/query.ts`

如果只用一句话定义：

> `src/query.ts` 是 Claude Code 的 agent loop 实现。

最小模型如下：

```text
while (true):
  调模型
  如果模型请求工具:
    执行工具
    将结果回灌到 messages
    继续下一轮
  否则:
    返回最终文本
    break
```

Claude Code 的复杂度很高，但底层仍然遵循这个闭环。

---

## 5. Agent Loop 的主链路

## 5.1 输入进入

当用户输入到达后，执行链路为：

```text
用户输入
→ QueryEngine.submitMessage()
→ 预处理输入 / system prompt / memory / commands
→ query()
```

## 5.2 调用模型

`query()` 会将当前 `messages[]`、system prompt、tools 定义等一起发送给 Claude Messages API。

## 5.3 判断返回类型

核心判断点是：

```text
stop_reason == "tool_use" ?
```

- 如果是 `tool_use`：说明模型还未结束，而是希望运行一个或多个工具
- 如果不是：说明当前轮已经可以输出最终文本

## 5.4 工具执行

当模型返回工具请求时，运行时会执行如下流程：

```text
assistant 输出 tool_use
→ runtime 解析工具名和参数
→ 权限系统判断是否允许执行
→ 执行 tool.call()
→ 生成 tool_result
→ 将 tool_result 追加回 messages[]
→ 再次调用模型
```

这就形成了标准代理闭环：

```text
LLM 决策 → Runtime 执行 → 结果回灌 → LLM 再决策
```

## 5.5 结束条件

当模型不再返回 `tool_use`，而是给出普通文本回复时，这一轮 loop 结束，并将最终输出返回用户。

---

## 6. `messages[]` 为什么是核心

整个 agent loop 的上下文载体就是 `messages[]`。

里面可能包含：

- user message
- assistant text
- assistant tool_use block
- tool_result
- system/generated messages
- compact summary / compact boundary

Claude Code 的运行并不是靠一堆隐式魔法状态推进，而是靠不断向 `messages[]` 追加新事件来驱动下一轮推理。

换句话说：

```text
messages 进
→ 模型读取 messages
→ 产生新 block
→ runtime 执行副作用
→ 结果写回 messages
→ 再次喂给模型
```

---

## 7. Query Loop 之外的生产级增强

Claude Code 并不是“裸 while 循环”，它在 loop 周围叠加了大量生产能力。

### 7.1 Usage / Cost 统计

相关模块包括：

- `accumulateUsage`
- `updateUsage`
- `getModelUsage`
- `getTotalCost`
- `getTotalAPIDuration`

说明每轮请求及整个 session 的资源消耗都会被累计和追踪。

### 7.2 权限拒绝回灌

工具被拒绝时，不是简单报错退出，而是会生成一个失败性质的 `tool_result` 回灌给模型。

这让模型知道：

- 工具没执行成功
- 失败原因是权限拒绝

随后模型可以调整策略，例如：

- 改用别的工具
- 请求用户授权
- 输出手动执行方案

### 7.3 文件状态与快照

从相关 imports 可见，系统维护了文件状态缓存与快照能力，例如：

- `fileHistoryMakeSnapshot`
- `fileHistoryEnabled`
- `cloneFileStateCache`

说明文件类工具执行前后会做额外保护和状态跟踪。

### 7.4 上下文压缩

长会话中会触发 compaction / snip 相关机制，避免上下文无限膨胀。

可见能力包括：

- compact metadata
- `snipCompact`
- `snipProjection`

### 7.5 MCP / Skills / Plugins 统一接入

`query()` 本身不关心工具是内置的还是外部扩展的，只关心统一工具接口。

因此它可以调度：

- built-in tools
- MCP tools
- skills
- slash-command skill tools
- plugins 暴露的能力

---

## 8. 工具执行并非直接硬编码在 query 中

从目录结构与 README 可以确认，工具执行还有一层专门调度组件，例如：

- `StreamingToolExecutor`
- `toolOrchestration`

这层负责处理：

- 工具并发与串行策略
- 执行进度回报
- 中断与取消
- 结果格式化与映射

因此整体架构是：

```text
Query Loop
→ Tool Executor / Orchestration
→ Tool.call()
→ Tool Result 回灌
```

这样做能让主 loop 保持清晰，而把工具细节下沉到执行层。

---

## 9. 推荐源码阅读顺序

如果目标是吃透 Claude Code 的核心执行模型，建议按以下顺序阅读：

1. `src/main.tsx`
   - 理解启动、模式分发、全局装配

2. `src/replLauncher.tsx`
   - 理解 REPL 如何接入消息处理

3. `src/QueryEngine.ts`
   - 理解 turn 生命周期、会话状态、流式输出

4. `src/query.ts`
   - 理解模型-工具-结果回灌的核心循环

5. `src/Tool.ts`
   - 理解统一工具接口

6. `src/tools.ts`
   - 理解工具注册与启用逻辑

7. `src/services/tools/StreamingToolExecutor.ts`
   - 理解工具调度层

---

## 10. 总结

Claude Code 的核心不是单次“聊天请求”，而是一个完整的代理运行时：

- `main.tsx` 负责装配运行时
- `QueryEngine.ts` 负责管理会话与 turn 生命周期
- `query.ts` 负责执行 LLM ↔ tools ↔ tool_result 的循环

最终它的底层模型非常清晰：

```text
用户输入
→ 会话引擎组装上下文
→ 模型决定是否调用工具
→ 运行时执行工具
→ 结果写回上下文
→ 模型继续推理
→ 直到输出最终答案
```

这就是 Claude Code 作为 coding agent 的最核心机制。
