# 资产卫生契约五项：`asset_contract.py` 与阈值标定（2026-12-07）

编号：1128 ｜ 状态：工具已入库，一项阈值待你签字 ｜ 关联：docs/1121（L0→L1→L2 分层）、docs/1124

## 一、为什么合成一个脚本

五项（变换/枢轴/零面积面/缺材质/微小孤岛）都是 `bpy` 数值、互不依赖、不需要渲染，
一个进程一遍 `bpy.data.objects` 就能全出，一个退出码。拆五个脚本只会让交付链多四把锁。

    blender -b x.blend -P _rigcheck/asset_contract.py -- [--json r.json] [--tiny-mode info|strict]

分级：前四项**默认 critical**（定义性判据，无「调出来的阈值」）；第五项默认 `info` 只读数，
`--tiny-mode strict` 才参与判红，hard line 由 `--tiny-area`（默认 1.0 mm²）/ `--tiny-diag`（默认 1.0 mm）给。

## 二、五项口径（含实测修正）

| 项 | 判据 | 实测（DeepSeek_Reset 40 件） |
| --- | --- | --- |
| transforms | `abs(scale-1)>1e-6` 或 `abs(rotation_euler)>1e-6` | 0 件命中（全 1.0），规则成立且不误报 |
| pivot | 原点不在自身 local bbox 三轴区间内 | **第一版 11 件红**，全是世界原点建模的挂件 |
| zero_area | `poly.area < 1e-10` | Body 16 面、Body MMD outline 16 面、QC_Star_L/R 各 10 面 |
| material | `material_index >= len(slots)` 或槽位 `.material is None` | 0 件命中 |
| islands | 连通分量面积/对角线低于 hard line | 18 件多岛；Body 最小岛 **0.0000 mm²**（零面积面形成的空岛） |

**枢轴口径必须收窄**：第一版按字面「原点在 bbox 内」判，DeepSeek 40 件里 11 件红
（`Acc_BB` 原点离 bbox 418.9mm、`CuffCross_L` 47.5mm 等）。原因是混流/Tripo 管线习惯
「原点留在世界 0、网格就地建模」，这些件要么父级到骨/网格、要么挂 `ARMATURE` 修改器，
引擎侧由父变换驱动，原点在世界 0 是常态而非缺陷。收窄为：

> 只检「无父级、且无 ARMATURE 修改器」的件（即会作为独立节点被引擎旋转的预制件）。
> 两件资产上该候选集都是 **0**——说明现有资产全是蒙皮件，这条规则对它们不产生噪声。

## 三、微小孤岛标定（四件读数是重点）

四件校服类资产（均为单 Body 网格，故只出 islands 一项）读数：

| 资产 | 岛数 | 最小岛面积 | 最小对角线 | <1mm² | <2mm² | <5mm² | <10mm² |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 丛雨 制服 v4 | 79 | 1.6109 mm² | 1.465 mm | 0 | 2 | 5 | 9 |
| 茉子 制服 | 62 | 14.7506 mm² | 5.188 mm | 0 | 0 | 0 | 0 |
| 芳乃 制服 | 91 | 0.4069 mm² | 0.872 mm | 1 | 2 | 2 | 3 |
| 小春 私服 | 1 | — | — | — | — | — | — |

最小岛质心：丛雨 `[4.8, 122.1, 852.5]`、芳乃 `[41.4, 70.0, 859.7]`（都在 850mm 头部高度，
是发丝/面部细节区），茉子 `[81.7, -63.9, 51.4]`。

**结论与建议硬线**：`area < 1.0 mm²` 或 `diag < 1.0 mm`。

- 丛雨最小岛 1.61mm² → 过（这条线不会误杀 1–2mm² 的真实小件）；
- 茉子最干净（Tripo 直接出，最小 14.75mm²），0 命中；
- 芳乃恰好命中 1 个 0.4069mm² / 0.87mm 的碎屑（91 岛里唯一）——正是该抓的形态；
- DeepSeek_Reset 严判下 2 件含碎屑，且与 zero_area 同源（16 个零面积面形成 0mm² 岛）。

## 四、落位与下一步

- 未接 `postbind_suite`：先跑「纯读数」模式，避免把第五项过早变硬；前四项已在脚本内 critical。
- 待办：① 四件读数你签字后，把 `--tiny-mode strict --tiny-area 1 --tiny-diag 1` 写进交付链；
  ② `transforms` 在绑骨件上恒为空（骨驱动不改物体变换），可挪到「静态件/贴片」分支单跑；
  ③ 零面积面目前只报数，是否需要自动 merge 由你定（它们与 NaN 法线直接相关）。

