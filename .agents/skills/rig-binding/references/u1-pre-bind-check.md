# U1 绑定前检查 · 门禁索引：命令 → 判据 → 判词 → 权威

绑定侧所有「能拦人」的检查都在这张表。没列进来的，就是只报不拦。

**开工先认源（2026-12-06）**：`g1gate`/`rigfit` 的输入取 `asset.json.files.gen_obj`；若它仍指
`智能网格/` 白模，而同服装 `生成源*/贴图生成*` 已有同 stem 前缀的最终件，先按
`GEN_PTR_STALE` 改指针，再跑门禁。目录首件只作线索；`绑定工作区/` 成品与 `*带动作*/*animated*`
都只作预览，几何原件以指针为准。

**本表不写数值。** 阈值一律以 `python3 _rigcheck/run.py spec` 的输出为准——那是从脚本 AST 读出来的当前常量，改代码当天就跟着变；手抄在表里的数会在下一个 commit 变成假话（`docs/794` 就是这么发现 `splitgate` 阈值被复述了四遍）。

## U1 就能用的出图底座（`shotlib`）

拆件跑完 `splitgate` 只是**数字**过；切得对不对（这件到底是外套还是头发、袖子和前襟是不是同壳）
必须逐件看。这一步在 U1 就该做，别留到 U2 才发现拿错件：

```bash
blender -b <拆件.blend> -P _rigcheck/papers/part_sweep.py -- \
    --out shots/u1parts [--only coat,hair] [--min-verts 50] [--label 0]
```

- 产物 `p<NN>_<件名>_{rest,pose}.png` + `sheet_*.png` + `index.json`（件名/顶点/主导骨/p95/R）；
- `--only` 按件名前缀过滤，`--from-json <bindgate.json>` 只扫闸门报过的件；
- 同一件在 U1 和 U2 看到的名字/主导骨要一致，**不一致就是拆件切错了**，回 `part_split`。

出图公共件（相机取景/清 basis/世界朝向对齐/白模剪影/拼图）都在 `_rigcheck/shotlib.py`，
**相机代码单源在 papers**——`(pi/2,0,pi)` 手写欧拉角会把图渲成躺着的，
`frame` 必须走 `(-d).to_track_quat("-Z","Y")`；改 shotlib 等于同时改所有出图脚本。
单测：`python3 _rigcheck/tests/test_shotlib.py`（纯 numpy，不需要 bpy）。

**每张图都要能自证来历（2026-12-07 起）**：`bind_views`（含 `--preset tpose`） / `silhouette_regress` / `part_sweep`
出图时会在 `<outdir>/manifest.json` 记下 `file/sha/pix/bytes/tool/tool_rev/blend{path,sha}/cam{ortho_scale,loc,rot}/view/pose/res`。
拿到一摞图先体检，再谈好不好看：

```bash
python3 _rigcheck/shot/shot_audit.py shots/u1parts        # 覆盖/像素指纹/血缘/机位；硬错退 1
python3 _rigcheck/shot/shot_audit.py 旧目录 --compare 新目录
#   same / 「几何/权重变了」（机位与 blend 均未变）/ 「换了 blend」/ 「机位变了」
```

判读口径：只有**机位、姿势、blend sha 全同而像素指纹变了**才是「几何/权重真的变了」；
blend 换了（切件/重绑）时取景会跟着 bbox 变，只能归「机位类」，**只归机位类，不作几何结论**。
`run.py shots` / `ref_overlay` / `pose_shot` 还没接清单，那些目录跑 `shot_audit` 会报「没有 manifest」——
这是已知缺口，不是新问题。

## U1 不是「拆件验收」的别名

拆件是其中一件。U1 问的是**「这份东西能不能进绑定」**，所以是四件事，按下面的顺序跑：

