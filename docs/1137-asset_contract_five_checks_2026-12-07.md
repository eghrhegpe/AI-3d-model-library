# 1137 · 资产卫生契约五项：`asset_contract.py` 与配套修复（2026-12-07）

> 一句话：把「变换 / 枢轴 / 零面积面 / 缺材质 / 微小孤岛」五项做成一个 `bpy` 进程、一个按位退出码的只读门禁——孤岛硬线按四件校服标定为 `1.0mm² / 1.0mm`（候选集 delivery），已接 `postbind_suite` 第五环；DeepSeek_Reset 由此读 20 → 修复件 0，全链 12 环只翻 contract 一环，抬腿 60° 轮廓 0 px 差。
> 服役：现役
> 来源：用户要求补 L0 契约层 + 四件校服签字标定 + DeepSeek_Reset 腰部碎片物证 + 全链路 A/B
> 状态：2026-12-07 建；阈值 1.0/1.0 已签字、不加白名单；修复脚本定位前置清洗、不入链；原号 1128 与他篇撞号，改 1137

## 结论速览

- 五项（变换 / 枢轴 / 零面积面 / 缺材质 / 微小孤岛）合成一个 `bpy` 进程、一个按位退出码。
  前四项是定义性判据，恒 critical；孤岛单列一位，按签字的硬线判。
- 签字口径：`area < 1.0 mm² 或 diag < 1.0 mm`，候选集 `delivery`（可见交付件，除 `WGT-`）。
- 已接 `postbind_suite` 第五环（`partgap` 之后、出图之前），`--quick` 也跑；
  调用侧只认哨兵 `__CONTRACT_RC__`，有输出无哨兵一律判执行错误。
- 实件读数：DeepSeek_Reset `rc=20` → 修复后 `0`；四件校服里芳乃 `16`，丛雨 / 茉子 / 小春 `0`。
- 修复只删面、不并点、不并距离；游离边/顶点的清理是显式开关，默认关。

## 一、五项判据与实测修正

| 项 | 判据 | 实测（DeepSeek_Reset 40 件） | 处理 |
| --- | --- | --- | --- |
| transforms | `abs(scale-1)>1e-6` 或 `abs(rotation_euler)>1e-6` | 0 件命中（全 1.0） | 恒 critical；角色链跳过，留给静态件分支 |
| pivot | 原点不在自身 local bbox 三轴区间内 | 第一版 11 件红，全是世界原点建模的挂件 | 收窄候选集后 0 件，见下 |
| zero_area | `poly.area < 1e-10` | Body 16 面、MMD outline 16 面、QC_Star_L/R 各 10 面 | 恒 critical，只删面不并点 |
| material | `material_index >= len(slots)` 或槽位 `.material is None` | 0 件命中 | 恒 critical |
| islands | 连通分量面积/对角线低于硬线 | 18 件多岛；Body 最小岛 **0.0000 mm²** | strict 下判红，单列一位 |

枢轴为什么必须收窄：第一版按字面判，DeepSeek 40 件里 11 件红（`Acc_BB` 原点离 bbox
418.9mm、`CuffCross_L` 47.5mm 等）。混流 / Tripo 管线习惯「原点留在世界 0、网格就地建模」，
这些件要么父级到骨或网格、要么挂 `ARMATURE` 修改器，引擎侧由父变换驱动，原点在世界 0 是常态。
所以只检「无父级、且无 ARMATURE 修改器」的件——也就是会作为独立节点被引擎旋转的预制件。
两件资产上这个候选集都是 0：现有资产全是蒙皮件，这条规则对它们不产生噪声。

## 二、孤岛阈值标定：四件读数

四件校服类资产都是单 Body 网格，只出 islands 一项：

| 资产 | 岛数 | 最小岛面积 | 最小对角线 | <1mm² | <2mm² | <5mm² | <10mm² |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 丛雨 制服 v4 | 79 | 1.6109 mm² | 1.465 mm | 0 | 2 | 5 | 9 |
| 茉子 制服 | 62 | 14.7506 mm² | 5.188 mm | 0 | 0 | 0 | 0 |
| 芳乃 制服 | 91 | 0.4069 mm² | 0.872 mm | 1 | 2 | 2 | 3 |
| 小春 私服 | 1 | — | — | — | — | — | — |

