# 132 · 主骨承载进闸门：解剖判词从手工脚本升为 `glb_gate` 硬判（2026-11-29）

> 一句话：主骨承载进闸门（`glb_gate` 硬判）+ 四次自我打脸实录
> 服役：证据
> 来源：本机实跑（无头 + 纯 Python）
> 状态：11-29

**触发**：`130` §八的第二条待办——「`render`/`anim_probe` 之外补一条『主骨权重』进 `flowcheck`」。
`130` 当时是**手工跑** `rig/rig_anatomy.py` 判的 Tripo，闸门并不知道这层证据存在：
同一类坏绑定今天能进门，明天还能进门。

本文记录的不是「加了一个检查」，而是**这个检查在自家 8 件交付件上连崩四次**的过程——
四次都差点让闸门变成噪音源。

## 一、落点：不新起脚本，直接进 `glb_gate`

为什么不加在 `flowcheck` 里跑 Blender：`glb_gate` 已经逐行读 `WEIGHTS_0`（算权重和、漏权顶点、
最大影响数），**按骨累加质量是顺手的事**，不额外遍历、不启 Blender、纯 Python 秒级。
`flowcheck` 再把它的 JSON 转成一行 S2 结论。

口径抽到新文件 `_rigcheck/rig/rig_families.py`，`rig_anatomy`（Blender 侧，能读 .blend/.fbx）
与 `glb_gate`（纯 Python 侧，只能读 GLB）**共用同一份族表与判词**。此前两边各抄一份，
已经漂过两次：`NeckTwist` 被 twist 规则误杀、`DEF-pelvis.L/R` 混进脊柱链。

## 二、四次自我打脸

### ① 头颈：Rigify 里根本没有叫 head 的骨

第一版直接跑，8 件指针件里 **2 件 FAIL**，报「head / neck 整族 0 权重」。
查骨名——**8 件全部（73 骨）没有任何一根叫 head 或 neck**：

```
丛雨 73 骨：DEF-spine, DEF-spine.001 … DEF-spine.006
```

实测各骨高度（`H=0.870`）：

| 骨 | head_z | rel | 实为 |
|---|---|---|---|
| `DEF-spine.004` | 0.740 → 0.760 | 0.85 | **颈**（极短一节） |
| `DEF-spine.005` | 0.760 → 0.849 | 0.87 | **头** |
| `DEF-spine.006` | 0.849 → 0.938 | 0.98 | **头顶** |

所以按名字单骨判，头颈被整条折进 spine：丛雨的 `spine` 虚高到 **40.66%**，
`head` 变成「整族 0 权重」→ 假 FAIL。**这是自家管线的系统性命名，不是个别资产。**

修法：`classify_all()` 两遍判——整副骨架没有任何 head/neck 命名时，
把 spine 链按数字后缀排序，**末骨判 head、倒数第二判 neck**。

> 中间还错了一次：最初写成「末两骨=head、倒数第三=neck」，在**六骨链**上
> （`spine..spine.005`，芦花的 `luhua_textured_v3..v7` 就是）把颈骨 `.004` 判成头，
> 于是颈族恒为 0 → **15 个旧件假报 `EMPTY_CHAIN:neck`**。改回末骨/倒数第二后归零。
> 已知代价：七骨链上颈=`.005`、头=`.006`，与真实解剖（`.004`=颈）差一档。
> 这个「差一档」是刻意接受的——判词只需要「头颈有没有承载」，不需要精确到哪一节。

### ② CORE 划太宽：颈族在装饰骨密集的绑定里恒为 0

修完头颈，仍有一批 `EMPTY_CHAIN:neck`。查 `luhua_textured_v7`（189 骨）：

```
head 10.29% / neck 0.00% / spine 0.66% / upperarm 0.62% / toe 9.97%
```

颈段被 `head` 与 `spine.003` 两头吸收，是装饰骨密集（发丝、裙摆、饰品各占权重）时的常态。
**「整族空」只有在四肢上才等于「不会弯」**——髋/脊/颈/头属于「分段可粗」，多一节少一节仍能演。

最终 `CORE` 只留四肢主骨：`upperarm / forearm / thigh / calf`，硬判 FAIL；
其余整族空只 WARN。

### ③ `EMPTY_CHAIN` 的触发条件与它自己的文案不符

旧 `rig_anatomy` 里：

```python
if own == 0 and helper == 0: continue          # 真·空链被跳过，永不报
elif own < 1 and helper > 5: TWIST_FED
elif own == 0:           "EMPTY_CHAIN：整族 0 权重"   # 实际 helper 可能是 2.79%
```

即：**真正 0/0 的族被 `continue` 吃掉，报出来的 `EMPTY_CHAIN` 反而是「有子骨权重」的族**，
文案还写着「整族 0」。`130` 那条 `EMPTY_CHAIN×4` 就是这么来的（upperarm 0%/3.9%）。

重划成三分支：

| 条件 | 判词 | 含义 |
|---|---|---|
| own = 0 且 helper = 0 | `EMPTY_CHAIN` | 这条链真的没权重 |
| own < 1% 且 helper > 0 | `TWIST_FED` | 主骨不承重，形变骑在子骨上 |
| own < 1% 且 helper = 0 | （不报） | 见 ④ |

### ④ `MAIN_EMPTY` 设了又撤

第三分支原本想报 `MAIN_EMPTY`（主骨几乎不承重且无子骨代偿）。在自家件上实测：
丛雨颈 0.24%、碧蓝独角兽髋 0.28%——全是「头大颈短 / 骨盆被 `DEF-pelvis.L/R` 分掉」的正常解剖。
**阈值以下的百分比无法区分「配错了」和「这块本来就小」**，于是撤掉，只留注释说明为什么不留。

