# Claude Code 的 MCP、插件与 Skill 扩展体系

> 目标：解释 Claude Code 为什么不仅是一个内置工具箱，而是一个可扩展的 agent 平台。

## 1. 扩展体系的三层结构

从源码目录可以看出，Claude Code 的扩展能力至少有三层：

1. **MCP（Model Context Protocol）**
2. **Plugins（插件）**
3. **Skills（技能/知识能力包）**

可以粗略理解为：

```text
MCP    = 接外部工具/资源/服务
Plugin = 扩展本地产品能力与命令
Skill  = 注入任务知识、提示与轻量能力
```

这三层不是互斥关系，而是并行存在。

---

## 2. MCP：外部能力接入协议层

MCP 相关代码主要在：

- `src/services/mcp/`
- `src/tools/MCPTool/`
- `src/tools/ListMcpResourcesTool/`
- `src/tools/ReadMcpResourceTool/`
- `src/commands/mcp/`

### 2.1 MCP 解决的问题

Claude Code 的内置工具有限，但用户希望模型还能访问：

- 外部服务
- 企业内部系统
- 远程资源
- 第三方 API
- 浏览器/IDE/数据库等能力

MCP 就是统一接入这些能力的协议层。

### 2.2 MCP 在 Claude Code 中的形态

系统会：

- 读取 MCP server 配置
- 建立连接
- 拉取 tool / resource 定义
- 注册成模型可调用能力
- 通过 `MCPTool` 包装成统一工具接口

也就是说，MCP 最终会融入 Claude Code 原有的 tool runtime，而不是单独开一套执行体系。

---

## 3. Plugins：本地产品扩展层

插件相关代码主要在：

- `src/plugins/`
- `src/services/plugins/`
- `src/utils/plugins/`

### 3.1 Plugin 的定位

Plugin 更像是对 Claude Code 应用本身的扩展，而不只是单纯给模型多一个外部工具。

它可能扩展：

- 命令
- UI 行为
- 内建功能集
- 工具装配
- 启动或加载流程

### 3.2 插件与命令系统的关系

在 `commands.ts` 中可以看到：

- `getPluginCommands()`
- `getBuiltinPluginSkillCommands()`

说明插件可以直接向命令系统注入 command。

所以 Plugin 不只是“后台能力”，它也可能改变终端交互面。

---

## 4. Skills：知识/任务能力包

skills 相关代码主要在：

- `src/skills/`
- `src/skills/bundled/`
- `src/tools/SkillTool/`
- `src/utils/skills/`

### 4.1 Skill 的定位

Skill 比 MCP 和 Plugin 更轻，它更像：

- 任务说明书
- 领域知识包
- prompt 片段
- 轻量命令/能力封装

也就是说，Skill 往往不是底层基础设施，而是更贴近“让模型在某类任务上表现更好”。

### 4.2 SkillTool 的意义

Claude Code 通过 `SkillTool` 把 skill 纳入 agent loop。

这说明 skill 不是静态文档，而是可以在运行中按需触发、加载、注入到推理流程里。

---

## 5. 三层扩展机制的边界

虽然三者都叫扩展，但边界不一样：

## 5.1 MCP
- 面向协议化外部工具和资源
- 强调连接、调用、资源读取、认证

## 5.2 Plugin
- 面向本地产品能力扩展
- 强调命令、功能、运行时装配

## 5.3 Skill
- 面向模型行为增强
- 强调知识注入、任务引导、轻量能力调用

可以简单记成：

```text
MCP 接外部
Plugin 改产品
Skill 补知识与任务策略
```

---

## 6. 为什么 Claude Code 要同时保留三层

因为只靠其中一种不够。

### 只靠 MCP 不够
MCP 很适合接外部服务，但不适合承载大量本地产品逻辑。

### 只靠 Plugin 不够
Plugin 可以改产品，但对“给模型一段领域任务说明”来说太重。

### 只靠 Skill 不够
Skill 适合任务引导，但不能替代真正的外部协议接入和系统能力扩展。

因此三层共存是合理的架构选择。

---

## 7. 在 Agent Loop 里的汇合点

从整体架构看，这三套扩展最终都会汇入 Claude Code 的主 runtime：

- MCP 工具最终注册成工具能力
- Plugin 可能注入命令、能力或加载逻辑
- Skill 通过 SkillTool 或动态 prompt 注入运行过程

也就是说，虽然来源不同，但在执行期都会被收敛到统一 runtime 中。

---

## 8. 扩展体系的产品意义

这套设计带来的结果是：

- Claude Code 不只是一个写死的 CLI
- 它可以随着环境、组织、插件、协议接入而变化
- 它更像一个 agent 平台，而不是单一应用

换句话说，Claude Code 的架构是“可编排的”，不是“一次性打包完成后不再变化的”。

---

## 9. 最短结论

一句话：

**Claude Code 的扩展体系是三层并行结构：MCP 接协议化外部能力，Plugin 扩展本地产品能力，Skill 提供任务知识与行为增强。**

三者最终都会并入同一个 agent runtime，为模型提供更多能力和更强适配性。
