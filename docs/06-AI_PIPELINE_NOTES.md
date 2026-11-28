# AI 生成流水线调研笔记

调研日期：2026-11-27。来源：三个 B 站实战视频的简介 + 评论区（非官方文档，结论来自 UP 主实跑）。

定位：这是 `_rigcheck/` **上游**的笔记。rigcheck 管的是"文件离开 Blender 前用数字证明它没坏"，
本文管的是"文件是怎么被 AI 搓出来的"。两者通过 `asset.json` 的 `known_limits` 衔接。

## 三套流水线，同一个骨架

三个视频（Claude娘 / Gemini 4 Neon / GPT6 全家桶）殊途同归，工具链高度一致：

```
强模型推理（6.2 Astra / Gemini 4 Neon / Claude / GPT）
    → 方案拆解、修面片拼接、照设定图优化几何、写 Blender 脚本
  + Tripo API
    → 生成网格、纹理、分割部件、基础人形骨架
  + Blender MCP
    → 装配、转移权重、物理、表情、VRM/GLB 导出（执行端）
  + Charakuru
    → 参考图/候选/阶段请求/结果确认的中枢（流程管理器，不是建模工具）
```

分工铁律（评论区反复验证）：**生成靠 Tripo（视觉识别），推理/修复/拼接靠强模型**。
强模型不直接建模——它读审计结果、生成更聪明的修复脚本。

## Claude娘 5 步法（可直接抄）

UP 主 _吃花椒的喵酱_，用 6.2 Astra 建 Claude 娘，30 轮迭代。方法原文：

1. **刚体饰品用简单几何代替**，别全靠 Tripo，优化面片。
2. **生成新部件时，导出现有比例的渲染图当参考** → 保证 Tripo 生成比例正确（专治穿模/比例崩）。
3. **6.2-Astra 逐个手动修复面片连接性** ← 强模型核心价值所在。
4. **身体与衣物接触处做静态物理仿真**，并迭代模型。
5. 重复上述过程。

关键结论：整体 Tripo 生成效果差；分组件生成用 6-Astra/opus5.5 拼不上；
**6.2 Astra 的拼接修复能力相比 6-Astra 有明显提升**，且能照设定图逐点优化几何。

## 模型选型（实战派口径）

- 生成：Tripo 是人物主力；强模型（Astra 类）不擅长人物建模，适合硬表面/环境。
- 绑定/表情：强模型屡屡失败（有人烧掉 5×20 周额度用 astra 干绑定+表情都没成）。
- 推理性价比："ds4.1f, claude, gpt 只有这三家推荐，其余性价比很低" —— hihihihi202。
- 6.2 Astra 强在修拼接、照图优化几何；Gemini 4 Neon 在某 UP 处反超 opus5.5。

## 工具清单（Gemini 4 Neon 那期完整版）

| 工具 | 角色 |
|---|---|
| Gemini 4 Neon | AI 模型，任务理解与方案推理 |
| Charakuru | 参考图/候选/阶段请求/结果确认管理 |
| GPT Image | 部件多视图及上色参考 |
| Tripo Studio | 生成/分割网格、重贴纹理、基础人形骨架 |
| Blender + MCP | 装配、材质、权重、摆动链、表情、VRM 导出 |
| three.js + three-vrm | 浏览器实时驱动预览 |
| Remotion | 分镜、字幕、对照动画、成片输出 |

成本（评论区实测）：梯子 1 + Tripo 16 + NAI 1 + Gemini 0 ≈ **18 元一个可动模型**
（Tripo 必须国际版专业会员才能生成 VRM 骨骼）。

## 可直接拿走的资源

- **cxp-character-forge**（经验 skill 仓库）：https://github.com/CXP-2024/cxp-character-forge
  hihihihi202 整理，2026-10-30 更新已解决表情键与绑定问题。
- **Claude娘 在线预览**（敢挂出来让人贴脸查穿模）：https://tim4431.github.io/claude_chan_model/

