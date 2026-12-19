---
name: rig-binding
description: 本项目绑定侧入口：U1 白模与拆件适配；U2 骨位、穿模脱体、绑权串权、长壳连续性、发裙开缝和弹簧骨；U3/U4 局部与全身动作（走路插地、甩手）；S6 交付验收与覆盖表。数字绿但图不对查 false-green；「手怎么这么怪」「走路像僵尸」走这里。
agent_created: true
---

> **入口仲裁**：本卡只管绑定侧（U1 → U2 → U3/U4 → S6）。生成侧的事（参考图、UV、贴图、格式、入库）走 `3d-asset-pipeline`；新资产从生成到绑完时，在那边定阶段，进 U2 后切回本卡。

> **编号迁移（2026-12-06）**：`S2 拆件 → U1（扩为「绑定前检查」：白模体检+绑前适配+拆件形态+贴图在位，拆件只是其中一件）`、`S3 绑骨 / S4 权重 → U2（绑骨 / 绑权）`、`S5 动作 → U3/U4（局部→全身）`、`S6 验收不变`、`S4.5 → 外线 Tripo`。规矩同生成侧：数字＝顺序，字母＝并列，不出现小数号。

> **认源（2026-12-06）**：U1/U2 开工只认 `asset.json.files.gen_obj` 指向的最终贴图生成件；`智能网格` 是白模归档，`绑定工作区` 只作交付/对照。`gen_obj` 仍指智能网格而同服装 `贴图生成*` 有同版件时先改指针（`GEN_PTR_STALE`）；开绑只用最终贴图生成件，旧 Tripo 动作件只作预览。

# 绑骨侧入口

> 分工范式同生成侧：**用户描述现象，AI 按手册给下一步**。本文件只做两件事：判定当前阶段、给出该阶段一条命令 + 一份 reference。证据不住在这里。

## 开工三行（每次先写）

- **本轮阶段**：G0 参考图（生成侧，未进绑定线）/ U1 绑定前检查 / U2 绑骨 / U2 绑权 / U2 长壳连续性 / U2 弹簧骨 / U3/U4 动作 / S6 交付验收，一次只推一个。
- **停止条件**：出现什么读数或图就可以收口。
- **读取预算**：最多读 2 份 reference，超了拆下一轮。


**口径归属（D5）**：目标（做到什么算完）、边界（哪些不碰）、先做哪个，这三样只能由用户定；出现这三种未知时先去 `scope-grill` 过一次反问（一次问全、给选项），回本卡再开工。读数、现状、历史判例属可查项，自己跑。
先跑任务卡，它会直接告诉你卡在哪：

```
python3 _rigcheck/run.py task rigcheck-dist/<资产>
python3 _rigcheck/run.py task --all        # 全部资产的工序进度
```

## 阶段决策表

