---
name: 3d-asset-pipeline
description: 本项目 3D 角色资产的**生成侧**入口（不含绑定）。当用户要做立绘导入、参考图处理（T-pose/三视图/裁图）、生成 3D 或去 Tripo P2 生成、生成件入库登记与选版、白模拓扑体检（FBX/OBJ/非流形/绕向/碎件）、拆分与补全、UV、贴图/PBR、格式选型、交付出库与 asset.json 指针、多服饰归属、查看器与文档索引时加载；给出 S0–S6（含 S4a/S4b 分叉、S5a/S5b 贴图）的阶段导航与可复制命令。**绑定相关（U1/U2 起）一律走 rig-binding**——绑骨卡已迁走只剩指针，这里没有绑定口径。用户只说「接手某资产」「检查模型有没有问题」「选哪一版」而未指明阶段时，也用它先定位阶段。
agent_created: true
---

> **入口仲裁**：「骨 / 权重 / 蒙皮 / 动作 / 绑定验收」→ 只读 `rig-binding`；「生成 / 参考图 / UV / 贴图 / 格式 / 入库」→ 只读 `3d-asset-pipeline`；同一轮两头都要（新资产从生成到绑完）→ 用生成侧定位阶段，进绑骨（U2）后切 `rig-binding`，不回读生成侧。

# 3D 资产产线入口

> 分工范式（灵感来自「拆弹专家」类游戏 *Keep Talking and Nobody Explodes*）：**人描述现象，模型按手册计算，给出下一步指示**——用户在网页版/目视现场看到什么就报什么，AI 只持本手册与本地读数推理；AI 不看实时现场，但可以看落盘对照图 / 截图做**观察线索**，不把观察当判据。各阶段卡的「AI × 用户分工」表都是这条的展开。

**三层事实源**：skill（操作，唯一）/ `docs/`（证据）/ `AGENTS.md`（≤70 行红线）。本 skill 是 `assets-3d-model` 仓库的**操作事实源（唯一）**：阶段、命令、判据阈值、闸门都只写在这里；
`docs/` 降级为证据库（why / A-B 对照 / ADR / 逐资产验收），`AGENTS.md` 只留 10 条红线与路由（≤70 行）。
三者冲突时**以本 skill 为准**——发现不一致就改本 skill 或删掉另外两处，不许两处各写一份。

本 skill 是 `assets-3d-model` 仓库的**单一入口**，住在隐藏目录 `.agents/skills/`（列目录默认看不到，
直接 Read 即可；`git ls-files .agents` 可见 36 个文件全部入库）。职责只有两件：
① 判定当前任务处于哪个阶段；② 给出该阶段的一条命令 + 一份 reference 指针。
**不要在本文件堆证据**——`docs/` 全量按主题住在 references 指向的索引里，按需读，禁止整树遍历。

## 开工三行（每次都先写）

- **本轮阶段**：S0–S6 中的一个（S4a 展 UV 与 S4b 拆件二选一，S5a/S5b 是贴图，下方决策表）；一次只推进一个阶段。
- **停止条件**：出现什么读数/产物就可以收口。
- **读取预算**：本轮最多读几份 reference / 几次定向检索；超限拆下一轮。

六仓纪律常驻：主仓只收 `*.md` 方法文档；`_rigcheck/` 脚本、`reports/` 读数、资源区生成源、
成品区台账与 Release 成品、绑定石山各自独立仓。改脚本要在 `_rigcheck/` 单独 commit。
详见 [硬规矩](references/hard-rules.md)。

**写/提交任何模型字节前先读仓库根 `REPO_MAP.md`**：六仓落点表一字不差按它选；工程源只认
成品区的 `.blend`，glb 是从 blend 重建的派生产物不入库，模型放主仓必被 `.gitignore` 吃掉。
云端 AI 生成完模型提交进不去，九成是落错仓——提交前跑 `git check-ignore -v <路径>` 自检。

