# 自动绑定（autorig）：这套项目试过什么、闸门量出什么

> 一句话：自动绑定试验决策记录（Rigify/ARP 对照、「只搬权重回 24 骨」结论）
> 服役：现役
> 来源：本机实跑（莲 4 个 Rigify 工程 + ARP 3.78.32）
> 状态：11-27 落档

核对日期：2026-11-27。**这是决策记录，不是工具评测。** 所有数字都能在本机复现，命令附在每节末尾。

## 结论先行

1. **不是没试过，是试过没记录。** `莲/生成基础建模/` 里躺着 4 个 Rigify 工程（`-Rigify.blend` / `-v2` / `-v3` / `-v4-分件`）和两份导出的 GLB；
   交付版 `莲-50k-最终绑定.blend` 的身体权重本身就是 `ARMATURE_AUTO`（骨热自动权重）算出来的。
   所以"要不要上 autorig"在本项目里早有过一次实践答案：用了，文件还在，只是没人写下为什么换掉。
2. **之前那份"Rigify 更好"是假的。** Rigify 的 DEF 骨 29/31 带 `COPY_TRANSFORMS`，往 `rotation_euler` 写值会被约束当场覆盖，
   186 次旋转里 **174 次是空转**，被记成了"通过"。修完后同一份文件直接量是 **12/12 失败**（只有 2 根无约束骨摆得动）。
3. **按交付物口径（GLB 导回来量）重比，autorig 这一版全面更差**：Rigify 31 骨 146/186 超线、复合 42/42、最坏 333.9 mm；
   自建 24 骨 80/144、复合 46/48、最坏 107.6 mm。
4. **ARP 补测（第六节）：单关节最好、躯干最差、导出最贵。** 同一份网格、同一套闸门，ARP 的单骨超线边 586（自建 24 骨 1674、Rigify 2900），
   但它的 GLB 声明 339 个 joint、只有 29 个带权重，且 8 个 IK / 83 个 COPY_ROTATION 全部随导出消失。
5. **真正可能重复造车轮的不是闸门，是权重算法**：没有现成工具输出"每骨 ±45° 的边长毫米增量"（这是判据，不是绑法）；
   但 `geodesic_bind.py` / `island_motion_bind.py` 确实在重写骨热／测地线／体素蒙皮——那部分有成熟实现，应先拿来当 baseline。
6. **ARP 的权重能接回自建 24 骨（第十节）：这才是它的正确用法。** 只搬权重不搬骨架，得到 24 joint、
   单骨最坏 46.79 mm、超线边 390、>2× 线 34——比交付版（92.70 / 1,674 / 479）全面更好，也比 ARP 原样（145.20 / 586）的更坏值好。
   **换权重比换骨架划算，且 ARP 的骨架本身就是负担。**

## 一、已经在用的 autorig

| 位置 | 事实 | 证据 |
|---|---|---|
| `莲-50k-Rigify.blend` | Rigify 全套：216 骨（31 DEF / 78 MCH / 29 ORG）+ 89 个控制形状网格 | `armature.bones` 实测 |
| `莲-50k-Rigify-v4-分件.blend` | 已按「衣身 / 袖_L / 袖_R」拆件重绑 | 5 个网格 |
| `莲-50k-最终绑定.blend` → `绑定说明-v7.md` | 「身体：ARMATURE_AUTO 热力权重 + 领口修正」 | 交付说明第 17–21 行 |
| `Tripo3d_Blender_Bridge`（已装） | 生成侧的 Tripo 基础人形骨架本来是流水线一环 | `006-AI_PIPELINE_NOTES.md` |

换句话说：**新资产的 autorig 通道已经在流水线上，老资产的交付版就是骨热权重的产物。** 手搓的只有"骨怎么排"（24 骨自定义骨架），不是"权重怎么算"。

## 二、那次"Rigify 更好"是怎么来的（假通过 #2）

第一次量 Rigify 版时读到：

| 版本 | 单骨失败 | 复合失败 | 看起来 |
|---|---|---|---|
| 自建 24 骨 | 68/126 | 40/48 | 很差 |
| Rigify 31 骨 | 12/186 | **0/42** | 好得多 |

