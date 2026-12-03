# 研究证据与验证状态

更新：2026-12-01。需求决定与实现建议分别标注；尚未完成集成验证。

- work/auth-research 下保存官方 26.2 元数据、校验过的服务端 JAR、javap 检查结果。未启动用户游戏，未实施世界修改。
- https://docs.fabricmc.net/26.2/develop/commands/basics
- https://piston-meta.mojang.com/mc/game/version_manifest_v2.json
- https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/messaging/webhooks.md

上面的 work/auth-research 是本地工作区根目录下的研究资料，不在此仓库内；尚未将 JAR/JDK 等大文件纳入版本控制。

[既有数据调查](mod/data-sources-research.md) 仅用于 Future，不能当作已完成集成测试。

第二轮已完成隔离Fabric保存/实体顺序恢复实验，见 [结果](mod/snapshot-results.md)。使用测试世界，不是用户游戏世界。

实验代码已归mod实验分支，固定提交与复现说明见 [证据索引](evidence-index.md)。