最小岛质心：丛雨 `[4.8, 122.1, 852.5]`、芳乃 `[41.4, 70.0, 859.7]`，都在 850mm 头部高度（发丝 / 面部细节区）；
茉子 `[81.7, -63.9, 51.4]`。

1.0 / 1.0 的命中清单：丛雨、茉子、小春 全过；芳乃命中 1 个 0.4069 mm² / 0.87 mm（头部高度、单侧、无对称件，
判碎屑）；DeepSeek_Reset 命中 3 个——0.0000 mm²（`Head_Skin - rebuilt mouth`，与零面积面同源）、
0.5063 / 0.5201 mm²（腰部两侧对称，同材质）。

硬线为什么不再往上调：这对 0.506 / 0.520 卡在 0.5 线上方，任何 ≥0.53 的线都会放过它们——
那是按读数凑阈值。签字结论是按 1.0 判红，人工看图后决定删岛或显式豁免，不预填白名单。

## 三、候选集：不能照抄枢轴

| 资产 | 件数 | 枢轴候选 | 孤岛候选(unskinned) | 孤岛候选(delivery) |
| --- | --- | --- | --- | --- |
| 丛雨制服 v4 | 1 | 0 | 0 | 1 |
| 茉子制服 | 1 | 0 | 0 | 1 |
| 芳乃制服 | 1 | 0 | 0 | 1 |
| 小春私服 | 1 | 0 | 0 | 1 |
| DeepSeek_Reset | 40 | 0 | 0 | 40 |

四件校服的 Body 全是 `parent=*Rig/OBJECT` + `ARMATURE` 修改器；若把孤岛候选集照抄枢轴
（`--tiny-scope unskinned`），五件资产上候选数都是 0，检查会永远空跑。
`--tiny-scope` 因此分三档：`delivery`（默认）、`unskinned`（枢轴那套）、`all`。

## 四、接线 `postbind_suite` 第五环

位置：`partgap` 之后、出图之前。参数在 suite 侧固化，不吃脚本默认值：

    blender --python-exit-code 2 -b x.blend -P asset_contract.py -- \
        --tiny-mode strict --tiny-scope delivery --tiny-area 1 --tiny-diag 1 \
        --skip-transforms --rc-mode mask --json <out>/contract.json

退出码按位：1 变换 ｜ 2 枢轴 ｜ 4 零面积面 ｜ 8 缺材质 ｜ 16 孤岛 strict ｜ 2 执行错误。
`partgap` 的 rc 走独立一条线（0 通过 / 1 件距失败 / 2 执行错误），两把锁不合并、各自留读数：

| 资产 | partgap rc | contract rc | 读法 |
| --- | --- | --- | --- |
| 丛雨制服 v4 | 0 | 0 | 两把锁都过 |
| 芳乃制服 | 0 | **16** | 只有孤岛 strict 响（0.4069 mm²） |
| DeepSeek_Reset | 0 | **20** | 零面积面(4) + 孤岛(16) 同时响 |

**门禁最怕「崩了当绿」。** Blender background 下 `SystemExit` 能传出去（`SystemExit(16)` → rc 16），
但未捕获异常仍退 0：contract 曾因「复制件行缺 `min_area_mm2` 键」KeyError，suite 里照样显示 `[contract] OK`。
两道补丁：① 两环都加 `--python-exit-code 2`；② 脚本跑完五项 + JSON 写盘后打印 `__CONTRACT_RC__=<mask>`，
suite 只认这一行，没有就强制 rc=2。

其余三件事：

- **几何复制件去重**：指纹 = 顶点数 + 面数 + 包围盒对角线 + 质心（镜像件质心不同，不会误判）。
  `Body MMD outline - face and hands ≡ Body`，命中不重复计数。
- **`--tiny-allow` 接口**（只留口子，未预填）：`"件名:材质名:面积下限-上限"`，材质可 `*`。
- **transforms 移出角色链**：suite 传 `--skip-transforms`；静态件 / 贴片分支单独起进程跑完整五项（待接）。

## 五、物证：腰部那对不是扣件

对两个命中岛做邻接 / 权重 / UV 取证（`waist/probe.json`、`waist/*.png`）：