## 五、纯读数（候选集实测，签字前）

### 5.1 候选集不能照抄枢轴

四件校服的 Body 全部是 `parent=*=Rig/OBJECT` + `ARMATURE` 修改器。若把孤岛候选集设成
与枢轴同一套（`--tiny-scope unskinned`），五件资产上孤岛候选数都是 **0**——检查会永远空跑：

| 资产 | 件数 | 枢轴候选 | 孤岛候选(unskinned) | 孤岛候选(delivery) |
| --- | --- | --- | --- | --- |
| 丛雨制服 v4 | 1 | 0 | 0 | 1 |
| 茉子制服 | 1 | 0 | 0 | 1 |
| 芳乃制服 | 1 | 0 | 0 | 1 |
| 小春私服 | 1 | 0 | 0 | 1 |
| DeepSeek_Reset | 40 | 0 | 0 | 40 |

所以 `--tiny-scope` 分三档：`delivery`（默认，可见交付件，除 `WGT-`）、`unskinned`（枢轴那套）、`all`。

### 5.2 1.0 mm² / 1.0 mm 在候选集上的命中清单

| 资产 | 判 | 命中 |
| --- | --- | --- |
| 丛雨制服 v4 | OK | 无（最小岛 1.6109 mm² / diag 1.465） |
| 茉子制服 | OK | 无（最小 14.7506） |
| 小春私服 | OK | 无（单岛） |
| 芳乃制服 | FAIL 1 | `Fangnai_Sym_Body` 0.4069 mm² / diag 0.87 / 质心 `[41.4, 70.0, 859.7]` / 材质 `tripo_mat_aef29fd3` |
| DeepSeek_Reset | FAIL 3 | `Body` 0.0000 mm²（`Head_Skin - rebuilt mouth`，z866，零面积面同源）/ 0.5063 mm²（z633，y −56.3）/ 0.5201 mm²（z633，y +53.0，与前一条**左右对称**，同材质 `tripo_mat_2d0dc00d.001`）；`Body MMD outline` 重复同一组 3 条（几何复制） |

### 5.3 需要人判的两条

- 芳乃 0.407 mm²：头部高度、单侧、无对称件 → 判碎屑，红是正解。
- DeepSeek 那对 0.506 / 0.520 mm²：左右对称、同材质、腰部高度 → 可能是真实小件（扣/结头），也可能是成对碎屑。
  注意它们**卡在 0.5 线上方**：任何 ≥0.53 的线都会放过这一对——不要为了放它们把线往下调，
  那等于按读数凑阈值。建议按 1.0 判红、由人工看图后决定删岛还是记豁免（`--pivot-allow` 同款白名单思路）。

## 六、接线 postbind_suite 第五环（签名 1.0/1.0，scope=delivery）

位置：`partgap` 之后、出图之前，`--quick` 也跑。参数在 suite 侧固化，不吃脚本默认值：

    blender --python-exit-code 2 -b x.blend -P asset_contract.py -- \
        --tiny-mode strict --tiny-scope delivery --tiny-area 1 --tiny-diag 1 \
        --skip-transforms --rc-mode mask --json <out>/contract.json

**退出码按位**（`--rc-mode mask`）：1 变换｜2 枢轴｜4 零面积面｜8 缺材质｜16 孤岛 strict｜2 执行错误。
`partgap` 的 rc 单独一条线（0/1/2），两把锁不合并、各自留读数。实测：

| 资产 | partgap rc | contract rc | 读法 |
| --- | --- | --- | --- |
| 丛雨制服 v4 | 0 | 0 | 两把锁都过 |
| 芳乃制服 | 0 | **16** | 只有孤岛 strict 响（0.4069mm² 碎屑） |
| DeepSeek_Reset | 0 | **20** | 零面积面(4) + 孤岛(16) 同时响 |

**这一轮最贵的坑：Blender 脚本抛异常，进程退出码仍是 0。**
`SystemExit` 能传出去（实测 `SystemExit(16)` → rc 16），但未捕获异常不会——contract 曾因
「复制件行缺 `min_area_mm2` 键」在排序处 KeyError，suite 里照样显示 `[contract] OK`。
已给两环都加 `--python-exit-code 2`（异常=执行错误），并修掉排序处对复制件行的取键。
门禁最怕这种「崩了当绿」，比误报难查得多。