## 与 `_rigcheck/` 的对接点

这些视频的短板，恰好是 rigcheck 已经解决的——它们缺的正是客观验收口径：

| 视频里的痛点 | rigcheck 对应能力 |
|---|---|
| "静态通过 ≠ 动态不穿模"（UP 主文档里写了 164 次） | `probe_deform.py` 超线检测 + `anim_probe.py` 动作逐帧检测 |
| 绑定/权重靠手感，反复失败 | `weight_audit.py`（硬分段/平滑）、`misbind_audit.py`（顶点离主导骨多远） |
| 不知道哪条边穿模、两端绑的什么骨 | `worst_edges.py` / `frame_worst.py` |
| 不敢让人贴脸查穿模 | 敢挂在线预览 + 出 `asset.json` 可复现数字 |

**方向**：不是重写 rigcheck 闸门（那是确定性计算，换模型不会变强），
而是把审计报告喂给强模型，让它生成更聪明的修复脚本（自动改判坏权重、自动修拼接）。
即"审计 → 喂强模型 → 修复 → 再审计"的闭环。

## `cxp-character-forge` 拉取分析（2026-11-27）

克隆到 `D:\GameDev\_external_repos\cxp-character-forge`（隔离目录，不进本项目 git）。
**这就是给 Claude Code / Codex 用的 skill**，覆盖设定图→Tripo→拆件→绑定→重贴图→表情→物理→渲染整条链。

### 它的流程闸门（和 rigcheck 哲学一致）

skill 里每一步都写了**验收标准 + 踩坑记录**，不是一键生成器。关键闸门：

- **灰模检查**：每步都用无光照灰模 + 快速三渲二材质、同一相机对比参考。
  贴图会掩盖穿模和塌陷，所以"验收必须看灰模"（`character-workflow.md`、`houdini-fullsong-remote.md`）。
- **生成纪律**：T 型正背设定图基线/头顶/臂展**像素对齐**；整体一次生成、**不抽卡不并行**；
  **绝不把头和身体分开生成**（颈部接缝、比例、肤色接不上）——这条与 Charakuru 原版相反。
- **绑定验收**：套一段简单 MMD 舞蹈校验骨架，**让 AI 修骨骼节点和权重**；
  先定位人体关节再修服装权重；"被暂时固定到 hips/head 的摆动物不能称为已设置物理"。
- **分层验收**：骨架有效 / 权重变形 / 动作重定向 / 物理响应 / 碰撞观感 / 贴图导出，各项**已测/未测/遗留**分开写。
- **穿模零容忍但如实标注**："通过该检查仍不证明不穿模或观感自然"这句话反复出现——
  跟 rigcheck 的 `PASS_WITH_LIMITS` + `known_limits` 同一价值观。

### 与 rigcheck 的互补关系（这是关键）

| forge 的薄弱处 | rigcheck 的强项 |
|---|---|
| 穿模靠**渲染灰模 + 人眼逐帧看**，无量化阈值 | `probe_deform.py` / `anim_probe.py` 出**毫米数**、超线姿态计数 |
| 权重诊断靠经验描述（"动手臂把裙子扯走"） | `weight_audit.py` 硬分段/平滑、`misbind_audit.py` 顶点离主导骨距离 |
| 不知道具体哪条边、两端绑什么骨 | `worst_edges.py` / `frame_worst.py` 定位到边和骨 |
| 靠 agent 读文档自我约束验收 | `deliver` 退出码 1 = BLOCKED，可当提交前钩子 |

**结论**：forge 是"AI 怎么搓出模型"的操作手册，rigcheck 是"搓完用数字证明没坏"的闸门。
两者天然互补——**forge 的绑定/物理阶段可以直接调 rigcheck 的探针当客观验收**，
把 forge 里"人眼逐帧看灰模"升级成 rigcheck 的毫米级回归。

### 接入方案：已定方案 1（rigcheck 当 forge 的验收后端）

