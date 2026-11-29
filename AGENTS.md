# assets-3d-model — 3D 资产区

进这个目录做任何交付前，**先读 `docs/`（经验全在那，索引 `docs/README.md`）**，再动 `_rigcheck/`（只放工具与数据）。
文档分工：经验/报告/决策记录一律 `docs/*.md`；`_rigcheck/` 只留脚本 + `reports/*.json|png` 读数与渲染。
**两仓库分治（2026-11-29 定，入口见根 `README.md`）**：本仓库（`AI-3d-model-library`）只收文档与 `asset.json`；
`_rigcheck/` 是独立 git 仓库（`rigcheck-tools`，clone 到本目录下），脚本与 `reports/` 读数 push 到它自己的远端，
改脚本要在 `_rigcheck/` 里单独 commit + push，别指望主仓库带走它们。
本项目的成品资产建议采用中文文件名，但搜索工具也因此不可靠。
开工前确认主线，并按 `docs/README.md`「每轮注意力预算」执行：一轮只回答一个主问题，
先写范围、停止条件和读取预算；按需 Read/Grep，禁止整树或大文件全量展开。
跨文件探索交给子代理分片，主代理只复核决定性证据；达到预算即收口，余项开下一轮。
建模属创意行业，应大胆做对照试验,证实各方案收益场景、证实不可行方案需留下证据。
建议在文档结论处留下自己的模型名

# 文件路径

工程文件需分类存储，参考如下：

