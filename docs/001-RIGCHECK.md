# rigcheck — 3D 资产出库闸门

> 摘要：**闸门手册**：三步用法、判据口径、五条检测、`.blend` vs GLB、`run.py` 各子命令
> 服役：现役
> 来源：本机工具链实测
> 状态：11-28 从 `_rigcheck/README.md` 迁入
> **读法**：本文的「接缝 / 接缝错位」指网格/装配接缝的位移差（单位 mm），不是 UV 接缝；遇到旧词按 [`_archive/HOW_TO_READ_OLD_DOCS.md`](_archive/HOW_TO_READ_OLD_DOCS.md) 读。

**本文是这份手册的唯一位置**（2026-11-28 从 `_rigcheck/README.md` 迁来；那里现在只剩 10 行指针）。
工具本体在 `D:\GameDev\assets-3d-model\_rigcheck\`（就在资产树里，进 3D 目录就能跑；自带 git）。
本文提到的 `reports/xxx.json`、`reports/xxx.png` 都是 `_rigcheck/reports/` 下的数据；
**文档不放在那里**——经验、报告、决策记录一律进本目录（`docs/`）。

只管一件事：**在文件离开 Blender 之前，用可复现的数字证明它还能动、没坏。**
不生成模型、不改权重、不替你决定美术取舍。

代价是实测出来的：`congyu_rigged.glb` 里有骨骼编号和权重数据（`JOINTS_0` / `WEIGHTS_0`），
却少了把两者缝到网格上的那张表（`skins`）——**有骨头有肌肉，但没缝上**，一动就散。
这个文件被一路复制进展示页当成品，配套 `.blend` 里 71.5 万顶点的权重又全是 0。
两份交付物互相矛盾，手工清单看不出来——**这正是"数字说得比眼睛准"的那类错**。

## 环境

`run.py` 自己找 Blender，顺序是：`RIGCHECK_BLENDER` → `BLENDER_EXE` → PATH 里的 `blender` →
`~/opt/blender*/blender`、`~/blender*/blender`、`/opt/blender*/blender` →
Windows 的 `C:\Program Files\Blender Foundation\Blender *\blender.exe`（取版本最高）。

云主机（Linux、无 root）的现成配法（本机已配好，2026-12-06）：

```bash
ln -sf ~/opt/blender-5.2.5-linux-x64/blender ~/bin/blender     # 不用 sudo 也能进 PATH
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
echo 'export RIGCHECK_BLENDER="$HOME/opt/blender-5.2.5-linux-x64/blender"' >> ~/.bashrc
```

注意两点：① `/usr/local/bin` 一般不可写（`ln` 会 Permission denied），落 `~/bin` 即可；
② 非登录 shell（工具直接 `bash -c`）不读 `.bashrc`，脚本里要么 `source`，要么直接写绝对路径。

裸 Python 部分用系统 `python` 即可，不依赖 Blender 自带的解释器。

## 三步

在 `D:\GameDev\assets-3d-model\` 下执行，别的路径都用相对当前目录：

```powershell
# 1) 整棵资产树的结构闸门（只读 GLB 二进制，6 s 扫 56 个文件）
python _rigcheck\run.py gate .

# 2) 一个资产走完 结构→绑定→形变→动作→asset.json（715k 顶点约 80 s）
python _rigcheck\run.py deliver --asset ch_congyu `
  --blend rigcheck-dist\千恋万花-丛雨\和服\绑定工作区（tripo-p2.0）\congyu_sym_animated.blend `
  --glb   rigcheck-dist\千恋万花-丛雨\和服\绑定工作区（tripo-p2.0）\congyu_sym_animated.glb `
  --out   rigcheck-dist\千恋万花-丛雨\asset.json --note "已知限制写这里"

# 3) 不合格但不知道为什么
python _rigcheck\run.py audit --blend a.blend                      # 硬分段？错绑到哪根骨？
python _rigcheck\run.py where --blend a.blend --bone chest --deg 15 # 具体哪条边、两端绑什么
```

`-v` 打印子进程全部输出。`deliver` 退出码 1 = BLOCKED，可直接当提交前钩子。
报告落 `reports/<asset>_{gate,deform,anim}.json`，路径不用手拼。

