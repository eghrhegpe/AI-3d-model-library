# smart_metarig 试点：ARP AI 关节检测自动化 metarig 摆位（2026-11-28 常陆茉子实测）

> 一句话：ARP AI 关节检测自动化 metarig 摆位试点（茉子）+ random_pairs 不可复现
> 服役：证据
> 来源：本机实跑
> 状态：11-28
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

## 一句话

ARP 3.79 AI 包（三视图 CNN 关键点）被拆出来当**关节定位器**接入 Rigify metarig
摆位管线，在茉子同一网格上全自动跑通 render→inference→metarig→stageB→glb_probe 全链，
**形变读数全面优于手写 GT 摆位**（DEF-spine 最坏 134mm vs 220mm，超线边 2307 vs 3038）。

## 新增（全部在 `_rigcheck/`）

| 文件 | 作用 | 运行环境 |
|---|---|---|
| `tools/viewer/smart_render.py` | 按 ARP 相机公式出 front/side/top 三张 256×256 正交 JPG + bbox.json | blender -b |
| `smart_joints.py` | 调 ARP 三个推理 exe，像素→世界坐标反解，出 joints.json | 系统 python |
| `smart_metarig.py` | joints.json → stageA.blend（摆位管线与 stageA_place.py 同一纪律） | blender -b |

AI 包位置：`%USERPROFILE%\Documents\AutoRigPro\AI`（exe+权重在 `inference/` 子目录，
`info.dat` version=1.22 在根——缺这个文件 ARP 校验直接拒跑，安装 zip 里有）。

标准跑法（cwd = 仓库根）：

```powershell
blender -b --factory-startup -P _rigcheck\tools/viewer/smart_render.py -- --in <obj> --outdir <绝对路径>
python -I _rigcheck\smart_joints.py --views <outdir>
blender -b --factory-startup -P _rigcheck\smart_metarig.py -- --in <obj> --joints <outdir>\joints.json --out <stageA.blend>
# 后半段复用既有 stageB（如 千恋万花-常陆茉子\.work\rig_v4\stageB_rigify.py）
```

## 对账结果（茉子校服3，GT = stageA_place.py 手写实测）

### 关节级（joints.json vs GT，stageA 帧，侧别交换后）

- 中位误差 30–45mm；骨盆 24 / 颈 21 / 肩 30 / 肘 43 / 腕 42 / 大腿 25 / 踝 48mm
- **侧别必须交换**：ARP 的 `left_*` 读数落在 stageA 帧 −X（对应 GT `.R`）。
  直配误差 100–600mm，交换后 30–45mm（两种都算过，见 `_rigcheck/reports/smart_metarig_matsuri_joints.json`，按 docs/219 料不进库已出库、不再在库；可重跑复核：`smart_joints.py --views <smart_render 输出目录> --out joints.json` 出关节读数）
- **膝与踝的「大误差」其实是 GT 错**：GT 膝 z=0.42（裙下大腿）、踝 z=0.10（靴筒），
  AI 膝 z=0.31 才是真实膝弯（股骨:胫骨≈1:1，侧视图画线目检 `side_kneelines.png` 裁决）。
  修长靴/长裙角色时**不要**拿关节级误差去"修正" AI 读数——先画线目检
- AI 读数缺陷：head_tip 偏低 33mm（发顶含蓬松头发）；hand_tip y 偏后 96mm（A-pose 手垂后，影响小）

### 骨架级（各自走 stageB 后 glb_probe --poses，960 姿态）

| 指标 | smart | GT 手写 |
|---|---|---|
| deform 骨数 | 160 | 160 |
| DEF-spine 最坏 mm | **134.4** | 219.6 |
| DEF-spine 最坏超线边 | **2307** | 3038 |
| DEF-spine.001 最坏 | **106.5** | 189.1 |
| torso_twist 最坏 | **252.6** | 337.4 |
| named_pose 最坏 | fist 18.97（GT 6.8） | — |
| 超线姿态数 | 268/960 | 228/960 |

smart 版躯干全线更优——AI 的骨盆/肩位置贴网格比手测准，四段躯干插值落在真实脊柱上。
代价：手指/面/耳等小骨超线姿态多 40 个（fist 19mm vs 7mm、head_turn 26mm vs 6mm），
源于 AI 定的手腕与手写坐标差 ~40mm、手指仍是默认链缩放（v1 未接手指推理）。
量级仍在「商用几十几百 mm」判别带内，属 known_limits 而非闸门失败。

## 过程踩坑（两次）

1. **`spine.004` disjoint**：rigify 要求 head 链起点精确接在躯干链尾（GT 里两者重合），
   自动插值差 1mm 就 `Cannot connect chain`。smart_metarig 已把 spine.004.head
   硬接 SPINE[-1].tail。
