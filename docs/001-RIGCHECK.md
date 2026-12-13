# rigcheck — 3D 资产出库闸门

> 一句话：**闸门手册**：三步用法、判据口径、五条检测、`.blend` vs GLB、`run.py` 各子命令
> 服役：现役
> 来源：本机工具链实测
> 状态：11-28 从 `_rigcheck/README.md` 迁入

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

python _rigcheck\bl_bridge.py info                                    # 读场景
python _rigcheck\bl_bridge.py exec --code "print(len(bpy.data.objects))"
python _rigcheck\bl_bridge.py shot --out _rigcheck\reports\view.png   # 抓视口（offscreen，不要求窗口在前台）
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
所以：边长增量是「一张连续面被拆给两根骨」的尺子，量不到「两块各自为政」。
补一把只看接缝的：

```powershell
# 交付物口径（先导出 GLB 再量）
& $bl -b --factory-startup -P _rigcheck\seam/seam_slip.py -- --glb x.glb --out _rigcheck\reports\x_seam.json
# 工程文件口径
& $bl -b x.blend -P _rigcheck\seam/seam_slip.py -- --out _rigcheck\reports\x_seam.json
```

做法：静息姿态下把全部网格拼成一棵 KD 树，取「欧氏距离 ≤ `--tol`（默认 6 mm）且**主导骨不同**
且不属同一张皮的副本」的点对当作接缝；摆一根骨后量每对的**位移向量之差** `|Δi − Δj|`。
连续面被拆时它约等于撕裂量（与边长增量互补），两块独立壳时它就是缝张开量（只有这里能量到）。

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
2. **p95 是分水岭。** p95 小（4–9 mm）＝只有极少数接缝点在错开；p95 大（147 mm）＝大面积撕裂。
   max 单独看，37 mm 的独角兽和 384 mm 的丛雨性质不同，和 75 mm 的 DeepSeek 也不同。
3. **±45° 读数完全相同＝整块滑移的指纹。** 一侧不动、一侧刚转，两个符号的位移模长相等；
   真撕裂在 ± 下通常不对称（本表五个资产全对称，说明都是「硬分段刚性块」）。
4. **`over` 是下界。** 点对超过 30 万会被均匀截断，大网格还会 1/step 抽样，
   所以它适合比较量级，不适合当绝对计数。

已排除的伪接缝：MMD 风格资产常有偏移约 1 mm 的描边副本（本例 `Body` 与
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

## 2026-11-27 基线

| 资产 | status | 顶点 | joints | 身高 m | gate mm | 超线姿态 | 自带动作最差 |
|---|---|---|---|---|---|---|---|
| ch_congyu | PASS_WITH_LIMITS | 756,832 | 17 | 1.00 | 9.0 | 96/102 | Wave 941 mm（Idle 46 mm，双重形变已中和） |
| ch_unicorn | PASS_WITH_LIMITS | 762,487 | 24 | 1.00 | 9.0 | 10/126 | 无动作 |
| ch_lian | PASS_WITH_LIMITS | 109,025 | 24 | 1.43 | 12.9 | 69/126 | 无动作 |
| ch_yaoxing | PASS_WITH_LIMITS | 72,201 | 34 | 1.40 | 12.6 | 56/198 | WalkCycle 19.9 mm |

四份 `asset.json` 都在资产根目录，一份一个资产，报告在 `reports/<asset>_*.json`。
**表中形变数字产出于 2026-11-27 20:20 之前的探针**（双重形变未中和、corrective 未标注）：按上面「量哪个文件」一节，这些数字要按 P0 重算；status 与结构/绑定结论不受影响。

55 个 GLB 结构闸门：PASS 50 / FAIL 5，5 个 FAIL 全是 `RIG_NO_SKIN`（`congyu_rigged.glb` +
4 个 dbg/diag 中间件）。原先还有第 6 个，是 `congyu-viewer/public/models/` 里的重复副本，
哈希与 `模型输出/` 原件一致，已删（`scene.js` 的 rigged 槽本来就指向 `congyu_animated.glb`）。
中间件不进交付目录这条约定，因此少了一个 FAIL。