### 0) 进门先查预算（不是闸门，不建议跳过）

```powershell
python _rigcheck\run.py budget .          # --tier quest / vrchat-pc / mobile / pc
```

只读 `asset.json` 的 triangles / joints / morph_targets，不读权重、不开 Blender，也不改 `status`。
面/骨比直接印分带（≤500 顺 … >10,000 绑不动）。退出码 1 = 有资产超标，含义是**别直接进绑定**，不是资产坏。
标准与出处：`..\002-ASSET_STANDARD.md`。

> **`BONES_LOW` 的读法（2026-11-28 鞍马小春）**：`BUDGET_TIERS` 里 pc=150 / mobile=90 / vrchat-pc=quest=75
> 取的是 `002-ASSET_STANDARD.md` 各档区间的**上沿当底线**，且自述「工程取值，非外标」。**硬门槛即
> `BUDGET_TIERS` 分档（PC 150 / 移动 90 / VRChat-PC·Quest 75，含手指链）；旧口径「≥60」已作废**。
> 删掉 Rigify face 表情子树的卡通资产（表情走贴图）会正常落在 70–90 骨，
> **别为过 budget 回填零权重表情骨凑数**——那是把噪声当合规；偏差写 `known_limits`，交付以 `deliver` 的 status 为准。
> 真要凑骨，正当做法是补肢体内中继 twist 骨（`100-AUTORIG_TRIALS.md` §八）。

### 需要看视口时（可选，不依赖 MCP）

批量数值活一律走上面的 `blender -b`，确定性最好。只有「要亲眼看一下」时才开 GUI：

```powershell
# 开 GUI + 载入资产；插件自启后 9876 开始监听（blender -b 下插件拒绝启动 server）
Start-Process "C:\Program Files\Blender Foundation\Blender 5.2\blender.exe" -ArgumentList "资产.blend"

python _rigcheck\tools/rig/bl_bridge.py info                                    # 读场景
python _rigcheck\tools/rig/bl_bridge.py exec --code "print(len(bpy.data.objects))"
python _rigcheck\tools/rig/bl_bridge.py shot --out _rigcheck\reports\view.png   # 抓视口（offscreen，不要求窗口在前台）
```

这层就是 MCP 底下那层 socket（`{"type":...,"params":{...}}` 裸 JSON，一请求一响应），
所以不需要 `uvx blender-mcp`，也不需要往客户端注册 `mcpServers`。
**代价是有状态**：GUI 当前选中什么、当前帧在哪、存盘时什么姿势，都会影响结果——
数值结论仍然只认 `blender -b` 那条路。

## 判据口径（只有一个主指标）

**主指标：边长绝对增量（毫米）。** gate 线 = 身高 × 0.9%。

不用「拉伸比 p99」当 gate：独角兽资产边长中位数只有 1.55 mm，1 mm 的绝对位移
就会算出 60%+ 的拉伸比，于是「>5 mm 只有 2 条」和「>2× 有 985 条」同时成立——同一份数据
两个结论。比值只适合低模横向比较，不适合定阈值。0.9% 这条线是当年在 `README_绑定v33~v38`
里试错出来的——**该文件已随旧版迁出仓库，判据本身沿用**（首版实跑记录见 `100`/`300`）。

四条闸门对应四个事实：结构（GLB 里有没有 skin）、绑定（网格有没有真权重）、
合成形变（单骨 ±45° 会不会拉爆）、自带动作（文件自带的动画帧会不会拉爆）。
前两条是布尔，后两条出毫米数。

**第四条（自带动作）读法**（2026-11-29 定）：量 `anim/anim_probe.py` 出的**逐边跨帧最坏增量**
（`edge_summary.worst_edge_mm` + `edges_over_gate`），不是只看某一帧峰值。
每条边取它在整段动作里经历过的最坏拉伸/压缩，抓得住单帧读不到的累积形变；
gate 同一条线（身高×0.9%）。这是「边长绝对增量」主指标在动作维度的更严版，
也是形变归因（绑定 vs 动作，`docs/103`）有真值时的主判据——`θ_crit` 只是没真值时的外推定位。

