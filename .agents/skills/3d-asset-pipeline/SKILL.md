---
name: 3d-asset-pipeline
description: 本项目生成侧入口（统一 G0–G4 阶段命名）：G0 参考图（接手、立绘、三视图、T-pose）；G1 白模（WorkBuddy、Tripo P2 生成、白模体检、格式、选版）；G2 贴图（整模 UV / 拆分补全 / 贴图、PBR、糊与串色修补）；G3 焊死/结构定稿；G4 选版入库与 asset.json 交付。绑骨起走 rig-binding（绑定侧 S4–S6）。
agent_created: true
---

> **入口分工**：「骨、权重、蒙皮、动作、绑定验收」只读 `rig-binding`；「生成、参考图、UV、贴图、格式、入库」只读 `3d-asset-pipeline`。同一轮两头都要（新资产从生成做到绑完）时，先用本卡定位阶段，进入绑骨（U2）后切到 `rig-binding`，之后不再回读生成侧。
>
> **交界事项的归属**：几何缺失或破面、拆件形态、UV 与材质分区归本侧；骨位、权重、弹簧、长壳连续性（发/裙的缝）归绑定侧；判据阈值与渲染口径归判据层。细则见 [cross-side-ownership](../rig-binding/references/cross-side-ownership.md)。需要推回对面时，请带上三样：可复现命令、机读证据、一句「为什么只能在这一侧修」。

# 3D 资产产线入口

> **分工方式**：用户在网页或目视现场看到什么就说什么，模型按手册计算并给出下一步。模型不看实时现场，但可以看已保存的对照图、截图作为观察线索，不把观察当判据。各阶段卡里的「AI × 用户分工」表都是这条的展开。
> 网页操作也可以由模型代做（见 [web-ui-dual-use](references/web-ui-dual-use.md)）：同一张卡按「人怎么点 / 模型怎么代做 / 共用判据」双列写，判据只认页面可读文本、按钮状态和数值读数，截图只作线索；涉及扣积分或额度的步骤，先停下来等用户确认。

**三层事实源**：本 skill 管操作（唯一）；`docs/` 管证据；`AGENTS.md` 是不超过 70 行的红线。阶段、命令、判据阈值、闸门只写在这里；`docs/` 只放 why、A/B 对照、ADR 和逐资产验收。同一条只留一处。

> **遇到冲突怎么判**：操作步骤和阈值以本 skill 为准；「网页版支不支持某个操作」这类事实断言，以 `docs/` 里的实测和截图为准。
> 实测变了就按实测改卡，让卡和实测同源。每条关于「支持 / 不支持」的结论都写清**形态**（几个文件、每个文件几个网格）和**证据锚点**（docs 编号或截图路径）；形态说不清时先问一句，再给路线。
> 机械校验：`python _rigcheck/claim_scope.py .agents/skills/3d-asset-pipeline`（有未标注适用条件的断言时退出码为 1）。
本 skill 放在 `.agents/skills/`（直接列目录看不到，直接 Read；`git ls-files .agents` 可列全部条目），职责两件：判定当前阶段，给一条命令和一个 reference 指针。按指针按需读，一次一份。

## 开工三行（每次都先写）

- **本轮阶段**：生成侧 G0–G4 中的一个（阶段名一律 G 编号；绑定侧 S4–S6 与 U 车道另计），见下方决策表；一次只推进一个阶段。
- **停止条件**：出现什么读数或产物就可以收工。
- **读取预算**：本轮最多读几份 reference、几次定向检索；超限就拆到下一轮。
- **断言先看形态**：先写清手里的件是「单文件多 part」还是「N 个独立单网格件」，再给路线；形态说不清就先问一句。

**谁定目标（D5）**：目标（做到什么算完）、边界（哪些不碰）、先做哪个，这三样由用户定；出现这三种未知时，先去 `scope-grill` 一次问全（给选项），回本卡再开工。读数、现状、历史判例属于可查项，自己跑。

