# Claude Code 命令系统与 REPL 交互层

> 目标：解释用户显式输入 `/command` 时，系统是如何解析、路由、执行并在终端 UI 中反馈结果的。

## 1. 命令系统和工具系统是两套入口

Claude Code 里最容易混淆的是 command 和 tool。

它们的区别是：

- **Command**：用户显式输入，例如 `/help`、`/model`、`/permissions`
- **Tool**：模型在推理过程中发起的 `tool_use`

所以命令系统解决的是：

```text
用户如何直接控制 Claude Code 本身
```

而工具系统解决的是：

```text
模型如何在推理过程中调用能力
```

---

## 2. `commands.ts`：命令注册总表

`src/commands.ts` 是 slash command 的注册中心。

它聚合了：

- 大量 built-in commands
- feature flag 控制的 commands
- skills 动态提供的 commands
- plugins 动态注入的 commands

这说明命令系统本身是可扩展的，不只是写死在源码里的一堆常量。

---

## 3. 命令的类型

从 `commands.ts` 的组织方式看，命令大致可以分成几类：

## 3.1 配置与环境类

例如：

- `/config`
- `/permissions`
- `/model`
- `/theme`
- `/env`
- `/status`

这类命令负责控制当前运行环境。

## 3.2 会话与上下文类

例如：

- `/resume`
- `/session`
- `/memory`
- `/compact`
- `/rewind`
- `/summary`

这类命令围绕会话生命周期和上下文管理展开。

## 3.3 开发工作流类

例如：

- `/review`
- `/diff`
- `/branch`
- `/tasks`
- `/agents`
- `/mcp`
- `/plugin`

这类命令更偏“产品能力入口”。

## 3.4 引导与帮助类

例如：

- `/help`
- `/doctor`
- `/onboarding`
- `/release-notes`

---

## 4. REPL 在整个系统中的角色

REPL 是 Claude Code 交互式模式的承载层。

它不是核心智能循环本身，而是负责：

- 接收用户输入
- 区分普通 prompt 与 `/command`
- 展示 assistant 消息、工具进度、权限提示
- 把用户操作桥接到 QueryEngine 和命令系统

也就是说：

```text
REPL = 交互壳
QueryEngine = 会话引擎
query.ts = Agent Loop
```

---

## 5. 用户输入的分流逻辑

一个用户输入进入系统后，首先要判断它是什么：

```text
普通自然语言？
还是 /command？
还是其它 meta 输入？
```

这里通常会经过：

- `processUserInput()`
- command 解析逻辑
- REPL / structured IO 层的输入处理

如果识别为 `/command`，就不必按普通 prompt 送进模型主循环，而是可能直接走本地命令处理流程。

---

## 6. 命令为什么不是全部走模型

因为很多命令其实是“控制系统本身”，而不是让模型回答问题。

例如：

- 查看当前配置
- 切换 model
- 修改 permissions
- 恢复会话
- 查看使用统计

这类动作更适合：

- 直接执行本地逻辑
- 快速返回结构化结果
- 不消耗额外模型回合

所以 Claude Code 的命令系统本质上是：

```text
一套本地优先的控制平面
```

---

## 7. 命令系统的可扩展性

从 `commands.ts` 可以看出，命令来源不止一处：

- 内建命令
- `getSkillDirCommands()`
- `getBundledSkills()`
- `getPluginCommands()`
- `getBuiltinPluginSkillCommands()`

这说明命令系统支持动态装配。

也就是说，Claude Code 并不是只有“固定的一套 `/命令`”，而是会根据：

- skills
- plugins
- feature flags
- 当前环境

动态决定最终可见命令集。

---

## 8. 命令与 UI 组件的关系

命令的结果不一定都是纯文本。

在终端 UI 中，命令可能触发：

- 配置面板
- 对话框
- 权限提示
- session chooser
- onboarding wizard
- 错误/警告弹层

因此很多命令的实现天然会和：

- `src/components/`
- `src/dialogLaunchers.tsx`
- `src/interactiveHelpers.tsx`

耦合。

这也是为什么 command system 不能简单看成“命令行 parser”。

它更像一个：

```text
面向交互式终端产品的控制路由层
```

---

## 9. 命令、REPL、Agent Loop 三者关系

这三层经常会被混在一起，实际上职责很清楚：

### 命令系统
- 处理 `/xxx`
- 控制程序本身

### REPL
- 承担终端输入输出交互
- 展示消息、进度、状态、权限提示

### Agent Loop
- 处理真正的模型推理和 tool use
- 在需要时调用工具并回灌结果

可以画成：

```text
用户输入
→ REPL
  ├─ 如果是 /command → 命令系统
  └─ 如果是普通 prompt → QueryEngine → Agent Loop
```

---

## 10. 最短结论

一句话：

**Claude Code 的命令系统是用户控制面的入口，REPL 是交互壳，Agent Loop 是智能执行内核。**

三者配合起来，Claude Code 才既像一个终端应用，又像一个会干活的 coding agent。