### 第五条检测：接缝错位（边长增量看不见的那种坏）

2026-11-27 在 `DeepSeek_Reset_4K_Lite` 上撞出来的盲区。那份资产是**硬分段 + 分离壳**：
头发 4,799 点绑 `Head`、2,580 点绑 `Spine2`，两半之间没有共享边。头骨转 45°，
一半跟着走 91 mm、一半原地不动，整片错开——**而每条边的长度分毫未变**：
边长增量 0.01–0.09 mm，按主指标判「完美通过」，比丛雨的 973 mm 干净三个数量级。
所以：边长增量是「一张连续面被拆给两根骨」的尺子，量不到「两个壳各自为政」。
补一把只看装配接缝的：

```powershell
# 交付物口径（先导出 GLB 再量）
& $bl -b --factory-startup -P _rigcheck\seam/seam_slip.py -- --glb x.glb --out _rigcheck\reports\x_seam.json
# 工程文件口径
& $bl -b x.blend -P _rigcheck\seam/seam_slip.py -- --out _rigcheck\reports\x_seam.json
```

做法：静息姿态下把全部网格拼成一棵 KD 树，取「欧氏距离 ≤ `--tol`（默认 6 mm）且**主导骨不同**
且不属同一张皮的副本」的点对当作装配接缝；摆一根骨后量每对的**位移向量之差** `|Δi − Δj|`。
连续面被拆时它约等于撕裂量（与边长增量互补），两个独立壳时它就是缝张开量（只有这里能量到）。

两个参考读数（同一套探针、`--deg 45`、双重形变已中和）：

| 资产 | 结构 | 同壳错位 max | p95 | 跨件错位 max | 超线对数 | 最坏一对 |
|---|---|---|---|---|---|---|
| 丛雨（`.blend`） | 单壳，一张衣壳跨多骨 | **384.05 mm**（upper_arm.R Z±45） | 147.21 | — | 6116 | 同网格内 |
| 独角兽（`.blend`） | 单壳 | 37.66 mm（Chest Y±45） | 8.61 | — | 2238 | 同网格内 |
| 耀星（`.blend`） | 分件（Body / Head） | **0.00 mm** | — | 95.91 mm（head Z±45） | 1809 | `Character_Body ↔ Character_Head` |
| 莲（`.blend`） | 分件（Body / Head / Top） | **0.00 mm** | — | 68.74 mm（Neck Y±45） | 3180 | `Lotus_Body ↔ Lotus_Head` |
| DeepSeek 娘（GLB） | 硬分段 + 分离壳 | 0.00 mm | — | 75.78 mm（Head X±45） | 16 | `Body ↔ Hair` |

四条读法（不按这个读会误判）：

1. **先分「同壳」还是「跨件」。** 同一网格内的错位＝一张连续面被分给两根骨，**必是可见裂口**；
   跨物体的错位＝分件（头/身/衣）之间的滑动，可能被相互穿插盖住（耀星、莲的颈口就是这么盖的），
   也可能真露缝（DeepSeek 娘头发与头皮之间）。前者是必修项，后者要先看图。
2. **p95 是分水岭。** p95 小（4–9 mm）＝只有极少数装配接缝点在错开；p95 大（147 mm）＝大面积撕裂。
   max 单独看，37 mm 的独角兽和 384 mm 的丛雨性质不同，和 75 mm 的 DeepSeek 也不同。
3. **±45° 读数完全相同＝整块滑移的指纹。** 一侧不动、一侧刚转，两个符号的位移模长相等；
   真撕裂在 ± 下通常不对称（本表五个资产全对称，说明都是「硬分段刚性壳段」）。
4. **`over` 是下界。** 点对超过 30 万会被均匀截断，大网格还会 1/step 抽样，
   所以它适合比较量级，不适合当绝对计数。

已排除的伪装配接缝：MMD 风格资产常有偏移约 1 mm 的描边副本（本例 `Body` 与
`Body MMD outline - face and hands`，顶点数与包围盒一致）。两份副本主导骨不同就会报错位，
但它们本来就是同一张皮——脚本按「顶点数相同 + 包围盒差 < 3 mm」合并成一组，不参与配对
（只跳过**不同物体**之间的合并组；单网格资产不受影响）。
排除前 `Spine2` 会报 59.81 mm（其实全是副本自身），排除后降到 11.71 mm，真实最坏仍是
`Head ↔ Hair` 的 75.78 mm。