## 阶段决策表（新 AI 先对号入座）

| 用户想做的事 | 阶段 | 先读 |
|---|---|---|
| 接手资产、看现状、建新角色目录、查这活干过没 | S0 接手 | [s0-intake](references/s0-intake.md) |
| 导入立绘、做/裁参考图、T-pose、三视图、侧视正误、袖分离 | S1 参考图 | [s1-reference](references/s1-reference.md) |
| 生成 3D（WorkBuddy 接口 / 指导用户去 Tripo P2）、四变体、zip 入库 | S2 生成 | [s2-generation](references/s2-generation.md) |
| 检查白模几何、拓扑读数、要不要回生成端 | S3a 白模体检 | [s3-white-model-check](references/s3-white-model-check.md) |
| FBX/OBJ/GLB 格式选型、入库用哪种 | S3b 格式 | [s3-format-selection](references/s3-format-selection.md) |
| 多版里推荐哪版、结论怎么表述 | S3c 选版 | [s3-variant-selection](references/s3-variant-selection.md) |
| 白模基准版在手、**单网格**要展 UV（先落盘跑 `uv_peek`） | **S4a 网页 UV** | [s4a-smart-uv](references/s4a-smart-uv.md) |
| 整模 UV 已过闸，或**拆分件已完成（跳过 UV）**，要出首版贴图 / PBR | **S5a 网页贴图** | [s5a-texture-first](references/s5a-texture-first.md) |
| 网页导出件改名归档、四处引用同步（UV 件/贴图件共用） | 横切（阶段之外） | [export-naming](references/export-naming.md) |
| 白模要拆成独立部件 / 补封闭切口（打印、可换装分件；拆分件直接贴图） | **S4b 拆分→补全** | [s4b-cloud-split](references/s4b-cloud-split.md) |
| **脸/眼贴图糊或串色，想让头部单独成件单独出图**（**重出整件是抽卡、不可靠**，只有提权重才可复现） | **S4b-补 头部独立件** | [head-part-texture](references/head-part-texture.md) |
| 绑骨、绑权、形变闸门、Rigify/ARP（**绑完先过 `splitgate`**） | U2 绑骨 | **绑定侧入口 [rig-binding](../rig-binding/SKILL.md)**（`references/u2-bind-pointer.md` 已改为指针） |
| 用 Tripo 网页版预览绑骨 / 取动画曲线（与项目交付格式有冲突） | **外线 Tripo 绑骨与动画** | [rig-binding/route-tripo](../rig-binding/references/route-tripo.md) |
| 贴图、UV 岛、手办图投影、减面 | S5b 贴图修补 | [s5b-texture-patch](references/s5b-texture-patch.md) |
| 交付出库、验收、asset.json 指针、多服饰归属、控制台 | S6 交付 | [s6-delivery](references/s6-delivery.md) |
| 不知某词含义 / 工具用哪个 / 文档去哪找 | 横切 | [doc-map](references/doc-map.md) |

> **编号迁移（2026-12-06）**：`S3.5a → S4a`（智能 UV）、`S3.5b → S5a`（首版贴图）、`S3.6 → S4b`（云端拆件）、修补卡 → `S5b`。
> 旧号 `S3.5` 已拆为 `S4a`（整模 UV）/ `S4b`（云端拆件）/ `S5a`（首版贴图），历史文档里的 `S3.5` 按 `docs/003` 的映射读。规矩：数字＝顺序，字母＝并列，不再出现小数号。
> **U 车道（2026-12-06 已迁）**：`S2 拆件 → U1`、`S3 绑骨 / S4 权重 → U2`、`S5 动作 → U3/U4`、`S6 验收不变`、`S4.5 → 外线 Tripo`。
> **横切卡不带号**：导出归档命名原 `S3.5c`，既不属 UV 也不属贴图，改 `export-naming.md` 放进横切。
> **观感表已改名**：`S3.5检查.json` → `S5贴图观感.json`（2026-12-06，读侧兼容旧名）；docs 里的历史文档不改，保留原编号当档案。
> **静态件**：百万面展示件/雕像/道具不进绑定流——`run.py deliver --bind-intent static` 跳过绑定/形变/动作三步，asset.json 写 `bind:"na"`（结构闸门照判）。`na` ≠ 绑定通过，只是「从未绑过」的机读声明。

