# 26.2 快照第一轮验证记录

本文件保留第一轮静态/类级验证记录；后续已运行Fabric隔离实验，最新状态见 [实验结果](snapshot-results.md)。下文“尚未”描述第一轮时点。

日期：2026-12-01。目标：官方 Java 26.2（protocol 776），server.jar SHA-1 823e2250d24b3ddac457a60c92a6a941943fcd6a。证据为本地官方字节码、Fabric 26.2 源码以及官方类运行测试。没有进行 Fabric 世界集成压测，不提供虚构毫秒数。

## 1. 自动保存及额外实体数据
已确认调用链：MinecraftServer.autoSave -> saveEverything(true,false,false) -> saveAllChunks -> ServerLevel.save -> ServerChunkCache.save / ChunkMap.saveAllChunks；实体另经 PersistentEntitySectionManager.autoSave -> EntityStorage。
computeNextAutosaveInterval 使用 max(100, tickrate*300)，正常 20 TPS 为 6000 tick，正常速度约五分钟；低 TPS 不保证墙钟五分钟，tick sprint 有另一分支。

ChunkMap 普通保存按可保存、可访问、脏数据等条件筛选，不保证所有已加载对象全部在本次被重新序列化。save 调用 SerializableChunkData.copyOf 后，后续序列化/写盘使用异步 Future；flush=false 不等待所有落盘。

Fabric BEFORE_SAVE/AFTER_SAVE 实际注入 saveAllChunks 的 HEAD/TAIL。因此可以随同保存触发采集额外元数据，但 AFTER_SAVE 不代表异步磁盘任务全部完成，不是原子快照提交点。只在 BEFORE_SAVE 写顺序、AFTER_SAVE 复制活动 region 文件不足以保证一致。

结论：复用保存生命周期及现有序列化组件具备实现基础；“额外元数据和全部区块在同一时间点且持久化成功”需要项目实现。建议独立 snapshot_id，把固定捕获边界取得的存档数据和顺序元数据写入独立目标，所有任务完成后再发布 manifest。不能直接向正在保存的源存档文件做无协调复制，也不能通过强制同步刷盘来承诺玩家无感。

基础存档之外的顺序信息可以作为快照旁车文件；不必修改源实体数据。该建议待原型验证。复用序列化不等于启用 Future 的任意日志/历史文件查询。

## 2. 活塞：已运行真实序列化往返测试
PistonMovingBlockEntity.saveAdditional 保存 blockState、facing、progress、extending、source。其中 progress 实际取 progressO。loadAdditional 将保存值同时赋给 progress 和 progressO。lastTicked、deathTicks 未在该方法保存。
SerializableChunkData.copyOf 调用 getBlockEntityNbtForSaving，运动活塞属于 BlockEntity，不在普通 Entity 存储列表里。

测试直接调用官方保存/加载方法，人工设置字段构造两种方向和三个进度，共六例；不是在真实运行世界中触发的机械装置测试。

| 伸出/收回（均测） | 源 progress | 源 progressO | 恢复 progress | 源 lastTicked | 恢复 lastTicked |
|---|---:|---:|---:|---:|---:|
| 两种 | 0 | 0 | 0 | 1234 | 0 |
| 两种 | 0.5 | 0 | 0 | 1234 | 0 |
| 两种 | 1 | 0.5 | 0.5 | 1234 | 0 |

六例断言通过。被移动方块信息与方向确实被序列化，因此不能表述为“常规存档完全不保存运动活塞”。可确认其不能完整保留测试中的瞬时状态。实际恢复后是否重复推动实体、影响下一 tick、出现方块缺失等，尚需世界集成测试。

标记可行性：捕获时从内存识别 PistonMovingBlockEntity，记录坐标及 progress/progressO 差异，随快照输出 state_loss/reconstruction_risk。缺失标记可嵌入 manifest，CLI 在 ROI 返回对应子集。若只在磁盘保存后检查，当前 progress 已丢失，无法还原差异，必须在采集时检测。

