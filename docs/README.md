# docs/ — 项目知识库（所有经验都在这）

`AGENTS.md` 在根目录（入口/宪法，工具默认读根）。**这里收全部经验类文档**：标准、调研、试验决策记录、逐资产验收报告。
资产自己的 `说明.md` 留在各资产目录（目录摘要 + 指向这里的报告）。

> **2026-11-28 定的规矩**：经验/报告/决策记录一律 `*.md` → `docs/`；
> `_rigcheck/reports/` 只放数据（`*.json` 读数、`*.png` 渲染），不放文档。
> 起因：经验曾经放在 `_rigcheck/reports/*.md`，没人会想到去那里翻，同一条结论被两路各自重验了一遍（0912/0920 那批）。

## 进门顺序（新来的 AI 按这个读）

1. `../AGENTS.md` — 死路表、四条闸门、入场预算、目录约定（**先看这个，别先看代码**）
2. 本文 = 索引
3. [`900-pipeline_overview_2026-11-29.md`](900-pipeline_overview_2026-11-29.md) — **全树总览（30 秒版）**：S0–S6 状态机 + 同构件快车道、什么定死了/什么故意留口、12 资产现状表
4. 按下面「按用途读」跳，不要顺着目录瞎翻

## 每轮注意力预算（2026-11-30）

> 目的不是少读，而是**只加载回答本轮问题所需的最小证据**。先定范围与停止条件，再开工具；
> 读完能答就停，读不完就拆轮，不用整树展开换虚假的完整性。

### 开工卡（对话开头四行，不另建文件）

- **本轮问题**：一句话，只允许一个主问题。
- **覆盖范围**：资产 / 主题域 / 明确不碰的目录或文件。
- **停止条件**：什么证据出现就可以收口；什么情况必须转下一轮。
- **读取预算**：准备读哪几份入口、最多几次检索、是否派子代理。

### 默认预算与超限动作

- **单点查证**：1 份目标文件 + 至多 2 次定向 Grep；超限先确认路径，不扩大成全仓扫描。
- **局部实现/文档修改**：2–3 份文件，每份先读 ≤120 行；超限先读标题/函数边界，再按 offset 补读。
- **跨文件审计**：至多 6 份文件、3 个模块；超过 3 次检索或 3 个模块，交给 Explore/SearchWorkspace 或按模块拆子代理。
- **大文件**：先建标题/符号地图，只读命中段 ±20 行；禁止为了“读全”整份展开，让子代理回传定位，主代理复核关键段。
- **子代理回传**：每次 ≤5 条发现、≤200 字结论、≤8 个 `文件:行` 证据；超量拆任务，不回传原始文件 dump。
- **历史锐评**：先看 `critiques/README.md` 生成块，只查目标轮/目标域；只有写台账时才整份加载 JSON。
- **用户可见更新**：每 2–3 批工具用一句完整话说结论/阻塞；不逐条 narrate 检索过程，最终答复 1–2 句。

### 停止与交接

- **答完即停**：决定性证据已复核，剩余好奇心写进新任务，不塞进本轮。
- **范围漂移即停**：新问题先记下，确认属于下一轮再读，禁止顺手扩树。
- **预算耗尽即停**：汇报「已知 / 未知 / 下一步入口」，不用省略证据换完整感。
- **压缩后续接**：从任务列表、当前 diff、最后一条已复核结论恢复；不重读整份会话记录。
- **锐评不适用“截断发现”**：发现超过预算就拆轮；未分类发现必须保留并声明新域，不能丢掉。

## 全量清单

> 本表是 **`auto:docs-index` 生成块**（2026-12-02 翻方向，ADR-006 选 A）：每篇 docs 的头部四行> （`一句话 / 服役 / 来源 / 状态`）才是人工位，改哪篇只改哪篇；手写这张表会被 `doctor` 拦下。> 头部写法与服役三态见 `_rigcheck/docs_meta.py`，判据与代价见 `docs/decisions/ADR-006`。

