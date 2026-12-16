---
name: 3d-asset-pipeline
description: 本项目 3D 资产生成侧唯一入口，按阶段路由：S0 接手与现状 → S1 参考图（立绘、三视图、T-pose）→ S2 生成（WorkBuddy、Tripo P2）→ S3 白模体检、格式选型、选版 → S4a 整模 UV 与 S4b 拆分补全二选一 → S5 贴图与 PBR 修补（糊、串色、头部单件）→ S6 入库交付与 asset.json。横切另有导出命名与文档索引。用户没指明阶段时先用它定位；绑骨起走 rig-binding。
agent_created: true
---

> **入口仲裁**：「骨 / 权重 / 蒙皮 / 动作 / 绑定验收」→ 只读 `rig-binding`；「生成 / 参考图 / UV / 贴图 / 格式 / 入库」→ 只读 `3d-asset-pipeline`；同一轮两头都要（新资产从生成到绑完）→ 用生成侧定位阶段，进绑骨（U2）后切 `rig-binding`，不回读生成侧。
>
> **接缝处归属**（两边都会伸手的事项）：几何缺失/破面、拆件形态、UV 与材质分区 → 本侧受理；骨位/权重/弹簧、长壳连续性（发/裙的缝）→ 绑定侧受理；判据阈值与渲染口径 → 判据层受理。细则见 [cross-side-ownership](../rig-binding/references/cross-side-ownership.md)。推回对面须带三样：可复现命令、机读证据、一句「为什么只能在这一侧修」。

# 3D 资产产线入口

> 分工范式（灵感来自「拆弹专家」类游戏 *Keep Talking and Nobody Explodes*）：**人描述现象，模型按手册计算，给出下一步指示**——用户在网页版/目视现场看到什么就报什么，AI 只持本手册与本地读数推理；AI 不看实时现场，但可以看落盘对照图 / 截图做**观察线索**，不把观察当判据。各阶段卡的「AI × 用户分工」表都是这条的展开。
> **2026-12-08 起补一条**：网页操作模型也能自己跑（电脑使用），同一张卡按「人怎么点 / 模型怎么代做 / 共用判据」双列写，判据只认页面可读文本、按钮状态与数值读数，截图仍只作线索；花钱步（扣积分/扣额度）一律停在确认前等人点头。写法与已验证动作库见 [web-ui-dual-use](references/web-ui-dual-use.md)。

**三层事实源**：本 skill（操作，唯一）/ `docs/`（证据）/ `AGENTS.md`（≤70 行红线）。阶段、命令、判据阈值、闸门只写在这里；`docs/` 只放 why、A-B 对照、ADR、逐资产验收；同一条只留一处。

> **冲突时怎么判（2026-12-06 修正）**：**操作步骤/阈值**以本 skill 为准；**「网页版支不支持某操作」这类事实断言以 `docs/` 里的实测 + 截图为准**。
> 实测变了就按实测改卡，让卡和实测同源。每条关于「支持 / 不支持」的结论都写成一句话，带**形态**（几个文件、每文件几个网格）与**证据锚点**（docs 编号或截图路径）；形态说不清时先问一句，再给路线。
> 机械校验：`python _rigcheck/claim_scope.py .agents/skills/3d-asset-pipeline`（有未标注适用条件的断言 → 退出码 1）。
本 skill 住 `.agents/skills/`（列目录看不到，直接 Read；`git ls-files .agents` 可列全部条目），职责两件：判定当前阶段、给一条命令 + 一份 reference 指针。按指针按需读，一次一份。

## 开工三行（每次都先写）

- **本轮阶段**：S0–S6 中的一个（S4a 展 UV 与 S4b 拆件二选一，S5a/S5b 是贴图，下方决策表）；一次只推进一个阶段。
- **停止条件**：出现什么读数/产物就可以收口。
- **读取预算**：本轮最多读几份 reference / 几次定向检索；超限拆下一轮。
- **断言先看形态**：先写清手里的件是「单文件多 part」还是「N 个独立单网格件」，再给路线；形态说不清就先问一句。


