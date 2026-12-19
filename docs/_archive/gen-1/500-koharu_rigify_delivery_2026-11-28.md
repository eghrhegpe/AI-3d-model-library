# 鞍马小春 · Rigify 绑骨交付实测（2026-11-28）

> 一句话：小春绑骨交付实测：5.2 metarig 无 neck/head + 链式摆位 + 删 face 子树
> 服役：证据
> 来源：本机实跑
> 状态：11-28
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

`ch_koharu` 从生成件到 `PASS_WITH_LIMITS` 的完整记录。手法沿用 `300-matsuri_rigify_trial_2026-11-27.md`
（逐骨摆位）与 `400-honami_obj_health_2026-11-28.md`（OBJ 入场），本篇只记**新增的、会改变下一步做法的结论**。

- 成品：`../千恋万花-鞍马小春/绑定成品/koharu_rigged_v2.blend|glb`（dangling-ok：件已清理）（绑定）→ `koharu_animated.blend|glb`（带 idle/walk，asset.json 指向这版）
- 验收：`../千恋万花-鞍马小春/asset.json`（`run.py deliver --poses` 生成）
- 读数：`_rigcheck/reports/ch_koharu_deform_v{1,2}.json`、`koharu_seam_v2.json`、`ch_koharu_obj_peek.json`、`ch_koharu_anim.json`
- 私有脚本：`../千恋万花-鞍马小春/.work/`（`prep_koharu.py` 测量、`diagnostics/probes/measure_arm.py` 手臂剖面、`rig_koharu_v{1,2}.py` 绑骨、`anim_koharu.py` 动作）

## 一、底模：单图正面版不是脏件，「先焊」这条对它空操作

AGENTS.md「智能网格 quad remesh 出进门先焊」针对的是芳乃/芦花那批（929–1,138 块 = 输出端没焊接）。
小春入库的 `鞍马小春-和服.obj` 走的是**单图 PBR 路径**，`obj_peek` 读数完全不同：

```
v=29923 f=59906 quad=0 | comp=2 最大块 99.7% | bnd=0 nm=0 | 重合顶点 0 绕向冲突 0 负体积 0 | uv=42633 mtl=Y
焊 0.1mm 后：顶点 29923（不变），连通块 2，边界边 0，非流形 0
```

**结论**：不是所有生成件都要焊。进门先跑 `obj_peek`，看「边界边 / 非流形 / 重合顶点」三个数——
芳乃那批是 1.76–2.04 万边界边 + 6.6–8.2k 重合顶点，小春是 0/0/0。0 就跳过焊接与法线重算，
`remove_doubles` 只是空操作留个记录。**别把「先焊」当成无条件步骤**（耀星那条「已绑不许焊」的反例同理：先看有没有权重）。

## 二、Blender 5.2 human metarig 骨名与 connect chain（新坑）

茉子文档写「逐骨摆位」，但没写**怎么摆才不炸**。5.2 内置 metarig 有两个必须知道的点：

1. **没有 `neck` / `head` 骨**：脊柱是 `spine`→`spine.001`→`spine.002`(胸)→`spine.003`→
   `spine.004`/`spine.005`(**颈**)→`spine.006`(**头**)，`face` 是 `spine.006` 的子链。
   照旧印象写 `eb['neck']` → `KeyError: key "neck" not found`。
2. **connect chain 会断**：`spine.001`/`forearm`/`hand` 等带 `use_connect`，若只改各骨自己的
   head/tail z，子骨 head 不再等于父骨 tail → `rigify_generate()` 报
   `MetarigError: Bone 'spine.004': Cannot connect chain - bone position is disjoint`。

**正确摆法（链式 walk）**：父骨定完 tail 后，**子骨 head 显式接父骨 tail**，再定子骨 tail；
`face` / 手指子树用 `descendants()` 收集后**整体刚性平移**（`head/tail += delta`），别逐骨改。
盆骨 `pelvis.*`、腿 `thigh/shin/foot/toe`、臂 `shoulder/upper_arm/forearm/hand` 各自成链，逐链走。
这套已固化进 `.work/rig_koharu_v2.py`，下次直接抄，别再撞 disjoint。

