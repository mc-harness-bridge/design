# Lark → Hermes → Bridge 端到端验证

日期：2026-12-06。使用Hermes原生gateway及官方feishu插件；没有computer use，也没有项目自定义Harness包装命令。

## 真实链路
lark-cli以用户授权身份在私有测试群发送@机器人消息 → Lark持久连接事件 → Hermes接收/授权 → 实际模型运行和terminal工具 → Bridge CLI访问WSL Minecraft源测试服 → 新快照下载 → Hermes回复原群 → lark-cli读回 → 独立核验。

## 结果
- 测试编号：BRIDGE-E2E-20261206-235817。
- Minecraft查询结果：主世界(2,70,2)，minecraft:grass_block，snowy=false。
- 新建快照ID：dac54840-9830-45df-9653-0ae3ae3819d7。
- 实际下载字节数：4543180。
- SHA256：980bfee1601b2f70aae8f18a40da5bf832dc6440f5909a3ac6f73e91491d1908。
- 发送消息后，Hermes在同一群回复了测试编号、工具结果及以上快照数据。
- 本代理独立读取服务器snapshot.list和下载文件：ID/大小/hash一致；回复中hash与实际文件一致；ZIP完整性通过，manifest tick与服务器元数据一致。
- 最终passed=true；不是只验证一个HTTP接收器或让模型口头声称成功。

## 配置问题与解决方式
本次指定个人Lark应用，用户允许lark-cli用个人用户身份在私有测试群发送任务和读回回复。现有其他bot无法加入该组织，不再用它们做发送端。

首条消息发送成功且adapter收到，但gateway返回Unauthorized user。原因：adapter使用open_id检查用户，gateway将同一账号的租户user_id作为发送身份再次检查。将同一用户的两个ID一起加入FEISHU_ALLOWED_USERS后，新消息通过。没有开放全部用户，也没有切换到公司应用。

所需配置在Hermes原生~/.hermes/.env：FEISHU_APP_ID/SECRET、FEISHU_DOMAIN=lark、FEISHU_CONNECTION_MODE=websocket、同一授权用户的open_id和user_id。群消息须@机器人。具体凭据和用户ID不纳入Git。

## 范围与运行状态
- 使用已配置模型的真实推理；私有群内可见测试消息和回复。
- Minecraft是隔离WSL测试服，本轮结束后正常stop；Hermes gateway继续运行，Lark与原Discord连接均保留。
- 本地完整消息/工具记录、用户授权结果、下载文件在~/.local/share/mc-bridge-e2e，核验摘要在工作区work/hermes-e2e/lark-e2e-verified.json。
- 用户token由lark-cli保管；没有复制到项目代码或模型提示词。
- WSL测试JDK访问Mojang公钥出现缺少系统信任根日志；本测试服offline-mode且Bridge使用显式CA验证，实际本地链路通过，不据此宣称正版认证验证。

## 后续重复测试
复用原生lark-cli用户授权及测试群，使用新测试编号发送任务；Hermes使用明确的Bridge profile，回复后读回并独立核对工件。新捕获用snapshot.create；读取旧快照用list/read/download。无需修改Harness或新建包装命令。