## 全阶段共用的八条硬闸（违反即停）

1. **禁止带坏底模往下走**：生成件有问题 → 告知用户局部重绘，不带着缺陷绑骨（S0 死路表）。
2. **已绑权重的资产禁止焊**：先查权重，有权重不许动拓扑；焊前先确认 0.1mm 口径。
3. **预算门禁**：PC ≤8 万面；骨数按 `rigcheck_util.BUDGET_TIERS`（PC 150 / 移动 90 / VRChat-PC·Quest 75，含手指链），不过门禁不许开绑。
4. **FBX 不是 OBJ**：FBX 是权威几何源，入库前必须经 `fbx_to_obj.py` 转焊后 OBJ；
   `part_peek` 遇 `.fbx` 会显式报错，别绕过（docs/714）。
5. **选版说「基准版」不说「最优」**：推荐 = 判据读数 + 可复核命令 + 留局部重绘出口（docs/717）。
6. **白模只放行到分支**：S3 出基准版后在 **A 整模 UV→贴图** 与 **B 拆分→直接贴图** 之间二选一，
   禁止直接进 U2 绑骨；UV 与拆分互斥，贴图是两条分支的共同下游。
7. **白模 → 网页必须有本地读数**：送网页的版本本地落盘 + 同件 `run.py s3gate` 过闸 + 原始件归档；
   没读数不许开 UV/贴图，网页历史里「看着像」不算（[s3-white-model-check](references/s3-white-model-check.md) §出口硬闸）。
8. **A 整模 UV → 贴图必须有 UV 件读数**：UV Save 后先导出 UV-only 件跑 `uv_peek` / `glb_uv_peek`；
   没读数不许点 Texture，不过闸回 Retry（[s4a-smart-uv](references/s4a-smart-uv.md) §禁止句）。
   **未 Save 也能导出，但文件带的是上次已保存的 UV（新导入件=导入默认；实测 3,920 焊后岛、密集细条），不是当前面板预览；`vt>0` 不等于 UV 已保存，必须先 Save 再重导。**
   **B 拆分件不走 UV**：网页版 Smart UV 面向单网格，多部件模型直接贴图（[docs/730](../../../docs/730-split_skip_uv_2026-12-02.md)）。
   **选版主观层 AI 必转述**：对称件左右分开 / 非对称件独立成岛 / 花纹连续性优先 / 主体服饰成整块 / **利用率排最后**；
   数值层（大岛 Top-20 覆盖、唯一覆盖率、焊后岛数）只用来破平手（[s4a-smart-uv](references/s4a-smart-uv.md) §选版口径）。

9. **部件拆分形态是出口硬条件**：绑定件（`.blend`）与成品（`.glb`）都必须过
   `python _rigcheck/run.py splitgate <file>`——G1 件数≥8 / G2 最大件顶点≤45% / G3 材质≥3 /
   G4 眼件左右齐 / G5 逐件带绑定 / G6 最大件面数≤60%，任一 ERROR 退 1（`docs/1018`）。
   合并件（1 Body + 一堆 WGT）读数 `SPLIT_FAIL`，不许进去交付——拆件是局部换皮/换材质/重绑的前提。
   旧 `split` 只报不拦，已降为读数，**判交付看 `splitgate`**。

## 先懂 why，再查 how（教程层）

新 AI / 新人第一次进来，**先按序读学习路径**，别直接扎进 s0–s6 操作层：