`0/42` 是假的。原因：

- Rigify 生成的骨架里，`DEF-*` 是**被约束驱动的形变骨**（29/31 带 `COPY_TRANSFORMS` + `STRETCH_TO`），
  真正带姿势的是 `ORG-*` 和控制器。`probe_deform` 把 `rotation_euler` 写在 `DEF` 骨上，约束立刻覆盖 → 骨不动 → 网格不动 → 读数恒等于 rest。
- 这和上一次"MMD 骨名匹配不上、空姿态判过"是同一类错：**摆不动**和**摆了没超线**在报告里长得一样。

修法（`probe_deform.py`，2026-11-27）：施加旋转后比对 `pose_bone.matrix` 与 rest 矩阵，没变就记 `skipped: blocked_by_constraints`，不计入通过；
新增 `poses_blocked` / `blocked_bones` / `named_pose_blocked` 三个字段并打印 `BLOCKED_POSES`。

修完同一份 Rigify 工程：**174 次旋转无效（29 根骨）**，能摆的只有 12 次，而那 12 次 **12/12 全部超线**。

> 教训：任何"控制骨 → 形变骨"结构的骨架（Rigify、ARP、Mixamo 的 IK 层），都不能直接在工程文件里量形变，必须导出后量 GLB。

## 三、诚实口径：量交付的 GLB

同一份网格、同一套权重，导出 GLB 后导回来（纯 FK、无修改器、≤4 骨已裁剪），再跑同一个探针：

| 版本 | 关节 | 单骨失败 | 单骨最坏 | 复合失败 | 复合最坏 | 超线边(最坏骨) |
|---|---|---|---|---|---|---|
| 自建 24 骨（交付版） | 24 | 80/144（56%） | 92.7 mm | 46/48 | 107.6 mm | 1,674 |
| Rigify 31 骨（autorig） | 31 | 146/186（78%） | 114.1 mm | 42/42 | **333.9 mm** | 7,968 |

**autorig 这一版更差，不是更好。** 两个可解释的原因：

1. **骨段是按标准人体比例拆的，和 1.43 m 二次元体型对不上。** Rigify 平均 DEF 骨长 95 mm（大腿拆成 2×131 mm、脊柱 7 段），
   自建 24 骨平均 140 mm（大腿 260 mm 一根）。骨越短、段越多，同一个关节的弯曲被分散到不匹配的位置，袖子/头发这类远离中轴的部件更容易被拽。
2. **自动权重把边界摊得更平。** Rigify 版单骨占比 23.9%（Body）/ 10.2%（Head），自建版 0.5% / 0.0%——两边都算平滑，
   但 Rigify 的平滑是"按标准人体的可见性"摊的，落到单壳喇叭袖上就是整片跟着肩走。

复现：

```powershell
blender -b --python _rigcheck\glb/glb_probe.py -- --glb 莲-50k-最终绑定.glb --out r_final.json --poses
blender -b --python _rigcheck\glb/glb_probe.py -- --glb 莲-50k-Rigify.glb   --out r_rigify.json --poses
```

## 四、顺带查出来的第二件事：`.blend` 与 GLB 会朝两个方向错

做上面那组对比时发现"同一个姿势、同一份权重，两个文件量出来不一样"，追下去是两个独立成因，都验证到了：

| 资产 | 错因 | `.blend` | GLB | 方向 |
|---|---|---|---|---|
| 莲 | `Lotus_Top` 上的 `CORRECTIVE_SMOOTH`（factor 0.6）glTF 不导出 | 43.9 mm | 92.7 mm | .blend 偏好 2.1× |
| 丛雨 | `parent_type='ARMATURE'` + Armature 修改器 = **双重形变**（Blender 老式父级变形与修改器叠加，引擎只有一份） | 460.9 mm | 249.4 mm | .blend 偏坏 1.85× |

验证都是"只改一个变量再量一次"：关掉莲的 corrective → 92.7 mm；改掉丛雨的 parent_type → 249.4 mm，两边都和 GLB 对齐。
动作探针同理：丛雨 Idle 93.3 → 46.5 mm，Wave 973 → 941 mm（大角度下位移已饱和，不呈 2×）。

