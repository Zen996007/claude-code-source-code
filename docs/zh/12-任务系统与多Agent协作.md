# Claude Code 任务系统与多 Agent 协作

> 目标：解释 Claude Code 为什么不只是单轮工具调用，而是能组织 task、sub-agent、team、worktree 等更复杂的执行方式。

## 1. 从单 Agent 到多执行单元

如果只有基础 agent loop，系统能力大致停留在：

- 读文件
- 改文件
- 跑命令
- 回答问题

但 Claude Code 明显往更复杂方向演化了，它引入了：

- `src/tasks/`
- `AgentTool`
- `Task*Tool`
- `Team*Tool`
- `utils/swarm/`
- worktree 相关能力

这说明它在逐步把“一个 agent”扩展为“多个可协作执行单元”。

---

## 2. Task 的定位

Task 是 Claude Code 中把大目标拆成可跟踪工作项的关键抽象。

常见相关工具：

- `TaskCreateTool`
- `TaskGetTool`
- `TaskUpdateTool`
- `TaskListTool`
- `TaskStopTool`
- `TaskOutputTool`
- `TodoWriteTool`

### 2.1 为什么要有 Task

因为很多 coding 任务并不是：

```text
用户提一个请求 → 一轮 loop 就结束
```

而更像：

```text
目标很大
→ 需要拆步骤
→ 需要记录进度
→ 需要跨多轮甚至跨多个执行单元继续做
```

所以 Task 解决的是“把 agent 的执行从即时回答提升到可跟踪工作流”。

---

## 3. `AgentTool`：生成新的执行单元

`AgentTool` 的存在说明 Claude Code 已经支持“代理调用代理”。

这带来的能力包括：

- 把大任务拆给子 agent
- 给每个子任务独立上下文
- 避免主对话上下文被细节污染
- 在复杂工作中保留更好的上下文隔离

这是一种非常典型的 agent architecture 进化路径：

```text
单上下文代理
→ 子代理委派
→ 多执行单元协作
```

---

## 4. `src/tasks/`：执行单元类型

从目录名能看到几种任务实现：

- `DreamTask`
- `InProcessTeammateTask`
- `LocalAgentTask`
- `LocalShellTask`
- `RemoteAgentTask`

说明 Claude Code 的任务系统不是单一线程模型，而是多种执行后端并存。

### 4.1 LocalShellTask
- 偏本地命令执行
- 适合 shell 类工作

### 4.2 LocalAgentTask
- 偏本地子 agent
- 保持 agent 语义，但在本机运行

### 4.3 RemoteAgentTask
- 远程会话或 bridge 场景下的代理执行

### 4.4 InProcessTeammateTask
- 同进程 teammate 模式
- 更轻、更快，但隔离性较弱

### 4.5 DreamTask
- 更偏后台思考或延迟执行概念
- 说明系统已经支持“不是马上返回”的执行模式

---

## 5. Team / Swarm：多 Agent 协作模型

源码里有：

- `TeamCreateTool`
- `TeamDeleteTool`
- `SendMessageTool`
- `utils/swarm/`
- `coordinator/`

这些模块说明系统不止支持“单个子 agent”，还在探索更系统化的协作：

- 多 agent 团队
- 消息通信
- 任务分配
- 协调模式
- worktree 隔离

这已经非常接近“agent swarm”或“协作式 coding runtime”的架构方向。

---

## 6. 为什么需要 worktree

当多个 agent 同时做事时，如果都在同一个工作目录里改文件，会遇到：

- 覆盖冲突
- 状态污染
- 分支混乱
- 难以审计

所以 worktree 的意义是：

```text
任务隔离 ≠ 目录隔离
必须显式提供目录级或 git worktree 级隔离
```

Claude Code 通过相关工具与 utils 支持这类能力，说明它并不满足于“只在一个 cwd 里乱改”。

---

## 7. Task 与 Agent Loop 的关系

Task 不是替代 agent loop，而是构建在其上。

可以理解为：

- **Agent loop**：负责一轮推理 + 工具调用
- **Task system**：负责把多轮推理组织成持续工作项
- **Agent/Team system**：负责把工作项拆给不同执行单元

所以这三者是层层叠加关系。

---

## 8. 为什么这套设计重要

如果没有 Task / Multi-Agent，Claude Code 只能做相对短平快的单线程工作。

有了这套体系后，系统可以逐步支持：

- 长任务
- 后台任务
- 并行子任务
- 复杂 repo 分工
- 目录隔离协作
- 更接近真实工程流程的执行方式

这也是 Claude Code 从“强一点的 CLI 助手”走向“工程代理平台”的关键一步。

---

## 9. 最短结论

一句话：

**Claude Code 的任务系统与多 Agent 协作层，目的是把单次对话式代理提升为可拆分、可跟踪、可并行、可隔离的工程执行系统。**

如果把 query loop 看作心脏，那么 task / team / swarm / worktree 就是它向更大规模执行扩展出来的四肢和神经系统。