**六仓纪律**：主仓只收 `*.md` 方法文档；`_rigcheck/` 脚本、`reports/` 读数、资源区生成源、成品区台账与 Release 成品、绑定石山各自独立仓。改脚本要在 `_rigcheck/` 单独 commit。详见 [硬规矩](references/hard-rules.md)。

**认源**：找生成原件先读 `asset.json.files.gen_obj`，目录里第一件只作线索。`贴图生成*` 是最终生成源，`智能网格` 只是白模归档，`绑定工作区` 只作交付/对照。若 `gen_obj` 还指向智能网格、而贴图生成目录有同版件，先改指针（`GEN_PTR_STALE`），再开绑或重导。完整顺序见 [硬规矩](references/hard-rules.md) §认源顺序。

**写入或提交任何模型字节之前，先读仓库根 `REPO_MAP.md`**：六仓落点表按它一字不差地选。工程源只认成品区的 `.blend`，glb 是从 blend 重建的派生产物，不入库；模型放主仓会被 `.gitignore` 吃掉。云端生成完模型提交不进去，九成是落错了仓——提交前跑 `git check-ignore -v <路径>` 自检。

## 阶段决策表（新 AI 先对号入座）

| 用户想做的事 | 阶段 | 先读 |
|---|---|---|
| 接手资产、看现状、建新角色目录、查这活干过没 | G0·接手 | [g0-intake](references/g0-intake.md) |
| 导入立绘、做或裁参考图、T-pose、三视图、侧视正误、袖分离；**网页图片模式一键出四视图**（立绘→生图→多视图） | G0 参考图 | [g0-reference](references/g0-reference.md) |
| 生成 3D（WorkBuddy 接口 / 指导用户去 Tripo P2）、四变体、zip 入库；**四视图过三闸后的模型页提交**（高精度⇄智能网格、报价、子图标） | G1 白模·生成 | [g1-generation](references/g1-generation.md) |
| 网页操作要人机双写、模型代点页面（上传、点按钮、读额度、截图存证） | 横切（写法） | [web-ui-dual-use](references/web-ui-dual-use.md) |
| 检查白模几何、拓扑读数、要不要回生成端 | G1 出口体检 | [g1-white-model-check](references/g1-white-model-check.md) |
| 可疑件要**定位、出图、定责**：分级判据、单一遮罩、边级诊断图、修复与纹理解耦 | **G1 出口体检·诊断** | [g1-diagnosis-render](references/g1-diagnosis-render.md) |
| FBX/OBJ/GLB 格式选型、入库用哪种 | G1 白模·格式 | [g1-format-selection](references/g1-format-selection.md) |
| 多版里推荐哪版、结论怎么表述 | G1 出口体检·选版 | [g1-variant-selection](references/g1-variant-selection.md) |
| 基准版有跨件穿模、进 UV 前要不要先做 clearance、怎么切批（**对数不等于工作量，壳数才是**） | **G1 出口体检·跨件 clearance** | [g1-clearance](references/g1-clearance.md) |
| **G2 开工拿不准走整模 UV 还是拆分**（填三行：交付目的 / 消费端 role / 件形态；拆不拆、拆成什么件由 role 词表反推） | **G2 路线决策** | [g2-split-decision](references/g2-split-decision.md) |
| **件叫什么、角色怎么判、分件边界在哪**（role 名、zone 区间、件名规范、硬边规则的单一真源） | 横切（件角色） | [part-roles](references/part-roles.md) |
| 白模基准版在手、**单网格**要展 UV（先落盘跑 `uv_peek`） | **G2 贴图·网页 UV** | [g2-smart-uv](references/g2-smart-uv.md) |
| **已有 UV/候选图集 UV 翻面、重叠、UV 岛碎裂、需合法化/合并**（本地语义 UV 线：精确单射审计 → 合法化 → 保单射合并；不改几何不删面） | **G2 贴图·本地语义 UV 合法化** | [g2-smart-uv](references/g2-smart-uv.md)（§不走本卡入口第 4 条；工具 `_rigcheck/uv/uv_injectivity.py` / `uv_legalize.py` / `uv_chart_merge.py` / `uv_semantic_*.py`） |
| 整模 UV 已过闸，或**单文件多 part 的拆件**（这类才跳过 UV；N 个独立单网格件按 G2 网页 UV 逐件走），要出首版贴图 / PBR | **G2 贴图·网页贴图** | [g2-texture-first](references/g2-texture-first.md) |
| 网页导出件改名归档、四处引用同步（UV 件与贴图件共用） | 横切（阶段之外） | [export-naming](references/export-naming.md) |
| 白模要拆成独立部件或补封闭切口（打印、可换装分件；**拆完按件导出成独立单网格件时，每件仍可走 G2 网页 UV**，只有单文件多 part 才不展 UV） | **G2 贴图·拆分→补全** | [g2-cloud-split](references/g2-cloud-split.md) |
| **脸或眼贴图糊、串色，想让头部单独成件单独出图**（**重出整件是抽卡、不可靠**，只有提权重才可复现） | **G2 贴图·头部独立件** | [head-part-texture](references/head-part-texture.md) |
| 分件头件落回身体、核对头大小与**头发重合**（只比轮廓无区分度，要看发色掩膜） | U1 绑前对位 | [head-hair-fit](references/head-hair-fit.md) |
| **分件头身分别生成**（U1c）、头件要落回身体：锚点→海选→反推缩放位移→复测逐行（**缩放位移按搜索来，不手调 SCALE/HSCALE**） | **U1c 分件对位** | [head-align-search](references/head-align-search.md) |
| **两件要接成一体**（焊颈、接袖、接裙）：找开口环→配对→桥接→复测新增非流形与环残留（**须显式给锚点环，自动配对在原始网格上不稳**） | **U1d 分件装配** | [u1d-part-join](references/u1d-part-join.md) |
| **手上没有 OBJ、只有截图，或要在手机上做第一次粗对位**：四张同机位 plate + 立绘垫底 → 拖出 `s/DX/DY/DZ` → 导坐标卡（给 GUI 或人用） | **U1c 图版工牌** | [align-workbench](references/align-workbench.md) |
| 绑骨、绑权、形变闸门、Rigify/ARP（**绑完先过 `splitgate`**） | U2 绑骨（绑定侧 S4） | **绑定侧入口 [rig-binding](../rig-binding/SKILL.md)**（[u2-bind-pointer](references/u2-bind-pointer.md) 已改为指针） |
| 用 Tripo 网页版预览绑骨或取动画曲线（与项目交付格式有冲突） | **外线 Tripo 绑骨与动画** | [rig-binding/route-tripo](../rig-binding/references/route-tripo.md) |
| 贴图、UV 岛、手办图投影、减面 | G2 贴图·修补（G2 本地修补） | [g2-texture-patch](references/g2-texture-patch.md) |
| 交付出库、验收、asset.json 指针、多服饰归属、控制台 | G4 选版入库·交付（交付卡 g4-delivery） | [g4-delivery](references/g4-delivery.md) |
| 写阶段汇报、体检结论、选版结论：**实用数据与示意图在上，完整数据与原理图在下** | 横切（写法） | [report-layout](references/report-layout.md) |
| 让面向用户的文字更自然、更像人话 | 横切（文风） | [voice](references/voice.md) |
| 不知某词含义、工具用哪个、文档去哪找 | 横切 | [doc-map](references/doc-map.md) |