**结论：形变数字必须量交付文件。** `.blend` 会朝任一方向错，不能拿它换算，也不能假设它偏乐观。
已固化：`probe_deform` 进门自动中和双重形变（`DOUBLE_DEFORM`）、遇到非骨架修改器打印
`NON_EXPORTED_MODIFIERS`；新增 `_rigcheck/glb/glb_probe.py` 量 GLB（150k 顶点 8 s）。
`deliver` 的形变步仍量 `.blend`，四份 `asset.json` 的形变数字待重算（待办 1）。

## 五、为什么 autorig 救不了这几个老资产

不是"autorig 不行"，是**它们要解决的问题 autorig 不管**：

| 现象 | 实测 | autorig 会怎么做 |
|---|---|---|
| 头发被判给手臂 | 莲：Head 网格 24,947 顶点里 **6,321（25%）** 主导骨是 `Shoulder.*` / `UpperArm.*`，离骨 744–921 mm | 自动权重按"离哪根骨近/可见"分，长发垂在手臂边 → 照样给手臂。**没有发丝骨就不存在正确选项** |
| 丛雨 hand.R 带 1.8 万顶点 | 18,417 个离手骨轴线 >80 mm（最远 335 mm） | 同上；且 1.43M 面的骨热求解在本地是分钟级到失败 |
| 独角兽长发焊在躯干 | 单壳网格，没有可拆的壳 | 单壳里怎么做都是猜；颈/领口过渡带是拓扑固有代价 |
| 大袖呈刚体硬翼 | 莲 52° 抬臂，Top 网格 p99 拉伸 3.15、max 18.6 mm | 袖骨不存在，LBS 也不会模拟重力——autorig 不会给你加袖骨 |

外加两条硬门槛：**1.43M 面在 autorig 里是灾难**（Mixamo 上传不现实；UniRig 建议 ≥8 GB 显存，本机 4050 只有 6 GB），
**glTF 只吃 4 骨**（Rigify 那版自动权重每顶点 >4 骨的顶点是 0，因为绑的时候就裁了）。

## 六、Auto-Rig Pro 3.78.32 实测：第三套骨架，同一份网格

目的有两个：把"ARP 是不是比自建 24 骨强"从体感变成数字；验证第五节那句"autorig 的共同短板是骨架里根本没有发丝骨"。

**方法（`_rigcheck/arp_trial.py`，一条命令）**：打开交付工程 → 删旧骨架/修改器/顶点组（**保留 mesh 世界矩阵**）→
`arp.append_arp(rig_preset='human')` → 按自建 24 骨的关节位置逐根摆 ARP 参考骨 → `arp.match_to_rig()` →
`arp.bind_to_rig('EXEC_DEFAULT')` → 导出 GLB。全流程 21 s（75k 顶点）。

**为什么要按关节摆参考骨、而不是把预设整体缩放**：预设是 1.83 m 直臂人形（手在 x=±0.555），莲是 1.43 m A 姿
（手在 x=±0.26）。整体缩放会同时错肩宽和手位，等于给 ARP 喂一个错误骨架，比出来的差异就不是权重算法的差异了。
这等于把 ARP 摆到它最好的输入上——**对 ARP 有利的偏差，不是不利**。

**手指**：莲是拟物手，没有手指源骨，默认把预设的 5 指按手掌局部坐标系刚体重映射进手掌。做了对照：`--no-fingers`
删掉 38 根手指参考骨后，权重直方图**逐桶相同**、探针结果**完全相同**（34/96、40/48）——手指既没拿到权重，
也没污染结论。（ARP 的 match_to_rig 会按 hand 参考骨重新长出手指，删不干净，但权重确实落在手上。）

**口径**：`glb/glb_probe.py` 把 GLB 导回来，只转 16 根**语义对应**的关节（shoulder / upper_arm / forearm / hand /
thigh / shin / foot / toe，左右各一），±45° × 3 轴，gate 12.9 mm（身高 1.431 m，三份网格完全相同）。

