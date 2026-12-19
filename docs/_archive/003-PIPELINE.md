# PIPELINE — 3D 资产全流程状态机（2026-11-28 落档）

> 一句话：**全流程状态机 S0–S6** + 各资产当前阶段 + 推进规则（说明.md 承载阶段指针）
> 服役：**历史**（S 编号为 11-28 旧版：S2=绑骨 / S4=动画 / S5=贴图；现行生成侧编号见 `3d-asset-pipeline` S0–S6，绑定侧见 `rig-binding` U1–U4）
> 来源：本机实跑汇总
> 状态：11-28 落档

**为什么会有这份文档**：实测 AI 绑完骨就停——各阶段知识分散在五份文档里，
`asset.json` 只有 status 没有 next 指针，AI（和人）看不到「下一步」就不推进。
本文把全流程串成一个状态机：每个阶段干什么、出入口是什么、卡在哪该读哪篇。

> **编号分治（ADR-007，2026-12-04）**：生成侧与绑定侧状态**不共用一条线**。
> 生成侧用 **G0–G4**（G0 参考图 / G1 白模 / G2 贴图 / G3 焊死 / G4 选版入库），
> 旧号 `S3.5` 实际指**网页 UV / 贴图**（S3.5a/S3.5b），内容对应 G2 与现在的 S4a/S5a；
> 它**不含选版**，ADR-007 里「G4=旧 S3.5」的说法作废，选版属 S3 出口。
> 机读真源 `files.stage_gen`（资源区台账）；绑定侧沿用 **S4–S6**，真源 `files.stage`（成品区台账）。
> 两条线独立推进，GUI/brief 分行显示。
> **2026-12-06 起 S 车道补齐**：`S3`（白模）→ `S4a`（整模智能 UV）/ `S4b`（云端拆件）二选一 → `S5a`（首版贴图）/ `S5b`（修补）→ `S6`（入库）；
> 绑定侧独立成 `U1`（拆件验收）/ `U2`（绑骨·绑权）/ `U3`（局部动作）/ `U4`（全身动作）/ `U5`（表情）。
> 历史文档里的 `S3.5`、`S3.5c`、`S4`（绑骨）按上表读取，不再批量改写旧档；新写一律用新号。

## 教程 → 阶段分发表（`010`–`014` 的唯一分发点）

> 教程正文只在 `docs/010`–`014`；**本表是它们进流程的唯一入口**。别处不再复制结论，只引节号。
> 加一条新教程时的规矩：先回答「它改变哪个阶段的哪个判据」，答不出来就只当调研留档、不进本表。

| 阶段 | 挂哪几节 | 什么时候翻 | 硬判据 / 入口 |
|---|---|---|---|
| **S0 生成** | `011` §1.3（分类→分支→专用提示词）、`011` §2.2（九特征点修原画）、`014` §4.2（手办图/彩色体块图/图集各喂谁）、`107`（参考图提示词模板 + 两口径分治） | 定参考图、调提示词前 | 参考图合规按下游分两套：**喂生成网格**=`clean lineart`+flat colors+浅灰底（`107` §一）；**走投影贴图**=去描边手办图、部件单色、体块硬朗（落成流程见 `405` S5-T 步骤 1） |
| **S1 入库体检** | `010` §2.3（岛=天然分块）、`013` §2.2（顶点由岛数决定）、`010` §8.2（岛编号给 AI 寻址） | `diagnostics/probes/obj_peek.py` 跑完 | **岛数 >200 → 不做岛选拆件/反投**（`002` §3.1 岛数闸门） |
| **S2 绑骨** | `014` §5.3（拆分在拓扑后 UV 前）、`014` §5.4（权重用数值编辑，不靠笔刷） | 新资产拆件 / 权重救火 | 只对**未绑定**资产成立；已绑权重禁止动拓扑 |
| **S3 扫描调参** | （无教程内容） | — | 仍走 `601` 的链路 |
| **S4 动画** | `012` §2.2（骨骼 JSON 代替截图、虚拟骨标记尖端、基础轨+叠加轨） | 打键 / 动画验收 | 现成口径：`IK_FK=1.0` + anim_probe mm + GLB span；**bone_dump 已落地** `_rigcheck/legacy/bone_dump.py`（逐帧骨世界坐标+深度 JSON，`012` §2.2 需求兑现） |
| **S5 贴图** | `010` §3+§3.3（像素对齐参考图 → 投射+遮罩）、`014` §3（多级多角度正向投射）、`012` §1.3（纹理图层/UV 遮罩）、`013` §1（程序化贴图） | 贴图阶段入口 | 先出**像素对齐参考图**（四视图+深度+带遮挡线框+透明底）；再谈算法；反投受岛数闸门限制 |
| **S6 出库** | `013` §2.1（减面）、`013` §2.4（2 的幂）、`014` §3.1（最终观感只能在引擎里验） | 进引擎 / 交付前 | `run.py budget . --tier prop`（道具 ≤1,500）；贴图边长 2 的幂 |

