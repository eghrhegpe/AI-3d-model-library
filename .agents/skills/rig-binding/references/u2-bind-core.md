> 绑定口径的唯一维护处在 `rig-binding`（`docs/793` 自生成侧迁入）。

# U2 · 绑骨 / 绑权 / 形变闸门

## 入口（先过预检）

**前置**：已完成 [g2-texture-first](../../3d-asset-pipeline/references/g2-texture-first.md)（**G2 贴图** / G2 网页贴图），或 G2 贴图阶段（`G2 网页贴图`/`G2 本地修补`）明确记录为零 UV 重贴特例；
白模直接开绑属于跳级。已绑权重的资产 UV 保持冻结。

**U2 入口前置**（R41-F2）：生成侧 **G1 白模出口体检**的基准件要过 `g1gate`，把 `--json` 报告登记进 asset.json，
入口才有机器证据「白模体检已过」；`status` 报 `G1GATE_NOT_FROZEN` = 还没固化（存量件普遍缺，属历史）。

```powershell
python _rigcheck\run.py g1gate <基准件> --json reports\g1gate\<件名>.json
python _rigcheck\manifest.py --asset X --out ...\asset.json --g1gate reports\g1gate\<件名>.json
# ↑ 单传 = 外科式只写 checks.g1gate，不动 files/bind/known_limits；deliver 可 --g1gate 随交付透传
```

网页版绑骨/动画曲线走 [tripo-rig-animation](route-tripo.md)（外线（Tripo））；
本项目交付骨架仍按本卡本地路线，详见该卡的格式冲突表与分工口径。

```
python _rigcheck\run.py rigfit x.obj|x.glb     # BLOCKED 就别开绑
python _rigcheck\run.py budget . --tier pc      # 面数/骨预算门禁
```

预算：面数与骨数按 `rigcheck_util.BUDGET_TIERS` 四档（pc / mobile / vrchat-pc / quest，含手指链；数值只在常量里改）。过门禁才开绑。

## 默认口径：动漫派生角色按 DeepSeek 娘基线（2026-12-09 定）

动漫/立绘派生的角色（茉子线、莲线这一类）**默认按下面这套做**；Rigify/ARP 属例外路线，仅在人形标准资产或要迁进引擎主管线时启用。本类资产的首选是可复用动画映射 + 近似刚体装饰件。

| 维度 | 默认口径 | 数值 / 证据 |
|---|---|---|
| 骨架 | **Mixamo（`mixamorig:` 命名）** | DeepSeek 娘 67 根骨全 deform，54 根分到权重、13 根零权重（`docs/1111`） |
| 头发 | **近似刚体**：Head 主导 + 后段少量躯干，肢端骨零权重 | Hair 4,600 顶点：Head 58% / Spine2 29% / Spine1 12% |
| 裙摆 | **近似刚体**：Hips 主导，腿骨只拿一点 | Skirt_Vellum 3,694 顶点：Hips 96% / 双 UpLeg 合计 2% |
| 需要摆动时 | 先刚体、再**侧向混合**，α 从 0.5 起 | `frac = clamp((hip_z − 0.02 − v.z)/0.45, 0, 1) * α`；抬腿 60° 越界 2424 → α0.5 2186 / α0.7 2104 / α0.9 2056 |
| 权重盘点 | `weight_inventory.py` 的**世界空间口径** | 不认 rigify 骨名（`mixamorig` 下 rigify 肢端名单直接失效），所以只能按坐标/有权率/影响骨数判 |
| 装配接缝（非 UV 接缝） | `seam_slip.py` 当第五项检测 | 静息下 ≤6mm 且主导骨不同的点对视为接缝，摆骨后量位移差；DeepSeek 娘基线：同壳 0 / 跨件 75.78mm |
| 验收姿态 | `yaw60 / arm90 / leglift60 / stance / combo` | 五姿态批测后读数进 `accept.json` |

**这套口径自带两个已知缺陷，绑前先认领**：

1. **影响骨数 >4 会被 GLTF 截断**（DeepSeek 娘 Body 有 714 顶点超 4）——绑完先 `weight_hist_probe` 看直方图，超 4 的顶点要压到 ≤4 或记 `known_limits`；
2. **arm90 时头发穿手臂**（Body 内顶点 rest 374 → arm90 639 → combo 990）——这是「头发近似刚体」的代价，处置三选一：接受静帧 / arm-side 遮蔽 / 上 springbone；不先声明就会在验收时被当成新 bug。