<!-- auto:docs-index -->
| 文档 | 是什么 | 服役 | 来源 | 状态 |
|---|---|---|---|---|
| [`001-RIGCHECK.md`](001-RIGCHECK.md) | **闸门手册**：三步用法、判据口径、五条检测、`.blend` vs GLB、`run.py` 各子命令 | 现役 | 本机工具链实测 | 11-28 从 `_rigcheck/README.md` 迁入 |
| [`002-ASSET_STANDARD.md`](002-ASSET_STANDARD.md) | 绑定前口径：面数/骨/面骨比预算硬门槛 + 交换格式取用规则（交换腿默认 OBJ，GLB 验形变交付） | 现役 | 外标+实测+自定 | 11-28 扩 |
| [`003-PIPELINE.md`](003-PIPELINE.md) | **全流程状态机 S0–S6** + 各资产当前阶段 + 推进规则（说明.md 承载阶段指针） | 现役 | 本机实跑汇总 | 11-28 落档 |
| [`004-GEN_SIDE_NOTES.md`](004-GEN_SIDE_NOTES.md) | 生成侧入口实测：输入互斥、ViewType 白名单、多视图限制 | 现役 | 本机调用 WorkBuddy 3D 接口 | 11-28 迁入 |
| [`005-VRM_TUTORIAL_PIPELINE.md`](005-VRM_TUTORIAL_PIPELINE.md) | 柳下书 VRM 教程 0–15 集逐集手法整理 | 现役 | B 站 UP「中二少年柳下书」 | 11-27 落档 |
| [`006-AI_PIPELINE_NOTES.md`](006-AI_PIPELINE_NOTES.md) | 五条 AI 产线调研 + 待验清单 | 证据 | B 站简介+评论区 + openagi 仓库实测 | 11-28 增补 |
| [`007-PAPERS.md`](007-PAPERS.md) | 论文怎么读、读哪几篇、为什么论文给不了 gate 答案 | 现役 | 本机读 PDF | 11-28 迁入 |
| [`008-bl_scripts_audit.md`](008-bl_scripts_audit.md) | `_rigcheck` 脚本盘点：每个探针实际量什么、哪些会骗人 | 现役 | 读码 + 抽查 | 11-27 |
| [`009-topology-wireframe.md`](009-topology-wireframe.md) | 布线/拓扑三层结论 + 2026 面数分流表 | 现役 | B 站多源字幕 | 11-27 落档 |
| [`010-huanmao-crawler-modeling-uv.md`](010-huanmao-crawler-modeling-uv.md) | 虚幻茅场 openagi 工具链 **1/5**：AI 爬虫 + 自研建模工具 + 视图工坊 | 现役 | B 站字幕 + 本机 clone 实查 | 11-28 落档，§8.3 二改 |
| [`011-huanmao-node-workstation-pipeline.md`](011-huanmao-node-workstation-pipeline.md) | **2/5**：可编程节点工作站（把 AI 当函数节点）+ 29 分钟全 AI 建模实录 | 现役 | BV1RJsX6iEpu 字幕 | 11-28 |
| [`012-huanmao-morph-texturelayer-anim.md`](012-huanmao-morph-texturelayer-anim.md) | **3/5**：形态键比例重定向 + 纹理图层/UV 遮罩 + 动画四层 | 现役 | B 站字幕 | 11-28 |
| [`013-huanmao-texcoords-perf.md`](013-huanmao-texcoords-perf.md) | **4/5**：纹理坐标当可编程 2D 画布 + 性能四维 | 现役 | B 站字幕 | 11-28 |
| [`014-huanmao-texture-alignment-ue-deploy.md`](014-huanmao-texture-alignment-ue-deploy.md) | **5/5**：多级多角度正向投射 + 一体/拆解双贴图流程 + UE 模块化拆件绑定 | 现役 | B 站字幕 | 11-28 |
| [`015-vrchat-xiaoke-modeling-tutorial-2026-11-28.md`](015-vrchat-xiaoke-modeling-tutorial-2026-11-28.md) | 外部教程原文落档（yuuki64 小克）：**只存原文不背书判据** | 现役 | 社区专栏（用户粘贴转录） | 11-28 落档 |
| [`016-tool_index_2026-11-29.md`](016-tool_index_2026-11-29.md) | **`_rigcheck/` <!--auto:tool-count-short-->224<!--/auto--> 工具全景索引**：五层分流，每工具一句用途 | 现役 | 全量盘点 | 11-29 |
| [`017-GLOSSARY.md`](017-GLOSSARY.md) | **术语表**：交付指针 vs 阶段指针、闸门 vs gate、两个台账、四个形变数、五种新鲜度、朝向轴 vs 左右 canonical——规范词 + 别名映射（附各词全仓实测次数与复算命令） | 现役 | 本机实测（R7-F17/R21-F7 结清件；2026-12-02 加 §七 R35-F1 消歧） | 12-01 建 / 12-02 补 §七 |
| [`018-novice_3dgen_pipeline_scipop_2026-12-01.md`](018-novice_3dgen_pipeline_scipop_2026-12-01.md) | **新手科普**：一张立绘怎么变成会动的角色——S0~S6 每步防什么坑、哪些回炉哪些能修（不讲工具用法，数字引自本仓实测） | 现役 | 读码汇编（证据全挂 docs） | 12-01 建 |
| [`100-AUTORIG_TRIALS.md`](100-AUTORIG_TRIALS.md) | 自动绑定试验决策记录（Rigify/ARP 对照、「只搬权重回 24 骨」结论） | 现役 | 本机实跑（莲 4 个 Rigify 工程 + ARP 3.78.32） | 11-27 落档 |
| [`101-vrmify_contrast_2026-11-27.md`](101-vrmify_contrast_2026-11-27.md) | VRMify 转存量资产为什么不行 | 现役 | 本机实跑 + 读码 | 11-27 |
| [`102-matsuri_anim_ikfk_2026-11-28.md`](102-matsuri_anim_ikfk_2026-11-28.md) | 茉子 idle/walk 交付 + Rigify IK 吞 FK 键实锤（打键前 IK_FK=1.0） | 现役 | 本机实跑 | 11-28（被 `176-sleeve_welded_shell_2026-11-30.md` 取代，176 为现值） |
| [`103-smart_metarig_trial_2026-11-28.md`](103-smart_metarig_trial_2026-11-28.md) | ARP AI 关节检测自动化 metarig 摆位试点（茉子）+ random_pairs 不可复现 | 现役 | 本机实跑 | 11-28 |
| [`104-appearance_bake_2026-11-28.md`](104-appearance_bake_2026-11-28.md) | 零 UV 生成件底色烘焙管线（S5，丛雨跑通，三坑） | 现役 | 本机实跑 | 11-28 |
| [`105-defect_viewer_2026-11-28.md`](105-defect_viewer_2026-11-28.md) | 缺陷定位工具（defect_export + three 叠加渲染，X光 + 拾取归因） | 证据 | 本机实跑 | 11-28 |
| [`106-view_workshop_trial_2026-11-28.md`](106-view_workshop_trial_2026-11-28.md) | 视图工坊（openagi multiview）落地实测（丛雨 945 岛，回投塌） | 证据 | 本机 controlled browser | 11-28 |
| [`107-genref_prompts_2026-11-28.md`](107-genref_prompts_2026-11-28.md) | 生成侧参考图提示词模板（两口径分治：手办图 vs clean lineart） | 现役 | 读码（未实跑生成） | 11-28 |
| [`108-voxel-chibi-route_2026-11-28.md`](108-voxel-chibi-route_2026-11-28.md) | 体素 Q 版路线实跑（丛雨配色版真跑通）+ 形变闸门对体素风不适用 | 现役 | 本机实跑（Node 24 + Blender 5.2） | 11-28 |
| [`109-voxelize_existing_2026-11-28.md`](109-voxelize_existing_2026-11-28.md) | 存量网面体素化实测（5 档全 PASS）+ 两个硬前提 + 四个坑 | 现役 | 本机实跑（Blender 5.2） | 11-28 |
| [`110-brief_and_shots_2026-11-28.md`](110-brief_and_shots_2026-11-28.md) | `run.py brief`（资产简报，秒级）+ `run.py shots`（标准验收三视图）+ 渲染三坑 | 现役 | 本机实跑 | 11-28 |
| [`111-rigfit_objdiff_docslint_2026-11-28.md`](111-rigfit_objdiff_docslint_2026-11-28.md) | `rigfit`（绑前预检）+ `objdiff`（两版 OBJ Δ表）+ `docslint`（docs 引用检查） | 现役 | 本机实跑 | 11-28 |
| [`112-voxel_three_routes_2026-11-28.md`](112-voxel_three_routes_2026-11-28.md) | 体素化三条路线实测：只有手工逐格码能产出真正的体素角色 | 现役 | 本机实跑（Node 24 + Blender 5.2） | 11-28 |
| [`113-seedsan_baseline_tripo_rig_2026-11-28.md`](113-seedsan_baseline_tripo_rig_2026-11-28.md) | 权威形变基线 Seed-san（探针口径被校准）+ Tripo 自带绑定判词 | 现役 | 本机实跑（Blender 5.2） | 11-28 |
| [`114-fbx_vs_glb_export_2026-11-29.md`](114-fbx_vs_glb_export_2026-11-29.md) | 导出格式选型实测：交付/交换一律 GLB，FBX 只在点名要时导（COPY+embed 旗标） | 现役 | 本机实跑（无头往返） | 11-29 |
| [`115-tripo_fbx_anim_retarget_2026-11-29.md`](115-tripo_fbx_anim_retarget_2026-11-29.md) | Tripo FBX 库存动画重定向（试点→五资产批量），泛化 `rtt_tripo.py` | 现役 | 本机实跑（Blender 5.2.3 无头） | 11-29 |
| [`116-tripo_mesh_redo_line_2026-11-29.md`](116-tripo_mesh_redo_line_2026-11-29.md) | Tripo 网格重做线定调 + 芦花全链试点，当晚五件千恋资产全量入库 | 现役 | 本机实跑（Blender 5.2.3 全链 + deliver） | 11-29 |
| [`117-lian_tripo_rig_retarget_2026-11-29.md`](117-lian_tripo_rig_retarget_2026-11-29.md) | 莲 Tripo 三角面件全链实录：103 碎件剥骨重绑 + 三动作重定向一次跑通 | 现役 | 本机实跑（无头全链） | 11-29 |
| [`118-route_c_unicorn_2026-11-29.md`](118-route_c_unicorn_2026-11-29.md) | 独角兽路线C实录：FBX 底模 + GLB 高模烘焙 → 自家绑骨 → 重定向 | 现役 | 本机实跑 | 11-29 |
| [`119-route_generation_part_policy_2026-11-29.md`](119-route_generation_part_policy_2026-11-29.md) | **生成件处理口径定调（路线总纲）** + §五多变体登记规范；§一按现行口径写 S3.5a 网页 Smart UV（Save → 导出 UV-only 件，skill `s3.5-uv`） | 现役 | 汇总既有实跑（113–118/200/601/603） | 11-29 建，12-04 订正 |
| [`120-isomorphic_redo_sop_2026-11-29.md`](120-isomorphic_redo_sop_2026-11-29.md) | 同构模型重做链 SOP（手抄收敛成公共脚本，人看分叉点显式标出） | 现役 | 本机收敛实跑 | 11-29 |
| [`121-unicorn_ijn_tripo_redo_2026-11-29.md`](121-unicorn_ijn_tripo_redo_2026-11-29.md) | 战舰少女-独角兽 Tripo 重做线（素材盘点只看文件名是盲区的反例） | 现役 | 本机实跑 | 11-29 |
| [`122-shared_pipeline_tools_2026-11-29.md`](122-shared_pipeline_tools_2026-11-29.md) | Tripo 重做线共享管线工具收拢账（第三份 copy 出现即收拢） | 现役 | 本机实跑 | 11-29 |
| [`123-deform_attribution_prior_art_2026-11-29.md`](123-deform_attribution_prior_art_2026-11-29.md) | 形变归因方法的先例普查（是否重复造轮子） | 现役 | 网络检索（arXiv/ACM/教材/插件发布页） | 11-29 |
| [`124-generation_source_naming_2026-11-29.md`](124-generation_source_naming_2026-11-29.md) | 生成件命名规范（目录名写「生成端-版本」）+ 通用驱动 `gen3d_drive.py` | 现役 | 本机实跑（蕾娜/所长混元首版） | 11-29 |
| [`125-facing_axis_2026-11-29.md`](125-facing_axis_2026-11-29.md) | 朝向判据与 front 视图修正（`facing.py` + shots 自动定 front/back/side）+ 八件镜像取证 + R35 复审（本主题墙 8 处「左右互搏」的查清与收口） | 现役 | 本机实跑（Blender 5.2 无头 ×15；R35 复审 8 件指针件 `facing.py` 复跑 + 3 子代理分片） | 11-29 / 12-02 R35 复审收口 |
| [`126-sym_expr_anim_void_2026-11-29.md`](126-sym_expr_anim_void_2026-11-29.md) | sym 交付件表情动画真空（诊断存档，问题已修复，见 `133`/`134`/`135`） | 现役 | 本机实跑（交付 GLB 逐帧） | 11-29 |
| [`127-ref_overlay_2026-11-29.md`](127-ref_overlay_2026-11-29.md) | 设定图叠模型正视图（辅助尺子非闸门）：IoU+分带+手性读数 + 抠像/渲染六坑 + 拒出数守卫 | 现役 | 本机实跑（七件） | 11-29 |
| [`128-hunyuan_single_view_four_2026-11-29.md`](128-hunyuan_single_view_four_2026-11-29.md) | 混元单图版四资产首版对照 + 输入图三条实操 | 现役 | 本机实跑 | 11-29 |
| [`129-rig_mesh_frame_check_2026-11-29.md`](129-rig_mesh_frame_check_2026-11-29.md) | 骨架与网格「相对帧」体检（骨架能自洽地胡说），工具 `asset_rig_frame.py` | 现役 | 本机实跑（无头 ×5） | 11-29 |
| [`130-tripo_rig_verdict_2026-11-29.md`](130-tripo_rig_verdict_2026-11-29.md) | Tripo 自带绑定判词：「不用它的骨，只用它的动」+ `rig_anatomy.py` | 现役 | 本机实跑（无头） | 11-29 |
| [`131-animlib_tripo_stock_2026-11-29.md`](131-animlib_tripo_stock_2026-11-29.md) | Tripo 库存动画抽成资产无关库（3 条）+ 自动映射；每条 clip 单一来源铁律 | 现役 | 本机实跑（无头 ×3 资产） | 11-29 |
| [`132-rig_weight_gate_2026-11-29.md`](132-rig_weight_gate_2026-11-29.md) | 主骨承载进闸门（`glb_gate` 硬判）+ 四次自我打脸实录 | 现役 | 本机实跑（无头 + 纯 Python） | 11-29 |
| [`133-dead_anim_gate_2026-11-29.md`](133-dead_anim_gate_2026-11-29.md) | 4 件交付资产的 retarget 动画是死的（欧拉骨吃四元数键）→ `ANIM_CONSTANT` 闸门 | 现役 | 本机实跑（无头） | 11-29 |
| [`134-dead_anim_fix_2026-11-29.md`](134-dead_anim_fix_2026-11-29.md) | 修掉三件死动画 + 补齐 `131` 库动作 + 真因果（一根不匹配整段降级） | 现役 | 本机实跑（无头） | 11-29 |
| [`135-animfill_two_more_2026-11-29.md`](135-animfill_two_more_2026-11-29.md) | 八件动作面收口（全齐 5 段）+ 两条旧账（rig.animations 漏更 / 有材质零贴图） | 现役 | 本机实跑（无头） | 11-29 |
| [`136-tripo_anim_public_scripts_2026-11-29.md`](136-tripo_anim_public_scripts_2026-11-29.md) | Tripo 线动画公共脚本：9 份手抄收敛成 2 份（sha256 逐字节验等价） | 现役 | 本机实跑（无头 ×9） | 11-29 |
| [`137-dual_vendor_ab_2026-11-29.md`](137-dual_vendor_ab_2026-11-29.md) | 双供应商同角色 A/B（混元 vs Tripo 同口径出表） | 现役 | 本机实跑（obj_peek / glb_uv_peek / glb_gate） | 11-29 |
| [`138-asset_storage_v2_2026-11-29.md`](138-asset_storage_v2_2026-11-29.md) | 资产素材存储 v2：服装层 + 参考图槽位 + refs 登记三层（丛雨试点全槽命中） | 现役 | 本机实跑（丛雨试点 + 回归网 13/13） | 11-29 |
| [`139-route_uv_compare_glb_uv_peek_2026-11-29.md`](139-route_uv_compare_glb_uv_peek_2026-11-29.md) | 两条生成路线的 GLB 侧 UV 对照（新工具 `glb_uv_peek.py`） | 现役 | 本机实跑（纯 Python GLB 解析） | 11-29 |
| [`140-defect_viewer_audit_2026-11-29.md`](140-defect_viewer_audit_2026-11-29.md) | 控制台三教程对照质疑 + 预览器定位与局限性分析 + 两洞修复 | 证据 | 本机实跑 | 11-29 |
| [`141-viewer2_stage_console_2026-11-29.md`](141-viewer2_stage_console_2026-11-29.md) | **控制台 2.0 功能清单与 E5 走查**：单角色阶段控制台 F1–F9；历史匹配热修已由 R13 替代 | 证据 | 布局讨论 + 实走 | 11-30 已实施 |
| [`142-viewer2_impl_plan_2026-11-29.md`](142-viewer2_impl_plan_2026-11-29.md) | **控制台 2.0 施工计划与记录**：E1–E6 环节 + D1–D5 决策点；R13 修复补记 | 证据 | 子代理调研×3 + 汇总 | 11-30 已实施 |
| [`143-distribution_test_2026-11-30.md`](143-distribution_test_2026-11-30.md) | 纯逻辑脚本分发测试（worktree + `python -I` 复现 GBK 恶劣环境），修 6 类可分发性缺陷 | 现役 | worktree 实跑矩阵 | 11-30 |
| [`144-plugin_repos_survey_2026-11-30.md`](144-plugin_repos_survey_2026-11-30.md) | 插件来源普查：哪些插件能 git 拉、哪些只能手装（落盘+sha256 纪律） | 证据 | 本会话实测（git ls-remote） | 11-30 |
| [`145-plugin_concepts_2026-11-30.md`](145-plugin_concepts_2026-11-30.md) | **插件功能概念台账**（两批截图）：四条判定规矩 + 八主题域 20 条概念；★抖骨三测（5.2 注册√/自带 bake 崩；**2 段补骨+软边界：动作 −4~−7%、单骨 292→80.5mm、全局最坏回到基线 139.31、>200 姿态归零**；… | 证据 | 本会话主代理实跑 + 检索 | 11-30 |
| [`146-viewer-codedesign_fix_2026-11-30.md`](146-viewer-codedesign_fix_2026-11-30.md) | **查看器代码设计优化（R13 落地）**：归属/匹配链/gate 单源/探针按骨架名选/富化下沉/前端可重入渲染 + `run.py serve` 与 doctor 契约闸；★否掉「骨名重叠认资产」（八件恒 0.97 无判别力）、★缓存 dict 被 pop → 归属首请求后恒 None | 证据 | 真机起服务 + 匹配链复刻 | 11-30 |
| [`147-py_toolchain_audit_2026-11-30.md`](147-py_toolchain_audit_2026-11-30.md) | **Python 工具链多子代理审计**（编排/服务/探针/台账四片）：P1×5（worst_edges 绕 riglib 硬编码 9mm、anim_rot_probe 裸挂 action 不绑 slot、`gate` 无崩溃护栏、`manifest` 重跑洗 `checks` 节、… | 证据 | 子代理审计 ×4 + 主代理复核 P1 证据 | 11-30 |
| [`148-generation_source_naming_2026-11-30.md`](148-generation_source_naming_2026-11-30.md) | **存储 v3 生成源命名**：`生成源（端-版本）/选项/变体` 三层 + 两条归类规则（同拓扑=一份、出处定生成源vs绑定成品）+ 12 件迁移映射 | 现役 | 本机实跑（12 件搬迁 layout 12/12 PASS） | 11-30 |
| [`149-agents_slim_2026-11-30.md`](149-agents_slim_2026-11-30.md) | **AGENTS.md 瘦身下沉件**：闸门/尺子分类总表（10 项 pass/fail 归属）+ 根文件移出的长证据归档（出库三坑/生成块/overlay 三坑/serve 细节） | 现役 | 对话内锐评落地（未重跑复核，档案性） | 11-30 建 · 12-02 §生成块追加工具计数口径两条 |
| [`150-headless_view_routes_2026-11-30.md`](150-headless_view_routes_2026-11-30.md) | **无头看图三条路由**：单模型走 shots、缺陷走探针、控制台首页只能 CDP（`home_shot.py`，`--screenshot` flag 实测死路）+ 两张首页命名区分 + 立绘启发式归 viewer 勿迁 + 本轮弯路复盘 | 现役 | 本机实跑（CDP 丛雨/莲通过，302 丢参修复双验证） | 11-30 |
| [`151-simulate_new_user_variant_gap_2026-11-30.md`](151-simulate_new_user_variant_gap_2026-11-30.md) | **模拟新用户动线**：素体进门只见数字不见图 = v3 多层 model_dirs 契约断（四处修）；分色图已落地为变体页按需渲（`/api/render-variant` + env.blender 配境指导） | 证据 | 本机实跑（建账→扔件→登记→点渲图全链路 + CDP 点击验证） | 11-30 |
| [`152-viewer_ai_contract_2026-11-30.md`](152-viewer_ai_contract_2026-11-30.md) | **查看器 AI 操作契约**：无障碍审计结论（无 ARIA/键盘/focus）+ 第一轮落地（`contract.json` 清单 84/7/5、姿态与图层进 URL、超线边读数表文本出口、`__V.snapshot()` 快照、静态+运行时双闸门）+ 顺带修掉 TDZ 致 `?asset=` 深链必崩的既有缺陷 | 证据 | 本机实跑（headless Edge CDP 8/8 绿 + 深链截图） | 11-30 |
| [`153-variant_advice_three_2026-11-30.md`](153-variant_advice_three_2026-11-30.md) | **白模建议引擎 + 变体页 3D**：`part_peek` suspect/y_band 组装「送生成端局部重建」建议（119 口径；「四边面→UV拓展」旧分流作废）；`obj_three.py` 纯 Python 出同 schema JSON → 缺陷页渲染器直接渲连通件/可疑件；Δ 件级差值（逐顶点否决） | 现役 | 本机实跑（顶点覆盖对账 + API 四例 + CDP 全动线三截图） | 11-30 |
| [`154-viewer_a11y_2026-11-30.md`](154-viewer_a11y_2026-11-30.md) | **查看器无障碍（第二轮）**：152 §五 五条全落（ARIA 20 条属性、键盘 9 键、focus 陷阱/交还、prefers-reduced-motion、… | 证据 | 本机实跑（headless Edge CDP 13/13 绿） | 11-30 |
| [`155-variant_workspace_redesign_2026-11-30.md`](155-variant_workspace_redesign_2026-11-30.md) | **变体工作区重做（C→A→B）**：白模专用面板（不借形变页 10 开关）、四版同看（单 renderer + scissor 四象限 + 共享相机同步转/缩）、全版矩阵（y_band 五档 × 变体，suspect 占比三色，勾选制废除）；打分=分色可视化不新增指标 | 证据 | 本机实跑（CDP 三截图 + 契约闸 + a11y 13/13） | 11-30 |
| [`156-runtime_dark_failures_2026-11-30.md`](156-runtime_dark_failures_2026-11-30.md) | **运行时暗失败审计 + 后端操作日记**：后端 5 高危假绿灯（旧图/旧读数冒充成功、status 静默 stale、whitelist KeyError）+ 前端选择器漂移/剪贴板假成功；`serve --log` 三层日记（subproc 耗时 rc / 错误原因 / 落盘 reports/serve.log） | 现役 | 本机实跑（重启 serve 三类请求日志齐全） | 11-30 |
| [`157-backup_cleanup_2026-11-30.md`](157-backup_cleanup_2026-11-30.md) | 备份清理（并行会话线，未复核） | 现役 | 待补 | 11-30 |
| [`158-render_landing_single_source_2026-11-30.md`](158-render_landing_single_source_2026-11-30.md) | **渲染落点规范 + 单一事实源**：S0–S6 一阶段一域；`status_scan` 生成 `renders` 清单（role=cover/design_basis 等）下发，封面主图翻成 S1 分色 3D、立绘降角标；S4/S5 只登记既有读数不新渲图 | 证据 | 本机实跑（CDP 两截图 + 契约闸 + 变体回归 PASS） | 11-30 |
| [`159-asset_dimensions_outfit_generation_2026-11-30.md`](159-asset_dimensions_outfit_generation_2026-11-30.md) | **资产次级维度（服装 × 生成源）**：身份三维被压扁成单 dir 的根治——主档仍 12 项，`outfits[]`/`generations[]` 从 refs 与磁盘目录名只读派生；页头两级选择器、角标按服装取图、推测图防串台、变体页按源过滤；… | 证据 | 本机实跑（CDP 八项 PASS + 契约闸 + 变体/渲染清单回归） | 11-30 |
| [`160-viewer_quality_audit_2026-11-30.md`](160-viewer_quality_audit_2026-11-30.md) | **查看器代码质量多子代理审计**：前端 P1–P10（TDZ 温床/`__V` 无契约/单文件 2454 行/状态双源/dispose 手工配对）+ 后端 `mode` 零校验/new-asset 吞错/校验重复；… | 证据 | 本机实跑（py_compile + 临时服务 8199 两条 400 + contract_check 12/12 + a11y 13/13） | 11-30 |
| [`161-parts_tab_merge_2026-11-30.md`](161-parts_tab_merge_2026-11-30.md) | **分件预期并入变体页第五 tab**：阶段轴删独立分件入口（8→7），逐件表搬进变体页并共用 `_vFocus` 选择态与生成源过滤；新增 `vtab` 深链、兼容旧 `?tab=part`；顺手修无图卡片点不开 3D | 证据 | 本机实跑（CDP 第五 tab PASS + 六项回归全绿） | 11-30 |
| [`162-white_model_diagnosis_modes_2026-11-30.md`](162-white_model_diagnosis_modes_2026-11-30.md) | **白模 3D 诊断模式**：两个互斥开关改五种单选（素模/连通块/可疑件/判据分色/高度带）；摘要=身份、图例=颜色语义、指导栏=下一步动作三分；`obj_three` 补 flags/bands 逐顶点数组（零新指标），点件射线拾取联动分件预期 | 证据 | 本机实跑（CDP 模式+点件联动 PASS + 七项回归全绿） | 11-30 |
| [`163-defect_pane_tabs_2026-11-30.md`](163-defect_pane_tabs_2026-11-30.md) | **形变页三 tab（概览 / 3D 定位 / 读数表）**：概览先落地（四卡 + 姿态排行点行进 3D 并聚焦）、数据源按「本资产/其他资产/不可渲染」分组、读数归属提示条三 tab 共用；顺手修 `p.bones[0].bone` 恒 undefined 与 `focusWorst` 0.55×radius 怼脸 | 证据 | 本机实跑（CDP 三 tab 截图 + 契约 12/12 + a11y 13/13） | 11-30 |
| [`164-variant_tabs_config_gate_2026-11-30.md`](164-variant_tabs_config_gate_2026-11-30.md) | **变体页五 tab 配置驱动 + 能力门控**：四处硬编码收成 `V_TAB_SPECS` 一份（DOM/显隐/键盘/深链/门控同源）；不足 2 版禁 4模同框、原因条独立成行；窄屏横滚；顺手修切 tab 不写 URL。GLB 登记口径 2026-12-01 反转见 `704` | 证据 | 本机实跑（CDP 十项 PASS + 八项回归全绿 + 窄屏/门控截图） | 11-30 |
| [`165-uv_hot_spots_2026-11-30.md`](165-uv_hot_spots_2026-11-30.md) | **UV 热区定位**：最糊岛从数字变可点部位——身高带 2D 投影（不叠 3D 避免 GLB/OBJ 串源）+ 点选详情 + 橙色处置栏；镜像体检三种口径实测不成立故放弃；零新指标 | 证据 | 本机实跑（CDP 六项 PASS + 八项回归全绿 + 截图目检） | 11-30 |
| [`166-defect_pane_function_audit_2026-11-30.md`](166-defect_pane_function_audit_2026-11-30.md) | **形变页功能性体检**（不看排版）：同一页两个「超线边总数」（概览 3,431 vs 读数表 7,800，真值 21,292）——探针 `--top-edges/--top-seam` 是 TOP-N 样本却当总数读；`×gate` 用指针件身高而非读数自带 gate（26.6× vs 26.9×）；… | 证据 | 本机实跑（CDP 探针两种读数前后对照 + a11y 13/13 + 契约 13/13） | 11-30 |
| [`167-tab_insights_2026-11-30.md`](167-tab_insights_2026-11-30.md) | **三项补进现有 tab**：预算汇总（同 run.py 口径，指针件非白模）/ 跨关节长壳（bbox 覆盖带数，非重心；实测 3 件）/ 边界边色阶（展示非判据）；无逐顶点 boundary 故不新增 3D 模式 | 证据 | 本机实跑（静态闸门 + CDP 5/5 + 全量回归） | 11-30 |
| [`168-weight_source_ab_2026-11-30.md`](168-weight_source_ab_2026-11-30.md) | **权重源 A/B（骨架固定）**：ARP 权重搬 73 骨 → 峰值 −32% 是假象（超线边 +35%、手指 30 骨 0 权重）；骨热 → 超线边 −11% 但手指弥散 205mm。结论：不换权重源，Rigify 现权重三臂最平衡 | 现役 | 本机实跑（三臂 GLB 探针 + 手指活性判据；基线复现 asset.json 85.98mm） | 11-30 |
| [`169-viewer_split_2026-11-30.md`](169-viewer_split_2026-11-30.md) | **defect_viewer 前端拆分（五批 + 双代理复审）**：3,101 行 app.js → 2,913 行 + util/stage3d/cache/configs/ui 五模块 + viewer.css（index.html 832→286）；准入线=零状态依赖叶子与域内闭环单元；… | 证据 | 本机实跑（五批各带双运行时证据 + css_features 负向自测 + 双审计复测） | 11-30；12-03 修订（补录第六/七批 match.js/uv.js/texture.js + 修正「不再拆」止境判定为「页域可拆、编排总线不可拆」）；12-05 补录第八批 defect_tabs.js、第九批 variant_reads.js、第十批 crit_panel.js |
| [`170-autoskin_core_probe_2026-11-30.md`](170-autoskin_core_probe_2026-11-30.md) | **autoskin_core 接口实测 + 体素法适用性判定**：44 必填参数的 dtype 契约、`set_bind_env` 的 RAM 单位是字节、`auto_iters`/`ghost_cull` 实为 bool；… | 现役 | 本机实跑（`丛雨/.work/asprobe/`）+ whl 元数据与 docstring 逆向 | 11-30 |
| [`171-obj_uv_vs_split_2026-11-30.md`](171-obj_uv_vs_split_2026-11-30.md) | **「缺 UV / 分件」两个假设双双证伪 + 撤回 170 归因**：原版 obj 实测 `vt=0`（真无 UV）、`o=0 g=2` 同名（单件非同件）、852 壳 / 16,239 边界边；加 UV 后数组逐元素相同（UV 不进算法）；… | 现役 | 本机实跑（`丛雨/.work/asprobe/` 四个导出脚本 + 实体化验证） | 11-30 |
| [`172-facing_axis_audit_2026-11-30.md`](172-facing_axis_audit_2026-11-30.md) | **朝向轴审计**：OBJ 导入的 90°X 是导入器默认轴转换（只负责站直）；Tripo 源本身朝 **+X**（obj/fbx 一致，FBX 进来 rot=0 也朝 +X）；六种 forward 实测，`NEGATIVE_X` 一步 = 用户手工 `X=90,Z=−90`；… | 现役 | `facing.py` 批量 + 四向渲图（`.work/arp73/axis_cross/`） | 11-30 定稿 |
| [`173-arp_kimono_hair_failure_2026-11-30.md`](173-arp_kimono_hair_failure_2026-11-30.md) | **ARP 自动权重只适合素体**：用户手工绑的和服件实测，27.1% 顶点离主导骨 >8cm（裙摆挂 `root.x` 最远 238mm、大袖挂 `shoulder` 370mm、长发整片挂 `head.x` 垂到胸下）；抬一边肩 30° 带走 12.5% 网格，其中长发 775 点、裙摆 710 点。… | 现役 | `.work/arp73/arp_bleed.py` / `arp_drag2.py` / `arp_pose_shot.py` | 11-30 |
| [`174-hair_split_rebind_2026-11-30.md`](174-hair_split_rebind_2026-11-30.md) | **长发分件重绑试点**：双马尾 3,217 点原被 head/root/双肩/双腿 6 根骨分食；拆件 + `hair_01/02` 二级骨链（父 `head.x`）+ z 分层权重后，**抬肩 30° 头发位移 0.0000mm（原 775 点跟随 / 121mm）**，… | 现役 | `.work/arp73/hair_rebind.py` / `hair_verify2.py` / `cmp_color.png` | 11-30 |
| [`175-skirt_split_rebind_2026-11-30.md`](175-skirt_split_rebind_2026-11-30.md) | **裙摆分件重绑**：外层百褶 1,224 + 内衬 998 点，原被 `root`/`thigh_twist`/`thigh_stretch` 分食；… | 现役 | `.work/arp73/skirt_rebind.py` / `cmp_skirt2.png` | 11-30 |
| [`176-sleeve_welded_shell_2026-11-30.md`](176-sleeve_welded_shell_2026-11-30.md) | **大袖=焊合壳，只能平滑不能加骨链**：侧向只有 2 个巨壳（1,877 / 1,340 点，z 0.34~1.00），袖片与躯干/长发同壳，「剥壳重绑」无对象；… | 现役 | `.work/arp73/sleeve_follow.py` / `sleeve_valid.py` / `sleeve_fix.py`（MODE=c） | 11-30 |
| [`177-hy31_same_input_multiview_ab_2026-11-30.md`](177-hy31_same_input_multiview_ab_2026-11-30.md) | **同输入图混元 3.1 vs Tripo A/B（剩余 7 角色）**：同一套 T-pose 正/侧/背三视图喂两侧，5/7 件完成（莲/碧蓝独角兽撞每日提交上限 5/5）。… | 现役 | 本机实跑（21 图公网直链 + 3.1 多视图 gen3d_drive + obj_peek/glb_uv_peek）+ 凭据过期只查原 job 不重提交 | 11-30 |
| [`178-arp73_deliver_gate_2026-11-30.md`](178-arp73_deliver_gate_2026-11-30.md) | **c 版推四步闸门 = BLOCKED，三条结构 FAIL 与袖根无关**（原版 GLB 逐字相同）：`upperarm` / `calf` 整族 0 权重不是权重没分，… | 现役 | `.work/arp73/bone_mass.py` / `arm_dom.py` / `who_drives.py`；`run.py deliver --asset ch_congyu_arp73` | 11-30 |
| [`179-jiangu_animate_trial_2026-11-30.md`](179-jiangu_animate_trial_2026-11-30.md) | **简骨 Animate 0.3.0 试装裁定**：装 BLENDER 5.2 可跑、410 骨零未识别；但核心卖点「独立 IK/FK 层」被 84 条 Rigify BBone 驱动硬拒（`independent.py:193`），抽检丛雨/小春读数一致 → 不纳入交付链 | 现役 | 本机实跑（两件副本只读探针 + 注册/优化/建层三探） | 11-30 |
| [`180-hy31_quad_remesh_split_probe_2026-11-30.md`](180-hy31_quad_remesh_split_probe_2026-11-30.md) | **混元 3.1 件到底能不能"拆"**：先记我用的参数（3.1+Normal+PBR+6万面+三视图多视图）。两种"拆分"别混——兄弟 AI 的连通块拆分实测干净（5 块全 1 块/0 边界、UV 零丢失）但没用（94% 主体+2 飘带+2 碎屑）；… | 现役 | 本机实测（Blender 5.2 quadriflow 探针，只读产物 `.work/`）+ 复核兄弟 AI 拆件产物 | 11-30 |
| [`181-ledger_over_count_truth_2026-11-30.md`](181-ledger_over_count_truth_2026-11-30.md) | **台账「超线边」是子集和，8 件实测低报 3.6~16 倍**：口径链三处各砍一刀（`probe_deform` 砍 15 → `manifest` 砍 5 → `status_scan` 求和）把「最坏 5 姿态之和」标成了总数（显示 51,293 / 真值 348,964，6.8×）。… | 证据 | `manifest --backfill-over` 8/8 + `.work/probe_home_over.py` 5/5 + 回归 14/14 / 契约 13/13 / a11y 14/14 | 11-30 |
| [`182-hy31_unicorn_component_bind_2026-12-01.md`](182-hy31_unicorn_component_bind_2026-12-01.md) | **混元独角兽五连通件绑定未过闸**：复用交付 Rigify、OBJ 逐岛热权重 5/5 成功，两条长壳 1,653 点加三级发链、两小块 71 点刚性绑胸，最终未覆盖 0；但 GLB 形变 337/474 超线、最坏 111.08mm（gate 8.83mm），不得替换交付。… | 现役 | `战舰少女-独角兽/.work/hy31_trial/` 脚本、GLB、`reuse_report.json`、`probe.json` | 12-01 |
| [`183-defect_texture_externalize_2026-12-01.md`](183-defect_texture_externalize_2026-12-01.md) | **defect 读数的贴图外置**：工具仓 pack 22.6 MB 里 `reports/` 占 86%，最贵两件是**同一张 4096² JPEG 被 base64 内联两次**（9 MB）→ 改像素写到读数同目录、JSON 只留 `name/w/h/img`，`tex_dims` 改读 w/h，… | 现役 | 本机实跑（契约 13/13 + a11y 退回 HEAD 基线对照证明 2 红与本次无关 + CDP 真浏览器贴图 200/3.35MB） | 12-01 |
| [`184-white_model_intake_checks_2026-12-01.md`](184-white_model_intake_checks_2026-12-01.md) | **白模进门两件新判据**：`obj_facing.py`（无骨架件朝向：矢状面体素镜像 IoU + 峰值/谷值对比度定左右轴，头部/大腿带「前后平侧」投票定符号；… | 现役 | 本机实跑（七件 OBJ 读数 + `--render` 两候选图逐张目检定真值 + `mesh_render` 四视图交叉；读数落 `reports/joint_loops_2026-12-01/`，该机读读数按 `docs/219` 已出库（料不进库）、结论按已转述读——探针可重跑 `python _rigcheck/joint_loops.py <资产>/绑定成品/<指针>.obj --json r.json`） | 12-01 |
| [`185-autorig_paper_landscape_2026-12-01.md`](185-autorig_paper_landscape_2026-12-01.md) | **自动绑定论文调研**：权威路线拆为骨架适配、语义部件、测地/体积权重、附件显式控制四层；连通件只是第一层。采用 Robust Biharmonic/ASMR/Puppeteer/Auto-Connect/HumanRig 的分层思想，先本地做 bone heat vs 表面测地 A/B，不直接引入大模型 | 现役 | 官方论文页 + 工业文档/专利检索（链接见正文） | 12-01 |
| [`186-hy31_geodesic_weight_ab_2026-12-01.md`](186-hy31_geodesic_weight_ab_2026-12-01.md) | **测地权重 A/B**：本地 Dijkstra 表面测地使主体最坏 127.32→102.39mm，证明欧氏抄近路被抑制；但超线边 166,739→292,816，锐化后峰值反弹，局部高度带又误抓袖口。判定：测地只可作部件内部求解器，不能替代身体/裙摆/大袖语义分割 | 现役 | `战舰少女-独角兽/.work/hy31_trial/` 三组脚本与探针 JSON | 12-01 |
| [`187-hy31_bind_lab_fitlimb_smooth_2026-12-01.md`](187-hy31_bind_lab_fitlimb_smooth_2026-12-01.md) | **混元绑定策略实验台**：统一批量跑 14 组候选，收敛出「四肢实测 DEF 配准 + 分岛 heat + 多轮平滑」路线；smooth32 主体超线 168/438、最坏 62.22mm、超线边 48,624，峰值优于 Tripo，但发链 36/36 仍失败且腿骨离体未解。64 次收益趋平，候选停在 32 复核 | 现役 | `python _rigcheck/hy31_bind_lab.py unicorn` + `战舰少女-独角兽/.work/hy31_trial/lab/` | 12-01 |
| [`188-perf_round_status_viewer_2026-12-01.md`](188-perf_round_status_viewer_2026-12-01.md) | **性能轮：大头换了地方**：上一轮子代理报告 15 条全真但逐条改下去只省几毫秒——先纠正量法（`curl` 墙钟含进程启动 ~60ms，`%{time_total}` 才是服务端；handler 合计 ~3ms，`_META_CACHE` 已在），真正能动的是 force 链与空转渲染。… | 证据 | 本机实跑（同进程 A/B 3 轮 + 双端口对照 + WebGL draw 计数器；契约 13/13、a11y 14/14、doctor/viewer_js_syntax 0 失败；test_regression 16/17，1 红是存量 gitignore PNG） | 12-01 |
| [`189-perf_round2_stat_cache_warmup_2026-12-01.md`](189-perf_round2_stat_cache_warmup_2026-12-01.md) | **性能轮②：大头不在上一轮猜的地方**：`scan_tree` 第一名是 `Path.is_dir()` 2,663 次=134ms——`_is_asset_dir` 为问 9 个标记名「在不在」把同一目录 iterdir 18 遍。… | 证据 | 本机实跑（cProfile 调用链归因 + HEAD 源码 exec 基线对照 + 双端口服务逐字节比 + 一 Blender 进程连开 8 件量变换） | 12-01 |
| [`190-hy31_v3_legfit_glb_retarget_2026-12-01.md`](190-hy31_v3_legfit_glb_retarget_2026-12-01.md) | **混元独角兽 v3 腿骨实测与动作重定向**：同名骨从源 GLB 直解世界姿态增量，v2 直接继承旧曲线不可信；v3 将髋/膝/踝/趾改按横截面质心落位，`walk` 超线边 4,599→1,275、侧视腿部不再拧麻花，跨件接缝 0 mm。… | 现役 | `战舰少女-独角兽/.work/hy31_trial/` v3 脚本、GLB、探针、接缝与 pose_render | 12-01 |
| [`191-perf_round3_viewer_probe_2026-12-01.md`](191-perf_round3_viewer_probe_2026-12-01.md) | **性能轮③（查看器/探针 + CLI 链两轮）**：先毙两条——「10MB 首屏」实为零引用外部快照（真实入口 ≈1.5MB，gzip 回环无收益不做）、「reload 加 gate 短路」撞 gate 跟资产走的既定语义。… | 证据 | 工具仓 `6c8e1c8`+`f010140`；contract 13 项 + a11y 14 项 + 真浏览器 A→B→A 零重拉 + Blender A/B 四连 | 12-01 |
| [`192-uv_page_three_questions_2026-12-01.md`](192-uv_page_three_questions_2026-12-01.md) | **UV 检查验证什么：三问拆轨 + 错尺子修正 + UV 页重排**：Tripo 四张 PBR 进 GLB 只剩三张（metallic/roughness 打包同图两通道），「必须应用才能导出」不丢原图、丢的是单通道可调；… | 现役 | 工具仓 `b4b94e3`+`98888f8`+R3；test_image_size 12/12、test_uv_verdict 13/13、uv_hot 6/6、contract 16/16、a11y 13/13、doctor 全绿（2 红为并行会话未登记脚本） | 12-01 |
| [`193-viewer_deform_ui_review_2026-12-01.md`](193-viewer_deform_ui_review_2026-12-01.md) | **形变界面（defect_viewer）可靠性/实用性/易上手三维评估 + 优化**：三子代理（静态审查/契约与上手门槛/浏览器实测）+ 主代理补测。… | 证据 | `_rigcheck/defect_viewer/{app.js,js/util.js,contract.json,viewer.css}`；doctor viewer_js_syntax + contract 13 项 + a11y 14 项全绿、浏览器实测茉子/丛雨冲突态常亮与一键切回生效 | 12-01 |
| [`194-ledger_peak_freeze_sha_2026-12-01.md`](194-ledger_peak_freeze_sha_2026-12-01.md) | **台账显示可靠性三轮：峰值口径 / 冻结指纹 / 报警进界面 / 坏台账连坐 / 锐评台账进控制台**：①`docs/181` 那族只修了边数，**峰值 mm 仍在低报**——`worst` 按 `gt_edge` 排序截断，`worst[0].max_mm` 是「撕边最多姿态的峰值」，… | 证据 | 工具仓 `517185d`+`673f690`+本轮；`test_ledger_metrics.py` 25/25、全套 42 项（1 红为存量 PNG 忽略）、viewer_js_syntax/ai_contract(146 静态)/a11y_contract 全绿 + 运行时 contract 19/19、a11y 13/13 + `home_shot --q` 实测截图 | 12-01 |
| [`195-uv_panel_utility_2026-12-01.md`](195-uv_panel_utility_2026-12-01.md) | **UV 贴图面板实用性普查 + 四处修正**：16 份读数按三问轨量判别力——①方法 16/16 常量、②观感 `BLUR_MAJOR` 零命中、③成本唯一给过行动（莲 103 材质、8192² = 268 MB 显存）。… | 现役 | 工具仓 viewer 侧；doctor 全绿（2 红为并行会话未登记脚本）、uv_hot 6/6（芳乃）、contract 16/16、a11y 13/13、`.work/uv_page_fix_probe.py` 12/12 | 12-01 |
| [`196-critique_viewer_arch_2026-12-01.md`](196-critique_viewer_arch_2026-12-01.md) | **锐评查看器架构**：台账从只读表格升级为「结论账」形态工作区（`sec=crit` 三视图 tab，本轮落地销账队列）；schema 升 2 的留痕/空壳指标设计 + 只读销账（可复制 CLI）+ 契约与 a11y 闸 | 证据 | 本机实跑（迁移自证、双闸、浏览器截图存证） | 12-01 |
| [`197-topbar_outfit_always_visible_2026-12-01.md`](197-topbar_outfit_always_visible_2026-12-01.md) | 顶栏常驻服装徽标 + 双入口同源，单套也显示 | 证据 | 本机实跑 | — |
| [`198-single_source_of_truth_outfit_audit_2026-12-01.md`](198-single_source_of_truth_outfit_audit_2026-12-01.md) | 渲染器不判服装，断链在派生层；补写 primary_outfit + source 标记 | 证据 | 本机实跑 | — |
| [`199-topbar_context_single_source_2026-12-01.md`](199-topbar_context_single_source_2026-12-01.md) | 顶栏资产上下文单一化 + 判定认读数内部 src_name 而非 json 文件名，只做减法 | 证据 | 本机实跑 | — |
| [`200-ch_congyu_refit_trials.md`](200-ch_congyu_refit_trials.md) | 丛雨改判三方向全失败 + 孤岛骨链/中继骨链边际收益 | 证据 | 本机实跑 | 11-27 |
| [`201-congyu_rigify_redo_2026-11-28.md`](201-congyu_rigify_redo_2026-11-28.md) | 丛雨重做绑骨交付（抄模板前量轴向 / FACE_KEEP 对照 / heat 部分无解） | 证据 | 本机实跑 | 11-28 |
| [`202-stage_axis_unlock_text_2026-12-01.md`](202-stage_axis_unlock_text_2026-12-01.md) | 三套阶段定义归一到 skill 决策表 S0–S6，解锁后说这一步能做什么；权威是 skill 不是 docs/018 七站 | 证据 | 本机实跑 | — |
| [`203-inspector_removal_stage_consolidation_2026-12-01.md`](203-inspector_removal_stage_consolidation_2026-12-01.md) | 检查器 100% 复读别处读数 → 整个删除；阶段进度收敛到顶栏看+左栏导航 | 证据 | 本机实跑 | — |
| [`204-s35_bridge_check_2026-12-01.md`](204-s35_bridge_check_2026-12-01.md) | skill 硬规矩不重排编号；三问块是 S5 判据不推翻，补 S3.5 桥接检查 6 项 + 权威源落读数 | 证据 | 本机实跑 | — |
| [`208-refresh_uniformity_state_guard_2026-12-01.md`](208-refresh_uniformity_state_guard_2026-12-01.md) | **刷新不统一审计**：`_uvManual` 被自动退档覆盖不是孤例——两族共 8 处。位置语义状态跨上下文续命（`_vPicked`/`_uvHotSrc` 换资产靠索引不越界静默套新件）；… | 证据 | 静态 node --check + 契约语法校验 | 12-01 建 |
| [`209-front_back_source_of_truth_chain_2026-12-01.md`](209-front_back_source_of_truth_chain_2026-12-01.md) | **前后端事实源传递链审计**：主服装被推导三次，`_refimgs` 不看 `files.primary_outfit` + 前端二次退档 → 实测 5 个资产顶栏「校服/和服/常服」而参考图页显示「默认」。… | 证据 | toollint 静态闸 + 后端函数对拍 | 12-01 建 |
| [`210-texture_review_gap_and_plan_2026-12-01.md`](210-texture_review_gap_and_plan_2026-12-01.md) | **贴图审核现状盘点与落地路线**：判据早写全（A组S3.5人工/B组S5自动），缺的是收编——PBR槽位齐不齐、外链贴图闭合、散图尺寸全无脚本（grep零命中），全压 `S3.5检查.json` 手填。… | 现役 | 三只读子代理并行盘点（脚本/判据/GUI架构） | 12-01 建 |
| [`211-duty_boundary_judgment_tables_2026-12-01.md`](211-duty_boundary_judgment_tables_2026-12-01.md) | **职责边界续审**：处置权重手抄表与 FLAG_SPEC.rank 语义反转、身高带阈值三处各写一份且热区标签按等分错位；前者改从 rank 派生、后者收进 rigcheck_util 单源，toollint 镜像闸扩至 8 项 | 证据 | toollint 8 项镜像 + ES module 权重逐档对拍 + 分档 12 点比对 | 12-01 建 |
| [`212-texture_review_gui_pane_2026-12-01.md`](212-texture_review_gui_pane_2026-12-01.md) | **贴图审核 GUI 面板落地**：`glb_texture_peek.py`+`run.py texture`（第一刀）+ 照UV页抄的贴图页（第二刀，两问：槽位/成本）。7文件落点表 + 三条踩坑（生成式静态testid登记错段/deferred漏加/8123旧后端404）全命中210预警清单。… | 证据 | 本机实跑（doctor全绿 + 8125真浏览器） | 12-01 建 |
| [`213-contract_export_blindspot_2026-12-01.md`](213-contract_export_blindspot_2026-12-01.md) | **镜像闸为什么抓不到手抄**：`app.js` 的 `UV_GATE_ISLAND=200` / 裸 `80000` / `60` 一路绿，根因是生成件**没导出**这三个值（前端无从 import）+ 守卫按固定名字白名单只扫 `configs.js`。… | 证据 | 反证塞回手抄必红 + toollint 12 项绿 + js-syntax 7 源 + 真浏览器 UV 页 238 testid 缺[] | 12-01 建 |
| [`214-reports_disk_cleanup_2026-12-02.md`](214-reports_disk_cleanup_2026-12-02.md) | **reports/ 盘上清理账（1.44GB→604MB）**：删零引用 `.blend1` 162MB、删**已合成**的 5 组帧序列 200.8MB、ARP/graft 四个大件 417MB 迁 `legacy/lian_graft/`（有活读取方，只能迁不能删）。… | 现役 | 逐组同名 gif/mp4 校验 + `graft_summary` 重跑 joint 数一致 + `git ls-files` 509 不变 | 12-02 建 |
| [`215-stale_pointer_switch_2026-12-02.md`](215-stale_pointer_switch_2026-12-02.md) | **过时指针切换轮**：文档悬空引用 11→0（三类分判：改文档 / 改扫描器 / `dangling-ok`）、8 篇死哈希加注、4 个 writer 的 `source` 改仓库相对路径（消费侧兼容老读数）、`$dst` 46MB MMD 安装包移出仓库。… | 现役 | `blender -b` 逐件 sha256 对拍 + `reports/tripo_public_scripts_recheck_2026-12-02.json`（该机读读数按 `docs/219` 已出库（料不进库）、结论按已转述读——复核即把 9 份手抄脚本在对应资产 `.work/tripo_redo/` 重跑一遍，见 `136` §补记）+ `run.py status` red 0 | 12-02 建 |
| [`216-reports_residual_png_cleanup_2026-12-02.md`](216-reports_residual_png_cleanup_2026-12-02.md) | **214 的续片：残余散图清理（604→599 MB）**。删根级 11-29 试验日调试 PNG ×24（15.2 MB，逐张查未跟踪+manifest 零命中+全仓零引用）；**「零引用≠可删」两条实证**——`shots_*` 按命令引用、md5 重复的 uvmap 各有独立 JSON 路径引用。… | 现役 | 逐条引用方回查 + `git status` 删除零改动 | 12-02 建 |
| [`217-readout_path_relative_2026-12-02.md`](217-readout_path_relative_2026-12-02.md) | **读数路径口径切换**：writer 全量改 `repo_rel`（含 `seam_slip` 漏掉的 else 分支、Blender 侧 `bpy.data.filepath`、… | 现役 | 干跑数=独立量数 519、复扫 0；接缝归属 7→7、`assets[].status` 差异 {}、red 0/yellow 16；闸扫描 1.69s | 12-02 建 |
| [`218-reports_root_freeze_and_dedup_speedup_2026-12-02.md`](218-reports_root_freeze_and_dedup_speedup_2026-12-02.md) | 根级 328 件冻结进规则 14；引用扫描组合正则提速；规则 13 双漏检证伪 | 现役 | 本机实跑 | — |
| [`219-reports_ledger_vs_dump_2026-12-02.md`](219-reports_ledger_vs_dump_2026-12-02.md) | 账/料总则：唯一存放处进库、可重跑 dump 出库；跟踪集 262.9→9.0MB，例外点名 R5-F1 | 现役 | 本机实跑 | — |
| [`220-code_design_audit_2026-12-02.md`](220-code_design_audit_2026-12-02.md) | **工具仓代码设计审计**：146 件 / 34.3k 行、142 件平铺无包、118 件自带 `sys.path.insert`、1,043 处 `print` / **0 处 `logging`**、共享报告写入器 0 个——件与件之间靠 stdout 文案认识；… | 现役 | HEAD `a89564e` 静态测量 + `run.py selftest` 9/9 + `toollint/blender-dep：分叉 0 / 未声明 58 / 共 66` | 12-02 建 |
| [`221-cdp_harness_extraction_2026-12-02.md`](221-cdp_harness_extraction_2026-12-02.md) | **213 §六 欠片落地：13 份 CDP 样板抽 `_rigcheck/cdp_harness.py`**（2,861→1,924 行，净 −765）。… | 现役 | 13 份逐份实跑 + 四处漂移旧件对照 + `wc -l` 现测 | 12-02 建 |
| [`222-s3_inspection_bottleneck_and_s3gate_2026-12-02.md`](222-s3_inspection_bottleneck_and_s3gate_2026-12-02.md) | 白模检测链三路证据盘点（工具/台账/实测）定六瓶颈落三条：P0 并内核（并查集/OBJ 解析/量化键收单源，两件真树位级回归）、P2 判据单源（`S3_*` 常量进 rigcheck_util，数值逐字不变）、P1 新增 `run.py s3gate` 一条链总判定（pass/fail 进退出码+JSON；… | 现役 | 并行子代理三路（工具盘点/台账提取/真树实测）+ 位级 `cmp` 回归 ×2 件 + `test_s3gate.py` 8 例 + `selftest` 15/15；工具仓提交 `402068a`（被兄弟会话 add -A 卷入，跨会话混交记账 §五）+ `23c5544` | 12-02 建 · 12-02 二轮补 §四（余项按可行域三分：对照自动化地基已齐、机械收口随时、卡样本缓做）· 12-02 三轮：①已跑，预设证伪（判别器=躯干带误差非整体 back-IoU），见 `docs/223` |
| [`223-white_model_backview_contrast_calibration_2026-12-02.md`](223-white_model_backview_contrast_calibration_2026-12-02.md) | ref_overlay 接入白模 OBJ + `--view back`，茉子 v1–v4 背板标定**证伪预设**：整体 back-IoU 对桥无判别力（0.757 vs 0.768–0.790），… | 现役 | `ref_overlay.py`/`ref_overlay_render.py` 白模接入改造 + 茉子 v1–v4 × {front,back} 八连跑（`.work/backview_cal_20261202/`）+ 零回归对照（茉子交付 GLB 正面改前后判定数字位级同）+ `selftest` 16/16 | 12-02 建 · 12-02 四轮补 §七（跨资产复现：对照带极差 ≤0.016 稳、浮出=0 与历史目检相符、绝对地板被姿势差证伪→判据形态=同批横向比值）· 五轮补 §八（全树对账、manifest ref-view bug 修、丛雨常服死键清理·无头截图纠正初判）· 六轮补 §8.2/8.4（守卫拒真病因=refine_mask 满幅条带伪影·非素材，已修工具守卫拒面 7/44→0）· 判别器口径仍待带**正标签**（已知桥）的第二样本 |
| [`224-official_outfit_naming_2026-12-02.md`](224-official_outfit_naming_2026-12-02.md) | 联网核官方服饰名 + 逐套看仓库立绘，丛雨四套里**三套对上官方**（神刀服/校服/居家服≈睡衣），唯独主指针「和服」对不上官方任何名字（官方列表无「和服」词）；且上轮「常服=和服旧名」的定案**存疑**——官方「常服」是独立一套且「与神刀服相仿（暗色）」，不是粉色和服。 | 现役 | 联网搜狗百科/萌娘百科/vgover/hpoi + 逐套 Read 仓库原始立绘（丛雨四套全看） | 12-02 建 · 丛雨已核、芳乃半核（缺巫女装）、茉子半核（忍者服对上）、小春/芦花/蕾娜未核（搜索限流）· 「和服」这套官方对应**未钉死** |
| [`300-matsuri_rigify_trial_2026-11-27.md`](300-matsuri_rigify_trial_2026-11-27.md) | 茉子 Rigify 绑骨三版摆位对照（T-pose / 整转 / 逐骨摆位） | 证据 | 本机实跑 | 11-27 |
| [`400-honami_obj_health_2026-11-28.md`](400-honami_obj_health_2026-11-28.md) | 芳乃 v1–v4 智能网格 OBJ 体检（输出端没焊接） | 证据 | 本机实跑 | 11-28 |
| [`401-honami_noweights_misjudge_2026-11-28.md`](401-honami_noweights_misjudge_2026-11-28.md) | 芳乃 BLOCKED 冤案：无权重顶点误判 + 重导 GLB 必复刻导出参数 | 证据 | 本机实跑 | 11-28 |
| [`402-fangnai_walk_dynamic_2026-11-28.md`](402-fangnai_walk_dynamic_2026-11-28.md) | 芳乃 walk 动画引擎侧观感验证（Godot headless，两坑） | 证据 | 本机实跑（Godot headless） | 11-28 |
| [`403-tripo-rework-ledger.md`](403-tripo-rework-ledger.md) | Tripo 返工账 + openagi UV 岛并查集拆件算法（已复刻进 bmesh） | 证据 | 本机实战 + 仓库实测 | 11-28 落档 |
| [`404-fangnai_texture_trials_2026-11-28.md`](404-fangnai_texture_trials_2026-11-28.md) | 芳乃贴图试验：反投不适用（碎岛）+「跑前先写前提假设」的预检教训 | 证据 | 本机实跑 | 11-28 |
| [`405-fangnai_texture_figurine_pipeline.md`](405-fangnai_texture_figurine_pipeline.md) | 芳乃贴图手办图流水线（S5）：输入图标准 + 四视图像素对齐 | 证据 | 本机实跑 | 11-28 |
| [`500-koharu_rigify_delivery_2026-11-28.md`](500-koharu_rigify_delivery_2026-11-28.md) | 小春绑骨交付实测：5.2 metarig 无 neck/head + 链式摆位 + 删 face 子树 | 证据 | 本机实跑 | 11-28 |
| [`502-koharu_refit_aposeless_2026-11-28.md`](502-koharu_refit_aposeless_2026-11-28.md) | 换 T 姿参考图重生成补缺件（提示词两坑 + 重绑待拍板） | 证据 | 本机实跑 | 11-28 |
| [`503-koharu_frame_mismatch_2026-11-29.md`](503-koharu_frame_mismatch_2026-11-29.md) | 小春指针件网格相对骨架差一个反射（已修复并提升进交付件） | 证据 | 本机实跑（无头） | 11-29 |
| [`504-fangnai_leg_rig_2026-11-29.md`](504-fangnai_leg_rig_2026-11-29.md) | 芳乃骨架左右标注不一致的根因（几何非命名）与腿骨重摆（已修并提升） | 证据 | 本机实跑（无头） | 11-29 |
| [`505-fangnai_anim_tear_trials_2026-11-29.md`](505-fangnai_anim_tear_trials_2026-11-29.md) | 芳乃剩余动作超线边归因 + 四组修法全部否决（留证，不提升） | 证据 | 本机实跑（无头） | 11-29 |
| [`506-anim_defect_viewer_2026-11-29.md`](506-anim_defect_viewer_2026-11-29.md) | 动作撕裂在资产控制台里看得见（`anim_defect_export.py` + viewer 接线） | 证据 | 本机实跑（无头 + 浏览器） | 11-29 |
| [`600-luhua_obj_health_2026-11-28.md`](600-luhua_obj_health_2026-11-28.md) | 芦花 v1–v4 同批 OBJ 体检（独立复现 400 结论） | 证据 | 本机实跑 | 11-28 |
| [`601-luhua_rig_2026-11-28.md`](601-luhua_rig_2026-11-28.md) | 芦花全管线绑定 + 链密度参数扫描（heat 全零 / GLB 导出坑 / 后台摆姿口径） | 证据 | 本机实跑 | 11-28 |
| [`602-luhua_texture_trials_2026-11-28.md`](602-luhua_texture_trials_2026-11-28.md) | 芦花贴图五版对比 + 岛数 gate 复现 + 第三轮校准推翻第二轮 | 证据 | 本机实跑 | 11-28（当晚三改） |
| [`603-generation_defects_ledger_2026-11-28.md`](603-generation_defects_ledger_2026-11-28.md) | 各角色生成端缺件缺陷台账 +「缺顶点回生成端 / 缺骨走脚本侧」判据 | 证据 | 本机实跑 | 11-28 |
| [`700-lian_triangle_pipeline_review_2026-11-28.md`](700-lian_triangle_pipeline_review_2026-11-28.md) | 莲「三角面原始模型」三件套观感评审（拆分无损，拦路虎是拓扑开洞） | 现役 | 本机实跑（headless EEVEE/Workbench） | 11-28 落档 |
| [`701-lian_route_uv_repaint_experiment_2026-11-28.md`](701-lian_route_uv_repaint_experiment_2026-11-28.md) | 莲三角面 vs 四边面路线：补「UV 重绘」实测 | 现役 | 本会话实测 | A 选项落地见 `702` |
| [`702-lian_atlas_delivery_2026-11-29.md`](702-lian_atlas_delivery_2026-11-29.md) | 莲图集版落地到交付件：103 碎图打包 1 图集，draw call 103→1 | 现役 | 本机实跑（无头） | 11-29 |
| [`703-viewer_probe_wiring_gap_2026-12-01.md`](703-viewer_probe_wiring_gap_2026-12-01.md) | 形变页探针接线缺口：5 条探针×页面接入矩阵 + 「页面绿但不可用」三件实锤 + 台账 R24 落地/收口（接缝真值并进 defect/anim 导出 schema） | 现役 | 双子代理只读审计 + 主代理复算 | 12-01 建 |
| [`704-GLB_variant_check_2026-12-01.md`](704-GLB_variant_check_2026-12-01.md) | **GLB 变体进控制台**：`part_peek`/`obj_three` 纯 stdlib 支持 + `status_scan`/`variant_scan`/`viewer_serve`/变体页接线；百可花 v1/v3/v4 三版 3D/四版同框实测 + 跨源泄漏与取景两修 | 现役 | 本机实跑（8199 GUI 全动线 + 四项回归） | 12-01 建 |
| [`705-genintake_batch_registration_2026-12-01.md`](705-genintake_batch_registration_2026-12-01.md) | **生成批登记一条命令 `run.py genintake`**：14 分入库轮的耗时拆解（~15 条散命令 / 同批文件解析 4~5 遍 / 119 §五 有规范无入口）→ 解包改名（121 防骗名）+ 逐件体检 + 两两 Δ + 刷 status/变体页 + 可贴表收进单进程，零新判据；… | 现役 | 本机实测（同批 zip 端到端 + 上轮值对照） | 12-01 建 |
| [`706-uv_overlap_peek_2026-12-01.md`](706-uv_overlap_peek_2026-12-01.md) | **UV 壳重叠读数试点 `glb_uv_overlap_peek.py`**：真实裁剪面积（非布尔判定）、同材质内分桶、两级尘埃豁免 + 9 例自测；全树 8 件基线 <0.3%、芳乃指针件 7.56% 异常（旧线 2.7% 链上定位）、小春混合绕向 51%、茉子 302 镜像壳；… | 现役 | 本机实测（8 件指针 GLB + 合成自测） | 12-01 建 |
| [`707-part_flag_spec_single_source_2026-12-01.md`](707-part_flag_spec_single_source_2026-12-01.md) | **白模判据分色 ↔ 处置列同源**：旧两套算法（首 token vs 处置优先级）在存量 2,381 件里分叉 363 件（15.2%）；… | 现役 | 本机实测（存量普查 + 10 例一致性 + 镜像闸反向红/绿 + headless 截图） | 12-01 建 |
| [`708-tpose_refimg_success_2026-12-01.md`](708-tpose_refimg_success_2026-12-01.md) | **T-pose 参考图炼图成功配方（芳乃私服）**：A-pose/flat colors 是打回配方（docs/502），改用 `precise T-pose` + 原画风 + 1024² 方版；… | 现役 | 本机实跑（ImageGen 4 张 + 像素水印核查 + 联网对照） | 12-01 建 |
| [`709-mesh_defect_criteria_vs_literature_2026-12-01.md`](709-mesh_defect_criteria_vs_literature_2026-12-01.md) | **缺陷判据的文献口径对照**：非流形/边界/连通块/绕向/体积都有标准定义，但「负体积」漏了闭合前提——存量 637 个负体积件里 632 个（99.2%）是开壳/薄壳，体积符号无意义；`hole_ratio` 是比例代理非拓扑量（标准量是 \( s/b/g \) 与 \( \chi \)）；… | 现役 | 本机实测（存量 41 份 parts.json 普查 + 6 篇文献/手册） | 12-01 建 |
| [`710-refimg_sop_strategy_2026-12-01.md`](710-refimg_sop_strategy_2026-12-01.md) | **立绘→三视图→单图 全过程策略表**：一张表定死 S0-a~f 六步（立绘合规→**一次出三视图**（指令依从性高于逐张炼）→按全白间隙裁图+pad 1024²→**分区核读新规则**（上半身看姿势/袖分离、下半身看裙袜鞋，两段都过才可用）→水印核查→精确 merge 登记）；… | 现役 | 本机实跑（芳乃私服全流程 + 与逐张链式 6 张对照） | 12-01 建 |
| [`711-hunyuan_multiview_gen_success_2026-12-01.md`](711-hunyuan_multiview_gen_success_2026-12-01.md) | **混元系多视图 3D 生成首次跑通**：三视图裁图发布成 sharecode 直链 → front 主图 + right/back 进 `--multi-view`；两版均单 mesh/单峰（无三小人），单图 30 credits、多视图 40 credits（+10）；… | 现役 | 本机实跑（两版对照 + GLB 几何体检 + 并排 viewer） | 12-01 建 |
| [`712-topology_b_chi_readouts_2026-12-01.md`](712-topology_b_chi_readouts_2026-12-01.md) | **边界环 b 与欧拉特征 χ：从读数到判据**（对齐 709 ②）：`part_peek` 加 `boundary_loops`/`chi`/`topo`，合成案例 `two_loops`/`multi_open` 先立；… | 现役 | 本机实测（933 件重跑 + 合成 6 案例 + 4 件渲图 + headless 截图） | 12-01 建 |
| [`713-outfit_local_gen_src_support_2026-12-01.md`](713-outfit_local_gen_src_support_2026-12-01.md) | **服装层内生成源支持（B 方案，多服饰模型归属）**：`status_scan` 三处（_mesh_files 进服装层只收生成源子树 / _has_mesh_dirs 归组键=最后一级生成源 / _dimensions_for 递归扫+outfit 字段+完整路径计数防同名串）+ `app.js`… | 现役 | 本机实跑（合成 fixture + 17 项回归 + dimension_check 9/9 + status.json 12 资产零读数漂移） | 12-01 建 |
| [`714-fbx_vs_obj_whitemesh_equivalence_2026-12-01.md`](714-fbx_vs_obj_whitemesh_equivalence_2026-12-01.md) | **FBX/OBJ 白模等价 + 四版拓扑体检**：FBX 二进制需 Blender 5.2 headless 解析（工具链只认 OBJ/GLB，`part_peek` 遇 FBX 会静默读垃圾）；… | 现役 | 本机实跑（Blender FBX→OBJ ×4 + obj_peek/part_peek ×4 + 灰模三视角目视 ×2 + 接线实跑 + 回归 76 项（75 PASS / 1 既有失败）） | 12-01 建，12-01 补接线 |
| [`715-multi_outfit_breakpoints_2026-12-01.md`](715-multi_outfit_breakpoints_2026-12-01.md) | **多服饰断点矩阵与首轮修复**：同一角色第二套服装进门时，五条链（参考图/叠加、变体读数、状态/闸门、交付、绑定）各自的单服装假设逐条列清。… | 现役 | 本机实跑（`test_ledger_metrics` 全套 + 合成双源夹具） | 12-01 建 |
| [`716-refimg_outfit_crosstalk_2026-12-01.md`](716-refimg_outfit_crosstalk_2026-12-01.md) | **参考图页串素材事故**：主服装在顶层、`refs.outfits` 只登记旁套时，推测图归属只认注册表 → 校服整套图 `outfit=None`；前端按 `outfits.length>1` 判多服装 → 单旁套视图把校服图漏进私服 tab。… | 现役 | 本机实跑（合成夹具 + 芳乃实件 `_refimgs`/`scan_asset`） | 12-01 建 |
| [`717-version_selection_statement_spec_2026-12-01.md`](717-version_selection_statement_spec_2026-12-01.md) | **选版推荐的规范化表述**：现状只有判据（119/148/712）无话术，且「v4 综合最优」踩了 148「不写最优/最终」规矩 → 定为五要素（基准版≠最优 · 判据分级 · 读数带口径 · 留局部重绘出口 · 给可复核命令）+ 可复制模板，私服 v4 填好范例。… | 现役 | 文档规范（无代码改动，沿用 712 边界） | 12-01 建 |
| [`718-deform_metric_blindspot_bend_collision_2026-12-02.md`](718-deform_metric_blindspot_bend_collision_2026-12-02.md) | **形变口径的盲区实测**：我们只有「边长绝对 mm」一条腿，文献（DeePSD）量边长+弯折+穿模。`bend_probe.py` 跑两件交付件 138 姿态：闸门判「通过」的姿态里 **4/26（芳乃）出现 >90° 硬折、… | 现役 | 本机实跑（Blender 无头 ×2 件 + `height_m/gate_mm` 与 `asset.json` 冻结值逐位自检） | 12-02 建 |
| [`719-selfintersection_rest_census_2026-12-02.md`](719-selfintersection_rest_census_2026-12-02.md) | **rest 面-面自交普查**：有效性四条件里 `intersection-free` 从没查过（`709` 当年判「等有实例驱动」，`712` 量出 99.0% 蝴蝶结是同一片布对自己折）→ 补 `selfint_peek.py`；… | 现役 | 43 份普查完（8 交付 GLB + 29 Tripo 源件 + 6 混元），读数落 `reports/part/<资产>/<件名>_selfint.json`：**42/43 有严格穿透**、`≥10mm` 中位 400~472 对；混元 0.2 对/千面 vs Tripo 123（差三个数量级，因混元 `parts=1` 无件可跨）；交付件与生成源同量级 = 加工链不增不减自交；小春交付件 18 对/单壳与 `EMPTY_CHAIN` 同病因 | 12-02 建，普查已收口 |
| [`720-variant_selection_bias_audit_2026-12-02.md`](720-variant_selection_bias_audit_2026-12-02.md) | **选版读数有没有「黑科技」的审计**（用户怀疑 v1/v4 系统性占优）：v 号 = 下载顺序（`_tag_and_stem` 抄文件名尾 `-vN`，一个包出 4 件会命名成 `-v1/-v1_2` 而非 v1..v4）→ 「v1 更好」的来源在生成端；… | 现役 | 五态合成自测 + 12 资产 variant_scan 实跑 | 12-02 建 |
| [`721-face_crosstalk_shell_fragmentation_2026-12-02.md`](721-face_crosstalk_shell_fragmentation_2026-12-02.md) | **脸串色根因 = 生成端碎壳多岛**（茉子休闲服 v3 4K）：单岛分层看似 edge bleed，但 3D 连通壳计数未焊索引口径 1,568（0.1mm 焊后 42 壳）、UV 岛 1,568（焊后 432），脸实为左右两片 + 发际/眼/颊几十三角碎壳与发丝穿插；绿面判别证实碎壳 UV 岛采到毛发色。… | 现役 | `.work/uvfix/` 四脚本 + 2000/800px A/B | 12-02 建 |
| [`722-samecheck_routing_2026-12-02.md`](722-samecheck_routing_2026-12-02.md) | 六包 Tripo PBR 新件与各自指针 GLB 的几何同件检测与分流：`same`/`near` 两件零重绑、四件必须重绑（重绑预算 6→4）；verdict 口径与 `samecheck.py` 复现命令 | 现役 | 本机实跑 | 12-02 建 |
| [`723-uv_check_same_caliber_2026-12-02.md`](723-uv_check_same_caliber_2026-12-02.md) | `uv_peek` rev2 把「已焊件一壳多岛」误判成未焊（v1su 焊后 278 岛/26 壳/dup 0.0% 仍输出「未焊件…重合顶点 0.0%」）；… | 现役 | 本机实跑（茉子六件 UV 包 + 芦花混元 v1 + Blender 焊后对照） | 12-02 建 |
| [`724-pmx_texture_uv_survey_2026-12-02.md`](724-pmx_texture_uv_survey_2026-12-02.md) | 197 个 PMX 中 184 个可读，中位 **25 材质 / 7 张贴图 / 146 个焊后壳 / 421 个 UV 岛**；180/184 件存在多材质共享贴图——PMX 不是「一部件一贴图」，而是「贴图图集 → 多材质 → 更多独立壳」，**54.6% 的壳只有 1 个 UV 岛、中位 2.66 岛/壳**；… | 现役 | `_rigcheck/pmx_peek.py --tex` 扫 `D:\GameDev\【模之屋】泳装-夏装pxm模型合集` 197 件（184 通过）+ 茉子六件 Tripo OBJ 同口径复算；读数 `_rigcheck/reports/legacy/pmx_tex_scan_2026-12-02.json` | 12-02 建 |
| [`725-external_review_R33_2026-12-02.md`](725-external_review_R33_2026-12-02.md) | 一份外部整体锐评（实验强/交付弱/治理反超产能）逐条对账本仓当前状态，事实性断言核对结果与两处当场修复落此。 | 现役 | 用户粘贴的外部锐评全文（2026-12-02），主代理按台账规矩核对后登记 `reports/critique/ledger.json` R33 轮 | 已收口（R33 已入台账；F1/F2 采纳即修，F3~F7 挂起待拍板） |
| [`726-uv_conncomp_trial_2026-12-02.md`](726-uv_conncomp_trial_2026-12-02.md) | 三件茉子 Tripo 源实测「原始索引连通块数 = 原始 UV 岛数」（2,039/2,039、1,408/1,408、1,568/1,568）：碎的第一层原因是白模同坐标重复顶点（28.0–34.3%）；0.1mm 焊后只剩 82/26/42 壳，原 UV 仍 629/278/432 岛；… | 现役 | 本机实跑（茉子私服 v4、休闲 v1su、休闲 v3 4K 的原始/0.1mm 焊后 OBJ + Blender 5.2 `uv_conncomp_probe.py`）；读数 `_rigcheck/reports/uv/千恋万花-常陆茉子/uv_conncomp_2026-12-02.json` | 12-02 建 |
| [`727-uv_generation_design_survey_2026-12-02.md`](727-uv_generation_design_survey_2026-12-02.md) | UV 生成的主线是「chart/seam → parameterization → packing」；AI 生成网格的专用路线正从纯几何启发式转向 **part-based（PartUV）** 与 **agent seam planning（MeshQuery）**，… | 现役 | 联网检索 arXiv / ACM / 项目页（2026-12-02）；具体链接见文末 | 12-02 建，待 A/B 实测回填 |
| [`728-vrm_inject_tool_2026-12-02.md`](728-vrm_inject_tool_2026-12-02.md) | 给已导出的 rigged GLB 纯 Python 注入 `VRMC_vrm` 扩展（52 骨语义映射），不动几何/权重/动画，探针数字逐毫一致。 | 现役 | ADR-001 定调（2026-12-02）S6 垂直样板莲 + 中深度 | 已收口（工具落 `_rigcheck/vrm_inject.py`，莲样板验证通过） |
| [`729-local_retry_evidence_2026-12-02.md`](729-local_retry_evidence_2026-12-02.md) | Tripo 网页版局部重试（`重试选中区域 (x3)`）的窗口语义、下载坑与芳乃私服三组判负实验全量读数；结论只有一条——小件修不了、全选会炸、中等件拆东墙补西墙 | 现役 | 2026-12-01 芳乃私服 v1–v4 现场实测（用户操作 + 本机 `obj_peek`/`part_peek` 复算） | 2026-12-02 自 skill `web-uv-texture.md` 下沉（原文 §局部重试窗口闸门及四个子节） |
| [`730-split_skip_uv_2026-12-02.md`](730-split_skip_uv_2026-12-02.md) | Tripo 网页版 Smart UV 面向单网格；模型拆成多部件后 UV 入口不可用/易灰（用户实测），拆分件直接进贴图；部件拆分只提供「连通域 chart 分解」的部分效果，不等于 UV 坐标/打包，PartUV 与 docs/726 支持这一层区分 | 现役 | 用户 2026-12-02 网页实测 + 联网检索（Tripo 产品文档/评测/更新日志）+ 本仓 docs/726/727/1003 | 12-02 建 |
| [`731-vrm_morph_texture_route_blocked_2026-12-02.md`](731-vrm_morph_texture_route_blocked_2026-12-02.md) | 莲 VRM 样板的「贴图型表情」（ADR-001 定调）实测三条 VRM 原生通道全走不通——碎壳脸无连续眼睑可做几何 morph、单材质碎岛图集无第二格可 UV 平移、材质色绑不改纹理；交付口径收为 humanoid-only（expressions 是 spec 可选段），表情回生成端局部重绘。 | 现役 | ADR-001 定调（2026-12-02）S6 垂直样板莲 · 步骤3/4 实测 | 已收口（步骤4 交付件探针逐毫一致；步骤3 判负留证据，余项开下一轮） |
| [`732-head_part_texture_pilot_2026-12-02.md`](732-head_part_texture_pilot_2026-12-02.md) | 脸糊不是 UV 排布问题，是「碎壳 + 面积等比 + 脸太小」三件事叠加；本轮验证**把头单独成件、单独出图**能把脸的像素预算提上去多少倍，并记录碎片是否仍然致命。 | 现役 | 本项目实测（Tripo Smart UV A/B 导出件 415/283 岛、面积预算表；全库 60 件白模头身分离扫描）+ 联网检索（texel density 口径、Tripo 官方脸部建议） | 12-02 建，**待执行**；**12-02 晚修订**（贴图版实测证伪「脸小=糊」，主判据改写，见 §五） |
| [`733-vrm_engine_test_2026-12-02.md`](733-vrm_engine_test_2026-12-02.md) | 拿 three-vrm（严格 VRM 1.0 引擎实现）无头加载莲 VRM 样板件——旧 `licenseUrl`（0.x 地址）被引擎**抛错拒载**而我们自己的 JSON 自查全绿；改 `vrm_inject.py` 重生成后 E1–E7 全过，humanoid retarget 通道逐骨实测 17/17 跟随。 | 现役 | 本机实跑（`.work/vrm_engine_test/engine_check.mjs`，three-vrm 3.6.1 + three 0.187.0 / Node 24 无头）+ `blender -b` 探针复核 | 已收口（工具已修、件已重生成、指纹已重固化；R33-F3 状态语义仍待用户拍板，本文只给证据） |
| [`734-part_prompt_landscape_2026-12-02.md`](734-part_prompt_landscape_2026-12-02.md) | 分件从来不靠「分件提示词」解决——上游竞品（Charakuru / cxp-character-forge）的做法是参考图阶段就拆成多部位零件、一体生成后按部件分组分别出图；提示词只写全局描述，起作用的是每个部位的前后参考图。 | 现役 | 本机上游 `upstream/Charakuru`（教程 §5）、`upstream/cxp-character-forge`（SKILL + references/component-texturing.md、character-workflow.md）、`upstream/openagi-tutorials`（02/03/05）；联网检索（arXiv 2506.05573 / 2608.20448 / 2212.01558 / 2509.06784 / 2509.08643；Tripo·Meshy·Hunyuan 官方文档） | 12-02 建（12-02 晚修订：补上游竞品一节，原「只查了网络」的窄口径作废） |
| [`735-upstream_inventory_2026-12-02.md`](735-upstream_inventory_2026-12-02.md) | 本库的方法大量来自上游——openagi、Charakuru、cxp-character-forge、virea、voxel-chibi、arknights-console、DeepSeek_Reset 七个项目躺在本机 `upstream/`（已被 .gitignore 整目录排除、不随本库分发）；… | 现役 | 本机 `upstream/` 只读盘点（README/LICENSE/THIRD_PARTY_NOTICES/SKILL）+ `docs/`、`AGENTS.md`、`.agents/skills/` 全树引用统计（grep） | 12-02 建 |
| [`736-eye_pixel_budget_hair_face_split_2026-12-02.md`](736-eye_pixel_budget_hair_face_split_2026-12-02.md) | 茉子实测「脸能看、眼睛糊」（4K 虹膜仅 58×33 px、无高光），但反例**独角兽**同 4K 一次生成、UV 更乱（771 岛）、虹膜像素只多 1.5× 却有渐变+高光+锐利睫毛 → **糊的主因是绘制质量而非像素/UV 布局**；… | 现役 | 本项目实测（新增 `eye_px.py` 虹膜掩膜量像素；`glb_uv_peek` 读两件交付 GLB 的岛数与 texel density；`docs/732` §九 拆头面积账；`docs/727` texel density 等比证据）；上游 `upstream/cxp-character-forge`（自展 UV + 按三角形重心写回 UV）、`upstream/Charakuru`（hair/head 纹理分组） | 12-02 建（晚修订：补独角兽反例一节，§二 目标降级为下限条件） |
| [`737-vrm_browser_gui_face_fix_2026-12-02.md`](737-vrm_browser_gui_face_fix_2026-12-02.md) | 拿真实浏览器（three-vrm 渲染栈）加载莲 VRM 件，抓到无头引擎检查结构性抓不到的朝向缺陷（1.0 约定 +Z、本仓交付件朝 −Z → 默认机位看到后脑勺），`vrm_inject.py` 补根节点 180° 刚性旋转修复；… | 现役 | 本机实跑（`.work/vrm_browser_gui/` 浏览器通道 + `blender -b` 探针复核 + `run.py status` 全树分类） | 已收口（工具已改、件已重生成、test 已钉；台账 R33-F3 销项） |
| [`738-bloat_and_judgment_audit_2026-12-03.md`](738-bloat_and_judgment_audit_2026-12-03.md) | **臃肿在「层」不在「件」**：未归类试验/渲染尾 79 件占 29.8%，E 层存档 35 件永不退役；**「未收编 105」是口径虚高**（22 件本有入口、71 件是命令入口）；**另有一条量不到的结构臃肿：8/8 资产 `绑定成品/` 平铺压着「服装×生成线×版本」三维（107 件）**；… | 现役 | 静态测量（`git ls-files` / AST 行数 / 锚定 grep）+ 实跑（`run.py doctor` 18.4s、`gate .`、`budget .`、`selftest` 20/20、`toollint .`、`docdup`、`docslint`） | 12-03 建 |
| [`739-script_defect_audit_2026-12-03.md`](739-script_defect_audit_2026-12-03.md) | **11 组 / 171 件脚本的代码级审计查出 78 条缺陷，其中 17 条崩溃、19 条假绿、6 条读数错**——且 **52/62（首批口径）逃出全部现有机器闸门**：doctor/toollint/selftest/docslint/docgen/critique-check 同时全绿时这些缺陷照样成立；… | 现役 | 11 个只读子代理分组审 + 主代理逐条独立复算复现（每条带可跑复现）+ `run.py critique .`（0 个问题） | 12-03 建 |
| [`740-dist_deliverable_split_2026-12-04.md`](740-dist_deliverable_split_2026-12-04.md) | dist 仓从「冻结壳」改判为**成品区**——绑定成品字节、权威 `asset.json`、S4–S6 日记三者同址；资源区（assets）禁止再塞成品/状态/交付日记；8 资产日记按阶段无损拆成两本（assets 管 S0–S3.5、dist 管 S4–S6），互设指针，历史小节原文搬移不改写 | 现役 | 用户拍板（「禁止往资源区塞绑定成品」「禁止往 assets 塞状态、日记文件」「把绑定成品放入产物区域」「dist 顶层与资源区层级一致」「说明与 glb 咋处理是最难考虑的」→ AskUserQuestion 选「按阶段拆成两本」）+ 拆书实跑（`run.py selftest` 36/36、`docs_lint` 0 问题、`table` 三根 0 过期、hub `status` 8/8 认「说明.md（成品区）」） | 12-04 建，已执行 |
| [`741-papers_landscape_full_pipeline_2026-12-03.md`](741-papers_landscape_full_pipeline_2026-12-03.md) | 三路并行检索（生成侧 / 绑定动画 / 质检交付）补齐 `007`/`185`/`727` 未覆盖环节的论文对标，含采用边界 | 现役 | arXiv API/页面直取（三路子代理，PDF 逐篇验证 HTTP 200） | 2026-12-03 初版；**数值类对标结论未实测，引用前按硬规矩复核** |
| [`742-repo_ownership_crossmachine_2026-12-04.md`](742-repo_ownership_crossmachine_2026-12-04.md) | 把六仓「哪类子代理该进哪个仓」的职责边界，与「同一批仓如何在多机/多会话之间安全流转」的既有纪律收进一篇——职责靠路径语义划（子代理按任务读对应仓，不改越界仓），… | 现役 | README 六仓表 + `docs/740` 定稿 + `docs/143` 分发测试 + `docs/222/221` 跨会话混交记账 + `docs/189` 同工作区 A/B 纪律；本机六仓 `status --porcelain` 实测（六仓全干净、远端全在） | 12-04 建 |
| [`743-rail_phase_grouping_locked_feedback_2026-12-04.md`](743-rail_phase_grouping_locked_feedback_2026-12-04.md) | rail 八个平级 tab 扫过难辨前后半场、灰牌被原生 `disabled` 吞掉点击零反馈——加「生成侧 S0–S3.5 / 绑定侧 S4–S6」分组标签立分界，灰牌改 `aria-disabled`+`.locked` 门控、点击/回车 toast 出灰因+解锁命令；… | 现役 | 用户锐评对话（2026-12-04，magpie/autoclaw）；`docs/149` §一闸门分类表；`docs/195`/`docs/210` 门控认读数不认指针；`docs/161` 导航收缩先例；`docs/163` 改名+副标题治「看不懂」先例；R12-F2 灰牌带解锁命令决定 | 12-04 建 |
| [`744-defect_dmode_single_choice_dyn_legend_2026-12-04.md`](744-defect_dmode_single_choice_dyn_legend_2026-12-04.md) | 形变页「显示图层」的 `tHeat`/`tComp`/`tSus` 三个复选框争同一个顶点色槽，靠 `applySurface` 的 `sus>comp>heat` 静默优先级——两个亮着只有一个生效（162 在变体页判过的骗人态）；… | 现役 | 用户锐评「渲染勾选项有冲突，要不要页内多 tab 分渲染」→ 锐评定调**不做多 tab**（冲突面只有 3 个开关，tab 是为 3 个开关引入一层导航，且 163 先例治「看不懂」靠显式化不靠再分层）；`docs/162` vMode 单选先例（同库同病同药）；`docs/154` 图例冗余编码原则；`docs/152` AI 操作契约（testid/URL 参数单源清单） | 12-04 建 |
| [`745-defect_toggles_visual_regroup_2026-12-04.md`](745-defect_toggles_visual_regroup_2026-12-04.md) | 744 把着色三选一改单选组后，左栏「显示图层」仍是 11 行平铺（4 radio 一排圆点 + 7 checkbox 混排）——**纯视觉重组，语义/契约零改动**：dmode 四 radio 套分段 pill（radio 视觉隐藏但 DOM/键盘/读屏/checked 全保留，… | 现役 | 用户「继续优化互斥项的 ui 交互，当前左栏 ui 挺复杂」；`docs/744`（dmode 单选组前置决定）；变体页 `#vModes` 分段 pill 既有形态（162，同库复用不发明新控件）；`docs/154` 读屏/键盘契约（radio 原生语义是 a11y 地基，不许为美观牺牲）；用户「不太想建新文档，完善旧文档即可」（746 续记本篇，不另开文档） | 12-04 建；746 同日续记 |
| [`746-读数服装归属单一判据与顶栏收敛.md`](746-读数服装归属单一判据与顶栏收敛.md) | 把 UV/贴图/形变/选版读数在后端统一打上服装水印，前端只按顶栏服装过滤，杜绝开发和服时看到校服的 UV、贴图或姿态数字 | 现役 | 本机实跑（芳乃 31 份 UV 读数 + 3 份面积预算；CDP 1280×900 三套服装切换实测） | 2026-12-04 |
| [`747-ai_defense_words_and_project_scan_2026-12-04.md`](747-ai_defense_words_and_project_scan_2026-12-04.md) | 把联网核对的 AI 写作套路收成一页速查：对冲垫话、预设反差、程度副词、排比与助手残留；用「删掉后句意是否变化」决定去留。回扫本项目全部 `docs/` 与工具/UI 文案：`极其` 1 处（教程引文，保留），`不是…而是…` 类 40 处（29 文件，均带真实对照，保留），未发现需要批量清理的空转防御词。 | 现役 | 2026-12-04 联网检索并逐条核对以下公开清单：[De-AI Writer 中文 AI 腔模式清单](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/de-ai-writer/references/ai-patterns-zh.md)（35 条，含 wiki `Signs of AI writing` 框架）、[AI Pattern Catalog](https://github.com/ananas-agency/ai-pattern-detector/blob/main/skills/ai-pattern-detector/references/patterns.md)（英文模式+严重度）、[No Corrective Contrast Pattern](https://lullabot.github.io/prompt_library/sales-marketing/rules/no-corrective-contrast-pattern)（防御性反差规则+检测正则）、[Stop AI Slop 中文版](https://www.typingmind.com/skills/vincentold-stop-ai-slop-zh)（程度副词/名词化/排比八条）、[中文 AI 味检测规则](https://github.com/guage1029/ai-write-flow/blob/main/skill/references/ai-flavor-patterns.md)（P0/P1/P2 分级）。 | 12-04 建 |
| [`748-uv_readout_three_view_2026-12-04.md`](748-uv_readout_three_view_2026-12-04.md) | 判读页此前只有三问文字 + 7 行读数 + 一张 2D 岛分色图，能定位身体部位的 three 在「变体」页的 OBJ 白模里——两边不同源，得靠人脑把 px/m 对到身体部位。现在判读页直接渲染**当前选中的交付 GLB**，岛分色图当纹理贴上 UV，热区圆点与表行、定位页三向联动。 | 现役 | 读码（`viewer_serve.py` / `js/uv3d.js` / `js/uv.js`）+ 2026-12-04 CDP 1024×768 实跑（芳乃 7 档读数、换件、岛号跳定位） | 12-04 建 |
| [`749-uv_three_fleet_compatibility_2026-12-04.md`](749-uv_three_fleet_compatibility_2026-12-04.md) | 扫描 12 资产在 UV 判读页出 three 视图的四项前置条件，给出可覆盖边界与例外清单 | 现役 | 本机实跑（数据层 12 资产 + CDP 1024×768 五类实机） | 2026-12-04 |
| [`750-glb_to_obj_devlib_2026-12-04.md`](750-glb_to_obj_devlib_2026-12-04.md) | GLB 当场转成 OBJ 供素模判读链消费，撤掉零消费者的 objlib 库存；同内容 no-op 保住下游 mtime 缓存 | 现役 | 本机实跑（Blender 5.2 + glb_uv_peek 读数逐项核对 + mtime 复验） | 2026-12-04 |
| [`751-multipart_part_audit_2026-12-04.md`](751-multipart_part_audit_2026-12-04.md) | 新增 `run.py multipart` 直读 GLB 或 OBJ，一层查格式引用闭合（L0），一层出逐件 UV/岛/贴图/POT/小图/draw call；… | 现役 | 本机实跑（莲两版 GLB + 合成 GLB 回归测试） | 2026-12-04 |
| [`752-产出端写服装归属与存量读数补齐.md`](752-产出端写服装归属与存量读数补齐.md) | 白模靠源路径自带服装层天然收敛，形变/贴图读数的「特殊」是工具落盘时抹掉服装层——给产出端加 outfit 字段并补齐 177 份存量，viewer 不再靠推定 | 现役 | 本机实跑（源码定位 + 177 份存量迁移 + CDP 1280×900 三套服装切换实测） | 2026-12-04 |
| [`753-路径拼接全仓分析.md`](753-路径拼接全仓分析.md) | `reports_root()` 单源建了，但 6 处生产代码仍按 `传入root / "_rigcheck" / "reports"` 拼，主仓根下恰好对、资产根/成品根下静默读空——已实测 magnitude 从 44 份读数掉到 0 | 现役 | 本机实测（3 仓根 × 4 函数落点对比；docs_lint 误报复现） | 2026-12-04（A/B 档已修完，验证见 §5） |
| [`754-uv_fleet_uvmap_backfill_and_hot_facing_boundary_2026-12-04.md`](754-uv_fleet_uvmap_backfill_and_hot_facing_boundary_2026-12-04.md) | 把 docs/749 遗留的 9 条缺图三问件补齐岛分色图（带图率 8/17→15/17），并实测确认热区底图不能盲目补——facing 非 ±Z 的件投影会横轴错位 | 现役 | 本机实跑（9 件补图 + API/three/CDP 验证 + 5 件 facing 判定） | 2026-12-04 |
| [`755-koharu_tripo_split_bind_capability_2026-12-05.md`](755-koharu_tripo_split_bind_capability_2026-12-05.md) | 小春从无手指混元件换 Tripo 拆件——实测源件自带 41 骨已蒙皮但 twist 分权过不了闸；C 路线（sym metarig 模板重绑+手指刚性绑 hand+idle/walk 动画）已落地转正，峰值 124.7mm 逐版改善、walk 缩幅 0.42× 过闸，手指不单独屈伸（稀顶点指壳 heat 盖不住，… | 现役 | 本机实跑（源件骨/网格对齐量测 + 41 骨导出 glb_gate/glb_probe + 73 骨废案 bone_dump 诊断） | 2026-12-05 |
| [`756-viewer_boot_cross_platform_2026-12-05.md`](756-viewer_boot_cross_platform_2026-12-05.md) | 查看器闸门跨平台化——`cdp_harness` 的浏览器路径原为 Windows Edge 绝对路径，非 Windows 机器启动即红；改为四源发现（env > PATH > 安装位 > 可操作报错），补 three vendor 装法（`requirements-ci.txt`，此前仓里零依赖声明）、无 GPU 时的 swiftshader 参数与 vendor 缺失 SKIP 口径；CI 新增真浏览器冒烟 4/4 绿 + 6 个 JS 测试件。 | 现役 | 本机实跑（Linux + chromium 141 + three 0.187.0：`--boot-only` 4/4 绿、回归 156/156、js 单测 6 件全绿） | 2026-12-05 |
| [`757-viewer_contract_fixture_2026-12-05.md`](757-viewer_contract_fixture_2026-12-05.md) | 查看器契约夹具——完整 contract 因 reports/defect 无 poses>0 读数而从未通电（CI 只跑 --boot-only 4 项）；补 2.9KB 合成 defect 读数 + 0.8KB 三问 UV 读数后，形变/UV/贴图/锐评台账四页 24 项在 CI 全绿，零真数据依赖。顺手抓出三处真问题：UV/贴图页查 DOM 与渲染赛跑、端口被占静默连旧服务、同 stem 两行的去重逻辑（非 bug）。 | 现役 | 本机实跑（chromium + 夹具：--boot-only 4/4、--fixture 24/24、回归 160/160）；CI run #7 绿 | 2026-12-05 |
| [`900-pipeline_overview_2026-11-29.md`](900-pipeline_overview_2026-11-29.md) | **全树总览（活文档）**：S0–S6 + 快车道 + 12 资产现状表；重大变化时顺手更新 | 现役 | 机读+手写快照 | 11-29 |
| [`1000-viewer_baseline_chart_2026-12-01.md`](1000-viewer_baseline_chart_2026-12-01.md) | **控制台选版图表**：把「哪版更好」从对话搬回 GUI——`variant_select.py` 从已落 parts 读数聚合 `_selection.json`，viewer 只画候选基准版与五项读数；不新增指标、不说最优 | 现役 | 工具+前端实跑（717 口径） | 12-01 建 |
| [`1001-multi_outfit_delivery_schema_2026-12-01.md`](1001-multi_outfit_delivery_schema_2026-12-01.md) | **多服饰交付 schema**：单 `asset.json` + `files.outfits.<服装>`；顶层 `files` 保留兼容主指针 + `primary_outfit`，每套独立 `checks/known_limits`，状态取最坏；… | 现役 | 本机实跑（58 项台账测试 + deliver 崩溃契约 + status 全树） | 12-01 建 |
| [`1002-unified_dedup_2026-12-01.md`](1002-unified_dedup_2026-12-01.md) | **统一查重**：一条 `run.py dedup` 聚合三层——文件级内容重复（新 `file_dedup.py`，A/B/C/D 分级给去留建议 + 引用检查防误删活证据图、只读不删）+ 文档结论重复（docdup 短语层剔除无中文噪声）+ 接手红旗/悬空引用（读现成 status）；… | 现役 | 本机实跑（全仓 2175 文件 / 16 组 / 67.2MB / A级0组） | 12-01 建，同日补引用检查 |
| [`1003-part_split_bind_guide_2026-12-02.md`](1003-part_split_bind_guide_2026-12-02.md) | **部件拆分篇定调**：拆的正当理由只有材质分区/遮盖与长壳自建骨链两路；拆件操作与「先焊只对未绑件」口径；拆件贴图双刃剑账（单图集定稿）；**拆完绑定按件-骨域对齐分四路**（直接指定/刚性附件/长壳骨链/heat 吸附）；长壳三件套结论（独立壳加链、焊合壳只平滑）；跨壳粘连判据（零容差壳数>件数）；多服饰拆分断点；… | 现役 | 汇总既有实跑（117/119/173–176/182/184/700/712/715/186），数字随文挂证据 | 12-02 建 |
| [`1004-redo_weld_textured_input_2026-12-02.md`](1004-redo_weld_textured_input_2026-12-02.md) | 65 行只删空槽，清材质在 finale 单图集回接；110 Icosphere 崩溃已修+双输入复跑数 | 现役 | 本机实跑 | — |
| [`1005-project_limitations_census_2026-12-02.md`](1005-project_limitations_census_2026-12-02.md) | **项目局限性普查**：六层盘点——验收口径（8/8 峰值是 gate 的 9.3~30.2×、尺子无外部对照系）/ 交付物形态（73 骨同名 5 段、morph=0、7/8 只有 baseColor）/ 产能（4 件新件全卡 S1、… | 现役 | 本机实跑（status + asset.json + glb_gate + ledger.json + reports git） | 12-02 建，同日 §七 根植 |
| [`1006-asset_identification_gaps_2026-12-02.md`](1006-asset_identification_gaps_2026-12-02.md) | **资产识别缺口汇总**（与 1005 分工：1005 答「做不到」，本篇答「认错/认不出」）：A–F 六组 60 条按环节分组——进门归属 / 变体选版 / 指针台账 / 几何朝向判据 / 读数归属与跨资产误读 / 台账文档自身，每条带证据指针与三档状态；… | 现役 | 4 子代理分片检索 docs/ + 台账机读核验（R26-F2/R27-F2=挂起）+ status 实跑 | 12-02 建 |
| [`1007-目视判定执行规范.md`](1007-目视判定执行规范.md) | 目视判定的判据早已清单化、但执行长期自由化——本规范把「AI 渲好标准化对照图、按清单逐项问用户、三态记录、写回台账」定为唯一执行形态，AI 永远不出观感结论，裁定归用户。 | 现役 | 2026-12-03 芳乃生成版审计的改进方案（审计结论：工具侧在几何/字节域密集、在语义/图像域结构性空白，「落盘悬崖」处 AI 只够把用户送到按钮、够读落盘件，够不着浏览器内判断）；执行层雏形来自 S3.5 选版既有的「转述→问用户→记录→写回」模式，本规范将其推广到 S3 白模目检 / S3c 设计级忠实度 / S3.5b·S5 贴图观感三处空白 | 12-03 建 |
| [`1008-oversize_bind_purge_2026-12-03.md`](1008-oversize_bind_purge_2026-12-03.md) | 两个独角兽资产的「绑定成品 + .work」共 2,923.9 MiB / 507 文件被清掉（含一条 1.43M 面的高精度误绑线）；线上 rigcheck-binding 同步清空（95MB→91KB）；… | 现役 | 实跑（全树扫描 + GLB JSON chunk 解析 + `run.py brief` 复核）+ 用户拍板（对旧成品线不挽留） | 12-03 建 |
| [`1009-cdp_harness_usage_2026-12-04.md`](1009-cdp_harness_usage_2026-12-04.md) | `_rigcheck/cdp_harness.py` 是 13 份浏览器验证/出图脚本共用的无头 Edge 样板——本篇是**用法手册**（最小模板、API 五方法、五轴参数差异、视口锁定、ev 三族错误语义、两条会话规则），抽片过程与行数账见 `221`。 | 现役 | 读码（`cdp_harness.py` 235 行 + 13 份调用方逐份核对）+ 2026-12-04 在 1024×768 视口的实跑（截图超限/DOM 空的排查中验证显式锁视口有效） | 12-04 建 |
| **合计** | 224 篇 | 现役 162 · 证据 62 · 归档 0 | 由头部生成 | `python _rigcheck\run.py table --write` |
<!-- src: docs/[0-9]*.md=224 -->
<!-- /auto -->

## 按用途读

- **进门这份资产该长什么样 / 现在处于流程哪一步、下一步是什么** → `002-ASSET_STANDARD.md` + `003-PIPELINE.md`（S0–S6 状态机）；**建全新角色骨架（别手搓 mkdir）** → `run.py new-asset X`（`142` E6，viewer F10）
- **要进引擎/VRM 复用现成动画还缺什么** → `002-ASSET_STANDARD.md` §十（DEF-* 中间件 → 最终产物五步缺口清单，2026-11-28 定调暂不动手）
- **生成侧：文件怎么被 AI 搓出来的 / 拿回来先做什么** → `004-GEN_SIDE_NOTES.md` + `006-AI_PIPELINE_NOTES.md` + `005-VRM_TUTORIAL_PIPELINE.md`；**生成件处理口径总纲（白模定位/四边面/拆件贴图形态/件→骨绑定分路）** → `119-route_generation_part_policy_2026-11-29.md`（结论全部挂 113–118 实跑证据）；**拿回来一批 zip/变体怎么登记进门（一条命令）** → `705-genintake_batch_registration_2026-12-01.md`（`run.py genintake`）；**部件拆分与拆完绑定怎么定（拆的两路理由/贴图单图集/件-骨域四路绑定/长壳三件套/跨壳粘连/过时口径核对）** → `1003-part_split_bind_guide_2026-12-02.md`
- **想换一条「无 UV、零积分、代码生成」的产线（体素/Q 版）/ 想知道体素件为什么过不了形变闸门** → `108-voxel-chibi-route_2026-11-28.md`（实跑数字 + 7 仓库验活 + 三个坑）；**想给已有资产减面降档 / 存量网面体素化** → `109-voxelize_existing_2026-11-28.md`（5 档全 PASS，3 cm 档 89 KB / 2,218 面，两个硬前提 + 四个坑）；**参考图提示词抄哪份、手办图那套该不该用**（生成网格 vs 投影贴图两条口径）→ `107-genref_prompts_2026-11-28.md`
- **柳下书 VRM 教程逐集细看（论文级长文档，15 篇）/ 面数预算怎么定 / 出 VRM 皮套走哪 10 步** → `vrm-tutorial/00-总纲-面数预算与全流程.md`（入口，含面数预算专章+全流程拓扑+逐集「能搬什么」）；逐集手法速查回 `005-VRM_TUTORIAL_PIPELINE.md`
- **布线选型：四边面 vs 三角面 vs 智能拓扑 / 智能拓扑能不能跳过重拓扑** → `009-topology-wireframe.md`（2026 面数分流表）；**拆件加速：按 UV 岛选块（拆头发 15min→1min）** → `403-tripo-rework-ledger.md` §4（UV 岛并查集算法 + bmesh 复刻，已接进 image-to-3d skill 183 行）；**Tripo 角色值不值得跑 / 返工账** → `403-tripo-rework-ledger.md` §1（实战：Tripo 贴图一坨、SP+ARP 权重还得搓、最后买可商用）
- **要照「虚幻茅场 / openagi」那套跑（爬虫→生成→拆件→贴图→动画→UE）** → `010`–`014`（五篇，全部由 B 站字幕整理，逐句原话 + ASR 勘误都标了）；**UV 岛并查集算法实现**看 `403-tripo-rework-ledger.md` §4，**仓库 docs/ 实测结论**看 `006-AI_PIPELINE_NOTES.md` §五；**这五篇怎么落进流程**（哪个阶段翻哪一节、什么条件下才准用）→ `003-PIPELINE.md`「教程 → 阶段分发表」；**他的视图工坊真跑起来值不值**（本地起页面 + 丛雨 945 岛实测：多视图/深度/遮罩可用、回投 52% 塌）→ `106-view_workshop_trial_2026-11-28.md`
- **看 yuuki64 小克那篇 VRChat 教程到底能抄多少** → `015`（原文完整落档，不背书判据）+ `006` 第六条（能搬三条 / 存疑四条，全挂证据）。**不进 `003` 分发表**：它没有新数值判据；结构图 + PS 蒙版对齐那两条搬进 `405`/`106`，Tripo 分件贴图那步先数 UV 岛再决定。
- **智能网格（quad remesh）OBJ 进门** → `400-honami_obj_health_2026-11-28.md`（另见 `600-luhua_obj_health_2026-11-28.md` 的独立复现）；**单图 PBR 路径进门**（obj_peek 三数全 0 免焊）→ `500-koharu_rigify_delivery_2026-11-28.md` §一
- **立绘重出参考图喂生成端补缺件（手指/发丝/眼窝）** → `502-koharu_refit_aposeless_2026-11-28.md`（提示词两坑 + 新旧顶点对比 + 拓扑变了必须重绑）
- **零 UV 单网格先走 S3.5a 网页 Smart UV（Save → 导出 UV-only GLB/OBJ → `uv_peek`/`glb_uv_peek` 过闸）再 S3.5b 贴图；拆分件直接 S3.5b** → 3d-asset-pipeline skill 的 `s3.5-uv` / `s3.5-texture` / `docs/730`；**S5 历史本地取色证据**（岛>200 禁的是采样型取色）→ `404`（反投实测）+ `405`（手办图输入）+ `104`（零 UV 底色烘焙）+ `602`（芦花五版对照）；数岛命令 `uv_peek.py x.obj` / `glb_uv_peek.py x.glb`。
- **判断某个形变超线是绑定问题还是动作问题** → `103` §形变归因（三探针 + 折算标签 + 实测：idle 全安全 / afraid-angry 才崩）；**先查有没有现成做法（指标撞在哪、折算为什么不建议继续投入、临界角怎么用、现成工具能不能替）** → `123-deform_attribution_prior_art_2026-11-29.md`
- **要不要上 autorig / ARP / Rigify** → `100-AUTORIG_TRIALS.md`；绑不动时先看 `200-ch_congyu_refit_trials.md`
- **Rigify metarig 怎么摆不炸（5.2 骨名 / connect chain / 关节反推）** → `500-koharu_rigify_delivery_2026-11-28.md` §二三；**抄模板前量本件轴向（VAST 件每件朝向不同）** → `201-congyu_rigify_redo_2026-11-28.md` §一
- **给 Rigify 骨架打动作键 / 存量 animated.glb 播起来不动** → `102-matsuri_anim_ikfk_2026-11-28.md`（IK_FK=1.0 + GLB 轨道 span 验真）；**动画在引擎里播起来到底真不真（观感验证 + headless 渲帧两坑）** → `402-fangnai_walk_dynamic_2026-11-28.md`
- **heat 全零 / 二级链骨在 GLB 里断成根关节 / neutral_bone** → `601-luhua_rig_2026-11-28.md`（`_rigcheck/rig_fixup.py` 四件套）；**链密度怎么调、参数扫描怎么跑** → 同文档 §方法设计+两轮实测（`sweep_driver.py` 脚手架在资产 `.work/`）
- **heat 部分顶点拿不到权重 / .blend 判 BLOCKED 但 GLB 看着没事** → `201-congyu_rigify_redo_2026-11-28.md` §三（最近骨补权已内联 `.work/rig_congyu_v3.py`；v2 独立脚本 `fix_weights_v2.py` 是错轴版留档）
- **出门前用数字证明没坏** → `001-RIGCHECK.md`（判据、五条检测、`.blend` vs GLB 的坑）+ `_rigcheck/reports/*.json`（读数）
- **同一个词不知道指哪个（交付指针 vs 阶段指针、两个台账、峰值 vs 撕边最多、五种新鲜度）** → `017-GLOSSARY.md`（规范词 + 别名映射，附全仓实测次数与复算命令；历史文档里的别名不批量替换）
- **不知道该用哪个 `_rigcheck` 工具** → `016-tool_index_2026-11-29.md`（<!--auto:tool-count-short-->224<!--/auto--> 个工具五层分流全景表：编排/秒检/探针/渲染/存档）
- **要一张「这套产线现在做不到 / 做不干净 / 挂着没做」的总账（含按杠杆排序）** → `1005-project_limitations_census_2026-12-02.md`
- **要一张「产线在认出/认对资产上认错过什么」的缺口总账（进门归属/变体选版/指针台账/朝向判据/读数归属，含台账识别类挂起清单）** → `1006-asset_identification_gaps_2026-12-02.md`
- **要向人指出「哪里坏了」（超线边/接缝在模型哪个位置、绑了哪根骨）** → `105-defect_viewer_2026-11-28.md`（defect_export 三条命令 + three 叠加页，缺陷审查开 X 光）
- **要改查看器/控制台布局，或问「为什么打开先见全库、白模该看哪页」** → `141-viewer2_stage_console_2026-11-29.md`（阶段页面与红线原则）+ `142-viewer2_impl_plan_2026-11-29.md`（施工记录与 R13 补记）；**当前启动、完整 API 契约与剩余边界** → `105-defect_viewer_2026-11-28.md`；**改前后端契约/读数匹配/探针挑选** → `146-viewer-codedesign_fix_2026-11-30.md`（R13 落地证据）；**变体页四版同看/全版矩阵/白模专用面板** → `155-variant_workspace_redesign_2026-11-30.md`（C→A→B 三条质疑的根治）；**纯 GLB 生成源怎么进变体页/3D 诊断** → `704-GLB_variant_check_2026-12-01.md`（GLB 读取与跨源过滤）；**改封面/各阶段渲染落点/renders 清单** → `158-render_landing_single_source_2026-11-30.md`（一阶段一域 + 单一事实源，封面 3D 主图 + 立绘角标）；**多服装/多生成源串显示、身份维度** → `159-asset_dimensions_outfit_generation_2026-11-30.md`（三层归属 + 两级选择器，台账不炸）；**顶栏/标题行看不见当前服饰、不知道在看哪套衣服** → `197-topbar_outfit_always_visible_2026-12-01.md`（顶栏常驻服装徽标 + 双入口同源，单套也显示）；**多服饰单一事实源稳不稳、哪些预览器自己判服装** → `198-single_source_of_truth_outfit_audit_2026-12-01.md`（渲染器不判服装，断链在派生层；补写 primary_outfit + source 标记）；**阶段轴刷「阶段已解锁」、顺序和 skill 阶段码对不上** → `202-stage_axis_unlock_text_2026-12-01.md`（三套阶段定义归一到 skill 决策表 S0–S6，解锁后说这一步能做什么；权威是 skill 不是 docs/018 七站）；**S3.5 UV 页要不要重构/重排编号、UV 检查是不是只是数字** → `204-s35_bridge_check_2026-12-01.md`（skill 硬规矩不重排编号；三问块是 S5 判据不推翻，补 S3.5 桥接检查 6 项 + 权威源落读数）；**形变页信息叠太多 / 状态写三遍 / 服装在页头 / 「来自 X 不是指针件 X」自相矛盾黄条** → `199-topbar_context_single_source_2026-12-01.md`（顶栏资产上下文单一化 + 判定认读数内部 src_name 而非 json 文件名，只做减法）；**分件为何不再单开阶段入口 / 变体页第五 tab** → `161-parts_tab_merge_2026-11-30.md`（选择态合一 + 深链兼容）；**白模 3D 该诊断什么 / 判据分色 / 点件看判据** → `162-white_model_diagnosis_modes_2026-11-30.md`（五种单选 + 动态指导栏）；**形变页看不懂怎么操作 / 三个 tab 各答什么 / 读数是谁的** → `163-defect_pane_tabs_2026-11-30.md`（概览先落地 + 数据源分组 + 归属黄条）；**tab 要不要塞标题行 / shadow 隔离能不能借 / tab 按能力显隐** → `164-variant_tabs_config_gate_2026-11-30.md`（配置驱动 + 门控 + 横滚，不引 shadow）；**还有啥检查该进 tab / UV 最糊岛在哪怎么办** → `165-uv_hot_spots_2026-11-30.md`（热区身高带投影 + 镜像体检为何放弃）；**UV 页三问各自值不值得看 / 某资产为什么进不去 UV 页 / 热区与分色图谁说了算** → `195-uv_panel_utility_2026-12-01.md`（16 份读数的判别力普查 + 门禁认读数不认阶段）；**锐评台账怎么核销（哪条先做、结清留痕、销账命令）** → `196-critique_viewer_arch_2026-12-01.md`（销账队列视图 + schema 2 留痕，界面只读）；**变体页为何只给表、哪版更好还要问 AI** → `1000-viewer_baseline_chart_2026-12-01.md`（探针落盘候选基准版 + GUI 图表，只画不判）；**检查器这一页还有没有用 / 阶段进度为什么重复四处** → `203-inspector_removal_stage_consolidation_2026-12-01.md`（检查器 100% 复读别处读数 → 整个删除；阶段进度收敛到顶栏看+左栏导航）；**更高效的查重手段 / 同一个文件存了好几份 / 哪份该留 / 文档结论是不是养了两处** → `1002-unified_dedup_2026-12-01.md`（一条 `run.py dedup` 看全三层，A/B/C/D 分级去留，只读不删；docdup 短语层剔除无中文噪声）；**刷新不统一 / 切页切服装后 AI 快照是旧的 / ⟳ 在锐评页点了没反应 / 换资产后拾取件或 UV 热区串到新件** → `208-refresh_uniformity_state_guard_2026-12-01.md`（选择态归属守卫 + emitStateHook 单点汇聚 + 快照补 outfit/gen + critData 随缓存一起失效；扩大搜索续获：服务端 _DIRS/_INTAKE 派生缓存同族失效、index.html 旧阶段码残留、面骨比档位判据双源收进 toollint 六项镜像闸）；**顶栏看「校服」但参考图页显示「默认」那套 / 问前后端职责是否清晰 / 担心事实源在传递过程分裂** → `209-front_back_source_of_truth_chain_2026-12-01.md`（传递链逐跳对拍 + 三处同口径 + 静态闸）；**处置排序不对 / UV 热区身高带标签对不上档位 / 问前端有没有自己算判据** → `211-duty_boundary_judgment_tables_2026-12-01.md`（权重从 FLAG_SPEC.rank 派生 + 身高带三处收敛成单源）；**镜像闸全绿却仍有手抄 / 想给前端加个判据常量** → `213-contract_export_blindspot_2026-12-01.md`（先导出再 import：契约 8→12 项 + 守卫改名字形状与值锁，含反证自测）；**reports 占盘 1.4GB / 帧序列能不能删 / 试验大件放哪 / 子代理报的体积数能信吗** → `214-reports_disk_cleanup_2026-12-02.md`（删零引用 .blend1 + 只删已合成的 5 组帧 + 417MB 迁 legacy，附三条读数证伪）；**公共脚本重跑能不能复现交付件 / 文档里还有多少过时指针 / 死哈希怎么处理** → `215-stale_pointer_switch_2026-12-02.md`（悬空引用 11→0 + 9/9 对拍复验 + 「退役」结论被自己证伪的经过）；**读数里的件路径能不能换机用 / 迁移会不会打脏 mtime 判据** → `217-readout_path_relative_2026-12-02.md`（writer 全量相对化 + `resolve()` 对偶 + 存量 519 处迁移 + 规则 13 闸）；**带贴图件焊接会不会清材质 / 交付 GLB 全白锅在哪** → `1004-redo_weld_textured_input_2026-12-02.md`（65 行只删空槽，清材质在 finale 单图集回接；110 Icosphere 崩溃已修+双输入复跑数）；**图生 3D 后工作区为何炸 / reports 根级还能不能散着放 / dedup 为何慢 / 路径闸报 0 可信吗** → `218-reports_root_freeze_and_dedup_speedup_2026-12-02.md`（根级 328 件冻结进规则 14；引用扫描组合正则提速；规则 13 双漏检证伪）；**什么证据配进 git / reports 又胖了怎么办** → `219-reports_ledger_vs_dump_2026-12-02.md`（账/料总则：唯一存放处进库、可重跑 dump 出库；跟踪集 262.9→9.0MB，例外点名 R5-F1）；**工具仓代码是不是设计过度 / 交付判据为什么吃 stdout / 那批测试有人跑吗** → `220-code_design_audit_2026-12-02.md`（静态水位 + 三条落地 + 两条自我证伪）；**新写浏览器验证脚本样板抄哪份 / 13 份 check 为何各带一份 Edge+CDP 样板 / 文档说差异只有 timeout 够不够** → `221-cdp_harness_extraction_2026-12-02.md`（`cdp_harness.py` 单源 + 差异实为五轴 + 四处数据侧漂移的旧件对照法）
- **查看器审计不要整树展开**：先读 `docs/105` 当前契约与 `docs/146` 的改前/改后证据，再按「[每轮注意力预算](#每轮注意力预算2026-11-30)」分片；大源码交给子代理回传结论与定位，主代理只复核关键链。
- **改 `_rigcheck` 工具代码前先翻债务台账**：`docs/147`（Python 工具链审计：P1×5 + A/B/C 档优化项排序，worst_edges/anim_rot_probe/gate 护栏/manifest checks 保全/目录名校验五处正确性缺口）；改前端先看 `docs/160`。
- **多服饰交付/旁套读数/版本链归属** → `1001-multi_outfit_delivery_schema_2026-12-01.md`（`files.outfits`、`deliver --outfit`、`primary_outfit`）
- **接手资产先看现状（阶段/版本链/known_limits/该读什么/.work 有什么）** → `python _rigcheck\run.py brief . --asset X`；**观感裁定/交付验收要每次一样的图** → `python _rigcheck\run.py shots --glb x.glb`（用法与渲染坑都见 `110`）
- **拿到一个「生成端直出贴图」的分件三角面件，想知道能不能直接交付/能不能绑** → `700-lian_triangle_pipeline_review_2026-11-28.md`（拆分是否无损、贴图是否绕过岛数闸门、开洞/浮空件怎么判、**朝向必须先量**）；**已绑交付件想消除 103 碎图 draw call（货架打包成单图集、不重画不重采样糊点）** → `702-lian_atlas_delivery_2026-11-29.md`（Blender 5.2 四坑 + 与 v1 逐毫对照）
- **生成件绑骨前预检会不会撞墙（面数/面骨比/焊接/UV/材质）** → `python _rigcheck\run.py rigfit x.obj|x.glb`；**两版生成件改了什么** → `objdiff a.obj b.obj`；**多变体逐件体检数字（件清单/健康/高度带/可疑件）** → `part_peek.py x.obj`（`--compare` 出两版 Δ）；**逐件纯色可视化（件切分/跨件错位一眼看）** → `part_color.py`（Blender 渲）；**docs 引用悬空/忘挂索引** → `docslint .`（判据与误报教训见 `111`，part_peek/color 与 §五登记规范见 `119`）
- **要不要换工具/换格式** → `101-vrmify_contrast_2026-11-27.md`、`006-AI_PIPELINE_NOTES.md` 的待验清单
- **看到模之屋/群里的插件：有没有 git 源、能不能钉版本** → `144-plugin_repos_survey_2026-11-30.md`（分流表 + `git ls-remote` 实测 + 落盘纪律）；**这功能是什么机制、该不该搬** → `145-plugin_concepts_2026-11-30.md`（概念台账 + 抖骨/材质传递两条待验）
- **要库存动画（afraid / angry / agree 等 Tripo 库存 clip）** → `_animlib/catalog.md`（索引进库；`clips/` 与 `src/` 里的动画字节与 FBX/GLB 源是**本机本地、不可再生**，换机/重装前先确认整个目录还在盘）；用法与读数见 `131`，提取/应用见 `_rigcheck/animlib_extract.py` / `animlib_apply.py`

## 收录规则

- **经验一律进这里**，包括逐资产的验收报告、试验记录、死路复盘；`_rigcheck/reports/` 只放 json/png。
- **决策不进编号体系**：需要人拍板的事走 [`decisions/`](decisions/README.md)（ADR，有状态 + 验收口径），
  新增一篇就在 `decisions/README.md` 的表里加一行；只有**拍板后的结果**才回到编号文档/资产 `说明.md`。
- 每份新文档落档时在本文件「全量清单」加一行（文档 / 是什么 / 来源 / 状态），并在「按用途读」挂一句。
  **索引行 ≤2 句**（2026-11-30 定）：行内不复制正文细节、坑清单与机器数字，那些只活在文档自身或「按用途读」——
  索引比正文胖 = 每篇文档多一处要同步维护的重复，也是手抄数字漂移的温床。
- 一次性结论若能并进 `AGENTS.md` 就别单开文件；但**只要带数字与复现命令，就值得单开**。
- **每篇必带四行头部元数据**（2026-12-02 定，ADR-006 选 A）：紧跟 H1 写
  `> 一句话：… / > 服役：现役|证据|归档 / > 来源：… / > 状态：…`——**这张表就是由它生成的**
  （`auto:docs-index` 块，跑 `run.py table --write` 刷），手写索引行会被 `docslint` 判红。
  一次性回填与重判服役：`python _rigcheck\docs_meta.py --seed` / `--reclass`（分族表可枚举，机器永不自动判「归档」）。
- **结论必须挂证据**（2026-11-28 三改）：渲染图/读数路径或源码行号，缺证据的判断标「未校准」。
  起因：`602` 曾写「v7 全部对」，用户渲染目检 + 源码复核（低饱和门放行白斑、classify_v 规则咬合）当场推翻——
  没挂证据的文档结论，下一轮就会变成幻觉源头。
- **文件名编号规范**（2026-11-28 二改：两位数顺序编号在并行会话下必撞号——21 号当场撞了一次，
  改**百位分段**，段内留 90 个空号；**2026-12-01 三改**：通用段 100–196 已写满，新增通用方法/工具改走
  `1000–1099`，存量不迁）：
  - `001–099` 核心手册（冻结区，基本不加：001 闸门 / 002 标准 / 003 状态机 / 004+ 生成侧与盘点）；
  - `100–199` **跨资产通用方法试验（冻结区，已用 100–196）**：autorig、AI 摆位、IK-FK 口径…；
  - `1000–1099` **跨资产通用方法/工具续段**（100 段满后新增走这里；段内取最小未用号）。
    `700` 段已混入通用工具件（`703–714`，历史漂移不迁），别再往 700 段新增通用件；
  - `200+` **逐资产试验记录**，每资产一个百位段：丛雨 200、茉子 300、芳乃 400、小春 500、芦花 600，
    莲 700（`700–702` 是莲的资产件，`703+` 为漂移的通用工具件），**新资产从 800 起顺次领段**；段内按时间递增。
  - **新文档选号**：先判类别（手册/通用/某资产），**取该段内最小未用号**——
    「最大号 +1」在并行会话下会各写各的（105 与 116 各自撞成两篇就是这个根因）。
    **严禁与任何现有文件同号（含跨段）**：撞号时 `docs_lint` 直接红，且任何裸引用 `NNN`
    都判歧义（机器检查在 `_rigcheck/docs_lint.py` 的「编号唯一」与「裸编号歧义」两处）。
    日期后缀保留；改名必须全仓改引用（含 `_rigcheck/*.py`）。