> **阶段口径**（ADR-007，`docs/017` §一）：指代阶段一律写 **G-编号**——G0 参考图 / G1 白模 / G2 贴图 / G3 焊死·结构定稿 / G4 选版入库；绑定侧叫 **S4–S6**。本技能参考卡与工具名已统一为 G-前缀（`g0-intake`…`g4-delivery`、`g1gate` / `g1_pick`），不再使用旧 S-卡号。
> **卡号编制**：阶段用 G0–G4；G2 下并列 `g2-split-decision`（路线决策，先于下面三张）、`g2-smart-uv`（整模 UV）与 `g2-cloud-split`（拆件→补全），贴图 `g2-texture-first`，修补 `g2-texture-patch`；U 车道是 `U1 拆件/对位`、绑骨与权重 `U2`、动作 `U3/U4`；横切卡不带号（`export-naming`、`part-roles` 件角色真源）。历史文档保留旧编号作档案。
> **静态件**：百万面展示件、雕像、道具不进绑定流——`run.py deliver --bind-intent static` 跳过绑定、形变、动作三步，asset.json 写 `bind:"na"`（结构闸门照判）。`na` 表示「从未绑过」，不是「绑定通过」。
> **交付现状图**：`run.py deliver --shots auto` 在固化前渲一份四视图 contact 到 `<件目录>/体检图/交付现状/`，manifest 冻结 `checks.shots`（目录 + contact/source 双 sha256 + epoch）。新件默认开，老件默认关（30–50 秒量级）；失败只写 error.log，不拦交付。正面轴判反的件要显式加 `--shots-front-axis`；体检用 `deliver_shots_audit.py --root rigcheck-dist`。图回答「谁在前、哪一层」，毫米读数仍归 metrics。