**尚未并入 `run.py` 的 pass/fail**：阈值还没标定。现在能确定的是量级分档——
同壳错位：丛雨 384 / 独角兽 38 / 耀星与莲 0；跨件错位：68–96 mm 对分件资产是常态。
先把「同壳 > gate」当红线、「跨件 > gate」当待看图项，等阈值定了再进 `deliver`。

## 量哪个文件：`.blend` 还是 GLB

**交付数字看 GLB。** 工程文件会朝两个方向错，两个都实测复现过，而且都能"只改一个变量"验证：

| 资产 | 错因 | `.blend` | GLB | 方向 |
|---|---|---|---|---|
| 丛雨 | `parent_type='ARMATURE'` + Armature 修改器 = **双重形变**（Blender 老式父级变形与修改器叠加，引擎只有一份） | 460.9 mm | 249.4 mm | .blend 偏坏 1.85× |
| 莲 | `Lotus_Top` 上的 `CORRECTIVE_SMOOTH`（factor 0.6）glTF 不导出 | 43.9 mm | 92.7 mm | .blend 偏好 2.1× |

- 丛雨：把 `parent_type` 改成 `OBJECT`（其余不动）→ 249.4 mm，与 GLB 完全一致。
- 莲：把 corrective 关掉（`show_viewport=False`）→ 92.7 mm，与 GLB 完全一致。
- 动作探针里丛雨 Idle 93.3 → 46.5 mm；Wave 973 → 941 mm（大角度下位移已饱和到手臂长度量级，不呈 2×）。

已固化：`probe_deform` 自动中和双重形变并打印 `DOUBLE_DEFORM`；遇到非骨架修改器打印
`NON_EXPORTED_MODIFIERS`。两者都进报告（`double_deform_fixed` / `non_exported_modifiers`）。
`deliver` 的形变步仍量 `.blend`，所以四份 `asset.json` 的形变数字要按 P0 重算，**以 GLB 为准**。

> 2026-11-27 四资产基线、丛雨复盘、8 个仪表 bug、PMX 样本/往返与旧「下一步」的实证明细已原样移入
> [`_archive/001-RIGCHECK-history_2026-12-19.md`](_archive/001-RIGCHECK-history_2026-12-19.md)；现行判据不受影响。

## 解读注意（避免误报）

1. **薄片天然 `outside` 偏高。** 发片、裙片是单层卡片，骨轴落在卡片外侧很正常。
   看 `max_dist_mm` 和「是否整根穿出（5/5）」，不要只看 `outside` 计数。
2. **内外判定是近似。** `closest_point_on_mesh` + 法线符号，不做射线奇偶。
   单壳资产够用；开口网格（无底裙、开襟）会误判。
3. **合成探针只扫单骨单轴。** 真实动作是组合姿态，实际超线只会更多不会更少；
   `--deg` 可调到 60/90 做纵深检查。所以带动画的资产必须再跑 `anim_probe`。
4. **探针只量边长，不量自穿插。** 糖纸效应和穿模是两回事，后者靠渲染或 BVH 撞测试。
5. **`misbind_audit` 的百分比不能直接当结论。** 长发离头骨 200 mm 是正常的；
   只有「本该属于 A 区的顶点被判给远处的 B 骨」才算错绑，要结合骨长和区域看。
6. **改判权重前先看 `bone/bone_extent.py` 的表。** 它告诉你每根骨实际占了哪块空间。
   如果某根骨的包围盒横跨半个身体，问题就不在「几个点」上。
7. **指标的两种作弊。** ①把所有东西绑到几乎不动的骨（spine）上，超线数会掉，
   代价是四肢不再跟骨走；②只看峰值不看超线边数。改完必须同时核对「每骨顶点数没归零」
   和 `check_bind` 的 `weighted == verts`。
