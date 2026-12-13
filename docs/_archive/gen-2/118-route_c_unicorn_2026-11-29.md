# 118 · 独角兽路线C实录：FBX 52k 底模 + GLB 高模烘焙 → 自家绑骨 → 动作重定向（2026-11-29）

> 一句话：独角兽路线C实录：FBX 底模 + GLB 高模烘焙 → 自家绑骨 → 重定向
> 服役：证据
> 来源：本机实跑
> 状态：11-29

**触发**：碧蓝外来件 GLB 1.49M tri 超预算 18×（`116` 舰队普查唯一红项），用户定路线C「FBX 52k 底模 + 高模烘贴图」并说「试试看」。全链跑通，**PASS_WITH_LIMITS**。

## 链路（脚本全在 `碧蓝航线-独角兽/.work/route_c/`）

```
FBX 52k 底模(rest_pose.py 清姿态出 uni_rest.obj 52,052 tri, rigfit WARN 可绑)
  → GLB 1.49M 高模 z+0.5 对齐足迹 → Selected-to-Active 烘 diffuse+normal 4096² (bake.py)
  → ARP smart 三连 (smart_render→joints→metarig) → 删face → rigify 501/73 deform
  → 删非流形面 → heat 23,013/27,264 → 吸附 4,251 (FAR 2,928) → ≤4 影响
  → 重定向 angry_01 (Tripo 41骨→DEF 22对全中, 85帧, worst 25.4mm)
  → 烘焙贴图回接(1材质/2张4K) → 清源action → GLB ACTIONS 导出 → manifest 固化
```

## 读数（对照 `117` 莲 / `113` Tripo 自带）

| 关卡 | 独角兽 v1 | 莲 v1 | Tripo 自带 |
|---|---|---|---|
| spine 单骨 45° | **44–64 mm** | 137–538 | Root 700 |
| 单骨全量最坏 | **≤57 mm** | — | — |
| 重定向 angry_01 | **25.4 mm** | 22.6–24.6 | — |
| texel 密度 median | 24,453 px/m（`139` 标杆） | 7,611 | — |
| 材质 / 贴图 | **1 / 2 张 4K** | 103 / 103 | — |
| walk 复合最坏 | 190 mm | — | — |

## 教训（本轮新增，按伤害排序）

1. **heat 全灭的真因是非流形面，不是零面积面**：77 连通块 + 228 非流形边 + 3,673 边界边时，
   `select_non_manifold → delete FACE` 后 heat 从 0/27,751 → 23,952/27,286 一次通。
   `601` 的零面处方只是子集；**3 骨测试架×本网格 二分定位**（简单骨架也失败=网格的锅）是 5 分钟内定界的关键动作。
2. **OBJ 导入导出轴向会自环转乱**：`wm.obj_export` 默认 Y-up、`wm.obj_import` 恢复 Z-up，
   但经手一次旋转后再导出/导入，身高轴会跑到别的轴上——四个会话四个朝向。
   smart_render **内部自带 `(90,0,90)+yaw180` 规范步**，喂原始导出 OBJ 即可，**任何 prep 旋转都是画蛇添足**；
   脸向判定用 `--yaw` 扫描 + 贴图色渲染目检（128px 单色渲染会把侧马尾误判成侧脸）。
3. **smart_joints 读数先验解剖合理性再信**：乱帧时踝骨 z=0.016 掉地板、左右踝坐标完全相同；
   归位后头 0.93/肩 0.73/膝 0.31/踝 0.09 才是可信读数（`103`「膝踝误差先目检再信」的量化版）。
4. **bone_axis 的 `outside` 是「骨不贴身」报告项不是姿态失败**：DEF-shoulder outside 5/5 max=484mm
   看着吓人，逐姿态拆开全是 ≤11mm——wasu 羽翼壳体离骨远属正常。**指标成对读之外还要拆段读**。
5. **GLB 换文件后所有下游读数都要重跑**（AGENTS 已有此条，本轮原样踩）：
   清源 action 重导出后 glb_gate 静默指向旧读数，manifest 段落整段消失 → BLOCKED。
   修法：`glb/glb_gate.py 新GLB --out 新json` + manifest 逐段指向新文件。
6. **`blender -b x.glb` 开不了 GLB**（"File format is not supported"）：anim_probe 吃的是**当前场景**，
   run.py 的 `in_blender(blend, ...)` 开的是 `.blend`——动作在 blend 里，GLB 是导出物。手工复核走 blend。

## 路线C判词

- **成立**：52k 底模在预算内（≤8万），1 材质 2 张 4K = 引擎友好形态；形变质量全家族最好
  （spine 44–64mm vs 莲 137–538）。1.49M 高模只当烘焙源用一次。
- **成本**：烘焙 + 对齐 + 重绑全链 ≈ 一个下午；高模几何（羽翼开壳）在底模上被 simplif ico 成 51239 tri，
  删了 813 非流形面（羽翼开卡边缘），观感无损（渲染目检）。
- **复用**：heat 非流形前置 → 应写进其余 Tripo 件绑骨链（`601` 处方补全）。

## 附：烘焙参数三版对照（2026-11-29 当日补，观感迭代）

| 版本 | ray/cage/margin | 观感 |
|---|---|---|
| v1 | 0.15 / 0.02 / 16 | 羽尾黑丝 + 头结糊 + 腿蓝斑（色渗） |
| v2 | 0.05 / 0.01 / 32 | **更糟**：黑斑扩大——黑斑真因是射线漏采（打不到高模留黑底），不是色渗 |
| v3 定稿 | **0.15 / 0.04 / 64** | 黑斑全消、发色饱和；羽尾仅余一根小黑丝 |

教训：**Selected-to-Active 的黑斑先查漏采（调大 cage_extrusion/margin）再疑色渗（调小 ray）**——
两个假设方向相反，先收紧必错。另：bake_check 用 FBX 导入材质临时看图不可靠（多 Principled 节点
渲染出彩虹噪声），观感终判只认 `run.py shots`（新建材质+干净节点树）。

## 复现

```powershell
# 碧蓝航线-独角兽\.work\route_c\: rest_pose → bake → smart 三连 → stageB_uni → finale_uni
# 读数: _rigcheck/reports/unicorn_{deform,anim,gate_v2}.json + unicompare/uni_baked_*.png
```