```
T0 入门    018 → 017 → 009 → 003 → 900   （全仓唯一自产教程 + 词汇 + 拓扑 + 流程 + 速览）
T1 参考图   tutorial-facing-axis → tutorial-refimg
            （朝向每件必判 / 为什么 T-pose / 三视图一次出 / 袖留缝）
T2 体检选版 s3-white-model-check → s3-format-selection → s3-variant-selection + 712 + 714 + 717
T3 绑骨形变 （教程层留此，操作层已迁）tutorial-rig-mesh-frame → tutorial-binding-routes
            → tutorial-deform-attribution；操作卡见 rig-binding，不读 u2-bind-pointer 原文
            （闸门全过≠能动 / 只取动画曲线 / 折算只是近似；外部路线见 tripo-rig-animation）
T4 贴图     整模：s4a-smart-uv（展 UV→导出→本地过闸）→ s5a-texture-first（贴图/PBR）
            拆分：s4b-cloud-split（拆分补全）→ s5a-texture-first（直接贴图，不展 UV）
            → tutorial-texture-routes → s5b-texture-patch
T5 出库验收 s6-delivery + 001 + 110
```

判据一句话：**「这句话换个角色还成立吗？」** 成立 = 教程知识（可学），不成立 = 某次试验的证据（只引出处）。
docs 全集的四层分级、哪些已抽/待抽、哪些只配当证据——见 [tutorial-map](references/tutorial-map.md)。
**教程层讲 why，s0–s6 讲 how，不要互相复制正文**；判据变了先改教程层。

## 选出阶段后怎么做

1. 打开该阶段 reference，按其「入口 / 一条命令 / 出口 / 停止条件」执行。
   **凡是要做「判读/选版/取舍」的步（选哪版、选哪套 UV、开不开绑），先读该 s 卡里
   `why 层 → [tutorial-*](tutorial-*.md)` 的锚点行再动手**——操作卡只给命令，判据原理在
   tutorial 层；跳锚点直接凭目视/经验判，就是把「数值只认工具」的规矩丢了（实测两次：
   UV 布局目测代替 `uv_peek` 读数、壳独立性不判先开绑）。
2. 命令一律从仓库根运行（`d:\GameDev\assets-3d-model`）；路径含中文/全角括号时用 `Path` 绝对路径，
   `cd` 全角括号目录会失败。
3. 结论写进 `docs/*.md` 或资产 `说明.md`，读数写 `_rigcheck/reports/*.json`——不要混放。
4. 收口前对照该阶段 reference 的「出口」清单；缺一项就明确说缺，不要用猜测补齐。

## 横切主题（不属于单一阶段）

- **多服饰 / 多生成源**：同角色第二套服装进门 → S6 + [s6-delivery](references/s6-delivery.md) 的「多服饰」节；
  服装层内生成源归属见 [s2-generation](references/s2-generation.md)（docs/713/715/716）。
- **文档丁达尔效应**：任何结论只写一处；发现两处冲突以 `docs/README.md` 索引指向的那份为准。
- **证据可复核**：读数必须能由一条命令复现；不可复核的观感结论标注「目视」并写清视角。

## References（一层深，按需读，不要预加载）