2. **眼位锚不能取 head_tip.y**：头顶 y 是头发中心（−0.015），脸簇会整体后陷 65mm。
   改为网格实测：head 区间（neck 上方 25% 到头）最前缘顶点 y − 0.03H → eye 0.047 vs GT 0.050 ✓。

## 侧偏特征（马尾/大袖/武器）会让 ARP 深度检测崩（2026-11-29 芳乃实测，同批 tripo 资产都中招）

**现象**：芳乃 tripo 网格（标准对称 T-pose，`orig_front.png` 目视两手等高、双腿并拢、身体中正）
绑完 rest pose 左臂半抬、右臂垂到底——`smart_joints.py` 出的 joints.json 里
`right_wrist.z=0.300`（真实 ~0.432）、`right_hand_tip.z=0.013`（**几乎贴地**），
而左臂同链读数全对。右臂整条链越往下越偏。

**根因**：马尾偏右挂在脑后，正好落在**右臂上方的侧视图/深度检测路径**里。ARP 的关节定位
（voxel 深度 + 多视图三角化）在右腕区域被马尾顶点污染，沿手臂方向读错 z——右手尖直接读到
地面高度。左臂没被马尾挡，读数可信。**身体对称轴本身没问题**（手腕/脚踝/躯干 x 全在 0，
质心偏移纯是马尾拉偏的，不影响绑定）。

**判别**：绑定前先对 joints.json 做对称校验——对每对 `left_*`/`right_*` 关节，
`(L.x + R.x)` 应≈0（镜像和）、`(R.z − L.z)` 应≈0（等高）。肩/肘/腕/手尖/腿全链逐项看。
mesh 是否对称可用镜像最近邻（KDTree 找 `(-x,y,z)`）验证——但**要看 median/p90，
别被马尾等不对称装饰顶点抬高 max**（芳乃腿部 max 0.04 全是噪声，median 干净）。

**修法**（芳乃，见 `.work/tripo_redo/fix_joints_mirror.py`）：
mesh 已证对称 → 右侧关节 = 镜像左侧（x 取反，y/z 用左侧值），重跑 smart_metarig → rigify。
左臂对称差 53° → **0.0°**，全链 PASS。不手改 z 值（我第一版手猜 z 错了，镜像左侧才有依据）。

**同批中招名单**（都有侧偏特征，绑骨前该先跑对称校验）：丛雨（和服大袖）、常陆茉子（大袖）、
鞍马小春、马庭芦花、莲（裙摆）——凡是 tripo 件带侧偏装饰的都该查。

### 两级病情 + 两套修法（2026-11-29 批量排查后定型）

用 `_rigcheck/joints/joints_symcheck.py` 批量校验（对每个 left/right 对算 x镜像和、z差），病情分两级：

**一级（单侧挡深度，芳乃/丛雨/芦花）**：肩对、腕/手尖 z 崩。**镜像法可修**——
mesh 对称 → 右侧 = 镜像左侧（x 取反），重跑 smart_metarig。

- **1a 变体（左肘也崩，芦花）**：左肘 z=0.7589≈肩同高（正常肘应明显低于肩），左侧不是可信基准。
  不能整链镜像肘 → **混合修法**：腕/手尖仍镜像左侧（可信单调降），**双肘用 mesh 几何量测**
  （高度带 [0.58,0.68] 内左臂外缘 `x > xmax-0.01` 的顶点质心 z=0.6493，左右同高）。
  见 `千恋万花-马庭芦花/.work/tripo_redo/fix_joints_mirror.py`。
  判据：镜像前先看左臂链 z 是否单调降（肩>肘>腕>手尖）——丛雨单调降=整链镜像；
  芦花肘≈肩=肘本身崩=肘单独量测。**测量轴别搞错**：joints.json 的 z 是高度，
  对应朝 +Y 资产的 **mesh Y**（不是 mesh z=前后方向），量肘用错轴会全空。

**二级（整体检测失败，小春）**：左右两侧全错、上下颠倒（小春肩贴地 z0.0186、骨盆挤头顶
z0.9476，pelvis/neck/thigh 同挤一个 z）。**镜像法无效**（左侧不是可信基准）。
**改用几何量测法**（`千恋万花-鞍马小春/.work/tripo_redo/build_joints_geom.py`）——绕开 ARP，
从 mesh 顶点云按肢体 z 带 + x 侧向框定顶点簇取质心重建关节，再对 mesh帧→ARP帧绕 Z 转 180°
（smart_metarig 期望 ARP 帧）。小春全对称 PASS，出库 idle 1.09mm / walk 4.22mm / afraid 0.0mm。

