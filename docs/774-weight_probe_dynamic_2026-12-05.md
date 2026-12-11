# 权重怎么量：从「欧氏距离」换成「转一下，看谁跟着动」

> 一句话：`misbind_audit` 的判据（顶点到**主导骨**的**欧氏**距离）在 T-pose 上**结构性放行**——手一伸出去，双马尾、袖口、裙片欧氏上就落在手 5–10cm 内。换成「转一根控制骨 20°，看谁真的动」后：丛雨 `hand.L` 带动 2404 个顶点，其中主导骨是 `thigh.L` 的有 1039 个，purity 只有 **40.8%**；莲 100%。同一张表把三件病因分开：丛雨是就近刷权重、芳乃 `DEF-hand` 只有 **22.3mm**、莲是 T-pose 几何。
> 服役：证据
> 来源：本机实测（Blender 5.2.5 headless；`run.py weights` 四件读数落 `reports/weights/*.json`（`weights/` 料不进库，可重跑再生）；工具 `_rigcheck/weight_probe.py` + `test_weight_probe.py` 32 项）
> 状态：现役
> 2026-12-05

## 一、为什么旧判据必然放过

`misbind_audit` 的判据是：**顶点的主导骨**线段到顶点的**欧氏距离** > `tol`（默认 0.1m）记为可疑。
这条判据在**拆分绑定 + T-pose** 的资产上结构性失效：

- T-pose 的手臂是横着伸出去的，手正好停在身侧几何的**欧氏**近邻里；
- 双马尾垂到髋、宽袖口垂到腕、裙片撑到腿外侧——它们在空间上都「离手很近」；
- 于是自动权重（热扩散/就近）把它们刷给手指骨，而**距离判据认为完全合理**。

`geodesic_bind.py` 的文件头自己记过这件事：「这份资产 98.9% 的顶点『主导骨 == 空间最近骨』
……判据本身错」。可它只换掉了**分骨方法**，没换掉**体检判据**——`misbind_audit` 至今仍是
欧氏距离，于是「手接管了 880 个顶点」这件事在账上一直是绿的。

`docs/174` 也早就记过一次同型事故：双马尾 3,217 点被 `head/root/双肩/双腿` 6 根骨分食，
解药是拆件 + `hair_01/02` 骨链。本次不重复那一轮的结论，只把**度量**补齐。

## 二、新判据：差分位移 + 纯度

对某根**控制骨**转 `deg=20°`，逐顶点取形变后坐标差（`thr=2mm`）。动了的集合就是
「美术眼里跟着这根骨走的东西」——不查权重表，也不依赖任何空间假设。

三个读数：

| 字段 | 含义 |
|---|---|
| `moved` | 位移 > 2mm 的顶点数（这根骨**真正在拖**的量） |
| `pure` | moved 里「该链权重和 > 0.2」的数量（该动的） |
| `purity` | `pure / moved`，**主判据** |
| `dist_p90` | moved 顶点到该链最近骨段的距离 p90，仅作参考、**不进判定** |

判定：`NO_DRIVER`（找不到能驱出位移的控制骨）→ `NO_GEOM`（骨动了、几何几乎不动）
→ `LEAK`（purity < 下限）→ `PARTIAL`（< 合格线）→ `CLEAN`。
门限按链别分开：手/臂 `80 / 50`，腿 `55 / 30`。腿松一档**是有理由的**——这批资产 0 根
`skirt` 骨，裙片只能由大腿带，腿一动带起裙摆是必然，不是缺陷。

**驱动骨必须按候选表试**：`{chain}_fk.{side}` → `{chain}_{side}` → `DEF-{chain}.{side}`。
`DEF-*` 被 Copy Transforms 覆盖，直接转它得到 **0 位移**——第一版就踩了这个坑，把
「没驱动」误判成「没权重」。这条已写进 `test_weight_probe.py` 的源码守卫。

## 三、四件实测（`walk_cycle_v2` 所在 blend，`--chain hand,leg`）

| 件 | 手骨长 | hand.L moved / purity | hand.R | leg.L | leg.R |
|---|---|---|---|---|---|
| 丛雨（私服） | 198.7mm | 2404 / **40.8% LEAK** | 2088 / 43.3% LEAK | 45.3% PARTIAL | 33.9% PARTIAL |
| 芳乃（制服） | **22.3mm** | 1220 / **32.0% LEAK** | 596 / **15.4% LEAK** | 81.0% CLEAN | 28.9% LEAK |
| 芦花（私服） | 57.0mm | 1196 / 84.9% CLEAN | 1649 / 65.3% PARTIAL | 66.1% CLEAN | 39.4% PARTIAL |
| 莲（常服） | 70.4mm | 234 / **100%** CLEAN | 456 / 100% CLEAN | 67.5% CLEAN | 39.7% PARTIAL |

丛雨 `hand.L` 的 moved 集合主导骨构成：`DEF-thigh.L` 1039、`DEF-thigh.L.001` 433、
`DEF-spine` 399、`DEF-f_pinky.03.L` 191、`DEF-thumb.03.L` 163——**手指骨只占 22%**，
其余是裙、臀、腰。这就是「手看着抽象」的可测量版本：手不是在自己动，是拖着一片布在动。

三件的病因并不相同，这条表也把它们分开了：

- **丛雨**：骨长正常（199mm），脏在权重——就近刷给了指骨；
- **芳乃**：`DEF-hand.L` 只有 **22.3mm**（几乎没有掌骨），手区几何主要挂在别的骨上，
  转手是「扯」不是「握」，purity 15–32% 是本轮最低；
- **莲**：手干净（100%），但手骨只有 70mm、T-pose 起绑，几何本身接近连指手套——
  这是模型/绑定姿势问题，不该判到权重账上。

## 四、复现

```bash
export RIGCHECK_BLENDER=/home/user/opt/blender-5.2.5-linux-x64/blender
python3 _rigcheck/run.py weights \
  --blend "rigcheck-dist/千恋万花-丛雨/私服/绑定工作区（tripo-p2.0）/.work/animfix/congyu_walkik.blend" \
  --chain hand,leg --out _rigcheck/reports/weights/congyu.json
python3 _rigcheck/tests/test_weight_probe.py
```

读数落在 `_rigcheck/reports/weights/{congyu,fangnai,luhua,lian}.json`（`weights/` 料不进库，按上面命令可重跑再生），`tool_rev` 随判据固化。

## 五、局限（本轮先说清）

1. **只量最大网格**（`max(mesh_children)`）。这批资产的主 Body 是单网格，够用；多部件件不覆盖。
2. **单轴 20°、单骨**。它回答「谁跟着这根骨动」，不回答「整条链一起动时谁最该动」——
   要做全链得逐骨加和，属下一轮。
3. **腿的 purity 天然偏低**（缺 `skirt` 骨），所以腿只作对照；真正的裙骨方案见 `docs/174`
   与 `docs/1003` 的「按件-骨域四路绑定」口径。
4. `adjacent` 判定用 0.2 权重和；权重重叠很多时这个门槛偏松，`--pure-w` 可调但还没开 CLI。

## 六、下一步（按成本排）

1. **丛雨**：跑 `geodesic_bind.py --dry-run` 看换骨面，再决定「测地重分」还是「补 `hair`/`skirt` 链」；
2. **芳乃**：这件的 `DEF-hand` 骨长 22mm 是骨架问题，权重手术治不了，得先看 metarig 的手掌骨有没有被压缩；
3. 把 `weights` 挂进 `deliver` 的第 2 步（绑定体检）作为**并行判据**，与 `check_bind` 并列出账。
