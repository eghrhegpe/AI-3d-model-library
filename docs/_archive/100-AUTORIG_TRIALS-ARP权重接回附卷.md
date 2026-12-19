# 100 附卷 · 自动绑定：ARP 权重接回自建 24 骨（原 §十 及注）

> 一句话：100 的 ARP 权重接回附卷（原 §十 至文末，原样迁出，节号不变）；结论以正文为准。
> 服役：证据
> 来源：docs/100-AUTORIG_TRIALS.md（2026-12-17 原样切出）
> 状态：归档附卷

## 十、接回去：ARP 的权重装进自建 24 骨（2026-11-27）

第六节的结论是"ARP 单关节最好，但导出 339 joint 不能交付"。那么问题就变成一句：
**能不能只搬它的权重，不搬它的骨架？** 能，而且搬回来以后比原版好一大截。

**做法（`_rigcheck/arp_graft.py`，一个命令 5 s）**：打开 ARP 已绑好的工程 → 从交付 blend 只 append 回
`Lotus_Rig`（24 骨）→ 把顶点组权重按映射摊到 24 骨上 → 每顶点裁到 4 骨并归一 → 导 GLB。
网格、骨架、闸门都不变，**唯一动的变量是权重来源**，这是本项目里最干净的一次 A/B。

**映射不能"一根骨对一根骨"**，这是本节唯一的技术点。ARP 的 `spine_01` 跨骨盆到腰、`forearm_stretch`
跨肘、`c_arm_twist_offset` 骑在上臂/前臂之间——整根判一个目标必然丢一段。第一版按骨段最近，
量出来的结果是 `head.x → Neck`、`toes_01 → Foot`、`forearm_stretch → UpperArm`，头会跟着脖子骨走。
改成**骨段均匀采样 9 点、每点投给最近的自建骨，票数比例就是分配系数 α**：

```
spine_01.x   → Hips 0.56, Spine 0.44          # 跨两段，按高度自然拆
spine_02.x   → Chest 0.78, Spine 0.11, Neck 0.11
forearm_twist.l → ForeArm.L 0.89, Hand.L 0.11
head.x       → Head 0.89, Neck 0.11
root.x       → Root 0.56, Hips 0.44           # 见下面第三条坑
```

**三个跑法坑**：

1. **不能拿"顶点组存在"当"有权重"。** ARP 给 67 根骨都建了组，其中 38 个是 `c_index2.l` 这类控制器，
   压根没跟 `match_to_rig` 走（还留在 1.83 m 预设位）。按位置映射时它们以 **2,045 mm** 的距离乱指，
   日志里一片 `FAR c_middle2.r → Hand.L`。真正的判据是权重和 > 1e-3，过滤后是 29 根。
2. **`libraries.load` 不会把对象 link 进场景。** append 回来的骨架不在 view layer 里，
   设 `active` 直接报「视图层不包含对象」，导出也不会带上它。
3. **中轴骨要单独护住。** `root.x` 是从原点到骨盆的长骨，采样点全在 x≈0 的中线上，
   最近的自建骨却是左右大腿——实测被投成 `Thigh.L 0.33 + Shin.L 0.33`，等于把全身根骨分给了左腿。
   修法是采样点 |x| < 30 mm 时只在"首尾都在中线上"的骨（Root/Hips/Spine/Chest/Neck/Head）里选。

**结果（同一份网格、同一套 16 语义关节 ±45°、同一 gate 12.88 mm）**：

| 版本 | 导出 joint | 失败姿态 | 最坏 | 超线边 | >2× 线 | p99 |
|---|---|---|---|---|---|---|
| 自建 24 骨（骨热权重，交付版） | 24 | 56/96 | 92.70 mm | 1,674 | 479 | 18.42 |
| Rigify 31 DEF | — | 70/96 | 333.85 mm | 2,900 | 1,342 | 29.08 |
| ARP 67 DEF（原样导出） | **339** | **34/96** | 145.20 mm | 586 | 284 | 6.43 |
| **ARP 权重 → 自建 24 骨（接回）** | **24** | 44/96 | **46.79 mm** | **390** | **34** | 6.62 |

> 列义变更（2026-12-02）：`导出 joint` 改认探针报告当轮自记的 `bones_deform`，GLB 在盘时只做交叉核对
> （`workflows/binding/graft_summary.py`）。所以 Rigify 行不再是 `—` 而是 **31**；own24 基件（`莲-50k-最终绑定.glb`）已不在盘，
> 该格 24 来自报告而非二进制——**行不再依赖 417MB 试验件存活**。

**现况补行（2026-12-02 拍板「改指现交付件」）**：上表四行的前提是「同一份网格 + 同一 gate 12.88 mm」，
而莲的现交付件 `lian_tri_animated.glb` 是**另一份网格**（Tripo 三角面重做线，48,248 面 / 73 根 skin joint）、
**另一个 gate**（身高 0.9995 m → 9.0 mm）。**不能与前四行同列比**，只作现况读数：

| 版本 | 导出 joint | 超线姿态 | 最坏 | 超线边(峰值) | Σ超线边 | p99 |
|---|---|---|---|---|---|---|
| 现交付件（Rigify DEF，切 16 等价骨，不含 `.001` 拉伸链） | 73 | 31/96 | 98.65 mm | 129 | **1,544** | 1.54 |

