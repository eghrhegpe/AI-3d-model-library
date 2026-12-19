# 722 — 统一格式批「同件检测」分流：6 包 = 2 零重绑 + 4 重绑（2026-12-02）

> 一句话：六包 Tripo PBR 新件与各自指针 GLB 的几何同件检测与分流：`same`/`near` 两件零重绑、四件必须重绑（重绑预算 6→4）；verdict 口径与 `tools/weight/samecheck.py` 复现命令
> 服役：证据
> 来源：本机实跑
> 状态：12-02 建

## 一句话结论

12-02 入库的六包 Tripo PBR OBJ 与各自对照指针 GLB 做几何同件检测：**战舰独角兽逐点全命中（same）、
碧蓝幸福乐章3 搬权重零 miss（near）→ 两件走零重绑**；芳乃/茉子/芦花/丛雨四件只对上躯干
（命中 0.34~0.70）= 生成端重出批，**必须重绑**。重绑预算 6→4。

## 判据与复现

方法沿用莲 12-02 零重绑实测（`永不枯萎的世界与终焉之花-莲/说明.md` §零重绑）：
三角面数比 + 轴差四候选（0/Z90/Z180/Z-90）最近点双向命中（≤10mm），**只取面数最大件**。
工具收进 `_rigcheck/tools/weight/samecheck.py`（纯探针，读数落 `reports/legacy/samecheck_20261202/`）：

```powershell
blender -b --factory-startup --python _rigcheck\tools/weight/samecheck.py -- --obj <新件.obj> --glb <指针.glb> --out <读数.json> [--tag 名]
```

verdict 口径：`same`=面数比≥0.99 且双向命中均值≥0.95；`near`=命中≥0.90 且面数比≥0.8；
`partial`=命中≥0.40；`diff`=其余。

## 六包矩阵

| 资产（包） | 对照指针 | tri 比 | 轴差 | 命中 fwd/rev | 判定 | 路线 |
|---|---|---|---|---|---|---|
| 战舰独角兽（4Kpbr） | `unicorn_tripo_animated.glb` | **1.0000** | Z90 | 27957/27957 · 27957/27957 | **same** | 只换贴图（attach_mat） |
| 碧蓝独角兽（幸福乐章3 4Kpbr） | `unicorn_animated.glb` | 0.9844 | Z90 | 27750/27751 · 27264/27264 | **near** | 莲式搬权重（新件←旧 stageB），uncovered≈1 |
| 常陆茉子（校服4 8Kpbr） | `matsuri_tripo_animated.glb` | 0.9999 | Z90 | 17449/25817 · 18913/25817 | partial | 重绑 |
| 马庭芦花（v3 8Kpbr） | `luhua_sym_animated.glb` | 0.9917 | Z90 | 17262/27356 · 17168/27196 | partial | 重绑 |
| 朝武芳乃（2Kpbr，几何实为校服 v3） | `fangnai_sym_animated.glb` | 0.9735 | Z90 | 16676/26550 · 18358/25966 | partial | 重绑 |
| 丛雨（和服3 2Kpbr） | `congyu_sym_animated.glb` | 0.9769 | Z90 | 9664/26344 · 7932/25901 | diff | 重绑 |

对照实验（丛雨归属防错）：和服3 包对丛雨三指针 0.34 / 0.29（校服 `congyu_school_v4`）/ 0.35
（神刀服 `congyu_jindoufu_v4`）全 miss → 不是拿错对照件，是几何本身全新。

## 发现四条

1. **轴差全组恒为 Z90**：六包对指针全部只差绕 Z 的 +90°（新件 X/Y 跨度与旧件互换），与莲一致。
   Tripo「三角面 OBJ 导出 → 自家交付（-Z 朝向）」之间这个 90° 看起来是族常数——但候选族保留四个，
   别按「朝向别靠眼睛」的规矩省掉择优步。
2. **面数相等 ≠ 同件**：茉子校服4 tri 比 0.9999 而命中只有 0.70——同参数不同种子的重出批面数几乎一样。
   同件判据必须**面数比 AND 命中**，单看面数会把重批件误判成可换贴图。