**例外路线登记**（避免下次被当候选）：Tripo Rig 绑骨只作预览与动画曲线源（见 [route-tripo](route-tripo.md)）；Rigify 元人形套动漫件属例外；裙摆摆动走「先刚体基线 → 混权不够再谈 springbone」。

## 两条摆位路线（docs/003 S2）

| 路线 | 适用 | 三步 |
|---|---|---|
| **自动摆位（首选）** | 站立 A/T-pose | `smart_render.py`（三视图，产物 `<outdir>\{front,side,top}.jpg`——**JPG 不是 PNG**，给 `smart_joints` 推理用，不是给用户看的图）→ `smart_joints.py`（exe 推理）→ `smart_metarig.py --joints`（摆位） |
| 骨架反解（免 exe，仅 4/12 件） | 已有 Tripo 整件骨架 FBX/GLB | `joints_from_skeleton.py --obj --fbx --out` 直接出 joints.json 顶掉 `smart_joints`，再走 `smart_metarig.py`；42 骨 GLB 系谱先 `--yawprobe` 再显式 `--yaw/--swap`（自动搜索实测会打穿 FBX 件，docs/2026-12-08-joints_from_skeleton §四）；只到 stageA，A/B 读数见 docs/2026-12-08-joints_from_skeleton |
| 手写摆位（回退） | 坐姿/多脚/非常规角色 | `stageA_place.py` 手写字典——**这是资产工作目录里的一次性脚本，不在 `_rigcheck/`**，照抄路径会找不到（docs/1022）；新件按 `smart_metarig.py` 的惯例写 |

实测：DEF-spine 最坏 134mm 优于手写 220mm；手指推理 `--fingers` 默认不启用。
5.2 无 neck/head 骨、connect chain 链式走、删 face 子树、heat 全零查零面积面——
全是实测坑，详见 `docs/103`。长裙长袖加二级骨链（`rig_fixup.py` 四件套）。

**开绑前先判「件-骨域」与「壳独立不独立」（why 层 → [tutorial-binding-routes](../../3d-asset-pipeline/references/tutorial-binding-routes.md)）**：
件边界对齐单骨域（硬质附件/解剖拆件）→ 件→骨 1.0；跨关节长壳（裙摆/大袖/长发）→ 先拆壳，
独立壳建 2 级骨链 + 分层 smoothstep（`docs/173-175`），焊合壳只能 band 内平滑（`docs/176`，
判据从「位移=0」换成「边长拉伸倍数 >2× 红线」）。不判就整件 heat = 被最近骨分食，必撕。

### 长壳手术（`long_shell_chain.py`）：三步走

```powershell
# ① 先列候选，不手术——默认 z 窗口常切不到高位长壳（头发 z≈0.98 > zmax 0.85）
blender -b --factory-startup -P _rigcheck\long_shell_chain.py -- \
  --blend stageB.blend --out _tmp.blend --list-candidates
# ② 按全表挑出真长壳的 z 带，再精确圈定（长发 z 0.61~0.98 → --zmin 0.55 --zmax 0.99）
#    挂点按语义给：长发挂头骨 DEF-spine.006（挂 DEF-spine = 头发跟躯干转）
blender -b --factory-startup -P _rigcheck\long_shell_chain.py -- \
  --blend stageB.blend --out stageC.blend \
  --zmin 0.55 --zmax 0.99 --anchor DEF-spine.006 --report chain.json
```

**别靠自动启发式挑裙摆**：该工具的「被 ≥2 根 hostile 骨分食」判据对腿（4,843v）和
躯干（6,433v）同样命中——它们**本来就该**被 spine/breast 主导，对它们做链骨手术
= 把腿拆成链条，比不做更糟。z 窗口的作用正是排除这类壳，**要人判**。

**链骨必须是 `DEF-` 前缀**：`rig_fixup.py:42` 的补权与空骨清理按 `DEF-` 前缀筛骨，
无前缀的链骨会被漏掉（工具已默认 `DEF-shell`，`--prefix` 可改）。

### 骨架原理：同一角色换装 ≠ 可复用骨架（2026-12-02 茉子忍者服 v4 实测）