8. **`asset.json` 的 `geometry.vertices` 是 glTF corner 数，不是网格顶点数。**
   OBJ 每面独立 UV 索引 → glTF 按 (pos,uv) 拆角，小春 29,923 顶点报成 179,690（=59,906×3−28）。
   跨 UV 拆分程度的资产之间这个数不可比；预算与拓扑口径认 `triangles`，网格顶点数看 `obj_peek` 或 `.blend`。
9. **`deliver` 的 SUBSURF 警告先看是不是 WGT-* 控件。** Rigify 生成的 `WGT-RIG-*` 权重绘制辅助网格自带
   SUBSURF，`use_selection`+`export_def_bones` 下根本不进 GLB；交付网格只有 ARMATURE 修改器时这条是误报，
   别去删控件（数 GLB `meshes=1` 即可确认）。

## 权重改判（还没成，别照抄）

丛雨那套权重的实测记录在 `docs/200-ch_congyu_refit_trials.md`，三条路线都没到可交付：
原地改几个点不够（资产本身是 98.9% 就近分骨）、测地线会被「袖子贴着头发」骗、
全量传到内层身体会把四肢带歪。**已试过的参数组合不要重跑**，要接着做就看那份记录最后一节。

## GLB 导出标准口径（2026-11-28 朝武芳乃实测后固）

Rigify 资产重导/交付 GLB 的必配参数（漏一个探针读数就不可比）：

```python
bpy.ops.export_scene.gltf(filepath=OUT, export_format='GLB', use_selection=True,
    export_skins=True, export_animations=False, export_def_bones=True,
    export_influence_nb=4, export_yup=True, export_apply=False)
```

- `export_def_bones=True`：只导 DEF-* 形变骨。漏了会带上全部控制骨（161 → 707 joints），
  探针对控制骨空跑，worst 直接面目全非。**导完先数 joints 再跑探针。**
- `use_selection=True` + 选中 mesh+armature：防场景里 WGT-* 控制柄混进 skins。
- `export_apply=False`：引擎不导修改器栈，应用与否交给人决定，不静默烘。
- 后续各资产的重导照抄这段，别再各写一份（防的就是朝武芳乃第一轮漏参数那类事故）。

## 引擎脚本（`run.py` 调它们，一般不用直接敲）