必须锁语义关节（新增 `--bones`）的原因：ARP 真正的形变骨是 `arm_stretch` / `forearm_twist` / `thigh_twist` 这类
辅助骨，`arm.l` / `thigh.l` 这些驱动骨 `use_deform=False`。不点名，量的是"转辅助骨"，不是"抬上臂"。

| 骨架 | 导出关节 | 单骨失败 | 单骨最坏 | 超线边 | 绑定+导出 |
|---|---|---|---|---|---|
| 自建 24 骨（交付） | 24 | 56/96 | 93 mm | 1,674 | — |
| Rigify 31 DEF | 31 | 70/96 | 223 mm | 2,900 | 未记（GLB 是已有产物） |
| **ARP 67 DEF** | **339** | **34/96** | 128 mm | **586** | 21 s |

三条结论：

1. **ARP 的自动权重不是垃圾，单关节是三者里最好的。** 超线边 586 = 自建 24 骨的 1/3、Rigify 的 1/5。
   机制是"沿肢体多切 2–3 段 twist / stretch 骨"，把权重过渡摊平——这正是自建 24 骨缺的东西，
   也说明"加骨"在这个网格上确实换到了形变质量，不是玄学。
2. **但失败的位置只是换了个地方，没有消失。** ARP 把 `Lotus_Head` 的 **9,467 个顶点（长发）**绑到 `spine_01.x`
   （其中 9,351 个离骨 >80 mm），躯干一扭就是一道硬缝；自建版是把头/发网格的 2,277 个顶点绑到上臂（`UpperArm.L` 1,264 + `UpperArm.R` 1,013）。
   两者都是"骨架里没有发丝骨"的同一个病，ARP 只是把病灶从肩移到了腰。
3. **复合姿态不能跨骨架比。** 脊柱段数 2 / 7 / 8，每个都转 45° 会沿链累加（合 90° / 315° / 360°），
   `torso_twist` 的 108 / 199 / 466 mm 比的不是同一件事。这条和 `002-ASSET_STANDARD.md` 里"角度不是质量分"
   是同一个坑的两种写法：**跨骨架只比单关节，复合姿态只做本骨架纵向对比。**

导出代价（比形变更硬的事实）：

| 项 | ARP 的 GLB | 自建 24 骨的 GLB |
|---|---|---|
| 声明的 joint | **339**（含 105 个 `c_*` 控制器） | 24 |
| 真正带非零权重的 joint | **29** | 21 |
| 每顶点影响 | 1–11 骨，**34.7% 顶点 >4**，导出时截到 4 | 1–6 骨，**50.4% 顶点 >4**，同样截到 4 |
| 约束 | 8 IK / 83 COPY_ROTATION / 24 STRETCH_TO **全部不导出** | 无 |

- 339 个 joint 直接超过 Unity 单 mesh 256 的上限；310 个 joint 是空的，纯粹占 skin 矩阵调色板。
- "手感"是 Blender 内的：IK、扭转、拉伸在 glTF 里一律消失，交付物拿到的是纯 LBS + 剩下那 29 根骨。
- 这也解释了为什么不能拿 ARP 的视口表现当验收：和 `.blend` vs GLB 那一节是同一类问题。
- **顺带纠正一个以前没注意的事：交付版自己就有一半顶点超 4 骨**（74,862 个顶点里 37,704 个是 5–6 骨）。
  glTF 只有 4 个 slot，导出必然截断 + 重归一化——这就是莲 `.blend` 43.9 mm / GLB 92.7 mm 的一部分原因，
  不是 ARP 独有的问题。`002-ASSET_STANDARD.md` 第 18/72 行早就写了「每顶点 ≤4 骨」，但交付版 50.4% 顶点不满足；
  导出时被**静默截断 + 重归一化**，GLB 里一律 ≤4，`glb_gate` 看到的就是 PASS——
  **没有任何一处记录「截掉了多少顶点」**。这是标准、工程、闸门三者之间的缺口，比 ARP 更值得补：
  在 `deliver` 里读 `.blend` 的影响数分布，把 `gt4_pct` 写进 `asset.json`。

