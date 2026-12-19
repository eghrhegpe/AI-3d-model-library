# 关节来源替换与动作烟测指纹合卷（2026-12-08）

> 主张：U2/U3 准入两条实测归一卷：有现成骨架的件可用 `joints_from_skeleton` 替换 ARP AI 关节步（4/12 件域内、与基线同档）；U3 烟测按证据路径复算 `blend_sha`，重刷权重后旧 `ran` 不再放行。
> 类型：实测
> 前提：朝武芳乃/丛雨/常陆茉子三件 FBX + 莲 GLB 实测（Blender 5.2.3 + ARP AI 1.22）；芳乃现存证据 `e82b9c21a0e5`；`test_bind_gate` 43 项、`test_rig_task` 34 项。
> 证据：三件对拍 45–62mm、438 探针形变同档、三方 GT 对拍；烟测指纹四轮补缝与 12 件阶段回归。
> 边界：`--fingers` 仍走 ARP exe；无骨架件走 `geo_rig`；自动 yaw 搜索已被证伪，yaw/侧别须人定；无 `checks.bindgate` 老账不追溯降级。
> 服役：证据
> 状态：2026-12-08 落地；2026-12-17 两卷合一，原件入 `_archive/` 保号。

## 一、用现成骨架顶掉 ARP AI 关节步（joints_from_skeleton）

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

### 二、实测（3 件，同走 smart_metarig，骨架来源 vs ARP-exe AI 关节）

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

### 三、三个踩过、踩错很贵的坑（新工具已内建处理）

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

### 四、硬边界：骨架可读 ≠ 骨架能当尺子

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

### 五、复现与已知前提

- 纯逻辑单测：`python _rigcheck\tests\tests/test_joints_from_skeleton.py`（46 项，系统 python，无 bpy；
  含 to_stageA 串联、check_complete、别名回退、yaw/趾向/换侧逃生舱，均做过变异测试验证有判别力）。
- 三件对拍脚本与读数留在会话 scratch（`_tmp_jointslice/`，`gitignore` 忽略）；复现按上面跑法逐件跑，
  再 `smart_render + smart_joints` 出 ARP 基线（12-09 实测该基线过 symcheck 零改动，直接可用），
  用 `compare_two.py` 逐骨比（27 骨清单见脚本，head/tail 分别取 max）。
- 关节到网格距离：工具**默认**打印中位/最大与最远关节名；`--diag` 另存逐关节 JSON。
- **`--fingers` 前提**：`smart_metarig --fingers` 依赖的手指推理走 `smart_fingers.py` → `inference_fingers.exe`
  （ARP 的第 4 个 exe，本文「脱 exe」不覆盖它）。默认不启用 `--fingers` 时手指落 `smart_metarig` 模板缩放，
  全链确实不起 exe；启用则 exe 回来了。

### 六、三块待验证据——12-09 全部实测落定

1. **symcheck 修后基线重跑 A/B（水分证伪）**：`fix_joints_sym.py <joints> --obj <mesh> --fix` 三件逐键
   diff 为空——三件 ARP 基线在 ±3cm 容差下本就 PASS（docs/103 中招名单的「崩」是 z 崩到底级，本文三件
   未达病情级）。原「基线带病」的限制不成立，45–62mm 读数是干净的。
2. **形变 A/B（茉子，stageB→GLB→`glb_probe --poses`）**：两版 stageA 各走 `tripo/tripo_stageb.py`（同 410 骨 /
   73 deform / 56 个 UV 岛 heat 全过）出 GLB，438 个逐骨探针：PASS **370（ARP）vs 372（骨架）**；verdict 翻转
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

## 二、motion_smoke 同件指纹与 U3 准入收口

T1 的准入链是「`checks.bindgate.motion_smoke.ran` → 允许 U3」，但 1109 补上的 `blend_sha` 写了**没人读**——这正是本仓老坑「单一事实源定义了却没被消费」：结构绿（字段在）≠ 内容对（判据用了它）。

复现路径（任意 U2 绑权件）：

