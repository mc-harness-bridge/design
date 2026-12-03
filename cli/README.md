# Go CLI 与配置管理器计划

更新：2026-12-02。需求决定与实现建议分别标注；尚未完成集成验证。

- CLI 是源端 Mod 与分析端 Mod 的共同客户端；源端捕获/读取/回复，分析端恢复/运行/检查/试验，内部游戏操作由 Mod 执行。见 [角色职责](../mod/runtime-roles.md)。
- 直接分发跨平台二进制；Agent 通过终端调用，非交互、结构化 JSON。
- 管理连接、token 引用、实例名、版本目录、Java 路径等配置；参考/导入 HMCL 分版本配置，缺失项由自身配置补全。
- 提供面向人类的配置 GUI。配置管理器不启动游戏，Agent 自己写终端命令执行。
- Agent 启动独立无头服务器运行快照切片或指定存档镜像，用于分析、复现、试验。用途及分析端 Mod 职责已定；快照规格讨论已启动，具体交付阶段仍待确定。
- 蓝图由 Agent 自行访问、解析和比较，本项目不做蓝图格式适配。

## 分文件
- [配置与 GUI](configuration.md)
- [快照与镜像工作流](snapshot-workflow.md)
- [安装与发布](distribution.md)

实现仓库：https://github.com/mc-harness-bridge/cli
连接约束见 [通信约定](../transport.md)，授权见 [Mod token 规则](../mod/authorization.md)。