## 3. 运算顺序
EntityTickList.active 是 Int2ObjectLinkedOpenHashMap，forEach 按 values 迭代；增删与重加入会影响顺序。不能将真实顺序简化为初次加载顺序。
ServerLevel.tickNonPassenger 另处理乘客；实际调用顺序不只是一个平铺 Entity 列表。
Level.blockEntityTickers 是列表，pendingBlockEntityTickers 合并后迭代，并检查 removed 和 shouldTickBlocksAt。弱加载区块中存在的对象不等于当前执行 tick 的对象。
普通实体通过分区块实体存储保存；全维度 tick 排序不是可据存档恢复的显式契约。需要额外元数据以及在分析实例首个 tick 前恢复/验证顺序的机制。仅按顺序添加对象仍需测试，不宣称已经解决。

## 4. 全部已加载区块捕获开销
尚无可报告的全服耗时实测：当前没有快照实现、代表性测试世界及完整恢复验证。不能用一次活塞序列化测试推算服务器开销。

主要成本：
- 主线程枚举所有维度的已加载区块、复制区块/方块实体数据，采集 Entity 和 BlockEntity 顺序、加载状态、活塞标记。
- 后台编码、压缩、独立目标写盘，以及与原保存竞争带来的 CPU、IO、GC 影响。
- 一致性边界成本：固定一个 tick 的全量内存副本需要主线程时间与额外内存；分批复制降低单 tick 峰值但跨 tick，不具备同一时刻语义，除非实现版本化/COW 等额外机制。

建模（用于测量拆分，不是实测系数）：
T_capture ≈ 枚举区块 + Σ区块复制时间 + Σ实体/方块实体序列化时间 + 顺序和标记采集。
M_peak ≈ 捕获数据缓冲 + 编码/压缩缓冲 + 待写队列。
写盘最小量级由输出字节数/实际吞吐决定，不能当作主线程暂停时间。
顺序记录线性于普通实体和方块实体数量；紧凑的 UUID(16B)+序号(4B) 编码，10万普通实体仅这两个字段约2 MB，但不包含对象/JSON开销、状态、方块实体、NBT或区块。这不是总快照大小估计。

原自动保存只处理符合条件的区块并复用脏数据策略，全量快照不能假定与一次自动保存等价或零增量成本。

建议压测矩阵：已加载区块 1千/1万/5万；entity-ticking/block-ticking/仅加载多种比例；稀疏世界、容器密集、实体密集、运动活塞、多维度；记录实际 N/E/B、源存档配置和硬件。
对比：基线自动保存、自动保存+顺序旁车、独立全量快照、分批但标记跨 tick 的快照。
指标：主线程额外时间、tick p50/p95/p99/max、完整快照完成时间、峰值堆/GC、压缩前后字节、磁盘写入、区块/实体遗漏率、首次重建 tick 顺序。
20 TPS 的单 tick 预算为50ms；可用余量为50ms减基线耗时，不能用50ms直接当捕获预算。产品可接受阈值尚未确定。

## 后续动态验证
- 小世界：中途伸出/收回、粘液/蜂蜜推动实体，保存后恢复逐 tick 比较；应报告缺失/不一致而不是偷偷视为成功。
- Entity/BlockEntity 跨区块交错加载和卸载重载，验证恢复后的相对顺序、骑乘关系及弱加载资格。
- 捕获与自动保存重叠、异步写入失败、正在加载/卸载时，完整性标记必须准确。
- 多维度完整加载集合核对；未完成加载对象的包含规则待冻结。

## 可复现证据
工作区 work/snapshot-research/PistonRoundTrip.java、piston-roundtrip-results.txt 和各官方类 javap 输出。JDK 与依赖从前轮校验的官方服务端包/Temurin 获取；本轮仅运行类级测试，没有启动玩家服务器或修改源世界。

来源：
- https://raw.githubusercontent.com/FabricMC/fabric/26.2/fabric-lifecycle-events-v1/src/main/java/net/fabricmc/fabric/api/event/lifecycle/v1/ServerLifecycleEvents.java
- https://raw.githubusercontent.com/FabricMC/fabric/26.2/fabric-lifecycle-events-v1/src/main/java/net/fabricmc/fabric/mixin/event/lifecycle/MinecraftServerMixin.java
- https://piston-meta.mojang.com/mc/game/version_manifest_v2.json
