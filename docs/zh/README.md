# Claude Code 中文阅读文档索引

这套文档用于快速理解 `claude-code-source-code` 的整体架构、启动链路、Agent Loop、工具系统、权限系统、命令系统、扩展体系、任务体系、状态持久化与终端 UI 结构。

## 阅读顺序建议

### 第一轮：先抓主线

1. [06-启动流程与Agent-Loop分析.md](./06-启动流程与Agent-Loop分析.md)
2. [07-源码总览与阅读路线图.md](./07-源码总览与阅读路线图.md)
3. [08-工具系统分析.md](./08-工具系统分析.md)
4. [09-权限系统与安全模型.md](./09-权限系统与安全模型.md)

### 第二轮：看交互层与扩展层

5. [10-命令系统与REPL交互层.md](./10-命令系统与REPL交互层.md)
6. [11-MCP插件与Skill扩展体系.md](./11-MCP插件与Skill扩展体系.md)
7. [12-任务系统与多Agent协作.md](./12-任务系统与多Agent协作.md)

### 第三轮：看基础设施

8. [13-状态管理与会话持久化.md](./13-状态管理与会话持久化.md)
9. [14-终端UI与渲染架构.md](./14-终端UI与渲染架构.md)

### 进阶增强版

10. [15-核心文件逐行导读清单.md](./15-核心文件逐行导读清单.md)
11. [16-Claude-Code架构总图-Mermaid.md](./16-Claude-Code架构总图-Mermaid.md)
12. [17-从0到1复刻Claude-Code最小内核指南.md](./17-从0到1复刻Claude-Code最小内核指南.md)
13. [18-Claude-Code配置与使用指南.md](./18-Claude-Code配置与使用指南.md)

---

## 文档说明

- **06**：解释 Claude Code 如何从启动进入真正的 agent loop
- **07**：给出源码目录地图和推荐阅读路径
- **08**：解释 Tool 抽象、工具注册、工具调度与执行链路
- **09**：解释 allow once / allow always / deny / auto mode 等权限逻辑
- **10**：解释 slash commands、REPL、交互命令和命令路由
- **11**：解释 MCP、plugins、skills 这三层扩展机制
- **12**：解释 task、sub-agent、team/swarm/worktree 等协作模型
- **13**：解释 AppState、session transcript、resume、compact 等持久化能力
- **14**：解释 Ink/React 终端 UI 的组织方式与渲染分层

---

## 一句话总览

Claude Code 的底层可以抽象成四层：

```text
入口与运行时装配
→ 会话与Agent Loop
→ 工具/权限/任务/扩展执行层
→ UI、状态、持久化与外围基础设施
```

如果只想最快理解它怎么工作，就先看：

- `src/main.tsx`
- `src/QueryEngine.ts`
- `src/query.ts`
- `src/Tool.ts`
- `src/tools.ts`
- `src/services/tools/StreamingToolExecutor.ts`