## S0 生成（图 → OBJ）

- **入口**：参考立绘/三视图。
- **做法**：WorkBuddy 3D 生成接口，`--face-count 60000`（默认 50 万是灾难源）；
  obj 格式 + 四边面。约束见 `004-GEN_SIDE_NOTES.md`（输入互斥、ViewType 白名单、本地图进不了多视图）。
- **出口**：四版 OBJ + 三视图目录。
- **生成件有问题 → 告知用户局部重绘**，不要带着坏的底模往下走。

## S1 入库体检（OBJ → 选版）

- **一条命令**：`python _rigcheck/diagnostics/probes/obj_peek.py x.obj`，看「连通块 / 边界边 / 重合顶点」三个数。
  全不为 0 = 输出端没焊 → 先焊 0.1mm 再谈别的（焊前焊后肉眼无差，别用眼睛判）。
  三数全 0（单图 PBR 路径）免焊。
- **出口**：选版结论 + `docs/xx_obj_health_*.md` 体检报告。
- **读**：`400-honami_obj_health_2026-11-28.md`、`600-luhua_obj_health_2026-11-28.md`。
- **硬规矩**：**已绑权重的资产禁止焊**——先看有没有权重，有权重就不许动拓扑。

## S2 绑骨（OBJ → rigged GLB）

- **入口**：过预算门禁（`run.py budget . --tier pc`：面数 PC ≤8 万；骨数按 `rigcheck_util.BUDGET_TIERS`，PC 150 / 移动 90 / VRChat-PC·Quest 75，含手指链）。
- **做法（两条路，2026-11-28 起）**：
  - **自动摆位（首选，茉子试点）**：ARP AI 关节检测三步出 stageA.blend——
    `blender -b -P _rigcheck/tools/viewer/smart_render.py`（三视图）→ `python -I _rigcheck/smart_joints.py`（exe 推理反解）
    → `blender -b -P _rigcheck/smart_metarig.py --joints joints.json`（metarig 摆位），
    后半段 stageB/deliver 不变。实测 DEF-spine 最坏 134mm 优于手写 220mm。
    只支持站立 A/T-pose；侧别交换、膝踝误差先目检再信等铁律见
    `103-smart_metarig_trial_2026-11-28.md`。手指推理 `--fingers` 默认不启用（与默认缩放打平）。
  - **手写摆位（回退）**：坐姿/多脚/非常规角色，走 stageA_place.py 手写字典
    （AGENTS §新资产绑骨入口 7 条，全部是实测踩坑：
  5.2 无 neck/head 骨、connect chain 链式走、删 face 子树、heat 全零查零面积面、
  链骨 GLB 四连坑、祖先保护）。长裙长袖加二级骨链（`_rigcheck/rig/rig_fixup.py` 四件套）。
- **出口**：`run.py deliver --asset ch_x --blend x.blend --glb x.glb --out rigcheck-dist\ch_x\asset.json --poses`
  （`--poses` 必带；重跑 deliver 记得 `--note` 带 known_limits，否则被洗掉）。
  产物 = DEF-* 命名的**通用中间件** rigged GLB（刻意不是任何引擎即用成品）。
  **单独重跑 `tools/asset/manifest.py`（不走 deliver）必须同时给 `--gate`**：缺它会让 `geometry/rig`
  整段消失，现在 `validate_ledger` 会在写盘前以 rc=2 拒绝（`docs/803`），不会再静默写废账。
- **状态**：PASS / PASS_WITH_LIMITS（超线姿态必须写进 known_limits）/ BLOCKED。

## S3 扫描调参（S2 的可选增强，2026-11-28 新增）

- **触发**：绑完但 known_limits 里量级超标（长裙/长发/大袖角色的链边界）。
- **做法**：链密度参数扫描——脚手架 `sweep_driver.py` + 参数化 stageA（在
  `千恋万花-马庭芦花/.work/`，可平移）。每组合全管线 stageA→stageB→glb_probe ≈4 分钟。
- **两条实测教训**：① 单变量最优**不可加**（heat 权重互相作用），候选必须跑完整组合确认；
  ② gt_edge 要按姿态数归一（组合间姿态数不同）。指标成对读：峰值 mm + 超线边数。