三选一里定了方案 1。判据是 AGENTS.md 的底线——rigcheck「不生成模型、不改权重、不替你决定美术取舍」。
方案 2 让闸门去学生成流程，违反这条；方案 3 太保守，扔掉 forge 那套 agent 可调用的成熟流程。

**方案 1 的精髓**：forge 是给 agent 用的 skill，agent 读得懂 `exit code 1 = BLOCKED` 和
`worst_edges.json`。把 forge 现在的"人眼逐帧看灰模"换成 rigcheck 的毫米级闸门，
等于给 forge 装一个 agent 能自动读、能自动打回重修的客观裁判。

#### 接口已落地（2026-11-27，丛雨端到端验证通过）

| 项 | 事实 |
|---|---|
| 闸门入口 | `python _rigcheck/run.py deliver --asset X --blend .. --glb .. --out .. [--poses]` |
| 复合姿态 | `--poses` 让形变步跑 forge 要求的抬臂/屈肘/步行等 8 个命名姿态（多骨同摆） |
| asset.json | 复合姿态结果进 `checks.deform_pose`（`named_pose_runs`/`named_pose_failed`/`worst`） |
| 退出码 | `deliver` 1 = BLOCKED（结构 FAIL 或绑定不成立），可直接当 agent 的打回信号 |

丛雨验证：`--poses` 跑出 步行 Y±45° 475mm/4骨、扭腰 X±45° 820mm/2骨——**单骨扫描看不到的多骨同摆爆点**，
比单骨 `chest` 的 626mm 更高，印证 forge 强调的"复合动作才暴露真问题"。

#### 方案 1 落地清单

1. ~~接口约定~~ ✅ `deliver --poses` 已通，复合姿态进 asset.json。
2. ~~姿态集对齐~~ ✅ forge 要的复合姿态已在 `NAMED_POSES`，关键词适配 Rigify/Mixamo 两套命名。
3. **文档桥（待做）**：在 forge 的 `SKILL.md` 绑定章节加一句"结构+绑定+形变+动作四闸门走
   rigcheck `deliver`，超线即 BLOCKED 打回"。这步要改 forge 仓库，等真用 Codex 跑 forge 时一起做。

#### 现实约束（方案 1 现阶段是"半接"）

forge 全流程要 Tripo 海外代理 + Claude/GPT + Charakuru + Houdini，当前环境（海外号、网页版）跑不全：
- **能真跑的**：网页版/Tripo 出的 GLB → 丢进项目 → `deliver` 出 `asset.json`（已验证）。
- **待 agent 的**：Codex/Claude 按 forge 流程搓模型时自动调 rigcheck 闸门（等真用 Codex 跑 forge 才闭环）。

## 第四条流水线：柳下书 VRM 教程（Codex + Tripo + PT + Unity团结）· 2026-11-27 补

> 逐集手法、可搬清单、面数增量见同目录 `VRM_TUTORIAL_03-PIPELINE.md`（本文只记接入关系，细节在那边）。

- 前三条（Claude娘 / Gemini 4 Neon / GPT6 全家桶）重「修拼接/照图优化几何」；这条重「逐集手把手、每步可复现的键位/参数/工具」，且**明确讲 MMD/ARP/VRM 三范式互转 + Warudo 验证**。
- 独有增量：按部件分面数实操（鞋 5000 / 发 1万 / 裙拉满）；Blender 布线手法键位清单（L/J/B/Shift+H/FF/Relax Slide/切刀 Ctrl+S）；PT 图层/蒙版/文件夹范式 + Shift+N 法向修复链；ARP 绑定 + IK 垂直屏幕 + 许愿式约束；Warudo/VSeeFace 皮套验收链。
- **生成侧纪律增量**：前三条只说「Tripo 出网格后先查面数/骨数，超标 decimate」，这条补上**入口就该控**——Tripo 生成阶段按部件分配面数（脸/发 1万、鞋 5000、裙拉满），别全拉满相加；总预算仍看 `02-ASSET_STANDARD.md` 第三节（可动 ≤8万、移动/网页 ≤3.5万）。现状对照：丛雨/独角兽 143 万面、面/骨 8.4万/6万，相对 VRoid 173 面/骨差 487/345 倍（即「比 VRM 官方多 400+ 倍」的精确出处，见 `02-ASSET_STANDARD.md` 第四节）。
- 闸门衔接：不需要新增 `_rigcheck` 闸门——`run.py budget` 已查面/骨比，`deliver --poses` 已查形变；这条产线只需把「生成阶段按部件控面」写进纪律（本文待办第 1 条）。