| 顺序 | 命令 | 管什么 | 判词 | 拦不拦 |
|---|---|---|---|---|
| 1 | `g1gate <obj\|glb> --bind-intent bind` | 白模体检总判定：焊接三数 / 逐件 suspect / UV 岛 / 面数档 / 面骨比 / 朝向 | `PASS` / `PASS_WITH_LIMITS` / `BLOCKED` | `BLOCKED` → rc=1 |
| 2 | `rigfit <obj\|glb> --bones <N> --tier <档>` | 绑前适配：这份网格进骨链会撞哪堵墙（面数档 / 面骨比 / 焊接 / 网格翻面） | 过 / 注意 / 超 | 只报，不拦 |
| 3 | `splitgate <blend\|glb>` | 拆件形态 G1–G6（`--use-tier fixed_outfit` 时 G1–G4/G6 只记录） | `SPLIT_PASS` / `SPLIT_NA_TIER` / `SPLIT_FAIL` | 任一 ERROR → rc=1 |
| 4 | `texprobe <blend>` | 贴图在不在（packed 或 size>0），并区分「纯色件」与「贴图丢了」 | `OK` / `MISSING` / `TEX_ABSENT` | `MISSING`、`TEX_ABSENT` → rc=2 |

顺序不是随便排的：`g1gate` 判「白模能不能用」，不过就不必谈拆件；`rigfit` 先说「绑了会撞哪堵墙」；`splitgate` 只判形态；`texprobe` 兜底——避免绑到一半才发现是白模。

**账上的证据位（实况，2026-12-07）**：

| 读数 | 落点 | 怎么验 |
|---|---|---|
| `g1gate` | `g1gate --json` → `manifest --g1gate` → `checks.g1gate` | `status` 报 `G1GATE_NOT_FROZEN` = 没固化 |
| `rigfit` | **没有 `--rigfit`，但读数在 `checks.g1gate.checks` 里**：g1gate ④ 段把六行判定直搬（`TRI_BUDGET`/`FACE_BONE_RATIO`/`FLIP_SHEET`/`MTL_MISSING`/`FACING`/`JOINT_LOOPS`） | `test_ledger_reach.py`：真跑一件 OBJ，六码必须全在 |
| `splitgate` | `deliver` 第一步 → `checks.split`（且 `SPLIT_FAIL` 拒绝交付） | `test_deliver_rc.py` |
| `texprobe` | **无账**：只在 `relink --write` 链上当闸（`MISSING` → rc=2 跳过导出），不进 `asset.json` | —— |

`rigfit` 曾经被 `skillxref` 长期报成「没通道」，那是按 manifest 参数名字面判的错判：
命令名对不上 ≠ 读数没进账。现在 `skillxref` 按「读数有没有真写进某个 checks 域」判，
并把去向打印出来（`rigfit→checks.g1gate`）。

`texprobe` 曾经是真缺口：交付口只有 `glb_gate` 的 `images` 计数，不判——0 张贴图的 GLB 能过闸。
**2026-12-07 两头都堵上了**，而且是实跑撞出来的两处假绿：

1. **`images=0` 不等于没毛病。** 丛雨交付版 ver3h（46 件）一个 `image` 数据块都没有，
   `TEX_SUMMARY images=0 missing=0` → rc=0 放行；可资产侧明明有 `贴图生成（2Kpbr）`。
   现在 `texprobe` 判：**有源无图 → `TEX_ABSENT`、rc=2**；资产侧也没源才算纯色件（rc=0）。
2. **导出侧也不判。** `glb_export` 从有图（但没 pack、路径指向 Windows 临时目录）的 blend
   导出，glTF 把死链贴图节点整个丢掉，产物 2.55 MB / `images=0`，而 `glb_gate` 照样 PASS。
   现在导出后打 `TEXLINK|blend_images=N|glb_images=M` 对账：**源有图而 glb 0 张 → exit 3**
   （`--allow-no-tex` 才显式放行）。

`skillxref` 仍报 `texprobe` 无账——那是「读数没写进 `asset.json`」，与本条（闸门判不判）是两件事。

## 拆件那一段的判据（G1–G6）

