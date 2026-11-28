# docs/ — 项目知识库（所有经验都在这）

`AGENTS.md` 在根目录（入口/宪法，工具默认读根）。**这里收全部经验类文档**：标准、调研、试验决策记录、逐资产验收报告。
资产自己的 `说明.md` 留在各资产目录（目录摘要 + 指向这里的报告）。

> **2026-11-28 定的规矩**：经验/报告/决策记录一律 `*.md` → `docs/`；
> `_rigcheck/reports/` 只放数据（`*.json` 读数、`*.png` 渲染），不放文档。
> 起因：经验曾经放在 `_rigcheck/reports/*.md`，没人会想到去那里翻，同一条结论被两路各自重验了一遍（0912/0920 那批）。

## 进门顺序（新来的 AI 按这个读）

1. `../AGENTS.md` — 死路表、四条闸门、入场预算、目录约定（**先看这个，别先看代码**）
2. 本文 = 索引
3. 按下面「按用途读」跳，不要顺着目录瞎翻

## 全量清单

| 文档 | 是什么 | 来源 | 状态 |
|---|---|---|---|
| `03-PIPELINE.md` | **全流程状态机 S0–S6**（生成→体检→绑骨→扫描→动画→贴图→终产物）+ 各资产当前阶段 + 推进规则（说明.md 承载阶段指针） | 本机实跑汇总 | 11-28 落档（起因：AI 绑完就停，无 next 指针） || `01-RIGCHECK.md` | **闸门手册**：三步用法、判据口径、五条检测、`.blend` vs GLB、基线、坑、`run.py` 各子命令 | 本机工具链实测 | 11-28 从 `_rigcheck/README.md` 迁入 |
| `02-ASSET_STANDARD.md` | 绑定前口径：面数/骨/面骨比/预算硬门槛 + 交换格式取用规则（OBJ 查拓扑、GLB 验形变） | 外标+实测+自定 | 11-27 核对 |
| `09-AUTORIG_TRIALS.md` | 自动绑定试了什么、闸门量出什么（**决策记录，非工具评测**）；含「只搬权重回 24 骨」的结论 | 本机实跑（莲的 4 个 Rigify 工程 + ARP 3.78.32） | 11-27 落档 |
| `VRM_TUTORIAL_03-PIPELINE.md` | 柳下书 VRM 教程 0–15 集逐集手法整理（含「绑定前先合并顶点」） | B 站 UP「中二少年柳下书」 | 11-27 落档 |
| `06-AI_PIPELINE_NOTES.md` | 五条 AI 产线调研（Claude娘/Gemini/GPT6/柳下书/openagi）+ 待验清单；openagi 条目含贴图语义重绘 12 条件对照的可用结论 | B 站实战视频简介+评论区 + openagi 仓库实测文档 | 11-28 增补 |
| `04-GEN_SIDE_NOTES.md` | 生成侧入口实测：输入互斥、ViewType 白名单、多视图限制、三角/四边面路径 | 本机调用 WorkBuddy 3D 接口 | 11-28 从 `_rigcheck/` 迁入 |
| `07-PAPERS.md` | 论文怎么读、读哪几篇、为什么论文给不了 gate 答案 | 本机读 PDF | 11-28 从 `_rigcheck/papers/` 迁入 |
| `11-ch_congyu_refit_trials.md` | 丛雨改判三方向全失败 + 孤岛骨链/中继骨链的边际收益 | 本机实跑 | 11-27 |
| `12-matsuri_rigify_trial_2026-11-27.md` | 常陆茉子 Rigify 绑骨三版摆位对照（T-pose / 整体转 50° / 逐骨摆位） | 本机实跑 | 11-27 |
| `10-vrmify_contrast_2026-11-27.md` | VRMify 转存量资产为什么不行（只吃 PMX / 只验 schema） | 本机实跑 + 读码 | 11-27 |
| `08-bl_scripts_audit.md` | `_rigcheck` 脚本盘点：每个探针实际量什么、哪些会骗人 | 读码 + 抽查 | 11-27 |
| `13-honami_obj_health_2026-11-28.md` | 朝武芳乃 v1–v4 智能网格 OBJ 体检（929–1,073 块 = 没焊，边界边 −86%） | 本机实跑 | 11-28 |
| `16-honami_noweights_misjudge_2026-11-28.md` | 朝武芳乃 BLOCKED 冤案：692/27,091 无权重顶点被判「全部为空」；neutral_bone 上接缝榜 = 补权信号；重导 GLB 必须复刻导出参数 | 本机实跑 | 11-28 |
| `14-luhua_obj_health_2026-11-28.md` | 马庭芦花 v1–v4 同批体检（983–1,138 块，独立复现同一结论） | 本机实跑 | 11-28 |
| `15-koharu_rigify_delivery_2026-11-28.md` | 鞍马小春绑骨交付实测：5.2 metarig 无 neck/head 骨 + connect chain 链式摆位、手臂 y 厚度剖面定位关节、删 face 子树超线边 −47%、glTF corner 顶点数、BONES_LOW 读法 | 本机实跑 | 11-28 |
| `20-luhua_rig_2026-11-28.md` | 马庭芦花全管线绑定 + **链密度参数扫描出 v2**（worst 825→751mm）：heat 全零=零面积面、GLB 导出四连坑（raw_copy deform / DEF- 过滤 / ORG 父过滤 / 祖先保护）、后台摆姿口径（evaluated mesh + IK 目标）、**单变量最优不可加（确认组合实测）** | 本机实跑 | 11-28 |
| `17-congyu_rigify_redo_2026-11-28.md` | 丛雨重做绑骨交付实测（PASS_WITH_LIMITS）：FACE_KEEP 对照实验定论「有五官也删 face」、heat 部分无解（离散小岛）+ .blend 判语比 GLB 诚实 + 最近骨补权、袖口垂手臂链逐段定位、seam 同壳 423.7mm 躯干硬壳旧墙复现、anim_probe 修复后首跑 | 本机实跑 | 11-28 |
| `18-matsuri_anim_ikfk_2026-11-28.md` | 茉子 idle/walk 交付 + **Rigify IK 吞 FK 键实锤**：打键前必须 IK_FK=1.0，否则 GLB 动画轨道恒定（小春/丛雨 animated.glb 实测 span 1~2° 全是假动画，茉子修后 35.5°）；动画验收要成对读 anim_probe mm + GLB 轨道 span | 本机实跑 | 11-28 |
| `smart_metarig_trial_2026-11-28.md` | **ARP AI 关节检测自动化 metarig 摆位试点**（茉子实测：DEF-spine 最坏 134mm vs 手写 220mm）：smart_render/smart_joints/smart_metarig 三脚本入口、侧别交换铁律（ARP left↔stageA .R）、膝/踝「大误差」目检裁决法、spine.004 精确接链、眼位网格实测锚 | 本机实跑 | 11-28 |