新服装**不能**套主线骨架。本例两脚分布轴差 90°（忍者沿 Y、骨架沿 X）、
躯干中线偏 7cm，双足对齐残差仅 0.5mm 但躯干/头顶映射后差 190–250mm → **无刚性变换可解**。
正解是重摆 metarig 重生成骨架，别去试相似变换（ICP/Kabsch 对两套不同衣服无效——顶点无点对应）。

### 验收两条要放在 GLB 侧做

`.blend` 里转 `DEF-*` 会被 FK 约束当场覆盖 → 骨跟随表在 `.blend` 侧读数恒为 0
（`docs/102`/`175`/`176` 同族）。读数一律走导出的 GLB。

**`pose_bone.matrix` 已含全局位姿**（rest 时 == `bone.matrix_local`），再乘一次
`matrix_local` 会让 rest/posed 两侧口径不一致 → **假残差上千毫米**（实测 1003mm，
修正后 0.00016mm）。正确写法：`arm.matrix_world @ pb.matrix`。

## 判据与归因（docs/103 / 017）

- 形变双口径：**最坏 mm + 超线边数**；只看一个会误判。
- 超线先归因：绑定问题还是动作问题？三探针 + 折算标签（docs/103）。
  idle 全安全 / afraid-angry 才崩 = 动作问题，别去改权重。
- 术语混淆查 `docs/017`：交付指针 vs 阶段指针、峰值 vs 撕边最多、五种新鲜度。

## 常见坑速查

| 症状 | 处置 | 详读 |
|---|---|---|
| heat 全零 | 查零面积面 | docs/601 |
| 二级链骨在 GLB 里断成根关节 | `rig_fixup.py` 四件套 | docs/601 |
| 部分顶点拿不到权重 | 最近骨补权（已内联资产 .work/） | docs/201 |
| GLB 看着没事但 .blend 判 BLOCKED | 信 .blend，GLB 会骗人 | docs/201 |
| .L 左右标注非「canonical」 | 只保证链内自洽、不跨中线；全库 7/8 件同例 | 芳乃 known_limits |
| 长壳手术 0 候选 | z 窗口切掉了高位长壳 → `--list-candidates` 看全表 | 本卡 §长壳手术 |
| 链骨在 GLB 里没权重 | 骨名缺 `DEF-` 前缀 → `rig_fixup.py:42` 漏掉 | 本卡 §长壳手术 |
| 头发转头时跟躯干转 / 抬肩被带走 | 链骨挂点写死 `DEF-spine` → `--anchor DEF-spine.006` | 本卡 §长壳手术 |
| 换装后怎么对都歪 | 刚性变换无解 → 重摆 metarig（顶点无点对应，ICP 必塌） | 本卡 §骨架原理 |

## 停止条件