### 丛雨复盘（2026-11-27）

- **不是死绑定，是审错对象。** `congyu_rigged.blend` 权重确实全 0；但同目录
  `congyu_animated.blend` 的 715,184 个顶点全部有权重（wsum=715184），GLB 有 `skins:1`、
  17 joints、Idle/Wave 两段动作。可直接交付的版本一直是它。
- **「15 个中间 blend」不存在。** `模型输出/` 下只有 3 个 `.blend` + 1 个 `.blend1`：
  clean=无骨架无权重，rigged=有权重组但权重全 0，animated=完整，animated.blend1=完整（备份）。
- **756,832 与 715,184 不是两个版本。** 前者是 GLB 顶点数，差 41,648 是法线/UV 接缝拆分。
- **真正的问题在权重，不在关键帧：** 权重是硬分段（95.0% 顶点单骨 100%，仅 4.9% 有第二骨），
  `hand.R` 支配 19,768 顶点、其中 18,417 个离手骨轴线 >80 mm（最远 335 mm）。`Wave` 抬臂时
  手骨带着 1.8 万个不属于手的顶点一起走，一条 1.17 mm 的边被拉到 574 mm。自带动作实测：
  **Idle 46 mm（f41）、Wave 941 mm（f25）**，两段都超 9 mm 的 gate，Wave 是主犯。
  （这两个数字是修掉双重形变之后的；修之前 Idle 93 mm / Wave 973 mm，Idle 正好 2×。）

结论：不用重绑，要修的是手骨/腿骨上那批头发顶点（改判给头骨或胸骨），改完动作应同时回落。
可测：同一套 `anim/anim_probe.py` 出前后对比。

原始读数在 `_rigcheck/reports/*.json`，每个资产的结论在同目录 `asset.json`。

## 仪表校正（统一四个资产时暴露的 bug，逐条追加）

跑到第二个资产就会撞上的坑，全部已修：前四个改判据，第五个只影响相机动作的诊断。

1. **`check_bind` 在非骨架修改器上崩了。** `CorrectiveSmoothModifier` 没有 `.object` 属性，
   `mods=...` 一行直接抛 `AttributeError`，脚本静默退出 0、一行结果都不打印。
   现在改为安全取属性，并把非骨架修改器单独标成 `+extra:`——glTF 不导出修改器栈，
   带 corrective 的资产 **.blend 视口和 GLB 不是同一个形变**（闪耀即属此类）。
2. **场景道具被当成「权重为空」。** 闪耀的 `ENV_Cyclorama`（2,016 顶点）和 `GROUND`（4 顶点）
   没有顶点组也没有骨架修改器，被判 `NO_VGROUPS` → 整个资产假 BLOCKED。
   规则改为：场景里存在骨架时，两者皆无的网格记 `SKIP_NON_RIG`，不计入失败。
3. **两个探针各算一套身高。** `probe_deform` 用所有绑定网格的联合包围盒，`anim_probe` 只挑了
   第一个网格，于是莲同时存在 1.431 m / 12.9 mm 和 1.238 m / 11.1 mm 两套 gate。
   现在两边共用 `riglib.mesh_children` + 联合包围盒，莲三网格（Body/Head/Top）一起算。
4. **换动作前没清姿态，文件里保存的姿势会漏进第一段动作。** 丛雨 `.blend` 存盘时右臂还抬着，
   Idle 第一段因此背着这 140°，报出 689 mm；清回 rest 后是 **93 mm**。
   这条改的是读数，不是资产——顺手也证明了 glTF 的运行时行为（未动画的骨用 rest）才对。
5. **Blender 4.4+ 的 action slot 不能乱绑。** 闪耀里混着相机动作，slot 名是 `OBCam_Showcase`。
   按「第一个 OBJECT slot」绑会把相机曲线绑到骨架上。现在按 `OB<骨架名>` 精确匹配，
   匹配不到就跳过并如实报告。