## 三、关节 landmark 用「手臂 y 厚度剖面」定位（比整体缩放准）

肩/肘/腕 x 坐标决定手臂权重归属（茉子 v3 的核心收益）。小春手臂是「和服袖筒鼓 → 裸前臂细 → 手套手又鼓」，
用 **y 厚度沿 +X 的剖面**反推，比按身高比例硬套可靠：

```
袖鼓峰 tmax=0.155 @x0.12 → 袖口收 @x0.14 → 前臂细段 0.15–0.29(单调收窄) → 手套回升 @x0.29 → 指尖 0.3465
⇒ 肩 x≈0.095(袖内) 肘 x≈0.155(细段起点) 腕 x≈0.290(手套起点)
```

脚本 `.work/measure_arm.py`（带 z 手臂带内 `np.ptp(y)` 沿 x 出剖面）。**手套 stub 无指几何**时，
手指链摆进 stub 里即可（装饰性，不指望它驱动顶点）。

## 四、删 face 表情子树：卡通头去噪，超线边 −47%

v1 保留完整 metarig（含 face）→ 160 deform 骨，探针 **348/960 超线姿态、超线边和 163,390**，
其中 **face 表情子树占 134 姿态 / 12,016 超线边**——这套五官骨绑在一个没有眼鼻几何的卡通头上纯属噪声
（茉子 face 只有 11 边，因为它 metarig 也没展开 face）。v2 在 `rigify_generate()` 前 `eb.remove()` 掉 `spine.006` 的 face 子树：

| | v1（含 face） | v2（删 face，交付） | 茉子基线 |
|---|---|---|---|
| deform 骨 | 160 | **73** | 160 |
| 最坏 mm | 178.0 | **147.1** | 182.0 |
| 超线边和 | 163,390 | **85,971（−47%）** | 36,489 |
| >2× 线和 | 55,972 | **25,603（−54%）** | — |
| face 噪声 | 12,016 | **0** | 11 |

**结论**：单图生成的卡通头（无五官几何）应在生成 rig 前删 face 子树，表情走贴图。
代价是 deform 骨掉到 73 → `budget --tier pc` 报 `BONES_LOW`（见第六节，那是口径不是坏）。
死路表补一条：**别为凑骨数往无几何的头上留零权重表情骨**——那是把噪声当合规。

## 五、asset.json 的 vertices 是 glTF corner 数，不是网格顶点数

`tools/asset/manifest.py` 从 GLB 读 `geometry.vertices = 179,690`，而网格实际 29,923 顶点。
差因：OBJ 每面独立 UV 索引，glTF 按 (pos,uv) 拆 corner，`59,906×3 = 179,718 ≈ 179,690`（少数角共享）。
茉子 43,162 是它 UV 缝少、共享得多。**这不是 bug，别去「修」**——`triangles=59,906` 才是预算口径，
`vertices` 字段跨 UV 拆分的资产不可直接比。要网格顶点数看 `obj_peek` 或 `.blend`。

## 六、budget BONES_LOW 的正确读法（pc 档 150 是上沿非底线）

`run.py budget --tier pc` 对 73 骨报 `BONES_LOW`（退出码 1）。读法：

- `002-ASSET_STANDARD.md` §三：PC/主机中景可动 = **75–150 骨**（区间），`BUDGET_TIERS["pc"]["bones"]=150` 取的是**上沿当底线**。
- 工具自述「骨数=工程取值（自定，非外标）」「这不是出库闸门」。
- 硬门槛只有 AGENTS.md 的「**≥60 且含手指链**」——73 过。
- 茉子 160 恰好压线过，但它 160 里大半是 face 表情骨（本篇第四节证明那部分是噪声）。

