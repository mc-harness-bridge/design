# 第一版模块化实现与验证记录

日期：2026-12-06。正式实现位于独立功能分支，实验分支保留。不是将含fixture/stop-test的实验Mod直接发布。

## 模块交付
- mod/feat/mod-foundation：Fabric26.2/Java25工程，配置/授权/指令、传输、游戏读取和Webhook、快照打包/留存/分块读取、分析恢复与运行控制分别分文件。
- cli/feat/cli-foundation：Go命令、配置、TLS客户端、快照下载、配置GUI、HMCL实例导入、分析初始化与发布脚本。
- agent-hooks/feat/hermes-integration：Hermes配置示例和可安装skill；不创建额外分析引擎。
- 原始源码与可复现构建步骤以各仓README为准。Gradle构建不再只依赖本机研究目录。

## 新建与读取
snapshot.create每次新建最新捕获；snapshot.list/read与CLI download访问保留ID，不触发捕获。TTL过期不再可读。对已下载开放数据的离线裁剪、比较和分析由Harness通用工具负责，见 [哲学](philosophy.md)。

## 现场集成验证
Windows，JDK25，Fabric Loader0.20.1/API0.161.0+26.2；隔离源实例127.0.0.1:25586，分析实例25587，测试存档复制到work/production-smoke。

|场景|已观察结果|
|---|---|
|正式CLI -> 正式Mod|TLS info/world.query成功，source调用analysis.status明确role_denied；实验stop-test不存在|
|请求/审批/领取|真实协议连接的WireProbe经游戏命令上下文执行request；OP编辑JSON approved并reload；status批准，claim成功；再次claim拒绝；保存为claimed+64位摘要，无明文token字段|
|无效配置重载|畸形JSON reload失败，已有有效token仍能info；修复配置后reload成功|
|禁用凭据|配置enabled=false并reload后同token返回unauthorized；重新启用可恢复|
|运行时读取和回复|player位置/朝向/手持物品/背包/指向返回；hopper状态可读；chat.reply向在线测试玩家返回delivered|
|新建全量快照与下载|含2个漏斗和5个普通实体的快照约4.53MB；真实分块网络下载完成且size/SHA256匹配|
|旧快照读取|源服重启后可列出旧ID；旧ID再次下载SHA相同，列表数量不增加|
|TTL|测试把一条保留记录时间改到过期，list不再返回该ID且zip清理|
|分析实例|CLI init-analysis写独立配置/凭据，通用解压后由终端启动Java；读取同一快照，非空运行顺序恢复ready|
|运行控制|分析暂停状态step5后gameTime恰好增加5；resume/pause成功，副本hopper状态可读|
|真实运动活塞标记|隔离源服原版命令freeze、建活塞/石头/电源、step1，查询为moving_piston；矩形新快照返回两条可定位警告，下载manifest同样有两条|
|@agent Webhook|真实Minecraft聊天包触发已授权WireProbe的@agent；Mod捕获上下文/新快照，向本地接收器POST；接收器独立验证Hermes V2 HMAC、时间戳、请求ID、玩家、问题和快照元数据|

@agent验证使用本地接收器，不冒充真实Hermes推理；CLI聊天回复另独立验证。模拟/协议客户端不是GUI点击操作的替代证明，click-to-copy内容由原生聊天组件发送。

## 集成发现并修复
1. SERVER_STARTING调用freeze时PlayerList尚未初始化导致NPE：冻结移到SERVER_STARTED、正常tick前。
2. 原版启动在SERVER_STARTING前改写level.dat：完整性校验提前到世界存储打开时、原版改写之前，不能通过忽略level.dat哈希规避。
3. ItemStack组件曾输出Java对象地址：改成游戏注册表感知的结构化序列化，空手为{}。
4. 旧快照描述中的通用Map数字会变浮点：警告改为带int坐标的记录类型。
5. @玩家过滤与API白名单分开配置；不以一个用户是否有token代替独立监听过滤。

## 构建与模块测试
- Gradle Java25 build通过，产出mod/build/libs/mc-harness-bridge-0.1.0.jar。
- CLI go test ./...、go vet ./...通过；含TLS、损坏下载不覆盖目标、配置GUI跨源/CSRF、HMCL导入及analysis凭据哈希测试。
- CLI六个目标二进制交叉编译；Windows amd64安装器校验和与运行验证通过。其他目标未做原生运行测试。
- Hermes示例字段与Mod实际payload匹配，配置/skill静态检查通过。

## 本次没有声称已完成的验证
- 单人集成服务器入口已有实现，但尚未启动真实客户端单人世界做端到端验证。
- 其他操作系统原生运行、真实Hermes推理均未执行；不作为继续实现其余明确功能的阻碍。
- Snapshot当前同步保存/复制，性能暂不验收；特殊Mod后台写入、复杂骑乘、票据类型/期限和ROI外部依赖仍按明确限制处理，不承诺通用等价模拟。
- GUI是本机浏览器里的配置编辑器；安装脚本针对已有本地release目录，未发布GitHub Release或远端一行下载地址。

## 交付位置
源代码在各功能分支；编译产物在mod/build/libs和cli/dist，未推送/合并。研究实例、凭据和原始测试记录仅存本地work，不进入Git。配置格式、命令用法和当前限制已写在各实现仓README。

## 对应提交
- mod feat/mod-foundation：9aa2bb8d32719b062cde8bbd8b682b3e2d01075f
- cli feat/cli-foundation：9a59655ad2b809d3f655be8b861b016390d2ab04
- agent-hooks feat/hermes-integration：0fcd53b79646ed007d7798b2c2031072b11c5bca

当前均本地提交，未推送/合并。游戏内include/exclude过滤在最后一版有独立测试，带配置的实际聊天过滤未再现场重复；前述签名Webhook实测为未限制默认列表。

后续已完成真实单人集成服和WSL Linux原生验证，以及真实客户端+第二协议客户端多人补测，见 [平台验证](platform-validation.md)。此前未验证状态保留为交付当时记录。

后续真实Hermes推理已从Lark群消息完成全链路，并由CLI读回和独立核验快照文件，见 [Lark闭环](lark-e2e-validation.md)。