## 全阶段共用的九条硬闸（违反即停）

1. **底模先干净再往下**：生成件有问题时，先告知用户做局部重绘，修好再进绑定（G0/接手死路表）。
2. **已绑权重的资产保持拓扑冻结**：先查权重；有权重就只改骨和权重，未绑才按 0.1 mm 口径焊。
3. **预算门禁**：面数与骨数按 `rigcheck_util.BUDGET_TIERS` 四档（pc / mobile / vrchat-pc / quest，含手指链；数值只在该常量里改），过门禁才开绑。
4. **FBX 不是 OBJ**：FBX 是权威几何源，入库前须经 `fbx_to_obj.py` 转成焊后 OBJ；`part_peek` 遇 `.fbx` 会显式报错，按提示先转 OBJ（docs/714）。
5. **选版说「基准版」不说「最优」**：推荐 = 判据读数 + 可复核命令 + 留局部重绘出口（docs/717）。
6. **白模只放行到分支**：G1 出口体检出基准版后，在 **A 整模 UV→贴图** 与 **B 拆分→直接贴图** 之间二选一；分支定完再进 U2 绑骨。UV 与拆分互斥，贴图是两条分支的共同下游。
7. **白模进网页必须有本地读数**：送网页的版本本地落盘 + 同件 `run.py g1gate` 过闸 + 原始件归档；有读数才开 UV 或贴图，网页历史里「看着像」不作数（[g1-white-model-check](references/g1-white-model-check.md) §出口硬闸）。
8. **A 整模 UV→贴图必须有 UV 件读数**：UV Save 后先导出 UV-only 件，跑 `uv_peek` / `glb_uv_peek`；有读数才点 Texture，不过闸回 Retry（[g2-smart-uv](references/g2-smart-uv.md) §口径句）。**未 Save 也能导出，但文件带的是上次已保存的 UV（新导入件是导入默认，实测 3,920 焊后 UV 岛、密集细条），不是当前面板预览；`vt>0` 不等于 UV 已保存，须先 Save 再重导。** **B 拆分件不走 UV**：网页版 Smart UV 面向单网格，多部件模型直接贴图（[docs/730](../../../docs/_archive/2026-12-07-hair_uv_and_springbone.md)）。**选版的主观层须由 AI 转述**：对称件左右分开、非对称件独立成块、花纹连续性优先、主体服饰成整块、**UV 利用率排最后**；数值层（大块 Top-20 覆盖、唯一覆盖率、焊后 UV 岛数）只用来破平手（[g2-smart-uv](references/g2-smart-uv.md) §选版口径）。
9. **部件拆分形态是出口硬条件**：绑定件（`.blend`）与成品（`.glb`）都须过 `python _rigcheck/run.py splitgate <file>`——G1 件数≥8 / G2 最大件顶点≤45% / G3 UV 跨件重叠 / G4 眼件左右齐 / G5 逐件带绑定 / G6 最大件面数≤60%，任一 ERROR 退出码 1（`docs/793`）。合并件（1 Body + 一堆 WGT）读数为 `SPLIT_FAIL`，交付前先拆开；拆件是局部换皮、换材质、重绑的前提。旧 `split` 只报不拦，已降为读数，**判交付看 `splitgate`**。**用途分档（rev4）**：台账 `files.use_tier=fixed_outfit`（固定服装档）时 G1/G2/G3/G4/G6 只记录（判词 `SPLIT_NA_TIER`），G5 与拓扑缺陷仍硬；默认 `full_swap` 判据不变（`docs/2026-12-17-split_gate_use_tier_fixed_outfit.md`）。`fixed_outfit` 档交付 GLB 默认随带 `_PART` 自定义属性（`riglib.export_glb` 从源 `part` 逐点拷贝，`export_attributes=True`；无 `part` 的件字节不变），它是交付件上唯一的精确部件选择键（匿名 ID）；角色映射存 `<glb 同名>.partmap.json`（莲 v24 `map_rev=2`：70/103 件、98.87% 顶点）并挂 `files.part_map`，用 `python3 _rigcheck/part/part_map.py check <glb> <partmap.json>` 校验（绑定 glb_sha256 + declared_ids 全等，未知/缺失/非整数 ID 硬失败）；VRM 派生物从同一带标记 GLB 重建可保留 `_PART`；按角色选件用 `part_map.py select <glb> <partmap.json> --role cloth_skirt`（只出 runs/计数）；要在 Blender 里真选中不拆件，用 `blender -b --factory-startup -P _rigcheck/part/part_select_apply.py -- <源.blend> <partmap.json> --role cloth_skirt --out 输出.blend` 把 `part` 选择落成 `PSEL_ALL`/`PSEL_<role>` 顶点组（默认另存，不改源件；映射表带 `source_blend_sha256` 时会先硬校验源 blend，漂移报 `BLEND_SHA_MISMATCH`）；台账声明 `files.part_map` 后 deliver 固化前会硬校验映射（不一致 rc=2 不落盘），`run.py status` 会以 `PART_MAP_STALE` / `PART_MAP_MISSING` 黄旗提示映射陈旧或指针悬空（判据版本 `PART_MAP_REV` 漂移走 `RULE_REV_OLD`）；无 `_PART` 旧件不能按部件选。