## 三、顺带挖出 `flowcheck` 两个旧病

加这一行时顺手发现 S2 那行「GLB joints > 0」**一直恒为 0**：

- `glb_gate --out` 写的是**报告包装体** `{counts, records[]}`，单文件读数在 `records[0]`；
  `flowcheck` 按顶层读 `joints`，于是带骨架的资产也亮 WARN。**假红灯，且长期无人发现。**
- 取件按「目录里第一个 `绑定成品/*.glb`」。小春被闸的是 `koharu_animated.glb`（PASS），
  而指针 `koharu_sym_animated.glb` 有硬伤——**闸门看了一个没在用的文件**。
  改为**先认 `asset.json.files.glb`**（AGENTS 早已写「文件名不等于指针」，工具没跟上）。

## 四、读数

### 8 件指针件（`asset.json.files.glb`）

| 资产 | 闸门 | 硬判 |
|---|---|---|
| 丛雨 / 茉子 / 芳乃 / 芦花 / 战舰独角兽 / 莲 / 碧蓝独角兽 | PASS ×7 | 0 |
| **鞍马小春** | **FAIL** | `EMPTY_CHAIN: forearm`、`hand` |

丛雨（修完头颈后的真实分布，可当自家件的基线看）：

```
hip 2.49 / spine 14.03 / neck 9.02 / head 17.61 / clavicle 8.90
upperarm 3.63 / forearm 2.05 / hand 0.45 / thigh 19.39 / calf 2.14 / foot 1.65 / toe 0.40
```

### 全树 62 个 GLB

`36 PASS / 18 WARN / 8 FAIL`。8 个 FAIL 全部有据：

| 类 | 件数 | 明细 |
|---|---|---|
| Tripo 原生绑定 | 5 | `fangnai_fbx44`、`_animlib/src/莲-带动作`、`legacy/congyu`、小春「tripo带贴图」、莲「三角面带动作」 |
| ARP 试验 / 参考素材 | 2 | `_rigcheck/legacy/lian_graft/_arp_lian.glb`（2026-12-01 迁出 reports/）、`参考AI建模/DeepSeek_Reset` |
| **自家交付件** | 1 | `koharu_sym_animated.glb` |

5 个 Tripo 件的判词完全一致：`EMPTY_CHAIN:hip` + `TWIST_FED:neck/upperarm/forearm/thigh/calf`
——与 `130` 手工跑的结论字面吻合，说明**闸门复现了手工判词，不是另起一套**。

## 五、新发现：小春的前臂和手是空的

`koharu_sym_animated.glb`（179,874 顶点，73 骨）：

```
upperarm 1.41% / forearm 0.00% / hand 0.00%      clavicle 1.28%
```

**前臂与手两个族，整族零权重。** 这是从「权重」这一侧独立得到的证据，
与 `129`/`503` 从「骨架-网格坐标系」一侧得到的结论同源：
网格相对骨架差一个反射、手骨悬空 30 cm → 手臂那一片顶点根本没被手臂骨吃到。

两条证据链互不依赖（一条量权重分布，一条量刚体变换/手骨到网格的距离），
指向同一处伤。这比任何一条单独成立都硬。

## 六、判词

**闸门成立。** 三条理由：

1. **不误报**：7/8 指针件 PASS，全树 36 PASS；四次假阳性都在写进闸门之前被自家件打回去了。
2. **不漏报**：`130` 手工判的 Tripo 件，闸门逐字复现；小春的硬伤被独立抓到。
3. **零成本**：复用 `glb_gate` 已有的逐顶点遍历，秒级、无 Blender、无新依赖。

判词口径（写死在这一处，别再抄）：

| 标记 | 条件 | 级别 |
|---|---|---|
| `TWIST_FED` | 主骨 <1% 且同族 twist/tweak >0 | **FAIL** |
| `EMPTY_CHAIN` | 整族 0 权重 | 四肢主骨 **FAIL**，其余 WARN |
| `TOO_DOMINANT` | 单骨 >40% | WARN |

## 七、复现

```powershell
# 单件：整条判词 + anatomy.families 明细
python _rigcheck\glb/glb_gate.py "千恋万花-鞍马小春\绑定成品\koharu_sym_animated.glb" --out reports\gen\k.json
# 全树（会连带报历史件与 Tripo 原生件，是设计如此）
python _rigcheck\glb/glb_gate.py . --out reports\gen\glb_gate_anatomy.json
# 流程体检里的那一行（已自动认 asset.json 指针件）
python _rigcheck\tools/gate/flowcheck.py 千恋万花-鞍马小春
# Blender 侧（能读 .blend/.fbx，可看每骨顶点数）
& $BLENDER -b --factory-startup --python _rigcheck\rig/rig_anatomy.py -- `
    "千恋万花-朝武芳乃\fbx动作源模型（tripo3d-p2）\朝武芳乃.fbx"
```

## 八、未做

1. **小春的前臂/手空链没有修**——那是 `129`/`503` 的范畴（重绑或重投影），
   本工具只负责「以后这类件过不去」。
2. 全树 WARN 18 条没有逐条清算（末梢族空链 + 1 条 `JOINT_PALETTE`），
   它们是「记录」不是「要修」。
3. `AGENTS.md` 的死路表本该加一条「骨数>0 ≠ 权重在主骨上」，但该文件当前有兄弟会话
   的未提交改动（`125`/`127`/`129`/`503` 那批），本次不动它，避免把别人的活扫进我的提交。
   规则暂落在本文与两个脚本的 docstring。
