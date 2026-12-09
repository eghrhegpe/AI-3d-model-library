# 178 · ARP 袖根 c 版推 deliver 闸门：卡在骨族口径，不在权重

> 一句话：**c 版推四步闸门 = BLOCKED，三条结构 FAIL 与袖根无关**（原版 GLB 逐字相同）：`upperarm` / `calf` 整族 0 权重不是权重没分，是 ARP 把上臂 45.6% 主导点给了 `shoulder`（族表认作 clavicle）、32.3% 给了控制骨 `c_arm_twist_offset`，唯一名字像上臂的 `arm_stretch` 只驱动手臂 **35.9mm**（`shoulder` 是 177.9mm）；腿同病（`thigh_stretch` 67.2% / 小腿 `leg_stretch` 只剩 341 点）。族表补 `*_stretch` 只能消掉 upperarm/calf 两条，`forearm` 主骨 0.79% vs twist 0.71% 消不掉。形变 **518/2,106** 失败，最坏在 `c_root_master` 369.6mm / `head` 84.7mm，`gt_2x` 是**边长变化**不是位移倍数（整体刚性转动应为 0，实测 1,654 条 >18mm = 真撕裂）。`bind=no-weights` 只由 26/32,132 顶点触发，GLB 侧 `unweighted_vertices=0`。结论：c 版是「袖根可修」的技术验证件；要让 ARP 过闸门等于重做骨架分层，仍不如只搬权重
> 服役：证据
> 来源：`.work/arp73/bone_mass.py` / `arm_dom.py` / `who_drives.py`；`run.py deliver --asset ch_congyu_arp73`
> 状态：11-30
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

日期：2026-11-30
产物：`.work/arp73/sleeve_v1/sleeve_v1_c.blend` / `c.glb`（177 之后仍**不是**交付件）
关联：`docs/168`（换权重源否决）、`docs/173`（ARP 和服失败）、`docs/176`（大袖焊合壳 + 袖根平滑）
一句话：**四步闸门全跑完，BLOCKED。三条结构 FAIL 与 c 版平滑无关——原版 GLB 逐字相同；
真原因是 ARP 把上臂职责压在 `shoulder`（族表认作 clavicle）和控制骨 `c_arm_twist_offset` 上，
唯一名字像上臂的 `arm_stretch` 只驱动手臂 35.9mm。**

## 一、四步读数（`run.py deliver --poses`，40 s）

| 步 | 结果 | 关键读数 |
|---|---|---|
| 1/4 结构闸门 | **FAIL** | `EMPTY_CHAIN:upperarm` / `TWIST_FED:forearm` / `EMPTY_CHAIN:calf`；另 WARN `JOINT_PALETTE`（351 joint > Unity 单 mesh 256） |
| 2/4 绑定 | **no-weights** | 主体 `丛雨-和服1` weighted **32,106/32,132**（26 点无权重，缺 0.08%）；68 组全部对得上骨；另 60+ 个 `cs_*` 显示体判 SKIP_NON_RIG |
| 3/4 合成形变 | **518 / 2,106 姿态失败** | `.blend` 侧 blocked=144 → 自动改 GLB 重跑；最坏 `c_root_master.x X-45°` max **369.6mm** / 3,667 条 >gate / 1,654 条 >2× |
| 4/4 自带动作 | 空跑 | `actions=[]`——ARP 工程里没有动作，静态绑定交付 |
| 固化 | **BLOCKED** | reasons：①weighted < verts ②GLB 结构性错误 |

**原版对照**：同一份 `orig.glb` 跑结构闸门，三条 FAIL 的 code 与顺序完全一致（`upperarm` 0 权重 / `forearm` 0.79% vs twist 0.72% / `calf` 0 权重）。c 版把 `forearm` 的 twist 子骨从 0.72% 降到 0.71%，其余不动。
**结论：c 版没有引入新问题，也没有修掉这三条——它们不在袖根上。**

## 二、`upperarm 整族 0 权重`到底是什么

不是权重没分出去，是**名字对不上族表**（`rig_families.FAMILIES` 认 `upperarm` / `upper_arm`）。
把手臂系（骨名含 arm/forearm/hand/shoulder）3,917 个顶点的**主导骨**摊开看：

| 主导骨 | 顶点 | 占比 | 族表归类 |
|---|---|---|---|
| `shoulder.r` | 1,000 | 25.5% | clavicle |
| `shoulder.l` | 789 | 20.1% | clavicle |
| `c_arm_twist_offset.l` | 701 | 17.9% | **未归族**（控制骨） |
| `c_arm_twist_offset.r` | 564 | 14.4% | **未归族**（控制骨） |
| `arm_stretch.r` | 186 | 4.7% | **未归族**（不含 upperarm 字样） |
| `arm_stretch.l` | 153 | 3.9% | 未归族 |
| `forearm_twist.l/r` | 146 / 132 | 7.1% | forearm（helper） |
| `forearm_stretch.l/r` | 106 / 101 | 5.3% | forearm |
| `hand.l/r` | 23 / 16 | 1.0% | hand |

