# 常陆茉子 · 新资产绑骨实测（Rigify 带手指 metarig + 骨热）

> 一句话：茉子 Rigify 绑骨三版摆位对照（T-pose / 整转 / 逐骨摆位）
> 服役：证据
> 来源：本机实跑
> 状态：11-27

日期：2026-11-27　执行：`D:/GameDev/sandbox/20261127-matsuri-gen/`
输入：`matsuri_3dgen.glb`（单图生成，59,996 面，43,162 顶点，**无骨架**）

## 先回答"Rigify 权威吗、要搜论文吗"

- **不用搜论文。** Rigify 是 Blender 5.2 内置插件（`5.2/scripts/addons_core/rigify/`），
  `metarigs/human.py` 实物含 thumb/index/middle/ring/pinky 全手指链——这是工程事实，论文不会教你某个版本的插件 API。
- 项目 `docs/007-PAPERS.md` 收的 5 篇（RigNet / PhysSkin++ / Heat Method 等）结论依旧成立：
  算法只给"合理权重"，给不了"过不过 0.9% 身高 gate"。
- 真正权威的是本机实测 `100-AUTORIG_TRIALS.md`：它已经用闸门打回过 Rigify 的"假通过"
  （DEF 骨带 `COPY_TRANSFORMS`，174/186 次旋转空转），并给出了同一套闸门下 Rigify vs 自建 vs ARP 的数字。
- 并行会话已补测 **Auto-Rig Pro 3.78.32**（`006-AI_PIPELINE_NOTES.md:163-167`）：单关节最好、
  但把 9,467 个长发顶点绑到 `spine_01`（466mm），且导出 339 joint 只有 29 带权重。
  本次按用户指定路线先跑 Rigify，ARP 留作后续对照。

## 入口控面先兑现

| 项 | 存量（丛雨/莲） | 本次生成件 |
|---|---|---|
| 三角面 | 1,430,512 | **59,996** |
| 面/骨比 | 84,148:1 | **375:1**（160 形变骨） |
| 结构闸门 | 存量带已知限制 | **PASS**（0 未加权、权重和全 1.0、≤4 骨） |

生成端 `--face-count 60000` 一行参数，把面数从 143 万压到 6 万——教程 §5.4「新资产生成阶段就定拓扑」的纪律，不需要 Tripo / API key / 拉外部仓库。

## 三版 metarig 摆位对照（唯一变量：手臂骨位置）

| 版本 | 做法 | 单骨失败 | 复合失败 | 最坏 | 超 4 骨顶点 |
|---|---|---|---|---|---|
| v1 | 默认 T-pose metarig 按身高缩放 | 177/960 | 37/48 | 182.0mm @DEF-spine | 14,427 |
| v2 | 整体绕 Y 转 50° 模拟 A-pose | 135/960 | 36/48 | 182.0mm @DEF-spine | 11,398 |
| **v3** | **按顶点分布逐骨摆肩/肘/腕/指** | **114/960** | **29/48** | **162.8mm @DEF-spine** | 11,180 |

gate = 身高 1.190m × 0.9% = **10.71mm**。三版都挂在 gate 上，但趋势明确：
**metarig 越贴合实际关节，骨热权重越准**——v3 的 `DEF-forearm.L.001` 从 v1 的 0 个顶点变成 804 个顶点，手臂终究拿到了自己的权重。

对照存量莲的 Rigify 31 骨：146/186 单骨、42/42 复合、最坏 333.9mm。
本次 v3 单骨失败率 11.9%（114/960）明显好于莲的 78%，但**样本不可直接横比**：
姿态数不同（960 vs 186）、骨数不同（160 vs 31）、网格不同（自然下垂单壳 vs A-pose 分件）。
唯一能确定的结论：入口控面 + 逐骨摆位，把形变失败压到了一个数量级更低的水平。

## 根因：不是工具，是模型

`bone/bone_extent.py` 在 v3 上的实测：

- `DEF-spine` 领地 x[-40,41] z[599,699] —— 落在大腿根/骨盆位置，而不是脊柱该在的胸腔；
- `DEF-shoulder.L` 1,902 顶点、`DEF-thigh.R` 2,061 顶点，彼此领地重叠；
- 面部骨 `DEF-brow` / `DEF-forehead` 在 v1 里吞了长发顶点（最坏 943mm / 58mm）。

