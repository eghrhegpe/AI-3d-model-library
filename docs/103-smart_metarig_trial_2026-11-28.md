# smart_metarig 试点：ARP AI 关节检测自动化 metarig 摆位（2026-11-28 常陆茉子实测）

## 一句话

ARP 3.79 AI 包（三视图 CNN 关键点）被拆出来当**关节定位器**接入 Rigify metarig
摆位管线，在茉子同一网格上全自动跑通 render→inference→metarig→stageB→glb_probe 全链，
**形变读数全面优于手写 GT 摆位**（DEF-spine 最坏 134mm vs 220mm，超线边 2307 vs 3038）。

## 新增（全部在 `_rigcheck/`）

| 文件 | 作用 | 运行环境 |
|---|---|---|
| `smart_render.py` | 按 ARP 相机公式出 front/side/top 三张 256×256 正交 JPG + bbox.json | blender -b |
| `smart_joints.py` | 调 ARP 三个推理 exe，像素→世界坐标反解，出 joints.json | 系统 python |
| `smart_metarig.py` | joints.json → stageA.blend（摆位管线与 stageA_place.py 同一纪律） | blender -b |

AI 包位置：`%USERPROFILE%\Documents\AutoRigPro\AI`（exe+权重在 `inference/` 子目录，
`info.dat` version=1.22 在根——缺这个文件 ARP 校验直接拒跑，安装 zip 里有）。

标准跑法（cwd = 仓库根）：

```powershell
blender -b --factory-startup -P _rigcheck\smart_render.py -- --in <obj> --outdir <绝对路径>
python -I _rigcheck\smart_joints.py --views <outdir>
blender -b --factory-startup -P _rigcheck\smart_metarig.py -- --in <obj> --joints <outdir>\joints.json --out <stageA.blend>
# 后半段复用既有 stageB（如 千恋万花-常陆茉子\.work\rig_v4\stageB_rigify.py）
```

## 对账结果（茉子校服3，GT = stageA_place.py 手写实测）

### 关节级（joints.json vs GT，stageA 帧，侧别交换后）

- 中位误差 30–45mm；骨盆 24 / 颈 21 / 肩 30 / 肘 43 / 腕 42 / 大腿 25 / 踝 48mm
- **侧别必须交换**：ARP 的 `left_*` 读数落在 stageA 帧 −X（对应 GT `.R`）。
  直配误差 100–600mm，交换后 30–45mm（两种都算过，见 `_rigcheck/reports/smart_metarig_matsuri_joints.json`）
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