| 用户说 | 阶段 | 读 |
|---|---|---|
| 「这模型能不能进绑定」「白模行不行」「能不能拆」「为什么换不了皮」 | U1 绑定前检查 | [u1-pre-bind-check](references/u1-pre-bind-check.md)（g1gate→rigfit→splitgate→texprobe） |
| 「一具骨架都没有」「从网格建骨」「NO_ARMATURE」 | U2 建骨（U2 前置） | [u2-build-from-geometry](references/u2-build-from-geometry.md)（端点实测→比例定关节→`skel`→section/cover） |
| 「骨架怎么摆」「骨在不在皮里」「角色穿模/脱体」 | U2 绑骨 | [u2-bind-core](references/u2-bind-core.md)（摆位/长壳/换装）+ [false-green](references/false-green.md) §截面法 |
| 「自行绑定」「把某副骨架搬过来」「不用 Tripo 绑」「绑起来总发散」 | U2 搬骨架 | [u2-bind-ladder](references/u2-bind-ladder.md)（B0–B9 固定顺序，一步一闸；九步命令都在该页，主线不重复） |
| 「权重对不对」「手/腿被别处骨头拖走」「为什么抬手带头发」 | U2 绑权 | [u2-weights](references/u2-weights.md) |
| 「接物理就裂」「全刚体没缝，一接物理就大缝」「头顶裂了」「发片穿出去」 | U2 长壳连续性 | [u2-longshell-continuity](references/u2-longshell-continuity.md)（拆件保留、权重走场、`seam_budget` 静态量缝） |
| 「裙子/头发不动」「加弹簧骨」「静息就垂一截」「一动就炸毛」 | U2 弹簧骨 | [u2-spring-shells](references/u2-spring-shells.md)（`rebuild-lian` 一条命令 + 三档 env + 物理三事实） |
| 「IK 哪块最容易崩」「先修哪个部位」 | U3/U4 摸排 | [ik-hotspots](references/ik-hotspots.md)（六类公认难点 × 七姿态实测） |
| 「走路能不能播」「抬腿插地」「手脚甩出去」 | U3/U4 动作 | [u3-u4-motion](references/u3-u4-motion.md) |
| 「IK 到底算不算过」「脚跟不上目标」 | U3/U4 读数 | [ik-acceptance](references/ik-acceptance.md)（四条口径：跟手/拉伸/闭合/对称，两侧取最差） |
| 「Tripo 网页绑的骨架能不能用」「只取动画曲线」 | 外线（Tripo） | [route-tripo](references/route-tripo.md) |
| 「交付声明都验过了吗」「哪些结论没判据」「整体过没过」 | S6 覆盖表 | `python3 _rigcheck/coverage_lian.py`（C0–C14：声明 × 判据 × 状态） |
| 「能不能交」「PASS 到底算不算过」 | S6 交付验收 | [s6-verify](references/s6-verify.md) |
| 「给张图」「数字绿了但看着不对」「一轮全跑完」 | S6 截图编排流 | [s6-verify](references/s6-verify.md) §截图编排流 |
| 「各部位都测一遍」「顺序不对」「腿测时裙挡着」 | 逐部位测试 | [part-suite](references/part-suite.md)（髋→膝→踝→腰→…→裙，自动隔离） |
| 怀疑读数不对 / 绿了但图难看 | 横切 | [false-green](references/false-green.md) |
| 数字绿了但看着不对 / 想知道哪根骨在拖 | 横切 | [troubleshoot](references/troubleshoot.md)（audit→where→forensics 选择树） |
| 件叫什么、角色怎么判、分件边界在哪 | 横切（件角色） | [part-roles](../3d-asset-pipeline/references/part-roles.md)（role 名与 zone 区间的单一真源） |

## 主线命令（按阶段）

```
# U1 绑定前检查（四件事，按此顺序）
python3 _rigcheck/run.py g1gate <obj|glb> --bind-intent bind --json reports/g1gate/<件名>.json  # 白模能不能用（BLOCKED 即止）
python3 _rigcheck/run.py rigfit <obj|glb> --bones 150 --tier pc                                 # 绑了会撞哪堵墙（只报）
python3 _rigcheck/run.py splitgate <blend|glb>                                                  # 拆件形态 G1–G6
python3 _rigcheck/run.py texprobe <blend> --json reports/tex/<件名>.json                            # 贴图在不在（MISSING 即止；读数必落盘）

# 部位级目视（说「这条腿没问题」之前必须先出部位图）
python3 _rigcheck/run.py limbprobe <绑定件>.blend --bone foot.L --deg 35 --tag footL

# U2 前置：零骨架建骨（views 报 NO_ARMATURE 才走；只产骨位，不建 Armature、不绑权重）
python3 _rigcheck/run.py skelbuild --in <T-pose.obj> --out <基座.blend> --builder rig_stub --preset biped

# U2 骨与皮的包含关系：必须隔离，只量一个区间
python3 _rigcheck/run.py cover --blend <blend> --radius 40 --isolate leg.L

# U2 绑权动态闸：转控制骨 20°，逐顶点比形变差
python3 _rigcheck/run.py weights --blend <blend> --deg 20 --thr 2

# U2b 绑权判词（七道闸，G1–G7；和 splitgate 的 G1–G6 同名不同义）
python3 _rigcheck/run.py bindgate --blend <绑定件>.blend --json reports/legacy/<件名>_bind.json

# U2 出口目视交接：眼部件（眼睑/眼卡/睫毛）在 splitgate 之后必跑
python3 _rigcheck/run.py eyediag --blend <绑定件>.blend --out reports/<件名>_eyediag.json --sheet reports/<件名>_eyediag.png

# U2 长壳连续性：形变量由场生成 → 静态量缝（不摆姿势；与真跑物理误差 0.00mm）
python3 _rigcheck/hair/hair_weight_field.py <blend> --out <blend>      # 权重按 z 连续过渡（缝 p99 30→0.07mm）
python3 _rigcheck/seam/seam_budget.py <blend> --budget 3              # 判词 SEAM_OVER；3.5s，读「哪根骨超预算」

# U2 收口：裙骨（建骨+绑权）+ 发缝 + 弹簧，一条命令；前提是 bindgate 已过、缝已定
python3 _rigcheck/run.py rebuild-lian --base <资产>/_work/lk3.blend [--install --force]   # 25–34s，env 由命令传

# U3/U4 动作
python3 _rigcheck/run.py walkgen --blend <blend> && python3 _rigcheck/run.py limits --blend <blend>

# S6 交付验收
python3 _rigcheck/coverage_lian.py [blend] --no-pose     # 覆盖表：交付声明 × 判据 × 状态（约 15s，FAIL 即退 1）
python3 _rigcheck/run.py deliver --poses <asset> && python3 _rigcheck/run.py shots --blend <blend>

# S6 出图（截图是流程默认动作，不是可选项）
python3 _rigcheck/run.py views --blend <blend> --preset arms
```

