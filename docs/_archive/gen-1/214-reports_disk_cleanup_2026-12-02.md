# 214 · reports/ 盘上清理账与子代理读数证伪（2026-12-01 深夜 — 12-02）

> 一句话：**reports/ 盘上清理账（1.44GB→604MB）**：删零引用 `.blend1` 162MB、删**已合成**的 5 组帧序列 200.8MB、ARP/graft 四个大件 417MB 迁 `legacy/lian_graft/`（有活读取方，只能迁不能删）。附子代理读数证伪三条（14组→5组、`e1/` 非空是别人在制品、layout 两 json 已不存在）与一条证据链断裂待拍板（`own24` 基件目录已丢，JSON 已还原不擅自重算）
> 服役：证据
> 来源：逐组同名 gif/mp4 校验 + `graft_summary` 重跑 joint 数一致 + `git ls-files` 509 不变
> 状态：12-02 建

## 一、结论先给：1.44 GB → 604 MB

`_rigcheck/reports/` 盘上 **1.44 GB / 1,645 文件**，git 只跟踪 509 个 ≈9 MB——
所以这不是仓库体积问题，是**本机盘上成本**问题。本轮三刀：

| 动作 | 量 | 判据（动手前实测） |
|---|---|---|
| 删 `reports/_graft_lian.blend1` | 162 MB | Blender 崩溃自动备份，全仓 grep 零引用；`.gitignore` 早有 `*.blend1` |
| 删 `reports/anim_video/`（已出库，按 docs/219 料不进库） 5 组帧序列 | 200.8 MB | 逐组校验**同名 `.gif` 与 `.mp4` 都在盘**才删；247 MB → 54 MB |
| 迁 4 个 ARP/graft 大件 → `legacy/lian_graft/` | 417 MB 移出 reports | 有工具链依赖（`workflows/binding/graft_summary.py` 的 `glb_skin()` 真读 GLB 容器），不能删只能迁 |

**为什么是 5 组而不是 14 组**：见 §三。留下的 11 组（`fangnai_legs_walk_frames` 41png、
`*_v2/v3/v4_frames`、`koharu_sym_*`）**没有合成件**，帧序列是唯一视觉证据，一律不动。

## 二、迁移不是「挪文件」，是「挪引用」

`legacy/` 是本仓既有归档惯例（`legacy/congyu` 里就是旧脚本 + 旧 glb，整目录不进库），
所以落点不新造。改到的引用：

- **活读取方**：`workflows/binding/graft_summary.py` 的 `CASES` 原按 `REP / glb` 解析，两个条目改成带 base 的
  `GRAFT / "_arp_lian.glb"`，`glb_skin()` 调用相应改直传 Path。重跑验证
  `arp=339 joint / graft=24 joint` 与迁移前一致——**这才算迁移成功**，不是文件到位就算。
- **用法示例**：`arp_graft.py` / `workflows/binding/arp_trial.py` 顶部 docstring 的命令行。
- **文档指针**：`docs/001` §P1 产物位置、`docs/132` 大二进制表、`docs/100` 两段「复现」命令块。
  `docs/100` 是当轮实录，只在命令块前补一行迁移说明，**不改写历史命令本身**。

## 三、子代理数字证伪清单（`AGENTS`「行号是写作快照」的同族：数字也是）

分片回报后按硬规矩回抽决定性读数，四条里三条与实测不符：

| 分片说 | 实测 | 后果 |
|---|---|---|
| 「anim_video 14 组已合成，帧序列 ≈219 MB」 | **5 组 / 200.8 MB**（逐组按同名 gif+mp4 判） | 若照抄，会删掉 9 组**唯一**视觉证据 |
| 「根 `reports/e1/` 是空目录」 | **非空**：`fixcheck.json`（该件已按 `docs/219` 出库、**文件已删**）/ `fixcheck_parts.json`（**文件已删**，同因）/ `fixcheck_front.png`（610 KB，mtime 当日 00:33，**当时**仍在盘，此后已出库） | 属并行会话在制品；差点被当垃圾 rmdir。**结论仍成立**（该目录当日非空，PNG 当时在盘），只是那两份 JSON 已被清出 |
| 「`layout_final.json` 与 `layout_now.json` md5 相同」 | **两文件已不存在**，盘上只剩 `layout_20261128.json` | 该项作废；并行会话在这一小时内自己动过 |
| 「`_graft_lian.blend1` 162 MB 零引用」 | 属实（169,428,810 B，grep 零命中） | 已删 |