- **出口**：新参数重出 `-vN` 版本 + deliver + 目检渲染。案例：马庭芦花 v2（825→751mm）。
- **读**：`601-luhua_rig_2026-11-28.md` §方法设计 + 两轮实测。

## S4 动画（rigged → animated）

- **入口**：S2/S3 交付完成。
- **做法**：给 Rigify 控制骨打键。**打键前必须设 `IK_FK=1.0`**——默认 0.0=IK 生效，
  FK 键全被吞，GLB 轨道恒定（span 1~2° 假动画）。
- **验收成对读**：anim_probe mm + GLB 轨道 span（缺一不可）。
- **读**：`102-matsuri_anim_ikfk_2026-11-28.md`。
- **数值验收通道（`012` §2.2）**：`python _rigcheck\legacy\legacy/bone_dump.py` 出逐帧骨骼世界坐标+深度 JSON
  （与 anim_probe/glb_probe 同口径：NLA 静音 + 双重形变中和）；查穿模/落点时挂 `VIRT-*` 辅助骨
  标记脚尖/武器尖端，按名字读数。比逐帧截图省 token 且不受遮挡骗。
- **现状（段数由 GLB 现算，别手抄）**：8 件指针 GLB 的动作段数/轨道见下表（`docs/135` 已收口）。
  验真口径 = GLB 轨道 span（`docs/102`）；旧版没设 IK_FK 的假动画（腿臂被 IK 钉住、轨道恒定 1.3°）已全树修掉。
  （**2026-12-03 起此表退役**：资产迁入 `rigcheck-assets`，本块真源塌缩；下表为迁移前快照，实时读数以 `rigcheck-assets` 仓为准。）

| 资产 | 指针 GLB | 段数 | 轨道 |
|---|---|---|---|
| 千恋万花-丛雨 | `congyu_sym_animated.glb` | 5 | afraid_retarget / agree_retarget / angry_01_retarget / idle / walk_cycle |
| 千恋万花-常陆茉子 | `matsuri_tripo_animated.glb` | 5 | afraid_retarget / agree_retarget / angry_01_retarget / idle / walk_cycle |
| 千恋万花-朝武芳乃 | `fangnai_sym_animated.glb` | 5 | afraid_retarget / agree_retarget / angry_01_retarget / idle / walk_cycle |
| 千恋万花-鞍马小春 | `koharu_sym_animated.glb` | 5 | afraid_retarget / agree_retarget / angry_01_retarget / idle / walk_cycle |
| 千恋万花-马庭芦花 | `luhua_sym_animated.glb` | 5 | afraid_retarget / agree_retarget / angry_01_retarget / idle / walk_cycle |
| 战舰少女-独角兽 | — | **缺件** | — |
| 永不枯萎的世界与终焉之花-莲 | `lian_tri_atlas_animated.glb` | 5 | afraid_retarget / agree_retarget / angry_01_retarget / idle / walk_cycle |
| 碧蓝航线-独角兽 | — | **缺件** | — |
| **合计** | 6 件 | **5 段**（全树一致） | — |

## S5 贴图 / UV

- **入口**：绑骨稳定后（拓扑不再动）。
- **路线先分流（动手前必做）**：原始件有 UV + PBR → 直用路线（小春先例，零投影）；**零 UV 单网格 → S4a 网页 Smart UV（Save 后导出 UV-only 件、本地读数过闸）→ S5a 贴图；拆分件 → 直接 S5a**（skill `g2-smart-uv`、`docs/730`）；只有不走网页时才进下面取色/投影链（受岛数闸卡）。
- **做法**：基础底色分区顶点色×AO 烘 2048px（芳乃先例，git log 8640c57；**丛雨 2026-11-28 跑通并补上正式 Smart UV**，
  管线+三坑见 `104-appearance_bake_2026-11-28.md`）。
- **S5-T（贴图试验子阶段，2026-11-28 加）**：手办图 → 结构线稿 → 拼 2×2 → 反投，六步+验收在
  `405-fangnai_texture_figurine_pipeline.md`；反投/岛选拆件的前提见 `002` §3.1 岛数闸门。
- **参考图工具：视图工坊（`106`）**：丛雨 945 岛实测（深度图/遮罩图/四视图/逐岛平涂 2048²），
  与 `mesh/mesh_render.py` 分工：像素对齐多视图+深度+遮罩用它，进 deliver 自动链用 mesh_render；
  取色/回投不走它（945 岛覆盖率 52%，与 `404`/`602` 同墙）。