3. **交付 GLB 里混有公共杂件（待查）**：首轮全件统计时五个指针 GLB 的 bbox 一字不差 `1.90×2.00×2.00`、
   顶点多出 ~42 个——疑似 deliver 导出链带进的小方块/WGT 残留。改「只取最大件」后读数干净，
   但**杂件源头该另轮查**（引擎侧多一个隐形 draw call）。
4. **碧蓝是「超集」不是「同拓扑」**：新件 27,751 点包含旧件全部 27,264 点（rev 100%），
   自身多 487 点 → 不能直接换贴图槽，要走莲的 KDTree 搬权重（uncovered≈1，比莲的 Δ7 还干净）。

## 边界

- samecheck 只判**几何同件**，不判 UV 兼容性：`same` 件真换贴图前，新旧两套 UV 的接图方式
  （逐点同 ≠ UV 同）另出读数。
- 零重绑两件出件后仍要 `glb_probe --poses` 重固化（读数随件版本，见 `docs/721` 复核段）；
  attach_mat 脚本的 `map_Bump` 与 `use_selection` 两处缺陷未修（见莲 `说明.md` §零重绑），修完再出件。

## 跟进实验（12-02 晚）：零重绑两条链实测

工具收敛进 `_rigcheck/`：`redo_weld → xfer_weights → attach_mat → glb_probe --poses`。
attach_mat 修掉两份私有副本的 `map_Bump`/选择集缺陷并加 `--exclude-bone`；
xfer/attach 的旧件选择升级为「**优先挂有效 armature 修改器**的最大件」（碧蓝实测
残留件比正件多 1 点且 modifier.object=None，裸 max 会搬错件）。

- **战舰 = 成立**：Z90 命中 27957/27957、uncovered=0；探针 vs 台账 `DEF-spine X+45 max 93.81mm
  逐位同、failed 276=276、438 姿态全同`，仅 gt_edge 4 条差 ±1（焊接链噪声级，莲「逐位相同」同族）。
  GLB 结构 1 mesh/1 材质/3 图/75 nodes/1 skin。**零重绑转正。**
- **碧蓝 = 不成立（几何过关、形变劣化）**：新件对旧 `Body` Z90 命中 27750/27751、uncovered=1，
  但 DEF-spine **Z 扭恶化 48.77→91.69mm（+88%）**、X 轴完全等价（59.17≈59.16）；
  指针今日重导基线复验逐位同（基线未腐）。388 个 >1mm 增量顶点集中在**腰—裙带 z0.4–0.6 与肩颈带
  z0.8**——正是脊柱扭转剪切区，生成端版本差异直接参与形变。**旧 blend Body 与指针 GLB 权重同源**
  （blend 直导探针 = 指针读数逐位同），劣化纯来自新网格搬权重。处置：碧蓝维持重绑路线，
  或贴图侧「旧网格 + 新贴图烘回旧 UV」另轮评估。
- **机制发现：`neutral_bone` 是导出器自动生成的兜底关节**（io_scene_gltf2
  primitive_extract.__get_bone_data：零权顶点挂进合成骨）。uncovered≥1 即触发，skin joints
  73→74。搬权重件出 GLB 前要么把 uncovered 吸附到最近有权点，要么接受多一根不动的兜底骨——
  但**别把它当模型缺陷去改骨集**（探针多跑 6 姿态就是这么来的）。

复现：`blender -b --factory-startup --python _rigcheck/xfer_weights.py -- --blend <旧.blend> --obj <焊后.obj> --glb <出.glb> --save <出.blend>`
→ `workflows/binding/attach_mat.py`（--mtl 指包目录）→ `glb/glb_probe.py --poses`。读数在 `reports/legacy/samecheck_20261202/`。

## 下一步入口

- 战舰：attach_mat 链已通——出正式交付件（带 `--anim`）→ `deliver` 重固化 → ADR 拍板换指针。
- 碧蓝：重绑排产；或先评估「旧网格烘回新贴图」成本。
- 芳乃/茉子/芦花/丛雨四件：按 `docs/116` 权威源链走 S4 重绑（剥生成端绑定 → Rigify 重绑 → 动画重定向）。
