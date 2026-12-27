# 托拉姆物语本地世界 · Windows x64

**Toram Local Realm r9.1** 是面向 Steam 版《托拉姆物语》的 C# 单文件本地服。默认在本机运行，也支持在可信局域网内连接同一宿主。

[下载 r9.1 整合包](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/download/r9.1/ToramLocalRealm-CSharp-Win64-AllInOne.zip) · [版本说明与校验文件](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r9.1) · [羽毛杯下载页](https://feathercup.pages.dev/downloads) · [r9 正式版](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r9) · [全部历史版本](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases)

## r9.1 · Windows x64 正式版

- **战斗与连击**　修正魔法炮在连击起手、中段蓄力和尾段发射时的结算。迟到或重复的确认不会重复扣费或造成二次伤害。修正野外首领与普通怪混合命中时的范围伤害和死亡通知顺序。
- **技能与换装**　分离角色和宠物技能。换武器时校验主副手搭配，防止同一件装备同时占用多个槽位。
- **多人和场景**　修复访客移动、传送和队伍显示。家园与公会酒馆独立加载，离开时回到原地图。新档默认使用 Lv320 战斗模板，升级前请备份旧存档。

## 实测范围

- 发布前无过滤 Release 回归 **3,770/3,770**，含 M5 **13/13**。失败、跳过、错误与警告均为 0。
- 本次从最终提交重新封包并通过 Win64 解压自检。回归覆盖服务端、协议与存档。r9.1 尚未进行 Steam、Android 或云端真实客户端复验，连击图标、混合目标清场画面、家园和酒馆显示仍待实测。

## 安装与校验

先停服并完整备份旧目录。将 ZIP 解压到可写的新目录，按包内说明执行 `self-check.cmd`。游戏前置登录和认证仍依赖官方服务。

- `ToramLocalRealm-CSharp-Win64-AllInOne.zip`，25 个文件，**44,629,745 字节**（`44629745`）
- SHA-256 为 `f436b1b8d114284189d3230f678e17691f98593a67f802e066e111ca9cbcbef1`

[SHA-256 校验文件](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/download/r9.1/ToramLocalRealm-CSharp-Win64-AllInOne.zip.sha256) · [包内文件清单](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/download/r9.1/PACKAGE-MANIFEST.json) · [ZIP 与 EXE 校验表](SHA256SUMS.txt)

```powershell
Get-FileHash -Algorithm SHA256 .\ToramLocalRealm-CSharp-Win64-AllInOne.zip
```

按包内说明选择 `start-local.cmd`（纯本地回环）或 `start-clash.cmd`（已有 Clash Verge 环境）。退出时运行 `stop-restore.cmd` 恢复官服路由并停止服务。r2 角色迁移请参照包内说明，在新目录第一次启动前复制旧角色文件。

## r9 历史版本

[下载 r9](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r9)

### r9 · Windows x64 正式版

- **角色与工坊**　能力和技能重置、抽取接入原生露珠通道 `1000040–1000044`，其中 `1000041` 用于抽取。炼金工坊支持装备外观与染色合成。锻冶、炼金、驯兽 3 棵生产技能树共 45 招。
- **战斗与队伍**　63 个 Boss 房间共 172 个可破坏部位，胜利结算用 17 个字段键呈现四项排名。补齐 157 条托环规则。四人队伍可带 2 名佣兵（含 1 名伙伴）和 1 只宠物，支持宠物训练与融合。
- **家园与社交**　可布置家园、种植并制作 39 道 Lv1–10 料理。支持多人公会与酒馆、好友与拉黑、四频道聊天。交易双方的物品变更原子提交，防止重复刷物。
- **同图联机**　同一宿主支持多名玩家同图移动、组队战斗和挑战 Boss（`Event 170`、`120/123/132`）。默认只监听本机回环，局域网联机需显式启用 `--allow-lan-listen` 并指定本机私有地址。
- **存档与停服**　按玩家隔离存档，原子写入并保留多代快照用于灾备。修复停服时 UDP 接收被取消可能中断后续刷盘的问题。

### r9 实测范围

- 无过滤 Release 全量回归 **3,593/3,593** 通过，含当前包的 M5 **4/4**，失败和跳过均为 0。
- Steam 原版 `buildid 27398973` 已实机进图 `20700`、移动并击杀普通怪。服务端日志确认 `Event 26 → Event 7`，经验增加、掉落入包与背包记录相符。停服后官服路由比对项 100% 恢复（`allMatch=true`）。
- 本轮未完整拍到死亡与掉落动画。跨图、冷启保档、多人联机、家园料理等由离线或回环回归覆盖，未做对应的实机复验。Android 端未复验。包内说明写于实测前。

## r7.2 热修

- 修复 PC Steam（10 参数）和 Android 手机端（9 参数）在同一个服务端进程内二次登录卡在加载界面的问题。
- 新连接的 GameJoin（Opcode 3）先返回成功，再按顺序等待客户端发出 10 → 11 → 12，收到 12 后发送场景。Event 90 由进图后的请求触发。Opcode 4 保留原有重连恢复路径。
- PC Steam 加密 UDP 回环验证同进程连续三次登录及进图后移动。使用冻结 R6 包夹具运行的全量 Release xUnit 857/857 通过、0 失败、0 跳过。包内自检退出码 0，清单 23/23 匹配，脱敏扫描 0 命中。
- R7.2 包级回归仍复现 r7.1 已有的技能 418 命中和 970 起手超时。Steam 和手机的真实登录界面待复验。

## r7 更新

- **技能重置主线收口。** 合入本地技能、战斗结算和存档迁移的回归修复。
- **710 天外长枪**保留超额 MP 储备，逐枪续发时重新锁定落点。**717 虚幻武装**修复月弧斩两段结算、退身击一次免伤与龙力充填扇形追击。**722 生命的光辉**修复元素克制与治疗上限。**火遁·爆炎阵**按着火条件进入变招，结算范围段和主目标追加段。
- **实机反馈修复。** 普攻仍在收尾时允许技能起手，修复 `action_slot_busy`。普通怪有效受击 `incoming_hit` 结算后发送 HP 更新。
- **自动化。** 852/852 xUnit 通过，包内自检退出码 0。

## r7 Steam 实机记录

- 第 15b 轮验证同图实时换装。第 16 轮记录普通怪普攻击杀、客户端掉落提示和服务端入袋。
- 第 17 轮使用 r7 发布包，观察到暴风两次受理、该轮 `action_slot_busy` 为 0、普通怪受击后客户端 HP 下降并有服务端 HP 下降及状态推送，以及日志中脱战每约 3 秒回蓝。
- 待补验收包括 103/106 的范围多目标击杀、击杀后原生掉落光效时序、同一时点客户端与服务端 HP 数值对照，以及脱战回蓝的同地图截图。第 17 轮为部分通过。

## r6 更新（r7 延续）

- **地图内实时切换武器模型。** 装备响应 `EquipResponseData` 的键 `91` 和 `Event 4` 的 `ArchetypeSetProperties` 同步主手与副手模型、染色（键 `11/12/13/14`），无需切图才更新。
- **范围伤害与多怪击杀结算。** 同一次施放处理 `75.56.20` 中打包的多目标和拆成多包的 `act=7` 命中。有效普通怪槽按需注册，重复目标只结算一次，每只死亡怪单独发放奖励。
- **原生掉落动画数据。** `Event 7` 的 `75.56.82[].35` 发送 `DropData` 字节，供客户端的 `EffectPlayer.DropItem` 使用。
- **四类结构化诊断。** 装备记录槽位、UUID、模型；`event_out` 摘要记录外观和掉落；`mob_death_settle` / `mob_lifecycle` 记录死亡和生命周期；命中记录 `targetCount`、UID 和伤害。

r6 新功能已通过单元测试与 UDP 回环验证。实时武器换模与掉落的后续实机结论见上方记录。

## r5 修复（r7 延续）

- 脱战后每 3 秒自然回复 HP 和 MP，通过 `Event 16` 同步 HUD。坐下或躺下（`act 3`）时自然回复翻倍。`Bask in the Sun` 增强休息时的自然 MP 回复，`Cool Battle Plan` 仅在已装备时启用战斗 MP 回复。
- 已学习的命运（Fate，`425`）可以单放或接入连击，包含 Lv320 角色。修复 `Opcode 56` 保存非空连击的兼容性，拒绝日志记录规则、行、步骤、技能和标签。自动化覆盖标签 `2/4/6/7`（连击／补位／增幅／执着）的 MP、伤害与 HP 结算。
- `gm-api.cmd` 和 `start-clash-bg.cmd` 启动时传入 `-ExecutionPolicy Bypass`，打包脚本兼容 Windows PowerShell 5.1。

## r4 修复（r7 延续）

- 修复流水线普攻的命中结算顺序（`act=40` 先于 `act=7`），恢复每次有效命中的 +39 AMPR、普通怪 `Event 7` 掉落结算及尸体溶解、消失和刷怪位释放流程。
- 定点 Boss 入场先发 `Event 27`，再回 `Opcode 12`。库斯特（Kuzto / 庫斯特，`24100:U587`，拉比蘭斯地區・廣場）在 HP ≤80% 和 ≤50% 时经 `Event 20` 切换形态。实现覆盖 64 个 Boss 的 170/170 个可破坏部位和 `PartAttack(9)`。胜利结算使用 `Dictionary<byte,object>` 的 `Event 7 / action 212`，聊天栏记录通关用时，`Opcode 94` 胜利退出后自动回广场。
- 恢复 RC3 的 Quick Loader、Cross Fire、Chronos Shift，以及 r2 的宠物融合与技能成长。恢复 `.avatars.json` 分离式衣柜存档兼容，内置 37 个世界服和 3 个可选试跑档。

## Steam 历史实机记录

Steam 零售客户端 `v2.2.8s` 第 14 轮实测能力点分配、保存非空连击、标签 `2` 降低连击第二段的 MP 消耗、Lv320 命运单放、脱战 MP 条上涨、普攻回蓝、普通怪击杀和冷启动后读取已保存的连击与 EXP。命运作为连击步骤已通过自动化测试。HP 受伤与恢复的 HUD 显示、技能点分配和低 MP 的冷读仍待实机验证。

Steam 零售客户端 `v2.2.8s` 第 12、13 轮实测 Easy 庫斯特从 350,000 HP 自然击杀至 0，服务端记录胜利退出，第 13 轮看到 `00:02:56` 通关记录并自动回到广场。第 12 轮普通怪实测 7 次命中各回复 39 MP，拾取掉落，并在约 14 秒的同镜头采样看到首只怪物模型消失，随后可移动和继续战斗。排名和奖励界面仍待验证。