| 项 | 碎片 A | 碎片 B |
| --- | --- | --- |
| 面积 / 对角线 | 0.5063 mm² / 1.62 mm | 0.5201 mm² / 1.83 mm |
| 面数 / 顶点数 | **1 面 / 3 顶点** | **1 面 / 3 顶点** |
| 质心（Blender，Y-forward / Z-up） | (33.5, −56.3, 633.0) mm | (33.5, +53.0, 633.0) mm |
| 到主体最近距离 | **15.73 mm（悬空）** | 15.73 mm（悬空） |
| UV bbox 宽度 | **0.0007**（退化成一点） | **0.0003** |
| 顶点组 | Hips / RightUpLeg / Spine / mmd_edge_preview | Hips / LeftUpLeg / Spine / mmd_edge_preview |
| 权重和 | 3.027（三骨各近 1.0） | 3.027 |

四条证据叠加：单个三角形（不是封闭小件）、UV 退化成一点（生成管线残渣特征）、悬在主体外 15.7mm
（不是贴腰线的附件）、顶点组里带 `mmd_edge_preview`（边缘预览辅助组）。按边长折算约 0.7mm，
与真实腰带钩扣 68–144.5mm 差两个数量级——判碎屑，删岛，不加白名单。

坐标系：上表是 Blender 本地坐标（Y-forward / Z-up）；导出 glTF 后为 Y-up，y 会换算成引擎里的 −z，
看图时别把前后当成左右。

## 六、修复工具 `fix_tiny_islands.py`

显式修复，**不入 contract 门禁路径**：

    blender -b x.blend -P fix_tiny_islands.py -- --out y.blend [--drop-loose-verts] [--drop-empty] [--dry]

口径：① 面数 == 1 且面积 < 1mm² 的孤岛，`bmesh.ops.delete(context="FACES")`；
② `calc_area() < 1e-10` 的零面积面，同样只删面（不动邻接非零面、不并点）；
③ 游离边 / 孤立顶点由 `--drop-loose-verts` 控制。**不调 Merge by Distance**、不动法线 / 材质 / 权重，另存不改源件。

DeepSeek_Reset 实跑（开全部开关）：

| 项 | 前 | 后 |
| --- | --- | --- |
| Body 面 / 顶点 | 26,788 / 14,913 | 26,770 / 14,898（−18 面 = 2 碎屑 + 16 零面积） |
| 单面碎屑岛 | 4（Body 2 + outline 复制 2） | 0 |
| 零面积面 | 52 | 0 |
| 游离边 | 402 | 0 |
| `contract_rc`（1.0/1.0） | **20** | **0** |

三档开关的实际差别：

| 口径 | 结果 | contract_rc |
| --- | --- | --- |
| 默认（只删面） | 单面岛 4→0、零面积面 52→0；GoldButton 顶点仍 514 | 4（两个 QC_Star 整件退化件保留并报出） |
| `--drop-loose-verts` | 另清游离边 402，GoldButton 514→482 | 4 |
| 再加 `--drop-empty` | 再删两个 dims=0 的 QC 贴片 | **0** |

**整件退化护栏**：`QC_Star_L/R` 是 `dims = 0,0,0`、10 个面全部零面积的贴片（材质 `QC star warm ivory`）。
按「只删零面积面」会把整件清空，等于删件——所以 `--drop-empty` 默认关：整件退化只报出，显式开才连对象删。

**视觉回归**：修复前后同机位正视图 alpha 像素 49,417 与 49,417、差异 0 px；极端姿势
（`mixamorig:LeftUpLeg` 抬 60°、切 `POSE`）轮廓 75,642 vs 75,642、差异 0 px。
碎屑本就在拓扑夹缝里，删了没有画面变化。

给 `bind/bind_flow.py` 线的三条哨兵规则：异常一律显式 `sys.exit(code)`（`--python-exit-code` 要放在 `-P` 之前）；
每个阶段跑完打固定标记，调用方只认标记；`except` 只捕已知可恢复异常，宽泛 `except Exception: pass/continue` 就是静默绿。

## 七、全链路 A/B：只翻了 contract 一环

同参数跑 12 环（非 `--quick`），源件 vs 修复件：