**几何复制件去重**（出图前统计用，不进判定）：
指纹 = 顶点数 + 面数 + 包围盒对角线 + 质心（镜像件质心不同，不误判）。
DeepSeek 的 `Body MMD outline - face and hands ≡ Body`，命中不再重复计数。

**`--tiny-allow` 接口**（只留口子，未预填）：`"件名:材质名:面积下限-上限"`，材质名可 `*`；
DeepSeek 那对 0.506/0.520 按签字判 FAIL，人工看完再决定删岛或加一行显式豁免。

**transforms 移出角色链**：suite 传 `--skip-transforms`（蒙皮件恒为空）；
静态件/贴片分支单独起进程跑完整五项（该分支尚未接，记作待办）。

## 七、哨兵落地 + 腰部那对碎片的物证（2026-12-07）

### 7.1 哨兵 `__CONTRACT_RC__`

`asset_contract` 在五项跑完、JSON 写盘之后，最后一行打印 `__CONTRACT_RC__=<mask>`；
`postbind_suite` 只在解析到这一行时才采信退出码，**没有这行但有输出 → 强制 rc=2（执行错误）**。
理由：`--python-exit-code` 只对未被吞掉、且没走正常退出路径的异常生效；
异常被 `try/except` 吞掉或脚本仍走到尾部时，进程照样退 0。哨兵是「跑到底」的正向证据。

### 7.2 物证：这对不是扣件，是单三角形残渣

对 `Body` 的两个命中岛做邻接/权重/UV 取证（产物 `waist/probe.json`，图 `waist/*.png`）：

| 项 | 碎片 A | 碎片 B |
| --- | --- | --- |
| 面积 / 对角线 | 0.5063 mm² / 1.62 mm | 0.5201 mm² / 1.83 mm |
| 面数 / 顶点数 | **1 面 / 3 顶点** | **1 面 / 3 顶点** |
| 质心（Blender，Y-forward / Z-up） | (33.5, −56.3, 633.0) mm | (33.5, +53.0, 633.0) mm |
| 到主体几何最近距离 | **15.73 mm（悬空）** | 15.73 mm（悬空） |
| UV bbox 宽度 | **0.0007**（退化成一点） | **0.0003** |
| 顶点组 | Hips / RightUpLeg / Spine / mmd_edge_preview | Hips / LeftUpLeg / Spine / mmd_edge_preview |
| 权重和 | 3.027（三骨各近 1.0） | 3.027 |

四条硬证据：单个三角形（不是扣件的封闭小件）、UV 退化成一点（生成管线残渣特征）、
悬在主体外 15.7mm（不是贴在腰线上的附件）、顶点组里带 `mmd_edge_preview`（边缘预览用辅助组）。
按边长折算约 0.7mm，与真实腰带钩扣 68–144.5mm 差两个数量级——**判碎屑，删岛，不加白名单**。

坐标系说明：上表为 Blender 本地坐标（Y-forward / Z-up）；导出 glTF 后是 Y-up，
y 轴会换算成引擎里的 −z，判读图时别把前后当成左右。

## 八、一次性修复：碎屑 + 零面积面第一刀（2026-12-07）

脚本 `_rigcheck/fix_tiny_islands.py`（显式修复，**不入 contract 门禁路径**）：

    blender -b x.blend -P fix_tiny_islands.py -- --out y.blend [--drop-empty] [--dry]

口径：① 面数==1 且面积<1mm² 的孤岛 → `bmesh.ops.delete(context="FACES")`；
② `f.calc_area() < 1e-10` 的零面积面 → 同样 FACES 删除（不动邻接非零面、不并点）；
③ 清 `not e.link_faces` 的游离边（EDGES）；**不调 Merge by Distance**、不动法线/材质/权重；另存，不改源件。

DeepSeek_Reset 实跑：

| 项 | 前 | 后 |
| --- | --- | --- |
| Body 面/顶点 | 26,788 / 14,913 | 26,770 / 14,898（−18 面 = 2 碎屑 + 16 零面积） |
| 单面碎屑岛 | 4（Body 2 + outline 复制 2） | 0 |
| 零面积面 | 52 | 0 |
| 游离边 | 402 | 0 |
| `contract_rc`（1.0/1.0） | **20** | **0** |

**踩到的护栏问题**：`QC_Star_L/R` 是 `dims = 0,0,0`、10 个面全部零面积的整件退化贴片
（材质 `QC star warm ivory`）。按“只删零面积面”会把整件清空，等于删件——所以脚本加了
`--drop-empty`：整件退化默认**保留并报出**，显式加这个开关才连对象删。本件用了这个开关。