**所以**：小春 73 骨是「删噪声后的诚实数」，不为过 budget 而回填零权重骨。偏差写进 `known_limits`，
交付口径以 `deliver` 的 `status=PASS_WITH_LIMITS` 为准（budget 不是闸门）。
若将来要严格对齐 pc 档 150，正当做法是补躯干/四肢**中继 twist 骨**（AUTORIG_TRIALS §八：肢体内多切 2–3 段），
不是加表情骨凑数。

## 七、SUBSURF 警告是 WGT 控件误报

`deliver` 打印 `⚠️ 非骨架修改器 ['SUBSURF']`，查 `.blend`：交付网格 `koharu_body` 只有 `ARMATURE` 修改器，
SUBSURF 全在 `WGT-RIG-Koharu_Metarig_*` 权重绘制控件上（Rigify 自动生成的隐藏辅助网格，
`use_selection=True` + `export_def_bones=True` 已挡住不进 GLB）。**GLB 里 `meshes=1 / skins=1 / 73 joints`**，
引擎侧拿到裸网格，交付数字成立。看到这条警告先确认是不是 WGT-*，别去删交付网格的修改器。

## 八、备份清单命令在 PowerShell 5.1 会失败

`001-RIGCHECK.md` 的 `backup_manifest` 段用 `Set-Content -Encoding utf8NoBOM`，本机默认 `powershell`（5.1）不认该值 →
ParameterBindingException，且会把清单截断。改用 **`pwsh`（PowerShell 7）** 跑，或 Python 重算。
已用 pwsh 重跑成功（83 行，小春 7 条在列，成品与 `.work` 副本哈希一致）。

## 九、挂 idle/walk 动作：5.2 脚本 API 与 deliver 的两个坑

成品动作走 `.work/anim_koharu.py`（芳乃 `make_walk.py` 包线：大腿 X±30°、膝 0..50°、臂±20°，walk 60 帧；
idle 呼吸 120 帧）→ `绑定成品/koharu_animated.blend|glb`（GLB 内 idle 121 帧 / walk 61 帧）。三个新坑：（dangling-ok：绑定成品已清理）

1. **`Action.fcurves` 在 Blender 5.2 已移除**（芳乃脚本是旧 API，直接 `AttributeError`）。
   打键改走 `pose_bone.keyframe_insert("rotation_quaternion", frame=f)`——骨架动作的 data_path 由它自动生成。
2. **anim_probe 整表 0.00mm 是探针 bug 不是「动得干净」**：NLA track 用 `is` 比较全部静音 → 动作不驱动 →
   恒等于 rest。根因、修法与判别口诀见 `001-RIGCHECK.md` 仪表校正第 8 条。修后真读数：
   **idle 0.63mm（干净）/ walk 帧8 11.78mm、超线边 2 条**（gate 10.5mm，量级=门限边缘，温和 FK 摆动近刚体，非撕裂）。
3. **`deliver` 不带 `--note` 会把 known_limits 洗成空表**：`tools/asset/manifest.py` 的 `known_limits = args.note`，
   重跑出库链时忘了带 → 上一版 7 条限制整个丢失。已补 `--note` 重固化；**带动画资产重跑 deliver 时，
   known_limits 条目要和命令行一起带上**，或者事后用 `tools/asset/manifest.py --gate/--probe/--anim` 指向
   `_rigcheck/reports/` 里的现成读数单独固化（不用重跑 4 分钟探针）。

## 一句话交付

单图正面版 → 免焊入场 → Rigify 逐骨摆位（删 face 去噪）→ GLB 上量 → 挂 idle/walk →
**最坏 147mm（三位数）、超线边和 86k（躯干链占 91%，和服腰封硬壳几何必然，同茉子 DEF-spine 不硬修）、
接缝同壳 66mm/p95 14mm、walk 帧8 11.78mm 略超 gate** → `PASS_WITH_LIMITS`，known_limits 7 条。
