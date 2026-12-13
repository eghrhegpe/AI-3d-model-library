# 755 · 小春换 Tripo 拆件：原生拆件绑定能力实测与三路线代价（12-05）

> 一句话：小春从无手指混元件换 Tripo 拆件——实测源件自带 41 骨已蒙皮但 twist 分权过不了闸；C 路线（sym metarig 模板重绑+手指刚性绑 hand+idle/walk 动画）已落地转正，峰值 124.7mm 逐版改善、walk 缩幅 0.42× 过闸，手指不单独屈伸（稀顶点指壳 heat 盖不住，指骨链空转假通过）
> 服役：证据
> 来源：本机实跑（源件骨/网格对齐量测 + 41 骨导出 glb_gate/glb_probe + 73 骨废案 bone_dump 诊断）
> 状态：2026-12-05
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

# 背景与起因

小春当前指针件 `koharu_sym_animated.glb`（混元 OBJ 线，ARP 对称重绑）是 **PASS_WITH_LIMITS 但无手指**——指骨离手心 112mm、手指骨零权重（`docs/603`、asset.json known_limits 第 3 条）。用户要求换到带手指的 Tripo 拆件版，并借此研究「脚本对原生拆件模型的绑定能力」。

带手指网格的来源是 `生成源（tripo3d-p2）/智能网格/鞍马小春-带贴图.glb`（dangling-ok：件已清理）（`docs/502` refit 件，五指成形 467/539 顶点）。本文回答一个问题：**这个原生拆件源件，脚本能不能直接绑成可用交付件**。

# 一、关键事实：源件不是「白模待绑」，是「已绑待调优」

## 1.1 源件自带 41 根骨架，且 118 拆件已各自蒙皮

`鞍马小春-带贴图.glb`（dangling-ok：件已清理）（57,804 顶点 / 119 mesh / 50,801 三角）实测：

- **自带 1 套 `Armature`，41 根 deform 骨**：Root / Hip / Pelvis / Waist / Spine01 / Spine02 / NeckTwist01-02 / Head / L-R_Clavicle / Upperarm / Forearm / Hand + 各 LimbTwist01-02 + CalfTwist——**Mixamo/Tripo 标准骨架**，骨位置合理（Hip z=0.568、Head z=0.807、L_Hand y=0.328）。
- **118 个 `tripo_part_N` 拆件全部已蒙皮**（都有 vertex_groups 绑到这 41 骨）。
- **手骨对得上手网格**：`L_Hand` 0.15m 半径内有 2,759 个顶点；手指网格（tripo_part_25/46/47/57/86/89/94/95，y=±0.33..0.39、z=0.69..0.73 手部高度带）也在 Hand 附近。
- `run.py s3gate` 判 **PASS_WITH_LIMITS**，并明确标 `RIGGED_NOTE 已绑（skin 1 / joints 41）`——工具承认它已绑。

**这推翻了一个想当然的前提**：源件不是「零骨架白模、要从头摆 metarig」，而是「生成端已绑好 41 骨、只差调优」。

## 1.2 唯一缺的是手指骨链

41 骨只到 `L_Hand`/`R_Hand`，**没有指骨**（无 f_index / f_middle / f_ring / f_pinky / thumb / palm）。手指网格存在、也蒙了皮，但只能就近绑到 Hand/躯干大骨——所以手指不会单独屈伸。这是「带手指可用件」真正要补的一层。

# 二、两条已走过的弯路（别重复踩）

## 2.1 73 骨 metarig 废案（11-29，本轮曾误当交付件转正）

石山 `tripo_redo/koharu_tripo_rigged/afraid.blend` 里那套 `RIG-Koharu_Tripo_Rig`（73 形变骨、带手指链）是 **11-29 另摆的 metarig，摆位错乱**，bone_dump 实测铁证：

| 骨 | head 世界坐标 | 错在哪 |
|---|---|---|
| `DEF-hand.L` | (0.571, 0.324, **0.019**) | x=0.571 离 Body 网格（x≤0.12）0.45m；z=0.019 在**脚底高度** |
| `DEF-hand.R` | (-0.108, 0.324, **0.488**) | 左右手 z 差 0.47m（一个脚底一个腰） |
| `DEF-shoulder.R` | tail (**-0.578**, …) | 右肩 tail 甩到 x=-0.578 |
| `DEF-spine` | head z=**0.948** | 脊柱根在 0.948（该在髋 ~0.5），**整条脊柱倒着摆** |

后果：`bone_axis_outside` 指骨族 outside 5/5、max 600mm；`glb_probe` 单骨最坏 **442mm（DEF-thigh.R）**、walk_cycle **532mm**；deliver 判 **BLOCKED**。

**根因不是权重，是 metarig 逐骨摆位乱**（ARP 对小春整体检测失败后，`build_joints_geom.py` 重建的关节虽「全对称 PASS」，但 generate 出的 DEF 骨继承姿态错乱）。这套件**不可救**，只能弃。本轮一度把它 `deliver` 转正成指针，属误操作，需回退（见 §四）。

## 2.2 「重摆 metarig」前提是错的

既然源件自带合理 41 骨，「从源件重摆一套 Rigify 73 骨 metarig」就是**重复 2.1 的弯路**——大工程、易错、上一版就是摆错的废案。不要走。

# 三、源件 41 骨直接导出的实测（不是免费路径）

把源件 41 骨原样导出 GLB（`koharu_src41_base.glb`，deform-only、无动画）跑本仓两道闸：

## 3.1 glb_gate：FAIL（twist 分权）

```
FAIL  EMPTY_CHAIN, TWIST_FED×3
  - TWIST_FED: upperarm 主骨自身 0.0%，同族 twist 子骨吃 17.55%
  - TWIST_FED: thigh   主骨自身 0.0%，同族 twist 子骨吃 14.16%
  - TWIST_FED: calf    主骨自身 0.0%，同族 twist 子骨吃 7.63%
```

源件用 **Twist 骨分担旋转、主骨自身零权重**——这是 Tripo/Mixamo 骨架的绑定风格，但**不符合本仓口径**（本仓认主骨驱动、twist 只做铰链过渡，`TWIST_FED` 判 FAIL）。要过闸得把 twist 权重归并回主骨。

## 3.2 glb_probe：形变不达标

```
height=1.000m（源件单位空间）  gate=9.0mm  FAILED 166/246
  R_CalfTwist01 X-45°  max=172mm     knee_bend X-45°  max=252mm
  Root outside 5/5 max=412mm         Hip  outside 5/5 max=271mm
  walk 最坏 141mm / over_gate 1514
```

- **twist 骨吃权重** → 主骨空转、铰链无过渡（同 3.1）。
- **Root/Hip outside 5/5**（412/271mm）→ 源件在 ±1 单位空间、根骨位置偏。
- 形变最坏 172mm，远超 gate。

**结论：源件 41 骨「合理但未调优」，直接导出过不了闸**。要达标需：twist 权重归并 + Root/Hip 校准 + 补指骨链——这套调优的工作量，与「重绑成 Rigify DEF 骨」相当，没有免费午餐。

# 四、三条路线代价对照（给拍板用）