**口径归属（D5）**：目标（做到什么算完）、边界（哪些不碰）、先做哪个，这三样只能由用户定；出现这三种未知时先去 `scope-grill` 过一次反问（一次问全、给选项），回本卡再开工。读数、现状、历史判例属可查项，自己跑。
六仓纪律常驻：主仓只收 `*.md` 方法文档；`_rigcheck/` 脚本、`reports/` 读数、资源区生成源、
成品区台账与 Release 成品、绑定石山各自独立仓。改脚本要在 `_rigcheck/` 单独 commit。
详见 [硬规矩](references/hard-rules.md)。

**认源（2026-12-06 起硬规矩）**：找生成原件先读 `asset.json.files.gen_obj`；目录首件只作线索。
`贴图生成*` 是最终生成源，`智能网格` 只是白模归档，`绑定工作区` 只作交付/对照；`gen_obj` 还指智能网格
而贴图生成有同版件时先改指针（`GEN_PTR_STALE`），再开绑/重导。完整顺序见
[硬规矩](references/hard-rules.md) §认源顺序。

**写/提交任何模型字节前先读仓库根 `REPO_MAP.md`**：六仓落点表一字不差按它选；工程源只认
成品区的 `.blend`，glb 是从 blend 重建的派生产物不入库，模型放主仓必被 `.gitignore` 吃掉。
云端 AI 生成完模型提交进不去，九成是落错仓——提交前跑 `git check-ignore -v <路径>` 自检。

## 阶段决策表（新 AI 先对号入座）

| 用户想做的事 | 阶段 | 先读 |
|---|---|---|
| 接手资产、看现状、建新角色目录、查这活干过没 | S0 接手 | [s0-intake](references/s0-intake.md) |
| 导入立绘、做/裁参考图、T-pose、三视图、侧视正误、袖分离；**网页图片模式一键出四视图**（立绘→生图→多视图） | S1 参考图 | [s1-reference](references/s1-reference.md) |
| 生成 3D（WorkBuddy 接口 / 指导用户去 Tripo P2）、四变体、zip 入库；**四视图已过三闸后的模型页提交**（高精度⇄智能网格、报价、子图标） | S2 生成 | [s2-generation](references/s2-generation.md) |
| 网页操作要人机双写、模型代点页面（上传/点按钮/读额度/截图存证） | 横切（写法） | [web-ui-dual-use](references/web-ui-dual-use.md) |
| 检查白模几何、拓扑读数、要不要回生成端 | S3a 白模体检 | [s3-white-model-check](references/s3-white-model-check.md) |
| 可疑件要**定位/出图/定责**：分级判据、单一遮罩、边级诊断图、修复与纹理解耦 | **S3a-诊断** | [s3a-diagnosis-render](references/s3a-diagnosis-render.md) |
| FBX/OBJ/GLB 格式选型、入库用哪种 | S3b 格式 | [s3-format-selection](references/s3-format-selection.md) |
| 多版里推荐哪版、结论怎么表述 | S3c 选版 | [s3-variant-selection](references/s3-variant-selection.md) |
| 基准版有跨件穿模、进 UV 前要不要先做 clearance、怎么切批（**对数≠工作量，壳才是**） | **S3d 跨件 clearance** | [s3d-clearance](references/s3d-clearance.md) |
| 白模基准版在手、**单网格**要展 UV（先落盘跑 `uv_peek`） | **S4a 网页 UV** | [s4a-smart-uv](references/s4a-smart-uv.md) |
| 整模 UV 已过闸，或**单文件多 part 的拆件**（这类才跳过 UV；N 个独立单网格件按 S4a 逐件走），要出首版贴图 / PBR | **S5a 网页贴图** | [s5a-texture-first](references/s5a-texture-first.md) |
| 网页导出件改名归档、四处引用同步（UV 件/贴图件共用） | 横切（阶段之外） | [export-naming](references/export-naming.md) |
| 白模要拆成独立部件 / 补封闭切口（打印、可换装分件；**拆完按件导出成独立单网格件时，每件仍可走 S4a**，只有单文件多 part 才不展 UV） | **S4b 拆分→补全** | [s4b-cloud-split](references/s4b-cloud-split.md) |
| **脸/眼贴图糊或串色，想让头部单独成件单独出图**（**重出整件是抽卡、不可靠**，只有提权重才可复现） | **S4b-补 头部独立件** | [head-part-texture](references/head-part-texture.md) |
| 分件头件落回身体、核对头大小与**头发重合**（只比轮廓无区分度，要看发色掩膜） | U1 绑前对位 | [head-hair-fit](references/head-hair-fit.md) |
| **分件头身分别生成**（U1c）、头件要落回身体：锚点→海选→反推缩放/位移→复测逐行（**别手调 SCALE/HSCALE**） | **U1c 分件对位** | [head-align-search](references/head-align-search.md) |
| **两件要接成一体**（焊颈、接袖、接裙）：找开口环→配对→桥接→新增非流形/环残留开口复测（**必须显式给锚点环，自动配对在原始网格上不稳**） | **U1d 分件装配** | [u1d-part-join](references/u1d-part-join.md) |
| **手上没有 OBJ / 只有截图 / 要在手机上做第一次粗对位**：四张同机位 plate + 立绘垫底 → 拖出 `s/DX/DY/DZ` → 导坐标卡（给 GUI 或人用） | **U1c 图版工牌** | [align-workbench](references/align-workbench.md) |
| 绑骨、绑权、形变闸门、Rigify/ARP（**绑完先过 `splitgate`**） | U2 绑骨 | **绑定侧入口 [rig-binding](../rig-binding/SKILL.md)**（`references/u2-bind-pointer.md` 已改为指针） |
| 用 Tripo 网页版预览绑骨 / 取动画曲线（与项目交付格式有冲突） | **外线 Tripo 绑骨与动画** | [rig-binding/route-tripo](../rig-binding/references/route-tripo.md) |
| 贴图、UV 岛、手办图投影、减面 | S5b 贴图修补 | [s5b-texture-patch](references/s5b-texture-patch.md) |
| 交付出库、验收、asset.json 指针、多服饰归属、控制台 | S6 交付 | [s6-delivery](references/s6-delivery.md) |
| 写阶段汇报/体检结论/选版结论：**实用数据与示意图在上、完整数据与原理图在下** | 横切（写法） | [report-layout](references/report-layout.md) |
| 不知某词含义 / 工具用哪个 / 文档去哪找 | 横切 | [doc-map](references/doc-map.md) |

