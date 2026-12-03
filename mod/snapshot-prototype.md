# 快照原型技术路线

更新：2026-12-02。当前原型结果与局限将随实验补充。

## 自动保存扩展
测试Mod监听Fabric BEFORE_SAVE。在服务器游戏线程枚举EntityTickList，记录顺序、UUID和实体NBT，先复制成不可变字符串，再通过CompletableFuture后台写旁车文件。保存与旁车共享本次测量时点；同步flush原存档仍可能有排队写入，完整原子manifest/崩溃恢复未实现。此实验验证挂钩和数据采集，不声称具备成品快照事务。

## 实体顺序恢复
从实际自然生成实体的NBT调用官方EntityType.loadEntityRecursive，得到新的实体对象；建立UUID映射。先将新对象反序插入独立EntityTickList，验证负对照不同，再按记录顺序移除/插入并验证迭代UUID序列。对象不加入活动世界，避免重复UUID影响源实验。该实验可验证“存储顺序+UUID映射+首tick前构建有序集合”路线；不能代替整世界重启、骑乘、方块实体和多tick行为验收。
生产路线由同一个 Bridge Mod 的分析角色执行（见 [角色职责](runtime-roles.md)），需在镜像恢复时先阻止首tick，再等所需实体/区块加载完成、恢复各维度顺序和tick资格，校验后释放tick。仍需设计恢复边界和未加载对象处理。

## 活塞补充状态
已执行6组官方类级测试：保存/加载常规字段后，补回progress、progressO、lastTicked、deathTicks，伸出/收回三种进度均恢复当前progress和lastTicked。当前测试先把额外字段写入压缩NBT文件，再读回赋值，没有完整活塞世界重启，不证明未来物理行为一致；lastTicked与世界gameTime基准也需一起恢复或换算。
候选路线：普通方块实体NBT + 额外瞬态字段 + 方块实体ticker顺序 + Block event队列 + 捕获tick阶段。不能只补progress就宣布机器等价。

## Block event
官方ServerLevel使用ObjectLinkedOpenHashSet<BlockEventData>保存待处理事件，另有blockEventsToReschedule列表。runBlockEvents按removeFirst顺序取出；尚不能tick的位置会延后；执行时检查位置上的块类型再调用triggerEvent。音符盒确实调用Level.blockEvent。
BlockEventData包含pos、block、paramA、paramB，可用注册标识代替Java对象引用持久化；要保留顺序和去重语义。已通过的三事件队列原型只验证记录和出队顺序，不执行真实机器/声音事件。
Block events不同于scheduled block/fluid ticks，两者不能互相代替。生产恢复必须在正确tick阶段回填，避免重复/漏发和加载引发的额外更新。

## 异步边界
用户提出每个区块同刻把副本交给捕获线程：方向成立，前提是交付内容为不再变化的副本。原版逻辑中区块不是各自在独立线程同时拥有可冻结的世界；枚举、实体序列化和深复制仍消耗游戏线程时间。
后台可做压缩、编码中已安全脱离世界对象的部分、写盘和传输。不能把LevelChunk/Entity可变引用直接交给后台就视为同刻副本。
在同一个tick边界依次复制所有目标、期间不推进世界逻辑，可获得逻辑同tick边界，但会延长该tick；跨tick分批则必须标记时间范围，除非另做COW/版本化机制。

## 最新实验状态
见 [结果](snapshot-results.md) 与 [测试源码](https://github.com/mc-harness-bridge/mod/blob/29968ff5cc3ad2decd834d3c11d31673d416f84b/experiments/snapshot-lab/README.md)。


## 已验证的镜像启动路线
restore-8从实际保存世界重启，启动时freeze；400服务器tick后，179个实体集合完全匹配，原顺序不同；在真实ServerLevel的entityTickList中按旁车UUID恢复后完全相同，尚未解除冻结。结果见snapshot-results.md。
产品实现不能依赖固定等待400tick，应等待所需区块/实体加载完成并校验集合，超时或缺失时拒绝声称完整恢复。测试反射字段访问应在正式Mod中改为受版本约束的Mixin/accessor，恢复必须在游戏线程、迭代之外执行。