结论和三份历史报告一致：**没有发丝骨/裙骨/袖骨，骨热就没有正确选项**，
它按"离哪根骨近、可见性"分配，长发垂在头侧就给脸骨，手臂贴身就给肩骨/脊柱骨。
autorig 解决"没有骨架"，不解决"骨架里没有二级骨链"。

## ✅ deliver 口径 bug（已修，2026-11-27）

最初 `run.py deliver --poses` 对本次 Rigify 骨架判了 `PASS_WITH_LIMITS`，但同一份 GLB 用 `glb/glb_probe.py --poses` 单独量是 114/960 超线。
原因不是关键词表——`NAMED_POSES` 做子串匹配，`DEF-upper_arm` 里的 `upper_arm` 能命中。
真正原因：`deliver` 第 3 步走 `in_blender(blend, "probe_deform.py")`，
Rigify 的 `DEF-*` 在 `.blend` 里带 `COPY_TRANSFORMS`，旋转被约束当场覆盖 →
`poses_blocked=694`、8 个复合姿态 `skipped`、只剩 266 次无效旋转，最后空跑判过。
（这与 `docs/001-RIGCHECK.md:208` 记的 MMD 骨名空跑是同一类"摆不动 = 摆了没超线"假通过。）

修法（`_rigcheck/run.py` `cmd_deliver`）：形变步跑完后读报告，若 `named_poses.skipped > 0` 或 `poses_blocked > 0`，
用 `find_blender() -b --python glb/glb_probe.py -- --glb <glb> --out <report> --deg <deg> --poses` 补跑并覆盖报告。
`glb_probe` 与 `probe_deform` 报告格式一致，`tools/asset/manifest.py` 无需改动；无约束资产不受影响（不会触发补跑）。

验证：`matsuri_rigged_v3` 重跑 `deliver` 后，形变报告从 `29/266 blocked=694` 变成
**`114/960`、复合 `29/48`、`blocked=0`**，与单独跑 `glb_probe` 完全一致。

## 产物

| 文件 | 说明 |
|---|---|
| `matsuri_rigged_v3.blend` / `.glb` | **最佳版本**（逐骨摆位），160 形变骨，17 MB |
| `matsuri_rigged.blend` / `.glb` | v1 默认 T-pose |
| `matsuri_rigged_apose.blend` / `.glb` | v2 整体旋转 50° |
| `deform_v3.json` 等 | 三版形变探针报告 |
| `gate_rigged.json` | 结构闸门 PASS 报告 |
| `asset.json` | deliver 产物（注意上面的口径 bug，不可直接采信） |

## 下一步（按优先级）

1. **挡得住的先挡住**：`DEF-spine` 182mm 经三次证伪，确认不是权重/层级能修的（下节详述）。
   真要压到 gate 内只有换骨架结构：自建单段 Spine（莲 33mm），或不用 Rigify 的上半身链。
2. **接受 known_limits 交付**：v3 的 114/960 已优于存量莲 Rigify（146/186），
   把 `DEF-spine` 列为已知限制，按 `PASS_WITH_LIMITS` 交付，别再为 182mm 死磕。
   （2026-12-02 补：休闲服 v1su 上同骨同轴同角仅 58.91mm——「别硬修」结论不变，
   但 182mm **不是常数**，量级随网格/权重版本浮动 4.6×；写 known_limits 带版本号。详见 `docs/721` 末节。）
3. **修贴图**：预览图里手臂/脸发白，查 GLB 材质 alpha 通道或光照。
4. **多视图生成**：把三张图传公网 URL 用 `--multi-view`，从入口减少"A-pose 贴身手臂"这类拓扑难点。

## 附：`DEF-spine` 182mm 的三次证伪（2026-11-27 晚）

横向对照（`gate` 口径统一为身高 ×0.9%）：

| 资产 / 骨架 | 脊柱骨最坏 | 超线边 |
|---|---|---|
| 自建莲 24 骨 `Spine` | 33.5mm | 54 |
| 存量莲 Rigify `DEF-spine` | 135.4mm | 7,386 |
| 新建 Matsuri v3 Rigify `DEF-spine` | 182.0mm | 3,502 |