6. **MMD 骨名不在关键词表里，复合姿态会「空跑判过」。** `NAMED_POSES` 只认 Rigify/Mixamo 命名，
   MMD 的 `腕` / `ひじ` / `上半身` 一个都匹配不到，8 个姿态 × 3 轴 × 2 向全部摆 0 根骨，
   量出来恒等于 rest，于是报「0/48 通过」——**假通过比失败更难发现**。
   现在补 `MMD_POSES` 精确名表（短名不能用子串：`足` 会吃到 `足首/足IK`，`腕` 会吃到 `腕捩`），
   并规定一根骨都匹配不到就记 `skipped`、不计入通过。
7. **控制骨驱动的骨架（Rigify）会让旋转空转，然后是"假通过"。** Rigify 的 `DEF-*` 形变骨 29/31 带
   `COPY_TRANSFORMS`，往 `rotation_euler` 写值被约束当场覆盖：骨不动、网格不动、读数恒等于 rest。
   186 次旋转里 174 次是空转，被算成"通过"，于是 Rigify 版一度看起来（12/186、复合 0/42）比交付版好。
   现在施加旋转后比对 `pose_bone.matrix` 与 rest，没变就记 `blocked_by_constraints`，
   报告新增 `poses_blocked` / `blocked_bones` / `named_pose_blocked` 并打印 `BLOCKED_POSES`。
   **这类骨架只能量导出后的 GLB**（约束在导出时已烘焙成 FK），走 `glb/glb_probe.py`。
   修完实测：能摆的 12 次 **12/12 全部超线**，autorig 那版并不更好。评测细节见 `../100-AUTORIG_TRIALS.md`。
8. **NLA track 用 `is` 比较，会把所有动作静音成「假干净」。** `anim/anim_probe.py` 想「只留当前动作那条 track、其余静音」，
   写成 `t is nla_map[act.name]`。但 bpy 集合每次遍历都新建 Python wrapper，同一个底层 track 两次取出的对象 `is` 不相等 →
   这个判断对**每条 track 都成立**，于是全部静音、动作根本不驱动，逐帧读回 rest，整表报 `0.00mm over_gate=0`——
   **「全线通过」的动画读数比失败更难发现**（同第 6/7 类）。修复：按 track **名字**比较（`t.name != nla_map[act.name]`），
   `nla_map` 存 `t.name` 而不是对象。另两处同源修复：`clear_pose` 加 `keep_mode=True`（四元数动画不能强设 `rotation_mode='XYZ'`，
   否则 `rotation_quaternion` 通道当场失效）；`frame_set` 后补 `view_layer.update()`（5.2 后台模式不自动刷 depsgraph）。
   小春 idle/walk 实测：修前三动作恒 0.00mm，修后 **idle 0.63mm（真干净）/ walk 11.78mm（2 条边超 gate，量级=门限边缘非撕裂）**。
   判别口诀：动画读数「整表精确 0.00」是仪表坏了，「小而不等零」才是动得干净。
   **回归实证**（同日）：修后拿芳乃 `.work/fangnai_walk.glb`（旧实验件，非交付版）一试，立刻炸出 47km——
   `DEF-lid.*` 眼皮骨带 -49m 平移的坏通道。旧探针会把它报成 0.00mm「全线通过」；动作闸门存在的意义就是抓这种件。

### 2026-11-27 第三类坑：跨骨架对比必须锁「语义关节」（`--bones`）

`probe_deform` 默认量全部**形变骨**，这条对单一骨架没问题，跨骨架就失效：

- **Auto-Rig Pro 的形变骨是辅助骨。** `arm.l` / `thigh.l` 这些驱动骨 `use_deform=False`，
  真正吃权重的是 `arm_stretch` / `forearm_twist` / `thigh_twist`。默认口径量的是"转辅助骨"，
  不是"抬上臂"——名字对不上，动作语义也不对。
- **Rigify 的 DEF 骨带约束**，在 `.blend` 里转不动（第二类坑），只能量 GLB。

所以加了 `--bones`：显式点名（支持 fnmatch 通配），且允许点名**非形变骨**。
ARP 的语义骨表固化成 `ARP_POSES`（`arm.l` / `forearm.l` / `leg.l` …，必须精确匹配：
`arm` 是 `forearm` 的子串，关键词匹配会串味）。