## 自动绑定（autorig）结论 · 2026-11-27

拿 Rigify 与交付版做同网格对比后落了一份决策记录：`09-AUTORIG_TRIALS.md`。
一句话：**新资产用现成的 autorig（Tripo / Rigify 带手指 metarig + 骨热），老资产（1.43M 面、单壳、17 骨）不要试**——
没有一家会自动生成发丝/裙摆/大袖的二级骨链，而那正是这几个资产的全部问题。

2026-11-27 补：Auto-Rig Pro 3.78.32 实操跑完（`09-AUTORIG_TRIALS.md` 第六节）。它把上面那句话修正得更准确——
**ARP 的自动权重在同网格单关节口径下是三者最好的**（超线边 586，自建 24 骨 1674、Rigify 2900），
赢在"每段肢体多切 2–3 根 twist/stretch 骨"把权重过渡摊平；但它把 9,467 个长发顶点绑到 `spine_01`，
躯干一扭就换了个地方炸（466 mm），并且导出 339 个 joint、只有 29 根带权重，IK 与 COPY_ROTATION 全部不进 GLB。
结论：**要 ARP 的单关节表现，先给自建骨架加 1 段 twist 骨，别整包换 autorig。**

## 第五条：openagi 工作台（plusdd234/openagi）· 2026-11-28 补

> MIT，59 star，原生 JS+Electron，80 commits 活跃中。本体是节点式 AI 工作台
> （生图/3D/网页 AI 接入），**对我们有价值的不是工作台本身，是它 `docs/` 里带数字的实测记录**。
> 逐份读了：`角色3D结构生成对照-20261114.md`（全读）、`建模App-Blender对标`、`数字人App-2.0方案`、其 `AGENTS.md`。

### 能用上的（按价值排序）

1. **语义贴图重绘对照实验（最有价值）**：`角色3D结构生成对照-20261114.md` 是一份 12 条件同 seed 对照，
   路线与我们茉子 v5「顶点色分区×AO」同源但高两个档次：
   - **UV 岛 → 语义部件**：2491 个 UV 岛按岛质心世界高度归并 5 部件（feet/legs/hip/torso/head），
     岛质心投回原画取窗口色均值 → 逐岛配色回灌。这正是我们「纯色块分区」缺的「从原画取真色」一步。
   - **部位剥离**：原画按包围盒对齐模型取景框后，用 UV 岛掩膜直接抠原画像素（头带剥出真发色
     `#b7c3a5`，原来误用肤色 `#f9d9c4`）；长发岛不能按颜色扩展（披风同色误剥），只剥 head 带。
   - **投射烘焙**：逐 UV 岛选最佳视角烘贴（`bakeProject`），承认覆盖率仅 53%，指向 MVPaint（CVPR 2025）
     式 UV 空间精修为下一步——与我们 stageE 烘焙同路线。
   - **ControlNet 闭环 > img2img 开环**：结构图逐步注入，IoU 0.784→0.872（depth）、recall→0.997；
     depth 权重 1.0 最优、1.1 过度刚性掉细节；UV 硬轮廓当第二路 CN 全面劣于基准（和 depth 争同层约束）。
   - **验证器要有细节项**：best-of-6 只按轮廓一致性选，会选中细节最差的 seed。
   → **接入点**：茉子贴图 v2 若要做「原画真色回灌 + 局部重绘」，按它的 peelParts/回灌口径走；
     「模型在生成阶段就有问题请局部重绘」的局部重绘实现可以抄它「部件包围盒裁切 + 逐部件提示词 + 掩膜贴回」。

