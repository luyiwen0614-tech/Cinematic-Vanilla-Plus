# Cinematic-Vanilla-Plus
Cinematic Vanilla+ · 1.0 RC1

Minecraft Java 1.21.11 · Fabric Loader 0.20.1 · 客户端 · 依据 V1.4 清单

首次安装

1. 两个包只选一个。优先导入 Cinematic-Vanilla-Plus.mrpack。它会让启动器从 Modrinth 下载 33 个 JAR，并从原作者 GitHub 下载 Eclipse。没有捆绑游戏、账户、存档或第三方二进制文件。
2. 在 PCL2 中导入本地整合包，或将 .mrpack 拖入启动器窗口。选择新实例并开启版本隔离，不要覆盖原有目录。若该版本启动器无法识别格式，可用 Prism Launcher 的“导入”功能。需要联网及正版游戏账户。
3. 在实例设置中选 64 位 Java 21，最大内存 8192 MB。不要重复填写 -Xmx。内存和独显选择由启动器、系统管理，不随包强制设置。
4. 首次进入新测试世界。检查光影菜单、远景和配方查询。退出并重进后，先复制旧世界做测试，保留原始备份。若账号或系统由他人管理，请遵守设备使用规则。

光影下载失败或无法识别

如果启动器拒绝 GitHub 链接、校验失败或下载中断，改用 Cinematic-Vanilla-Plus-ManualShader.mrpack。它包含相同的模组索引，默认不开光影。无需先导入主包。

1. 从原作者下载锁定版 Eclipse，提交 e89e6c6eda248ae946480bd131db1b2a0a0f5c9e。作者仓库为 Merlin1809/Eclipse-Shader，分支 Unstable。未在包内重新分发光影。
2. 将下载的 ZIP 改名为 Eclipse-e89e6c6.zip，放进当前实例的 shaderpacks 文件夹。在视频设置的光影菜单选中后应用。若列表中没有它，解压后将直接包含 shaders 子目录的那一层文件夹放入 shaderpacks，移走原 ZIP，并在菜单手动设置高画质与 2048 阴影。
3. 若出现黑屏，关闭游戏后将实例 config/iris.properties 中的 enableShaders 改为 false，先验证无光影启动。勿关闭文件校验。

耀世 16 Ultra · 32 GB 内存 / RTX 5080 Laptop

默认中文，原版材质，渲染 16 区块，模拟 10，帧率上限 120。Voxy 配置中的 16 对应界面 256 区块，只显示已探索或导入的地形。光影参数取自该提交 HIGH 预设，阴影改为 2048。导入后以菜单实际显示为准。120 FPS 是上限，没有实测保证。

|场景      |原版视距|模拟距离|Voxy|阴影  |帧率上限|最大堆  |
|--------|---:|---:|---:|---:|---:|----:|
|日常（默认目标）|16  |10  |256 |2048|120 |8 GB |
|鞘翅探索（手调）|12  |8   |192 |2048|120 |8 GB |
|风光拍摄（手调）|24  |12  |512 |4096|60  |10 GB|

存档、铁砧与录像

• NoExpensive 改变生存机制。预设费用封顶 39 级，关闭超等级合并，互斥附魔白名单不含有效组合。MineConf 忽略空映射，因此使用一条空列表。请先在测试世界用经验修补和无限验证仍然互斥，确认费用能正常扣除。若规则不符，先停用 NoExpensive。联机时由服务端决定规则。
• 录像前先探索取景区域，再录制约 30 秒并回放、试导出。保留世界目录原名与 Voxy 数据，远离已载入区域可能缺失远景。视频导出可能另需 FFmpeg。
• 若崩溃，查看实例 logs/latest.log 和 crash-reports。先关闭光影，再分别移出 C2ME 和 ModernFix-mVUS 测试。排查 Voxy 或 ReplayMod 时同步移出 Voxy ReplayMod Compat。备份后再更改模组，切勿直接删除世界。
• 不要单独升级 Sodium。Voxy 0.2.15-beta 的版本限制明确允许 0.8.11。ModernFix-mVUS 使用 5.25.2-build.4。Mod Menu 内嵌 Placeholder API，Presence Footsteps 内嵌 Kirin。不要重复安装。
• 已检查下载文件、散列、索引与依赖声明。没有在 PCL2、Windows 或目标显卡上实际启动。光影、录像和铁砧规则均需实机确认。

版本清单

前 28 项为功能模组和基础 API，后 5 项为外置依赖。各项目保留原作者权利。文件路径、下载地址及 SHA-1、SHA-512 见包内 modrinth.index.json。