`千恋万花-朝武芳乃\`
├─ `asset.json` ← 骨骼信息
├─ `说明.md` ← 开发进度
├─ `绑定成品\` ← 存储各个绑定环节中较好的一版模型，一般为 .blend/.glb
├─ `obj智能拓扑模型（tripo3d-p2）\` ← 保存原始模型，用于反查tripo3d生成侧是否输出异常
├─ `xx服-三视图\` ← 保存获取的原始立绘，生成的三视图，裁剪出的三张单图。
└─ `.work\` ← 脚本、dbg_*、废版、报告

## 开新活先读死路表（2026-11-27 四个方向各跑一遍的代价）

下面四条是实测过的死路。同一堵墙别撞第二次；全树数据见 `docs/001-RIGCHECK.md`。

| 撞过的墙 | 结论 | 证据 |
|---|---|---|
| 改权重救丛雨 | 98.9% 顶点主导骨 == 空间最近骨，三方向改判全失败 | `docs/200-ch_congyu_refit_trials.md` |
| 上 autorig | Rigify 216 骨交付口径 146/186 超线，比自建 24 骨更差；ARP 单关节最好（586 超线边）但导出 339 joint / 只有 29 根带权重 | `docs/100-AUTORIG_TRIALS.md` |
| 整包换 ARP 骨架 | 骨架是负担，**权重才是值**：只搬权重回 24 骨 → 最坏 92.70→**46.79 mm**、超线边 1,674→**390**、>2× 线 479→**34** | `docs/100-AUTORIG_TRIALS.md` §十 |
| VRMify 转存量资产 | 只吃 PMX，四个资产是 `.blend/.glb`；自带 QA 只验 schema 不验形变 | `docs/101-vrmify_contrast_2026-11-27.md` |
| 外部工具救面骨比 | 4 仓库 2 死链；没有工具自动生成发丝/裙摆/大袖二级骨链 | `docs/006-AI_PIPELINE_NOTES.md` §4 |
| 直接给 Rigify 打 FK 动作键 | `IK_FK` 默认 0.0=IK 生效，FK 键全被吞 → GLB 动画轨道恒定（小春/丛雨 animated.glb 实测 span 1~2° 是假动画）。打键前先设 `IK_FK=1.0`；动画验收成对读 anim_probe mm + GLB 轨道 span | `docs/102-matsuri_anim_ikfk_2026-11-28.md` |

**同一堵墙**：17 骨 × 143 万面 = 面骨比 8.4 万 : 1。不先减面 / 分件 / 补骨，
换工具、调权重、读论文都是原地转。补骨有效但有限：孤岛骨链削 Idle 23% / Wave 17%，
跨关节长壳要中继骨链，见 `docs/200-ch_congyu_refit_trials.md` 末节。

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

**手工固化时 `--gate` 必须指向当前 `--glb` 的读数**（2026-11-28 丛雨贴图版实测）：`manifest.py` 按文件路径匹配 gate 记录，
指旧版 GLB 的 gate.json → 匹配不上 → `geometry`/`rig`/`glb_gate` **整段静默消失**，asset.json 看着生成了其实缺块。
换过交付文件（重导出/加贴图）就对新文件重跑 `python _rigcheck\glb_gate.py x.glb --out ...`（纯 Python，别走 blender）。

按序跑 结构 → 绑定 → 形变 → 动作 → `asset.json`，`status` 由事实推导，BLOCKED 时退出码 1。
不合格但不知道原因：`run.py audit --blend x.blend`（硬分段/错绑）、`run.py where --blend x.blend --bone chest`（定位到边）。
整棵树结构闸门：`python _rigcheck\run.py gate .`
全树状态刷新（不跑 Blender，秒级）：`python _rigcheck\run.py status`——阶段指针/版本链/交付文件
存在性 + 文档悬空指针 + 「要重新生成什么」清单；红=成品或输入丢失（退出码 1），
机读数据落 `_rigcheck/reports/status.json`。与手写状态冲突时以它为准（`docs/003-PIPELINE.md` 推进规则 4）。
**文档里的机器数字一律不手抄**（2026-11-29 定）：`python _rigcheck\run.py table --write` 把
`asset.json` + `status.json` 里的现值回填进文档的生成块；`run.py doctor` 里的 `table` 检查会
发现「文档写的 ≠ 机器算的」并红。记号三种：块级 `<!-- auto:NAME -->`（独占一行）、
行内 `<!--auto:NAME-->…<!--/auto-->`（**无空格**）、单值 `<!--fact:资产::字段-->值<!--/fact-->`。
已生成的块：根 `README.md` 资产现状表、`docs/900` §四 机器列、`docs/016` 与 `docs/README`
的工具计数、`docs/003` §S4 的**动作段数表**（段数/轨道名从指针 GLB 现算，别再写「全部各含 5 段」）、
12 份资产 `说明.md` 顶部的「机读现状」行。**手改生成块会被 doctor 拦下**；
要改数字就改真源（`asset.json` / 脚本），别改文档。
**行尾不影响生成块**（2026-11-29 修）：`docgen` 先归一行尾再匹配，CRLF 文件照样受检、
写回仍保留 CRLF。但**别把记号塞进代码围栏**——围栏内的记号会被屏蔽，该文件的生成块
等于没查，`doctor` 会红「行首有记号却解析不出」。此前 21 个含生成块的文档里 13 个是 CRLF，
静默失守过一轮；**名义覆盖 ≠ 实际覆盖**，数保护率要数「解析得到的」槽位（实测 29 → 91）。
**编号与目录表也归 docslint 管**（2026-11-29 加）：① 同一 `NNN` 前缀只能有一篇，撞号直接红，
且裸引用 `NNN` 判歧义；② 资产 `说明.md` 目录表首列声明的文件必须在盘上（`x.blend/.glb`
拆两个查，`v1..v4`/`*.glb` 这类区间写法跳过）——散文里提已删/存档件不算违规。
**说明.md 的阶段指针仍然是手写的**——`status_scan` 是**从** `说明.md` **解析**阶段指针的，
生成它会成环（`docs/003-PIPELINE.md` 推进规则 4）。
**锐评（审计/质疑/取证）的结论一律进锐评台账**（2026-11-29 定）：唯一存放处 =
`_rigcheck/reports/critique/ledger.json`，人读索引 `docs/critiques/README.md`，
校验 `python _rigcheck\run.py critique .`（已挂进 `doctor`）。四条规矩：
① **预先分类**——主题域八个（结构/绑定/形变/动作/贴图/文档/工具/流程）开评前定死，
一轮先声明覆盖哪几个域，发现必须落在已声明域内，**不许把「不知道该归哪」的发现丢掉**
（105 那两轮丢清单就是这么丢的）。**每轮默认不超过 10 条发现**，超出就按域拆轮；
子代理每次回传不超过 5 条、200 字结论和 8 个证据定位，主代理只复核决定性证据；
② **三档**——`已复核`（主代理用工具/读数重跑过，必须挂能打开的证据路径）/
`待复核` / `线索`，`线索` 不许标「采纳」；
③ **落地必填**——「采纳」必须写落到哪个 doc 编号/段落/代码；
④ **证伪留痕**——「证伪」必须写被什么推翻。
**数值类锐评结论不直接采信**，回 `blender -b` 复核后再进编号文档；
**锐评只读，不得直接改交付件与 `asset.json`**。
**「重导过没重固化」黄标看 sha256 不只看 mtime**（2026-11-29 实测：一次批量拷贝把 8 件交付件的
mtime 顶到固化时间之后，`status` 报 10 条假警，逐个 sha256 比对 **8/8 内容一致**）：
内容与 `_rigcheck/reports/backup_manifest.sha256` 一致 = 只是被拷贝过，**不报警**
（`files.<key>.stale = "copy_only"`）；不一致 = 真重导；清单里没有该文件 = 退回 mtime 判据（`unverified`）。
如果模型在生成阶段就有问题，请告知用户进行局部重绘
接手资产先看现状 / 观感裁定要图（2026-11-28 加）：`python _rigcheck\run.py brief . --asset X`
（阶段指针/版本链/known_limits 全文/按阶段该读 docs/.work 盘点，秒级不开 Blender）；
`python _rigcheck\run.py shots --glb x.glb`（EEVEE 正交三视图+拼图，观感裁定/交付验收统一输入，只渲不判）。
用法与渲染三坑见 `docs/110`。
**设定图叠模型正视图**（2026-11-29 加）：`python _rigcheck\run.py overlay --asset 千恋万花-朝武芳乃 --ref 原立绘.png`
（`--asset` 自动取 `asset.json` 当前指针件；轮廓 IoU + 10 段分带 + 躯干带宽度误差 + 长宽比 + 镜像/压扁反自欺对照；
三联图见 `_rigcheck/reports/ref_overlay_*.png`）。
**这是辅助尺子不是闸门**，只做同资产横向比较；输入用错（合成图/横版图/带水印）时工具会**拒绝出数**而不是给废数。
见 `docs/127-ref_overlay_2026-11-29.md`。

## 生成侧入口（图片 → 网格）

**参考图先合规（教程 `011` §2.2、`014` §4.2）**：原画直接喂 = 杂色/描边被当纹理 + 阴影被烘死。先把立绘炼成
**手办图**（硬体块、部件单色、无描边、无杂阴影；prompt 优先级：设计细节全保留 > 只去三样，逐部件打勾验收，翻车实测见 `405`），
分类后走专用提示词/专用分支。九特征点（眼/眉/鼻/嘴/发际/耳/肩/手/脚尖）缺的先补全再喂。
**两条口径别混（`docs/107`）**：喂**贴图投影**用「手办图」（去描边、部件单色，`405`）；喂 **Tripo/WorkBuddy 生成网格**用「`clean lineart` + `flat colors` + 浅灰底」的部位图/全身图模板（沙盒 openagi `apps/chara/app.js`）。把「必须先炼手办图」当唯一口径，会把生成网格需要的部件边界线一起洗掉。提示词一律英文直出（SD1.5 的 CLIP 不吃中文，`107` §二）。
**缺件先查台账 `603`（缺顶点 vs 缺骨）**：缺顶点（手指/发丝/眼部）→ 回生成端补，脚本侧补不了；缺骨/权重/色 → 脚本侧补。

WorkBuddy 自带 3D 生成接口实测约束见 `docs/004-GEN_SIDE_NOTES.md`（含输入互斥、ViewType 白名单、本地图进不了多视图、拼图 vs 单图）。生成后回到上面的预算与闸门，本机已有blender，请勿重复搭建html查看器。

**权威源与白模的分工（2026-11-29 定，`docs/116-tripo_mesh_redo_line` 五资产全量入库）**：
**白模（本地 remesh / 自建网格）只用于质检**——检查体块、比例、部件是否齐；**UV 与贴图一律由生成端给**，
本地侧补不回来（`602` 四条取色路线全灭的根源）。过检后回 Tripo **重生成带 UV+PBR 贴图的网格作为权威源**，
剥掉它自带的坏绑定（41 骨 Root 糊全身，`113`），走自家 Rigify 重绑 + `rtt_tripo.py` 动画重定向交付。
五件千恋资产全 PASS_WITH_LIMITS，DEF-spine 最坏 751→176mm，贴图从纯色变像素级花纹，省掉 S5 整个投影链。
网页版选**三角面**（GLB 交付必然三角化，无损失）；拆件可，但**贴图必须落在单图集**——
逐件小贴图 = 103 draw call + 蜂窝 UV（莲 6,569 岛），单图集才是引擎友好形态（芦花 63 件 + 8192² 单图集 = 表现最好）。

**本地 quad remesh 不是默认步骤**（2026-11-29 修正，别再当「拿到件先 remesh」）：
判据是**「生成端贴图是否可接受」**——可用 → 保留原网格直接走重绑链（117 证明焊接后的 tri 件一样好绑）；
不可用/没有 → 才值得 remesh 换干净拓扑，且贴图等生成端。remesh 会丢 UV+贴图，是「反正要重做贴图」时的顺路选择。

**多变体登记规范（2026-11-29 加，防「100 积分换 4 版只挑 1 版」）**：Tripo 一次出 4 个智能拓扑变体时
**全部保留、全部 `python _rigcheck\part_peek.py x.obj` 登记**（逐件体检 + 高度带定位 + 可疑件标记），
不挑一版走人。区分**设计级变体**（同 prompt 异 seed，逐件比件清单/件形态）与**拓扑级变体**
（同底模异 remesh，只比焊接健康，`objdiff` 够用）。坏件（齿轮虹膜/空腔壳）单独送生成端**局部重建**，
不整件重跑。规范与工具依据见 `docs/119` §五；逐件体检实测（芳乃 v2 虹膜件 碎52%/非流形55% 定位准）同 `119`。

**格式三腿分治（2026-11-28 定，2026-11-29 修订见 `docs/119`）**：素模/贴图交换腿（喂 Tripo/生图管线/重拓扑/拆件）与 `.work/` 试验中间件
**一律默认 OBJ**——贴图外挂（MTL+PNG）不藏旧色、无蒙皮可丢（喂贴图工具不会「产出丢蒙皮」）、
纯文本可被 `obj_peek`/`uv_peek`/`objdiff`/`rigfit` 直接读（二进制 FBX 无纯 Python 读取器，每次都得开 Blender，`114`）。
四边面**不再是本地加工目标**（本地 quad remesh 丢 UV 是负资产，见上与 `docs/119` §二）；
形变/动作验收探针例外（`glb_probe.py`/`glb_gate.py`/`deliver` 只认 GLB）。
交付腿仍是 GLB + `.blend` 不动：OBJ 装不下骨架/权重/形态键/动画，四条闸门三条在 OBJ 上无从谈起。
代价与边界（单 UV 层 / MTL 无 PBR / 无顶点色）见 `docs/002-ASSET_STANDARD.md` §九。

**智能网格（quad remesh）出的 OBJ 进门先焊，再谈别的**（2026-11-28 朝武芳乃 v1–v4 实测）：
`python _rigcheck\obj_peek.py x.obj` 看「连通块 / 边界边 / 重合顶点」三个数就够了。
四版都是 929–1,073 块 + 1.76–2.04 万边界边 + 6.6–8.2k 重合顶点——不是碎成一千片，是**输出端没做焊接**；
按距离合并 0.1 mm 后 41–56 块、边界边 −86%。**不焊直接绑 = 又一个丛雨**（缝在拓扑里，`seam_slip` 量到的会是几何本身的裂口）。
观感上焊前焊后完全一样，别用眼睛判。这批还带零 UV、零材质（`mtllib` 指向的 .mtl 一个都没有）、
绕向冲突边 71–228、焊后非流形 250–879，见 `docs/400-honami_obj_health_2026-11-28.md`；
同批马庭芦花独立复现了同一结论（983–1,138 块，`docs/600-luhua_obj_health_2026-11-28.md`）。
取景看形用 `mesh_render.py`（`--weld` 可做焊前焊后对比，`--box` 局部特写，`--outdir` 必须绝对路径）。

> **⚠️ 「先焊」只管未绑的生成件。已绑好权重的资产禁止焊。** 耀星 Body 42,195 顶点里 17,510 个共位点
> **全部跨壳体**，权重差 p50 0.055 / p99 1.0（52.7% >0.05）：焊了等于强行让不同骨同步变形 → 撕、露内表面、
> 自阴影误判成黑边。实测依据：耀星 Body 本体检查记录（**注：`闪耀星骑士-魔法少女` 目录已于
> commit `091dc17`（2026-11）暂时移除，其交付目录内的绑定体检与材质规范文档已不在库中，
> 此条留档于本文以保判断依据**）。判断顺序：**先看有没有权重**——有权重就不许动拓扑（除非重刷权重+重测）。

## 贴图阶段入口（S5，2026-11-28 加：教程 `010`/`014` + 芳乃反投实测；同日补 PBR 直用判据）

- **动手前先数原始 obj 有没有自带 UV + PBR（决定整条贴图路线，最易被跳过）**：
  `grep -c '^vt ' obj原始模型/*.obj`（>0 = 有 UV）+ ls 同目录有无 basecolor 真图（非占位 mtl）。
  - **有 UV + PBR**（鞍马小春实锤：vt 42633 + 4096² PBR 四张）→ **直接把图接 Principled BSDF 导 GLB**，
    零投影零立绘零碎岛，花纹像素级、动画随蒙皮不撕裂（`.work/pbr_koharu.py`）——**别走投影链**。
  - **零 UV**（芦花/芳乃：vt 0，碎岛是我们后来 Smart UV 切的）→ 才考虑投影/色块，且受下面岛数闸门卡。
  判据全文 + 两路线对照见 `docs/603-generation_defects_ledger_2026-11-28.md`、小春 `docs/602` 关联。
- **先出像素对齐参考图，再谈贴图算法**：同一相机渲「四视图 + 深度 + 带遮挡线框 + 透明底」的复合图再喂生图模型。
  对齐了才叫"给答案"，否则是让 AI 猜（`010` §3、`014` §3；落成流程 `405`）。
- **岛数闸门**：UV 岛 **>200 → 不做岛选拆件、不做反投烘贴图**（芳乃 1,294 岛：覆盖率 55%、丢 305 岛；
  芦花 3,493 岛独立复现：立绘投影采样 → 整片马赛克碎斑，部件 mask 治不了岛密度，见 `602`）。
  要用先回生成端降岛数（低面数 + 焊净拓扑，见上节）；quad-remesh 件四边面让岛比三角面多 2–3×，进门先数岛。
  数岛一条命令：OBJ 侧 `python _rigcheck\uv_peek.py x.obj`，**GLB 交付件用 `python _rigcheck\glb_uv_peek.py x.glb`**
  （纯 Python 直读，另出 texel 密度与「会糊岛」世界坐标定位，docs/116——贴图交付件进门先跑它）。
  **闸门只管采样型取色**（投影/反投/窗口均值，靠岛少才不糊）；**结构型逐岛平涂可视化不受岛数限制**——
  碎岛照样看得清 UV 切得碎不碎（视图工坊 UV 岛色图层实测，`106`）。
- **取色路线四条全灭，贴图优先由生成端解决**（2026-11-28 实测，`602` 第三轮 + `405` ⛔）：岛级投影（v4/v5 碎岛马赛克）、
  顶点级投影（v6 紫斑白袜 / v7 白斑斑驳 + 脚本两 bug，观感反而不如 v3 纯色）、OpenAGI 反投（1,294 岛覆盖率 55%）、
  Tripo 网版 Texture（碎岛拓扑只能出蜂窝马赛克，与 `403` §1 互证）。quad 路线**零 UV 是生成管线缺环节**（重拓扑没接 UV 步骤），
  不是四边面固有属性；本地贴图只做 AO/修色/known_limits，大面积取色等生成端（小春 Normal+PBR 一次给全是反例）。
  贴图试验的定位 = 检查脚本（暴露生成侧问题），不是产出路线。
- 道具类交付过 `run.py budget . --tier prop`（≤1,500 面）；贴图边长必须是 2 的幂（否则 mipmap 不生效）。
- **数值验收通道（`012` §2.2，2026-11-28 补）**：动画验收/穿模排查可跳过逐帧截图——
  `blender -b x.blend --python _rigcheck/bone_dump.py -- --out bones.json --step 8 --deform-only 1`
  出逐帧变形骨世界坐标+深度 JSON（160 骨 24 帧 ≈ 292 KB；去掉 `--deform-only` 则全骨 706 根 ≈ 1.3 MB）；
  标记脚尖/武器尖端等「边界点」就加 `VIRT-*` 辅助骨（use_deform=False），按名字读数。
  与 anim_probe/glb_probe 同口径（NLA 静音+双重形变中和）。
- 各阶段该翻教程哪一节：`003-PIPELINE.md` 的「教程 → 阶段分发表」（唯一分发点，别处别复制结论）。

## 入场预算（硬门槛：不过就不许往下走）

**这是门禁，不是参考值。** `budget` 不过就停手——先减面 / 分件 / 补骨，再谈权重。
今天四个方向（权重改判 / autorig / VRMify / 外部工具）各自跑完，撞的全是这一条；
从权重侧绕过去，最后都得回到这里，白花四倍时间。

绑不动先查规格，别先查权重。标准全文与出处：`docs/002-ASSET_STANDARD.md`。一条命令出数字：

```powershell
python _rigcheck\run.py budget .              # --tier mobile / pc / vrchat-pc / quest / prop
```

- **三角面**：可动交付 ≤3.5 万（移动/网页）、≤8 万（PC）；静帧高模不受此限。
  **AI 生成件默认 PC 档（≤8 万）**：生成端面数由 Tripo/VAST 面数滑块定，产物天然 4.5–6 万三角；
  移动档（3.5 万）是 VRChat Quest / 手游目标口径，对 VRM/GLB 交付不适用。
  **别为凑移动档减生成端面数**——减面动拓扑=丢 UV+贴图（`119` §二）；有移动端目标再手动减，否则按 PC 走。
- **骨数**：≥60 且含手指链。17 根 = VRM 形式合规（必需 15 根），但没手、没表情、没发丝。
- **面/骨比**：>2,000 硬分段必现，>10,000 等于这根骨绑不动这块面。参考值：VRoid 样本 34,890 面 / 202 骨 = 173。
- **道具/静物短路**：`--tier prop`（≤1,500 三角面、不查骨数）——不含形变的资产走 S0→S1→prop budget→S5/S6，**跳过 S2–S4**（`013` §2.1 混元减面链 5,000→1,300 面）。

超标先减面或补骨，再谈权重；四个老资产当前全部超标，实测见 `docs/002-ASSET_STANDARD.md` 第四节。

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
伪接缝（描边副本）已由脚本按「顶点数 + 包围盒」合并排除，详见 `docs/001-RIGCHECK.md`。

## 试验前预检（2026-11-28 加：跑工具前 3 分钟写三行，防止跑完才发现前提不符）

上任何新工具/新管线前，先在试验记录（或对话开头）写三行：
1. **工具的前提假设**：它为什么样的模型/数据设计？（岛数、件数、格式、拓扑来源）
2. **我们的资产差在哪**：逐条对，不匹配的点现在说，别等跑完再看。
3. **预期产物与验证口径**：跑完看什么数字判断成败。

依据：OpenAGI 反投管线跑通全链路后才发现 1,294 碎岛 vs 少岛假设不匹配
（`docs/404-fangnai_texture_trials_2026-11-28.md`），全白跑；朝向、配色两坑同因——
都是「跑完才发现该早点问的问题」。预检三行 × 3 分钟，换掉的是整轮废跑。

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
- **顶点组索引 ≠ 骨的枚举序号——凡读「某根骨的权重重心」一律按名字映射。**
  Rigify 生成骨架里第一根是 `root`（还夹着几百根 VIS 辅助骨），而顶点组只有形变骨那几个，
  两者顺序差一位（芳乃：501 骨 / 73 顶点组）。用 `enumerate(arm.data.bones)` 去索引 `v.groups[].group`
  会把每根骨的权重重心算到**相邻骨**头上，读出来的「骨在不在肢体里」全是错的。
  正确写法：`name = mesh.vertex_groups[g.group].name` 再按名字找骨。
  见 `docs/504` §五。
- **「标注左右对不上」先量网格，别先怀疑命名。** 芳乃的 `.L` 链自相矛盾，
  根因是**几何**：网格是动态站姿（两腿都在中线一侧），ARP 检测 + 「镜像左边得右边」的修补
  把两条腿链摆成互相跨中线，骨不在腿上、权重也错配。
  「镜像左边」这类省事写法的前提是**网格左右对称**，前提不成立就会把几何 bug 做成了标注 bug。
- **别在任何渲染/比对脚本里硬编码朝向。**「front」是**资产的属性**，不是脚本的常量：
  仓库里同时存在两套朝向约定（旧自建线 -Y、Tripo 重绑线/ARP 线 +Y），
  硬编码 front=(0,-1,0) 曾让 8 件交付资产的 `shots` front/back **全线渲反**
  （芳乃的「正视图」是后脑勺）。每件资产导入后先 `python _rigcheck\facing.py x.glb` 判一次正面轴；
  `run.py shots` 现已自动判（脚趾骨指向 = 面朝方向），无骨架资产才用 `--front-axis` 手动指定并写进交付记录。
  见 `docs/125-facing_axis_2026-11-29.md`。
- **`run.py overlay`（设定图叠模型正视图）是辅助尺子，不是第五道闸门。** IoU 无量纲、
  与闸门的「边长绝对增量 mm」量纲不共享，且立绘多为动态姿势——**只做同资产横向比较**
  （换版本/换立绘/换对齐），不进 pass/fail。先例：接缝错位这条检测至今也没进闸门。
- **量任何东西之前先认「当前指针件」**：交付文件是 `asset.json` 的 `files.glb`，
  **文件名不等于指针**（丛雨/芳乃/小春/芦花的指针是 `*_sym_animated.glb`，
  不是同目录的 `*_tripo_animated.glb`；两者骨架不同，左右标签也不同）。
  拿错文件读数全废——本轮四件 overlay 就先跑错了版本才发现。
- **别把「四条闸门全过」当「资产可用」——还要查「骨在不在肢体里」。**
  四条闸门答的是权重有没有/拉不拉爆；**骨架与网格可以差一个变换而闸门全过**：
  鞍马小春指针件 `koharu_sym_animated.glb` 的网格相对骨架**差一个反射**
  （网格面朝 +X、骨架脚趾 +Y，手骨悬空 30 cm，动画打不到部件），
  交付件当时仍标 PASS_WITH_LIMITS（**该件已于 2026-11-29 晚反射复位并重导，见 `docs/503` §3.2**）。体检：
  `blender --factory-startup -b --python _rigcheck\asset_rig_frame.py -- <仓库根> <glb 相对路径>`
  （判据 J1 臂轴一致 / J2 手骨在网格里 / J3 转骨驱动哪块 / J4 朝向双源一致）。
  **朝向判据只读骨架，骨架能自洽地胡说**——`facing.py` 必须配网格侧交叉验证。
  见 `docs/129-rig_mesh_frame_check_2026-11-29.md`、`docs/503-koharu_frame_mismatch_2026-11-29.md`。
- **基准立绘登记在资产元数据里，别在命令行里敲路径。** `asset.json` 的
  `refs.character_art`（相对资产目录）= 这件资产的基准立绘；
  `manifest.py --ref-art` 登记，**重跑 manifest 不会洗掉它**（与 `known_limits` 同类坑）。
  取用：`python _rigcheckun.py overlay --asset X`（不给 `--ref` 就取登记的）、
  `overlay --all`（全树刷）、`overlay --check`（**不渲**，只比指纹，秒级，
  退出码 1 = 有读数过期）。**跨版本比较前先跑 `--check`**——
  读数 JSON 带 `tool_version`/`glb_sha256`，工具一改、交付件一重导，读数当场作废
  （2026-11-29 实测：另一条线 18:58 重导小春，读数 0.6889→0.6842，旧 JSON 自己不会说这件事）。
- **量轮廓对照前先确认「模型没被画幅裁掉、也没被镜像摆位」。** `run.py overlay` 的读数
  （IoU/分带/长宽比）在这两种情况下都是废数，且**看起来跟真数一模一样**：
  画布按**高度**定尺 → T-pose 模型比立绘宽时横向被裁（芳乃/茉子/小春中招，丛雨不中招）；
  相机**屏幕右方向写反** → 模型落到 `W−cx_px` 而不是 `cx_px`。
  屏幕右的唯一正确取法 = **相机的 local X = `up × front = (−f₁, f₀)`**（相机 local Z = front、
  local Y ≈ +Z，右手系下 X = Y × Z）——取反就是把整幅图左右翻转；
  横向锚点也不能用整幅轮廓 bbox 中心（立绘单侧长发会拽偏它），要用**躯干带中心**。
  三个坑都在 2026-11-29 晚修掉（`docs/127` §五之二），同一天两版读数只差 0.03–0.14 IoU，
  **肉眼分不出**——所以 overlay 读数只在**同一版工具**下横向比，跨版本必须两件都重跑。
  读 `ref_overlay_*.json` 时先看 `model_clipped` 与 `canvas_pad_px`，
  并看打印的**躯干对齐误差（≤2 px 才算对齐）**与 **`chirality_*` 手性读数**。
  **判镜像别看 `delta_iou_mirror`**（近对称站姿上无判别力），看手性读数，且先判骨架标签
  canonical 与否（Tripo 重绑线八件非canonical，会报「.L 在屏幕左」——那是标签问题）。

资产控制台正式入口：仓库根 `python _rigcheck\run.py serve`（默认 127.0.0.1:8123，`--port` 改）→ http://127.0.0.1:8123
（2026-11-30 起收进编排器，`run.py` 的命令表就是唯一入口清单；`/api/status` 带 `viewer.sha`，
顶栏可见——**改了后端没重启服务，页面会自己说「跑的是旧代码」**。裸跑 `viewer_serve.py` 仍等价。）
**换机器/双击启动请用 `_rigcheck\serve.cmd`（POSIX 侧 `sh _rigcheck/serve.sh`）**：它先切 UTF-8
（`chcp 65001` + `PYTHONUTF8=1`）再起服务——本机 `sys.stdout.encoding` 实测是 `gbk`，
而 run.py/探针输出满是中文与 `✓ ⚠`。写批处理的硬约束：**`.cmd` 必须纯 ASCII + CRLF**
（cmd 先按 OEM 码页逐行解析、后才执行 `chcp`；LF 还会切断 `if (...)` 块）。
同端口重复启动现在会被拒绝并提示换端口——Windows 下第二个进程能「绑定成功」，
两个服务随机分请求，正是「新代码在跑、读数却来自旧进程」的成因（`docs/146` §五）。
（A+B 融合版：左 rail 五视图=资产总览/进门分析/缺陷定位/数据源/口径速查，顶栏徽章+全局资产选择器，右栏资产库抽屉，底栏下一步命令复制；
AI 走 `/api/status`、`/api/analyze`、`/api/defect`，见 `docs/105`）。
只想亲眼看一眼视口（不产出数值）：开 GUI，插件自启后 `python _rigcheck\bl_bridge.py shot --out x.png`，
说明见 `docs/001-RIGCHECK.md`。别为了看视口去装 MCP。
**动作的超线边也能在查看器里看**（2026-11-29 新增，`docs/506`）：「出动作 defect 数据（逐帧超线边）」按钮 → `_rigcheck/anim_defect_export.py` → `reports/defect/<资产目录名>/animdefect_*.json`（与 defect 同 schema，viewer 零改动渲染）；姿态行给「主骨」、tooltip 给「本帧骨归因」——**动作撕裂的位置与骨归因不必重跑 blender 就能复核**。
**defect/animdefect 读数一律按资产分目录**（2026-11-30 定，R13-F2 收尾）：写 `reports/defect/<资产目录名>/`，
与 `reports/part/<资产>/`、`reports/uv/<资产>/` 同构——**目录即归属**，别再平铺到 `reports/` 根
（平铺时代 `defect_unicorn_tripo.json`=战舰少女、`defect_unicorn.json`=碧蓝航线，同名族并排必踩）；
viewer 按钮同址落盘，`/api/datasources` 仍兼容读平铺旧路径（同名以子目录为准）。
要把探针读数变成「哪里有问题」（超线边/接缝指着看）：`defect_export.py` 导出 +
`_rigcheck/defect_viewer/` 叠加渲染（数值仍只认探针，viewer 不算指标），见 `docs/105-defect_viewer_2026-11-28.md`。

## 新资产绑骨入口（2026-11-27 常陆茉子实测）

生成件默认无骨架，走 `Rigify 带手指 metarig + 骨热`，别再拉外部工具或搜论文：
Rigify 是 Blender 5.2 内置（`addons_core/rigify/`），`metarigs/human.py` 自带全手指链；
论文只给"合理权重"，给不了"过不过 0.9% 身高 gate"（见 `docs/007-PAPERS.md`）。

**权重分路看件-骨域对齐度（2026-11-29 定，详见 `docs/119` §四）**：
件边界对齐单骨影响域（解剖边界拆件、硬质附件）→ **件→骨直接指定权重 1.0**，跨件错位天然 0，
等价 heat 且更可控；跨关节长壳（裙摆/大袖/躯干）与 Tripo 自由拆件（`tripo_part_N`）→ 仍走 heat+零权重吸附
（`117` 莲 103 件全链实测：5–13mm，跨件错位 0.0）。别对跨多骨域的件硬整件绑死，必撕裂。

**绑前 30 秒预检**（2026-11-28 加）：`python _rigcheck\run.py rigfit x.obj|x.glb`——
面数/面骨比预测/焊接（0.1mm 焊接模拟内建）/UV/翻面/材质逐项判定+动作清单，BLOCKED 就别开绑；
两版生成件对比用 `objdiff`。判据与输出读法见 `docs/111`。

0. **摆位可走 ARP AI 自动化**（2026-11-28 茉子试点，DEF-spine 最坏 134mm 优于手写 220mm）：
   三条命令 smart_render → smart_joints → smart_metarig 出 stageA.blend，接原 stageB。
   铁律与坑见 `docs/103-smart_metarig_trial_2026-11-28.md`（侧别交换、膝踝误差先目检再信、
   spine.004 精确接链、眼位网格锚）。只支持站立 A/T-pose；手写字典流程仍是回退。手指推理（smart_fingers + --fingers）可选：全对三角化定稿实测与默认缩放打平（fist 18.98 vs 18.97），且 ARP random_pairs 抽对会让单次读数出假优势（7.3~44.9 随机），默认不启用。
1. **生成端先控面**：`--face-count 60000`（脚本默认 50 万是存量 143 万面的元凶）。
   6 万面 / 160 形变骨 → 面骨比 375:1，结构闸门 PASS；存量是 84,148:1。
2. **metarig 必须按模型实际关节逐骨摆位**，不能整体缩放或整体旋转 T-pose。
   **抄别的资产的 rig 模板前先量本件轴向**（丛雨 v1/v2 实测代价）：VAST 件每件朝向可能不同
   （小春脸朝 -Y 臂沿 ±X，丛雨脸朝 +X 臂沿 ±Y），照抄模板 = 四肢骨摆进空气，
   而探针读数只认 DEF-spine 躯干、四肢「干净」是骨不在位的假象（seam/anim 读数一起骗）。
   30 秒量法：手臂带内 |x|max vs |y|max 谁大 = 臂沿谁；最简修法是把网格旋到规范系再 apply、走原模板。
   验证骨真在肢体里：GLB 上转 DEF-thigh 45°，数腿区被驱动顶点占比。同一份网格三版对照：默认 T-pose 177/960 超线 → 整体转 50° 135/960 → **逐骨摆肩/肘/腕/指 114/960**，
   复合 37→29/48。手法和每一步数字见 `docs/300-matsuri_rigify_trial_2026-11-27.md`。
3. **形变只在导出的 GLB 上量**（`glb_probe.py --poses`）：Rigify 的 `DEF-*` 带 `COPY_TRANSFORMS`，
   在 `.blend` 里转会被约束当场覆盖 → 174/186 次旋转空转判过（`docs/100-AUTORIG_TRIALS.md` §二）。
4. **✅ `deliver --poses` 的 Rigify 假通过已修（2026-11-27）**：根因不是关键词表（子串匹配能认 `DEF-upper_arm`），
   是形变步在 `.blend` 里转 `DEF-*` 被 `COPY_TRANSFORMS` 覆盖 → `blocked=694` 空跑判过。
   `run.py cmd_deliver` 现在检测到 `skipped>0` 或 `poses_blocked>0` 就自动用 `glb_probe.py` 补跑覆盖，
   无约束资产不触发。Rigify/ARP 类骨架交付后仍建议单独跑一次 `glb_probe.py --poses` 复核。
5. **挡不住的别硬修**：`DEF-spine` 转 45° 的 182mm 是几何必然（腰侧顶点离骨轴 ±0.1m），
   权重归并 / 层级扁平 / 骨加长 1.8× 四次实验全部无效，详见 `docs/300-matsuri_rigify_trial_2026-11-27.md`。
   要过 gate 只能改验收口径（躯干骨放宽或降角度），或写进 `known_limits` 交付。别试第五种改法。
6. **Blender 5.2 metarig 摆位两条硬事实**（鞍马小春实测，`docs/500-koharu_rigify_delivery_2026-11-28.md`）：
   human metarig **没有 `neck`/`head` 骨**——`spine.004/005` 是颈、`spine.006` 是头、face 为其子链；
   摆位必须**链式走**（子骨 head 显式接父骨 tail，face/手指子树整体刚性平移），
   逐骨各摆各的会被 `rigify_generate()` 判 `Cannot connect chain - disjoint`。
   **断连只为摆位；generate 前按默认 CONN 模式原样恢复**——typed 根骨（`spine.004`/`face`/四肢根）
   默认断开是 rig 边界声明，按距离重连 = 父 rig 吞链 → disjoint（茉子 v4 实测，
   `docs/300-matsuri_rigify_trial_2026-11-27.md` 附二；5.2 human metarig 159 骨默认 99 连）。
   **generate 前一律删 face 子树，表情走贴图/morph**——判据是「表情走什么」不是「脸上有没有肉」：
   小春（无五官）删后 −47%；丛雨（**有清晰五官**）FACE_KEEP 对照实验 facekeep 44,361 超线边 vs noface 22,528（−49%），
   face 骨 ±45° 对表情毫无帮助只贡献撕裂（`docs/201-congyu_rigify_redo_2026-11-28.md` §二）；别为凑 budget 骨数留零权重表情骨。
7. **heat 全零 / GLB 链骨断裂的根因清单**（马庭芦花实测，`docs/601-luhua_rig_2026-11-28.md`）：
   heat 报 "failed to find solution" 先删零面积面/零长度边（8 个零面就够让全部顶点拿不到权重）；
   二级链骨要 DEF- 前缀 + `use_deform=True` + 父骨从 ORG-\* 换成 DEF-\*，删空骨先做祖先保护，
   否则 GLB 里链变根关节 / 顶点落 neutral_bone。后台摆姿验形变：读 evaluated mesh、
   转 IK 目标不转 FK（`--factory-startup` 下 rigify UI 脚本被禁，FK/IK 双 COPY influence 都=1）。

## 目录约定

- 每资产在**资产根目录**放一份 `asset.json`，由 `manifest.py` 生成，`status` 由事实推导，不手填；
  子目录里的旧副本一律删掉，避免同一资产出现两份互相矛盾的状态。
- 每个资产 `说明.md` 的「下一步」必须写**当前处于 S 几 + 下一阶段入口命令**（状态机见 `docs/003-PIPELINE.md`）：
  这是阶段指针的落点，一个阶段收尾时顺手推进它——AI 绑完不停机靠的就是这个指针被维护。
- 脚本只进 `_rigcheck/`；**文档一律进 `docs/`**（标准、调研、试验记录、逐资产验收报告），索引见 `docs/README.md`；
  `_rigcheck/reports/` 只放数据（`*.json` 读数、`*.png` 渲染），不再放 `*.md`。资产目录里只放资产、`asset.json`、该资产的 `说明.md`。
- `AGENTS.md` 留在根目录（工具默认读根），只写会改变行为的规则，细节引到 `docs/`。
- git 只收 `*.md` 与 `asset.json`（白名单在根 `.gitignore`）。`.blend/.glb/.fbx` 不进库，
  改完资产重跑 `_rigcheck/reports/backup_manifest.sha256`，校验方法见 `docs/001-RIGCHECK.md`。
  `_rigcheck/` 本身不在白名单内——它是 clone 进来的嵌套独立仓库（`rigcheck-tools`），改脚本去那里单独提交推送。
- Blender 探针共用 `_rigcheck\riglib.py`（选骨架、联合包围盒、清姿态、绑 action slot）。新写探针先看它，
  别各自再挑一次网格或自己拼 `animation_data.action`。
- 同资产多版本用 `-vN` 后缀，不覆盖旧版；`dbg_*` / `diag_*` 属中间件，不放在交付目录。
- **外来脚手架不进本库**（2026-11-29 实测）：OfficeAce（office-claw）的 governance bootstrap pack v2.0.0
  会往项目根注入 `BACKLOG.md` / `SOP.md`（docs 根下）/ `features/` / `discussions/`（docs 下）/ `decisions/.gitkeep`
  （讲的是 worktree→quality-gate→peer review→merge-gate→PR 的 web/TS 流程 + Biome/pnpm，本仓库零实现，
  且与 `decisions/` 的 ADR 体系撞名）。已清理并把 `.office-claw/` `.workbuddy/` 加进 `.gitignore`；
  **再被注入就再删**，别让它进版本库（SOP 一进来 `docslint` 就报「未收录 + 无编号前缀」）。
  判据与痕迹见锐评台账 R7-F36。
- 已绑定资产（**2026-11-29 起 8 件指针均出自 Tripo 重做线**，但**文件名分两族**：
  丛雨/芳乃/小春/芦花 = `*_sym_animated.glb`（ARP 对称重绑线），茉子/战舰 = `*_tripo_animated.glb`，
  莲 = `lian_tri_animated.glb`，碧蓝 = `unicorn_animated.glb`——
  **别按文件名猜指针，认 `python _rigcheck\run.py status .` 的 `files.glb.raw`**；
  见 `docs/116-tripo_mesh_redo_line`；下文 11-28 条目为旧自建网格线存档记录）：
  `千恋万花-丛雨`、`千恋万花-常陆茉子`、`千恋万花-朝武芳乃`、`千恋万花-鞍马小春`、`千恋万花-马庭芦花`、`永不枯萎…-莲`、`碧蓝航线-独角兽`、`战舰少女-独角兽` 全部 PASS_WITH_LIMITS。
  - 马庭芦花旧线悬案消解：602 第三轮曾判「v3 观感最优、指针暂挂 v7 待用户定」——**整条旧线已被 Tripo 重做线替代，v3/v7 均降为存档，无需回退**（新线 DEF-spine 751→176mm + 碎花贴图像素级，见 `docs/116-tripo_mesh_redo_line`）。
  - 丛雨 11-28 曾走 quad-remesh 和服4 底模 49,692 面（`congyu_textured.*`），旧 143 万面存量在 `_rigcheck/legacy/congyu/`；芳乃 11-28 补 S4（`fangnai_animated.*`）；小春旧线 `koharu_animated.*`——均为旧线存档，当前指针已换 tripo 件。
  - `闪耀星骑士-魔法少女` 已暂时移除（commit `091dc17`），不在当前资产树。

## 提交纪律（2026-11-29 定：全交，不犹豫）

- **工作区有改动就一次性全交**：`git add -A` + 一个提交，不挑文件、不问「要不要提交」。
  多代理并行仓库里「谁改的」分不干净，分开提只会互相卡；防御性分拣是纯浪费轮次。
- **改动是为提交而生的：不撤销、不重做，交全量**。工作区里的改动不要为了「回到干净起点」
  先回滚再重做一遍，也不要把改动分成「验证用」和「真改动」两拨——全量交就是它该有的样子。
  验证要改文件时先复制一份备份、用完从备份还原，**别用 `git checkout --` 恢复现场**——
  它会把同文件里尚未提交的真改动一起撤掉（2026-11-29 实际踩到：一次注入验证的 checkout
  撤掉了 `AGENTS.md` 与 `docs/003-PIPELINE.md` 的未提交改动，提交 message 说了而文件里没有）。
  真被撤掉了就重新落盘、补一个提交，不改写历史去补。
- 一次改动一个提交，message 写清改了什么；同一工作区含多人改动时允许一个提交装下，
  message 列要点即可，不必强行归属。
- 两仓库各自 `git add -A`；先工具仓、后主仓库。push 前 `git pull --rebase`，只有真冲突才停，不 `--force`。
- 提交前顺手跑 `table` / `critique` / `toollint`（各一秒）；**红了也交**，把红项写进汇报——
  提交不是质量门，检查才是。

## Sandbox 纪律（2026-11-28 定稿：资产内 .work/）

- **资产实验全部走 `资产目录/.work/`**，不用中央沙箱按日期/拼音建目录（`sandbox/20261128-fangnai-rig`
  这类名字用户无法知道在开发什么，已废除）。`.work/` 在 .gitignore 排除，删资产=删目录无残留。
- **动手前先 ls 该资产的 `.work/`**：重跑既有流程前先看有没有可复用的脚本与报告，别自建平行目录。
- **公共设施不复制**：`_rigcheck/` 探针、Blender、公共沙箱（`sandbox/auto_rig_pro` 等工具目录）仍在原处；
  `.work/` 只放该资产私有的脚本、中间件、废版与报告。
- **交付物进 `绑定成品/`**：最终 .blend/.glb 复制到 `资产目录/绑定成品/`，asset.json 的 files 指向仓库内相对路径。