## 先懂为什么，再查怎么做（教程层）

新 AI 或新人第一次进来，先按顺序读学习路径，读完再进 G0–G4 操作层（g0–g4 卡）：

```
T0 入门    018 → 017 → 009 → 003 → 900   （全仓唯一自产教程 + 词汇 + 拓扑 + 流程 + 速览）
T1 参考图   [tutorial-facing-axis](references/tutorial-facing-axis.md) → [tutorial-refimg](references/tutorial-refimg.md)
            （朝向每件必判 / 为什么 T-pose / 三视图一次出 / 袖留缝）
T2 体检选版 g1-white-model-check → g1-format-selection → g1-variant-selection + 712 + 714 + 717
T3 绑骨形变 教程层保留在这里，操作层已迁移：[tutorial-rig-mesh-frame](references/tutorial-rig-mesh-frame.md) → [tutorial-binding-routes](references/tutorial-binding-routes.md)
            → [tutorial-deform-attribution](references/tutorial-deform-attribution.md)；操作卡见 rig-binding，不读 u2-bind-pointer 原文
            （闸门全过不等于能动 / 只取动画曲线 / 折算只是近似；外部路线见 [tripo-rig-animation](references/tripo-rig-animation.md)）
T4 贴图     整模：g2-smart-uv（展 UV→导出→本地过闸）→ g2-texture-first（贴图/PBR）
            拆分：g2-cloud-split（单文件多部件→直接贴图；逐件独立单网格→按件走G2 网页 UV）→ g2-texture-first
            → [tutorial-texture-routes](references/tutorial-texture-routes.md) → g2-texture-patch
T5 出库验收 g4-delivery + 001 + 110
```

