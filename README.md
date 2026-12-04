# 托拉姆物语本地世界 · Windows 单机包

**r7.2（纯 C# 单文件整合包 · Win64）** 让 Steam 版《托拉姆物语》进入由本机服务端运行的单人地图，角色进度保存在本机。服务端为 .NET 8 自包含单文件 EXE，支持 Windows 10/11 x64，无需另装 .NET、PowerShell 7 或 Python。使用 Steam 客户端前请先安装游戏和 Clash Verge。

[下载 r7.2 ZIP](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/download/r7.2/ToramLocalRealm-CSharp-Win64-AllInOne.zip) · [GitHub Release](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r7.2) · [r7.1 历史版本](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r7.1) · [r7 历史版本](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r7) · [r6 历史版本](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r6) · [r5 历史版本](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r5) · [羽毛杯下载页](https://feathercup.pages.dev/downloads) · [r4 历史版本](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r4) · [r3 历史版本](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r3) · [r2 历史版本（PowerShell）](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r2)

## 三步快速上手

先把 ZIP 完整解压到可写目录。启用 Clash Verge 的 Rule（规则）模式，并让 TUN 接收游戏 UDP。

1. 双击 `2-启动本地服(自动接入Clash路由与中继).cmd`，等待服务就绪，再从 Steam 启动游戏并照常登录。启动器将指定世界端点的 UDP 流量接入本机 `38180` SOCKS5 UDP 中继。登录和认证继续沿用原代理规则，挂载与恢复时核对并保留 Selector 选中项。
2. 双击 `3-打开GM控制台与中文物品速查.cmd`，浏览器会打开 `http://127.0.0.1:38181/`。内置 7,059 条物品索引，支持按 ID 或繁简中文名称查询物品与锻晶。需要管理权限的操作使用启动窗口显示的本机 GM 令牌。
3. 退出游戏后双击 `4-恢复官服路由并停止服务.cmd`。路由恢复后，可再次从 Steam 打开官服。

## 存档迁移与世界端点

先停服并备份 r2。在 r7.2 第一次启动前，将旧包的 `profiles/*.json` 复制到新包的 `profiles/`，包含已有的 `active-profile.json`。保留旧包以便回退。

内置 `tgs01` 至 `tgs40` 范围内的 37 个已配置世界服。`defaults/profiles/` 提供三个可选试跑档，分别为 `phalanx-smoke.json`、`kuzto-boss-smoke.json`、`forest-wolf-smoke.json`。现有 `.avatars.json` 分离式衣柜存档可继续使用。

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

## Steam 实机记录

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

## 文件校验

ZIP 共 23 个文件，大小为 **44,297,878 字节（42.25 MB）**。SHA-256 为 `534357d57ebb77979f6e99852bf54265ab4e7027cc284407535ea6711d648f3c`。

```powershell
Get-FileHash -Algorithm SHA256 .\ToramLocalRealm-CSharp-Win64-AllInOne.zip
```

[SHA-256 校验文件](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/download/r7.2/ToramLocalRealm-CSharp-Win64-AllInOne.zip.sha256) · [包内文件清单](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/download/r7.2/PACKAGE-MANIFEST.json)