- [tutorial-map.md](references/tutorial-map.md) — **教程布局**：docs 全集四层分级、学习路径、哪些抽/待抽/只当证据
- [tutorial-facing-axis.md](references/tutorial-facing-axis.md) — **教程·朝向轴**：每件必判 / 90° 来源 / 有骨架与白模两线 / 四路互证
- [tutorial-refimg.md](references/tutorial-refimg.md) — **教程·参考图炼图**：为什么 T-pose / 三视图一次出 / 袖留缝
- [tutorial-rig-mesh-frame.md](references/tutorial-rig-mesh-frame.md) — **教程·相对帧**：闸门全过≠能动 / J1–J4 交叉判据
- [tutorial-binding-routes.md](references/tutorial-binding-routes.md) — **教程·绑骨路线**：只取动画曲线 / 供应商分工 / ARP 前提 / 判据升闸门
- [tutorial-deform-attribution.md](references/tutorial-deform-attribution.md) — **教程·形变归因**：先例普查三层结论 / 真值优先 / θ_crit 指向修法
- [tutorial-texture-routes.md](references/tutorial-texture-routes.md) — **教程·贴图路线**：岛数闸门 / 前提先评估 / UV 三问 / 单轮结论不能平移
- [visual-regression-probe.md](references/visual-regression-probe.md) — **视觉变更检测（候选）**：UV 重排/重烘改前改后同帧对比；只报变化、不判观感，当前未固化、不设闸门
- [hard-rules.md](references/hard-rules.md) — 死路表、闸门、目录约定、六仓分治、命名法规
- [s0-intake.md](references/s0-intake.md) — 接手现状 / 建骨架 / 查重
- [s1-reference.md](references/s1-reference.md) — 立绘导入 / T-pose / 三视图 / 裁图 / 分区核读
- [s2-generation.md](references/s2-generation.md) — 生成接口 / Tripo / 变体登记 / 多服饰目录
- [s3-inspection.md](references/s3-inspection.md) — **S3 路由**：白模体检 / 格式 / 选版三张卡
- [s3-white-model-check.md](references/s3-white-model-check.md) — **S3a 白模体检**：s3gate / 判据 / 三视角对照 / 出口硬闸 / 局部重试决定
- [s3-format-selection.md](references/s3-format-selection.md) — **S3b 格式**：FBX 防呆 / GLB·OBJ·FBX 三条腿
- [s3-variant-selection.md](references/s3-variant-selection.md) — **S3c 选版**：基准版五要素 / 焊后口径横评
- [web-uv-texture.md](references/web-uv-texture.md) — **UV/贴图路由**：整模 UV / 拆分件直接贴图两条路线 + 三道硬闸
- [s4a-smart-uv.md](references/s4a-smart-uv.md) — **S4a 网页 UV（仅整模）**：展 UV→Save→导出 UV-only→本地 `uv_peek` 过闸
- [s4a-uv-area-budget.md](references/s4a-uv-area-budget.md) — **UV 面积预算表 + 连通件渲染图**：选版时给用户看的"哪个部位会更清楚"
- [s5a-texture-first.md](references/s5a-texture-first.md) — **S5a 网页贴图**：整模 UV 后 / 拆分件直接贴图；PBR / 分辨率 / 去光照
- [export-naming.md](references/export-naming.md) — **导出归档命名（横切，不带号）**：规范 stem / 四处引用同步
- [s4b-cloud-split.md](references/s4b-cloud-split.md) — **S4b 网页版技能卡**：智能拆分 → 部件补全 / 与 UV 互斥分支 / 口径待复核
- [head-part-texture.md](references/head-part-texture.md) — **S4b-补 头部独立件**：脸糊的三因（碎壳 / 面积等比 / 脸太小）→ 头件单独出图的像素预算路线 + 目标件筛选
- [u2-bind-pointer.md](references/u2-bind-pointer.md) — **已迁**：预算 / rigfit / 绑骨路线 / 形变归因 → [rig-binding/u2-bind-core](../rig-binding/references/u2-bind-core.md)
- [tripo-rig-animation.md](references/tripo-rig-animation.md) — **已迁** → [rig-binding/route-tripo](../rig-binding/references/route-tripo.md)
- [s5b-texture-patch.md](references/s5b-texture-patch.md) — UV 岛 / 贴图路线 / 烘焙 / 减面
- [s6-delivery.md](references/s6-delivery.md) — deliver / 验收指针 / 多服饰 / 控制台
- [doc-map.md](references/doc-map.md) — docs 全量按用途索引 + 编号段规则 + lint