**views 的读数口径（2026-12-11 起）**：默认 `--heat-mode stretch`，caption 是「+X.Xmm ·
N 边超线」，热力画的是**边长伸长**——它只反映相邻顶点有没有被拆开，对刚体运动免疫，
和 `glb_probe` 的 `gt_edge` 同一个口径。旧口径 `--heat-mode disp` 仍可用但**别拿它当质量分**：
单骨转 θ 时任何顶点位移恒为 2L·sin(θ/2)，抬臂 90° 必然报 379mm（=肩到指尖），
那是杠杆臂不是缺陷，实测 7 个姿态吻合到 0.6% 以内。

取景怎么框、`MODE ctrl` 与空转怎么读、`CONTAM` 怎么办——见 [limb-probe](references/limb-probe.md)。

**眼部补件另有一条交接**：眼睑/眼卡/睫毛这类「贴在已成型脸上的件」，`splitgate` 过闸后必须过 `eyediag`——它出三个量（到头壳的深度 mm、骨旋转 px、骨平移 mm）和一张标注图，专抓「骨在但推不动」「行程不够露不出」两类假绿；观感仍归人工三态（[docs/842](../../../docs/_archive/842-eyediag_eye_diagnostic_2026-12-07.md)）。

Windows 把 `python3` 换成 `python`、`/` 换成 `\`。

## 十一条硬闸（违反即停）

1. **按阶段顺序推进**。拆件 `SPLIT_FAIL` 就绑，权重只能跨骨分食；骨长错了就做动作，脚必然插地。
2. **已绑权重的资产保持拓扑冻结**（权重可以改，顶点和面数不动——改权重场属于允许动作）。共位顶点分属不同壳、权重差 p99 可达 1.0，焊了就是逼不同骨同步变形。
3. **判缺件必须隔离**：`--isolate` + 隐藏件不参与统计。全网格读数里裙子/发丝/对侧腿全在圈里，`n=0` 才算缺。
4. **细肢体固定按 40mm 取半径**：骨长×0.6 会让 355mm 的骨顶到 110mm 上限，把裙子圈进来。
5. **骨长/骨位改过，动作必须重做**。旋转量不变但骨长变了，落地点全错。
6. **数字绿不算过**，必须过识图六项（多肢体/脱体/穿模/手形/落地/长壳），见 [docs/791](../../../docs/_archive/2026-12-05-bind_diagnostics_and_walk_cycle.md)。
7. **镜像只补整段缺失，且必须用「替换」模式**。叠加会在运动时浮出（实测第三条腿）；`parent_type='ARMATURE'` 再挂 Armature 修改器会双重变形。
8. **骨在不在皮里用截面/隔离判**，不用有符号距离。开口布 + 局部形变翻面会让 `sd` 符号失效，实测报 `-231mm → OK` 而 50mm 内 0 顶点。
9. **影响位置的量只由全局场生成**。权重、物理组、位移容差都算「位置量」；拆件只是几何分区，不是决策分区。
   逐壳决定权重，边界上必然出现 30mm 级的缝。量它用 `seam_budget`（静态，不跑物理），见 [u2-longshell-continuity](references/u2-longshell-continuity.md)。
10. **判「坏没坏」用双面光照出图（EEVEE）**。Workbench 单面会把背面压成整片方块暗斑，
   实测让人连查三轮假根因（先 z-fighting、再面法线、其实只是预览器）。
11. **自行绑定按 B0–B9 走，一次只改一层**（[u2-bind-ladder](references/u2-bind-ladder.md)）。
    这不是流程洁癖：茉子制服 v1–v20 的 19 轮里只有 5 个真根因，其余全是层间串扰——
    骨长没标定就调权重、权重没闸就挂长壳，都会把真根因埋进下一层、下一轮再挖出来。

## 判词速查

| 判词 | 含义 | 下一步 |
|---|---|---|
| `SPLIT_FAIL` | 拆件六条判据有 ERROR | 按 1003 两条理由重拆 |
| `SPLIT_BLOCKED` | status 层拆件未过（已接线，不必再挂） | 跑 `splitgate` 拿 G 码，按码补结构 |
| `NO_ARMATURE` | 文件里 0 个 Armature | 走 [u2-build-from-geometry](references/u2-build-from-geometry.md) 建骨，别手搓骨链 |
| `EXPOSED` | 该骨方位覆盖 < 0.60 | 先隔离复测，再判骨偏/真缺 |
| `THIN_BONE` | 骨长 < 40mm，桶撑不满 | 不判，视作正常 |
| `LEAK` | 该骨形变区里别人的权重大 | 查主导骨，做靶向清扫 |
| `DEFORM_FAIL_KNOWN` | 单骨姿态超线 | 先查是否骨长/骨位错 |
| `PASS_NO_DEFORM` | 没测 | 记为未测，不算通过 |
| `PHYSICS_NOOP` | 弹簧在但形变≈0（物理没接上） | 查 `enable_animation`/时间轴/收敛前一帧，不算 PASS |
| `SAG_OVER` | 静息垂落超线（裙 8/10mm，发 40/60mm） | 先查 env 与骨位，再谈刚度 |
| `SEAM_OVER` | 邻壳张缝超预算（p99 >3mm 或超预算对 >1%） | 换连续权重场（`hair_weight_field`）；焊接会毁 UV 与材质分区 |
| `HEAT_EMPTY` | heat 后 100% 顶点无权重 | 先查是否**未焊**（贴图件按 UV 岛拆点，焊 0.1mm 后再绑）；已焊再查零面积面（`polygon.area<1e-10`） |
| `HEAT_GAP` | 覆盖率 <99%（G2 `heat_cov`） | 残余零权重按最近 DEF 骨段补 1.0，随后逐顶点归一（补完必须归一，直接补 1.0 不归一就会出热边） |
| `FAIL G6` | 动作抽检超线（skin 2.0 / hair 3.0 / cloth 3.0，p99.9 边长比） | 先查 G1/G2 前提，再看是哪件被拉开 |
| `FAIL G7` | hair 类穿透 >3 对（整件被搬进别人身体） | 查件名到骨的归属；SKIP=前提不成立（没拆件/无 hair 件） |
| `TEX_ABSENT` | blend 里 0 张图、资产侧却有贴图源（交付会退成纯色） | `texlink --apply --out` 补图后重导 |
| `TEXLINK` | 导出口对账：`blend_images` vs `glb_images`（源有图、glb 0 张 → exit 3） | 先补图/pack 再导；确认另有来源才 `--allow-no-tex` |

## 与生成侧的分界

`3d-asset-pipeline` 管到 **G2 贴图**（G2 拆分→补全 拆分/补全、`G2 网页贴图` 贴图）；本 skill 从「分件已就绪、要摆骨绑权」接管。
同一件事两边都有描述时，绑定侧以本 skill 为准，生成侧卡只作背景。

**左右侧交界处的归属**（职责边界，不是网格接缝；详见 [cross-side-ownership](references/cross-side-ownership.md)）：

| 归绑定侧（不可推回） | 归生成侧（可推回，须带证据） | 归判据层（阈值与口径的改动在此受理） |
|---|---|---|
| 骨位/骨长、权重、弹簧参数、长壳连续性 | 几何缺失/破面、拆件形态、UV 与材质分区 | 判据阈值、判词语义、渲染口径 |

推回对面须带三样：可复现命令、机读证据、一句「为什么只能在这一侧修」。
缺一样就退回 = 把返工成本转给对面，本轮已吃过一次（把发片开缝错判成生成侧卡片结构）。