- rigfit 通过 + 形变双口径过闸 + 观感用 `run.py shots --glb x.glb` 出固定图复核（产物 `<outdir>\<glb文件名>_grid.png` 三联拼图；不带 `--outdir` 默认落 `_rigcheck\reports\shots_<glb文件名>\`，复核图建议显式 `--outdir <资产>\.work\shots`）→ 进 U3/U4（动作）。
- 绑不动（Rigify/ARP 都试过）→ 看 `docs/100` / `docs/200` 死路记录，别死磕。
- **边际收益趋平就停**（`187`）：权重平滑 smooth 32→64 只从超线姿态 168→167、最坏 62→58mm，
  64 次还新增 `EMPTY_CHAIN` 警告——停在 32 做复核，不无脑加迭代次数。
  改善形变 ≠ 骨架已进肢体（`187` 腿骨仍报 outside），平滑不等于摆位修复。

## 裙子/长壳二级摆动（教程对标 2026-12-09）

> 证据在 [docs/1101](../../../../docs/_archive/2026-12-09-uv_skeleton_script_and_weight_zone.md)；本节是操作侧一行指针，数值与判据以该合卷与 `u2-weights` 为准。

- B 站「小裙裙绑骨」教程（8 向 × 45° 扇形骨 + 自动权重 + Damped Track）与 `docs/175` 已验的 8×2 扇区插值方案**同骨架不同实现**：教程 = 175 的 Blender 原生工具版，不是新路线。
- 要二级摆动（裙摆/发梢飘）：**Damped Track 影响系数 0.3–0.5**（默认 1 硬跟）、**每段追下一段成链**、**根部追髋/头骨**——教程猫耳篇（BV1heWT6iEUA）给的参数，对裙子同样适用。
- 4 段骨 vs 2 段骨未做 A/B；175 的 2 段已验抬腿 30° 裙摆 0 位移。搬教程 4 段前过 `weights --deg 20` + `bindgate` 闸门，别只信「随手转一根跟手了」。

## 详读指针

文献对标（动权重/绑骨方案前先查）：`docs/007` 已验 PDF 清单（哪篇对应哪条判据；**论文只验闸门、不给 gate 答案**）·
`docs/185` 调研范式（分层路线 + 采用边界 + 明确不采用项）· `docs/709` 缺陷判据与文献对照。

`docs/003` S2 · `docs/103` 形变归因 · `docs/100` autorig 对照 · `docs/111` rigfit ·
`docs/601` 链骨四件套 · `docs/187` 平滑边际趋平与摆位未解决 · `docs/002` 预算 · `AGENTS.md` §新资产绑骨入口。

## 出口硬闸：拆分形态（2026-12-05）

绑完先跑 `python _rigcheck/run.py splitgate <x.blend>`，再对导出的 `<x.glb>` 跑一次。
G1–G6 任一 ERROR 即退 1：件数<8、最大件顶点>45%、材质<3、缺左右眼件、有件没绑定、
单件面数>60% 都算「拆了等于没拆」。判据与实测见 `docs/1018`；跨阶段闸门总表见
`rig-binding/references/u1-pre-bind-check.md`。

## 整模换装：贴图件套进已有 rig（2026-12-08 实测，甜品店服）

第二套服装不走分件装配，直接拿**整模贴图件**（单网格带 UV/贴图）换掉宿主 body，再 heat 到既有 DEF 骨。甜品店服实测链：

| 步 | 动作 | 读数/坑 |
|---|---|---|
| 1 | 宿主取同角色已绑 blend（本例 `koharu_tripo_refit_final_anim.blend`，222 骨 / 35 DEF / 35 顶点组） | 先把旧体删掉再拆闸，否则 splitgate 件数被旧体占着 |
| 2 | 朝向：手臂沿 X、脸朝 −Y（与宿主同向）。glb 导入 Blender 已是 up=Z，只需 `Rz(∓90°)`；本例脸朝 +X → `Rz(−90°)` | 别在 Blender 里手动 Rx(90°)：`wm.obj_import` 默认做 Y-up→Z-up，会转两次 |
| 3 | 尺度按身高比 `s = 宿主高 / 件高`（本例 1.163/1.0 = **1.1634**），再重心归零 | Tripo 每件独立归一化到 1.0，不能假设 s=1 |
| 4 | **0.1mm 焊**：31,819 → 26,580 顶点（与 `-uv` obj 顶点数一致） | 不焊直接 `ARMATURE_AUTO` → **Bone Heat failed，100% 顶点无权重**（贴图件导出时按 UV 岛拆点，壳碎成 1,421 块） |
| 5 | heat 后补零权重：按 35 根 DEF 骨段的**最近骨**补 1.0（1,255 顶点 / 4.72%），再逐顶点归一 | 只补不归一时 bindgate G2 只有 99.0% 且最差件 275/7432 未达 ≥0.9 |
| 6 | 拆件：`separate(type='LOOSE')` → 62 件 | 62 件 / 最大件 28% / UV 重叠 0 → SPLIT_PASS |
| 7 | 卫生：零面积面按 `polygon.area < 1e-10` 删 | bmesh `calc_area` 会漏掉 1.05e-12 那种；漏一个 contract 就 rc=4 |

出口：`postbind_suite --quick` 四段（splitgate / bindgate / partgap / contract）全 OK 才算能交付；本例 bindgate G6 cloth p99.9 2.43x、G6t 2.98x + 尖刺 0.27%、G8 walk_cycle/idle 可播（WILD 1 未定位）。

**换装不等于重新绑**：35 DEF 骨与顶点组名沿用宿主，权重必须重算（拓扑不同，权重不可平移）。

## 跨角色搬骨架（mixamo 67 骨）最小试搬（2026-12-09 茉子制服实测）

> **顺序一律以 [u2-bind-ladder](u2-bind-ladder.md) B0–B9 为准**；本节只补四步的实测坑，不代替阶梯。

把 DeepSeek 娘的 mixamo 67 骨（65 根 `mixamorig:`）整副搬到别的服装件上，最小可行链如下，**四步各有硬坑**：

| 步 | 做法 | 坑（都实测踩到） |
|---|---|---|
| 1 | 取捐件 blend（本例 `deepseek_fix/v4_默认.blend`，armature `CharaKit_Weights_*_Rig`） | **捐件常存成 `pose_position='REST'`**：不设 `POSE` 时旋转任何骨都不形变，读数恒 0，会误判「权重没生效」 |
| 2 | 删捐件网格，导入目标件 → `remove_doubles(1e-4)` | 贴图件按 UV 岛拆点：32,025 → 焊后 **26,384**；不焊直接热权重 → 0 覆盖 |
| 3 | 对齐：臂轴（X/Y 比长短）+ 身高比缩放 + 平移到底 | 本例 臂轴同为 Y、`s=0.994`、Δ=(-0.062, 0, -0.045)；**别用捐件 mesh bbox 算身高** |
| 4 | 权重：`parent_set(ARMATURE_AUTO)` → 失败就最近骨 1.0 | **glTF 导入件上 ARMATURE_AUTO 可能既不建 modifier 也不写权重**（本例 0 覆盖），要手工 `modifiers.new("Armature")` + 最近骨补权 |

**最近骨补权要剔除装饰骨**：捐件里的 `*Eye`、`*Toe_End`、`HeadTop_End` 在跨角色后位置不对手，先剔除再算最近段 —— 本例未剔除时 `RightEye/LeftEye` 各抢 2,600 顶点（脸被拆成左右眼球），剔除后 Head 接管 7,915（30%）。

本例读数（`制服/.work/graft_v3.blend`）：覆盖 100%、41 骨吃权重、26 骨空（手指链）、>4 影响 0；抬臂 45° 最大位移 0.279m、抬腿 35–45° 0.368m —— **骨确实在皮里**，但刚性 1.0 无过渡、裙/发/大袖未建链。

**定位**：这条链只能产出「摆位对不对」的诊断基线；进验收前必须换成平滑权重 + 长壳二级链（见本卡 §长壳手术）。

## 形变取证：把毫米读数渲成图（2026-12-08 甜品店服实测）

读数说「12.73mm」，人看不出哪里坏。取证顺序固定四步，工具各管一段：

| 步 | 工具 | 用途 | 局限（都是实测踩到的） |
|---|---|---|---|
| 1 | `frame_worst --action --frame --top` | 定位最坏边、两端顶点组、世界坐标 | **只量 >1000 顶点里最大的那一件**：62 件资产里最大件 `.017`（7,432 顶点）量了，坏得最狠的 `.016`（裤袜 2,231 顶点）漏掉 |
| 2 | `run.py raw pose_render --blend <blend> -- --action <动作> --frame <帧>` | 同帧前/后/右三视图，看姿态整体像不像 | 正面轴自动判（`facing.py` 依 `ORG-toe.L`）在本资产判成 `+Y`，实际脸朝 `−Y` → 出的「front」是后脑勺 |
| 3 | `_rigcheck/frame_heat.py`（本机脚本，gitignore 不入库） | 逐顶点「相邻边最大伸长」热力，可 `--only <件名后缀>` 隔离、`--zoom` 特写 | 色阶是 0–15mm 线性；单条 18mm 边长在全身图上只有 1–2 像素，必须隔离件才看得见 |
| 4 | 拼版（PIL）+ 同帧实拍并排 | 给人看的证据页：热力图 + 无热力实拍 | 实拍若来自 `pose_render` 是 EEVEE 深底，与 Workbench 灰底不同色 |

`frame_heat.py` 的动作编排与 `frame_worst` 同源（`solo_action` + `clear_pose(keep_mode=True)` + `neutralize_double_deform`），读数才与 gate 可比；直接 `animation_data.action = act + frame_set` 会读到叠加姿态，同一帧能读出 17.94 与 12.73 两个「最大」。

**截图前必须滤掉骨架小件**：交付 blend 里 222 骨 metarig 的 `WGT-*` 网格（手套/圆环/方块）是可渲网格，不滤会在角色四周渲出漂浮碎块与白点，看图的人会当成破面。判据：`not ob.name.startswith("WGT-")`。

**三个数字分开写**：同一帧同一件也会出现不同读数，报告里必须写清「件名 + 口径」：
- 交付 `reasons` 的 14.59mm 来自动作探针（`edge_delta` 绝对值，压缩也算）；
- `frame_worst` 的 12.73mm 是最大件 `.017` 的最大伸长；
- 全件扫描的 17.94mm 是 `.016`（裤袜）裆部，两腿骨对半拉同一壳。

**「可播」不等于「动作像走路」**：本例 `walk_cycle` 帧域 0–60、只有 7 条骨轨（`thigh_fk.L/R`、`shin_fk.L/R`、`torso`、`upper_arm_fk.L/R`），`upper_arm` 四元数幅度仅 ±0.174（≈20°）、`torso` ±0.026（≈3°）。G8 判「可播 WILD 1」过了，渲出来仍是 T 位十字架 + 原地小幅摆腿。G8 只能判「有没有形变/能不能播」，判不了动作语义——要判这个得另立判据（看脚是否位移、手臂是否离 T 位）。

## 同角色换装的首版基线：刚性嫁接 + 重热（2026-12-09 制服实测）

「同一角色换装不能套主线骨架」讲的是**不同衣服、不同摆位**（茉子忍者服 90° 轴差 + 躯干偏 7cm）。
同角色、同一条 Tripo P2 T-pose 管线的换装，可以先做一次**刚性嫁接**当可诊断基线，成本 20 分钟：

1. 捐件取**已交付 GLB**（`rigcheck-dist/<资产>/<主服装>/绑定工作区…/*_anim.glb`，35 根 DEF 骨），
   **交付 blend 的 armature 只剩 29 根 metarig 骨，读数不可靠**——实测那份 blend 的 armature 只剩 29 根 metarig 骨（`spine/upper_arm.L`），
   `cover` 会报 `NO_POINTS`（找 DEF-* 找不到）。
2. **别用捐件 mesh bbox 算缩放**：交付 GLB 里常混着标记件（小春私服带一个 42 顶点 `Icosphere`），
   bbox 高 2.167 ≠ 身高 1.166 → 缩放会算成 0.46。用台账身高（`asset.json` / 说明.md 的 1.1663）。
3. 朝向对齐看 bbox 形状定，别信一句「面朝 +X」：制服件 X 跨 ±0.133（薄=前后）、Y 跨 ±0.422（宽=臂展），
   即**臂沿 Y、脸朝 ±X**；私服臂沿 X、脸朝 -Y → `Matrix.Rotation(+90°, Z)` + `scale = 目标H / 1.1663`。
4. 每件 `parent_set(ARMATURE_AUTO)` 重热，再跑 `bindgate`。这一版实测：

| 闸 | 结果 | 读法 |
|---|---|---|
| G1 part_share | OK 最大件 33.7% / 41 件 | 拆件形态成立 |
| G2 heat_cov | **FAIL 58.2%**（`cloth_long_R_01` 10,159 顶点全空） | 长壳热权重必挂，要 `long_shell_chain` |
| G3 bone_live | OK 上臂 60.6mm/4,012v、大腿 172.5mm/6,727v | **骨确实在皮里**，刚性嫁接方向对 |
| G4 owner_share | OK 最大骨 13.7% | 权重没被单骨吃光 |
| G5 bone_extent | WARN 6 根（shoulder/breast/pelvis 0.84–0.90H） | 骨长口径，不是坏件 |
| G6t torso_bend | **FAIL cloth p99.9 4.38x**（`cloth_top_03` -70°） | 袖/裙壳跨关节拉伸 |
| G7 penetration | **FAIL 变号 416 / 最深 294mm** | 长壳没链骨，弯下来穿模 |
| G8 clip_motion | FAIL（walk_cycle/idle 是捐件带来的） | 嫁接必须**先删动画**，否则测的是别人的曲线 |

**结论口径**：嫁接能一次拿到「骨在皮里 + 权重分布」的真相，但**长壳（裙摆/大袖/长发）一定要单独建链**，
`long_shell_chain.py` 按 z 带圈定（裙 0.4–0.6、袖按袖壳、长发 0.55–0.99 挂 `DEF-spine.006`），
链骨必须 `DEF-` 前缀。G8 在嫁接阶段一律先清空 action 再跑，捐件动画只作参考。