上臂 45.6% 归 `shoulder`、32.3% 归控制骨、8.6% 归 `arm_stretch`。
腿同病：`thigh_stretch` 吃 67.2%、`thigh_twist` 18.3%、`foot` 7.4%，**小腿 `leg_stretch` 只剩 3.1%（341 点）** → `calf` 族 0。

把 `*_stretch` 补进对应族再算一遍（假设只改族表、不动资产）：

| 族 | 现口径 own% | 补 stretch 后 own% | 判定变化 |
|---|---|---|---|
| upperarm | **0.00** | 1.49 | FAIL → 过（`own≥1.0` 不触发任何判词） |
| calf | **0.00** | 1.42 | FAIL → 过 |
| forearm | 0.79（twist 0.71） | 0.79（twist 0.71） | **仍 FAIL**（TWIST_FED 判据不变） |

即：改族表能消掉两条，`forearm` 那条消不掉——前臂主骨确实只吃 0.79%。

## 三、谁真的在动手臂（GLB 纯 FK 逐骨 +45°）

闸门的判词是「名字」，这里给「行为」。GLB 里控制骨已被烘成普通 FK 骨，直接转就能看它管多少网格：

| 转的骨 | 以它为主导的点 | 全动 | 手臂最大位移 | 手臂平均 |
|---|---|---|---|---|
| `shoulder.l` | 789 | 100% | **177.9 mm** | 5.8 |
| `c_arm_twist_offset.l` | 701 | 100% | **107.7 mm** | 6.7 |
| `forearm_stretch.l` | 106 | 100% | 113.8 mm | 2.2 |
| `forearm_twist.l` | 146 | 100% | 61.5 mm | 1.1 |
| `arm_stretch.l` | 153 | 100% | **35.9 mm** | 2.1 |
| `hand.l` | 23 | 100% | 23.3 mm | 0.4 |
| `c_hand_ik.l` / `c_arm_ik.l` | 0 | — | 0.0 | 0.0 |
| `root.x`（对照） | 3,415 | 100% | 36.5 mm | 1.7 |

三件事一次说清：

1. **真正摆动上臂的是 `shoulder`**（178mm），它在标准 humanoid 里是锁骨位。Unity/VRM 重定向按 `upperarm` 名找骨，找不到 → 上臂不动。
2. **控制骨 `c_arm_twist_offset` 承担 32% 上臂**（108mm）。控制骨是给动画师的 IK 手柄，把它烘进 skin 当形变主骨，等于交付件里「手柄」在拉布。
3. **`arm_stretch` 名字最像上臂，只驱动 35.9mm**——它是「拉伸补偿骨」，本来就不该是主骨。
4. IK 目标骨（`c_hand_ik` / `c_arm_ik` / `c_foot_ik`）0 主导点、0 位移——这部分 ARP 是对的。

这条与 `docs/100` §六「ARP 导出 339 joint / 只有 29 根带权重」同源，这次是用**出库闸门的判词**再确认一遍：351 joint / 69 根带权重。

## 四、形变 518/2,106：这不是判据噪音

`probe_deform` 的 `gt_2x` 是**边长变化量**（`|L - L0| * 1000`，见 `measure_pose`），不是位移倍数。
所以「根骨转 45° 出 369mm」不能当整体刚性转动放过去——**纯刚性转动边长变化应为 0**，实测 1,654 条边变化 >18mm，是真拉伸。

| 姿态 | max_mm | p99 | >gate(9mm) | >2×(18mm) | 说明 |
|---|---|---|---|---|---|
| `c_root_master.x` X-45° | 369.6 | — | 3,667 | 1,654 | root 只主导 10% 顶点（3,415/33,721），转它时与邻骨交界被拉开 |
| `c_root.x` X-45° | 409.3 | — | 2,993 | 903 | 同上（与 root.x 同一结果，控制骨复制） |
| `head.x` Z-45°（.blend 侧） | 84.7 | — | 383 | 304 | 头骨吃 31.07% 质量（11,008 点 = 头+长发），转动时发尾被拖 |
| `shoulder.r` Y-45°（.blend 侧） | 185.3 | — | 307 | 98 | 上臂主责骨，手臂 46% 主导点，转它必然大位移 |

对上的三条与 `docs/173` 完全一致（长发被 head 抓、裙摆被腿抓），与 `docs/176` 的袖根撕裂带无关——袖根在 `arm_stretch ↔ shoulder` 之间，量级 11~22mm，不在这 518 条的最坏名单里。

