# assets-3d-model — 3D 资产区

进这个目录做任何交付前，**先读 `docs/`（经验全在那，索引 `docs/README.md`）**，再动 `_rigcheck/`（只放工具与数据）。
文档分工：经验/报告/决策记录一律 `docs/*.md`；`_rigcheck/` 只留脚本 + `reports/*.json|png` 读数与渲染。
本项目的成品资产建议采用中文文件名，但搜索工具也因此不可靠。

# 文件路径

工程文件需分类存储，参考如下：

`千恋万花-朝武芳乃\`
├─ `asset.json` ← 骨骼信息
├─ `说明.md` ← 开发进度
├─ `模型输出\` ← 保存成功的模型，一般为 .blend/.glb
├─ `obj原始模型\` ← 保存原始模型，用于检查模型生成情况
├─ `xx-三视图\` ← 保存获取的原始立绘，生成的三视图，裁剪出的三张单图。
└─ `.work\` ← 脚本、dbg_*、废版、报告

## 开新活先读死路表（2026-11-27 四个方向各跑一遍的代价）

下面四条是实测过的死路。同一堵墙别撞第二次；全树数据见 `docs/01-RIGCHECK.md`。

| 撞过的墙 | 结论 | 证据 |
|---|---|---|
| 改权重救丛雨 | 98.9% 顶点主导骨 == 空间最近骨，三方向改判全失败 | `docs/11-ch_congyu_refit_trials.md` |
| 上 autorig | Rigify 216 骨交付口径 146/186 超线，比自建 24 骨更差；ARP 单关节最好（586 超线边）但导出 339 joint / 只有 29 根带权重 | `docs/09-AUTORIG_TRIALS.md` |
| 整包换 ARP 骨架 | 骨架是负担，**权重才是值**：只搬权重回 24 骨 → 最坏 92.70→**46.79 mm**、超线边 1,674→**390**、>2× 线 479→**34** | `docs/09-AUTORIG_TRIALS.md` §十 |
| VRMify 转存量资产 | 只吃 PMX，四个资产是 `.blend/.glb`；自带 QA 只验 schema 不验形变 | `docs/10-vrmify_contrast_2026-11-27.md` |
| 外部工具救面骨比 | 4 仓库 2 死链；没有工具自动生成发丝/裙摆/大袖二级骨链 | `docs/06-AI_PIPELINE_NOTES.md` §4 |
| 直接给 Rigify 打 FK 动作键 | `IK_FK` 默认 0.0=IK 生效，FK 键全被吞 → GLB 动画轨道恒定（小春/丛雨 animated.glb 实测 span 1~2° 是假动画）。打键前先设 `IK_FK=1.0`；动画验收成对读 anim_probe mm + GLB 轨道 span | `docs/18-matsuri_anim_ikfk_2026-11-28.md` |

**同一堵墙**：17 骨 × 143 万面 = 面骨比 8.4 万 : 1。不先减面 / 分件 / 补骨，
换工具、调权重、读论文都是原地转。补骨有效但有限：孤岛骨链削 Idle 23% / Wave 17%，
跨关节长壳要中继骨链，见 `docs/11-ch_congyu_refit_trials.md` 末节。

## 出库路径（一条命令）

```powershell
python _rigcheck\run.py deliver --asset ch_x --blend x.blend --glb x.glb --out 资产目录\asset.json --poses
```

**`--poses` 必带**（2026-11-28 朝武芳乃实测）：不带时形变步只跑 `.blend` 侧 266 个单骨姿态，
Rigify 约束挡住时 694 个空跑，GLB 补跑逻辑根本不触发（它挂在 `--poses` 分支里）——
asset.json 会吃进 `.blend` 侧读数，正是「`.blend` ≠ GLB」要防的事。带 `--poses` 才会
检测到空跑并自动用 `glb_probe.py` 在 GLB 上重跑覆盖（966 姿态，blocked=0）。

**重跑 deliver 时 known_limits 会被洗掉**（2026-11-28 鞍马小春实测）：`manifest.py` 的 `known_limits = args.note`，
命令行不带 `--note` → 上一版手写的限制条目整个清空成 `[]`。带动画资产（anim_probe 常需二次复核）重跑出库链时，
要么 `--note` 条目一起带上，要么事后用 `manifest.py --gate/--probe/--anim` 指向 `_rigcheck/reports/` 现成读数单独固化，
不必重跑探针。

按序跑 结构 → 绑定 → 形变 → 动作 → `asset.json`，`status` 由事实推导，BLOCKED 时退出码 1。
不合格但不知道原因：`run.py audit --blend x.blend`（硬分段/错绑）、`run.py where --blend x.blend --bone chest`（定位到边）。
整棵树结构闸门：`python _rigcheck\run.py gate .`
如果模型在生成阶段就有问题，请告知用户进行局部重绘

## 生成侧入口（图片 → 网格）

WorkBuddy 自带 3D 生成接口实测约束见 `docs/04-GEN_SIDE_NOTES.md`（含输入互斥、ViewType 白名单、本地图进不了多视图、拼图 vs 单图）。建议采用obj格式 + 四边面，生成后回到上面的预算与闸门，本机已有blender，请勿重复搭建html查看器。

**智能网格（quad remesh）出的 OBJ 进门先焊，再谈别的**（2026-11-28 朝武芳乃 v1–v4 实测）：
`python _rigcheck\obj_peek.py x.obj` 看「连通块 / 边界边 / 重合顶点」三个数就够了。
四版都是 929–1,073 块 + 1.76–2.04 万边界边 + 6.6–8.2k 重合顶点——不是碎成一千片，是**输出端没做焊接**；
按距离合并 0.1 mm 后 41–56 块、边界边 −86%。**不焊直接绑 = 又一个丛雨**（缝在拓扑里，`seam_slip` 量到的会是几何本身的裂口）。
观感上焊前焊后完全一样，别用眼睛判。这批还带零 UV、零材质（`mtllib` 指向的 .mtl 一个都没有）、
绕向冲突边 71–228、焊后非流形 250–879，见 `docs/13-honami_obj_health_2026-11-28.md`；
同批马庭芦花独立复现了同一结论（983–1,138 块，`docs/14-luhua_obj_health_2026-11-28.md`）。
取景看形用 `mesh_render.py`（`--weld` 可做焊前焊后对比，`--box` 局部特写，`--outdir` 必须绝对路径）。

> **⚠️ 「先焊」只管未绑的生成件。已绑好权重的资产禁止焊。** 耀星 Body 42,195 顶点里 17,510 个共位点
> **全部跨壳体**，权重差 p50 0.055 / p99 1.0（52.7% >0.05）：焊了等于强行让不同骨同步变形 → 撕、露内表面、
> 自阴影误判成黑边。依据 `闪耀星骑士-魔法少女/绑定成品/README_绑定v10_体检与材质规范.md` 第 1 条，
> v13/v18/v25/v26 各自复述过一遍。判断顺序：**先看有没有权重**——有权重就不许动拓扑（除非重刷权重+重测）。

## 入场预算（硬门槛：不过就不许往下走）

**这是门禁，不是参考值。** `budget` 不过就停手——先减面 / 分件 / 补骨，再谈权重。
今天四个方向（权重改判 / autorig / VRMify / 外部工具）各自跑完，撞的全是这一条；
从权重侧绕过去，最后都得回到这里，白花四倍时间。

绑不动先查规格，别先查权重。标准全文与出处：`docs/02-ASSET_STANDARD.md`。一条命令出数字：

```powershell
python _rigcheck\run.py budget .              # --tier mobile / pc / vrchat-pc / quest
```

- **三角面**：可动交付 ≤3.5 万（移动/网页）、≤8 万（PC）；静帧高模不受此限。
- **骨数**：≥60 且含手指链。17 根 = VRM 形式合规（必需 15 根），但没手、没表情、没发丝。
- **面/骨比**：>2,000 硬分段必现，>10,000 等于这根骨绑不动这块面。参考值：VRoid 样本 34,890 面 / 202 骨 = 173。

超标先减面或补骨，再谈权重；四个老资产当前全部超标，实测见 `docs/02-ASSET_STANDARD.md` 第四节。

## 四条闸门（唯一验收口径）

| 检查 | 不通过的含义 |
|---|---|
| 结构 | `RIG_NO_SKIN` = 有权重无骨架，引擎里是静态模型 |
| 绑定 | `weighted` 小于顶点数 = 权重是空的 |
| 形变 | 单骨 ±45° 超线姿态数 >0，必须写进 `asset.json` 的 `known_limits` |
| 动作 | 自带动作本身超线 = 权重或关键帧有错，不是风格问题 |

主指标是**边长绝对增量(mm)**，gate = 身高 × 0.9%。不要用拉伸比定阈值（短边会把比值放大几十倍）。

**指标必须成对读**：峰值 mm 和超线边数。只盯峰值会被骗——v4 过渡带让 Wave 峰值 941→386 mm（−59%），
超线边数反而 6018→8058（多了半错的点）。商用模型在这套 ±45° 口径下也有 22–49% 单骨超线，
所以失败率不是质量分；有判别力的是**量级**：最坏 mm 与超线边数（商用在几十到四百 / 141–355 条）。
修复目标定成「超线边回到几百、最坏 mm 回到三位数」，不是「超线数归零」。

**第五条（2026-11-27 加，报告项，暂不参与 pass/fail）**：接缝错位。硬分段 + 分离壳的资产会骗过主指标——
DeepSeek 娘头发一半绑 `Head`、一半绑 `Spine2`，两半无共享边，头骨转 45° 错开 75.8 mm，
而每条边长度分毫未变（边长增量 0.01 mm，判「完美通过」）。量法：`_rigcheck\seam_slip.py`。
读法先分两类：**同壳错位**（一张连续面被分给两根骨，必是可见裂口，丛雨 384 mm / 独角兽 38 mm）
与**跨件错位**（分件之间滑动，可能被穿插盖住，也可能真露缝，耀星 96 / 莲 69 / DeepSeek 76 mm），
再看 p95 分「少数接缝点张开」（4–9 mm）还是「大面积撕裂」（丛雨 147 mm）。
伪接缝（描边副本）已由脚本按「顶点数 + 包围盒」合并排除，详见 `docs/01-RIGCHECK.md`。

## 三条硬规矩（都踩过）

- **数值只认 `blender -b`。** GUI 是有状态的：当前选中、当前帧、存盘时的姿势都会漏进探针，
  曾把丛雨的 Idle 读成 689mm 而真实是 93.3mm。探针读之前先 `riglib.clear_pose()`。
- **`.blend` 视口 ≠ GLB。** 引擎不导出修改器栈，带 `CORRECTIVE_SMOOTH` 之类修改器的资产，
  视口好看不代表引擎里成立。两个实测成因、方向相反：莲 corrective 不导出（`.blend` 43.9 → GLB 92.7 mm），
  丛雨 `parent_type='ARMATURE'` 造成双重形变（`.blend` 460.9 → GLB 249.4 mm）。
  交付数字只认 `blender -b --python _rigcheck\glb_probe.py -- --glb x.glb --out r.json --poses`。
- **先查已撞的墙，再挖新工具。** 进 `_rigcheck/reports/`、`docs/` 下的 `*_TRIALS.md` / `*_NOTES.md`
  扫一眼再动手。今天四条线各自独立得出「VRMify 救不了老资产」——一条实跑、一条读码，
  谁都没翻对方的报告。同一个仓库别拉两份，同一条结论别验两遍。

只想亲眼看一眼视口（不产出数值）：开 GUI，插件自启后 `python _rigcheck\bl_bridge.py shot --out x.png`，
说明见 `docs/01-RIGCHECK.md`。别为了看视口去装 MCP。

## 新资产绑骨入口（2026-11-27 常陆茉子实测）

生成件默认无骨架，走 `Rigify 带手指 metarig + 骨热`，别再拉外部工具或搜论文：
Rigify 是 Blender 5.2 内置（`addons_core/rigify/`），`metarigs/human.py` 自带全手指链；
论文只给"合理权重"，给不了"过不过 0.9% 身高 gate"（见 `docs/07-PAPERS.md`）。

0. **摆位可走 ARP AI 自动化**（2026-11-28 茉子试点，DEF-spine 最坏 134mm 优于手写 220mm）：
   三条命令 smart_render → smart_joints → smart_metarig 出 stageA.blend，接原 stageB。
   铁律与坑见 `docs/smart_metarig_trial_2026-11-28.md`（侧别交换、膝踝误差先目检再信、
   spine.004 精确接链、眼位网格锚）。只支持站立 A/T-pose；手写字典流程仍是回退。
1. **生成端先控面**：`--face-count 60000`（脚本默认 50 万是存量 143 万面的元凶）。
   6 万面 / 160 形变骨 → 面骨比 375:1，结构闸门 PASS；存量是 84,148:1。
2. **metarig 必须按模型实际关节逐骨摆位**，不能整体缩放或整体旋转 T-pose。
   **抄别的资产的 rig 模板前先量本件轴向**（丛雨 v1/v2 实测代价）：VAST 件每件朝向可能不同
   （小春脸朝 -Y 臂沿 ±X，丛雨脸朝 +X 臂沿 ±Y），照抄模板 = 四肢骨摆进空气，
   而探针读数只认 DEF-spine 躯干、四肢「干净」是骨不在位的假象（seam/anim 读数一起骗）。
   30 秒量法：手臂带内 |x|max vs |y|max 谁大 = 臂沿谁；最简修法是把网格旋到规范系再 apply、走原模板。
   验证骨真在肢体里：GLB 上转 DEF-thigh 45°，数腿区被驱动顶点占比。同一份网格三版对照：默认 T-pose 177/960 超线 → 整体转 50° 135/960 → **逐骨摆肩/肘/腕/指 114/960**，
   复合 37→29/48。手法和每一步数字见 `docs/12-matsuri_rigify_trial_2026-11-27.md`。
3. **形变只在导出的 GLB 上量**（`glb_probe.py --poses`）：Rigify 的 `DEF-*` 带 `COPY_TRANSFORMS`，
   在 `.blend` 里转会被约束当场覆盖 → 174/186 次旋转空转判过（`docs/09-AUTORIG_TRIALS.md` §二）。
4. **✅ `deliver --poses` 的 Rigify 假通过已修（2026-11-27）**：根因不是关键词表（子串匹配能认 `DEF-upper_arm`），
   是形变步在 `.blend` 里转 `DEF-*` 被 `COPY_TRANSFORMS` 覆盖 → `blocked=694` 空跑判过。
   `run.py cmd_deliver` 现在检测到 `skipped>0` 或 `poses_blocked>0` 就自动用 `glb_probe.py` 补跑覆盖，
   无约束资产不触发。Rigify/ARP 类骨架交付后仍建议单独跑一次 `glb_probe.py --poses` 复核。
5. **挡不住的别硬修**：`DEF-spine` 转 45° 的 182mm 是几何必然（腰侧顶点离骨轴 ±0.1m），
   权重归并 / 层级扁平 / 骨加长 1.8× 四次实验全部无效，详见 `docs/12-matsuri_rigify_trial_2026-11-27.md`。
   要过 gate 只能改验收口径（躯干骨放宽或降角度），或写进 `known_limits` 交付。别试第五种改法。
6. **Blender 5.2 metarig 摆位两条硬事实**（鞍马小春实测，`docs/15-koharu_rigify_delivery_2026-11-28.md`）：
   human metarig **没有 `neck`/`head` 骨**——`spine.004/005` 是颈、`spine.006` 是头、face 为其子链；
   摆位必须**链式走**（子骨 head 显式接父骨 tail，face/手指子树整体刚性平移），
   逐骨各摆各的会被 `rigify_generate()` 判 `Cannot connect chain - disjoint`。
   **断连只为摆位；generate 前按默认 CONN 模式原样恢复**——typed 根骨（`spine.004`/`face`/四肢根）
   默认断开是 rig 边界声明，按距离重连 = 父 rig 吞链 → disjoint（茉子 v4 实测，
   `docs/12-matsuri_rigify_trial_2026-11-27.md` 附二；5.2 human metarig 159 骨默认 99 连）。
   **generate 前一律删 face 子树，表情走贴图/morph**——判据是「表情走什么」不是「脸上有没有肉」：
   小春（无五官）删后 −47%；丛雨（**有清晰五官**）FACE_KEEP 对照实验 facekeep 44,361 超线边 vs noface 22,528（−49%），
   face 骨 ±45° 对表情毫无帮助只贡献撕裂（`docs/17-congyu_rigify_redo_2026-11-28.md` §一）；别为凑 budget 骨数留零权重表情骨。
7. **heat 全零 / GLB 链骨断裂的根因清单**（马庭芦花实测，`docs/20-luhua_rig_2026-11-28.md`）：
   heat 报 "failed to find solution" 先删零面积面/零长度边（8 个零面就够让全部顶点拿不到权重）；
   二级链骨要 DEF- 前缀 + `use_deform=True` + 父骨从 ORG-\* 换成 DEF-\*，删空骨先做祖先保护，
   否则 GLB 里链变根关节 / 顶点落 neutral_bone。后台摆姿验形变：读 evaluated mesh、
   转 IK 目标不转 FK（`--factory-startup` 下 rigify UI 脚本被禁，FK/IK 双 COPY influence 都=1）。

## 目录约定

- 每资产在**资产根目录**放一份 `asset.json`，由 `manifest.py` 生成，`status` 由事实推导，不手填；
  子目录里的旧副本一律删掉，避免同一资产出现两份互相矛盾的状态。
- 每个资产 `说明.md` 的「下一步」必须写**当前处于 S 几 + 下一阶段入口命令**（状态机见 `docs/03-PIPELINE.md`）：
  这是阶段指针的落点，一个阶段收尾时顺手推进它——AI 绑完不停机靠的就是这个指针被维护。
- 脚本只进 `_rigcheck/`；**文档一律进 `docs/`**（标准、调研、试验记录、逐资产验收报告），索引见 `docs/README.md`；
  `_rigcheck/reports/` 只放数据（`*.json` 读数、`*.png` 渲染），不再放 `*.md`。资产目录里只放资产、`asset.json`、该资产的 `说明.md`。
- `AGENTS.md` 留在根目录（工具默认读根），只写会改变行为的规则，细节引到 `docs/`。
- git 只收 `*.md` 与 `asset.json`（白名单在根 `.gitignore`）。`.blend/.glb/.fbx` 不进库，
  改完资产重跑 `_rigcheck/reports/backup_manifest.sha256`，校验方法见 `docs/01-RIGCHECK.md`。
- Blender 探针共用 `_rigcheck\riglib.py`（选骨架、联合包围盒、清姿态、绑 action slot）。新写探针先看它，
  别各自再挑一次网格或自己拼 `animation_data.action`。
- 同资产多版本用 `-vN` 后缀，不覆盖旧版；`dbg_*` / `diag_*` 属中间件，不放在交付目录。
- 已绑定资产：`千恋万花-丛雨`(PASS_WITH_LIMITS，**2026-11-28 重做**：quad-remesh 和服4 底模 49,692 面，`绑定成品/congyu_animated.*`；旧 143 万面存量全部进 `_rigcheck/legacy/congyu/`)、`闪耀星骑士-魔法少女`、`永不枯萎…-莲`、`战舰少女-独角兽`、`千恋万花-鞍马小春`(PASS_WITH_LIMITS，`绑定成品/koharu_animated.*`)、`千恋万花-马庭芦花`(PASS_WITH_LIMITS，`绑定成品/luhua_rigged_v2.*`，链参数扫描出的 v2)。

## Sandbox 纪律（2026-11-28 定稿：资产内 .work/）

- **资产实验全部走 `资产目录/.work/`**，不用中央沙箱按日期/拼音建目录（`sandbox/20261128-fangnai-rig`
  这类名字用户无法知道在开发什么，已废除）。`.work/` 在 .gitignore 排除，删资产=删目录无残留。
- **动手前先 ls 该资产的 `.work/`**：重跑既有流程前先看有没有可复用的脚本与报告，别自建平行目录。
- **公共设施不复制**：`_rigcheck/` 探针、Blender、公共沙箱（`sandbox/auto_rig_pro` 等工具目录）仍在原处；
  `.work/` 只放该资产私有的脚本、中间件、废版与报告。
- **交付物进 `绑定成品/`**：最终 .blend/.glb 复制到 `资产目录/绑定成品/`，asset.json 的 files 指向仓库内相对路径。
