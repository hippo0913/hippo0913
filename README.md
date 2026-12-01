# Hi, I'm hippo0913 👋

Linux 终端重度用户，平时在 **Ubuntu / Zsh / Vim + Go / Python / K3s** 环境里写代码。

目前主要折腾 **AI Agent 工程化落地**——主力工具链是 **Google Antigravity（`agy` CLI）** 和 **Claude Code**。相比单次 Prompt 技巧，我更关心如何用 **Rules、Skills、Hooks、MCP、沙盒隔离与外围守护脚本**，让多个 AI Agent 在真实业务仓库和日常桌面里稳定协同干活。

> 📝 **技术博客（小河马的博客）**：[https://hippo0913.github.io/](https://hippo0913.github.io/)  
> 📡 **RSS 订阅**：[atom.xml](https://hippo0913.github.io/atom.xml) · 📚 **一手资料导航**：[AI Agent 学习资源汇总](https://hippo0913.github.io/claude-code-resources/) · 🙋 **关于我**：[About](https://hippo0913.github.io/about/)

---

## 博客核心专栏

| 专栏 | 聚焦主题 | 篇数 | 目录 |
| :--- | :--- | :---: | :--- |
| **Google Antigravity（AGY）工程化实战** | `agyr` 会话隔离、懒加载 MCP 代理、多会话 Chrome 护栏、双协议 Hooks、项目级极速门禁与跨机同步 | 6 | [阅读专栏 →](https://hippo0913.github.io/2026/11/28/antigravity/antigravity-advanced-series-index/) |
| **Google Antigravity（AGY）实战笔记** | CLI / 2.0 / IDE / SDK 全景拆解、沙盒治理、定制化扩展、Sidecars 与多 Agent 编排 | 15 | [阅读专栏 →](https://hippo0913.github.io/2026/11/28/antigravity/antigravity-series-index/) |
| **Claude Code 实战进阶** | 真实项目工作流、常见陷阱复盘、权限与上下文管理心法 | 10 | [阅读专栏 →](https://hippo0913.github.io/2026/04/07/ai-tools/claude-code-advanced-series-index/) |
| **Claude Code 从入门到上手** | 官方文档系统精读 + 实践对照，覆盖 Hooks、Skills、Subagents、MCP 与 Agent Harness | 32 | [阅读专栏 →](https://hippo0913.github.io/2026/03/12/ai-tools/claude-code-series-index/) |

---

## 精选实战文章

- **[从单机配置到跨机工程化：项目级极速门禁、三插件拆分与按需启停实战](https://hippo0913.github.io/2026/12/01/antigravity/adv-06-stop-hook-quality-gate-and-three-plugin-architecture/)**  
  将单机配置重构为可跨机同步的三插件架构与毫秒级项目质量门禁。
- **[多会话并行控 Chrome 不打架：标签归属隔离、桌面输入互斥与第六色状态灯实战](https://hippo0913.github.io/2026/11/30/antigravity/adv-05-multi-session-chrome-guard-and-orange-ui-state/)**  
  基于 CDP `targetId` 的双向 MCP 护栏代理、物理键鼠租约锁与终端状态可视化。
- **[项目级 `.agent/` 隔离、双协议 Hooks 与只读 DB/Redis 插件实战](https://hippo0913.github.io/2026/11/28/antigravity/adv-03-project-agent-isolation-hooks-and-readonly-mcp/)**  
  多人共享业务仓库下的零污染隔离、防逃逸 Hooks 校验与 K3s 只读查库插件。
- **[Claude Code 的超能力引擎：深入理解 Agent Harness](https://hippo0913.github.io/2026/03/31/ai-tools/claude-code-harness-engineering/)**  
  拆解包裹在 LLM 之外的 Harness 工程脚手架，理解长程 Agent 稳定执行的关键机制。
- **[Claude Code 写博客的完整工作流：我就是这么管理 30+ 篇文章的](https://hippo0913.github.io/2026/04/07/ai-tools/claude-code-real-project-blog-workflow/)**  
  基于 Skills、Hooks 护栏与 GitHub Actions 搭建自动化内容生产与发布流水线。

---

## 日常工具栈

- **AI Agent & Automation**：Google Antigravity (`agy` CLI) · Claude Code · MCP · Hooks / Skills / Subagents
- **Dev & Infra**：Go · Python · Linux (Ubuntu) · Zsh · Vim · Docker · K3s · GitHub Actions
