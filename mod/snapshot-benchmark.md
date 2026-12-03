# 同种子 AFK 保存实验方案

更新：2026-12-01。结果见 [实验结果](snapshot-results.md)，以下保留执行条件与控制说明。

## 环境与材料
- 本机约32GB物理内存，24逻辑处理器；Java25；每次JVM Xms1G/Xmx6G。
- 官方26.2、Fabric Loader0.20.1、Fabric API0.161.0+26.2及隔离测试Mod。
- 服务端只绑定127.0.0.1:25585；offline-mode只用于测试，不验证账号认证。
- 不进入/修改用户的任何游戏存档。各次运行在 work/snapshot-lab/runs 下独立生成默认normal世界。
- 首个成功探路世界自动选择种子1716194581470727577，记录于日志。正式各组使用同一种子重新生成。

## 四组
|组|服务端view-distance|simulation-distance|额外实体捕获|
|---|---:|---:|---|
|baseline-8-controlled|8|8|关闭|
|capture-8-controlled|8|8|开启|
|baseline-32|32|32|关闭|
|capture-32|32|32|开启|

32按“游戏设置拉满”的半径含义准备，不是总量32×32。用户已被询问两者区别；未答复前按“设置拉满”假设执行。加载布局有边界和状态差异，必须报告实测holder/非空chunk数，不能用理论面积当实际结果。

## 玩家和时间
- Mod建立ServerPlayer加入玩家列表，使用无网络的测试连接，出生点驻留；创造模式避免死亡，非旁观者。客户端信息中的viewDistance明确设32。
- 此模拟玩家具备服务端实体/玩家列表身份，用于自然刷怪和距离管理，但不等同真实客户端的网络/渲染负载；需核对加载数及实体数。
- 执行time set midnight及26.2的gamerule minecraft:advance_time false。正常难度，保留默认自然刷怪/消失，不召唤mob。
- 至少6000 tick且至少300秒墙钟后保存；世界初始生成不计入这300秒。期间新增视距区块生成负载仍可能影响稳定性，记录实际elapsed和tick。

## 测量
- 两组都走原生saveEverything(true,true,false)，包含原生实体保存；开启组在BEFORE_SAVE额外记录EntityTickList序号、UUID和可保存实体NBT，形成不可变文本后异步写独立旁车文件。
- 记录BEFORE_SAVE hook耗时、实体数量、区块holder数、非空chunk数、旁车大小与后台写时、同步flush保存总时间。
- flush=true用于观察保存完成时间，不冒充原生自动保存flush=false的返回耗时；这不是全服固定tick完整快照性能测试。
- 实体重建和事件队列实验在计时保存完成之后进行，避免把验证本身计入捕获性能。
- 运行串行，模式只测一次，不给出统计显著性；同种子不保证自然spawn/despawn后的数量相同。
- 不采集方块实体顺序/全量区块快照的这个性能原型，不能拿其耗时当最终需求总开销。

## 排错与排除
探路baseline-8先后修正模拟连接协议/flush空通道问题；最终探路版本默认客户端视距2，故全部不作为正式A/B。失败世界保留在failed-setup-world*。正式组使用同一个最终实验JAR。

## 原始证据
本地工作区 work/snapshot-lab/src/lab/Lab.java、run-matrix.ps1、各runs下server.properties、lab-results.txt、console.txt、logs/latest.log和world。实验源码、脚本与精简结果保存在mod实验分支，design仅保存方案、结论与固定提交引用；不将JDK/依赖/测试存档纳入Git。

## 自动保存控制与正式组
探路baseline-8-final/capture-8在约6000tick原生自动保存后才计时，可能低估完整保存开销，排除出正式比较。正式四组为baseline-8-controlled、capture-8-controlled、baseline-32、capture-32；SERVER_STARTED将ticksUntilAutosave设为12000，避免五分钟计时保存前刚发生周期自动保存。仍使用普通区块保存逻辑，不能声称禁用了所有背景区块写入。

## 镜像重启顺序验证
完成capture-8-controlled并停服后复制其world到独立restore-8目录，携带entity-sidecar.txt；相同种子/视距设置启动。SERVER_STARTED执行tick freeze，等待400服务器tick让区块实体加载，比较UUID集合，无遗漏/新增才恢复EntityTickList排序；恢复后在首次解除冻结前检查完整UUID序列。本实验结束时不解除冻结，不验证后续多tick行为。

## 其他负载
各服务器测试串行运行；本机不是专用基准机。小规模活塞类级实验在等待期间运行，未与计时保存重叠，但不能声称机器完全无其他负载。每组一次，结果用于可行性观察，不用于统计结论。
