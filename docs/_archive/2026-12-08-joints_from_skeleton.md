# 2026-12-08 · 用现成骨架顶掉 ARP AI exe 的关节步：joints_from_skeleton 四资产实测（4/12 件可行路径）

> 一句话：把 `smart_metarig` 的关节来源从「调 ARP AI 推理 exe」换成「读现成 Tripo 骨架」，三件 FBX 摆位对拍差 45–62mm、**形变 A/B（茉子，438 探针）同档偏平**（PASS 370 vs 372，互有翻转），莲（42 骨 GLB）经显式 `--yaw/--swap` 全链闭合；但只覆盖「有整件骨架可读的件」（4/12），无骨架件这条路救不了。
> 服役：证据
> 来源：本机实跑（朝武芳乃/丛雨/常陆茉子 三件 FBX + 莲 GLB，Blender 5.2.3 + ARP AI 1.22）+ 三代理审查（代码/规约/方法学，2026-12-08）+ §六三块证据实测（2026-12-09）
> 状态：12-08 建（原领 1100 号，12-09 撞号改日期名——1100 归 visual_proof_chain 先领者）、同日按审查修订；12-09 §六三项落读数（symcheck 水分证伪 / 形变同档 / 对 GT 方向）+ GLB 输入与 --yaw/--swap 逃生舱；12-09 与 `ADR-009`/`geo_rig` 建立输入域分工交叉引用（§四）；权重/动作来源未动

## 一、为什么做、做到哪

绑定链首选摆位路线是 `smart_render → smart_joints → smart_metarig`，其中**只有 `smart_joints` 会启动
`AutoRigPro\AI\inference\*.exe`**——这是默认交付路径里唯一一处硬依赖付费 ARP 软件的地方（`u2-bind-core` §两条摆位路线；
手指路线除外，见 §五末）。`smart_metarig` 只吃一个 `joints.json`（ARP 帧 + 17 个固定 key），所以只要把「关节从哪来」换掉，
ARP 就能从这条路径退出。新工具 `joints_from_skeleton.py` 干的就是这件事：读一个现成骨架（Tripo FBX 的
41 骨），按「子骨 head = 关节」映射成 `joints.json`，不再起 ARP exe。

> 契约注记：ARP 实际写 18 键（多一个 `chin`），`smart_metarig` 只按名取 17 个、`chin` 靠**静默忽略**不炸。
> 本工具出 17 键同样能过，但这是容错不是契约——若 `smart_metarig` 将来开始读 `chin`（face 子树已在其内），
> 用本工具的 json 会 KeyError。

跑法（换掉 `smart_joints` 那一步，其余不变）：

```
blender -b --factory-startup -P _rigcheck\joints_from_skeleton.py -- ^
    --obj <mesh.obj> --fbx <rig.fbx|rig.glb> --out joints.json [--diag diag.json]
blender -b --factory-startup -P _rigcheck\smart_metarig.py -- ^
    --in <mesh.obj> --joints joints.json --out stageA.blend --drop-face
```

42 骨 GLB 系谱（莲）多两个显式逃生舱：`--yawprobe` 打四候选读数 → 人定 `--yaw 0|90|180|270`，
侧别反了再加 `--swap yes`（莲实测 `--yaw 180 --swap yes`，§四）。默认零参数=41 骨 FBX 原行为。

## 二、实测（3 件，同走 smart_metarig，骨架来源 vs ARP-exe AI 关节）

| 资产 | 关节到网格 中位/最大 | 管线（metarig 无缺骨/报错） | A/B 最大骨位差 head | 最大差落在 head | tail 口径最坏 |
|---|---|---|---|---|---|
| 朝武芳乃-校服 | 13.8 / 37.0 mm | ✅ | 45.5 mm | foot.L | **71.5 mm**（hand.R） |
| 丛雨-和服 | 4.7 / 26.7 mm | ✅ | 61.5 mm | foot.L | 68.6 mm（hand.R） |
| 常陆茉子-校服 | 11.2 / 38.0 mm | ✅ | 58.7 mm | foot.R | 55.3 mm（hand.R） |

关节到网格 >20mm 的只有 pelvis/neck/thigh（本就埋在体内）与 head_tip（贴网格顶），属正常。
逐骨比的是 27 根（`compare_two` 自己的清单，含 pelvis.L/R）；head 差 = 骨起点，tail 还含方向×骨长放大
（`smart_metarig` 的 `hand.X = wrist + (hand_tip−wrist)×0.45` 会放腕部误差），**报数必须带口径**。

**口径限制（方法学审查钉的；1、2 两条 12-09 已实测落定）**：