| 脚本 | 跑在哪 | 回答什么 | 实测 |
|---|---|---|---|
| `run.py` | 裸 Python | 编排上面这些，一条命令出 `asset.json` | 715k 顶点全链路 80 s |
| `riglib.py` | Blender 内被 import | 共用件：绑到骨架的网格、联合包围盒、清姿态、绑 action slot | — |
| `glb/glb_gate.py` | 裸 Python | GLB 结构成不成立（skin/权重/索引/面数） | 55 个文件 8 s |
| `check_bind.py` | Blender | 网格到底绑上没有（修改器/顶点组/真实权重/非骨架修改器） | 4 s |
| `probe_deform.py` | Blender | 每根骨单轴转动时，哪些边被拉爆、多少毫米（`--bones` 可锁语义关节） | 715k 顶点 37 s |
| `glb/glb_probe.py` | Blender（先导入 GLB） | 量**交付物**：GLB 导回来用纯 FK 重跑 `probe_deform` | 150k 顶点 8 s |
| `anim/anim_probe.py` | Blender | 文件自带动作逐帧，边被拉爆多少毫米 | 715k 顶点 44 帧 35 s |
| `tools/asset/manifest.py` | 裸 Python | 结果固化成 `asset.json`，status 由事实推导；`--check` 只读审计字段契约（12-05） | <1 s |
| `weight/weight_audit.py` | Blender | 硬分段还是平滑：影响骨数直方图、单骨 100% 占比、包围盒/单位 | 5 s |
| `misbind_audit.py` | Blender | 顶点离其主导骨线段多远（>tol 记为可疑） | 5 s |
| `worst_edges.py` | Blender | 指定骨/轴/角度下最坏的 N 条边、两端各绑什么骨 | 40 s |
| `frame_worst.py` | Blender | 指定动作帧最坏的边 + 该帧哪些骨有非单位变换 | 10 s |
| `pose/pose_check.py` | Blender | 指定帧各骨的世界位置（判断姿态是否离谱） | 8 s |
| `diagnostics/probes/action_probe.py` | Blender | 每个动作的 slot 名、曲线数、改了哪些骨 | 3 s |
| `glb/glb_anim_peek.py` | 裸 Python | 不开 Blender 直接读 GLB 动画通道（确认导出没丢动作） | <1 s |
| `tools/rig/bl_bridge.py` | 裸 Python | 直连 GUI 里插件的 9876：`ping/info/exec/shot`，不依赖 MCP | <1 s |
| `bone/bone_extent.py` | Blender | 每根骨实际占了哪块空间（顶点数 / 离骨轴距离 / 包围盒） | 8 s |
| `binding_sanity.py` | Blender | 现有权重是不是「就近分骨」：主导骨 vs 空间最近骨 | 9 s |
| `tools/part/component_audit.py` | Blender | 连通块拆分：错绑的点是成片的还是散点 | 12 s |
| `tools/rig/paint_by_bone.py` | Blender | 按主导骨上色，正交渲染四视图（看领地要看图） | 6 s |
| `geodesic_bind.py` | Blender | 测地线分骨 + 几何壳（旧称孤岛）归属 + 装配接缝平滑，改权重（试验中） | 全景 40 s |
| `pmx/pmx_peek.py` | 裸 Python | 不开 Blender 读 PMX（MMD）：面/骨/表情/物理/权重类型分布 | 197 个 14 s，184 个读通 |
| `pmx/pmx_roundtrip.py` | Blender + mmd_tools | PMX 导入 → GLB 导出，量往返丢了什么 | 26k 面 10 s，303k 面 2 min |
| `workflows/binding/arp_trial.py` | Blender + Auto-Rig Pro | 把 ARP 整套人形骨架套到已交付网格上：摆参考骨 → `match_to_rig` → `bind_to_rig` → GLB | 75k 顶点 21 s |
| `arp_graft.py` | Blender + Auto-Rig Pro | 把 ARP 算好的权重**接回自建 24 骨**（骨段采样投票映射，不换骨架），导出 24 joint 的 GLB | 75k 顶点 5 s |
| `workflows/binding/graft_summary.py` | 裸 Python | 把自建 / Rigify / ARP / graft 四个版本按同一口径并成一张表 | <1 s |
| `workflows/binding/arp_headless_patch.py` | 裸 Python | 给 ARP 打两处只影响 `-b` 的补丁（import 期 RestrictedContext、append 期没有 space_data） | <1 s |
| `seam/seam_slip.py` | Blender | **第五条**：摆骨后装配接缝两侧的位移差（边长增量测不到的硬分段滑移） | 100k 顶点 12 姿态 40 s |
| `pose/pose_edge_by_obj.py` | Blender | 摆一根骨，按物体拆最坏边长增量 + 装配接缝错位，定位到具体网格 | 40 网格 15 s |
| `pose/pose_render.py` | Blender | 按动作帧正交渲前/后/右三视图（形变前后对比用） | 2 s/张 |
| `legacy/expr_render.py` | Blender | 拨资产自带的控制器属性渲图，`--face` 出头部特写 | 5 s/张 |
| `diagnostics/probes/obj_peek.py` | 裸 Python | 不开 Blender 读 OBJ：四边面占比/连通块/边界边/非流形/UV/重合顶点，并模拟焊 0.1 mm 后的结果 | 35k 顶点 3 s |
| `mesh/mesh_render.py` | Blender | 导入 OBJ/GLB 正交渲多视角（workbench + cavity），`--weld` 焊前焊后对比、`--box` 局部取景 | 4 views 8 s |

## 智能网格 OBJ 体检（2026-11-28）

智能网格（quad remesh）输出进来时先跑这两个，不要直接开 Blender 手动看：

```powershell
python _rigcheck\diagnostics/probes/obj_peek.py 千恋万花-朝武芳乃\朝武芳乃-v1.obj --json _rigcheck\reports\ch_honami_obj_peek.json
blender -b --factory-startup -P _rigcheck\mesh/mesh_render.py -- --in 千恋万花-朝武芳乃\朝武芳乃-v1.obj ^
    --outdir D:\GameDev\assets-3d-model\_rigcheck\reports\honami --tag v1 --views front,q34
```