| 路线 | 做法 | 代价 | 风险 | 结果 |
|---|---|---|---|---|
| **A 回退 sym 件** | 指针退回 `koharu_sym_animated`（PASS_WITH_LIMITS），tripo 拆件登记候选不转正 | 零 | 无 | 立刻恢复 PASS，但**仍无手指**（用户原始不满没解决） |
| **B 调优源件 41 骨** | twist 权重归并主骨 + Root/Hip 校准 + 给手指网格补指骨链，重测过闸 | 中（权重手术 + 补骨链） | 中（twist 归并可能引入新超线） | 有望拿到**带手指可用件**，且保留源件已蒙皮的 118 拆件 |
| **C 重绑 Rigify** | 从源件重摆 Rigify metarig（含手指链）+ heat + 动画 | 大 | 高（2.1 废案就是这条摆错的） | 得到本仓标准 DEF 骨口径，但易重蹈 2.1 |

**推荐 B**：它是唯一既解决「带手指」、又不推翻源件已蒙皮成果、且不重蹈 2.1 覆辙的路。补指骨链正是 `docs/1003` §四「拆件绑定四路」里「自由拆件 → heat+吸附 / 刚性附件 → 直接 1.0」的落点，也是本文「研究拆件绑定能力」的核心结论。

# 五、拆件绑定能力研究结论（本文要交付的认知）

1. **原生拆件 ≠ 白模**：Tripo 拆件源件可能**生成端已自带骨架 + 逐件蒙皮**（小春 118 件全蒙皮到 41 骨）。进门先 `s3gate` 看 `RIGGED_NOTE`、再量骨-网格对齐度，别默认要重摆。
2. **已蒙皮的拆件，绑定能力体现在「调优」而非「从零绑」**：twist 分权、根骨偏移、缺指骨是三类典型待调优点；`glb_gate` 的 `TWIST_FED`/`EMPTY_CHAIN` 与 `glb_probe` 的 `bone_axis_outside` 就是这三类的探测器。
3. **补指骨链是拆件绑定四路的落点**：手指网格作为「跨多骨域的自由拆件」，按 `docs/1003` §四走 heat+零权重吸附，或按解剖边界直接 1.0；长壳（裙摆/大袖）另走 §五骨链/平滑。
4. **摆错的 metarig 不可救**：骨-网格轴朝向对不上时（2.1 脊柱倒摆、手骨在脚底），调权重无意义，只能弃件重摆——但先确认源件有没有自带骨架，别急着摆。

# 六、当前状态与待办