2. **方法论可借三条**（其 `AGENTS.md`）：
   - docs 文档头部强制「状态（提案/进行中/已生效/已废弃）+ 日期 + 适用范围」——我们 docs 缺状态字段，
     老文档是否仍现行要靠读正文猜。
   - 「断言不靠截图」、探针必带退出码——我们已有；其「截图只作调试产物、产物进独立运行目录」与
     `_rigcheck/reports/` 分工一致，互证。
   - 「`docs/` 是记录区不是规范区，旧方案不自动升级为规范」——同我们「AGENTS 只写会改变行为的规则」。

3. **数字人方案侧证**：表情全走 44 组表情/形态键（Cubism 参数驱动），零骨骼——
   侧证我们「generate 前删 face 子树、表情走贴图/morph」的判据（`congyu_rigify_redo` §一）。

### 用不上的（别回头翻）

- 建模 App 本体（three.js web 建模器）： Blender 对标章节是它自己的架构债清单；我们纪律是「本机已有 blender，勿重复搭查看器」。
- Tripo 网页自动化桥（playwright 驱动真实 Edge，有封号风险）：我们有官方 Tripo MCP，不需要网页桥。
- Relay/Cookie 中转、账号网关、TTS/数字人链路：与 3D 资产产线无关。

## 待办

- [ ] 试 Tripo P2.0「白膜图控布线」：喂 ASSET_STANDARD 里那种期望布线图，验输出是否四边面、面数区间、能否直接进 `run.py deliver`（这是唯一能省掉事后减面+重烘焙的路子，见 VRM_TUTORIAL_03-PIPELINE.md 第 5.3 节）
- [x] 试 VRMify（PMX 直转 VRM，自动表情+物理，无需 Unity/Blender）：2026-11-27 已实跑。仓库 `github.com/JiGuang283/VRMify`（GPL-3.0，纯 Python）；用合集内米雪儿 PMX 与 PMX 往返基线对照——结构闸门 PASS、形变两边都挂（37.4% vs 24.5%），只转格式不降面。**原前提「拿丛雨或独角兽的 PMX」是错的：两者都没有 PMX**，全盘 197 个 PMX 全在模之屋泳装合集。详见 `docs/10-vrmify_contrast_2026-11-27.md`。
- [ ] 借鉴「120 形态键映射头模」方案（比例混合+顶点位置偏移做形态键重定向避免穿模）与「纹理图层系统」（图层+UV 遮罩，不拆件出拆件贴图效果）（来源 第 4.3 节，BV1vqyRzrEMs）
- [ ] 生成侧纪律：Tripo 生成阶段就按部件分配面数（脸/发 1万、鞋 5000、裙拉满，别全拉满相加），入口面数 gate 接 ASSET_STANDARD 第五节（来源：VRM_TUTORIAL_03-PIPELINE.md 第 3/4 集）
- [x] 读 `charakuru-methods.md` + `character-workflow.md`：权重迁移要求 T 型输入，是生成侧方法，不直接接探针
- [x] 定 forge↔rigcheck 接入方案 = 方案 1；接口 `deliver --poses` + `checks.deform_pose` 已落地验证
- [ ] 试用 Charakuru（[nanocle/Charakuru](https://github.com/nanocle/Charakuru)），确认它的"候选/阶段确认"机制值不值得接
- [ ] forge `SKILL.md` 绑定章节加 rigcheck 闸门桥（等真用 Codex 跑 forge 时做）
- [ ] 丛雨权重定点修（rigcheck README 的 P1）仍是修复闭环的第一个实弹测试
- [ ] 茉子贴图 v2 若升级「原画真色回灌」：按 openagi `角色3D结构生成对照` 的 UV 岛→部件→岛质心取原画色口径走（第五条流水线 §1），先验 Smart UV 岛数与部件归并质量