1. `run.py bindgate --blend X.blend --clip-check 1 --json … --register asset.json` → 账里 `motion_smoke.ran=true` + `blend_sha=a1b2c3…`；
2. 重刷权重，**同一路径**写出新字节的 `X.blend`；
3. `run.py task` 只看 `ran` → 仍进 U3/U4 动作。

旧函数体只读三个字段（`git -C _rigcheck diff` 可复核），所以第 2 步之后没有任何东西会失效——烟测证明的是「某个历史时刻的绑定动起来没塌」，不是「现在这份绑定」。

### 二、判据（唯一入口仍是 `motion_smoke_ok`）

判词顺序与拒绝三档：

1. `motion_smoke.ran != true` → 「动作烟测未跑」；
2. `g6/g8` 任一 `FAIL*` → 「动作烟测 FAIL」（先于指纹，保持老判词可读）；
3. 指纹：取 **`checks.bindgate.blend` + `blend_sha`**（与 `--register` 同层同源），相对路径按 `root`（生产传仓根）解析，复算 `sha256(bytes)[:12]`：
   - 缺 `blend` 或缺 `blend_sha` → 拒（旧登记证不出对应哪一版，fail closed）；
   - 原路径文件不在 → 拒（**不回退搜同名件**，防止拿错身子放行）；
   - `sha` 不一致 → 拒，判词里直接给「须重跑 `bindgate --register`」。

为什么按「证据记的路径」而不是「取第一份 blend」：1109 §二 记过茉子有 9 份 blend。证据自带路径，判据跟随证据，不做目录扫描——多 blend 口径由此绕开，不需要先定「哪份算主件」的新规则。

### 三、实测

| 项 | 读数 |
|---|---|
| `test_bind_gate` | **41 项通过**（原 32 项 + 烟测同件 9 项） |
| `test_rig_task`（新增） | **10 项通过**：同指纹放行 / 重刷后拦 / 缺 sha 拦 / 件丢失拦 / 相对路径解析 / 判词优先级 |
| `run.py stages --check` | 一致（U3 入口判词同步为「已跑 + 指纹一致」） |
| 芳乃现存证据 | 账内 `e82b9c21a0e5`，当前 `fangnai_sym_animated.blend` 复算同值 → **不追溯降级** |
| `run.py task --all` | 12 件阶段与 1109 快照一致（U1 4 / U2 绑骨 6 / U2 绑权 2 / U3 0） |

### 四、顺带修的两处「静默」

1. **测试自己不放行**：`test_bind_gate` 的收口 `if BAD: sys.exit(1)` 原本在 G7 段之后，T1 三条断言在它**下面**——旧版跑完打印「OK 32 项」就结束，T1 断言既不计数也不影响 rc。收口已移到文件末尾（41 项才真正计入）。
2. **`--register` 静默跳过**：旧逻辑在 rc∉{0,1}、缺 `--json`、读数文件没生成时什么都不做，下一轮会误以为「登记过」。现在三档各打一行 `REGISTER_REFUSE`，说明没落账的原因。

### 五、边界与代价

- **bytes sha 最保守**：同一工程仅重存也会换 sha（Blender 会写会话 UUID，1099 实测），代价是多跑一次烟测。选它是因为 `run.py task` 要秒级；几何摘要得开 bpy，等不起。口径：宁可重跑，不认旧读数。
- 反过来，bytes sha 也抓不到「文件没变但语义已变」的操作（比如从外部覆盖权重后重存成完全相同的字节）——概率极低，且那时 `bindgate` 本身就该重跑。
- 资产搬家导致证据路径失效 → 拒，而不是按 basename 全仓找；错误方向必须偏保守。
- 现存 12 件里只有芳乃有 `checks.bindgate` 块且带指纹；其余件没有旧 `ran`，因此这条规则不改变它们的阶段。

### 六、下一步

- T1 至此收口（1108 剩 T3 待积分、T5 已调研、T6 未开工）。
- 若烟测时长成为常态成本，再评估「同件几何摘要」替代 bytes sha（需 bpy，不进秒级 task card）。
- `postbind_suite` 的自动 `--register` 已覆盖主路径；手工跑 `bindgate` 的会话仍需自己带 `--register`，判词会明说缺证据。