> **编号口径**：数字＝顺序、字母＝并列（并列的判据是「**闸门/判据不同**」，不是「输入不同」——同一产物、共用一套判据的两条制造线写在同一卡的并列小节，别另开字母卡；该节撑到 ~40 行或判据互斥时才升卡），不出小数号——`S3.5 → S4a`（整模 UV）/ `S4b`（拆件）/ `S5a`（首版贴图），修补卡 → `S5b`；U 车道 `S2 拆件 → U1`、绑骨与权重 → `U2`、动作 → `U3/U4`；横切卡不带号（`export-naming`）。旧号映射与观感表改名（`S3.5检查.json → S5贴图观感.json`，读侧兼容旧名）见 `docs/_archive/003-PIPELINE.md`，历史文档保留原编号当档案。
> **静态件**：百万面展示件/雕像/道具不进绑定流——`run.py deliver --bind-intent static` 跳过绑定/形变/动作三步，asset.json 写 `bind:"na"`（结构闸门照判）。`na` ≠ 绑定通过，只是「从未绑过」的机读声明。
> **交付现状图**：`run.py deliver --shots auto` 在固化前渲一份四视图 contact 到 `<件目录>/体检图/交付现状/`，manifest 冻结 `checks.shots`（目录 + contact/source 双 sha256 + epoch）；新件默认开、老件默认关（30–50s 量级），失败只落 error.log 不拦交付，正面轴判反的件要显式 `--shots-front-axis`；体检用 `deliver_shots_audit.py --root rigcheck-dist`。图管「谁在前/哪一层」，毫米读数仍归 metrics。