## 五、`bind = no-weights` 来自 26 个顶点

`parse_bind_records` 的口径是 `weighted < verts` 一律降为 `no-weights`，主体 32,106/32,132 → 26 点（0.08%）直接打穿整个资产的绑定结论。

两个口径在这里分叉，`reasons` 已写明「GLB 侧以 `glb_gate/unweighted_vertices` 为准」：

| 口径 | 读数 |
|---|---|
| `.blend` 侧 `check_bind` | 32,106 / 32,132（26 点无权重）→ **no-weights** |
| GLB 侧 `glb_gate` | `unweighted_vertices = 0`，`weight_sum_range = [1.0, 1.0]`，`weight_sum_bad_rows = 0` |

导出时 4 骨裁剪 + 重归一化把那 26 点补上了。**所以这条 BLOCKED 是判据严格性，不是资产缺陷**——但按现规矩它就是红的，不能绕。

## 六、c 版现在的定位

| 项 | 状态 |
|---|---|
| 袖根撕裂 | 已修（`.blend` 283→94 条 >2×；GLB 173→70，最坏 22.5→11.2mm） |
| 结构闸门 | **FAIL ×3**，与 c 版改动无关，ARP 骨架自带 |
| 绑定闸门 | no-weights（26 顶点，GLB 侧为 0） |
| 形变闸门 | 518/2,106，最坏在 root/head，不在袖根 |
| 动作 | 无 |

**结论：c 版是「袖根可修」的技术验证件，不是交付路径。** 要让它变成交付件，得先回答一个更贵的问题：
ARP 骨架要按标准 humanoid 交出去，必须

1. 把 `shoulder` 的 45.6% 上臂权重挪到一根叫 `upperarm` 的骨上（或给 `arm_stretch` 改名并加权重）；
2. 把 `c_arm_twist_offset` 的 32% 从控制骨挪回 DEF 骨；
3. 小腿 `leg_stretch` 那 3.1% 同理。

这三件事的代价 = 重做 ARP 的骨架分层。而 `docs/168` 已经判过「权重源不换」、`docs/100` 判过「ARP 的骨架是负担，权重才是值」。
**所以这条路的选择仍然是「只搬权重回自建/Rigify 骨」，不是「把 ARP 骨架修到能过闸门」。**
本轮的价值是把「不能交付」从体感换成了闸门判词和逐骨位移表。

## 七、复现

```bash
B="千恋万花-丛雨/绑定成品/ARP绑骨成品.blend"  # dangling-ok：绑定成品已清理，读数留档
C=.work/arp73/sleeve_v1

# 结构闸门（原版 vs c 版，一字不差地同三条 FAIL）
python _rigcheck/run.py gate $C/orig.glb --out $C/gate_o.json
python _rigcheck/run.py gate $C/c.glb    --out $C/gate_c.json

# 骨权重全表 + 两口径族表对比
python .work/arp73/bone_mass.py $C/c.glb
# 手臂/腿主导骨分布
blender -b --python .work/arp73/arm_dom.py -- $C/c.glb
# 逐骨驱动（GLB 纯 FK，转 45° 量位移）
blender -b --python .work/arp73/who_drives.py -- $C/c.glb

# 四步闸门全链（--out 指 .work，别覆盖正式 asset.json）
python _rigcheck/run.py deliver --asset ch_congyu_arp73 \
  --blend $C/sleeve_v1_c.blend --glb $C/c.glb --out $C/asset_c.json --poses
```

报告落在 `_rigcheck/reports/ch_congyu_arp73_{gate,bind,deform,anim}.json`（与正式 `ch_congyu_*` 不撞名）。

## 八、已知限制

1. **`--asset ch_congyu_arp73` 是临时 id**，只为让 `deliver` 的报告不覆盖正式件；`asset_c.json` 在 `.work` 下，不是资产目录。
2. **族表判词（`rig_families.py`）没改**。第二节的「补 stretch 映射」只是离线假设（`bone_mass.py` 里的 B 口径），没有改闸门。要不要把 `*_stretch` 纳入族表是独立决策——它会同时改变 8 件 Rigify 交付件的读数，须先全树回放。
3. 形变步的 `.blend` 侧读数（head/shoulder 那两行）来自 blocked=144 之前的半程，最终结论用的是 GLB 侧 2,106 姿态；两侧不可跨口径比绝对值。
4. 逐骨驱动表用的是 ±45° 单轴、以「该骨主导」的顶点为准；不构成「该骨承担多少质量」的换算（那是 `bone_mass.py` 的活）。
5. 小腿只有 341 点主导，但腿系总 10,937 点里含大量和服下摆/袜——本表不区分布料与皮肤，`docs/175` 已单独处理裙摆。