同一份莲的网格，三套骨架锁 16 根对应关节（shoulder / upper_arm / forearm / hand / thigh / shin / foot / toe ×2）：

| 骨架 | 导出关节 | 单骨失败 | 单骨最坏 | 超线边 |
|---|---|---|---|---|
| 自建 24 骨 | 24 | 56/96 | 93 mm | 1,674 |
| Rigify 31 DEF | 31 | 70/96 | 223 mm | 2,900 |
| ARP 67 DEF | 339 | 34/96 | 128 mm | 586 |

**跨骨架只比单关节，复合姿态只做本骨架纵向对比**：脊柱段数 2 / 7 / 8，每个都转 45° 会沿链累加
（90° / 315° / 360°），`torso_twist` 的 108 / 199 / 466 mm 不是同一件事。
细节与导出代价见 `../100-AUTORIG_TRIALS.md` 第六节。

顺带修掉探针自己的两个 bug（都会让数字错，而且都不报错）：

- `probe_deform.py` 顶部 `sys.path.insert` 多剥了一层目录，插进去的是**仓库根**而不是 `_rigcheck`。
  cwd 恰好是 `_rigcheck` 时能跑，`glb/glb_probe.py` 从别处调用就直接 `ModuleNotFoundError: riglib`。
  改成 `os.path.dirname(os.path.abspath(__file__))`。
- 解除网格父子关系时把 `matrix_world` 清成单位矩阵：莲的 `Lotus_Head` 是 0.46×、`Lotus_Top` 是 0.8×，
  清掉后头被放大 2.17 倍，height 从 1.431 m 变 1.238 m、gate 从 12.9 变 11.1 mm——**闸门线跟着网格漂**。
  正确做法是只解父子、保留世界矩阵。

8. **`parent_type='ARMATURE'` + Armature 修改器 = 双重形变。** 丛雨 `.blend` 里两者并存，
   同一根骨转 45° 顶点被搬两次，最坏值 460.9 mm；把 `parent_type` 改成 `OBJECT` 后立刻变 249.4 mm，
   与 GLB 一致。**这不是资产坏，是量法错**：引擎只有一份形变。现在 `probe_deform` 进门就中和
   （`riglib.neutralize_double_deform`）并打印 `DOUBLE_DEFORM`。
   同一类还有非骨架修改器（`CORRECTIVE_SMOOTH` 等）：glTF 不导出，`.blend` 读数偏乐观，
   进门打印 `NON_EXPORTED_MODIFIERS`。两者都写进报告，交付仍以 `glb/glb_probe.py` 为准。