**视觉回归**：修复前后同机位正视图 alpha 像素 49,417 与 49,417、差异 **0 px**——碎屑不可见，删了没有画面变化
（`deepseek_fix/front_src.png` vs `front_fixed.png`）。

### 8.1 给 `bind_flow.py` 线的三条哨兵规则

1. 异常必须走显式 `sys.exit(code)`；background 下未捕获异常默认仍退 0，`--python-exit-code` 还必须放在 `-P` 之前。
2. 每个阶段正常跑完打固定标记（如 `__BIND_STAGE__=weights`）；调用方只认标记，有输出无标记判执行错误。
3. `except` 只捕已知可恢复异常，未知异常一律上抛；宽泛 `except Exception: pass/continue` 就是静默绿。

## 九、v3 全链路 A/B：只翻了 contract 一环（2026-12-07）

同参数跑 12 环（非 --quick），源件 vs 修复件 v3：

| 环 | 源件 | v3 |
| --- | --- | --- |
| splitgate | FAIL | FAIL（同：UV 重叠 62,298 格，原模固有） |
| bindgate | OK | OK |
| partgap | OK | OK |
| **contract** | **FAIL（rc 20）** | **OK（rc 0）** |
| weights / audit / limits | OK | OK |
| response / playback | USAGE（无 clip） | USAGE |
| tpose_shot / shot_audit | OK | OK |
| priority | FAIL | FAIL（同：S0 骨架问题，原模固有） |

形变与权重专项：

- **无飞点**：两件「离世界原点 <1mm 的顶点数」逐件相同；「零权重顶点数」也逐件相同。
- **无权重漂移**：按坐标配对比较每顶点权重和，最大差 0.009（GoldButton_01 一处，来自重复坐标配错对，不是真漂移）。
- **极端姿势 0 像素差**：`mixamorig:LeftUpLeg` 抬 60°（并切 `pose_position=POSE`），正视图轮廓 alpha 像素 75,642 vs 75,642，**diff 0**；
  裙摆/腰部无撕裂、无拉向原点（`pose_fixed_leg60.png`）。
- **tpose 出图**：RGB 差异 0.05% 像素（305/630k，最大 62/255），集中在边缘 AA。

一个要记账的副作用：脚本清游离边时连带清掉了**游离顶点**——GoldButton 每件 514→482（−32）、Skirt_Vellum 3694→3686。
这些顶点没有任何面/边，带权重但从不参与形变与渲染，删掉无影响；组权重总量因此下降（如 `Body` 的 Head −9.0）
是这批游离顶点贡献的，不是蒙皮变化。

## 十、流水线定位：前置清洗，不进闸门

- **Gate 只读**：`asset_contract` 永不改几何，只报 rc；
- **Fix 显式**：`fix_tiny_islands.py` 只在「Tripo 出件之后、绑定之前」跑，产物 v_fixed 再去接 Rigify 与 postbind；
- 绑定后不修：哪怕不并点，也有极小概率扰动已经算好的权重/姿态（本轮实测是 0 差异，但不能把 0 当成永久保证）；
- 绑定前修的好处：几何干净后权重计算与导出更稳，contract 环能长期保持绿，不会退化成「每次跑都红、每次都要人手动修」。

## 十一、`--drop-loose-verts` 开关（默认关，流水线显式开）

底层 `fix_tiny_islands.py` 把游离边/游离顶点的清理收进一个开关，默认**不碰**：

| 口径 | 结果（DeepSeek_Reset） | contract_rc |
| --- | --- | --- |
| 默认（只删面） | 单面岛 4→0、零面积面 52→0；GoldButton 顶点仍 514 | **4**（QC_Star 两个整件退化件仍在） |
| `--drop-loose-verts` | 另清游离边 402、GoldButton 514→482 | 4 |
| `--drop-loose-verts --drop-empty` | 同上 + 删两个 0 尺寸 QC 贴片 | **0** |

默认关的理由：游离顶点虽带权重但不参与形变/渲染，删它只减体积、改导出遍历，不改画面；
底层工具保持最小改动，把「激进清理」的决定权交给调度器。前置清洗流水线按
`--drop-loose-verts --drop-empty` 两个开关显式开。

术语与实现已同步到飞书表「资产判据语义」的 `语义定义` 页 A10:D16（六条：游离顶点/游离边/单面碎屑岛/零面积面/整件退化件/按位退出码）。