切片源是交付时固化的全量探针 `reports/ch_lian_deform.json`（已出库，按 docs/219 料不进库；438 姿态 = 73 骨 × 6 轴向 ±45°，
最坏 DEF-spine Z−45 268.47 mm，与 `asset.json` 的 `checks.deform_probe` 同一轮）。
取 `DEF-{shoulder,upper_arm,forearm,hand,thigh,shin,foot,toe}.{L,R}` 16 根 = 96 姿态，与上表协议同形。

**这条给的是「成对读」的活例**：现交付件峰值 98.65 mm 比当年 graft 实验的 46.79 mm **更坏**，
但 Σ超线边 1,544 比 own24 基线的 11,985 好 7.8 倍、也比 graft 实验的 2,891 好——
只看峰值会得出「变差了」，只看超线边会得出「变好了」，两个数一起读才是：**撕裂范围收敛、个别关节峰值仍高**。

四条结论：

1. **能接回去，而且接回来比原版好。** 最坏 92.70 → **46.79 mm**（腰斩），超线边 1,674 → **390**（−77%），
   p99 18.42 → 6.62（−64%）。joint 仍是 24，Unity 256 调色板上限、VRChat 的骨预算都不再是问题。
   Rigify 那行用的是 16 语义关节口径（333.85）；第六节表里的 223.06 是全 DEF 骨口径，两者别混着比。
2. **失败姿态数没赢 ARP 原样（44 vs 34），但那不是质量分。** 单骨超 gate 的计数对"有一根顶点超一点"
   和"一万条边超一倍"一视同仁；真正有判别力的是最坏值、超线边数、>2× 线数——这三项 graft 版全胜，
   连"ARP 原样"也赢。`>2× 线` 从 479 掉到 **34** 是最能说明问题的一格：交付版有 479 条边在抬肩时被拉过 25.8 mm，
   ARP 权重摊平后只剩 34 条。
3. **ARP 的价值在权重，不在骨。** 它的 twist/stretch 骨合并进主骨后，摊平效果没有消失（gt_edge 反而从 586 降到 390），
   因为原来的 145 mm 最坏值就出在 `arm.l` 与 `arm_stretch.l` 两套骨之间的相对错位上——合并成一根反而少了一次打架。
   所以"想要 ARP 那种单关节表现"的正确做法不是换骨架，而是**换权重**。
4. **它的病一条没治。** 长发被绑在脊柱上的病灶原样保留（`spine_01` 的 11,665 权重量按 0.56/0.44 拆给 Hips/Spine），
   只是从"头跟着腰扭"变成"头跟着胯扭"。`Shoulder.*` 仍是 graft 版最坏位置（46.79 mm，390 条超线边）——
   骨架里没有发丝骨、没有袖骨，换谁的权重都一样。

**顺带补上闸门的一个缺口**：`glb_gate` 之前不查 skin 的 joint 数，ARP 那份 339 joint（310 个空组）是 **PASS**。
Unity 单个 skinned mesh 的调色板上限是 256，超出会拆分或报错，而闸门一声不响。已加 `JOINT_PALETTE`
（WARN，非 FAIL——UE 上限更高、glTF 本身不设限）：ARP 原样现在是 `WARN JOINT_PALETTE`，graft 版仍 PASS。

**还剩的账**：graft 版有 42,938 / 74,862（57.4%）顶点在合并后超过 4 骨、被裁到 4 骨并重归一。
这份 GLB 里是干净的（≤4 骨、权重和 = 1），但 `.blend` 里丢掉的那点权重没有记录——
和第九节待办 1 是同一件事：`deliver` 应该把 `gt4_pct` 写进 `asset.json`，别让"裁掉多少"继续是隐形的。

复现：

```
# 注：`莲-50k-最终绑定.blend` 当前已不在盘（`生成基础建模/` 整目录已随交付线迁移消失；
# 复现前需先找回或回 S2 重出该基线文件）。dangling-ok
# 注2：四个试验大件 2026-12-01 从 _rigcheck/reports/ 迁到 _rigcheck/legacy/lian_graft/（省盘 419MB）。
blender -b --python _rigcheck/arp_graft.py -- --arp _rigcheck/legacy/lian_graft/_arp_lian.blend \
  --base "永不枯萎的世界与终焉之花-莲/生成基础建模/莲-50k-最终绑定.blend" \
  --out-blend _rigcheck/legacy/lian_graft/_graft_lian.blend --out-glb _rigcheck/legacy/lian_graft/_graft_lian.glb
blender -b --python _rigcheck/glb/glb_probe.py -- --glb _rigcheck/legacy/lian_graft/_graft_lian.glb \
  --out _rigcheck/reports/autorig_lian_graft_glb.json \
  --bones "Shoulder.L,UpperArm.L,ForeArm.L,Hand.L,Shoulder.R,UpperArm.R,ForeArm.R,Hand.R,Thigh.L,Shin.L,Foot.L,Toe.L,Thigh.R,Shin.R,Foot.R,Toe.R"
python _rigcheck/workflows/binding/graft_summary.py        # 四版本一张表 → reports/autorig_graft_summary.json
```