`朝武芳乃-v1..v4`（身高 1.000 m、Y 轴朝上、4.8–5.2 万三角）实测：**929–1,073 个连通块不是碎成一千片，是没焊**——
按距离合并 0.1 mm 后变 41–56 个壳、边界边 1.76–2.04 万 → 2.7–5.1 千（−86%），重合顶点 6.6–8.2k 正好对上这个量级。
焊前焊后肉眼无差（重合顶点位置相同、法线自带），**别被观感骗过去**：观感没问题，绑起来才裂。
其余：零 UV、零材质（`mtllib` 指向的 `.mtl` 一个都不在）、绕向冲突边 71–228、焊后非流形 250–879。
完整读数与修复顺序见 `docs/400-honami_obj_health_2026-11-28.md`。

## 备份与校验（不进 git 的那部分）

> `STALE_FREEZE` 旧判据已被 `194` §二 推翻（现行看 `017` §五），历史说明见上方历史档。

`_rigcheck/`（脚本）与 `_rigcheck/reports/`（`*.json|png` 读数）各自独立仓；主仓只收 `*.md`。
生成源与参考图字节在资源区仓（clone 即得），交付成品字节挂成品区 GitHub Release（`docs/740`）。
只有 `.blend` 与石山大字节不进任何 git（全量快照会爆，且本地仓库不构成备份），
靠备份盘 + `_rigcheck/reports/backup_manifest.sha256`（清单口径 `.blend/.glb/.fbx/.npz`，既覆盖资源区在库生成源、也覆盖不在任何库的石山/成品大字节；2026-11-28 实测 85 个文件 / 4.3 GB，跳过 `.blend1`、`node_modules`；旧文档写 135 个 / 8.4 GB 是 legacy 清理前的数；2026-11-30 起跳过迁移快照夹——它整夹已退出版本控制，不进清单，`infrastructure/reports/backup_manifest.py`/pwsh 双口径一致，常量单一来源 `rigcheck_util.SNAPSHOT_BACKUP_DIR`）。

```powershell
$root='D:\GameDev\assets-3d-model'
# 重跑清单（约 1 分钟；改了 .blend/.glb 之后跑）
# 推荐直接跑 `python _rigcheck\infrastructure/reports/backup_manifest.py`（同口径、无编码/转义坑，2026-11-28 固）。
# ⚠️ 必须用 pwsh（PowerShell 7）：Windows 默认 powershell 5.1 不认 -Encoding utf8NoBOM，
#    报 ParameterBindingException 且 Set-Content 已把旧清单截断过一次（2026-11-28 实测）。
Get-ChildItem $root -Recurse -File | Where-Object { $_.Extension -in '.blend','.glb','.fbx','.npz' -and $_.FullName -notmatch 'node_modules' -and $_.FullName -notmatch '资产工作台改造第二环，重构资产区结构设计，模型备份' } |
  Sort-Object FullName |
  ForEach-Object { '{0}  {1}' -f (Get-FileHash -LiteralPath $_.FullName -Algorithm SHA256).Hash.ToLower(),
                                  $_.FullName.Substring($root.Length+1).Replace('\','/') } |
  Set-Content "$root\_rigcheck\reports\backup_manifest.sha256" -Encoding utf8NoBOM

# 校验（恢复后 / 定期跑）：逐行比对，任一不符或缺失打印 DIFF
Get-Content "$root\_rigcheck\reports\backup_manifest.sha256" | ForEach-Object {
  $h,$p = $_ -split '  ',2
  $f = Join-Path $root ($p -replace '/','\')
  $a = if (Test-Path -LiteralPath $f) { (Get-FileHash -LiteralPath $f -Algorithm SHA256).Hash.ToLower() } else { 'MISSING' }
  if ($a -ne $h) { "DIFF $p" }
}
```

清单格式与 `sha256sum` 兼容，拷到 Linux 上也能 `sha256sum -c`。

## 现行入口

- 现在该做什么 → [`../ACTIVE.md`](../ACTIVE.md)；全树现状 → [`900-pipeline_overview_2026-11-29.md`](900-pipeline_overview_2026-11-29.md)。