| 命令 | 判据 | 判词 | 权威 |
|---|---|---|---|
| `splitgate <blend\|glb>` | G1 件数 / G2 最大件顶点 / **G3 UV 岛分离** / G4 眼件 / G5 逐件绑定 / G6 单件面数 | 任一 ERROR → `SPLIT_FAIL`，退出码 1 | `docs/793` |
| `split --blend` | 同上读数，薄封装，无自有阈值 | 转发 `SPLIT_PASS` / `SPLIT_FAIL` | `docs/793` |

判据来源：`docs/1003` 只允许两条拆件理由——材质分区/遮盖、跨关节长壳自建骨链；反对 100+ 件乱拆。

**整模件（未拆分件）不是免检，也不是必 FAIL**：先在 DCC 本地拆（连通域 / 按材质，分离保留 UV 层）再跑 `splitgate`。
G1/G2/G6 能不能过取决于源件本身的连通壳数（单体件拆不到 G1 要求的件数）；
G4 眼件**不因拆件改变**——拆件不会长出眼球。

**G3 在 rev2（2026-12-07）换了尺子**：原来判「材质数 ≥3」，本线是单图集 + 智能 UV、
材质数天生 1，等于每件必挂（7/7 实测）。改成判 **UV 岛分离**：各件 UV 在 [0,1]² 里
不重叠 = 能按件重绘换皮；重叠 = 连坐，报出最狠的几对。
材质数降为 `G3m` 只记账；没有 UV 数据 / 只有 1 件有 UV → **SKIP**（空集按 SKIP 记，不读成零重叠）。

## U2 绑骨（骨与皮）

| 命令 | 判据 | 判词 | 权威 |
|---|---|---|---|
| `cover --blend --isolate <区间>` | 骨轴圆柱按方位分桶，有顶点的桶占比 | `COVERED` / `PARTIAL` / `EXPOSED` | `docs/782` |
| 同上 | 该骨周围顶点数 `n` | `n=0` → 真缺件 | `docs/788` |
| 同上 | 半径 `R` | 默认随骨长缩放并夹在上下限；细肢体显式 `--radius 40`；**`R` 只按实测取**，凑数放大无效 | `docs/788` |
| 截面法（临时脚本） | 骨轴点是否落在同高度肉环内 | 环外即骨偏 | `docs/787`（结论其后被更正） |
| `inside` | 有符号距离 | **已降级为参考**，会假绿，不可作判据 | `docs/776` |
| `solid` | Van Oosterom–Strackee 立体角 | 包住层数（`SOLID`/`THIN`） | `docs/778` |

## U2 绑权

| 命令 | 判据 | 判词 | 权威 |
|---|---|---|---|
| `weights --deg 20 --thr 2` | 转一根控制骨，看谁真的动了 | `moved` / `pure` / `purity` | `docs/774` |
| 同上 | 非本区主导骨占比 | `LEAK` | `docs/774` |
| `normals --blend` | 法线朝外性 | `FLIPPED` / `DOUBLE` | `docs/780` |
| `controls --blend` | 控制骨口径整轮复测 | 失败率读数（不设阈值） | `docs/763` |
| `response --blend [--rmin 0.5] [--anchor-top 2]` | 件×骨召回：把那根骨按世界轴转 90°，`R = 该件 p95 位移 / 骨末端弧长`；另报 `OWNER_OFF`（主导骨跨身体区）与 `CLASS_HINT`（最近骨是手臂链、件名却不是 arm/hand） | `OWNER_OFF` / `RIGID` / `CLASS_HINT`（**提示级，不进判决**） | `docs/1067` §六点十二 |

`response` 与 `weights` 的分工：`weights` 算**精确率**（动了的顶点里有多少挂着该链），
芦花 arm 链 95.5% CLEAN；`response` 算**召回**（该动的件动了没有），同一条 arm 上
`hair_long_R_01` 抬臂 0 位移、`OWNER_OFF`（角色 `spine.006` 100%，最近骨 `upper_arm.R`）。
2026-12-07 的结论：外套整体挂头骨，只有这条能报。**噪声未归零前（丛雨 8/43）噪声未归零前不作判死依据。**

