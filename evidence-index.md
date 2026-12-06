# 实验证据索引

更新：2026-12-03。源码与执行记录已迁移到实现仓库的实验分支；本仓库维护需求、方案、结论与技术路线。

- 管理约定：convention commit 2f0439c02b66cf5f3f468e087a29f67e5bf5c265，[规则](https://github.com/mc-harness-bridge/convention/blob/2f0439c02b66cf5f3f468e087a29f67e5bf5c265/experiments.md)。
- 快照实验：mod branch experiment/snapshot-reconstruction，commit 29968ff5cc3ad2decd834d3c11d31673d416f84b。
- [实验入口与构建说明](https://github.com/mc-harness-bridge/mod/blob/29968ff5cc3ad2decd834d3c11d31673d416f84b/experiments/snapshot-lab/README.md)
- [捕获原型](https://github.com/mc-harness-bridge/mod/blob/29968ff5cc3ad2decd834d3c11d31673d416f84b/experiments/snapshot-lab/Lab.java)
- [恢复变体](https://github.com/mc-harness-bridge/mod/blob/29968ff5cc3ad2decd834d3c11d31673d416f84b/experiments/snapshot-lab/LabRestore.java.txt)
- [精简原始结果](https://github.com/mc-harness-bridge/mod/tree/29968ff5cc3ad2decd834d3c11d31673d416f84b/experiments/snapshot-lab/results)
- [实验方案](mod/snapshot-benchmark.md)、[结果](mod/snapshot-results.md)、[技术路线](mod/snapshot-prototype.md)。

当前仅本地提交，尚未推送，上述固定GitHub链接需对应提交推送后才能访问。本地相邻mod仓库可通过git show加完整SHA及文件路径核对。引用不跟随分支头漂移。

迁移时新增参数化build.ps1和fabric.mod.json，两种Mod变体及活塞测试成功编译，常规/补充状态各6例重新运行通过；没有重新运行五分钟AFK基准，也不替换原始基准数字。

原始生成世界、完整日志、JDK/JAR等仍在本机工作区work/；results里的测试配置已清空自动生成管理密钥，测量字段和结果保留。详细不确定性见结果文档。

## 2026-12-06 四项实验
- Mod固定提交：[195a9f5f3a7383d678086fe2555bf40c3093f3ba](https://github.com/mc-harness-bridge/mod/tree/195a9f5f3a7383d678086fe2555bf40c3093f3ba/experiments/bridge-core)。
- Go固定提交：[6e7abe76c99c8e96201172ac121f4066abc331b3](https://github.com/mc-harness-bridge/cli/tree/6e7abe76c99c8e96201172ac121f4066abc331b3/experiments/bridge-core)。
- [进展与局限](bridge-core-progress.md)、[最小协议](protocol/v1.md)、[范围修订](decisions-2026-12-06.md)。
- 两仓使用experiment/bridge-core分支；仍仅本地提交，GitHub固定链接推送后生效。

## 2026-12-06 补缺第二轮
- [Mod代码和结果](https://github.com/mc-harness-bridge/mod/tree/94726fb26c2a849a07b2d6087e796a10c3bc333f/experiments/bridge-core)：94726fb26c2a849a07b2d6087e796a10c3bc333f。
- [Go实际协议客户端](https://github.com/mc-harness-bridge/cli/tree/d827bab59a61ca75ca11f8534783bc1dd854d6c1/experiments/bridge-core)：d827bab59a61ca75ca11f8534783bc1dd854d6c1。
- [验证报告](bridge-core-round2.md)。只本地提交，推送后远端固定链接生效。