**两个跑法坑（已固化成 `_rigcheck/arp_headless_patch.py`，幂等）**：

1. `-b` 下 import ARP 会在 `reset_all_controllers.py` 末尾（import 期）读 `bpy.context.active_object`，
   而后台拿到的是 `_RestrictContext`（连这个属性都没有）→ **整个包 import 失败，`bpy.ops.arp.*` 一个都不注册**。
   表象是 `bpy.ops.arp.append_arp` 报 "could not be found"，很容易误判成 Blender 5.2 不兼容。实际只是缺一个 try/except。
2. `_append_arp` 里 `bpy.context.space_data.overlay.show_relationship_lines = False`：后台 `space_data` 是 `None`，
   append 会做到一半抛异常（骨架已经 link 进来，但后续设置没跑）。

**另一个坑（量的层面，不是 ARP 的）**：`arp_trial.py` 第一次跑把三个 mesh 的 `matrix_world` 清成了单位矩阵。
莲的 `Lotus_Head` 是 0.46×、`Lotus_Top` 是 0.8×，清掉后头放大 2.17 倍，量出来 height=1.238 m、gate=11.1 mm，
整组数字作废。**解除父子关系必须保留世界矩阵**，否则闸门线跟着网格尺寸一起漂。

复现：

```
python _rigcheck/arp_headless_patch.py D:/GameDev/sandbox/arp_addons
blender -b --python _rigcheck/arp_trial.py -- --blend "…/莲-50k-最终绑定.blend"         --out-blend legacy/lian_graft/_arp_lian.blend --out-glb legacy/lian_graft/_arp_lian.glb
blender -b --python _rigcheck/glb/glb_probe.py -- --glb legacy/lian_graft/_arp_lian.glb --out r.json         --bones "shoulder.l,shoulder.r,arm.l,arm.r,forearm.l,forearm.r,hand.l,hand.r,thigh.l,thigh.r,leg.l,leg.r,foot.l,foot.r,toes_01.l,toes_01.r" --poses
```

## 七、工具边界（外部口径，2026-11 核对，未在本机逐个实测）

| 工具 | 定位 | 对我们的短板 | 门槛 |
|---|---|---|---|
| Rigify（Blender 自带） | 手配 metarig → 生成控制骨架 + 骨热权重；非 AI | 缺手指/发丝/裙骨；metarig 比例要手调；DEF 骨带约束，只能量 GLB | 免费，已用 |
| `ARMATURE_AUTO`（骨热） | 一键骨热权重 | 单壳、远离骨、非流形处靠可见性猜 | 免费，已用 |
| Auto-Rig Pro | 商业插件，强在重定向 + 游戏导出预设 | 骨链仍要手加；商店标 Blender 2.93–5.1（本机 5.2 待验） | 付费 |
| Mixamo | 免费、humanoid only、网页 | "翅膀/尾巴这类多余部件会破 rig"（厂商口径）——长发/大袖同理；上传面数不现实 | 免费，需 Adobe 号 |
| AccuRIG 2 | 免费 Windows 桌面、humanoid，可手动微调 | 导出要 ActorCore 账号；比例偏标准体型 | 免费 |
| UniRig / SkinTokens（MIT） | 本地 CUDA，一次预测骨架 + 权重，支持人/兽/物 | 研究代码 / CLI；不会替你决定"头发给头还是胸" | 本地 GPU（建议 8 GB+） |
| Tripo 自动骨骼 | 生成侧一站（网格 + 基础人形骨架），桥已装 | 只覆盖新资产；VRM 骨要专业会员 | 订阅 |

**共同短板一句话：没有一家会自动生成"头发 / 裙摆 / 大袖"的二级骨链**——而这正是丛雨、独角兽、莲的全部问题所在。
autorig 解决的是"没有骨架"，不是"骨架里没有发丝骨"。

## 八、决策