|# |项目及版本页                                                                        |发布版本                   |
|-:|------------------------------------------------------------------------------|-----------------------|
|1 |[fabric-api](https://modrinth.com/mod/P7dR8mSH/version/aBAd8A8F)              |0.141.7+1.21.11        |
|2 |[sodium](https://modrinth.com/mod/AANobbMI/version/CL53p97Z)                  |mc1.21.11-0.8.11-fabric|
|3 |[lithium](https://modrinth.com/mod/gvQqBUqZ/version/Ow7wA0kG)                 |mc1.21.11-0.21.4-fabric|
|4 |[ferrite-core](https://modrinth.com/mod/uXXizFIs/version/Ii0gP3D8)            |8.2.0-fabric           |
|5 |[immediatelyfast](https://modrinth.com/mod/5ZwdcRci/version/H6kGSQ5g)         |1.14.4+1.21.11-fabric  |
|6 |[entityculling](https://modrinth.com/mod/NNAgCjsB/version/CFBkR8Vm)           |1.11.2                 |
|7 |[dynamic-fps](https://modrinth.com/mod/LQ3K71Q1/version/PUe5Asxs)             |3.11.4                 |
|8 |[modmenu](https://modrinth.com/mod/mOgUt4GM/version/cLkYaVuL)                 |17.0.1                 |
|9 |[badoptimizations](https://modrinth.com/mod/g96Z4WVZ/version/Q3Dusz2j)        |2.4.1                  |
|10|[moreculling](https://modrinth.com/mod/51shyZVL/version/wOzykoLV)             |1.6.2                  |
|11|[modernfix-mvus](https://modrinth.com/mod/TjSm1wrD/version/JwSO8JCN)          |5.25.2-build.4         |
|12|[c2me-fabric](https://modrinth.com/mod/VSNURh3q/version/olrVZpJd)             |0.3.6.0.0              |
|13|[clumps](https://modrinth.com/mod/Wnxd13zP/version/OgBE8Rz4)                  |29.0.0.1               |
|14|[sodium-extra](https://modrinth.com/mod/PtjYWJkn/version/qbQybzOo)            |mc1.21.11-0.8.0+fabric |
|15|[iris](https://modrinth.com/mod/YL57xq9U/version/fDpuVzVr)                    |1.10.7+1.21.11-fabric  |
|16|[voxy](https://modrinth.com/mod/fxxUqruK/version/kXDwnTBz)                    |0.2.15-beta            |
|17|[continuity](https://modrinth.com/mod/1IjD5062/version/mX1iknM1)              |3.0.1-beta.1+1.21.11   |
|18|[not-enough-animations](https://modrinth.com/mod/MPCX6s5C/version/Dp0dn63B)   |1.11.1                 |
|19|[sound-physics-remastered](https://modrinth.com/mod/qyVF9oeo/version/T5AvaUFS)|fabric-1.21.11-1.5.5   |
|20|[presence-footsteps](https://modrinth.com/mod/rcTfTZr3/version/xjmToylJ)      |1.12.4+1.21.11         |
|21|[elytra-physics](https://modrinth.com/mod/jfvCMH0K/version/kpYpV2OH)          |2.5_mc1.21.11          |
|22|[appleskin](https://modrinth.com/mod/EsAfCjCV/version/59ti1rvg)               |3.0.8+mc1.21.11        |
|23|[shulkerboxtooltip](https://modrinth.com/mod/2M01OLQq/version/rZovgkWT)       |5.2.16+1.21.11-fabric  |
|24|[zoomify](https://modrinth.com/mod/w7ThoJFB/version/gI5KZI8V)                 |2.15.2+1.21.11         |
|25|[replaymod](https://modrinth.com/mod/Nv2fQJo5/version/KJkQjrpd)               |1.21.11-2.6.28         |
|26|[jei](https://modrinth.com/mod/u6dRKJwZ/version/EyMfb3aZ)                     |27.55.0.122            |
|27|[noexpensive](https://modrinth.com/mod/2nz0kJ1N/version/ochA5V74)             |1.21.11-1.11.1         |
|28|[voxy-replaymod-compat](https://modrinth.com/mod/eWZ8AA3z/version/LH1vZNjd)   |0.0.1-obf              |
|29|[cloth-config](https://modrinth.com/mod/9s6osm5g/version/H5PKdRcX)            |21.11.169+fabric       |
|30|[yacl](https://modrinth.com/mod/1eAoo2KR/version/pHWDw3Vc)                    |3.8.2+1.21.11-fabric   |
|31|[fabric-language-kotlin](https://modrinth.com/mod/Ha28R6CL/version/SKW1BTL3)  |1.14.2+kotlin.2.4.21   |
|32|[mineconf](https://modrinth.com/mod/NfULUoHI/version/9VNsxtHf)                |1.21.11-1.2.0          |
|33|[MezzConfig](https://modrinth.com/mod/7tEfOcA7/version/8gStKqne)              |0.7.6                  |