### 七、第二轮补缝（2026-12-08，用户复核「rig_task 不比对指纹」）

`motion_smoke_ok` 本身没坏，坏在**调用点覆盖**和**路径口径**：

1. **调用点只服务「还没动作」的资产**：`card()` 把烟测检查挂在 `elif not rig.animations` 下。12 件里 8 件已有 `animations`（丛雨/茉子/芳乃/小春/芦花/两件独角兽/莲），重刷权重后卡片直接跳 S6，旧 `ran` 从未被读。最小复现：有动作 + 旧 ran + blend 改字节 → `stage=S6`，blocker 只有「glb 缺失」，而同一份 `checks` 单独调 `motion_smoke_ok` 返回 False。**文档上一轮「已闭环」的说法只对无动作件成立，此处更正。**
2. **指纹钉在记录路径上**：重绑输出到**新文件**时旧件字节没变、sha 依旧相等，照过。`motion_smoke_ok` 新增 `primary`（账主件 `files.blend`），先比「证据记的件 == 主件」再复算 sha。

三个落地细节（用户指定）：

- **归一化再比**：新增 `same_asset_file(a, b, root)`，相对路径同时按仓根与 `rigcheck-dist` 展开（`files.blend` 相对 `rigcheck-dist` 写、`register` 的 `blend` 相对仓根写），再 `Path.resolve()` 取交集；不直接 `!=`，否则绝对/相对写法会把一致的账误判陈旧。
- **降级即短路**：烟测移到 U2 通过后的公共位置，陈旧时走 `elif smoke_ran and not smoke_ok` 直接落 U2，后面的 U3/S6 分支不再执行——不会出现「U2 + glb 缺失」混合态。
- **空主件放行**：`primary` 为空（老账没写 `files.blend`）→ `same_asset_file` 返回 None，跳过这条比对，保持现状，不把无证据老账一锅端。

判词顺序（在原有三档之后）：

1. `ran` 假 → 「动作烟测未跑」；
2. `g6/g8` FAIL → 原判词不变（先于指纹）；
3. 记录 `blend`/`blend_sha` 缺失 → 拒；
4. `primary` 非空且归一化后不是同一份 → 拒（「记录的是 X，账主件是 Y（归一化后仍不是同一份）」）；
5. 件丢失 / sha 不一致 → 拒（原判词）。

### 实测

| 项 | 读数 |
|---|---|
| `test_bind_gate` | 41 项通过（未改动） |
| `test_rig_task` | **16 项通过**（原 10 + 新增 6）：有动作+重刷 → U2；降级不叠 glb 混合态；绝对 vs 相对同一份不降级；记录≠主件 → U2 且判词点明；`rigcheck-dist` 相对 vs 仓根相对归一化相等 |
| 12 件回归 | 与 HEAD 版 `card()` 逐件 diff：**NO_DIFF**（U1 4 / U2 绑骨 6 / U2 绑权 2 / U3 0） |
| 芳乃 | 唯一有证据件，`same_asset_file` 归一化后 `True`，sha `e82b9c21a0e5` 一致 → 不降级 |
| `toollint` | 仍 FAIL，均为存量/他文件（`baseline_store`、`shot_turnaround`、`split_head_body`、`build_head_crop*`、`tools/asset/manifest.py`）；本轮三文件无新增项 |
| `docs_lint` | 仍 1 条（`docs/README.md` 缺失），存量 |

### 仍未覆盖

- `files.blend` 指向的主件**本身**被就地重存（同路径换字节）仍靠 sha 拦；若重绑输出新件而账主件字段没跟着改，判词会拒——但它只能拒绝，不能替你决定「哪份算主件」，主件更新是 `deliver`/`manifest` 的活。
- 无 `checks.bindgate` 的老账（12 件里 11 件）保持原阶段，不做追溯降级；这些件要进 U3 仍必须先跑 `bindgate --register`（无动作件已如此，有动作件在 S6 前不强制）。

