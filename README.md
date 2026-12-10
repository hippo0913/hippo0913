# Hi, I'm hippo0913 👋

Linux 终端重度用户，日常在 **Ubuntu / Zsh / Vim + Go / Python / K3s** 环境里写代码。

平时主要做两件事：一是折腾 **Google Antigravity（`agy` CLI）** 和 **Claude Code** 在真实业务仓库里的外围脚手架（Rules、Skills、Hooks、MCP、沙盒隔离与多会话并发护栏）；二是把 **Ubuntu 22.04 / 24.04 开发机与经典 Vim 9** 的配置整理成可复现、可回滚的脚本。

> **技术博客（小河马的博客）**：[https://hippo0913.com/](https://hippo0913.com/)（7 语种 · 82 篇原创）  
> **RSS 订阅**：[atom.xml](https://hippo0913.com/atom.xml) · **学习资料导航**：[AI Agent 资源汇总](https://hippo0913.com/claude-code-resources/) · **关于我**：[About](https://hippo0913.com/about/)

---

## 开源工具箱

| 项目 | 说明 | 协议 / 特点 |
| :--- | :--- | :--- |
| **[`ubuntu-dev-workstation-kit`](https://github.com/hippo0913/ubuntu-dev-workstation-kit)** | Ubuntu 22.04 / 24.04 暗色毛玻璃工作站模块化套件，涵盖 GNOME Blur、fontconfig/Fcitx5、经典 Vim 9（`vimplus`）与 `tmux`/Qt5/Chrome | MIT · 支持 `--dry-run`、`--only` 单模块与 `--restore` 回滚 |
| **[`agy-multi-session-kit`](https://github.com/hippo0913/agy-multi-session-kit)** | Google Antigravity（`agy` CLI）多会话并发套件：目录隔离启动器 `agyr`、Chrome MCP 标签归属护栏、物理键鼠租约锁与 6 色状态灯 | MIT · 纯 Python 标准库 + Zsh，零第三方依赖 |
| **[`hippo0913.github.io`](https://github.com/hippo0913/hippo0913.github.io)** | 个人 7 语种技术博客源码仓库（Hexo 7.3 + Butterfly 5.5 + 内容校验、翻译同步与多平台分发流水线） | GitHub Actions 自动构建与巡检 |

---

## 博客核心专栏

| 专栏 | 聚焦主题 | 篇数 | 目录 |
| :--- | :--- | :---: | :--- |
| **Ubuntu 开发工作站搭建实战** | Ubuntu 22.04/24.04 GNOME 暗色毛玻璃、字体与 Fcitx5、GRUB/GDM 锁屏、经典 Vim 9 + `vimplus` 美化与排坑速查、VS Code / `tmux` 统一 | 9 | [阅读专栏 →](https://hippo0913.com/2026/12/03/linux-tools/ubuntu-gnome/ubuntu-gnome-series-index/) |
| **Google Antigravity（AGY）工程化实战** | `agyr` 会话隔离、懒加载 MCP 代理、多会话 Chrome 护栏、双协议 Hooks、项目级质量门禁与跨机同步 | 6 | [阅读专栏 →](https://hippo0913.com/2026/11/28/antigravity/antigravity-advanced-series-index/) |
| **Google Antigravity（AGY）实战笔记** | CLI / 2.0 / IDE / SDK 结构拆解、沙盒治理、定制化扩展、Sidecars 与多 Agent 编排 | 15 | [阅读专栏 →](https://hippo0913.com/2026/11/28/antigravity/antigravity-series-index/) |
| **Claude Code 实战进阶** | 真实项目工作流、常见踩坑复盘、权限与上下文管理 | 10 | [阅读专栏 →](https://hippo0913.com/2026/04/07/ai-tools/claude-code-advanced-series-index/) |
| **Claude Code 从入门到上手** | 官方文档系统精读与实践对照，覆盖 Hooks、Skills、Subagents、MCP 与 Agent Harness | 32 | [阅读专栏 →](https://hippo0913.com/2026/03/12/ai-tools/claude-code-series-index/) |

---

## 精选文章

- **[不迁 Neovim：零侵入把经典 Vim 9 + vimplus 改造成现代暗色毛玻璃编辑器](https://hippo0913.com/2026/12/04/linux-tools/ubuntu-gnome/05-vim9-vimplus-frosted-glass-and-performance/)**  
  不改 `~/.vimplus/.vimrc`，仅通过 3 个用户文件完成 Catppuccin Mocha 透底、圆角实底浮窗、130ms 冷启动与大文件保护。
- **[Vim 9 + vimplus 升级与排坑速查：真彩失真、启动卡顿、CoC 与毛玻璃透明问题全解](https://hippo0913.com/2026/12/09/linux-tools/ubuntu-gnome/07-vim9-vimplus-troubleshooting-cheatsheet/)**  
  基于 Ubuntu 22.04 / 24.04 实测整理的 8 类高频故障对照表与最小修复命令。
- **[多会话并行控 Chrome 不打架：标签归属隔离、桌面输入互斥与第六色状态灯实战](https://hippo0913.com/2026/11/30/antigravity/adv-05-multi-session-chrome-guard-and-orange-ui-state/)**  
  基于 CDP `targetId` 的双向 MCP 护栏代理、物理键鼠租约锁与 6 色终端状态灯。
- **[从单机配置到跨机工程化：项目级极速门禁、三插件拆分与按需启停实战](https://hippo0913.com/2026/12/01/antigravity/adv-06-stop-hook-quality-gate-and-three-plugin-architecture/)**  
  把单机配置重构为可跨机同步的三插件结构与低延迟项目质量门禁。
- **[Claude Code 的超能力引擎：深入理解 Agent Harness](https://hippo0913.com/2026/03/31/ai-tools/claude-code-harness-engineering/)**  
  拆解包在 LLM 外层的 Harness 脚手架设计，看清长程 Agent 稳定执行的关键部件。

---

## 日常工具栈

- **AI Agent & Automation**：Google Antigravity (`agy` CLI) · Claude Code · MCP · Hooks / Skills / Subagents
- **Dev & Infra**：Go · Python · Linux (Ubuntu) · Zsh · Vim 9 · Tmux · Docker · K3s · GitHub Actions
