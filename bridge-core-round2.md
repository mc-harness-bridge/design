# 补缺验证第二轮（2026-12-06）

本轮在现有experiment/bridge-core分支继续追加，不重写前轮证据；全部为隔离测试服，不进入产品main。

## 实际结果
|验证|结果|限制|
|---|---|---|
|游戏协议与TLS同端口|真实TCP协议客户端完成LOGIN/CONFIGURATION，进入PLAY，60秒保持；期间TLS info看到players=1，快照/TLS查询成功|离线账号、禁用压缩；未验证正版认证、GUI/模组客户端或长时压力|
|畸形帧|非JSON、70KB超长行连接关闭；后续TLS/Minecraft status正常|不是全面模糊测试和DoS测试|
|快照失败|复制中注入、发布前注入、非法矩形均失败且无父manifest发布|未做掉电fsync或磁盘耗尽测试|
|一致性变化检测|修改加载票据后立即捕获出现metadata_changed_during_save；稳定后成功|哈希和元数据复核不是任意异步线程的全局锁|
|非空pending恢复|2 active + 1 pending方块实体、4普通实体、45加载级别核对通过|pending为测试人工从active移入，尚未覆盖自然产生时机|
|恢复不部分应用|在末地加入不存在ticker后失败；前后metadata完全相同|只覆盖本样例；生产需更完整恢复状态管理|
|ROI重启|[-1,-1]..[1,1]独立副本成功启动；9区块、1方块实体核对通过|未保证边界外不生成及后续运行等价|
|启动完整性校验|篡改level.dat时在世界加载前拒绝；正确文件启动/恢复成功|尚非完整恶意快照导入防护|

## 代码变化
- snapshot在所有输出（含矩形）成功后才原子rename父manifest。原型此前先发布再裁剪的顺序已修正。
- 捕获在flush前后、复制后复核加载元数据，逐文件比对源/副本哈希并复核源文件集合，变化则拒绝。
- restore分为全维度验证和统一应用两阶段，增加普通实体及pending顺序恢复；不在验证过程中重排前面的维度。
- analysis在初始化时验证manifest文件哈希与路径边界。
- ROI包增加26.2必需的全局world data和datapacks，过滤维度/区块、实体顺序、active/pending ticker，保留完整垂直高度。
- 捕获入口仍是同一个snapshot，首次全量，后续可指定rectangle；性能不设门槛。

## 不能混淆的边界
本版实体顺序重建仍需补34级对象语义、原ticket类型/期限、真实骑乘和后续tick行为。当前加载恢复只是用FORCED票据回填记录级别，不能声称全部加载机制恢复。
ROI携带全局data可能保留跨区域全局状态，原版加载可能生成矩形外边界，不承诺物理隔离和行为等价。当前证明可启动、目标集合恢复与文件裁剪，未来需要在分析运行中限制边界。
测试控制fixture/unfreeze-test/stop-test仍仅用于隔离世界，禁止发布给源端生产用户。
同端口TLS识别仍需完善碎片/慢连接/误判与代理兼容；真实协议客户端不是完整玩家GUI体验。

## 复核资料
mod实验目录results包含login-coexistence、failure-injection、invalid-frames、pending-restore、restore-negative、roi-integrity-boot、integrity-rejection文本。源码与固定提交由证据索引指向。研究用世界/证书/token仍仅留本地work/bridge-core。