## 全阶段共用的九条硬闸（违反即停）

1. **底模先干净再往下**：生成件有问题 → 告知用户局部重绘，修好再进绑定（S0 死路表）。
2. **已绑权重的资产保持拓扑冻结**：先查权重；有权重就只改骨与权重，未绑才按 0.1mm 口径焊。
3. **预算门禁**：面数与骨数按 `rigcheck_util.BUDGET_TIERS` 四档（pc / mobile / vrchat-pc / quest，含手指链；数值只在该常量里改），过门禁才开绑。
4. **FBX 不是 OBJ**：FBX 是权威几何源，入库前必须经 `fbx_to_obj.py` 转焊后 OBJ；
   `part_peek` 遇 `.fbx` 会显式报错，按提示先转 OBJ（docs/714）。
5. **选版说「基准版」不说「最优」**：推荐 = 判据读数 + 可复核命令 + 留局部重绘出口（docs/717）。
6. **白模只放行到分支**：S3 出基准版后在 **A 整模 UV→贴图** 与 **B 拆分→直接贴图** 之间二选一，
   分支定完再进 U2 绑骨；UV 与拆分互斥，贴图是两条分支的共同下游。
7. **白模 → 网页必须有本地读数**：送网页的版本本地落盘 + 同件 `run.py s3gate` 过闸 + 原始件归档；
   有读数才开 UV/贴图，网页历史里「看着像」不作数（[s3-white-model-check](references/s3-white-model-check.md) §出口硬闸）。
8. **A 整模 UV → 贴图必须有 UV 件读数**：UV Save 后先导出 UV-only 件跑 `uv_peek` / `glb_uv_peek`；
   有读数才点 Texture，不过闸回 Retry（[s4a-smart-uv](references/s4a-smart-uv.md) §口径句）。
   **未 Save 也能导出，但文件带的是上次已保存的 UV（新导入件=导入默认；实测 3,920 焊后岛、密集细条），不是当前面板预览；`vt>0` 不等于 UV 已保存，必须先 Save 再重导。**
   **B 拆分件不走 UV**：网页版 Smart UV 面向单网格，多部件模型直接贴图（[docs/730](../../../docs/730-split_skip_uv_2026-12-02.md)）。
   **选版主观层 AI 必转述**：对称件左右分开 / 非对称件独立成岛 / 花纹连续性优先 / 主体服饰成整块 / **利用率排最后**；
   数值层（大岛 Top-20 覆盖、唯一覆盖率、焊后岛数）只用来破平手（[s4a-smart-uv](references/s4a-smart-uv.md) §选版口径）。

9. **部件拆分形态是出口硬条件**：绑定件（`.blend`）与成品（`.glb`）都必须过
   `python _rigcheck/run.py splitgate <file>`——G1 件数≥8 / G2 最大件顶点≤45% / G3 材质≥3 /
   G4 眼件左右齐 / G5 逐件带绑定 / G6 最大件面数≤60%，任一 ERROR 退 1（`docs/1018`）。
   合并件（1 Body + 一堆 WGT）读数 `SPLIT_FAIL`，交付前先拆开——拆件是局部换皮/换材质/重绑的前提。
   旧 `split` 只报不拦，已降为读数，**判交付看 `splitgate`**。

## 先懂 why，再查 how（教程层）

新 AI / 新人第一次进来，**先按序读学习路径**，读完再进 s0–s6 操作层：