1. ~~ARP 基线未过 symcheck，45–62mm 含水分~~ → **实测证伪**：`fix_joints_sym.py --fix` 对三件
   ARP 基线逐键零改动（芳乃判级 none，脚踝镜像和 3.3cm 超 3cm 容差但右臂链未崩、镜像不适用；
   丛雨/茉子对称全 PASS）。基线在 symcheck 口径下本就合格，A/B 差值不含「vs 坏配置」的水分。
2. ~~只测了摆位没测形变~~ → **12-09 已补**，见 §六.2：茉子 stageB 两版 `glb_probe --poses` 438 探针
   形变同档偏平。
3. **三件同源**：同一《千恋万花》Tripo p2 代、同一 41 骨模板、同归一化身高。这实际是
   「1 套骨架模板 × 3 个网格」，不是 3 套独立骨架——「跨资产稳」的证据强度到此为止。
   另：茉子实测是「骨架 FBX 出自校服4、网格绑的校服3」，高度归一化掩盖了变体差。

与 docs/103「ARP 对 GT 30–45mm」相比，本文 A/B 是同量级；**方向（谁更贴 GT）12-09 已测**：
茉子三方对拍 Tripo 骨架反而略优于 ARP（见 §六.3），n=1，不外推。

## 三、三个踩过、踩错很贵的坑（新工具已内建处理）

1. **别猜 euler 顺序对齐帧**。`rotation_euler=(90,0,90)` 的实际矩阵不是手推的 `Rz@Rx`。正解：把 OBJ 按
   `smart_metarig` 同款流程导入，用同一批顶点「旋转前/后」世界坐标做 **Kabsch 刚体拟合**（拟合残差实测
   0.000mm），再套到关节上。注意：**残差 0 是恒等的**（同一批顶点拟合同一批），它只证明帧变换没写错，
   不证明关节落点对——落点防线是 `closest_mm` 自检（工具默认打印，>150mm 报 WARN）。
2. **Tripo 的 `Head` 骨很短**，其 tail（z≈0.81）不是头顶，直接用会让脖/头链短一截（实测差 169mm）。
   改用**网格顶 z2 + 颈 xy** 当 head_tip，差值降到 ~56mm。z2 是**全局 bbox 顶**，带帽/高髻件会被拉高，
   该取舍已内建、读数按件看。
3. **左右不能自作主张翻**。Tripo `L_*` 在 stageA 帧落 −X，恰是 GT 的 `.R`（和 ARP 的 "left" 同一个坑）。
   所以 Tripo-left 要直接放 json `left_*`，让 `smart_metarig` 内部那次 swap 去落到 `.R` 骨——
   多翻一次会整条肢体镜像（实测差 510mm）。

## 四、硬边界：骨架可读 ≠ 骨架能当尺子

树上 12 个资产里带**整件人形骨架**的实测盘点（12-09 复核）：
- **3 件带骨架 FBX**（41 骨 Tripo 系谱，§二）：直接反解，零参数。
- **莲带动作 GLB**（42 骨另一版命名）：工具已支持 GLB 输入（按扩展名分发），但它是
  **另一套系谱约定**——rest 朝向与 41 骨版差 180°（趾指 +Y，网格朝 −Y）、`L_*` 落 +X（侧别相反）。
  显式逃生舱 `--yaw 180 --swap yes` 后全链闭合：closest_mm 8.5/86.4、smart_metarig 零报错、
  verify_placement 残差 0.07mm——**第 4 件可用，但 yaw/侧别须人定**（判据见下）。
- 小春/独角兽系是分件 FBX 或纯网格 GLB（无 skins/joints）；混元 4 件无任何 3D 骨架。

**为什么不做自动 yaw 搜索（12-09 实测打回的教训）**：人形 T-pose 网格**前后近对称**，
「关节离网格」的几何分根本分不开 yaw=0 与 180——实测自动搜索给芳乃错选 180°（med 15.2 vs 13.8，
只差 1.4mm），直接打穿已提交的三件管线。`--yawprobe` 把四候选的 med/max/趾向三列打出来供人判
（莲：只有 180 趾向落 −Y 且 med 最低，双信号一致），**定夺留给人**。侧别同理：x 符号判侧在
不对称姿态（抬一手）下会翻车，所以 `--swap yes` 也是显式开关、默认绝不自动。
这与 §三.1「别猜 euler」同源：**帧的自由度只能由实测证据逐个钉死，不能靠打分搜索蒙**。

