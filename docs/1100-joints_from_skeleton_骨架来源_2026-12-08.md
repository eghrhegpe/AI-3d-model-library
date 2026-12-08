# 1100 · 用现成骨架顶掉 ARP AI exe 的关节步：joints_from_skeleton 三资产对拍（3/12 件可行路径）

> 一句话：把 `smart_metarig` 的关节来源从「调 ARP AI 推理 exe」换成「读现成 Tripo 骨架」，三件资产实测管线全通、与 ARP-exe 基线逐骨 head 差 45–62mm（tail 口径最坏 71.5mm）；但这只覆盖「有整件人形骨架 FBX 的件」（树上仅 3/12 件），无骨架件这条路救不了，且**只验了摆位，未验形变**。
> 服役：现役
> 来源：本机实跑（朝武芳乃/丛雨/常陆茉子 三件，Blender 5.2.3 + ARP AI 1.22）+ 三代理审查（代码/规约/方法学，2026-12-08）
> 状态：12-08 建、同日按审查修订；仅换关节来源、权重/动作未动；**待办见 §六**（修后基线 A/B、glb_probe 形变 A/B、Tripo-vs-GT）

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
    --obj <mesh.obj> --fbx <rig.fbx> --out joints.json [--diag diag.json]
blender -b --factory-startup -P _rigcheck\smart_metarig.py -- ^
    --in <mesh.obj> --joints joints.json --out stageA.blend --drop-face
```

## 二、实测（3 件，同走 smart_metarig，骨架来源 vs ARP-exe AI 关节）

| 资产 | 关节到网格 中位/最大 | 管线（metarig 无缺骨/报错） | A/B 最大骨位差 head | 最大差落在 head | tail 口径最坏 |
|---|---|---|---|---|---|
| 朝武芳乃-校服 | 13.8 / 37.0 mm | ✅ | 45.5 mm | foot.L | **71.5 mm**（hand.R） |
| 丛雨-和服 | 4.7 / 26.7 mm | ✅ | 61.5 mm | foot.L | 68.6 mm（hand.R） |
| 常陆茉子-校服 | 11.2 / 38.0 mm | ✅ | 58.7 mm | foot.R | 55.3 mm（hand.R） |

关节到网格 >20mm 的只有 pelvis/neck/thigh（本就埋在体内）与 head_tip（贴网格顶），属正常。
逐骨比的是 27 根（`compare_two` 自己的清单，含 pelvis.L/R）；head 差 = 骨起点，tail 还含方向×骨长放大
（`smart_metarig` 的 `hand.X = wrist + (hand_tip−wrist)×0.45` 会放腕部误差），**报数必须带口径**。

**两条口径限制（方法学审查钉的，别把这张表读成「同档」）**：

1. **ARP 基线是未过 `joints_symcheck` 的原始版**。三件恰在 docs/103 的「同批中招名单」（马尾偏右、大袖），
   基线自身带已知侧偏，所以 45–62mm 里混着「vs 坏配置 ARP」的水分，量不出「Tripo vs 修后 ARP」。
2. **只测了摆位（stageA），没测形变**。交付质量的尺子是 `glb_probe --poses`（红线 4），本文未跑——
   「管线全通」只到 stageA 不报错为止。
3. **三件同源**：同一《千恋万花》Tripo p2 代、同一 41 骨模板、同归一化身高。这实际是
   「1 套骨架模板 × 3 个网格」，不是 3 套独立骨架——「跨资产稳」的证据强度到此为止。
   另：茉子实测是「骨架 FBX 出自校服4、网格绑的校服3」，高度归一化掩盖了变体差。

与 docs/103「ARP 对 GT 30–45mm」相比，本文 A/B 是同量级；**但方向（Tripo 是否更糙）未经 Tripo-vs-GT 验证，
本文不下结论**——两误差可能部分相消。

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

## 四、硬边界：只覆盖「有整件人形骨架 FBX 的件」

树上 12 个资产里**只有 3 个带整件人形骨架 FBX**（上面这 3 件，42 个 FBX 全量扫过）。其余的准确状态：
莲的 `…带动作.glb` **有 42 骨 Tripo 骨架**、17 个必需关节全可解析（工具当前只吃 FBX，GLB 路未实现）；
小春/独角兽系是分件 FBX 或纯网格 GLB（无 skins/joints）；混元 4 件无任何 3D 骨架。
要覆盖无骨架件只能上**骨架预测模型**（SkinTokens，需 ≥14GB 显存，`docs/1013`/`docs/1060`），
或回退到手写摆位字典（`stageA_place.py` 那路——**资产工作目录里的一次性脚本，不在 `_rigcheck/`**，
照抄路径会找不到，`docs/1022`）。这与 `docs/1013 §六/§十` 定调一致：模板法是单件人形的正解，
神经法解决的是「没有骨架」——本文那条「零硬件、本机出 stageA」的路线即 1013 §六 预告的实现落地，
判词以 1013 §六 为准，本文只补三资产读数。

**与 docs/130 不冲突**：130 判「不用 Tripo 的骨」说的是**权重与整套绑定**（主骨 0 权重、twist 代偿，130/113 已证不可用）。
本工具只取它的**关节坐标**当尺子摆 metarig，权重仍走 Rigify heat——不是推翻 130。

## 五、复现与已知前提

- 纯逻辑单测：`python _rigcheck\test_joints_from_skeleton.py`（35 项，系统 python，无 bpy；
  含 to_stageA 串联、check_complete、别名回退，均做过变异测试验证有判别力）。
- 三件对拍脚本与读数留在会话 scratch（`_tmp_jointslice/`，`gitignore` 忽略）；复现按上面跑法逐件跑，
  再 `smart_render + smart_joints` 出 ARP 基线（**注意：与本文同口径 = 未修 symcheck 的原始版；修后基线见 §六**），
  用 `compare_two.py` 逐骨比（27 骨清单见脚本，head/tail 分别取 max）。
- 关节到网格距离：工具**默认**打印中位/最大与最远关节名；`--diag` 另存逐关节 JSON。
- **`--fingers` 前提**：`smart_metarig --fingers` 依赖的手指推理走 `smart_fingers.py` → `inference_fingers.exe`
  （ARP 的第 4 个 exe，本文「脱 exe」不覆盖它）。默认不启用 `--fingers` 时手指落 `smart_metarig` 模板缩放，
  全链确实不起 exe；启用则 exe 回来了。

## 六、待办（把「可行路径」升格成「可替换」还差三块证据）

1. **ARP 基线改用修过 symcheck 的版重跑 A/B**（`joints_symcheck.py` / `fix_joints_sym.py --fix`，docs/103 纪律）——
   否则差值含基线水分。
2. **stageB→GLB→`glb_probe --poses` 的 A/B**——摆位差 45–72mm 会不会传进交付读数，没量过就不配说替换成立。
3. **Tripo-vs-GT 目检**（茉子有现成手写 GT 与侧视图画线法，docs/103 §42–44）——定「糙不糙」的方向。