顺带加的 `action_probe.py`：把每个动作的 slot 名、曲线数、改哪些骨打出来，
用于区分「以为换了动作其实没换」和「动作本身是空的」。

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
| `manifest.py` | 裸 Python | 结果固化成 `asset.json`，status 由事实推导；`--check` 只读审计字段契约（12-05） | <1 s |
| `weight/weight_audit.py` | Blender | 硬分段还是平滑：影响骨数直方图、单骨 100% 占比、包围盒/单位 | 5 s |
| `misbind_audit.py` | Blender | 顶点离其主导骨线段多远（>tol 记为可疑） | 5 s |
| `worst_edges.py` | Blender | 指定骨/轴/角度下最坏的 N 条边、两端各绑什么骨 | 40 s |
| `frame_worst.py` | Blender | 指定动作帧最坏的边 + 该帧哪些骨有非单位变换 | 10 s |
| `pose/pose_check.py` | Blender | 指定帧各骨的世界位置（判断姿态是否离谱） | 8 s |
| `action_probe.py` | Blender | 每个动作的 slot 名、曲线数、改了哪些骨 | 3 s |
| `glb/glb_anim_peek.py` | 裸 Python | 不开 Blender 直接读 GLB 动画通道（确认导出没丢动作） | <1 s |
| `bl_bridge.py` | 裸 Python | 直连 GUI 里插件的 9876：`ping/info/exec/shot`，不依赖 MCP | <1 s |
| `bone/bone_extent.py` | Blender | 每根骨实际占了哪块空间（顶点数 / 离骨轴距离 / 包围盒） | 8 s |
| `binding_sanity.py` | Blender | 现有权重是不是「就近分骨」：主导骨 vs 空间最近骨 | 9 s |
| `component_audit.py` | Blender | 连通块拆分：错绑的点是成片的还是散点 | 12 s |
| `paint_by_bone.py` | Blender | 按主导骨上色，正交渲染四视图（看领地要看图） | 6 s |
| `geodesic_bind.py` | Blender | 测地线分骨 + 孤岛归属 + 接缝平滑，改权重（试验中） | 全景 40 s |
| `pmx/pmx_peek.py` | 裸 Python | 不开 Blender 读 PMX（MMD）：面/骨/表情/物理/权重类型分布 | 197 个 14 s，184 个读通 |
| `pmx/pmx_roundtrip.py` | Blender + mmd_tools | PMX 导入 → GLB 导出，量往返丢了什么 | 26k 面 10 s，303k 面 2 min |
| `arp_trial.py` | Blender + Auto-Rig Pro | 把 ARP 整套人形骨架套到已交付网格上：摆参考骨 → `match_to_rig` → `bind_to_rig` → GLB | 75k 顶点 21 s |
| `arp_graft.py` | Blender + Auto-Rig Pro | 把 ARP 算好的权重**接回自建 24 骨**（骨段采样投票映射，不换骨架），导出 24 joint 的 GLB | 75k 顶点 5 s |
| `graft_summary.py` | 裸 Python | 把自建 / Rigify / ARP / graft 四个版本按同一口径并成一张表 | <1 s |
| `arp_headless_patch.py` | 裸 Python | 给 ARP 打两处只影响 `-b` 的补丁（import 期 RestrictedContext、append 期没有 space_data） | <1 s |
| `seam/seam_slip.py` | Blender | **第五条**：摆骨后接缝两侧的位移差（边长增量测不到的硬分段滑移） | 100k 顶点 12 姿态 40 s |
| `pose/pose_edge_by_obj.py` | Blender | 摆一根骨，按物体拆最坏边长增量 + 接缝错位，定位到具体网格 | 40 网格 15 s |
| `pose/pose_render.py` | Blender | 按动作帧正交渲前/后/右三视图（形变前后对比用） | 2 s/张 |
| `legacy/expr_render.py` | Blender | 拨资产自带的控制器属性渲图，`--face` 出头部特写 | 5 s/张 |
| `obj_peek.py` | 裸 Python | 不开 Blender 读 OBJ：四边面占比/连通块/边界边/非流形/UV/重合顶点，并模拟焊 0.1 mm 后的结果 | 35k 顶点 3 s |
| `mesh/mesh_render.py` | Blender | 导入 OBJ/GLB 正交渲多视角（workbench + cavity），`--weld` 焊前焊后对比、`--box` 局部取景 | 4 views 8 s |

## 智能网格 OBJ 体检（2026-11-28）

智能网格（quad remesh）输出进来时先跑这两个，不要直接开 Blender 手动看：

```powershell
python _rigcheck\obj_peek.py 千恋万花-朝武芳乃\朝武芳乃-v1.obj --json _rigcheck\reports\ch_honami_obj_peek.json
blender -b --factory-startup -P _rigcheck\mesh/mesh_render.py -- --in 千恋万花-朝武芳乃\朝武芳乃-v1.obj ^
    --outdir D:\GameDev\assets-3d-model\_rigcheck\reports\honami --tag v1 --views front,q34
```

`朝武芳乃-v1..v4`（身高 1.000 m、Y 轴朝上、4.8–5.2 万三角）实测：**929–1,073 个连通块不是碎成一千片，是没焊**——
按距离合并 0.1 mm 后变 41–56 块、边界边 1.76–2.04 万 → 2.7–5.1 千（−86%），重合顶点 6.6–8.2k 正好对上这个量级。
焊前焊后肉眼无差（重合顶点位置相同、法线自带），**别被观感骗过去**：观感没问题，绑起来才裂。
其余：零 UV、零材质（`mtllib` 指向的 `.mtl` 一个都不在）、绕向冲突边 71–228、焊后非流形 250–879。
完整读数与修复顺序见 `docs/400-honami_obj_health_2026-11-28.md`。