### 八、第三轮：把「读数归属」从烟测推广到全部准入证据（2026-12-08）

继续排查同一类洞（字段写了、消费端没读），又抓到三条，都跟「结构绿 ≠ 内容对」同源：

1. **整闸 verdict 没人读**：`motion_smoke_ok` 只看 `motion_smoke.g6/g8`。芳乃账上 `verdict=FAIL`、`g6/g8=OK` → 判据返回 `True`，等于把「U2b 绑权通过」偷换成「动作两项没红」。实测该件确实返回「G6 OK / G8 OK / sha e82b…」。
2. **GATE_REV 没人读**：`checks.bindgate.rev` 只在登记时写入，判据从 2→3→4 升过三次，旧 rev 的 PASS 仍被当现行结论；`RULE_SOURCES` 里也漏了 `bind_gate`，纯 Python 侧连「当前是第几版」都读不到。
3. **读数没有被测件归属**：`reports/split/*.json` 没有 `file`，`probe_deform` 报告其实一直写 `blend`，但 `manifest` 固化 `checks.deform_probe` 时把它丢了。于是读数按**资产名**索引——一件资产 9 份 blend、多套服装时，旧读数会被当成现在这份的判词。实测 4 件已交付资产被 REV 1 的整模读数钉在 U1，5 件被无归属的「坏姿态 37–72%」打回 U2。

### 口径与修法

- `motion_smoke_ok` 判词顺序：`ran` → `G6/G8` → **整闸 verdict** → **GATE_REV** → 件指纹（sha / 主件路径）。`RULE_SOURCES` 增 `bind_gate`、`split_gate`。
- 新增 `_reading_applies(rep, primary, root, rev_key, cur_rev)`：判据版本不同 / 没记被测件 / 被测件与账主件不同 → 读数不作数。`same_asset_file()` 归一化四种写法复用。
- 生产侧补归属：`split_gate.probe_blend`、`split_audit` 增 `file`（仓相对）与 `src_sha`（16 位）；`probe_deform` 增 `src_sha`；`manifest` 固化时把 `blend/src_sha` 带进 `checks.deform_probe`。
- **阶段口径校正**：U1 是**绑定前**准入。`rig_task` 只在 `rig.joints` 为空时用拆件读数卡 U1；已绑件把拆件读数降为「注意：仅追溯」，无归属的探针坏姿态数也降为「注意：不可归属，不作 U2 准入门槛」。
- `card()` 扫盘合并成一次遍历（原两次 `rglob`）：`task --all` 实测 **5.7s → 1.08s**。

### 实测

| 项 | 读数 |
|---|---|
| `test_bind_gate` | 41 项通过 |
| `test_rig_task` | **32 项通过**（原 21 + verdict/rev/拆件归属/探针归属/已绑件 11 项） |
| `test_split_audit` / `test_split_gate` / `test_manifest_selfcheck` / `test_ledger_metrics` | 12 / 16 / 34 / OK |
| 芳乃实跑 `split_audit`（bpy 5.3，headless 2.1s） | `file`、`src_sha=e82b9c21a0e5a279`、`gate_rev=3`、`verdict=SPLIT_FAIL_REGEN` |

12 件新快照（旧版是 U1 4 / U2 绑骨 6 / U2 绑权 2）：

| 阶段 | 件 |
|---|---|
| S6 交付 | 丛雨、茉子、小春、芦花、莲（5） |
| U2 绑权 | 芳乃（1，整闸 FAIL） |
| U2 绑骨 | 蕾娜、两件独角兽、所长、百可花、静羽（6） |

### 代价与边界

- 已绑件不再被历史拆件读数拦住：成品 blend 是**合并后的绑定件**，对成品再跑 `splitgate` 必然 `SPLIT_FAIL_REGEN`（芳乃实测如此）——拆件读数本来就该测**拆件源**（obj/glb），不该测成品。以后读数带 `src_sha`，这类错位能在消费侧直接识别。
- 旧读数（无 `blend/src_sha`）一律降为「注意」而不是硬拦，避免把无证据老账一锅端；要恢复硬门槛，先重跑对应探针。
- 尚未做：`probe_deform` 的 `tool_rev` 还没进 stale 判断（只做了归属）；`split` 读数缺 `gate_rev` 的按旧判据处理，已强制重跑。