同一结构（Rigify 7 节脊柱链）存量 135mm、新建 182mm，新建还略好（超线边少一半）。
自建单段 Spine 33mm，差 5 倍——差异来自骨架结构，不是绑法。

三次针对性实验，**全部失败**：

| 实验 | 假设 | 结果 |
|---|---|---|
| v4 把 `.001~.003` 权重归并给 `DEF-spine`、`.005~.006` 归并给 `.004` | 权重扩散导致 | spine 仍 182.0mm，总失败 114→107（权重和反而被脚本破坏：avg 0.97 / 20,173 行异常，脚本作废） |
| v5 把 7 节链层级扁平（全部直接挂 `DEF-spine`） | 父子链联动导致 | spine 仍 182.0mm，失败 111/960 |
| v6 把 `DEF-spine` 骨长 0.092 → 0.165m（1.8×） | 短骨旋转半径大 | spine 仍 182.0mm，失败 114/960（完全不变） |
| `bone_extent` + GLB skin 属性直接查权重 | 顶点错绑 | `DEF-spine` 强权重 348 顶点全在 z[0.592,0.699]，mid/weak 也在 z[0.54,0.73]——**空间分布完全正常** |

探针本身已验证有效：同一份报告里 `DEF-toe.L` 只有 4–13mm、`DEF-f_index.01.L` 0mm、
`DEF-spine` 162–182mm，位移量与骨的影响范围成正比，不是空转假象。

最终结论：`DEF-spine` 182mm 是**几何必然**——转 45° 时，腰侧顶点到脊柱骨轴的横向距离
（x ±0.1m）决定位移约 80mm，叠加 p99 累积到 182mm。骨沿 z 加长不改变横向旋转半径，
权重归并和层级扁平也不改变「旋转轴心 + 受力半径」。四次实验全部证伪，
**不要再试第五种改法**。真正的选择只有两条：
1. 修 gate 口径：躯干骨单独放宽（例如 45° 躯干用 3% 身高），或降测试角度到 20°；
2. 接受 `PASS_WITH_LIMITS`，把 `DEF-spine` 写进 `known_limits` 交付。
这已不是绑骨质量问题，是验收标准的定义问题。

## 附二：metarig 断连/重连与 rigify_generate 的三条硬规则（2026-11-28 v4 实测）

v4 重新生成（校服3 焊接件 26,745 顶点 / 27,988 面 / gate 9.0mm）时踩到的 rigify 交互坑，
全部由「摆位必须先断连」引出：

1. **摆位前全断 `use_connect`，摆位后必须按默认模式原样恢复，不能按距离重连。**
   - 全断直接 generate → `list index out of range`（链式 rig 依赖连接建 IK/FK）。
   - 按「head 距父骨 tail <1e-4 即重连」恢复 → `RIGIFY ERROR: Bone 'spine.004':
     Cannot connect chain - bone position is disjoint.`
     根因：human metarig 里 **typed 根骨默认就是断开的**（`spine.004`(super_head)、
     `face`(super_face)、`shoulder/upper_arm/thigh/palm/f_*.01/breast/pelvis`），
     断连是 rig 边界声明。连回去 = 让 `basic_spine` 把 spine.004~006 吞进自己的 org 链，
     super_head 的父 rig 检查（`chain_rigs.py:243`，比对父 org 末骨 tail vs 本 rig 首骨 head）
     就变成比对 `spine.006.tail` vs `spine.004.head` → 必然 disjoint。
   - 正确做法：断连前先 `CONN = {b.name: b.use_connect for b in eb}`，摆完照抄恢复。
     5.2 human metarig 159 骨默认 99 连。
2. **断连状态下 object 模式 `data.bones[i].head` 返回未解析的 parent-local 值**
   （connect 子骨存 (0,0,0)），渲染/调试一律读 `edit_bones`。
3. **骨热给不了封闭内壳权重**：眼球/牙/舌这类与外表不连通的壳 787/26,745 顶点零权重，
   `ARMATURE_AUTO` 静默跳过。补法：按「到 DEF 骨线段最近距离」吸附单骨 1.0
   （`stageB_rigify.py` 3b 段），比留零权重进引擎当静态件强。
   另有 6 个零面积面要先删（芦花教训，heat 遇零面全批失败）。
