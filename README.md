# MC Harness Bridge — Design

产品计划与架构文档，更新于2026-12-06。当前以已写明的功能实施为主，不追求在前期覆盖所有情况。

## 当前工作入口
- [当前需求核对与实施清单](requirements-checklist.md)：本版功能、状态、完成条件和当前处理方式。
- [卡点处理与待澄清项](open-items.md)：遇到具体问题再讨论。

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

细粒度权限、历史文件读取、Pi/DSH 扩展属于未来方向。Options 第一版只定义行为。首次全量/同入口矩形及分析角色恢复运行属于已确定功能；实施按当前清单推进。

跨模块规则只在公共文档定义，其他文档通过链接引用。需求决定、实现建议、暂缓讨论和技术验证不可互相替代。

文档通过独立分支和 Pull Request 起草、审阅。

快照讨论已启动：[需求与边界](mod/snapshots.md)、[26.2 验证与性能评估](mod/snapshot-validation.md)。

[实验分支与固定证据提交](evidence-index.md)；实验代码不再保存在design。

[模块化实施起点与障碍评估](implementation-readiness.md)。

[最新范围决定](decisions-2026-12-06.md)；[四项实验进展](bridge-core-progress.md)；[实验协议v1](protocol/v1.md)。

[补缺第二轮结果](bridge-core-round2.md)。

[项目哲学与能力边界](philosophy.md)。

[第一版模块化交付与验证](implementation-delivery.md)。

[单人、多人和WSL原生验证](platform-validation.md)。

[真实Lark聊天端到端验证](lark-e2e-validation.md)。

[截至2026-12-07的需求对照状态](status-2026-12-07.md)。