| 环 | 源件 | 修复件 |
| --- | --- | --- |
| splitgate | FAIL | FAIL（同：UV 重叠 62,298 格，原模固有） |
| bindgate / partgap / weights / audit / limits | OK | OK |
| **contract** | **FAIL（rc 20）** | **OK（rc 0）** |
| response / playback | USAGE（无 clip） | USAGE |
| tpose_shot / shot_audit | OK | OK |
| priority | FAIL | FAIL（同：S0 骨架问题，原模固有） |

形变与权重专项：

- **无飞点**：两件「离世界原点 <1mm 的顶点数」逐件相同，「零权重顶点数」也逐件相同。
- **无权重漂移**：按坐标配对比较每顶点权重和，最大差 0.009（GoldButton_01 一处，重复坐标配错对导致，不是真漂移）。
- **tpose 出图**：RGB 差异 0.05% 像素（305/630k，最大 62/255），集中在边缘 AA。

要记账的副作用：清游离边会连带清掉游离顶点——GoldButton 每件 514→482（−32）、Skirt_Vellum 3,694→3,686。
这些顶点没有面也没有边，带权重但从不参与形变与渲染；组权重总量下降（如 `Body` 的 Head −9.0）由它们贡献，
不是蒙皮变化。这也是把清理收进默认关闭开关的原因。

## 八、流水线定位：探测 → 清洗 → 交付

三步，互不越界：

1. **探测（只读）**：`asset_contract.py --tiny-mode info --rc-mode mask --json <out>/contract_probe.json`，只出数不判红。
2. **清洗（显式）**：探针 JSON 命中单面碎屑岛 / 零面积面 / 游离边时，显式调 `fix_tiny_islands.py --out <件>_fixed.blend`
   （游离顶点是否连带清由流水线策略决定，底层默认关）。
3. **交付**：`_fixed` 件接 Rigify 与 `postbind_suite`。门禁链里只留 `asset_contract`，不含任何修复调用。

- **Gate 只读**：`asset_contract` 永不改几何，只报 rc。
- **Fix 显式**：修复只在「Tripo 出件之后、绑定之前」跑，且必须由调度器点名，不靠 suite 顺手带。
- **绑定后不修**：本轮实测 0 差异，但一次 0 不等于永久保证——绑定后动几何仍有扰动权重 / 姿态的极小概率。
- **前置清洗的价值**：几何干净后权重计算与导出更稳，contract 环能长期保持绿；否则退化成「每次跑都红、每次都要人手动修」。

导出侧读数（同口径 `glb/glb_export.py --all`，全部蒙皮件一次导出）：

| 项 | 源件 | v3 修复件 | 差 |
| --- | --- | --- | --- |
| GLB 体积 | 55,801,016 B | 55,748,528 B | −52.5 KB（−0.094%） |
| 导出件数 | 40 | 38 | −2（两个 QC_Star 整件退化件，`--drop-empty` 删） |
| 导出耗时 | 12.4 s | 12.0 s | 噪声级 |

体积主体是 5 张贴图，几何缓冲里那点差就是游离顶点的死重（GoldButton 每件 514→482、Skirt_Vellum 3,694→3,686）。
结论：清死重的正收益**可测但很小**，它的价值不在体积，而在契约干净与后续蒙皮 / 导出的稳定。

## 九、术语、提交与待办

术语已同步到飞书表《资产判据语义》的 `语义定义` 页 `A10:D16`（六条：游离顶点 / 游离边 / 单面碎屑岛 /
零面积面 / 整件退化件 / 按位退出码），原表 `A1:D9` 未改。

提交：工具仓 `52af57a`（五项初版）、`371da40`（partgap 接入 suite）、`6aeb015`（候选集与材质归属）、
`dce48cb`（哨兵）、`474213e`（修复脚本）、`74865e9`（游离顶点开关）；主仓 `a5e3d9c`、`f9e52a9`、
`d91d0dd`、`e7aabbc`（本文各段记录）。

待办：

1. 静态件 / 贴片分支接完整五项（含 transforms），角色链只保留 partgap → contract → 出图。
2. 零面积面的自动修复路径继续保持独立（未开 `--fix-tiny` 进链），等出现第二例再定。
3. `bind/bind_flow.py` 那边按三条哨兵规则修吞异常，修完把 `__BIND_STAGE__` 标记接进它的调用侧。