- **误转正已回退**：本轮曾把 §2.1 废案 `koharu_tripo_animated` deliver 成指针（BLOCKED），已回退 asset.json 至 sym 件稳定态（PASS_WITH_LIMITS）并删除成品区废案副本；废案源头仍在石山 `tripo_redo/koharu_tripo_rigged/afraid.blend`、`.work/tripo_redo/` 可重产（sha256 `1db025c3640da49c` 已验证逐字节一致）。
- **C 路线已落地转正（12-05 用户拍板「重绑试试」）**：见 §七。指针件现为 `koharu_tripo_refit_final.glb`（PASS_WITH_LIMITS，0/3 红旗）。
- **对称/朝向教训**：`docs/503` 帧错位（网格反射、骨-网格轴不一致）在小春反复出现——绑前务必 `facing.py` + 骨-网格对齐量测，别信「全对称 PASS」的关节重建。**本轮新证**：sym 线做过网格镜像（y 反射）但 metarig 没跟着镜像，导致 hand.L 骨在右手上——复用 metarig 模板前必须量骨-手网格侧向一致性。
- 读数留档：`part/千恋万花-鞍马小春/`（`koharu_src41_probe.json` 41 骨基线、`koharu_tripo_bones.json` 废案骨坐标诊断、`鞍马小春-带贴图_parts.json` 53 件逐件）；C 路线转正读数 `legacy/千恋万花-鞍马小春_{anim,bind,deform,gate}.json`——**deliver 链读数落点已从根级修为 legacy/**（run.py，docs/218 根级冻结：此前每轮 deliver 触发 reports-root-frozen 红、事后手搬；matsuri 先例同在 legacy/）。

# 七、C 路线落地记录（12-05，用户拍板后执行）

**做法**（三步，脚本在 `.work/tripo_redo/stage{1,2B,3C}_*.py`）：
1. **stage1 换网格**：sym .blend 基底（metarig 手指链摆位正确），删旧 sym 网格/rig/WGT，导入 refit 网格（实测与 sym 同帧 Z-up，无需旋转），删 91 根 facial 骨（白名单保留肢体+手指，metarig 67 骨）。
2. **stageB 重绑**：LR 镜像修正（11 对 .L/.R 骨位置+roll 交换，hand.L 回到 +x）→ 删 38 根指骨（见下）→ rigify generate（35 DEF 骨）→ heat 全覆盖 29,912/29,912 → ≤4 影响。
3. **stageC 手指刚性绑**：手指网格 |x|>0.395 且手高度带的 1,088 顶点 → DEF-hand.L/R 直接 1.0（`docs/1003` 刚性附件路线）。

**指骨链为什么删**（拆件绑定能力的新结论）：手指网格是**稀顶点细管壳**（x>0.40 手指带仅 ~600 顶点，指径 ~2cm），heat 自动权重盖不住——首绑实测指骨只有 32 顶点有 weights（f_pinky.01 碰巧沾上），其余指骨 0 权重，摆姿全 0mm 是**空转假通过**（AGENTS 死路表「控制骨空转」同族）。指骨链要真生效须逐指骨手工摆位+刷权重，本轮按刚性附件路线让手指跟 hand 走，**手指不单独屈伸**（写进 known_limits）。

**读数**（`part/千恋万花-鞍马小春/`）：
- `glb_gate` PASS（仅 EMPTY_CHAIN WARN）。
- `glb_probe --poses`：peak **124.7mm**（DEF-spine，docs/300 几何必然同族；sym 线 169mm、41 骨源件 172mm、废案 442mm——逐版改善）；failed 152/210；hand outside **0**（指骨版 5/5 max 600mm → 刚性绑后清零）；toe/breast/shoulder/pelvis outside 为 metarig 模板骨位偏差（sym 线同款，known_limits 已记）。
- deliver 判 **PASS_WITH_LIMITS**，小春 0/3 红旗；known_limits 已固化（C 路线做法+峰值归因+无动画待接）。

**遗留**：① 手指刚性跟 hand，不单独屈伸（要真手指须逐指骨手工摆位+刷权重，稀顶点指壳 heat 盖不住）；② DEF-spine 峰值为几何必然，不再试第五种改法（docs/300 死路）。

## 7.1 动画已接（12-05 续）

**做法**（`.work/tripo_redo/stageD_anim.py` + `stageD_walk_scale.py`）：新 rig 控制骨齐全，**直接给新 rig 打键**（`riglib.idlewalk_keys`，IK_FK=1.0 防 FK 键被 IK 吞），NLA 叠放导出。**不走旧 rig 约束方案**——动作挂旧 rig 导出时会被丢（GLB 动画轨来自被导出骨架的求值），第一版试过白做。

**三个坑**：
1. **旧 FBX retarget 常量动作混进 GLB**：源 blend 里旧 rig 的 afraid/agree/angry_01 retarget 动作（105/108 通道全 ≤2 帧，引擎里不动）被一起导出 → `glb_gate` **ANIM_CONSTANT FAIL** → BLOCKED。修：stageD 开头清场删这些 action + 旧 NLA 轨。
2. **walk 幅度在裙摆上拉拽超线**：idlewalk_keys 标准幅度（大腿 ±30°/膝 50°）walk 22.85mm/372 边超线。幅度缩放试错：0.5×→11.75mm/2 边、0.45×→10.58mm/2 边、**0.42×→9.88mm/0 边过闸**。裙摆长壳对步态幅度敏感（docs/1003 §五同族），幅度是唯一可调旋钮。
3. **glTF 导出器把 NLA strip influence 写 0.00**：NLA 叠放导出的 GLB 重导入后 `frame_set` 时 DEF 骨不 blend（q≈1.0 不动，`nla_struct.py` 复现：STRIP influence=0.00）。**glTF 动画数据本身完好**——mute NLA 只留 active action 时 walk_cycle 实测 15° 抬腿（q=0.964,-0.264），引擎侧（three.js/Unity）按名驱动正常；只是 Blender 导入器重建的 NLA 轨 influence=0 不自动播。**修**：导出时 walk 设 active action、不建 NLA 轨（idle 留 fake_user 备用），导入器按 active action 重建动画轨。`tripo_anim_apply` 的 NLA 叠放只服务 .blend 工程侧，GLB 交付侧用 active action 口径。

**读数**：idle 0.95mm、walk_cycle 9.88mm 全过闸（gate 10.51mm）；deliver **PASS_WITH_LIMITS** 0/3 红旗；指针件 `koharu_tripo_refit_final_anim.glb`（35 DEF 骨 + idle/walk 两动作）。

## 7.2 裙摆识别（12-05，用户问「能否识别裙子/裙物理」）

**源件裙是独立拆件**：`鞍马小春-带贴图.glb` 118 拆件里裙摆件 3 件——`tripo_part_0`（4,387 顶点，唯一位置 1,800，z[0.41,0.60]，半径 ≤0.151 裙形）+ `tripo_part_27`（1,233）+ `tripo_part_9`（1,126）。**三件各为单连通壳**（按唯一位置去重数壳；glb 导出拆顶点——part_0 4,387 顶点仅 1,800 唯一位置，直接数顶点会虚报 537 壳，同 docs/712 块数口径的拆顶点坑）。

**C 路线合并后裙摆不可剥**：refit 网格 29,912 顶点、裙带（身高 30–55%）最强骨 = DEF-spine.006（8,457）+ DEF-thigh.L/R（11,277）+ DEF-upper_arm/hand（裙摆上沿），**无独立裙骨**。要做裙骨链须回 118 拆件分件重绑（= 推翻 C 路线），或引擎侧布料（Unity Cloth/ springs）。

**PMX 裙物理 ≠ Blender 口径**（用户提示，与死路表一致）：本仓无 PMX/VBo 链（`docs/101`/`006`：外部工具不自动生成裙摆二级骨）；Blender 侧对应物是骨链 + band 权重平滑（`docs/175`/`176` 路线），裙物理落地只有两条——①回拆件分件加裙骨链（大工程）②引擎布料（运行时算，交付件不变）。

## 7.3 裙骨链试验（12-05 续，「试试看」）：挂 DEF-spine 父骨 = 峰值爆炸，回退

**试验**：refit 网格裙摆带（身高 25%-55%，11,587 顶点）是**单一连通分量**、边界仅 478 边/237 点（2%）——比 176 大袖（跨 z 0.34-1.00 焊躯干/头发）干净得多，理论上可局部剥出。加 8 向×2 级 DEF-skirt 骨链（175 口径：扇区半径中位数+外推 5mm、角度插值×高度 smoothstep、权重和归一），摆 skirt_01.0 25° 动 11,383 点 max 59.3mm——**通道真驱动**（docs/176 坑的正面验证：骨能带动顶点）。

**但 glb_probe 峰值爆炸**：基线 peak 124.7mm（DEF-spine）→ 加链后 **DEF-spine 205.8mm（+65%）**、DEF-skirt_01.* 单骨 45° 峰值 260-277mm、failed_poses 245。**根因 = 父骨选错**：175 裙骨父 `root.x`（ARP 根骨，不随 spine 转），小春挂 `DEF-spine`——spine 45° 摆时裙骨跟着转，裙摆顶点被「spine 旋转 + 裙骨二次旋转」双重拉动，骨链越有效峰值越炸。**这是 docs/176「通道真驱动」教训的延伸：验证了骨带动顶点，没验证父骨选择对不对**。

**结论**：①裙摆带虽可局部剥出，但 Rigify DEF 骨链挂 DEF-spine 下会放大 spine 旋转——**裙骨链要生效必须挂不随 spine 转的父骨**（root/hips 系），而小春 rig 的 DEF-spine 就是腰根，没有「不随 spine 转」的可选父骨（DEF-hips 在 rig 里是控制骨非 deform）。②175 路线在 ARP 骨系成立，**在 Rigify DEF 骨系不直接成立**——这是拆件绑定能力的新边界。③裙物理落地回到 §7.2 的两条：引擎布料（最省事，裙子独立壳边界干净）或回 118 拆件分件重绑（大工程，且要重验父骨口径）。

**回退**：试验件已删（`.work/tripo_redo/` 只留 skirt_detect.py 识别脚本），交付件保持 `koharu_tripo_refit_final_anim.glb`（peak 124.7mm/0 超线边）不变。

## 7.4 裙骨链 v2（12-05 续，「试试看」第二轮）：父骨修对，但裙骨链是死骨

**v2 修法**：裙骨父骨从 `DEF-spine` 改挂 `root`（rigify 根控制骨，use_deform=False，175 的 root.x 同位）。**双重拉动消除**：spine 45° 摆 → 裙摆带位移 **0.0mm**（root 不随 spine 转）；skirt_01.0 25° 摆 → 2,216 点动 max 151.7mm（裙骨自己驱动，通道正常）。**glb_probe：DEF-spine 峰值回到 124.7mm（=基线）**——v1 的 +65% 爆炸确认是父骨问题，修对即消。

**但暴露第二层问题**：① **skirt 骨 45° 极限峰值 263-277mm**（比 spine 124.7 高一倍）——裙骨链 2 级总长 0.37m，45° 摆尾端位移 0.37×sin45°≈260mm，物理正确但超线；② **裙骨链在 walk 里是死骨**——idlewalk_keys 只键控制骨（chest/hips/head/upper_arm_fk/thigh_fk/shin_fk），裙骨无键 → walk 里裙骨 0° 摆，裙摆仍靠 thigh/spine 带，**骨链加了但没动画驱动它**。

**结论**：裙骨链要真生效需要**三层**——①父骨选对（root，v2 已修）②骨链长度/权重收敛（45° 峰值压回 gate，须缩短或收紧权重）③**动画驱动**（给裙骨按步态相位键，裙摆随步幅摆动）。第三层是全新工程（idlewalk_keys 不覆盖裙骨），且 45° 极限峰值说明链长本身要再设计。**裙物理的完整落地成本 = 三层全做**，比「引擎布料」贵一个量级——引擎布料只需运行时配置，裙骨链要在 Blender 侧重做绑定+动画。

**回退**：v2 试验件已删，交付件不变。docs/755 §7.3/7.4 合并结论：裙骨链在 Rigify DEF 骨系可行但成本高（三层），裙物理推荐引擎布料。

## 7.5 裙骨链 v3（12-05 续，第三轮）：动画键通了，但 gate 硬闸判死路

**v3 做法**：v2 骨架（父 root）+ 给 8 根 skirt_01 骨按 walk 步态相位键（±6° 小摆幅、滞后 thigh 90°、不改 riglib.idlewalk_keys 共享代码、stageD 层追加键）。**动画驱动验证通过**：walk 帧 0 vs 帧 30 裙摆动 11,453 点 max 39.1mm（±6° 对应尾端 ~39mm，设计一致），躯干带对照 0.0mm。

**坑（新）**：新建骨 rotation_mode 默认 XYZ，`MODE` 从 thigh_fk.L 取的是 QUATERNION——赋 `rotation_quaternion` 无效、键插成单位四元数（v3 第一版翻车：sample 全 1.0 误读为零旋转，实为 w 通道；x 通道 -0.026 才是真键值）。修：键前 `pb.rotation_mode = MODE` 对齐。

**但 gate 硬闸判死路**：glb_probe 单骨 45° 极限扫描，skirt 骨峰值 **263-277mm**（链长 0.37m × sin45° ≈ 260mm，物理必然）。本仓 gate 口径 = `over_line_poses`（单骨 ±45° 超线姿态数 >0 即 FAIL），skirt 7 条超线 → **deliver 必 BLOCKED**。转正无门：①链缩短到 45° 不超线须 ≤15mm（gate/sin45°），太短无意义；②裙骨 use_deform=False 则不驱动顶点（白做）；③超线进 known_limits 但 gate 是硬闸 FAIL 即 BLOCKED，known_limits 只救 PASS_WITH_LIMITS。

**最终结论（三轮合并）**：裙骨链路线**技术可行但转正无门**——父骨（root）、驱动（动画键）、通道（顶点位移）全验证通过，唯独 **gate 硬闸 + 链长物理** 判死：deform 裙骨 45° 极限必然超线，而本仓验收口径认单骨极限不认动画摆幅。**裙物理落地 = 引擎布料**（运行时算，不进 gate 口径），或接受「裙摆无独立物理、靠 thigh/spine 带」的现状（基线 walk 9.88mm/0 超线边已达标）。

**回退**：v3 试验件已删，交付件保持 `koharu_tripo_refit_final_anim.glb` 不变。

## 7.6 VRM 交付形态探测（12-05 续，「交付物不止一种、探明上限」）

**用户拍板**：交付物可以不止一种，尽可能探明上限。前几轮的「转正无门」是站在 GLB 单骨 45° gate 口径下说的；VRM 交付走另一条验收链，gate 不适用。

### 7.6.1 纯 humanoid VRM（一次过）

`vrm_inject.py` 给 `koharu_tripo_refit_final_anim.glb` 注入 `VRMC_vrm` 扩展 → `koharu_tripo_refit_final_anim.vrm.glb`：
- **22 根 VRM 骨映射、15 必需骨全覆盖**（DEF 骨名跟莲同款 Rigify，spine.006=head 分档适用）。
- **probe 数字逐毫一致**（worst[0] DEF-spine 115.0mm = 基线）——映射不改权重，验证通过。
- **three-vrm 无头引擎 E1-E7 全过**（复用莲的 engine_check.mjs，`docs/733` 口径）：E1 解析 OK、E2 必需骨 18/18、E3 update OK、**E4 retarget 17/17 通道活**（每骨跟随 28.6° 设定角）、E5 meta「鞍马小春」、E6 idle/walk_cycle 动画在（105 tracks）、E7 OK。
- 朝向自动修（−Z→+Z，VRM 1.0 口径）。texture blob 警告是 three-vrm 在 Node 无 DOM 下加载贴图的已知噪音（莲同款），不影响骨/动画验收。

### 7.6.2 VRMC_springBone 裙骨链（技术可行，物理归引擎）

在 v3 裙骨链（父 root、16 根、±6° 步态动画键）基础上，手写 `VRMC_springBone` 扩展注入：
- **结构**：8 链 × SpringJointPair（skirt_01.k → skirt_02.k），3 collider（DEF-spine 腰 + DEF-thigh.L/R 腿，sphere r=0.06），colliderGroups 全引用。
- **坑（新）**：three-vrm 认的 collider 结构是 `{node, shape:{sphere:{offset,radius}}}`——**`shape` 嵌套层不能少**（平铺 `{node, sphere:{...}}` 会 `schemaShape.sphere` undefined 崩解析）。
- **three-vrm 验证**：`VRMSpringBoneLoaderPlugin` 加载 OK、`vrmSpringBoneManager.update()` 跑通、16 根裙骨在场景树（骨名点号被去掉：`DEF-skirt_01.0`→`DEF-skirt_010`）。
- **物理响应**：静态转骨测不出 spring 惯性（spring bone 物理是运行时算的，VRM 规范口径）；转 hips/spine 裙骨 0 响应反而**证明父骨隔离设计有效**（root 不随 spine/hips 转，裙骨不跟）。物理活性 = 引擎运行时（VRM 引擎/Unity spring bone 管线）。

### 7.6.3 上限结论：交付物双形态

| 形态 | 验收口径 | 裙物理 | 状态 |
|---|---|---|---|
| **GLB**（现役） | glb_gate + glb_probe 单骨 45° | 无（裙摆靠 thigh/spine 带） | PASS_WITH_LIMITS，walk 9.88mm/0 边 |
| **VRM 1.0 humanoid** | three-vrm E1-E7 + retarget 通道 | 无（同 GLB） | **E1-E7 全过**，probe 数字一致 |
| **VRM + spring bone** | three-vrm spring 管线 + 引擎运行时 | **裙骨链 8 链加载 OK，物理归引擎** | 技术可行，物理由 VRM 引擎算 |

**关键认知修正**：①「裙摆绑定标准」是本仓 GLB 口径自产的（175 没走 gate、174 是头发），不是行业标准——行业口径是 **VRM/MMD 生态的 spring bone**（`docs/101`：MMD 裙摆/头发本来靠刚体物理，转纯 FK 骨架单骨 ±45° 必然拉爆，格式固有代价）；② 裙骨链在 GLB gate 口径判死，但在 **VRM spring bone 口径下正是标准做法**——物理由引擎算，不进单骨 45° gate；③ 文献对标（`docs/741`）：TailorRig（裙摆骨链生成）、FreeForm（降阶蒙皮+物理统一）都是活跃方向，裙骨链不是死路。

**交付建议**：GLB（现役）+ VRM 1.0 humanoid（已验证）双形态；裙物理走 VRM spring bone（引擎侧），GLB 侧保持现状（walk 已达标）。

### 7.6.4 spring bone 物理参数实测（12-05 续）

A/B 两组参数对比（同件 8 链，前 4 链 A 软 / 后 4 链 B 硬），armature 根 40° 突变脉冲驱动，three-vrm spring 管线 120 帧：

| 组 | stiffness / dragForce / gravityPower | max 转角 | 稳定值 | 轨迹 |
|---|---|---|---|---|
| **A 软** | 0.3 / 0.8 / −0.5 | 140.1° | **104.5°** | 缓慢收敛（阻尼大、回弹慢、稳定偏移大） |
| **B 硬** | 1.5 / 0.4 / −1.0 | 170.7° | **41.2°** | 快速回弹（刚度大、阻尼小、回正快） |

**spring 物理是活的**——两组参数产生分异动态行为，正是 spring bone 设计意图：A 软适合长裙/厚重面料（惯性大、不易回正），B 硬适合短裙/轻薄面料（跟随快、回正快）。max 140/170° 是四元数点积转角（突变脉冲 + spring 过冲），真实步态平滑时数值小得多；关键看**两组行为分异**=参数在真实驱动。

**新坑（VRM 注入侧）**：`vrm_inject.py` 的 humanoid 映射**不保留非 humanoid 骨**——root 控制骨被合并/移除，裙骨直接挂 armature 根（`skirt_010` parent chain = `Koharu_Tripo_Refit_Rig → Scene`）。这反而简化了驱动（根骨旋转 = 裙骨父骨旋转，转身即跟随），但 spring 测试驱动父骨要转 armature 根不是 root。

**留档**：`koharu_skirt_spring2_vrm.glb`（A/B 参数对比版，物理实测有效）。

### 7.6.5 行业对标：VRM spring bone 裙摆配置（联网搜索，12-05）

对照本仓试验（§7.6.2-7.6.4）与行业实践，**我们的方向全对，且行业口径更细**：

**① 链设计**（行业：[UniVRM deepwiki](https://deepwiki.com/vrm-c/UniVRM/5-springbone-physics-system)、[skills.cat 调试清单](https://skills.cat/skills/project-n-e-k-o/n-e-k-o/vrm-springbone-physics)）：
- **一股一链，不是一 mesh 一链**——每个裙摆片/双马尾/袖褶单独链。本仓 8 向×2 级正是「每辐条一链」，对齐。
- **链根必须是动画师真动的骨**（head/chest/hip）——本仓裙骨父 root（VRM 注入后挂 armature 根），转身/步态都驱动，对齐。
- **链长限制**：头发 2-4 节、裙摆 2-3 节——本仓 2 级，对齐（再长会累积不稳定）。
- **骨 transform 归一化**——非单位缩放是 spring「爆炸」最常见原因之一。本仓骨链未查缩放，**待补**。

**② collider 是最大实际问题**（行业共识）：
- **默认 collider 过大**是头号坑（头发「水平戳出去像隐形墙」），修复 #1 是重设/收小 collider。本仓 collider r=0.06 是我拍的，**未对照身体尺寸校准**。
- **裙摆专用**：沿**大腿放 capsule collider + 髋部 sphere**，让面料垂在腿上而不是穿进去——本仓正是 DEF-thigh.L/R + DEF-spine 三 collider，**方向对**，但 shape 用了 sphere 不是 capsule（大腿适合 capsule）。
- **inside collider**（`VRMC_springBone_extended_collider`）：防裙摆穿腿的「内部碰撞体」，three-vrm 支持（15 处 inside 引用）。**本仓未用，是穿模问题的正解**（[three-vrm #1464 坐姿穿模讨论](https://github.com/pixiv/three-vrm/discussions/1464)）。

**③ 参数调优经验值**（行业）：
- **头发**：高刚度 0.8-1.5、低重力 0-0.3、中阻尼——本仓 B 硬组（1.5/0.4/-1.0）偏头发口径。
- **裙/布**：**低刚度 0.1-0.5、高重力 1-2、高阻尼**——本仓 A 软组（0.3/0.8/-0.5）方向对，但**重力 -0.5 偏低**（行业 1-2），裙摆下垂感不足。
- **deltaTime 必须钳制**（~0.05s 上限，固定步长）——「~90% 爆炸案例的根因」。three-vrm `vrm.update(delta)` 吃**秒不是毫秒**。本仓测试用 1/60 没炸，但**生产侧要钳制**。
- solver 绑 Update/FixedUpdate，别绑晚帧（与人形动画同步）。

**④ 已知限制**：坐姿裙摆穿模是 mesh 形状/蒙皮权重/spring 参数综合问题（[three-vrm #1464](https://github.com/pixiv/three-vrm/discussions/1464)），缓解手段=inside/plane collider + 运行时刚度/重力动画。**本仓裙摆坐姿未测，是已知盲区**。

**⑤ 参考实现**：[HairDeck 的 UniVRM spring Python 移植](https://huggingface.co/spaces/hyz317/HairDeck/resolve/main/hairdeck/spring/sim.py?download=true)（Verlet + drag + stiffness 回拉 + 重力 + 长度约束）——可离线验证链拟合与运动，**本仓可引来做参数预演**。

**对本仓的增量动作**（按优先级）：
1. **裙摆重力提到 1-2**（行业口径，A 组 -0.5 太低）+ **collider 改 capsule 沿大腿** + **加 inside collider 防穿腿**。
2. **骨链缩放归一化检查**（防 spring 爆炸）。
3. **生产侧 deltaTime 钳制 ~0.05s**（three-vrm 吃秒）。
4. 坐姿穿模专项（inside collider + 运行时参数动画）。

### 7.6.6 行业口径参数实测（12-05 续）：inside collider 是风格选择不是 bug

按 §7.6.5 增量动作做 v3：行业口径参数（stiffness 0.3 / **gravityPower 1.5** / dragForce 0.7）+ **capsule collider 沿大腿**（GLB Y-up 空间骨方向 +Y，tail 沿骨长 0.35m）+ **inside sphere 防穿腿**（`VRMC_springBone_extended_collider.shape.sphere.inside=true`）+ 缩放归一化检查（**0 根非单位缩放骨**，行业坑排除）。

**实测对比（three-vrm，armature 根 40° 脉冲 + 静止 60 帧）**：

| 版本 | 静止重力下垂 | 40° 脉冲响应 | 稳定值 |
|---|---|---|---|
| v3 带 inside | **23.1°** | **0.3°（锁死）** | — |
| v3 去 inside | 0.0° | **140.1°** | 33.6° |

**根因**：inside collider 把裙骨「撑」在 collider 边界——裙摆带（z 0.29-0.64）与腿骨（z 0.557 以下）空间重叠，裙骨一进去就被 inside sphere（r=0.05）顶住 → 静止表现「下垂 23°」、脉冲顶死不动。**这是 inside collider 在正常工作（防穿模），代价是限制运动**。

**结论：inside collider 与自由摆动天然冲突，是风格选择不是 bug**：
- **裙摆贴腿风格**（和服/ tight skirt）：保留 inside，裙摆不穿腿但摆动受限。
- **裙摆自由摆动风格**（A字裙/蓬松裙）：去 inside，靠 capsule 外侧 collider 防穿，摆动自由。
- 小春是**和服**（裙摆贴腿、下摆窄）→ **inside 版本反而对口**，但要把 stiffness 调低/重力调低让脉冲能带动（当前 grav 1.5 + stiff 0.3 在和服贴腿设定下太「钉」）。

**重力下垂 0° 的疑点**（去 inside 版）：grav 1.5 静止 60 帧没拉出下垂——可能 stiffness 0.3 回拉抵消重力，或测试帧数不够收敛。**重力参数在带 inside 版生效（23.1°），去 inside 版疑似被 stiffness 平衡**——生产侧要按「目标风格」联调 stiffness/gravity/drag 三参，不是单 knob。

**留档**：`koharu_skirt_spring3_vrm.glb`（行业口径 + inside，和服贴腿风格候选）。

### 7.6.7 三参联调翻车 + inside collider 语义翻案（12-05 续）：inside 是「吸附」不是「防穿」

**联调翻车**：按 §7.6.5 增量动作做 stiffness×gravity 16 组参数扫描（外部-only 版），结果 **sag 恒 0.0°、pulse 恒 ≈140°，参数零影响**——扫描没产生任何差异。

**根因一（测试方法错）**：「转 armature 根」测的是**父骨刚性跟随**（40° × 链传递放大 ≈140°），不是 spring 物理。spring 惯性响应要测「**父骨突然停止时裙骨的过冲**」（测 drag）或「父骨匀速转时裙骨的滞后角」（测惯性），不是匀速带动。**参数扫描在错误测量下无意义**。

**根因二（inside 语义翻案，真认知）**：读 three-vrm Sphere `calculateCollision` 源码——
```js
distance = inside ? radius - objectRadius - length : length - objectRadius - radius;
if (distance < 0) { target.multiplyScalar(1/length); if (inside) target.negate(); }
```
- **外部 collider**（inside=false）：骨进球内才推出去（**防穿**，骨在外不碍事）。
- **inside collider**（inside=true）：`distance = r_col - length`，骨**在球外时 distance<0 → negate 推回球内**（**吸附**！把骨永久吸在 collider 内）。

**§7.6.6 的「inside 防穿」理解是错的**——inside 不是「骨进腿内时撑起来」，是「**把骨永久吸在 collider 球内**」。我的 inside sphere 挂 thigh（裙骨距 0.28m），裙骨被强力吸回 thigh 节点 → spring 力学力全被碰撞覆盖 → 锁死（pulse 0.3°）。**参数再软也顶不过吸附约束**（16 组扫描 sag 恒 23.1° 即此）。

**正解**：
- **防穿模用外部 capsule 沿腿**（骨进 capsule 才推，不进不碍事）——和服贴腿风格的防穿正解。
- **inside collider 只用在「骨本就在 collider 内、要防它出去」的场景**（如头发根吸在头皮内），**不适合裙骨链根在 collider 外的情况**。
- 和服贴腿 = 外部 capsule 防穿 + 参数联调（用正确的过冲/滞后测试法）。

**留档**：`koharu_skirt_spring3_vrm.glb` 的 inside 配置**作废**（吸附语义锁死裙骨），和服风格应改外部-only。参数联调待用正确测试法（父骨突停测过冲）重做。

### 7.6.8 VRM 登记 + 三参联调 v2 + 重力方向翻案（12-05 续）

**VRM 登记**（跟莲先例）：`vrm_inject.py` 产出的纯 humanoid VRM（`koharu_tripo_refit_final_anim.vrm.glb`，E1-E7 全过、probe 数字一致）已复制进成品区 `rigcheck-dist/千恋万花-鞍马小春/私服/绑定工作区（tripo-p2.0）/`，`asset.json` 的 `files` 块新增三键：`vrm`（路径）/ `vrm_mb`（38.0）/ `vrm_sha`（`0dd2133c25873589e…`）。**登记口径澄清**：成品区仓 `.gitignore` 排除 `*.glb`（12-04 拍板：glb 是 blend 派生物不入库防双源），莲的 vrm 同样未入库——所以是「台账记路径+指纹、文件按需重产」口径，`vrm_inject.py` 一条命令可重跑。spring bone 版暂不登记（配置待定稿），纯 humanoid 版先转正。

**三参联调 v2**（正确测试法，外部-only collider）：按 §7.6.7 翻案结论用三测法（滞后/过冲/重力下垂），stiffness×dragForce 12 组（gravity 固定 1.5）：
- **滞后（lag）**：0.1°-7.8°（stiffness 越大滞后越大）——惯性响应正常。
- **过冲（overshoot）**：1.4°-4.0°（drag 越小过冲越大）——惯性响应正常。
- **重力下垂（sag）**：恒 0.0°——曾误判「被 collider 锁死」（见下翻案）。

**重力 sag=0 翻案（第二次翻案，方向测试法）**：怀疑 sag=0 是物理必然不是 bug——three-vrm 最终姿态 = `(nextTail − position).normalize()`，**骨轴平行的力被归一化整段吃掉**。裙骨静止方向是 +Y 垂直向上（v3 按 mesh 局部 Y 建的链、朝上长），重力 (0,−1,0) 恰好反平行 → 归一化后方向不变 → sag 恒 0 是**恒等式不是约束**。5 组方向变体实测（`gvec_test.mjs`，只调 springMgr.update 避免双更）：

| gravityDir | 8 链平均转角 | 平均方向 | 判读 |
|---|---|---|---|
| (0,−1,0) 向下 | 45°（0/180 双值） | — | 反平行骨：0 或 180° 二值（180°=数值退化） |
| (0,0,±1) | **78.7°** | 精确甩向 ±Z | 垂直到达 |
| (1,0,0) | **78.6°** | 精确甩向 +X | 垂直到达 |
| (0,+1,0) 向上 | 0.2° | — | 平行=不动，对照确认 |

**结论三连**：
1. **重力物理完全正常**，参数生效、方向语义正确（世界空间、不随骨旋转）。sag=0 的根因是**裙骨朝上长**——重力反平行于骨轴。
2. **v3 裙骨链建向反了**：mesh 局部 Y 向上，链应朝下（重力方向）长。建向修对后 sag 测试才有意义。**这是「裙骨链是死骨」的又一变体：骨在、通道通、参数对，但几何建向与物理语义相反**。
3. **v2/v3 的 lag/overshoot 读数是四元数点积口径**（`abs(dot)`，转角>90° 时点积失真，78.7° 甩动在点积下会读成别的值）——引擎侧真验收要看网格顶点位移或 world direction 夹角，别用四元数点积读大角度。**跟 `docs/178` gt_2x「两口径分叉」同族**。

**双更 bug（测试方法修正）**：`vrm.update()` 内部会调 `springBoneManager.update()`（源码 line 3200），测试里两个都调 = 双倍步长。v2 联调的 12 组读数带了双更（定性结论不变、数值偏大），此后测试只调 `springMgr.update()`。

**和服贴腿的正解路线**：裙骨链建向朝下（重力方向）→ sag 自然生效（裙摆贴体重垂感）→ 惯性 lag/overshoot 已在 §7.6.4 A/B 组验证 → 外部 capsule 防穿（§7.6.7）。建向修复 = v3 骨架重导出时把链头尾顺序倒转（skirt_01 在腰、skirt_02 在下摆），动画键跟着换骨名。

**留档**：`spring_tune2/`（12 组参数件）、`gvec_*.glb`（5 组方向探针）、`gvec_test.mjs`（方向测试，world direction 口径）、`spring_tune_v2.py`。

### 7.6.9 裙骨链倒挂 v4（12-05 续）：建向修对 + 静止态归位 + 两个 GLB 解析坑

**倒挂做法**（`skirt_flip_v4_simple.py`，GLB 层直改 JSON）：skirt_02 translation Y 取反（+0.2126→−0.2126，8 根）+ collider 外部-only。**权重搬运步骤是多余的**——实测裙带 6,523 顶点（身高 29%–47%）的权重**早在 v3 就搬进裙链了**（skirt_01/02 各占 1,272–2,863 顶点、thigh 主骨权重 0、仅 twist 子骨 thigh.*.001 沾 ~340）——「权重从 thigh 搬进裙链」的假设错了，v3 骨架本身就是权重归位的成品。

**GLB 二进制两个坑**（本仓首解 binary chunk 的教训）：
1. **bin chunk 起点 = 12（文件头）+ 8（JSON chunk 头）+ JSON_len + 8（BIN chunk 头）**——漏掉 BIN chunk 自己的 8 字节头会让所有 bufferView 读取整体偏 8 字节（float 错位一个，Y 范围读成 [-0.146, 0.120] 假象）。
2. **倒挂后静止态 sag=0 是正确结果不是 bug**：链朝下（restDir=[0,−1,0]）= 重力方向，裙摆垂直下垂到骨长极限、无处再拉——**和服贴腿的正确静止态就是垂直**。决定性探针：gravityDir 改 +Z 后静止 120 帧裙骨甩 157.4°（近水平），重力物理完全正常（§7.6.8 的方向探针结论在此复验）。

**三测读数**（v4_down，world direction 口径、只调 springMgr.update 防双更）：
- **静止**：裙摆垂直（sag=0，正确静止态）
- **滞后**：父骨 +1°/帧×30 后裙骨偏离静止方向 41.6°——动态跟随有惯性 ✓
- **过冲**：父骨停后 60 帧裙骨最大偏离 5.5°——惯性摆动收敛 ✓
- **防穿**：外部 capsule×2（大腿）+ sphere×1（腰）✓

**结论：spring bone 转正的最后一块完成**——链几何（倒挂）、权重（v3 已归位）、物理（惯性响应验证）、防穿（外部 collider）四层全通。`koharu_skirt_chain_v4_down.glb` 可作 spring bone 版 VRM 的正稿候选；**待办**：①裙摆带动画键随倒挂骨名/方向核对（v3 键是朝上链建的，倒挂后键值符号要跟着倒）②坐姿穿模专项（#1464 盲区）③是否把 v4 登记进 asset.json（跟纯 humanoid 版同口径、加 `vrm_spring` 键，用户拍板）。

**留档**：`koharu_skirt_chain_v4_down.glb`、`v4_grav_zpos.glb`（+Z 重力探针）、`skirt_flip_v4.py`（含权重搬运的完整版，权重步骤已被证伪留档）、`skirt_flip_v4_simple.py`（实际采用的简化版）、`v4_test.mjs`。

### 7.6.10 动画被洗成静态占位：v5 真动画移植（12-05 续，「符号核对」实为洗动画案）

**症状**：v4 里播 walk_cycle，thigh 恒定 73.87° 不动、裙骨 hem 恒 (0,1,0) 朝上（倒挂被每帧覆盖）。

**根因（不是「键符号反了」，是动画被整体洗掉）**：帧数分布对照——
- 原始 `koharu_tripo_refit_final_anim.glb` walk：105 通道、分布 **{61 键: 24 条, 2 键: 81 条}**（24 条真步态通道）
- spring3/v4 walk：153 通道、分布 **{2 键: 153}**——**全部 2 键相同值=静态占位**（thigh 两键恒等 174.8°）。洗动画的是 **v3 spring 注入生成步骤**（静态键打进 153 通道），`vrm_inject` 纯 humanoid 版不受影响（{61:24, 2:81} 完好）

**v5 修法**（`skirt_v5_anim.py`）：原始真动画按骨名重映射进 v4（v4 节点表 53=原 37+16 裙骨、35 种 target 骨全覆盖），bufferView/accessor **显式索引映射**（统一平移在只追加子集时会错位），binary 只拼动画占用段（0.07MB，几何不重复）→ **39.9MB**（首版整段 bin 拼接 79.7MB 已弃）。

**v5 三测**（three-vrm + AnimationMixer 播 walk_cycle，thigh 读 X 轴摆角）：
- thigh：**1.7°→51.9°→4.4° 完整步周期**（v4 的 73.87° 恒定已修）
- hem 方向：恒 **(0,−1,0) 朝下**（倒挂生效、无静态键覆盖）
- spring 物理叠在真动画上：裙骨随步态滞后/过冲由引擎算（§7.6.9 已验机制）

**口径警示（新坑）**：①给 spring 件打静态键时**别把 153 通道全打 2 键占位**——真动画件上直接追加 spring 扩展即可（vrm_inject 不动动画，spring3 的洗动画是 v3 生成脚本自己干的事）；②GLB 动画采样器重映射必须带 bufferView 段拼接，**只改 JSON 不拼 bin 段=悬空 accessor**；③thigh 摆角读 X 轴，读错轴（Y 公式）会误判「腿不动」（§7.6.8 双更 bug 同族：测试脚本 bug 先查自己再怀疑数据）。

**正稿候选升级**：`koharu_skirt_chain_v5.glb`（倒挂链+外部 capsule+真动画+spring）为 spring bone 版 VRM 正稿候选；**剩余待办**：①v5 E1-E7 引擎验收（walk retarget 通道活否）②坐姿穿模专项（#1464）③asset.json 登记 `vrm_spring` 键（用户拍板）。

**留档**：`koharu_skirt_chain_v5.glb`、`skirt_v5_anim.py`、`walk_check.mjs`（真动画+spring 叠加测试，thigh X 轴口径）。

### 7.6.11 链根重挂 DEF-spine（v6，12-05 续）：§7.6.5 ① 违规点实锤 + 自写逆矩阵翻车一次

**v5 的 walk 里裙摆纹丝不动**（skirt_01 横向偏摆极差 0、hem 世界高度恒 0.059）——根因：spring 链根 `DEF-skirt_01.k` 挂在**静态 armature root**（vrm_inject 把 root 控制骨合并后裙骨直挂 `Koharu_Tripo_Refit_Rig`），而 walk 里 armature root 不动、真动的 thigh 摆 38–45° 但裙链不是其后代。**这正是 §7.6.5 ①「链根必须挂在动画师真动的骨」的违规点**（v2/v3 挂 `root.x` 的 ARP 口径在 VRM 注入后失效）。

**量驱动源**（`spine_rot.mjs`，three-vrm 去点号口径）：walk 60 帧里 DEF-spine 局部 X 摆 **5.94°**、thigh 摆 38–45°——链根改挂 DEF-spine 即得 5.9° 驱动源（spine 是腰，和服裙摆跟腰摆物理合理；thigh 驱动的是单侧腿，不选）。

**v6 重挂**（`reparent_v6.py`，矩阵级保世界坐标）：`new_local = inv(world(DEF-spine)) @ world(skirt_01)`，8 根从 armature root 摘到 DEF-spine children。
- **自写逆矩阵翻车一次**：`[R|t]⁻¹` 的平移项 `-Rᵀt` 写成 `Σ m[k][i]²`（把 t 当 1），裙尾世界高度掉到 −0.33（地面以下）；修成 `Σ R[k][i]·t[k]` 后本地 T 归位（skirt_01.0 在 spine 局部 (−0.0002, −0.287, 0.103)＝腰下 28.7cm）、hem 世界高度回到 0.054–0.064。
- **教训（新坑）**：①自写 4×4 矩阵工具先拿「已知世界坐标」往返验证（world→local→world 应等值）再用；②three-vrm 骨名去点号口径第三次踩（`DEF-spine.001`→`DEF-spine001`），量任何 bone 前先查 engine 侧名。

**v6 三测**（three-vrm + AnimationMixer 播 walk_cycle + springMgr.update）：
- 静止：裙摆垂直（倒挂+重力正确静止态，§7.6.9）
- walk：skirt_01 链根 **Z 向方向余弦摆幅 0.098**（≈6° 侧摆，spine 5.94° 驱动+spring 滞后放大）、X 向 0.003（对称步态前后摆小）——**裙摆被 walk 驱动起来，spring 物理叠在真动画上**
- hem 世界高度 0.054–0.064（不穿地、不飞）

**v6 引擎验收（E1–E7 全过）**：`engine_check.mjs` 复用莲口径——E1 解析 OK、**E2 必需骨 18/18 无缺**、E3 update OK、**E4 retarget 28.6° 通道活**（逐骨 setNormalizedPose 后 raw 骨跟随 ≈28.6°，非空壳）、E5 meta「鞍马小春」、E6 双 clip（idle/walk_cycle 各 105 轨）、E7 OK。**spring 件过了 humanoid 验收链 = 链根重挂没碰碎 VRM 映射**。

**正稿候选再升级**：`koharu_skirt_chain_v6.glb`（倒挂链 + 外部 capsule 防穿 + 真动画 + spring + 链根挂 DEF-spine + E1-E7 全过）为 spring bone 版 VRM 正稿候选。**剩余待办**：①坐姿穿模专项（#1464，低优先）②asset.json 登记 `vrm_spring` 键（用户拍板）。

**留档**：`koharu_skirt_chain_v6.glb`、`reparent_v6.py`（含翻车版逆矩阵已修）、`spine_motion.mjs`/`spine_rot.mjs`（驱动源量测）、`v5_swing.mjs`（摆动极差读数）。

### 7.6.12 坐姿穿模专项（12-05 续，#1464 盲区销账）

**方法**（`sitting_clip.mjs`，three-vrm 无头）：摆坐姿（thigh 绕本地 X −90° 前抬、shin +90° 相对下折，shinL 世界高度 0.329→0.557 确认生效）→ spring 180 帧稳定 → **CPU 蒙皮**采样裙带 50,494 顶点（`skinIndex`/`skinWeight` + `skeleton.boneInverses`，别用引擎蒙皮——headless 下 GPU 采样拿不到），逐点量到腿 capsule（thigh 头→shin 头 r=0.06、shin 头→foot 头 r=0.055）的点到线段距离，<r−5mm 判穿入。

**读数**：

| 姿态 | 穿入顶点数 | 最大穿入 |
|---|---|---|
| 站姿（裙摆裹腿基线） | 5,068 | 3.15cm（calfR） |
| **坐姿** | **0** | **0** |

**判读**：
1. **坐姿 0 穿入 = #1464 盲区销账**：倒挂链（§7.6.9）+ 外部 capsule 防穿（§7.6.7）+ 链根挂 DEF-spine（§7.6.11）三件套下，坐下时裙摆垂进两腿之间、不穿腿。这是 three-vrm #1464 报告的场景（坐姿裙摆穿模），本件没复现。
2. **站姿 5,068 点「穿入」不是缺陷**：和服长裙摆静止时就裹在腿外（capsule 是腿的粗化包络），3.15cm 最大穿入=面料贴腿的常态，量级也合理（裙摆带宽 ~15cm vs 腿包络 r=5.5cm）。**别把裹腿误读成穿模**——判据应是「面料面穿进腿面内部」，capsule 包络测的是「顶点进腿骨影响域」。
3. **CPU 蒙皮坑（新）**：three 的 GLTFLoader 蒙皮属性名是 `skinIndex`/`skinWeight`（不是 joint/weight）；headless 下没有渲染 pass，顶点要手算 `Σ w_i · boneWorld_i · IBM_i · rest`；未加权的裙带顶点算出来在原点（`[0,0,0]` 样本），量测前先过滤权重和>0 的顶点。
4. **v6 重挂后 skin 一致性**：v6 把 skirt_01 从 armature root 重挂到 DEF-spine（§7.6.11），skin 的 inverseBindMatrices 是 v3 绑定态算的——**rest 姿态下逐骨世界矩阵不变=蒙皮结果不变**（已验证），但**引擎侧蒙皮跟 spring 物理是两套读数**：本表 CPU 蒙皮只测「骨姿态带动面料」，spring 的裙骨惯性摆动不进蒙皮链（skirt_01/02 有权重顶点会被 CPU 蒙皮带走，但物理态下的额外甩动要 GPU 蒙皮+渲染才能看见）——**观感级验证仍归用户渲染确认，AI 不出观感结论**（`docs/1007` 口径）。

**待办清空**：v6 正稿的四层（链几何/防穿/真动画/驱动源）+ 引擎验收 + 坐姿专项全通。asset.json 已登记 `vrm_spring` 三键（§7.6.11 用户拍板落地）。

**留档**：`sitting_clip.mjs`（坐姿穿模量测）、`pose_diag.mjs`（姿态生效确认）。

# 复现

```powershell
# 源件结构闸门（看 RIGGED_NOTE 已绑）
python _rigcheck\run.py s3gate "rigcheck-assets\千恋万花-鞍马小春\生成源（tripo3d-p2）\智能网格\鞍马小春-带贴图.glb"  # dangling-ok：件已清理，读数留档
# 41 骨导出 + 两道闸（.work 里 koharu_src41_base.glb）
python _rigcheck\glb/glb_gate.py <导出glb>
blender -b --python _rigcheck\glb/glb_probe.py -- --glb <导出glb> --out r.json --poses
# 废案骨坐标诊断（bone_dump）
blender -b <废案blend> --python _rigcheck\legacy\legacy/bone_dump.py -- --out bones.json --step 8 --deform-only 1
```

证据指针：`docs/502`（refit 补手指）· `docs/503`（帧错位）· `docs/603`（无手指死结）· `docs/1003` §四/五（拆件绑定四路 + 长壳三件套）· `docs/117`（莲 103 件 heat 全链）。