| 场景 | 做法 |
|---|---|
| 新资产（Tripo/生成，T-pose，分件，3–8 万面） | **用现成的**：Tripo 基础骨架或 Rigify 带手指 metarig + 骨热；先过 `002-ASSET_STANDARD.md` 六条（骨 ≥60、分件、表情），再 `deliver` |
| 老资产（1.43M 面、17–34 骨、单壳） | **不要试 autorig**：先 `run.py budget`，不过就 decimate + 重分件，再谈绑定。autorig 只会把同样的错摊得更平滑 |
| 想要 ARP 那种单关节表现 | **先给自建骨架加 1 段 twist 骨**，别整包换 autorig：ARP 的优势来自"肢体内多切 2–3 段"，代价是 339 个 joint 和 11 骨/顶点 |
| 自研权重脚本（`geodesic_bind.py` / `island_motion_bind.py`） | 先跑一次 `ARMATURE_AUTO` 当 baseline，量同一套探针；赢不了就别继续调参 |
| 闸门（`run.py deliver`） | **不重复**：没有现成工具输出"每骨 ±45° 的边长毫米增量"，glTF-Validator 只查 schema，VRChat/Unity 只查预算与 humanoid 映射 |

## 九、待办

1. `deliver` 的形变步改成量 GLB（`glb/glb_probe.py` 已通，150k 顶点 8 s），并把四份 `asset.json` 的形变数字重算一遍。
   重算前先知道：丛雨的 `.blend` 数字里含 1.85× 双重形变、莲的含 corrective 平滑（探针已分别报警，不会再静默）。
2. Rigify 带手指 metarig 试一次：DEF 能否 ≥60、探针不炸——这是"新资产该用哪套 autorig"的最后一块拼图。
3. ~~20 个 PMX 随机样本跑成"商用基线带"（现在只有 4 个）~~ → **已完成，见 `docs/1085`**：20 件 PMX 同口径（mmd_tools→GLB→glb_probe rev3）分位带；结论是商用件裸蒙皮 p99 超线率中位 0%、但 20/20 仍判 FAIL（spike 线），判断绑好绑坏要看 p99/Σ超线边分位，不看单体 verdict。
4. ~~自建 24 骨加 twist 骨的 A/B~~ → **已用第十节回答**：不用改骨架，把 ARP 的权重按骨段投票摊回 24 骨，
   单骨最坏 92.7 → 46.8 mm、超线边 1,674 → 390，骨架仍是 24 joint。
5. 若要试神经蒙皮：本机 4050 6 GB 跑 UniRig 是边缘，先拿 50k 面的莲试，别直接上 1.43M。

## 十、接回去：ARP 的权重装进自建 24 骨（2026-11-27）

第六节的结论是"ARP 单关节最好，但导出 339 joint 不能交付"。那么问题就变成一句：
**能不能只搬它的权重，不搬它的骨架？** 能，而且搬回来以后比原版好一大截。

**做法（`_rigcheck/arp_graft.py`，一个命令 5 s）**：打开 ARP 已绑好的工程 → 从交付 blend 只 append 回
`Lotus_Rig`（24 骨）→ 把顶点组权重按映射摊到 24 骨上 → 每顶点裁到 4 骨并归一 → 导 GLB。
网格、骨架、闸门都不变，**唯一动的变量是权重来源**，这是本项目里最干净的一次 A/B。

**映射不能"一根骨对一根骨"**，这是本节唯一的技术点。ARP 的 `spine_01` 跨骨盆到腰、`forearm_stretch`
跨肘、`c_arm_twist_offset` 骑在上臂/前臂之间——整根判一个目标必然丢一段。第一版按骨段最近，
量出来的结果是 `head.x → Neck`、`toes_01 → Foot`、`forearm_stretch → UpperArm`，头会跟着脖子骨走。
改成**骨段均匀采样 9 点、每点投给最近的自建骨，票数比例就是分配系数 α**：

```
spine_01.x   → Hips 0.56, Spine 0.44          # 跨两段，按高度自然拆
spine_02.x   → Chest 0.78, Spine 0.11, Neck 0.11
forearm_twist.l → ForeArm.L 0.89, Hand.L 0.11
head.x       → Head 0.89, Neck 0.11
root.x       → Root 0.56, Hips 0.44           # 见下面第三条坑
```

