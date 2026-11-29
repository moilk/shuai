<p align="center">
  <img src="brand/out/exports/readme-256.png" width="128" alt="shuai 应用图标">
</p>

<h1 align="center">shuai</h1>

<p align="center">
  <b>支持 tmux 导航与 Claude Code 集成的 iPad SSH 终端。</b><br>
  <a href="README.md">English</a>
</p>

<p align="center">
  <img src="docs/assets/integration.webp" width="900" alt="shuai 在 iPad 上显示 tmux 侧栏、终端输出和 Claude Code 审批卡片，使用演示数据">
</p>

## 功能

- **SSH 直连。** 新主机通过连接验证后保存，可在主机编辑器中生成或导入 SSH 密钥。连接中断后自动重连。
- **tmux 导航。** 可选择已有会话或创建新会话。从侧栏浏览会话、窗口和窗格，或用快速切换器（⌘K）跳转。
- **原生 iPad 终端。** 支持内联输入法、硬件键盘快捷键、滚动历史和全屏模式。
- **Claude Code 集成。** 查看哪些窗格需要处理，直接在 App 内答复审批请求。可选的 ntfy 后台通知只发送状态。

## 安装

需要 iPadOS 18 或更高版本。在 Mac 上从源码构建，再通过 Xcode 安装到 iPad。个人安装可使用免费的 Apple 账户。 [安装指南（英文）](docs/user/installation.md)

## 文档

- [入门](docs/user/getting-started.md) · [Claude Code 集成](docs/user/claude-integration.md) · [键盘快捷键](docs/user/keyboard-shortcuts.md)
- [架构](docs/design/architecture.md) · [路线图](docs/roadmap.md) · [完整文档索引](docs/README.md)

## 参与贡献

欢迎提交 issue 和 PR。 [贡献指南](docs/development/contributing.md) · [安全问题报告](SECURITY.md) · [MIT 许可证](LICENSE)