无骨架件的覆盖（12-09 修订，原文「只能上神经模型」已过期）按输入域分工：
- **无骨架件首选 `geo_rig.py`**（`docs/decisions/ADR-009`，12-08 用户定调）：27 根 `DEF-*` 比例骨直接从网格量
  （不读 joints.json、不经 smart_metarig、不起 exe），与本文是**输入域分治不是竞争**——有现成骨架→本文反解，
  无骨架→geo_rig；本文 §四 的 4/12 覆盖面之外即它的领地。
- 再往上是**骨架预测模型**（SkinTokens，需 ≥14GB 显存，`docs/1013`/`docs/1060`）。
- 手写摆位字典（`stageA_place.py` 那路——**资产工作目录里的一次性脚本，不在 `_rigcheck/`**，
  照抄路径会找不到，`docs/1022`）退居末路。这与 `docs/1013 §六/§十` 定调一致：模板法是单件人形的正解，
神经法解决的是「没有骨架」——本文那条「零硬件、本机出 stageA」的路线即 1013 §六 预告的实现落地，
判词以 1013 §六 为准，本文只补资产读数。

**与 docs/130 不冲突**：130 判「不用 Tripo 的骨」说的是**权重与整套绑定**（主骨 0 权重、twist 代偿，130/113 已证不可用）。
本工具只取它的**关节坐标**当尺子摆 metarig，权重仍走 Rigify heat——不是推翻 130。

## 五、复现与已知前提

- 纯逻辑单测：`python _rigcheck\tests\tests/test_joints_from_skeleton.py`（46 项，系统 python，无 bpy；
  含 to_stageA 串联、check_complete、别名回退、yaw/趾向/换侧逃生舱，均做过变异测试验证有判别力）。
- 三件对拍脚本与读数留在会话 scratch（`_tmp_jointslice/`，`gitignore` 忽略）；复现按上面跑法逐件跑，
  再 `smart_render + smart_joints` 出 ARP 基线（12-09 实测该基线过 symcheck 零改动，直接可用），
  用 `compare_two.py` 逐骨比（27 骨清单见脚本，head/tail 分别取 max）。
- 关节到网格距离：工具**默认**打印中位/最大与最远关节名；`--diag` 另存逐关节 JSON。
- **`--fingers` 前提**：`smart_metarig --fingers` 依赖的手指推理走 `smart_fingers.py` → `inference_fingers.exe`
  （ARP 的第 4 个 exe，本文「脱 exe」不覆盖它）。默认不启用 `--fingers` 时手指落 `smart_metarig` 模板缩放，
  全链确实不起 exe；启用则 exe 回来了。

## 六、三块待验证据——12-09 全部实测落定

1. **symcheck 修后基线重跑 A/B（水分证伪）**：`fix_joints_sym.py <joints> --obj <mesh> --fix` 三件逐键
   diff 为空——三件 ARP 基线在 ±3cm 容差下本就 PASS（docs/103 中招名单的「崩」是 z 崩到底级，本文三件
   未达病情级）。原「基线带病」的限制不成立，45–62mm 读数是干净的。
2. **形变 A/B（茉子，stageB→GLB→`glb_probe --poses`）**：两版 stageA 各走 `tripo/tripo_stageb.py`（同 410 骨 /
   73 deform / 56 岛 heat 全过）出 GLB，438 个逐骨探针：PASS **370（ARP）vs 372（骨架）**；verdict 翻转
   9 坏 / 11 好相互抵消；逐探针 |Δ|max 中位 1.82mm、均值 4.89mm；整体口径同判（failed_poses 68 vs 66，
   failed_p99 4 vs 2，gate 9.0mm 两边同）。最坏差在 `DEF-thigh/shin` 的 ±45°（Δ45–88mm）**但两版同 FAIL**
   ——腿是 heat 权重的老病，不是换关节来源引入的。**结论：摆位差 45–62mm 传到 GLB 形变读数后基本被
   权重吸收，形变层同档。**（脚注：7 组 named_pose 因骨名关键词不匹配被跳过，两版同条件，不影响对比。）
3. **Tripo-vs-GT 方向（茉子三方对拍）**：重跑 `stageA_place.py` 出 GT stageA，与两版对拍。剔除 docs/103
   裁决不可信的 GT 膝/踝后 17 根可信骨：**骨架版对 GT head 均差 27.9mm vs ARP 版 36.2mm**（tail 46.4 vs 51.9）
   ——**方向与「Tripo 略糙一档」相反，Tripo 骨架反而更贴手写 GT**。n=1、且 GT 本身是当年人判基准，
   只够把「糙一档」的说法收回，不够宣布「更优」。

综合 §二 + 本节：对「有骨架 FBX 的件」，该路线在摆位与形变两层都与 ARP exe 基线同档，**替换成立**；
剩余边界是 §四 的覆盖面（4/12）与 §五 的 `--fingers` 前提。
