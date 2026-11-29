# 托拉姆物语本地世界 · Windows 单机包

**r6（纯 C# 单文件整合包 · Win64）** 让 Steam 版《托拉姆物语》进入由本机服务端运行的单人地图，角色进度保存在本机。服务端为 .NET 8 自包含单文件 EXE，支持 Windows 10/11 x64，无需另装 .NET、PowerShell 7 或 Python。使用 Steam 客户端前请先安装游戏和 Clash Verge。

[下载 r6 ZIP](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/download/r6/ToramLocalRealm-CSharp-Win64-AllInOne.zip) · [GitHub Release](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r6) · [r5 历史版本](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r5) · [羽毛杯下载页](https://feathercup.pages.dev/downloads) · [r4 历史版本](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r4) · [r3 历史版本](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r3) · [r2 历史版本（PowerShell）](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/tag/r2)

## 三步快速上手

先把 ZIP 完整解压到可写目录。启用 Clash Verge 的 Rule（规则）模式，并让 TUN 接收游戏 UDP。

1. 双击 `2-启动本地服(自动接入Clash路由与中继).cmd`，等待服务就绪，再从 Steam 启动游戏并照常登录。启动器将指定世界端点的 UDP 流量接入本机 `38180` SOCKS5 UDP 中继。登录和认证继续沿用原代理规则，挂载与恢复时核对并保留 Selector 选中项。
2. 双击 `3-打开GM控制台与中文物品速查.cmd`，浏览器会打开 `http://127.0.0.1:38181/`。内置 7,059 条物品索引，支持按 ID 或繁简中文名称查询物品与锻晶。需要管理权限的操作使用启动窗口显示的本机 GM 令牌。
3. 退出游戏后双击 `4-恢复官服路由并停止服务.cmd`。路由恢复后，可再次从 Steam 打开官服。

## 存档迁移与世界端点

先停服并备份 r2。在 r6 第一次启动前，将旧包的 `profiles/*.json` 复制到新包的 `profiles/`，包含已有的 `active-profile.json`。保留旧包以便回退。

内置 `tgs01` 至 `tgs40` 范围内的 37 个已配置世界服。`defaults/profiles/` 提供三个可选试跑档，分别为 `phalanx-smoke.json`、`kuzto-boss-smoke.json`、`forest-wolf-smoke.json`。现有 `.avatars.json` 分离式衣柜存档可继续使用。

## r6 更新

- **地图内实时切换武器模型。** 装备响应 `EquipResponseData` 的键 `91` 和 `Event 4` 的 `ArchetypeSetProperties` 同步主手与副手模型、染色（键 `11/12/13/14`），无需切图才更新。
- **范围伤害与多怪击杀结算。** 同一次施放处理 `75.56.20` 中打包的多目标和拆成多包的 `act=7` 命中。有效普通怪槽按需注册，重复目标只结算一次，每只死亡怪单独发放奖励。
- **原生掉落动画数据。** `Event 7` 的 `75.56.82[].35` 发送 `DropData` 字节，供客户端的 `EffectPlayer.DropItem` 使用。
- **四类结构化诊断。** 装备记录槽位、UUID、模型；`event_out` 摘要记录外观和掉落；`mob_death_settle` / `mob_lifecycle` 记录死亡和生命周期；命中记录 `targetCount`、UID 和伤害。

r6 新功能已通过单元测试与 UDP 回环验证。Steam 零售客户端的实时武器换模、范围多杀和掉落动画待实机验收。

## r5 修复（r6 延续）

- 脱战后每 3 秒自然回复 HP 和 MP，通过 `Event 16` 同步 HUD。坐下或躺下（`act 3`）时自然回复翻倍。`Bask in the Sun` 增强休息时的自然 MP 回复，`Cool Battle Plan` 仅在已装备时启用战斗 MP 回复。
- 已学习的命运（Fate，`425`）可以单放或接入连击，包含 Lv320 角色。修复 `Opcode 56` 保存非空连击的兼容性，拒绝日志记录规则、行、步骤、技能和标签。自动化覆盖标签 `2/4/6/7`（连击／补位／增幅／执着）的 MP、伤害与 HP 结算。
- `gm-api.cmd` 和 `start-clash-bg.cmd` 启动时传入 `-ExecutionPolicy Bypass`，打包脚本兼容 Windows PowerShell 5.1。

## r4 修复（r6 延续）

- 修复流水线普攻的命中结算顺序（`act=40` 先于 `act=7`），恢复每次有效命中的 +39 AMPR、普通怪 `Event 7` 掉落结算及尸体溶解、消失和刷怪位释放流程。
- 定点 Boss 入场先发 `Event 27`，再回 `Opcode 12`。库斯特（Kuzto / 庫斯特，`24100:U587`，拉比蘭斯地區・廣場）在 HP ≤80% 和 ≤50% 时经 `Event 20` 切换形态。实现覆盖 64 个 Boss 的 170/170 个可破坏部位和 `PartAttack(9)`。胜利结算使用 `Dictionary<byte,object>` 的 `Event 7 / action 212`，聊天栏记录通关用时，`Opcode 94` 胜利退出后自动回广场。
- 恢复 RC3 的 Quick Loader、Cross Fire、Chronos Shift，以及 r2 的宠物融合与技能成长。恢复 `.avatars.json` 分离式衣柜存档兼容，内置 37 个世界服和 3 个可选试跑档。

## Steam 实机记录

Steam 零售客户端 `v2.2.8s` 第 14 轮实测能力点分配、保存非空连击、标签 `2` 降低连击第二段的 MP 消耗、Lv320 命运单放、脱战 MP 条上涨、普攻回蓝、普通怪击杀和冷启动后读取已保存的连击与 EXP。命运作为连击步骤已通过自动化测试。HP 受伤与恢复的 HUD 显示、技能点分配和低 MP 的冷读仍待实机验证。

Steam 零售客户端 `v2.2.8s` 第 12、13 轮实测 Easy 庫斯特从 350,000 HP 自然击杀至 0，服务端记录胜利退出，第 13 轮看到 `00:02:56` 通关记录并自动回到广场。第 12 轮普通怪实测 7 次命中各回复 39 MP，拾取掉落，并在约 14 秒的同镜头采样看到首只怪物模型消失，随后可移动和继续战斗。排名和奖励界面仍待验证。

## 文件校验

ZIP 共 23 个文件，大小为 **44,149,276 字节（42.10 MB）**。SHA-256 为 `a85ffa541aae56f2eca4d43d8e1c001a40f0b86333259e02f50bbaf22d523a99`。

```powershell
Get-FileHash -Algorithm SHA256 .\ToramLocalRealm-CSharp-Win64-AllInOne.zip
```

[SHA-256 校验文件](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/download/r6/ToramLocalRealm-CSharp-Win64-AllInOne.zip.sha256) · [包内文件清单](https://github.com/xihejiang233-sys/toram-local-realm-releases/releases/download/r6/PACKAGE-MANIFEST.json)