### 九、第四轮：脚本层收口（2026-12-08）

同一轮排查里顺手处理四处脚本问题，都不改判词口径：

1. **大文件 sha 不再整块进内存**：`run.py` 登记与 `glb` 指纹对比、`motion_smoke_ok` 复算都还是 `read_bytes()`。`.blend/.glb` 上到 GB 级别就是一次内存尖峰；统一改 `rigcheck_util.sha256_of()`（分块 1MB，值不变）。
2. **`--register` 证据卫生**：读数落在 `/tmp` 时账里只剩 verdict，报告没了就查不回「哪条 G 红」（芳乃旧账就是 `/tmp/s3_fn/bindgate.json`）。现在仓外读数直接 `REGISTER_REFUSE`；同时把 `failed`（G1–G8 里红的代号）固化进 `checks.bindgate`，报告被清理也能读出未过项，判词从「绑权门禁 FAIL」变成「绑权门禁 FAIL（未过项 G1/G7）」。
3. **`rule_rev` 加缓存**：AST 读判据常量约 5ms/次，`task --all` 一件问两次；判据文件在一个进程里不会变，`lru_cache` 后 `task --all` 1.08s → **0.97s**。
4. **S6 也看最后一道**：有 `.glb` 不等于能出库。`glb_gate` FAIL 的件现在在「S6 交付」态亮红并给 `glbgate` 命令；原先只判「glb 缺失」。

实测：`test_bind_gate` **43 项**、`test_rig_task` **34 项**、`test_manifest_selfcheck` 34/34；12 件阶段不变（S6 5 / U2 绑权 1 / U2 绑骨 6）。toollint 各项计数与上一轮一致，无新增。边界：旧的 `/tmp` 登记不追溯，只对新登记生效。

### 十、复核五条边角（2026-12-08）

1. **缓存与测试**：`rule_rev` 不再按 key 裸缓存，改按 `(path, mtime_ns, size)` 缓存——判据文件被改，键就变，缓存自动失效；`test_rule_rev` 新增「写 fake 判据 → 再断言」用例，不依赖调用方记得 `cache_clear()`。
2. **旧账 `failed` 容错**：列表 / 字符串 / 缺失三态都处理；缺 `failed` 时判词退回「绑权门禁 FAIL」，不会渲染出「（未过项 ）」；字符串 `"G6"` 也不按字符拆成 `G/6`。两条断言在 `test_rig_task`。
3. **落点口径收紧**：新增 `is_reports_under(rel, sub)`，`--register` 只认 `reports/bindgate/` 与 `_rigcheck/reports/bindgate/`；`docs/`、`assets/`、`/tmp` 一律拒。6 条纯函数用例在 `test_bind_gate`（含 `bindgate2` 不算 `bindgate/` 的边界）。
4. **分块 sha 边界**：`sha256_of` 增加 `chunk_size` 参数；新增 `test_sha256_of` 8 项——空文件、恰好 1MB、1MB+1、块大小 1/7/4096/1MB 四种结果一致、`full=True` 等价、`short=12`、缺件返回 None。
5. **上轮三条回归用例在案**：`test_rig_task` 的 5b「有动作 + 重刷权重 → 仍降 U2」、5c「绝对 vs 相对同一份 → 不降级」、5d「记录路径 ≠ 账主件 → 降 U2」、5e「rigcheck-dist 相对 → 仓根相对 归一化相等」，均在 34+2 项内。

## 三、原件索引（`_archive/`，保号留档）

- [`2026-12-08-joints_from_skeleton.md`](_archive/2026-12-08-joints_from_skeleton.md)
- [`2026-12-08-motion_smoke_fingerprint.md`](_archive/2026-12-08-motion_smoke_fingerprint.md)
