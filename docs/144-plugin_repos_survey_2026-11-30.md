# 144-插件来源普查：模之屋那批插件哪些能 git 拉、哪些只能手装

> 一句话：插件来源普查：哪些插件能 git 拉、哪些只能手装（落盘+sha256 纪律）
> 服役：证据
> 来源：本会话实测（git ls-remote）
> 状态：11-30

状态：已生效（调研）。日期：2026-11-30。适用范围：「外部插件拉取」环节——决定某件插件能不能进版本化/可复现流程。
不涉及：插件功能好坏的判定（没装机实测，只判「有没有仓库、仓库是不是作者本人的」）。

## 一句话结论

用户截图（模之屋 PlayBox，2026-11 最新发布，约 28 条）里，**只有 2 条能 git 拉**：
MMD 生态的 `MMD-Blender/blender_mmd_tools`（+ append），和 SaraKale 的 `PEPlugins-TextureGrade`。
其余全是 aplaybox / bowlroll / 蓝奏云 分发 —— **不能固定版本、不能 diff、不能复现**。
对它们的纪律只能是「落盘 + 记版本号 + 记 sha256」，与 `_rigcheck/reports/backup_manifest.sha256` 同一思路。

## 二、实测证据（本会话真跑，非搜索转述）

`git ls-remote` 能列出分支 = 仓库真实存在且未改名；返回 not found = 该名字下没有仓库。

| 仓库 | 结果 |
|---|---|
| `github.com/MMD-Blender/blender_mmd_tools` | √ main / blender-v3 / develop-refactor_models / switch_maintainers |
| `github.com/UuuNyaa/blender_mmd_tools`（旧地址） | √ **与上面同一批 commit hash** → org 迁移，旧 URL 靠 302 仍可用 |
| `github.com/MMD-Blender/blender_mmd_tools_append`（原 uuunyaa tools） | √ main / blender-v3 |
| `github.com/SaraKale/Model-To-PMX` | √ main（GPL-3.0，37★） |
| `github.com/SaraKale/PEPlugins-TextureGrade` | √ main（与 Gitee 同名仓同一 hash `77b52e7`） |
| `gitee.com/sarakale/*` | √ 13 仓（Gitee 侧）；GitHub 侧 20 仓 |
| `github.com/LaoBro/Miku_Miku_Rig` | √ main / dev（MMR） |
| `github.com/NocnaKlacz/NKautoIK` | √ main（GPL-3.0，Blender 4.5+） |
| `github.com/SaraKale/PEPlugins-BoneSort` | × not found → **骨骼整理插件 v1.1.0 没有独立仓** |

复现：

```powershell
$env:GIT_TERMINAL_PROMPT=0
git ls-remote --heads https://github.com/MMD-Blender/blender_mmd_tools
```

## 三、截图 28 条的分流

### A 档：能 git 拉（可 pin、可 diff）

| 插件 | 源 | 与截图对应 |
|---|---|---|
| MMD Tools | `github.com/MMD-Blender/blender_mmd_tools`；另有 Blender 官方扩展平台条目 `extensions.blender.org/add-ons/mmd-tools/`（v4.5.14，4.2 LTS+） | 截图「MMD Tools 续更版 v3.0.0 / 曦光忆时」**不需要它**——官方仓自带 `blender-v3` 分支 |
| MMD Tools Append | `github.com/MMD-Blender/blender_mmd_tools_append` | 截图里没有，但 MMD Tools 常配套装 |
| PE 贴图调色 TextureGrade | `github.com/SaraKale/PEPlugins-TextureGrade`（GitHub/Gitee 双发） | 截图只有同作者的「PE骨骼整理 v1.1.0」，那件无仓 |

### B 档：只有 aplaybox / bowlroll / 网盘（不可 pin）

按作者归类（都查过个人页与搜索，**未见公开仓库**）：

- **沙拉酱（Shiso）**：热扩散自动绑定 v2.0、面部法线平面化 v1.7.2、果冻眼_PMXE v1.7、材质表情一键添加 v1.8.2、PMX 数据转移
- **玻璃酸钠α**：自动手臂穿模修复 v0.2.7、自动面部平面化 v1.2.0
- **来杯咖啡再说**：咖啡MMD插件 v2.0、RGBA 式胸部物理移植 v2.0、MMD 动画/相机修复工具
  （Gitee 有同名账号 `pan_yuming`，但 8 个仓全是 Java demo，**无插件仓**）