## 按用途读

- **进门这份资产该长什么样 / 现在处于流程哪一步、下一步是什么** → `02-ASSET_STANDARD.md` + `03-PIPELINE.md`（S0–S6 状态机）
- **要进引擎/VRM 复用现成动画还缺什么** → `02-ASSET_STANDARD.md` §十（DEF-* 中间件 → 最终产物五步缺口清单，2026-11-28 定调暂不动手）
- **生成侧：文件怎么被 AI 搓出来的 / 拿回来先做什么** → `04-GEN_SIDE_NOTES.md` + `06-AI_PIPELINE_NOTES.md` + `VRM_TUTORIAL_03-PIPELINE.md`
- **智能网格（quad remesh）OBJ 进门** → `13-honami_obj_health_2026-11-28.md`（另见 `14-luhua_obj_health_2026-11-28.md` 的独立复现）；**单图 PBR 路径进门**（obj_peek 三数全 0 免焊）→ `15-koharu_rigify_delivery_2026-11-28.md` §一
- **要不要上 autorig / ARP / Rigify** → `09-AUTORIG_TRIALS.md`；绑不动时先看 `11-ch_congyu_refit_trials.md`
- **Rigify metarig 怎么摆不炸（5.2 骨名 / connect chain / 关节反推）** → `15-koharu_rigify_delivery_2026-11-28.md` §二三；**非标准姿态（袖口垂手）臂链** → `17-congyu_rigify_redo_2026-11-28.md` §三
- **给 Rigify 骨架打动作键 / 存量 animated.glb 播起来不动** → `18-matsuri_anim_ikfk_2026-11-28.md`（IK_FK=1.0 + GLB 轨道 span 验真）
- **heat 全零 / 二级链骨在 GLB 里断成根关节 / neutral_bone** → `20-luhua_rig_2026-11-28.md`（`_rigcheck/rig_fixup.py` 四件套）；**链密度怎么调、参数扫描怎么跑** → 同文档 §方法设计+两轮实测（`sweep_driver.py` 脚手架在资产 `.work/`）
- **heat 部分顶点拿不到权重 / .blend 判 BLOCKED 但 GLB 看着没事** → `17-congyu_rigify_redo_2026-11-28.md` §二（最近骨补权脚本 `.work/fix_weights_v2.py`）
- **出门前用数字证明没坏** → `01-RIGCHECK.md`（判据、五条检测、`.blend` vs GLB 的坑）+ `_rigcheck/reports/*.json`（读数）
- **要不要换工具/换格式** → `10-vrmify_contrast_2026-11-27.md`、`06-AI_PIPELINE_NOTES.md` 的待验清单

## 收录规则

- **经验一律进这里**，包括逐资产的验收报告、试验记录、死路复盘；`_rigcheck/reports/` 只放 json/png。
- 每份新文档落档时在本文件「全量清单」加一行（文档 / 是什么 / 来源 / 状态），并在「按用途读」挂一句。
- 一次性结论若能并进 `AGENTS.md` 就别单开文件；但**只要带数字与复现命令，就值得单开**。
- **文件名编号规范**（2026-11-28 起，对齐 GameDev 根 remake 工程的 `NN-主题.md` 口径）：
  01–09 核心手册（闸门/标准/状态机/入口），10 调研对比，11+ 逐资产试验记录按时间序；
  日期后缀保留用于同议题多轮试验。改名必须全仓改引用（含 `_rigcheck/*.py` 内的提示文案）。
