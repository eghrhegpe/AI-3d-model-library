# gen-1 — 代际归档（001–099 / 200–599 段内「服役=证据」，共 32 篇）

> 一句话：**第一代试错记录**（huanmao 爬虫时代 / 丛雨·芳乃·小春首轮绑定 / 早期管线调研），结论已被 `002`/`003`/ADR 与后续判据页吸收，原文只作追溯。
> 服役：归档（不进 `docs/_archive/INDEX.md` 全量清单，不做头部四行与 doclint 判据）
> 来源：`docs/*.md` 原位迁入（2026-12-09 D13 第一刀，编号不变）
> 状态：2026-12-09 归档；正文里对编号的文字引用（`` `203` ``、`docs/200-…`）按本表回查

**为什么归档**：这 32 篇正文引用 0–18 次，但引用形态 99% 是「编号文字提及」，可点击硬链接只有 1 处（已改指向本目录）。
索引/头部/docslint 的固定维护成本对「日志类」文档是纯形式负担——这里砍的不是知识，是「每篇都必须像现役文档一样被登记」这条义务。

**回查表**（编号 → 文件；原 `docs/<编号>` 路径已失效，改读本目录）

| 编号 | 文件 | 是什么 |
|---|---|---|
| 5 | [`005-VRM_TUTORIAL_PIPELINE.md`](005-VRM_TUTORIAL_PIPELINE.md) | 柳下书 VRM 教程 0–15 集逐集手法整理 |
| 6 | [`006-AI_PIPELINE_NOTES.md`](006-AI_PIPELINE_NOTES.md) | 五条 AI 产线调研 + 待验清单 |
| 15 | [`015-vrchat-xiaoke-modeling-tutorial-2026-11-28.md`](015-vrchat-xiaoke-modeling-tutorial-2026-11-28.md) | 外部教程原文落档（yuuki64 小克）：**只存原文不背书判据** |
| 200 | [`200-ch_congyu_refit_trials.md`](200-ch_congyu_refit_trials.md) | 丛雨改判三方向全失败 + 孤岛骨链/中继骨链边际收益 |
| 201 | [`201-congyu_rigify_redo_2026-11-28.md`](201-congyu_rigify_redo_2026-11-28.md) | 丛雨重做绑骨交付（抄模板前量轴向 / FACE_KEEP 对照 / heat 部分无解） |
| 202 | [`202-stage_axis_unlock_text_2026-12-01.md`](202-stage_axis_unlock_text_2026-12-01.md) | 三套阶段定义归一到 skill 决策表 S0–S6，解锁后说这一步能做什么；权威是 skill 不是 docs/018 七站 |
| 203 | [`203-inspector_removal_stage_consolidation_2026-12-01.md`](203-inspector_removal_stage_consolidation_2026-12-01.md) | 检查器 100% 复读别处读数 → 整个删除；阶段进度收敛到顶栏看+左栏导航 |
| 204 | [`204-g2_bridge_check_2026-12-01.md`](204-g2_bridge_check_2026-12-01.md) | skill 硬规矩不重排编号；三问块是 S5 判据不推翻，补 S3.5 桥接检查 6 项 + 权威源落读数 |
| 208 | [`208-refresh_uniformity_state_guard_2026-12-01.md`](208-refresh_uniformity_state_guard_2026-12-01.md) | **刷新不统一审计**：`_uvManual` 被自动退档覆盖不是孤例——两族共 8 处。位置语义状态跨上下文续命（`_vPicked`/`_uvHotSrc` 换资产靠索引不越界静默套新件）；状态变更出口多而漏（切页/ |
| 209 | [`209-front_back_source_of_truth_chain_2026-12-01.md`](209-front_back_source_of_truth_chain_2026-12-01.md) | **前后端事实源传递链审计**：主服装被推导三次，`_refimgs` 不看 `files.primary_outfit` + 前端二次退档 → 实测 5 个资产顶栏「校服/和服/常服」而参考图页显示「默认」。接回声明名 |
| 211 | [`211-duty_boundary_judgment_tables_2026-12-01.md`](211-duty_boundary_judgment_tables_2026-12-01.md) | **职责边界续审**：处置权重手抄表与 FLAG_SPEC.rank 语义反转、身高带阈值三处各写一份且热区标签按等分错位；前者改从 rank 派生、后者收进 rigcheck_util 单源，toollint 镜像闸扩 |
| 212 | [`212-texture_review_gui_pane_2026-12-01.md`](212-texture_review_gui_pane_2026-12-01.md) | **贴图审核 GUI 面板落地**：`glb/glb_texture_peek.py`+`run.py texture`（第一刀）+ 照UV页抄的贴图页（第二刀，两问：槽位/成本）。7文件落点表 + 三条踩坑（生成式静态test |
| 213 | [`213-contract_export_blindspot_2026-12-01.md`](213-contract_export_blindspot_2026-12-01.md) | **镜像闸为什么抓不到手抄**：`app.js` 的 `UV_GATE_ISLAND=200` / 裸 `80000` / `60` 一路绿，根因是生成件**没导出**这三个值（前端无从 import）+ 守卫按固定名字 |
| 214 | [`214-reports_disk_cleanup_2026-12-02.md`](214-reports_disk_cleanup_2026-12-02.md) | **reports/ 盘上清理账（1.44GB→604MB）**：删零引用 `.blend1` 162MB、删**已合成**的 5 组帧序列 200.8MB、ARP/graft 四个大件 417MB 迁 `legacy/ |
| 216 | [`216-reports_residual_png_cleanup_2026-12-02.md`](216-reports_residual_png_cleanup_2026-12-02.md) | **214 的续片：残余散图清理（604→599 MB）**。删根级 11-29 试验日调试 PNG ×24（15.2 MB，逐张查未跟踪+manifest 零命中+全仓零引用）；**「零引用≠可删」两条实证**——`s |
| 217 | [`217-readout_path_relative_2026-12-02.md`](217-readout_path_relative_2026-12-02.md) | **读数路径口径切换**：writer 全量改 `repo_rel`（含 `seam_slip` 漏掉的 else 分支、Blender 侧 `bpy.data.filepath`、`_resolve_ptr` 连预哈希 |
| 221 | [`221-cdp_harness_extraction_2026-12-02.md`](221-cdp_harness_extraction_2026-12-02.md) | **213 §六 欠片落地：13 份 CDP 样板抽 `_rigcheck/tools/viewer/cdp_harness.py`**（2,861→1,924 行，净 −765）。**「同构度已实测：差异只有 timeout/window」被证 |
| 222 | [`222-g1_inspection_bottleneck_and_g1gate_2026-12-02.md`](222-g1_inspection_bottleneck_and_g1gate_2026-12-02.md) | 白模检测链三路证据盘点（工具/台账/实测）定六瓶颈落三条：P0 并内核（并查集/OBJ 解析/量化键收单源，两件真树位级回归）、P2 判据单源（`S3_*` 常量进 rigcheck_util，数值逐字不变）、P1 新增 |
| 224 | [`224-official_outfit_naming_2026-12-02.md`](224-official_outfit_naming_2026-12-02.md) | 联网核官方服饰名 + 逐套看仓库立绘，丛雨四套里**三套对上官方**（神刀服/校服/居家服≈睡衣），唯独主指针「和服」对不上官方任何名字（官方列表无「和服」词）；且上轮「常服=和服旧名」的定案**存疑**——官方「常服」 |
| 300 | [`300-matsuri_rigify_trial_2026-11-27.md`](300-matsuri_rigify_trial_2026-11-27.md) | 茉子 Rigify 绑骨三版摆位对照（T-pose / 整转 / 逐骨摆位） |
| 400 | [`400-honami_obj_health_2026-11-28.md`](400-honami_obj_health_2026-11-28.md) | 芳乃 v1–v4 智能网格 OBJ 体检（输出端没焊接） |
| 401 | [`401-honami_noweights_misjudge_2026-11-28.md`](401-honami_noweights_misjudge_2026-11-28.md) | 芳乃 BLOCKED 冤案：无权重顶点误判 + 重导 GLB 必复刻导出参数 |
| 402 | [`402-fangnai_walk_dynamic_2026-11-28.md`](402-fangnai_walk_dynamic_2026-11-28.md) | 芳乃 walk 动画引擎侧观感验证（Godot headless，两坑） |
| 403 | [`403-tripo-rework-ledger.md`](403-tripo-rework-ledger.md) | Tripo 返工账 + openagi UV 岛并查集拆件算法（已复刻进 bmesh） |
| 404 | [`404-fangnai_texture_trials_2026-11-28.md`](404-fangnai_texture_trials_2026-11-28.md) | 芳乃贴图试验：反投不适用（碎岛）+「跑前先写前提假设」的预检教训 |
| 405 | [`405-fangnai_texture_figurine_pipeline.md`](405-fangnai_texture_figurine_pipeline.md) | 芳乃贴图手办图流水线（S5）：输入图标准 + 四视图像素对齐 |
| 500 | [`500-koharu_rigify_delivery_2026-11-28.md`](500-koharu_rigify_delivery_2026-11-28.md) | 小春绑骨交付实测：5.2 metarig 无 neck/head + 链式摆位 + 删 face 子树 |
| 502 | [`502-koharu_refit_aposeless_2026-11-28.md`](502-koharu_refit_aposeless_2026-11-28.md) | 换 T 姿参考图重生成补缺件（提示词两坑 + 重绑待拍板） |
| 503 | [`503-koharu_frame_mismatch_2026-11-29.md`](503-koharu_frame_mismatch_2026-11-29.md) | 小春指针件网格相对骨架差一个反射（已修复并提升进交付件） |
| 504 | [`504-fangnai_leg_rig_2026-11-29.md`](504-fangnai_leg_rig_2026-11-29.md) | 芳乃骨架左右标注不一致的根因（几何非命名）与腿骨重摆（已修并提升） |
| 505 | [`505-fangnai_anim_tear_trials_2026-11-29.md`](505-fangnai_anim_tear_trials_2026-11-29.md) | 芳乃剩余动作超线边归因 + 四组修法全部否决（留证，不提升） |
| 506 | [`506-anim_defect_viewer_2026-11-29.md`](506-anim_defect_viewer_2026-11-29.md) | 动作撕裂在资产控制台里看得见（`anim/anim_defect_export.py` + viewer 接线） |
