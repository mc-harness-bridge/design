# Fabric Mod 计划

更新：2026-12-02。需求决定与实现建议分别标注；尚未完成集成验证。

- 同一 Bridge Mod 支持源世界角色与分析角色，负责游戏内部读取、快照恢复和运行控制；具体职责与限制见 [运行角色](runtime-roles.md)。
- 源世界角色：游戏运行时数据读取、玩家 @ 消息与上下文捕获、快照留存（可配置 TTL）、事件 Webhook、游戏内回报。既有文件和历史记录查询移至 Future，本版不实现。
- 可配置监听/不监听哪些玩家的 @；这与 API 授权名单分开。
- 管理 user/bot 身份、审批和 token；跟随 Minecraft/Fabric 更新。
- 专用服务器复用游戏现有监听端口，不额外开启 API 端口；单人模式允许另开仅绑定本机回环地址的接入端口。同端口专用连接分流及其加密仍需原型验证。

## 分文件
- [授权与 token](authorization.md)
- [配置加载](configuration.md)
- [运行时上下文与快照](runtime-context.md)
- [Future 数据读取](future-data-access.md)
- [数据源调查](data-sources-research.md)

实现仓库：https://github.com/mc-harness-bridge/mod
公共边界见 [项目范围](../scope.md) 和 [通信约定](../transport.md)。


- [快照核心需求](snapshots.md)
- [快照验证与开销](snapshot-validation.md)

- [重建阶段目标](snapshot-roadmap.md)
- [原型技术路线](snapshot-prototype.md)
- [同种子AFK实验方案](snapshot-benchmark.md)

- [实际实验结果](snapshot-results.md)
