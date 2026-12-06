# MC Harness Bridge — Design

产品计划与架构文档，更新于 2026-12-02。按三个功能模块拆分；本次仅整理文档，没有改变已决定的范围或宣布实现通过验证。

## 公共入口
- [目标与版本范围](scope.md)
- [同一 Mod 的源世界／分析角色架构](mod/runtime-roles.md)
- [跨模块通信与加密](transport.md)
- [暂缓事项与技术验证](open-items.md)
- [研究证据](research.md)

## 三个模块
- [Fabric Mod](mod/README.md)：按源世界／分析角色提供读取、捕获、回复、恢复和运行控制，维护授权与服务端入口。
- [Go CLI 与配置管理器](cli/README.md)：Agent 命令接口、配置 GUI、镜像工作流与发布。
- [Harness 接入](agent-hooks/README.md)：Hermes、游戏内回报、Options 立项与未来扩展。

细粒度权限、历史文件读取、Pi/DSH 扩展属于未来方向。Options 第一版只定义行为。快照规格讨论已启动，镜像交付阶段仍未确定。

跨模块规则只在公共文档定义，其他文档通过链接引用。需求决定、实现建议、暂缓讨论和技术验证不可互相替代。

文档通过独立分支和 Pull Request 起草、审阅。

快照讨论已启动：[需求与边界](mod/snapshots.md)、[26.2 验证与性能评估](mod/snapshot-validation.md)。

[实验分支与固定证据提交](evidence-index.md)；实验代码不再保存在design。

[模块化实施起点与障碍评估](implementation-readiness.md)。

[最新范围决定](decisions-2026-12-06.md)；[四项实验进展](bridge-core-progress.md)；[实验协议v1](protocol/v1.md)。

[补缺第二轮结果](bridge-core-round2.md)。