- **SaraKale**：PE骨骼整理插件 v1.1.0（作者其他件有仓，唯独这件没有）
- 其余单件作者：洛千叶zzc（拖手摆姿）、Remme（丝袜预设）、洛离花 / SHIROSAMA（三渲二）、雾汐Sio（眼神动画）、薪榕XIYAG（终末地渲染）、裂魂得大米（眼神追踪）、齐德龙东强（懒人阴影）、bamli（彩带）、路离（Lorrinnis 渲染队列）、olmusume（挤压）、鱼鱼酱（批量改钢铁/J 点）、MiaoBox（MMD 物理优化）、时间差不多o（边缘光）、holywuchi（Unity 导 pmx）

> Lorrinnis 渲染队列那件搜索直接零结果，连 aplaybox 之外的镜像都没有——最典型的「装完就没人管版本」件。

## 四、对「绑骨」的实际取舍

按我们自己的死路表（`AGENTS.md`）对照，截图那批里真正可能动到绑骨的只有三件，结论都不乐观：

1. **MMD Tools**：唯一必装。存量素材里有一批 PMX（模之屋泳装合集），`101` 的 VRMify 只吃 PMX 也是靠它落地；且它现在是**官方扩展平台条目**，`blender --command extension` 可脚本装机 —— 这是本批里唯一能进环境初始化脚本的件。
2. **热扩散自动绑定 v2.0（PE 侧）**：本质是 PMXEditor 里的 heat 绑定，与 Blender 侧 `bone heat` 同族。我们的痛点是 Blender 侧 heat 在碎岛/零面积面上全零（`601`），**换到 PE 侧只是把同一个算法换个壳**，不解决岛数；判为「不值得为绑骨引入」。
3. **自动手臂穿模修复 / 连续手臂避碰**：pose 空间的避碰，管的是「摆姿势时手穿身体」，不是「权重绑错导致的撕裂」。我们的超线边归因在**后颈发尾接缝 + 腋下袖根**（`505`/`506`），属权重与拓扑成因，避碰插件治不了；且它只作用于姿态、不改交付件，进不了四条闸门。

补位的 git 件（截图里没有，但同题材且有仓）：

- `LaoBro/Miku_Miku_Rig`（MMR）：MMD 标准骨型的一键控制器 + 导动画 + 布料。**前提是 MMD 标准骨名**，我们指针件全是 `DEF-*`/Rigify，直接套不上；只有拿 PMX 原件时才用得到。
- `NocnaKlacz/NKautoIK`（GPL-3.0，13 KB）：给四肢一键建 IK。我们的 Rigify 本来就带 IK，坑在 `IK_FK=1.0`（`102`），不是缺 IK —— 不引入。
- `SaraKale/Model-To-PMX`（GPL-3.0，Python）：fbx / unitypackage / vrm / uemodel / psk / xps **→** pmx。方向是「进 PMX」，我们是「出 GLB」，用途有限；但它是纯 Python 写的 PMX 读写，需要 PMX 侧结构时值得读码而不是跑它。

## 五、拉取纪律（本节是要写进流程的部分）

1. **能 git 的一律 git**：记 `仓库 + tag/commit hash`，不用 release zip 直链（会漂）。本次实测的可用 pin 点见 §二表。
2. **不能 git 的（B 档）一律当「二进制外来件」管**：下载后落 `D:\GameDev\_external_repos\<作者>-<插件名>\`（沿用 `006` 的隔离目录惯例，不进本仓 git），目录里留一份 `来源.md`：aplaybox 帖 URL、作者、版本号、下载日期、`Get-FileHash SHA256`。
3. **不要为 B 档件改流程**：它们不改交付件、不算指标，装与不装都不影响四条闸门；任何「靠插件解决」的结论必须先落到读数上再进文档。
4. **文档里写 MMD Tools 的地址要用新名**`MMD-Blender/blender_mmd_tools`（旧 `UuuNyaa` 仍 302，但 pin 到新名更稳）；Blender 3.6 场景走 `blender-v3` 分支，别去找第三方「续更版」。

## 六、顺带发现（不入流程，留个案）

- PMXEditor 有 MIT 的 MCP 桥（`chiqurjin/pmxeditor_mcp_plugin`，仅 127.0.0.1）。理论上可让 agent 驱动 PE 插件，但与我们「本机已有 blender，勿重复搭查看器」的纪律相冲，且 PE 是 Windows 独占 —— 只登记不采用。
- 沙拉酱面部法线平面化的原始出处是 `bowlroll.net/file/148050`（B 站教程挂的链接），比 aplaybox 转载早；B 档件若非要溯源，bowlroll 编号比 aplaybox 帖号稳。

结论出处：本会话主代理（豆包）实跑 `git ls-remote` ×9 + 网络检索 5 轮，2026-11-30。逐件功能未装机验证，A 档也只验了「仓库存在」，未验「版本与我们 Blender 5.2 兼容」。