**三个跑法坑**：

1. **不能拿"顶点组存在"当"有权重"。** ARP 给 67 根骨都建了组，其中 38 个是 `c_index2.l` 这类控制器，
   压根没跟 `match_to_rig` 走（还留在 1.83 m 预设位）。按位置映射时它们以 **2,045 mm** 的距离乱指，
   日志里一片 `FAR c_middle2.r → Hand.L`。真正的判据是权重和 > 1e-3，过滤后是 29 根。
2. **`libraries.load` 不会把对象 link 进场景。** append 回来的骨架不在 view layer 里，
   设 `active` 直接报「视图层不包含对象」，导出也不会带上它。
3. **中轴骨要单独护住。** `root.x` 是从原点到骨盆的长骨，采样点全在 x≈0 的中线上，
   最近的自建骨却是左右大腿——实测被投成 `Thigh.L 0.33 + Shin.L 0.33`，等于把全身根骨分给了左腿。
   修法是采样点 |x| < 30 mm 时只在"首尾都在中线上"的骨（Root/Hips/Spine/Chest/Neck/Head）里选。

**结果（同一份网格、同一套 16 语义关节 ±45°、同一 gate 12.88 mm）**：

| 版本 | 导出 joint | 失败姿态 | 最坏 | 超线边 | >2× 线 | p99 |
|---|---|---|---|---|---|---|
| 自建 24 骨（骨热权重，交付版） | 24 | 56/96 | 92.70 mm | 1,674 | 479 | 18.42 |
| Rigify 31 DEF | — | 70/96 | 333.85 mm | 2,900 | 1,342 | 29.08 |
| ARP 67 DEF（原样导出） | **339** | **34/96** | 145.20 mm | 586 | 284 | 6.43 |
| **ARP 权重 → 自建 24 骨（接回）** | **24** | 44/96 | **46.79 mm** | **390** | **34** | 6.62 |

> 列义变更（2026-12-02）：`导出 joint` 改认探针报告当轮自记的 `bones_deform`，GLB 在盘时只做交叉核对
> （`graft_summary.py`）。所以 Rigify 行不再是 `—` 而是 **31**；own24 基件（`莲-50k-最终绑定.glb`）已不在盘，
> 该格 24 来自报告而非二进制——**行不再依赖 417MB 试验件存活**。

**现况补行（2026-12-02 拍板「改指现交付件」）**：上表四行的前提是「同一份网格 + 同一 gate 12.88 mm」，
而莲的现交付件 `lian_tri_animated.glb` 是**另一份网格**（Tripo 三角面重做线，48,248 面 / 73 根 skin joint）、
**另一个 gate**（身高 0.9995 m → 9.0 mm）。**不能与前四行同列比**，只作现况读数：

| 版本 | 导出 joint | 超线姿态 | 最坏 | 超线边(峰值) | Σ超线边 | p99 |
|---|---|---|---|---|---|---|
| 现交付件（Rigify DEF，切 16 等价骨，不含 `.001` 拉伸链） | 73 | 31/96 | 98.65 mm | 129 | **1,544** | 1.54 |

切片源是交付时固化的全量探针 `reports/ch_lian_deform.json`（已出库，按 docs/219 料不进库；438 姿态 = 73 骨 × 6 轴向 ±45°，
最坏 DEF-spine Z−45 268.47 mm，与 `asset.json` 的 `checks.deform_probe` 同一轮）。
取 `DEF-{shoulder,upper_arm,forearm,hand,thigh,shin,foot,toe}.{L,R}` 16 根 = 96 姿态，与上表协议同形。

**这条给的是「成对读」的活例**：现交付件峰值 98.65 mm 比当年 graft 实验的 46.79 mm **更坏**，
但 Σ超线边 1,544 比 own24 基线的 11,985 好 7.8 倍、也比 graft 实验的 2,891 好——
只看峰值会得出「变差了」，只看超线边会得出「变好了」，两个数一起读才是：**撕裂范围收敛、个别关节峰值仍高**。

四条结论：

