# Hermes Webhook 接入

更新：2026-12-01。需求决定与实现建议分别标注；尚未完成集成验证。

## 已确定目标
- 首个对接 Harness 为 Hermes；支持本机或服务器侧部署。
- 玩家 @ -> Mod 捕获上下文并关联快照 -> Webhook 触发 Hermes -> Agent 用 CLI 查询 -> CLI 将进度/结果交给 Mod，在游戏内回复。
- OP 签发 bot token 并绑定 Webhook；token 无限期，具体规则见 [授权](../mod/authorization.md)。
- 用户不在电脑前时，服务器上的 Hermes / CLI 仍可工作；也可由 Hermes 已有 Discord 接入触发任务。
## 待实现设计与验证
- 事件需要传递提问、玩家/服务器标识、快照引用；字段和任务关联协议尚未定案。
- Mod -> Hermes 的 Webhook 签名与 Agent -> Mod 的 bot token 分工是实现建议，具体按 Hermes 接口验证。
- Webhook 投递不阻塞游戏 tick；超时、重试、重复事件处理需设计。
- Minecraft 回报由 Agent 调用 CLI 实现，不假定 Hermes 原生有 Minecraft 投递目标。
- 优先验证官方 Webhook 配置+CLI 是否足够，再决定是否需要额外适配代码。
## 参考
https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/messaging/webhooks.md


## 使用说明与工具 skill 的必须内容
- 明确 @agent 捕获时机：机器停机、活塞运动和瞬态更新结束后最佳。
- 快照含运动活塞时，Agent 应读取并解释缺失/不一致标记。
- 不将 ROI 副本的随机刻、随机事件结果当作原世界后续结果的精确预测。

2026-12-06按用户要求以官方文档核对为当前小模块工作。已确认HTTP POST路由、generic签名、prompt模板、terminal工具配置；没有内置Minecraft投递目标，因此通过CLI回报。文档依据：https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/messaging/webhooks.md 。真实往返不作为当前四项实验前置条件。