```
T0 入门    018 → 017 → 009 → 003 → 900   （全仓唯一自产教程 + 词汇 + 拓扑 + 流程 + 速览）
T1 参考图   [tutorial-facing-axis](references/tutorial-facing-axis.md) → [tutorial-refimg](references/tutorial-refimg.md)
            （朝向每件必判 / 为什么 T-pose / 三视图一次出 / 袖留缝）
T2 体检选版 s3-white-model-check → s3-format-selection → s3-variant-selection + 712 + 714 + 717
T3 绑骨形变 （教程层留此，操作层已迁）tutorial-rig-mesh-frame → tutorial-binding-routes
            → tutorial-deform-attribution；操作卡见 rig-binding，不读 u2-bind-pointer 原文
            （闸门全过≠能动 / 只取动画曲线 / 折算只是近似；外部路线见 tripo-rig-animation）
T4 贴图     整模：s4a-smart-uv（展 UV→导出→本地过闸）→ s5a-texture-first（贴图/PBR）
            拆分：s4b-cloud-split（单文件多部件→直接贴图；逐件独立单网格→按件走 S4a）→ s5a-texture-first
            → tutorial-texture-routes → s5b-texture-patch
T5 出库验收 s6-delivery + 001 + 110
```

判据一句话：**「这句话换个角色还成立吗？」** 成立 = 教程知识（可学），不成立 = 某次试验的证据（只引出处）。
docs 全集的四层分级、哪些已抽/待抽、哪些只配当证据——见 [tutorial-map](references/tutorial-map.md)。
**教程层讲 why，s0–s6 讲 how，两层各写各的正文**；判据变了先改教程层。

## 选出阶段后怎么做

1. 打开该阶段 reference，按其「入口 / 一条命令 / 出口 / 停止条件」执行。
   **凡是要做「判读/选版/取舍」的步（选哪版、选哪套 UV、开不开绑），先读该 s 卡里
   `why 层 → [tutorial-*](tutorial-*.md)` 的锚点行再动手**——操作卡只给命令，判据原理在
   tutorial 层；跳锚点直接凭目视/经验判，就是把「数值只认工具」的规矩丢了（实测两次：
   UV 布局目测代替 `uv_peek` 读数、壳独立性不判先开绑）。
2. 命令一律从仓库根运行（`d:\GameDev\assets-3d-model`）；路径含中文/全角括号时用 `Path` 绝对路径，
   `cd` 全角括号目录会失败。
3. 结论写进 `docs/*.md` 或资产 `说明.md`，读数写 `_rigcheck/reports/*.json`——两类分开放。
   面向用户的交付物按 [report-layout](references/report-layout.md) 两层排版：顶层 = 结论 + 实用数据（带口径后缀的速查表）+ 示意图（每图一句图注与路径）+ 待拍板；底层 = 完整数据 + 原理图/判据 + 复现命令。目视项先出图再下结论，缺图记 `UNVERIFIED`。
4. 收口前对照该阶段 reference 的「出口」清单；缺一项就说缺哪一项，补不上照实写。

## 横切主题（不属于单一阶段）

- **多服饰 / 多生成源**：同角色第二套服装进门 → S6 + [s6-delivery](references/s6-delivery.md) 的「多服饰」节；
  服装层内生成源归属见 [s2-generation](references/s2-generation.md)（docs/713/715/716）。
- **文档丁达尔效应**：任何结论只写一处；发现两处冲突以 `docs/README.md` 索引指向的那份为准。
- **汇报排版**：[report-layout](references/report-layout.md) — 所有面向用户的交付物统一「顶层：结论 + 实用数据 + 示意图 + 待拍板；底层：完整数据 + 原理图 + 复现索引」。
- **证据可复核**：读数必须能由一条命令复现；不可复核的观感结论标注「目视」并写清视角。

## 其余卡（决策表与学习路径没覆盖的）

- [s3-inspection](references/s3-inspection.md) — S3 路由：白模体检 / 格式 / 选版三张卡怎么分
- [web-uv-texture](references/web-uv-texture.md) — UV/贴图两条路线 + 三道硬闸（S4a/S4b 之上的一层）
- [s4a-uv-area-budget](references/s4a-uv-area-budget.md) — UV 面积预算表：选版时给用户看「哪个部位会更清楚」
- [viewcompare](references/viewcompare.md) — 对照图渲染（命令与参数的唯一维护处）
- [visual-regression-probe](references/visual-regression-probe.md) — 改前改后同帧对比（候选，未固化、不设闸门）
- [tutorial-map](references/tutorial-map.md) — docs 全集四层分级、已抽/待抽、只配当证据的
