# Future：26.2 服务端既有文件与历史数据调查

状态：用户已决定移至 Future，本版不实现既有文件与历史记录查询。本文仅保留研究结果，不是本版交付清单。运行时世界读取及请求快照不属于此次后移范围。

2026-11-30。基于官方 26.2 server.jar（SHA-1 823e2250d24b3ddac457a60c92a6a941943fcd6a）及随附 logging-1.7.12.jar 静态检查。不是用户实际服务器盘点，也不是完整读取集成测试。

| 数据源 | 位置/来源 | 内容与局限 | Mod 读取条件 |
|---|---|---|---|
| 当前/归档运行日志 | 默认工作目录 logs/latest.log、logs/yyyy-MM-dd-i.log.gz | 聊天、玩家登录/断开、运行错误等；日志配置/其他 Mod 可改变内容 | 进程可见且可读；按配置定位，支持滚动归档 |
| 玩家最近保存状态 | 世界目录 players/data | 保存的玩家状态，含位置和物品等；不是轨迹，可能落后内存 | 使用游戏路径/API 或只读解析；在线玩家优先内存 |
| 玩家累计统计 | 世界目录 players/stats | 活动累计计数；不能确定特定坐标、时间或事件操作者 | 同上 |
| 玩家进度 | 世界目录 players/advancements | 进度条件完成状态及完成时间；并非全部行为记录 | 同上 |
| 世界状态 | level.dat、维度存储区域、实体及相关保存数据 | 世界和机器当前/最后保存状态；不是方块变更日志 | 内存读取在适当游戏线程执行；磁盘读取处理未保存状态与并发保存 |
| 管理名单 | 服务器目录 whitelist.json、ops.json、banned-players.json、banned-ips.json | 当前名单，部分条目含原因/日期；不是完整审批历史 | 进程权限允许且作为规定数据源暴露 |
| 第三方记录 | 已安装 Mod 的文件、数据库或接口 | 取决于实际部署和保留策略 | 来源专用配置、API 或数据库只读访问；需兼容其版本 |
| 外部宿主记录 | 面板、Docker logging driver、journald 等 | 可能有额外运行记录 | 同一 Java 进程不天然可读；需已挂载/配置的访问方式 |

静态证据：
- LevelResource 的常量为 players/advancements、players/stats、players/data，不能照搬旧版玩家目录。
- PlayerDataStorage 存在 save/load；ServerStatsCounter 有文件读取、解析和 save；PlayerAdvancements 有 load/save。
- CriterionProgress 含 Instant obtained，能保留具体进度条件完成时间。
- MinecraftServer.logChatMessage 调用 LOGGER.info；PlayerList 有登录日志，ServerGamePacketListenerImpl 有断开日志。
- logging.jar 内 log4j2.xml 定义 RollingRandomAccessFile，当前日志和 gzip 归档路径如上；默认排除 NETWORK_PACKETS 标记，不能当网络抓包使用。

不能默认取得：每次放置/破坏方块的历史、每次容器取放、玩家完整移动轨迹、地狱道路通行历史。没有既有记录源时应报告缺失，不新增采集。

全部放开读取指授权用户可读全部受支持的游戏数据，不表示可读取宿主任意路径、Bridge token 或外部系统凭据。