1. **能接回去，而且接回来比原版好。** 最坏 92.70 → **46.79 mm**（腰斩），超线边 1,674 → **390**（−77%），
   p99 18.42 → 6.62（−64%）。joint 仍是 24，Unity 256 调色板上限、VRChat 的骨预算都不再是问题。
   Rigify 那行用的是 16 语义关节口径（333.85）；第六节表里的 223.06 是全 DEF 骨口径，两者别混着比。
2. **失败姿态数没赢 ARP 原样（44 vs 34），但那不是质量分。** 单骨超 gate 的计数对"有一根顶点超一点"
   和"一万条边超一倍"一视同仁；真正有判别力的是最坏值、超线边数、>2× 线数——这三项 graft 版全胜，
   连"ARP 原样"也赢。`>2× 线` 从 479 掉到 **34** 是最能说明问题的一格：交付版有 479 条边在抬肩时被拉过 25.8 mm，
   ARP 权重摊平后只剩 34 条。
3. **ARP 的价值在权重，不在骨。** 它的 twist/stretch 骨合并进主骨后，摊平效果没有消失（gt_edge 反而从 586 降到 390），
   因为原来的 145 mm 最坏值就出在 `arm.l` 与 `arm_stretch.l` 两套骨之间的相对错位上——合并成一根反而少了一次打架。
   所以"想要 ARP 那种单关节表现"的正确做法不是换骨架，而是**换权重**。
4. **它的病一条没治。** 长发被绑在脊柱上的病灶原样保留（`spine_01` 的 11,665 权重量按 0.56/0.44 拆给 Hips/Spine），
   只是从"头跟着腰扭"变成"头跟着胯扭"。`Shoulder.*` 仍是 graft 版最坏位置（46.79 mm，390 条超线边）——
   骨架里没有发丝骨、没有袖骨，换谁的权重都一样。

**顺带补上闸门的一个缺口**：`glb_gate` 之前不查 skin 的 joint 数，ARP 那份 339 joint（310 个空组）是 **PASS**。
Unity 单个 skinned mesh 的调色板上限是 256，超出会拆分或报错，而闸门一声不响。已加 `JOINT_PALETTE`
（WARN，非 FAIL——UE 上限更高、glTF 本身不设限）：ARP 原样现在是 `WARN JOINT_PALETTE`，graft 版仍 PASS。

**还剩的账**：graft 版有 42,938 / 74,862（57.4%）顶点在合并后超过 4 骨、被裁到 4 骨并重归一。
这份 GLB 里是干净的（≤4 骨、权重和 = 1），但 `.blend` 里丢掉的那点权重没有记录——
和第九节待办 1 是同一件事：`deliver` 应该把 `gt4_pct` 写进 `asset.json`，别让"裁掉多少"继续是隐形的。

复现：

```
# 注：`莲-50k-最终绑定.blend` 当前已不在盘（`生成基础建模/` 整目录已随交付线迁移消失；
# 复现前需先找回或回 S2 重出该基线文件）。dangling-ok
# 注2：四个试验大件 2026-12-01 从 _rigcheck/reports/ 迁到 _rigcheck/legacy/lian_graft/（省盘 419MB）。
blender -b --python _rigcheck/arp_graft.py -- --arp _rigcheck/legacy/lian_graft/_arp_lian.blend \
  --base "永不枯萎的世界与终焉之花-莲/生成基础建模/莲-50k-最终绑定.blend" \
  --out-blend _rigcheck/legacy/lian_graft/_graft_lian.blend --out-glb _rigcheck/legacy/lian_graft/_graft_lian.glb
blender -b --python _rigcheck/glb/glb_probe.py -- --glb _rigcheck/legacy/lian_graft/_graft_lian.glb \
  --out _rigcheck/reports/autorig_lian_graft_glb.json \
  --bones "Shoulder.L,UpperArm.L,ForeArm.L,Hand.L,Shoulder.R,UpperArm.R,ForeArm.R,Hand.R,Thigh.L,Shin.L,Foot.L,Toe.L,Thigh.R,Shin.R,Foot.R,Toe.R"
python _rigcheck/graft_summary.py        # 四版本一张表 → reports/autorig_graft_summary.json
```