## U3/U4 动作

| 命令 | 判据 | 判词 | 权威 |
|---|---|---|---|
| `walkgen --blend` | 关节行程 / 落盘误差 | `PASS` / 超线 | `docs/767`–`771` |
| `limits --blend` | 膝/肘角度上下限 | `OK` / 超限 | 同上 |
| `playback --blend` | 动作能否播、有无炸帧 | 可播 / 不可播 | 同上 |

## S6 交付验收

| 命令 | 判据 | 判词 | 权威 |
|---|---|---|---|
| `deliver --poses` | glb_gate + 指针 sha | `PASS` / `PASS_WITH_LIMITS` | `docs/002` |
| `status` | 首屏 verdict 优先级 | `SPLIT_BLOCKED` > `DEFORM_FAIL_KNOWN` > `PASS_NO_DEFORM` > `PASS` | `docs/790` |
| `shots` | 识图六项 | 能看 / 不能看（人眼） | `docs/791` |

## 只报不拦的（不是门禁）

`cover`、`solid`、`inside`、`weights`、`normals`、`rigfit` 本身都只出读数，退出码不拦。要拦必须：
① `splitgate` / `g1gate` / `texprobe` 这类带 `ERROR` 判据的；② 或把读数接进 `status_scan`（目前只有拆件与 `g1gate` 证据位接了）。

## 绑定后「无脑跑一轮」：`postbind_suite.py`

绑好一个角色、准备报绿之前，**只跑这一条**，只跑这一条：

```bash
python3 _rigcheck/postbind_suite.py --blend <绑定件.blend> \
    [--obj-a <动作生成源.obj>] [--obj-t <贴图生成源.obj>] [--quick|--deep]
```

默认档 9 个阶段（约 90 秒，云主机 2 核实测）：

| 阶段 | 级别 | 判据 | 红了回哪里 |
|---|---|---|---|
| `splitgate` | 致命 | 件数/最大件占比/材质/UV/眼件齐 | 回拆件（`part_split`） |
| `bindgate` | 致命 | G1–G8（覆盖/死骨/单骨吞权/边长拉伸/穿透/**真实 clip 参与度**） | DEAD→权重；SUSPECT 且骨零键→动作层 |
| `weights` | 提示 | 按链摆 45° 的精确率 | 只当参考（不算召回） |
| `audit` | 提示 | 越区距离 | 找 `offzone_top` 那根骨 |
| `response` | 提示 | 该跟的骨跟没跟上（OWNER_OFF/RIGID/CLASS_HINT） | 权重按件重绑 |
| `limits` | 提示 | clip 关节角合规/同相/拉长 | 回动作（`anim_walkgen`） |
| `playback` | 提示 | clip 能不能播（slot/曲线） | 回动作绑定 |
| `bind_views --preset tpose` | 提示 | 真 T 姿出图（清 basis+全静音+整链对齐） | 人眼看图 |
| `silhouette` | 致命（给了源才跑） | 源 OBJ 截图回归：rest↔源、T↔源、对称 | 形变没收回 → 切袖缝/重绑 |

- `--quick`：只跑 `splitgate / bindgate / weights`（改权重时 30 秒级）；
- `--deep`：加 `part_sweep`（逐件隔离出图）；
- 产出 `<out>/suite.json` + `suite.md`；任一致命 FAIL → 退出码 1。

**为什么把 `silhouette` 列为致命**：G1–G8 只证「动了、没撕裂」，证不了「还像生成源」。
芦花实测 rest 0.70 / T 0.73（阈值 0.95），顶点最近距 p95 48.7mm——形变被权重拉开了，交付前必须收回去。

**已知会红但现在不该回权重的两处**：`splitgate` 的 G4 眼件（芦花本来没切眼球，是拆件层的 known 缺口）；
`silhouette` 的差值主要在袖子/前襟（同壳，得先切袖缝）。