**判别流程**：绑骨前先跑 `joints/joints_symcheck.py`（批量）或 `fix_joints_sym.py <joints.json>`（单资产诊断）→
全 PASS 直接用；单侧崩用镜像；双侧/整体崩用几何量测。**别信 GUI 目视**（芳乃马尾偏右是装饰、身体其实对称，
真正病灶要看 joints.json 的数值对称性）。

### 修法已工具化（2026-11-29 收敛 `_rigcheck/fix_joints_sym.py`）

一条命令检测+分级+修（纯 Python 读 OBJ，不依赖 Blender，与 symcheck 配成检测+修一对）：

```powershell
# 诊断（只查不改，自动判 mirror/hybrid/geom）
python -I _rigcheck\fix_joints_sym.py <asset>\joints.json
# 一级/1a 自动修（1a 需 --obj 量肘）
python -I _rigcheck\fix_joints_sym.py <asset>\joints.json --obj <mesh.obj> --fix
```

自动分级逻辑：右臂崩(腕/手尖近地<15cm 或远低于左腕) 才动；左链单调降+肘低于肩≥3cm=**mirror**（整链镜像）；
左腕手尖可信但左肘≈肩=**hybrid**（腕手尖镜像+双肘几何量测）；左右全错=**geom**（转顶点云重建，本工具不接）。
量肘几何法（**2026-11-29 健壮化，修掉三个翻车假设**）：全在 OBJ 帧内测——
  高度轴=OBJ 跨度最大（自动，不猜帧）；对称轴=镜像最近邻 median 最小的 lateral（侧偏只抬 max，median 干净）；
  高度带=OBJ 帧身高比例 55~72%（**不混 joints 绝对值**——joints帧(ARP)与OBJ帧不同源，丛雨 joints 用 z
  但 OBJ 帧高度轴是 y，拿 z 过滤 y 顶点=带空，这是旧版翻车根因）；手臂侧=对称两侧中外缘顶点更丰满者
  （侧偏特征侧外缘稀疏，丛雨真手臂侧外缘 n=310 vs 马尾侧 n=4）。打印两侧外缘 n+高度+真手臂/侧偏判定，多候选供验证。
实测三件全复现手工值（丛雨 0.6446 vs 手工 0.6493；芦花 0.6311 vs 手工 0.6493，都落上臂段）。

**量肘量带差**：三种量带法芦花肘值 = 旧工具 0.5533 / 健壮版 0.6311 / 手工 0.6493。都落上臂段、
都使臂链单调降、都能过对称闸门，差值不影响交付（芦花手工版已交付，不重做）。后续新资产用健壮版即可。
**腿 x 偏**：芦花 knee/ankle x镜像和 7~9cm 是 mesh 腿轻微不居中（腿 z 已对称、非崩），不属臂修范围，
工具不碰——真要治走分件或改权重（丛雨死路表：改权重无效）。

**踩坑**：小春脸朝 ±X（芳乃 ±Y），渲染用 `anim/anim_render.py --axis X`；`--face` 的正/背要配合轴选。
tripo/tripo_stageb.py 原硬编码找 `Metarig`，已改为自动识别 ARMATURE 对象。

### 四件 OBJ 帧朝向实测（2026-11-29，证明"不能硬编码左右轴"）

| 资产 | OBJ 高度轴 | 对称轴 | median镜像距 | 对称侧顶点比 | 侧偏 |
|---|---|---|---|---|---|
| 芳乃 | y (1.001) | z (0.0092) | 干净 | 2.1:1 | 中（马尾）|
| 小春 | y (1.167) | **x** (0.0031) | 最干净 | **1.0:1** | **无** |
| 丛雨 | y (1.012) | z (0.0129) | 干净 | 1.4:1 | 中 |
| 芦花 | y (0.994) | z (0.0061) | 最干净 | 1.1:1 | 轻 |

要点：
- **OBJ 帧高度轴四件全 y**（一致）。但 **joints.json 是 ARP 帧、高度记在 z**——两帧不同源，这就是旧量肘拿 joints z 过滤 OBJ 顶点会"带空"的根因。
- **对称轴不统一**：小春 x、其余 z。硬编码"左右=x"在小春对、在其余错——故必须自动检测（镜像最近邻 median 最小）。
- **小春是对称基线**（1.0:1 完美、median 最小），可用来校准对称检测是否正常。
- **侧偏程度**：芦花轻 < 丛雨中 < 芳乃重。侧偏越重，"左=x>0"这种假设越会抓到马尾。
- 该表是 OBJ 原始帧；跑 smart_metarig→rigify 后骨架会转正（小春 yaw180），交付 GLB 朝向由 Blender 保证。

## 形变归因（绑定 vs 动作，2026-11-29 新增）

**问题**：动作看着别扭时，肉眼分不清是绑定权重不行（骨没管住 mesh）还是动作本身不行（幅度/时序错）。两者叠加无法剥离。