- **道具短路（`013` §2.1）**：道具/静物不含形变 → S0 生成 → S1 体检 → `run.py budget . --tier prop`（≤1,500 三角面，不查骨）→ **跳过 S2 绑骨/S3 扫描/S4 动画** → S5/S6 出库。
- **现状**：**S5 已由生成端贴图直用越过**——Tripo 重做线 8 件全部自带 UV+PBR 贴图（`docs/116`），
  本地投影/反投/窗口均值取色四条路线全灭（`docs/602`），**不再走 S5 手工贴图**。
  逐件贴图现状只认 `docs/900` §四生成块 + `python _rigcheck\run.py status .`（此处不再手写资产表）。

## S6 出库终产物（引擎/VRM）——**2026-11-28 定调暂不动手**

- 从「DEF-* 通用中间件」到「引擎即用」缺五件事（按依赖序）：
  语义骨名映射 → 表情 morph（全树 morph_targets=0）→ lookAt → M 档减面 → 物理（裙/发链）。
- **读**：`002-ASSET_STANDARD.md` §十。哪天要走，从第 1 步起按序补，每步重跑 GLB 探针复核。

## 各资产现状（2026-11-29，**全部走 Tripo 重做线**）

> **本节不再维护手写资产表**（2026-11-29 实测：这张表与 `900` 各资产现状表长期双轨，
> 已漂出 6 个指针 / 4 个阶段 / 3 个面数的差——两处都写着"以机读为准"，于是两处都靠人记得回来改，
> 结果都没改。**手写状态只留 `900` 一处**）。
>
> - **各资产现状表** → `900-pipeline_overview_2026-11-29.md` §四
> - **机读事实** → `python _rigcheck\run.py status .`（落 `_rigcheck/reports/status.json`）
> - **单件详情** → `python _rigcheck\run.py brief . --asset X`
>
> 11-28 的旧自建网格线数字（丛雨 congyu_textured / 芦花 v3-v7 贴图 / 芳乃 161骨）已整体被
> `116-tripo_mesh_redo_line` 替代，历史读数见各 `docs/6xx`。

**指针翻转史（读表时最容易踩的坑，2026-11-29 记）**：Tripo 线导出后做过一次侧偏/反射修正，
交付指针从 `*_tripo_animated.*` 翻到了 `*_sym_animated.*`（丛雨 / 芳乃 / 小春 / 芦花四件）。
**文件名带 `_tripo` 的那批多数不是指针**——认指针只认 `run.py status` 的 `files.glb.raw`。

**S5 贴图现状**：五件千恋资产的 S5 已被 **Tripo 生成端贴图直用** 越过（生成端带 UV+PBR，零投影零反投，
`116-tripo_mesh_redo_line`）——「本地投影/反投取色」这条 S5 主路对生成网格件**已废弃**，
只在「生成端贴图不可用 + 不打算回生成端重生成」时才走本地链（`602`/`405` 的教训仍是判据）。

## 推进规则（给下一个会话的 AI）

1. 每次接到资产任务，先读该资产 `说明.md` 的「下一步」和 asset.json——**说明.md 必须写当前
   处于 S 几、下一步是什么**，这是阶段指针的落点（比改 tools/asset/manifest.py 加字段成本低）。
2. 一个阶段收尾时，顺手把 `说明.md` 推进到下一阶段并写明入口命令——这就是「AI 绑完不停」的机制：
   阶段指针被维护，下一个会话就有活干。
3. S3/S4/S5 的触发都是「用户说继续」或「说明.md 挂了待办」；S6 明确等用户定调。
4. **手写状态会烂**：本文件的「各资产现状」表和各 `说明.md` 都是手写快照，与磁盘冲突时以
   `python _rigcheck/run.py status` 的机读事实为准，并回头修手写记录（2026-11-28 全树核对实测：
   莲的 asset.json 指向不存在的成品、所长生成件丢失、AGENTS 还在引用已不存在的闪耀星骑士目录——
   都是 status 一跑就亮红的）。status 还会抓「重导过没重固化」「known_limits 被洗」「说明.md 缺阶段指针」。
5. **新脚本先查公共实现（机器可查形态，2026-11-29 R9-F7/F9 落地）**：写新工具脚本前先
   `grep` `_rigcheck/*.py` 与 `docs/016` 索引有没有同义实现；落点必须二选一——
   要么挂进 `docs/016` 索引（`toollint` 规则 1 机器查），要么注明复用了哪个公共函数
   （`riglib` / `rigcheck_util` / `glbchunk` / `blender_path`，`toollint` 规则 2/4 查旁路与入口约定）。
   「先查」这个动作机器校验不了，校验的是它的两个落点；引用 `.work/*.py` 当工具的文档
   由 `toollint` 规则 5 核对实体存在性（接 R7-F22）。
