# 单人、多人和WSL运行验证

日期：2026-12-06。验证当前正式功能分支，隔离测试存档，不使用用户现有游戏存档。

## Windows真实单人客户端
- JDK25、MC26.2、Fabric Loader0.20.1、Fabric API0.161.0+26.2，mod Gradle runClient。
- 使用真实渲染客户端及IntegratedServer，通过原生Quick Play打开复制的BridgeSingleSmoke存档；不是DedicatedServer模拟单人，也不要求Open to LAN。
- Windows桌面捕获/激活工具失败（CreateForMonitor 0x80070057、GetCursorPos access denied），故没有通过UI盲点；改用官方启动参数自动进入。隔离run/options关闭首次可访问性引导，不修改用户游戏设置。
- 日志：Integrated Bridge listening on /127.0.0.1:25566；Player96通过local连接进入。
- Windows CLI TLS info返回players=1；world.query读取本地玩家；chat.reply成功，客户端记录[Agent] Singleplayer Bridge integration test。
- 新建快照11,172,559字节，经CLI分块下载校验成功，SHA256=1ecda6e89df01467d9e880dcc088eb3e9cc094ddcd6f66eee9b8d54aa1be3463。
- 捕获前tick594，捕获后tick630，玩家仍为1；游戏继续运行。真实画面渲染已启动，但未进行截图/人工点击视觉验收。
- 开发身份不是正版登录验证；401用户资料/Realms错误与无音频设备日志存在，不影响本地世界和Bridge链路，不能据此声称在线正版登录通过。

## Windows专用服多人补测
- 同版本专用服127.0.0.1:25586，online-mode=false，仅用于隔离测试。
- 一个真实Minecraft渲染客户端通过Quick Play Multiplayer连接，另一个协议776客户端同时进入PLAY并保持60秒。
- CLI info返回players=2；world.query列出Player887和WireProbe；向Player887回复的内容出现在真实客户端日志。
- 两人在线时新快照4,706,751字节成功，捕获后仍为players=2。不是两名真人GUI用户的操作压力测试，但已经覆盖真实客户端+第二连接与CLI共存。

## WSL Linux原生
- Ubuntu26.04、WSL2 x86_64、kernel6.18.58.1、Linux OpenJDK25.0.5.1。
- 执行ELF linux-amd64 CLI，不是经WSL调用Windows exe。Linux Java实际运行源实例25588和分析实例25589。
- profile创建/读取/列出/删除、TLS info和真实方块查询通过。
- 源快照4,532,471字节下载并由sha256sum独立验证：777dfd62e24ca4cece1ee17d99fa459ad585fae6df45df40c0e653e9287e537a。
- 分析实例恢复ready且paused，step5令gameTime8961->8966；resume至8986后pause成功。
- 源和分析服务器均正常停止并确认进程退出，未关闭整个WSL发行版。

## 实际修复
Windows产生的SHA256SUMS使用CRLF，Linux install.sh原来无法匹配文件名。CLI提交2295106修复：读取时剥离行尾CR，release.ps1明确生成LF。旧CRLF和新LF清单都安装成功；损坏二进制被拒绝且旧安装文件保留。六目标重新交叉编译，新清单确认6行且无CR。

## 证据位置和清理
- Windows原始记录在工作区work/singleplayer-smoke（单人客户端日志、查询和快照JSON、多玩家客户端日志）。
- 本地测试客户端在验证后终止，专用测试服通过stop正常保存退出；用户原有进程和存档未操作。
- Mod /run/加入gitignore，避免开发客户端资产、世界、配置与凭据进入Git。
- WSL详细路径和摘要由work/wsl-smoke记录。以上结果更新此前“单人/其他系统未实测”的状态，不追溯修改历史实验数据。