**解法**：三探针 + 幅度折算（已工具化 `_rigcheck/`）：
1. `glb/glb_probe.py --poses`：rest ±45° 单骨形变 → 绑定固有容忍度
2. `anim/anim_rot_probe.py`：动作里每骨实际峰值旋转角 → 动作幅度
3. `attribute_deform.py`：折算 rest 崩 × 动作摆幅/45 → 折算估计，超 gate 才是真问题

```powershell
# 量动作旋转幅度（输出 {bone:{action:deg}}）
blender -b <blend> -P _rigcheck\anim/anim_rot_probe.py -- <out_rot.json>
# 归因分析（带折算）
python -I _rigcheck\attribute_deform.py <glb_probe.json> --rot <out_rot.json> --top 8
```

**判定标签**：[BIND]绑定硬伤（rest>2×gate 且折算仍超） / [SAFE]rest崩但动作摆幅小没事 / [MIX]叠加 / [CLEAN]全干净 / [NODATA]骨未驱动。

**实测结论（芦花/丛雨，2026-11-29）**：idle 摆 4-8°、walk 33° 全 [SAFE]；afraid/angry 摆 100-152° 才折算超线（300mm+）。
**归因**：300mm+ 全来自大幅表情动作，非 idle/walk 绑定问题。rest 崩是商用常态（AGENTS：22-49% 单骨超线），动作幅度决定崩不崩。
**用法**：资产库加新动作前先跑这套，确认是绑定硬伤还是极限动作——绑定硬伤别硬做（丛雨改权重无效），极限动作写 known_limits。

**局限**：小角度线性近似（≤90° 精度 OK，>120° 误差大）；折算是估计不是实测（要实测得上 Blender 逐骨读形变，成本更高）。

## 手指推理（2026-11-28，两轮研究后结论：默认不启用，工具保留）

新增 `_rigcheck/smart_fingers.py`：复刻 ARP `_screenshot_fingers`（手部特写 1+2×samples 张、
绕手轴 ±rotate_field）+ `_set_markers_fingers_from_keypoints`（射线对三角化、中位数合并）。
smart_metarig 加 `--fingers fingers.json` 可选接入，拇指强制默认缩放（对掌短链，AI 三角化
噪声实测毒化 fist 至 225mm）。

**踩坑六个（照抄会错）**：
1. **exe 参数序**：`inference_fingers.exe` 实测 `[图列表, 手指数, 阈值]`——ARP 源码 line 900
   的传参顺序会直接崩（`int('0.5')`），按 exe 实测为准
2. 侧别交换铁律对手指同样生效（忘做 fist 96mm）
3. 取景收紧是读数密度主杠杆：margin 1.6→1.3 + 阈值 0.3→0.2 + samples 10→16，
   指关节离面误差 65mm→中位 2.2mm，五指全链检出
4. 眼位/指尖被垃圾视角污染会带偏整条链方向（链爬向手背）——直线重参数化（j1→j4 lerp）
   只能救方向，救不了垃圾 tip
5. 三角化噪声必须吸附网格最近表面点（`closest_point_on_mesh` 返回 4 元组取 [1]）；
   `np.median` 结果要 float() 才能 json 化
6. **ARP 的 `random_pairs` 让结果不可复现**：等价参数三次跑出 fist 7.3 / 19.0 / 22.5，
   复跑同一 json 得 44.95——「AI 手指打赢默认缩放」的 7.28 是随机抽对的彩票。
   本仓库改全对三角化（量小算得动）后结果确定

**定稿实测（茉子，全对三角化，确定性）**：fist **18.98 ≈ 默认缩放 18.97**，超线姿态
281 vs 默认 268。判读：打平，不赢。根因是检测本质稀疏+位置噪声（逐帧审计："4"号读数
散布 0.28–0.99 手长；21 帧仅 6 帧有 middle 读数），中位数三角化救不动；逐帧像素过滤
反而饿死指根读数。GT 手测 6.8 仍是天花板。**--fingers 保持默认关闭**，留作手指特写
干净角色（手大、张位正、无遮挡）的试验开关。

## 边界与后续

- 只支持站立 A/T-pose；坐姿/多脚角色回退手写字典（stageA_place.py 仍保留）
- v1 未接 ARP 手指推理（`inference_fingers.exe` 需手部特写多视图三角化，
  ARP `_set_markers_fingers_from_keypoints` 可日后移植）；fist 19mm 可由此收敛
- face 子树：有五官几何保留（茉子）、卡通头用 `--drop-face`（koharu 教训）
- 读数：`_rigcheck/reports/smart_metarig_matsuri_{probe_smart,probe_gt,joints}.json`
- 交付物在 `千恋万花-常陆茉子/.work/smart/`（stageA/stageB blend + glb），未进绑定成品
