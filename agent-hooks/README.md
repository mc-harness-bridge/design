# Harness 接入计划

更新：2026-12-01。需求决定与实现建议分别标注；尚未完成集成验证。

- 首个 Webhook 对接对象为 Hermes；先按官方 webhook 能力设计接入配置/文档，是否需要额外适配器由对接验证决定。
- 用户离开电脑后，可由服务器侧 Hermes 和 CLI 持续工作。
- Pi / DSH 扩展格式分发保留为未来方向。
- 各平台便捷安装/一行安装保留原始目标；具体发布清单与脚本待设计。

## 分文件
- [Hermes Webhook](hermes-webhook.md)
- [Options 立项](options.md)
- [未来扩展](future-extensions.md)

接入仓库：https://github.com/mc-harness-bridge/agent-hooks
本模块可以由配置和文档组成，不预设必须开发独立软件。