## 备份与校验（不进 git 的那部分）

`_rigcheck/`（脚本）与 `_rigcheck/reports/`（`*.json|png` 读数）各自独立仓；主仓只收 `*.md`。
生成源与参考图字节在资源区仓（clone 即得），交付成品字节挂成品区 GitHub Release（`docs/740`）。
只有 `.blend` 与石山大字节不进任何 git（全量快照会爆，且本地仓库不构成备份），
靠备份盘 + `_rigcheck/reports/backup_manifest.sha256`（清单口径 `.blend/.glb/.fbx/.npz`，既覆盖资源区在库生成源、也覆盖不在任何库的石山/成品大字节；2026-11-28 实测 85 个文件 / 4.3 GB，跳过 `.blend1`、`node_modules`；旧文档写 135 个 / 8.4 GB 是 legacy 清理前的数；2026-11-30 起跳过迁移快照夹——它整夹已退出版本控制，不进清单，`backup_manifest.py`/pwsh 双口径一致，常量单一来源 `rigcheck_util.SNAPSHOT_BACKUP_DIR`）。

```powershell
$root='D:\GameDev\assets-3d-model'
# 重跑清单（约 1 分钟；改了 .blend/.glb 之后跑）
# 推荐直接跑 `python _rigcheck\backup_manifest.py`（同口径、无编码/转义坑，2026-11-28 固）。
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

### 陈旧判据：`STALE_FREEZE` 看 sha256，不只看 mtime（2026-11-29 实测后改）

> ⚠️ **本节判据已被 `docs/194` §二 推翻（2026-12-01）**。现行唯一基准是 `asset.json` 的
> `files.glb_sha/blend_sha` 冻结指纹（`deliver`/`manifest` 随读数一起冻结，`sha_src=freeze`）；
> `backup_manifest.sha256` 因被 `doctor` 全树重算而只能自证，**退为兜底、不作清白依据**。
> 下面「判据（现行）」一行作废，仅留作历史；`copy_only` 判据以 `docs/017-GLOSSARY.md` §五 为准。

`run.py status` 的「重导过没重固化」黄标**一度全是假警**：2026-11-29 18:29–18:30 有一次批量拷贝
把 8 件交付件的 mtime 顶到了固化时间之后，`status` 立刻报 10 条 `STALE_FREEZE`；
但把 `绑定成品/` 的文件逐个 `sha256` 与本清单比对，**8/8 全部一致**——内容一个字节没变，
只是被拷贝过，固化证据仍然成立。

**判据（现行）**：成品 mtime 新于 `asset.json` 的 `generated` **且** sha256 与
`backup_manifest.sha256` 不一致 → 才判 `STALE_FREEZE`（真重导）。
sha256 一致 → 记 `files.<key>.stale = "copy_only"`，**不报警**；
清单里没有这一条（或读不到清单）→ 退回 mtime 判据并标 `stale = "unverified"`。

**为什么这么判**：只看 mtime = 把「被动过」当「被改过」，黄警一多就疲劳，真陈旧反而被淹没；
只看 sha256 = 需要一份可信基线清单，`backup_manifest.sha256` 正好是这个角色（备份与校验两用）。
读数在 `status.json` 的 `files.<key>.stale` 里留痕：`copy_only` / `content_changed` / `unverified`。

## 第三方样本：PMX 合集（184 个，2026-11-27）

`D:\GameDev\【模之屋】泳装-夏装pxm模型合集`（197 个 `.pmx` / 3.8 GB，在资产树外，不进本仓库）。

```powershell
python _rigcheck\pmx/pmx_peek.py --scan "D:\GameDev\【模之屋】泳装-夏装pxm模型合集" --json _rigcheck\reports\pmx_survey.json
```

裸 Python 读 PMX 二进制，不开 Blender，14 s 扫完；184/197 读通（13 个失败里含 3 顶点道具与控制器，
不是人形资产）。分布：

| 指标 | p25 | 中位 | p75 | p90 | max |
|---|---|---|---|---|---|
| 三角面 | 32,575 | 52,137 | 89,550 | 184,419 | 444,412 |
| 骨数 | 217 | 300 | 424 | 526 | 1,059 |
| **面/骨** | 107 | **201** | 330 | 522 | **2,088** |
| 单骨（BDEF1）占比 | 33.1% | 41.5% | 50.5% | 67.6% | 96.1% |
| 表情数 | 35 | 51 | 87 | 114 | 253 |

- 体重类型：BDEF1 42.0% / BDEF2 35.6% / BDEF4 20.6% / SDEF 1.8%；152/184 带刚体物理，181/184 带 IK。
- **只能当预算样本，不能当闸门对照。** 它证明的是入口规格（面/骨 2,088 封顶），不是"这样绑就能动"：
  PMX 的 IK / 付与 / SDEF / 刚体在 glTF 里都不存在，导进来再导出去已经是另一次绑定。
- 归属与授权：模之屋是二次分发，多数禁商用/禁改造发布，只在本机做分布校准，不随交付物走。

踩过的三个坑（写在这里省下一次重推）：全局设置是「1 字节计数 + 定序 byte」而非 type/size/value 三元组；
骨 flag 的 IK 是 **0x0020**（写成 0x0080 后每个 IK 骨少读 20+ 字节，骨名整段乱码）；
表情偏移要按字节算——UV 是 vec4（16 B）、材质是索引 + 113 B、骨是 vec3+vec4（28 B），按 float 个数写会各差一截。

## PMX → GLB 往返实测（2026-11-27，历史做法·路线已停用）

> PMX 路线已停（现行走 Tripo → GLB）。本节是历史实测，命令保留仅为可复现当时的读数，不要当现行操作链。

把「已知良好的商用模型」按我们要交付的路径走一遍，看闸门会怎么说：

```powershell
blender -b --python _rigcheck\pmx/pmx_roundtrip.py -- --pmx x.pmx --blend x.blend --out x.glb
python _rigcheck\run.py deliver --asset rt_x --blend x.blend --glb x.glb --out rt_x.asset.json --poses
```

环境：Blender 5.2.3 + mmd_tools 4.5.13（扩展）。**别加 `--factory-startup`**，它会把扩展一起卸掉，
`bpy.ops.mmd_tools` 整个命名空间消失，报出来只是 "operator not found"。

### 账：一趟往返丢什么（以波塞冬 26k 面 / 301 骨为例）

| 项 | PMX | Blender 里 | GLB 里 | 说明 |
|---|---|---|---|---|
| 三角面 | 26,060 | 26,060 | 26,060 | 无损 |
| 骨 | 301 | 349 | 349 | +48 是 IK 骨/控制器；IK 与「付与」在 glTF 里不存在，退化成静态骨 |
| 表情 | 48 | 47 | 47 | 少 1 个（材质形变） |
| 每顶点骨数 | ≤6 | ≤6（1,296 顶点是 5–6 骨） | **≤4** | glTF 硬限；导出截断后重归一化，权重和仍是 1 但分配已改 |
| 贴图 | 9 张 | 12 张已加载 | **0** | 材质只剩 Principled，贴图节点没建起来（材质环不可信） |

### 对照：商用良好模型在本探针下的样子

数字在 `reports/pmx_roundtrip_vs_ours.json`（按 docs/219 料不进库已出库、不再在库；可重跑复核：`blender -b --python _rigcheck/pmx/pmx_roundtrip.py -- --pmx <样本.pmx> --blend x.blend --out x.glb`，再 `glb/glb_probe.py --poses` 出同口径读数）：

| 样本 | 面/骨 | 单骨失败 | 单骨最坏 | 复合失败/48 | 复合最坏 | 超线边 |
|---|---|---|---|---|---|---|
| 波塞冬 26k/301 | 75 | 510/1806 (28%) | 190 mm | 17 | 411 mm | 355 |
| Violet 8.9k/186 | 39 | 381/1116 (34%) | 45 mm | 27 | 73 mm | 222 |
| 咩栗 52k/330 | 137 | 978/1980 (49%) | 271 mm | 26 | 31 mm | 178 |
| 爱丽丝 303k/204 | 1,223 | 275/1224 (22%) | 23 mm | 15 | 37 mm | 141 |
| *丛雨 1.43M/17* | *84,148* | *96/102 (94%)* | *627 mm* | *48* | *459 mm* | *20,475* |

三条结论：

1. **±45° 这套角度对商用模型同样超线**（单骨 22–49%、复合 15–27%）。9 mm gate 在这个口径下不是
   质量分，是定位器——失败率不能用来判"绑得好不好"，否则所有资产都是 PASS_WITH_LIMITS。
2. **有判别力的是量级**：最坏 mm（商用在几十到四百，丛雨 627）和超线边数（商用 141–355，丛雨 20,475）。
   修复目标可以量化成"超线边回到几百、最坏 mm 回到三位数以内"，而不是"超线数归零"——后者商用模型也做不到。
3. **根因侧的对照在权重类型分布**，不在探针读数：商用 BDEF1（单骨硬占）中位 41.6%，丛雨 95.0%。

## 下一步（按优先级）

- P1（**2026-11-27 新通**）：ARP 权重 `arp_graft.py` 接回自建 24 骨，24 joint / 单骨最坏 46.79 mm / 超线边 390 /
  >2× 线 34（交付版 92.70 / 1,674 / 479）。**没落地**：产物在 `legacy/lian_graft/_graft_lian.{blend,glb}`（2026-12-01 从 `reports/` 迁出，省盘 419MB），
  要不要替换莲的交付版等拍板。同一思路可套到丛雨（`arp_trial.py` 摆参考骨那步按它的 24 骨即可）。
- P1（**权重层已收口，2026-11-27**）：`add_island_bones.py` 补孤岛骨链（17→25 骨）+ `fix_weights.py --pairs` 建三对过渡带，
  Idle 46→35.6→21→**14.2 mm**、Wave 941→784→386→**354 mm**（−62%），Idle 超线边 3623→**322**。
  但撕裂四次挪位（hand.R↔thigh.R→spine↔forearm.R→neck↔upper_arm.R），**证明是骨数/面数问题，不是补哪一对的问题**。
  峰值已进商用区间，超线边数仍差一个数量级。**这条路不再往下试**，读数与复现见 `docs/200-ch_congyu_refit_trials.md` 末两节。
- P0（新）：`deliver` 的形变步改量 GLB（`glb/glb_probe.py` 已通，150k 顶点 8 s），四份 `asset.json` 的形变数字重算
- P2：✅ 已完成（2026-11-27）。`probe_deform.py --poses` 跑命名复合姿态（抬臂/屈肘/握拳/抬腿/屈膝/
  扭腰/转头/步行），多骨同时摆，单独计数（`named_pose_runs`/`named_pose_failed`），不混进 `failed_poses`。
  丛雨实测：步行 253–271 mm/4 骨、扭腰 461 mm/2 骨，均比单骨扫描更爆，印证解读注意 #3。
  （2026-11-27 修掉双重形变后的读数；修前是 475/820，旧数字别再引用。）
  关键词已适配 Rigify（`upper_arm`）、Mixamo（`upperarm`）、MMD（`腕`/`ひじ`/`上半身`，走精确名）三套命名。
- P0（新，2026-11-27 ARP 实测顺带查出）：**每顶点影响数 >4 的顶点占比没有被任何闸门记录**。
  交付版莲 `.blend` 里 50.4%（37,704/74,862 顶点是 5–6 骨），导出时被 glTF 静默截到 4 并重归一化，
  `glb_gate` 看 GLB 只能 PASS。建议在 `deliver` 里读 `.blend` 的直方图，把 `gt4_pct` 写进 `asset.json`。
- P3：接入 Godot 无头导入，断言「GLB → 节点树里有 Skeleton3D 且带动画」
- P4：✅ 已完成（2026-11-27）。`asset.json` 与文档已进根目录 git 仓库（白名单只收 `*.md` + `asset.json`）；
  二进制不进库，靠备份清单哈希，权重改动仍靠同一探针出 diff。