另有一条来自文档层分片，同样证伪：「`infrastructure/docs/docgen.py:503` 注释写 9 份资产 `说明.md` ≠ 现 12 份」——
那行是 2026-11-29 那次 **CRLF 实测的历史快照**（"实测 21 个含生成块的文档里 13 个是 CRLF，
含 9 份资产说明.md"），不是对现况的断言。**把历史证据读成过期镜像**是审查类子代理的常见误判，
下结论前得先看那句话的时态和上下文。

## 四、顺带查出的证据链断裂（已修，见 §六）

重跑 `workflows/binding/graft_summary.py` 时发现 `own24` 行 `joints` 由 24 变 `null`：
`CASES` 里 `../../永不枯萎的世界与终焉之花-莲/生成基础建模/莲-50k-最终绑定.glb` **整个目录已不在盘** <!--dangling-ok-->
（该资产现有 `常服/`、`生成源（tripo3d-p2）/`、`绑定成品/`，无 `生成基础建模/`）。
即 HEAD 版本早就是死路径，只是 `reports/autorig_graft_summary.json`（该机读读数已按 219 清理、不再在库）冻结着迁移前的读数没暴露。

当轮处置：**不把 JSON 留在重算结果上**——把该字段还原成 HEAD 内容（`git diff` 对该文件为空），
不拿「文件被挪走」当理由悄悄改掉一张进过文档的对照表；拍板留给下一轮。

## 六、拍板与落地（2026-12-02 续）：改指现交付件

先量了再改，两个事实决定了改法不是「换个路径」那么轻：

1. **现交付件不是当年那个件**：`lian_tri_animated.glb` 是 **73 根 skin joint 的 Rigify DEF**、另一份网格
   （48,248 面）、**另一个 gate**（0.9995 m → 9.0 mm），而 docs/100 那张表的前提写着
   「同一份网格 + 同一套 16 语义关节 ±45° + gate 12.88 mm」。直接替换 `own24` 行 = 伪称同条件对照。
2. **`joints` 本就不必依赖那个二进制**：探针报告自己记了 `bones_deform`
   （own24=24 / rigify=31 / arp=339 / graft=24），旧实现却去 419MB 的 GLB 现读 skin——基件一丢整列变 null。

落地（`workflows/binding/graft_summary.py`）：

- `joints` ← 报告的 `bones_deform`，GLB 在盘时只作交叉核对（不等则打印告警）；JSON 另存 `joints_glb`。
  **四行历史数逐列不变**（92.70/1,674/479 等全部复核一致），Rigify 行由 `—` 补成 **31**。
- 新增第 5 行 `current`：数据切片自交付时固化的 `reports/ch_lian_deform.json`（已出库，按 docs/219 料不进库；438 = 73 骨 × 6 轴向 ±45°，
  最坏 DEF-spine Z−45 268.47 mm，与 `asset.json` 同一轮），取 `DEF-{shoulder,upper_arm,forearm,hand,
  thigh,shin,foot,toe}.{L,R}` 16 根 → 96 姿态，**不含 `.001` 拉伸链**（含进去等于换实验）。
- `fail` 列改从姿态记录现算 `Σ(gt_edge>0)`：先实测四行历史报告的 `failed_poses` 与此式**完全等值**
  （56/34/44/70），才敢在切片行上用同一式——这正是 AGENTS「`failed_poses` 语义是超线姿态数」的机器验证。

现况行读数：**超线姿态 31/96、峰值 98.65 mm、Σ超线边 1,544、p99 1.54 mm**。
成对读的活例——峰值比当年 graft 实验的 46.79 mm 更坏，Σ超线边却比 own24 基线 11,985 好 7.8 倍、
也比 graft 的 2,891 好；单看任一列都会得出相反结论。详表与不可同列比的口径注见 `docs/100` §十。

## 五、体积账（改前 / 改后）

```
_rigcheck/reports/         1.44 GB  →  604 MB
  ├─ anim_video/            247 MB  →   54 MB
  ├─ _graft_lian.blend1     162 MB  →   （删）
  └─ _{arp,graft}_lian.*    417 MB  →  （迁至 legacy/lian_graft/）
_rigcheck/legacy/           781 MB  →  1.19 GB   （整目录 gitignore，不进库）
```
git 侧无变化：被删/被迁的四类文件本就被 `reports/*.blend`、`reports/*.glb`、`*.blend1`、
`reports/anim_video/`（已出库，按 docs/219 料不进库）、`legacy/` 排除；`git ls-files reports` 前后都是 509 个，无跟踪丢失。