判据一句话：**「这句话换个角色还成立吗？」** 成立就是教程知识（可学），不成立就是某次试验的证据（只引出处）。docs 全集的四层分级、哪些已抽、哪些待抽、哪些只配当证据，见 [tutorial-map](references/tutorial-map.md)。**教程层讲为什么，操作卡（g0–g4）讲怎么做，两层各写各的正文**；判据变了先改教程层。

## 选出阶段后怎么做

1. 打开该阶段的 reference，按它的「入口 / 一条命令 / 出口 / 停止条件」执行。**凡是要做判读、选版、取舍的步骤（选哪版、选哪套 UV、开不开绑），先读该卡里 `why 层 → tutorial-*` 的锚点行再动手**——操作卡只给命令，判据原理在 tutorial 层；跳过锚点直接凭目视或经验判，就等于丢掉「数值只认工具」这条规矩（实测两次：UV 布局目测代替 `uv_peek` 读数、壳独立性不判先开绑）。
2. 命令一律从仓库根运行（`d:\GameDev\assets-3d-model`）；路径含中文或全角括号时用 `Path` 绝对路径，`cd` 全角括号目录会失败。
3. 结论写进 `docs/*.md` 或资产 `说明.md`，读数写 `_rigcheck/reports/*.json`——两类分开放。面向用户的交付物按 [report-layout](references/report-layout.md) 两层排版：顶层是结论、实用数据（带口径后缀的速查表）、示意图（每图一句图注与路径）和待拍板；底层是完整数据、原理图或判据、复现命令。目视项先出图再下结论，缺图记 `UNVERIFIED`。文风按 [voice](references/voice.md)：先说结论、短句、术语第一次出现给半句白话。
4. 收工前对照该阶段 reference 的「出口」清单；缺哪一项就写哪一项，补不上照实写。

## 横切主题（不属于单一阶段）

- **多服饰与多生成源**：同角色第二套服装进门 → 交付卡 [g4-delivery](references/g4-delivery.md) 的「多服饰」节；服装层内的生成源归属见 [g1-generation](references/g1-generation.md)（docs/713/715/716）。
- **文档丁达尔效应**：任何结论只写一处；发现两处冲突时，以 `docs/README.md` 索引指向的那份为准。
- **汇报排版**：[report-layout](references/report-layout.md) — 所有面向用户的交付物统一「顶层：结论 + 实用数据 + 示意图 + 待拍板；底层：完整数据 + 原理图 + 复现索引」。
- **话术与文风**：[voice](references/voice.md) — 把专业话说成人话：结论先行、一句一事、术语给白话解释、数字说清统计方式。各卡面向用户的示例句都按这份卡写。
- **证据可复核**：读数必须能由一条命令复现；不可复核的观感结论标注「目视」并写清视角。

## 其余卡（决策表与学习路径没覆盖的）

- [g1-inspection](references/g1-inspection.md) — G1 出口体检路由：白模体检、格式、选版三张卡怎么分（工具名 g1 系列）
- [web-uv-texture](references/web-uv-texture.md) — UV 与贴图两条路线 + 三道硬闸（G2 贴图层；G2 网页 UV/G2 拆分→补全 之上的一层）
- [g2-uv-area-budget](references/g2-uv-area-budget.md) — UV 面积预算表：选版时给用户看「哪个部位会更清楚」
- [viewcompare](references/viewcompare.md) — 对照图渲染（命令与参数的唯一维护处）
- [visual-regression-probe](references/visual-regression-probe.md) — 改前改后同帧对比（候选，未固化，不设闸门）
- [tutorial-map](references/tutorial-map.md) — docs 全集四层分级、已抽与待抽、只配当证据的
