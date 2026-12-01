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

> 索引行只留「是什么」一两句（2026-11-30 定）：行内不复制正文细节、坑清单与机器数字——那些只活在文档自身或「按用途读」。

| 文档 | 是什么 | 来源 | 状态 |
|---|---|---|---|
| [`003-PIPELINE.md`](003-PIPELINE.md) | **全流程状态机 S0–S6** + 各资产当前阶段 + 推进规则（说明.md 承载阶段指针） | 本机实跑汇总 | 11-28 落档 |
| [`001-RIGCHECK.md`](001-RIGCHECK.md) | **闸门手册**：三步用法、判据口径、五条检测、`.blend` vs GLB、`run.py` 各子命令 | 本机工具链实测 | 11-28 从 `_rigcheck/README.md` 迁入 |
| [`002-ASSET_STANDARD.md`](002-ASSET_STANDARD.md) | 绑定前口径：面数/骨/面骨比预算硬门槛 + 交换格式取用规则（交换腿默认 OBJ，GLB 验形变交付） | 外标+实测+自定 | 11-28 扩 |
| [`016-tool_index_2026-11-29.md`](016-tool_index_2026-11-29.md) | **`_rigcheck/` <!--auto:tool-count-short-->131<!--/auto--> 工具全景索引**：五层分流，每工具一句用途 | 全量盘点 | 11-29 |
| [`017-GLOSSARY.md`](017-GLOSSARY.md) | **术语表**：交付指针 vs 阶段指针、闸门 vs gate、两个台账、四个形变数、五种新鲜度——规范词 + 别名映射（附各词全仓实测次数与复算命令） | 本机实测（R7-F17/R21-F7 结清件） | 12-01 建 |
| [`018-novice_3dgen_pipeline_scipop_2026-12-01.md`](018-novice_3dgen_pipeline_scipop_2026-12-01.md) | **新手科普**：一张立绘怎么变成会动的角色——S0~S6 每步防什么坑、哪些回炉哪些能修（不讲工具用法，数字引自本仓实测） | 读码汇编（证据全挂 docs） | 12-01 建 |
| [`100-AUTORIG_TRIALS.md`](100-AUTORIG_TRIALS.md) | 自动绑定试验决策记录（Rigify/ARP 对照、「只搬权重回 24 骨」结论） | 本机实跑（莲 4 个 Rigify 工程 + ARP 3.78.32） | 11-27 落档 |
| [`005-VRM_TUTORIAL_PIPELINE.md`](005-VRM_TUTORIAL_PIPELINE.md) | 柳下书 VRM 教程 0–15 集逐集手法整理 | B 站 UP「中二少年柳下书」 | 11-27 落档 |
| `vrm-tutorial/`（00-总纲 + ep00/03–15 共 15 篇） | VRM 教程论文级长文档：总纲含面数预算专章，逐集「能搬什么」清单；入口 `vrm-tutorial/00-总纲-面数预算与全流程.md` | B 站字幕（挪入自 bili-duty） | 11-28 挪入 |
| [`decisions/`](decisions/README.md) | **决策记录（ADR）**：需要人拍板的事；与编号文档分治（文档管经验，决策管选择） | 本机实跑汇总 | 11-29 建 |
| [`critiques/`](critiques/README.md) | **锐评台账**：锐评结论唯一存放处（八主题域预分类 + 三档 + 落地/证伪留痕），轮次看该页生成块 | 子代理实跑 + 主代理复核 | 11-29 建 |
| [`006-AI_PIPELINE_NOTES.md`](006-AI_PIPELINE_NOTES.md) | 五条 AI 产线调研 + 待验清单 | B 站简介+评论区 + openagi 仓库实测 | 11-28 增补 |
| [`004-GEN_SIDE_NOTES.md`](004-GEN_SIDE_NOTES.md) | 生成侧入口实测：输入互斥、ViewType 白名单、多视图限制 | 本机调用 WorkBuddy 3D 接口 | 11-28 迁入 |
| [`007-PAPERS.md`](007-PAPERS.md) | 论文怎么读、读哪几篇、为什么论文给不了 gate 答案 | 本机读 PDF | 11-28 迁入 |
| [`200-ch_congyu_refit_trials.md`](200-ch_congyu_refit_trials.md) | 丛雨改判三方向全失败 + 孤岛骨链/中继骨链边际收益 | 本机实跑 | 11-27 |
| [`300-matsuri_rigify_trial_2026-11-27.md`](300-matsuri_rigify_trial_2026-11-27.md) | 茉子 Rigify 绑骨三版摆位对照（T-pose / 整转 / 逐骨摆位） | 本机实跑 | 11-27 |
| [`101-vrmify_contrast_2026-11-27.md`](101-vrmify_contrast_2026-11-27.md) | VRMify 转存量资产为什么不行 | 本机实跑 + 读码 | 11-27 |
| [`008-bl_scripts_audit.md`](008-bl_scripts_audit.md) | `_rigcheck` 脚本盘点：每个探针实际量什么、哪些会骗人 | 读码 + 抽查 | 11-27 |
| [`009-topology-wireframe.md`](009-topology-wireframe.md) | 布线/拓扑三层结论 + 2026 面数分流表 | B 站多源字幕 | 11-27 落档 |
| [`403-tripo-rework-ledger.md`](403-tripo-rework-ledger.md) | Tripo 返工账 + openagi UV 岛并查集拆件算法（已复刻进 bmesh） | 本机实战 + 仓库实测 | 11-28 落档 |
| [`400-honami_obj_health_2026-11-28.md`](400-honami_obj_health_2026-11-28.md) | 芳乃 v1–v4 智能网格 OBJ 体检（输出端没焊接） | 本机实跑 | 11-28 |
| [`401-honami_noweights_misjudge_2026-11-28.md`](401-honami_noweights_misjudge_2026-11-28.md) | 芳乃 BLOCKED 冤案：无权重顶点误判 + 重导 GLB 必复刻导出参数 | 本机实跑 | 11-28 |
| [`402-fangnai_walk_dynamic_2026-11-28.md`](402-fangnai_walk_dynamic_2026-11-28.md) | 芳乃 walk 动画引擎侧观感验证（Godot headless，两坑） | 本机实跑（Godot headless） | 11-28 |
| [`404-fangnai_texture_trials_2026-11-28.md`](404-fangnai_texture_trials_2026-11-28.md) | 芳乃贴图试验：反投不适用（碎岛）+「跑前先写前提假设」的预检教训 | 本机实跑 | 11-28 |
| [`405-fangnai_texture_figurine_pipeline.md`](405-fangnai_texture_figurine_pipeline.md) | 芳乃贴图手办图流水线（S5）：输入图标准 + 四视图像素对齐 | 本机实跑 | 11-28 |
| [`600-luhua_obj_health_2026-11-28.md`](600-luhua_obj_health_2026-11-28.md) | 芦花 v1–v4 同批 OBJ 体检（独立复现 400 结论） | 本机实跑 | 11-28 |
| [`502-koharu_refit_aposeless_2026-11-28.md`](502-koharu_refit_aposeless_2026-11-28.md) | 换 T 姿参考图重生成补缺件（提示词两坑 + 重绑待拍板） | 本机实跑 | 11-28 |
| [`500-koharu_rigify_delivery_2026-11-28.md`](500-koharu_rigify_delivery_2026-11-28.md) | 小春绑骨交付实测：5.2 metarig 无 neck/head + 链式摆位 + 删 face 子树 | 本机实跑 | 11-28 |
| [`601-luhua_rig_2026-11-28.md`](601-luhua_rig_2026-11-28.md) | 芦花全管线绑定 + 链密度参数扫描（heat 全零 / GLB 导出坑 / 后台摆姿口径） | 本机实跑 | 11-28 |
| [`602-luhua_texture_trials_2026-11-28.md`](602-luhua_texture_trials_2026-11-28.md) | 芦花贴图五版对比 + 岛数 gate 复现 + 第三轮校准推翻第二轮 | 本机实跑 | 11-28（当晚三改） |
| [`603-generation_defects_ledger_2026-11-28.md`](603-generation_defects_ledger_2026-11-28.md) | 各角色生成端缺件缺陷台账 +「缺顶点回生成端 / 缺骨走脚本侧」判据 | 本机实跑 | 11-28 |
| [`124-generation_source_naming_2026-11-29.md`](124-generation_source_naming_2026-11-29.md) | 生成件命名规范（目录名写「生成端-版本」）+ 通用驱动 `gen3d_drive.py` | 本机实跑（蕾娜/所长混元首版） | 11-29 |
| [`137-dual_vendor_ab_2026-11-29.md`](137-dual_vendor_ab_2026-11-29.md) | 双供应商同角色 A/B（混元 vs Tripo 同口径出表） | 本机实跑（obj_peek / glb_uv_peek / glb_gate） | 11-29 |
| [`138-asset_storage_v2_2026-11-29.md`](138-asset_storage_v2_2026-11-29.md) | 资产素材存储 v2：服装层 + 参考图槽位 + refs 登记三层（丛雨试点全槽命中） | 本机实跑（丛雨试点 + 回归网 13/13） | 11-29 |
| [`148-generation_source_naming_2026-11-30.md`](148-generation_source_naming_2026-11-30.md) | **存储 v3 生成源命名**：`生成源（端-版本）/选项/变体` 三层 + 两条归类规则（同拓扑=一份、出处定生成源vs绑定成品）+ 12 件迁移映射 | 本机实跑（12 件搬迁 layout 12/12 PASS） | 11-30 |
| [`147-py_toolchain_audit_2026-11-30.md`](147-py_toolchain_audit_2026-11-30.md) | **Python 工具链多子代理审计**（编排/服务/探针/台账四片）：P1×5（worst_edges 绕 riglib 硬编码 9mm、anim_rot_probe 裸挂 action 不绑 slot、`gate` 无崩溃护栏、`manifest` 重跑洗 `checks` 节、目录名黑名单 4 拷贝回潮）+ 160 遗留 P8/P9/P10 现状复核；优化项 A/B/C 三档排序 | 子代理审计 ×4 + 主代理复核 P1 证据 | 11-30 |
| [`149-agents_slim_2026-11-30.md`](149-agents_slim_2026-11-30.md) | **AGENTS.md 瘦身下沉件**：闸门/尺子分类总表（10 项 pass/fail 归属）+ 根文件移出的长证据归档（出库三坑/生成块/overlay 三坑/serve 细节） | 对话内锐评落地（未重跑复核，档案性） | 11-30 |
| [`150-headless_view_routes_2026-11-30.md`](150-headless_view_routes_2026-11-30.md) | **无头看图三条路由**：单模型走 shots、缺陷走探针、控制台首页只能 CDP（`home_shot.py`，`--screenshot` flag 实测死路）+ 两张首页命名区分 + 立绘启发式归 viewer 勿迁 + 本轮弯路复盘 | 本机实跑（CDP 丛雨/莲通过，302 丢参修复双验证） | 11-30 |
| [`151-simulate_new_user_variant_gap_2026-11-30.md`](151-simulate_new_user_variant_gap_2026-11-30.md) | **模拟新用户动线**：素体进门只见数字不见图 = v3 多层 model_dirs 契约断（四处修）；分色图已落地为变体页按需渲（`/api/render-variant` + env.blender 配境指导） | 本机实跑（建账→扔件→登记→点渲图全链路 + CDP 点击验证） | 11-30 |
| [`152-viewer_ai_contract_2026-11-30.md`](152-viewer_ai_contract_2026-11-30.md) | **查看器 AI 操作契约**：无障碍审计结论（无 ARIA/键盘/focus）+ 第一轮落地（`contract.json` 清单 84/7/5、姿态与图层进 URL、超线边读数表文本出口、`__V.snapshot()` 快照、静态+运行时双闸门）+ 顺带修掉 TDZ 致 `?asset=` 深链必崩的既有缺陷 | 本机实跑（headless Edge CDP 8/8 绿 + 深链截图） | 11-30 |
| [`153-variant_advice_three_2026-11-30.md`](153-variant_advice_three_2026-11-30.md) | **白模建议引擎 + 变体页 3D**：`part_peek` suspect/y_band 组装「送生成端局部重建」建议（119 口径；「四边面→UV拓展」旧分流作废）；`obj_three.py` 纯 Python 出同 schema JSON → 缺陷页渲染器直接渲连通件/可疑件；Δ 件级差值（逐顶点否决） | 本机实跑（顶点覆盖对账 + API 四例 + CDP 全动线三截图） | 11-30 |
| [`156-runtime_dark_failures_2026-11-30.md`](156-runtime_dark_failures_2026-11-30.md) | **运行时暗失败审计 + 后端操作日记**：后端 5 高危假绿灯（旧图/旧读数冒充成功、status 静默 stale、whitelist KeyError）+ 前端选择器漂移/剪贴板假成功；`serve --log` 三层日记（subproc 耗时 rc / 错误原因 / 落盘 reports/serve.log） | 本机实跑（重启 serve 三类请求日志齐全） | 11-30 |
| [`157-backup_cleanup_2026-11-30.md`](157-backup_cleanup_2026-11-30.md) | 备份清理（并行会话线，未复核） | 待补 | 11-30 |
| [`155-variant_workspace_redesign_2026-11-30.md`](155-variant_workspace_redesign_2026-11-30.md) | **变体工作区重做（C→A→B）**：白模专用面板（不借形变页 10 开关）、四版同看（单 renderer + scissor 四象限 + 共享相机同步转/缩）、全版矩阵（y_band 五档 × 变体，suspect 占比三色，勾选制废除）；打分=分色可视化不新增指标 | 本机实跑（CDP 三截图 + 契约闸 + a11y 13/13） | 11-30 |
| [`154-viewer_a11y_2026-11-30.md`](154-viewer_a11y_2026-11-30.md) | **查看器无障碍（第二轮）**：152 §五 五条全落（ARIA 20 条属性、键盘 9 键、focus 陷阱/交还、prefers-reduced-motion、接缝形状冗余）+ `contract.json` 加 a11y 段 + 静态 `viewer_a11y_contract` 与运行时 `viewer_a11y_check.py` 双闸门（13 项全绿）；数值口径零改动 | 本机实跑（headless Edge CDP 13/13 绿） | 11-30 |
| [`158-render_landing_single_source_2026-11-30.md`](158-render_landing_single_source_2026-11-30.md) | **渲染落点规范 + 单一事实源**：S0–S6 一阶段一域；`status_scan` 生成 `renders` 清单（role=cover/design_basis 等）下发，封面主图翻成 S1 分色 3D、立绘降角标；S4/S5 只登记既有读数不新渲图 | 本机实跑（CDP 两截图 + 契约闸 + 变体回归 PASS） | 11-30 |
| [`159-asset_dimensions_outfit_generation_2026-11-30.md`](159-asset_dimensions_outfit_generation_2026-11-30.md) | **资产次级维度（服装 × 生成源）**：身份三维被压扁成单 dir 的根治——主档仍 12 项，`outfits[]`/`generations[]` 从 refs 与磁盘目录名只读派生；页头两级选择器、角标按服装取图、推测图防串台、变体页按源过滤；生成源扫磁盘（model_dirs 只扫 obj 会漏纯 GLB 源） | 本机实跑（CDP 八项 PASS + 契约闸 + 变体/渲染清单回归） | 11-30 |
| [`160-viewer_quality_audit_2026-11-30.md`](160-viewer_quality_audit_2026-11-30.md) | **查看器代码质量多子代理审计**：前端 P1–P10（TDZ 温床/`__V` 无契约/单文件 2454 行/状态双源/dispose 手工配对）+ 后端 `mode` 零校验/new-asset 吞错/校验重复；R160 已修 3 项（defect mode 白名单、status_refresh 标志、analyze 扩展名白名单）+ 第二轮 js_api 契约（`window.__V` 8 成员/3 全局/16 快照字段，静态+运行时双闸）+ P1 声明集中化 + P6/P7 状态隔离与材质释放 | 本机实跑（py_compile + 临时服务 8199 两条 400 + contract_check 12/12 + a11y 13/13） | 11-30 |
| [`161-parts_tab_merge_2026-11-30.md`](161-parts_tab_merge_2026-11-30.md) | **分件预期并入变体页第五 tab**：阶段轴删独立分件入口（8→7），逐件表搬进变体页并共用 `_vFocus` 选择态与生成源过滤；新增 `vtab` 深链、兼容旧 `?tab=part`；顺手修无图卡片点不开 3D | 本机实跑（CDP 第五 tab PASS + 六项回归全绿） | 11-30 |
| [`163-defect_pane_tabs_2026-11-30.md`](163-defect_pane_tabs_2026-11-30.md) | **形变页三 tab（概览 / 3D 定位 / 读数表）**：概览先落地（四卡 + 姿态排行点行进 3D 并聚焦）、数据源按「本资产/其他资产/不可渲染」分组、读数归属提示条三 tab 共用；顺手修 `p.bones[0].bone` 恒 undefined 与 `focusWorst` 0.55×radius 怼脸 | 本机实跑（CDP 三 tab 截图 + 契约 12/12 + a11y 13/13） | 11-30 |
| [`162-white_model_diagnosis_modes_2026-11-30.md`](162-white_model_diagnosis_modes_2026-11-30.md) | **白模 3D 诊断模式**：两个互斥开关改五种单选（素模/连通块/可疑件/判据分色/高度带）；摘要=身份、图例=颜色语义、指导栏=下一步动作三分；`obj_three` 补 flags/bands 逐顶点数组（零新指标），点件射线拾取联动分件预期 | 本机实跑（CDP 模式+点件联动 PASS + 七项回归全绿） | 11-30 |
| [`164-variant_tabs_config_gate_2026-11-30.md`](164-variant_tabs_config_gate_2026-11-30.md) | **变体页五 tab 配置驱动 + 能力门控**：四处硬编码收成 `V_TAB_SPECS` 一份（DOM/显隐/键盘/深链/门控同源）；不足 2 版禁 4模同框、原因条独立成行；窄屏横滚；顺手修切 tab 不写 URL。GLB 登记口径 2026-12-01 反转见 `704` | 本机实跑（CDP 十项 PASS + 八项回归全绿 + 窄屏/门控截图） | 11-30 |
| [`165-uv_hot_spots_2026-11-30.md`](165-uv_hot_spots_2026-11-30.md) | **UV 热区定位**：最糊岛从数字变可点部位——身高带 2D 投影（不叠 3D 避免 GLB/OBJ 串源）+ 点选详情 + 橙色处置栏；镜像体检三种口径实测不成立故放弃；零新指标 | 本机实跑（CDP 六项 PASS + 八项回归全绿 + 截图目检） | 11-30 |
| [`167-tab_insights_2026-11-30.md`](167-tab_insights_2026-11-30.md) | **三项补进现有 tab**：预算汇总（同 run.py 口径，指针件非白模）/ 跨关节长壳（bbox 覆盖带数，非重心；实测 3 件）/ 边界边色阶（展示非判据）；无逐顶点 boundary 故不新增 3D 模式 | 本机实跑（静态闸门 + CDP 5/5 + 全量回归） | 11-30 |
| [`169-viewer_split_2026-11-30.md`](169-viewer_split_2026-11-30.md) | **defect_viewer 前端拆分（五批 + 双代理复审）**：3,101 行 app.js → 2,913 行 + util/stage3d/cache/configs/ui 五模块 + viewer.css（index.html 832→286）；准入线=零状态依赖叶子与域内闭环单元；契约闸升级为 viewer 全 JS 源 grep（`_viewer_js_text`）是后续拆分的使能器；37/37 外提符号逐字对照零漂移；止境=编排本体 apiOK 块 483 行/≈49 符号 + churn 多为单提交重写，双代理独立裁定不再拆；**复审纠正初版误测**（「renderDefectOverview 554 行/53 符号」实为 72 行函数 + apiOK 块的并集张冠李戴，函数边界测量教训入文） | 本机实跑（五批各带双运行时证据 + css_features 负向自测 + 双审计复测） | 11-30 |
| [`171-obj_uv_vs_split_2026-11-30.md`](171-obj_uv_vs_split_2026-11-30.md) | **「缺 UV / 分件」两个假设双双证伪 + 撤回 170 归因**：原版 obj 实测 `vt=0`（真无 UV）、`o=0 g=2` 同名（单件非同件）、852 壳 / 16,239 边界边；加 UV 后数组逐元素相同（UV 不进算法）；四梯度拓扑对照（852→39→22→**0** 壳）覆盖率 0.02%/0.68%/0.10%/0.03%，**无趋势**；真实瓶颈在种子侧（`cone_mask` 仅 2~3/73、`r_mid` 压到 0.021 下限、调参/入口/缩放×0.5~×10 全不动）；结论=直调装置未跑通正例，不得据此评判算法或与 46.79 mm 对照 | 本机实跑（`丛雨/.work/asprobe/` 四个导出脚本 + 实体化验证）| 11-30 |
| [`172-facing_axis_audit_2026-11-30.md`](172-facing_axis_audit_2026-11-30.md) | **朝向轴审计**：OBJ 导入的 90°X 是导入器默认轴转换（只负责站直）；Tripo 源本身朝 **+X**（obj/fbx 一致，FBX 进来 rot=0 也朝 +X）；六种 forward 实测，`NEGATIVE_X` 一步 = 用户手工 `X=90,Z=−90`；**8/8 交付件实测朝 +Y（=引擎 −Z，VRM 0.x），与 002 的「朝 +Z」冲突**，口径待拍板 | `facing.py` 批量 + 四向渲图（`.work/arp73/axis_cross/`）| 11-30 |
| [`173-arp_kimono_hair_failure_2026-11-30.md`](173-arp_kimono_hair_failure_2026-11-30.md) | **ARP 自动权重只适合素体**：用户手工绑的和服件实测，27.1% 顶点离主导骨 >8cm（裙摆挂 `root.x` 最远 238mm、大袖挂 `shoulder` 370mm、长发整片挂 `head.x` 垂到胸下）；抬一边肩 30° 带走 12.5% 网格，其中长发 775 点、裙摆 710 点。机理=热扩散在数百分离壳上无解，退回最近骨。方案=分件后各用各的算法，或回 Rigify 73 骨 | `.work/arp73/arp_bleed.py` / `arp_drag2.py` / `arp_pose_shot.py` | 11-30 |
| [`174-hair_split_rebind_2026-11-30.md`](174-hair_split_rebind_2026-11-30.md) | **长发分件重绑试点**：双马尾 3,217 点原被 head/root/双肩/双腿 6 根骨分食；拆件 + `hair_01/02` 二级骨链（父 `head.x`）+ z 分层权重后，**抬肩 30° 头发位移 0.0000mm（原 775 点跟随 / 121mm）**，转头 60° 在 head 局部空间残差 **0.0002mm**（刚性跟随、不脱）。限制：无碰撞会穿模、发根无弹性、只处理 2 个长壳 | `.work/arp73/hair_rebind.py` / `hair_verify2.py` / `cmp_color.png` | 11-30 |
| [`175-skirt_split_rebind_2026-11-30.md`](175-skirt_split_rebind_2026-11-30.md) | **裙摆分件重绑**：外层百褶 1,224 + 内衬 998 点，原被 `root`/`thigh_twist`/`thigh_stretch` 分食；8 向 × 2 级裙骨链（父 `root.x`）+ 角度扇区插值 + z 分层后，**抬腿 30° 裙摆 0 位移（相对 root 残差 0.0000mm）**、转身整体跟随、权重和恒 1.000。坑：腿骨必须用 `c_thigh_b.l`（`c_thigh_fk.l` 被 IK 覆盖，同 `102`） | `.work/arp73/skirt_rebind.py` / `cmp_skirt2.png` | 11-30 |
| [`176-sleeve_welded_shell_2026-11-30.md`](176-sleeve_welded_shell_2026-11-30.md) | **大袖=焊合壳，只能平滑不能加骨链**：侧向只有 2 个巨壳（1,877 / 1,340 点，z 0.34~1.00），袖片与躯干/长发同壳，「剥壳重绑」无对象；但袖片骨归属本来正确（96% 主导骨在肩/臂系、每点中位 4 骨、单骨≥0.9 仅 4~5%），611 个「远点」里 347 是长发被肩骨抓走（y 中位 +57mm、300/347 在背后）。真缺陷是袖根撕裂带：弯肘 12cm → **283/6,273 条袖内边 >2×（p99 11.5，最大 32.8mm）**、骨对固定 `c_arm_twist_offset↔shoulder`；三档修法实测 **纯平滑最好（283→94 / 176→36 / 180→79）**，剥离反而造新硬边界（286/391）；**GLB 侧复核成立**（4 骨裁剪后 173→70 条 >2×、最坏 22.5→11.2mm，降 60%）。坑：`c_shoulder.l` 旋转只动肩骨、手臂 DEF 链 0mm/0°，该通道作废（同族第三次踩） | `.work/arp73/sleeve_follow.py` / `sleeve_valid.py` / `sleeve_fix.py`（MODE=c） | 11-30 |
| [`178-arp73_deliver_gate_2026-11-30.md`](178-arp73_deliver_gate_2026-11-30.md) | **c 版推四步闸门 = BLOCKED，三条结构 FAIL 与袖根无关**（原版 GLB 逐字相同）：`upperarm` / `calf` 整族 0 权重不是权重没分，是 ARP 把上臂 45.6% 主导点给了 `shoulder`（族表认作 clavicle）、32.3% 给了控制骨 `c_arm_twist_offset`，唯一名字像上臂的 `arm_stretch` 只驱动手臂 **35.9mm**（`shoulder` 是 177.9mm）；腿同病（`thigh_stretch` 67.2% / 小腿 `leg_stretch` 只剩 341 点）。族表补 `*_stretch` 只能消掉 upperarm/calf 两条，`forearm` 主骨 0.79% vs twist 0.71% 消不掉。形变 **518/2,106** 失败，最坏在 `c_root_master` 369.6mm / `head` 84.7mm，`gt_2x` 是**边长变化**不是位移倍数（整体刚性转动应为 0，实测 1,654 条 >18mm = 真撕裂）。`bind=no-weights` 只由 26/32,132 顶点触发，GLB 侧 `unweighted_vertices=0`。结论：c 版是「袖根可修」的技术验证件；要让 ARP 过闸门等于重做骨架分层，仍不如只搬权重 | `.work/arp73/bone_mass.py` / `arm_dom.py` / `who_drives.py`；`run.py deliver --asset ch_congyu_arp73` | 11-30 |
| [`177-hy31_same_input_multiview_ab_2026-11-30.md`](177-hy31_same_input_multiview_ab_2026-11-30.md) | **同输入图混元 3.1 vs Tripo A/B（剩余 7 角色）**：同一套 T-pose 正/侧/背三视图喂两侧，5/7 件完成（莲/碧蓝独角兽撞每日提交上限 5/5）。混元 5 件全 1-2 连通块/0 边界/0 非流形、单材质 3×4096² PBR，Tripo 智能网格焊后 39-312 块/边界 1.5k-13.4k——拓扑碾压；但 Tripo **交付 GLB 已整合为 1-2 图**，draw call 不再输（与 137 原始件 118/169 碎图相反）。两边 texel 拉伸 8-12× 都 >3×，均只能结构型平涂。判词：干净网格+贴图取混元，动画曲线取 Tripo 库存，不用 Tripo 骨；生成件只作对照存档、不动交付指针 | 本机实跑（21 图公网直链 + 3.1 多视图 gen3d_drive + obj_peek/glb_uv_peek）+ 凭据过期只查原 job 不重提交 | 11-30 |
| [`170-autoskin_core_probe_2026-11-30.md`](170-autoskin_core_probe_2026-11-30.md) | **autoskin_core 接口实测 + 体素法适用性判定**：44 必填参数的 dtype 契约、`set_bind_env` 的 RAM 单位是字节、`auto_iters`/`ghost_cull` 实为 bool；丛雨 v3 算法全流程跑通（3.6M 体素、7.89 GiB、Rigify DEF 自动识别）但覆盖率 173/25,574，根因是 **39 连通块 + 1,502 开放边**的伪单网格，非尺度非阈值；判据前置=壳数>20 且开放边>1,000 直接排除体素法 **〔§四归因与判据已被 171 撤回：实体化到 0 边界边仍 0.03%，壳数是相关非因果〕** | 本机实跑（`丛雨/.work/asprobe/`）+ whl 元数据与 docstring 逆向 | 11-30 |
| [`168-weight_source_ab_2026-11-30.md`](168-weight_source_ab_2026-11-30.md) | **权重源 A/B（骨架固定）**：ARP 权重搬 73 骨 → 峰值 −32% 是假象（超线边 +35%、手指 30 骨 0 权重）；骨热 → 超线边 −11% 但手指弥散 205mm。结论：不换权重源，Rigify 现权重三臂最平衡 | 本机实跑（三臂 GLB 探针 + 手指活性判据；基线复现 asset.json 85.98mm） | 11-30 |
| [`184-white_model_intake_checks_2026-12-01.md`](184-white_model_intake_checks_2026-12-01.md) | **白模进门两件新判据**：`obj_facing.py`（无骨架件朝向：矢状面体素镜像 IoU + 峰值/谷值对比度定左右轴，头部/大腿带「前后平侧」投票定符号；六件实测轴 6/6、符号 5/6，错的芳乃 v1 自标 LOW）+ `joint_loops.py`（`002` §三「≥3 圈循环边」的可测化：quad 流/环贯通率/密度两档口径）。三条反直觉实锤：① **轴向按生成线成族**——Tripo p2 面朝 ±X、混元 3.x 面朝 ±Z，照抄别件模板必摆空；② Tripo 智能网格其实**四边面为主（72–82%）**，「AI 件默认纯三角」只对混元成立；③ **圈数量不出来**（两轮死路：固定步长无判别力、自适应步长在不对齐身高轴的 quad 流上仍给 123 圈假数），宁可不冒充。被推翻的直觉：垂发重心（丛雨指反）、胸臀凸出（前腰蝴蝶结顶成反号）、取最大壳当本体（只占 21–29% 顶点） | 本机实跑（七件 OBJ 读数 + `--render` 两候选图逐张目检定真值 + `mesh_render` 四视图交叉；读数落 `reports/joint_loops_2026-12-01/`） | 12-01 |
| [`183-defect_texture_externalize_2026-12-01.md`](183-defect_texture_externalize_2026-12-01.md) | **defect 读数的贴图外置**：工具仓 pack 22.6 MB 里 `reports/` 占 86%，最贵两件是**同一张 4096² JPEG 被 base64 内联两次**（9 MB）→ 改像素写到读数同目录、JSON 只留 `name/w/h/img`，`tex_dims` 改读 w/h，viewer 按 JSON 自身 URL 解兄弟路径。顺带纠正两条直觉：几何数组不是死重（查看器唯一渲染输入）、gzip/LFS 无收益（已压 3.4×）。存量两件 unicorn 读数 10.69→6.22 / 8.31→3.84 MB，除 `textures` 外逐键 deep-equal。遗留：**51% 读数含本机绝对路径**才是分发误会正主 | 本机实跑（契约 13/13 + a11y 退回 HEAD 基线对照证明 2 红与本次无关 + CDP 真浏览器贴图 200/3.35MB） | 12-01 |
| [`190-hy31_v3_legfit_glb_retarget_2026-12-01.md`](190-hy31_v3_legfit_glb_retarget_2026-12-01.md) | **混元独角兽 v3 腿骨实测与动作重定向**：同名骨从源 GLB 直解世界姿态增量，v2 直接继承旧曲线不可信；v3 将髋/膝/踝/趾改按横截面质心落位，`walk` 超线边 4,599→1,275、侧视腿部不再拧麻花，跨件接缝 0 mm。残余为脊柱—裙摆同壳内部拉伸，`idle/walk/afraid` 仍逊旧 Tripo，候选不替换交付 | `战舰少女-独角兽/.work/hy31_trial/` v3 脚本、GLB、探针、接缝与 pose_render | 12-01 |
| [`191-perf_round3_viewer_probe_2026-12-01.md`](191-perf_round3_viewer_probe_2026-12-01.md) | **性能轮③（查看器/探针 + CLI 链两轮）**：先毙两条——「10MB 首屏」实为零引用外部快照（真实入口 ≈1.5MB，gzip 回环无收益不做）、「reload 加 gate 短路」撞 gate 跟资产走的既定语义。落地的：后端 obj-three 字节缓存（122→15ms）、挑探针头部扫 `armature`（免 32 份全量 parse）、`_status_asset`/intake mtime 缓存；前端读数按 URL 缓存（obj-three 排除+fresh 清键）、edgeTable 预排序、`posedAttr` 专用缓冲（首版就地覆写会污染共享 rest 缓冲，浏览器复测拦下）、UV 重入短路、失败不落 partmap/uv 表。探针四件 numpy/foreach 化，全部 `git show HEAD:` 基线双跑 **JSON 深比全等**。CLI 链第二轮（`f010140`）：`backup_manifest` 并行哈希 15.6→5.2s 清单逐字节等、`obj_peek.tri_only`（tri 与 peek 全等）让 `table` 3.16→1.20s；又修正报告两大误判——「gate 17.4s 大头在垃圾件」实为冷读+旧基线（热后单件 0.30s）——范围修正照做（非资产区排除、`--all` 恢复），后拍板再把生成源件分区为「素材」（`counted=False` 不计判定、读数仍留 gate.json），交付判定只剩 1 个真 FAIL（鞍马小春指针件 EMPTY_CHAIN，修件或补登记待定）、「并行 peek」对 GIL-bound 无效；scan_tree memo/scandir 改造收益<1s 且撞「旧读数冒充」硬规矩，拒 | 工具仓 `6c8e1c8`+`f010140`；contract 13 项 + a11y 14 项 + 真浏览器 A→B→A 零重拉 + Blender A/B 四连 | 12-01 |
| [`192-uv_page_three_questions_2026-12-01.md`](192-uv_page_three_questions_2026-12-01.md) | **UV 检查验证什么：三问拆轨 + 错尺子修正 + UV 页重排**：Tripo 四张 PBR 进 GLB 只剩三张（metallic/roughness 打包同图两通道），「必须应用才能导出」不丢原图、丢的是单通道可调；检查分三问互不覆盖——①方法（岛数 vs 200，只决定能否本地采样取色）②观感（低密度岛**合计占表面面积**与大岛最糊，决定扩 UV/写 known_limits）③成本（材质数 draw call / texel→显存 / 2 的幂）。旧 verdict 由岛数单条件决定 → 16/16 同一句红字（含对已带生成端贴图件喊「禁采样」），页面等于零信息；改面积口径后全树低密度岛最多占表面 0.081%，「N 个会糊岛」从未对应可见裂口；极差 6.9~11.7× 人人都有，故意不进主判词防常量病复发。新主判词分档 9 PASS/5 BLUR_MINOR/1 DRAWCALL_BAD。尺子修正与普查表见 `139` 四/五轮 | 工具仓 `b4b94e3`+`98888f8`+R3；test_image_size 12/12、test_uv_verdict 13/13、uv_hot 6/6、contract 16/16、a11y 13/13、doctor 全绿（2 红为并行会话未登记脚本） | 12-01 |
| [`193-viewer_deform_ui_review_2026-12-01.md`](193-viewer_deform_ui_review_2026-12-01.md) | **形变界面（defect_viewer）可靠性/实用性/易上手三维评估 + 优化**：三子代理（静态审查/契约与上手门槛/浏览器实测）+ 主代理补测。结论：读数**可信**（历史 TDZ/ESM 重绑定两类静默坏法现状代码无、6 JS 全过 ESM check、display 走 `poses[].over` 全量真值，docs/181 低报口径已修），但坐实 1 个 P1 误读窗口 + 4 条 P2。修掉：①跨资产读数「旧数据表格 + 本资产无读数红条并存」（`dWarn` 原先只按本资产最好匹配判、不按已加载 DATA 归属判，跨资产且本资产有 exact 时警告静默隐藏）→ 改按 `dm.asset≠curAsset.dir` 常亮 + 一键切回本资产（`vw-defect-warn-own`）；②5 处读 `poses[0]` 当最坏依赖导出器降序的隐含契约 → `util.worstPose()` 按 `max_mm` reduce；③`normalizeD` 补 pose 级 `over/seam/bones` 缺省（旧/坏读数缺字段不再 `toLocaleString` 白屏）；④`fSeam/fCross` else-if 互斥改显式 AND；⑤两处整包 `console.log` 只打计数。「换资产不换读数」是 1692/1713 既成设计（跨资产对照），本轮不收回只压误读窗口。台账 R14-2026-12-01-viewer-deform-reliability（F7~F13） | `_rigcheck/defect_viewer/{app.js,js/util.js,contract.json,viewer.css}`；doctor viewer_js_syntax + contract 13 项 + a11y 14 项全绿、浏览器实测茉子/丛雨冲突态常亮与一键切回生效 | 12-01 |
| [`194-ledger_peak_freeze_sha_2026-12-01.md`](194-ledger_peak_freeze_sha_2026-12-01.md) | **台账显示可靠性三轮：峰值口径 / 冻结指纹 / 报警进界面 / 坏台账连坐 / 锐评台账进控制台**：①`docs/181` 那族只修了边数，**峰值 mm 仍在低报**——`worst` 按 `gt_edge` 排序截断，`worst[0].max_mm` 是「撕边最多姿态的峰值」，8 件复算 7 件低报（芳乃 64.87 显示 vs 139.31 真值，2.15×；归因骨也从 DEF-spine 错到上臂），×gate 倍数跟着骗人 → 固化 `peak_*`（`peak_of(all_poses)`），界面拆「形变峰值 / 撕边最多」两个数，存量件 `--backfill-over` 已补全 8 件；②**新鲜度基准是自证的**：`copy_only` 比的是 `backup_manifest.sha256`，而它被 `doctor` 全树重算覆盖、`manifest` 从不记交付件指纹 → 判据只到「上次重算以来」，真重导跑一次 doctor 就永久洗白（实测 8 件 mtime 晚于冻结 1.3~16.3h，仓内最早快照已晚于该 mtime，不可证伪）→ 改比 `files.*_sha`（随读数冻结，`sha_src=freeze`），清单退为兜底并记 `stale_baseline`，只有清单可比发 `STALE_NO_FROZEN_SHA`、事后补写发 `STAMPED_BASELINE`（当前 12 条即此，消它要重跑 deliver）；③`status_scan.flags` 决定退出码却在 viewer **零消费**（卡片只显聚合黄数），后端 `status_stale` 无人读 → 报警条进卡片与首页（`vw-asset-flag-row`，红■/黄▲双通道）+ 分类计数 + `超线姿态 N/M`（探针 `failed_poses` 语义是超线姿态数不是跑失败，另带 `over_line_poses`；实测 141~333/438）；④**坏台账连坐**：`ledger.json` 截断一个字节 → `critique_log.load` 的 SystemExit 让整条 `run.py table`（check 与 --write）退出、其余生成块同时不刷新 → `load(strict=False)` 双模式 + `docgen._ledger_for()` 降级成明确警告块，`check` 先报病因再说连坐；⑤**锐评台账进控制台**（只读）：`GET /api/critique` = `critique_log.api_view`，台账第五子页 `?tab=ledger&sec=crit`，筛选（域/档位/状态/关键词/只看未结清）+ **证据变可点链接** + `snapshot().crit`；截图抓出 `<td>${cell()}` 嵌套导致整行列位左移（「结论」列显示状态值），`viewer_contract_check` 补 3 项（真取到数 / 每行 7 格 / 筛选行数==快照 open）；端点契约只认 `fetch(`，`cachedJson(…,'/api/x')` 扫不到 → 补 `_RE_JS_API_LITERAL`，前端 13/后端 13 对齐 | 工具仓 `517185d`+`673f690`+本轮；`test_ledger_metrics.py` 25/25、全套 42 项（1 红为存量 PNG 忽略）、viewer_js_syntax/ai_contract(146 静态)/a11y_contract 全绿 + 运行时 contract 19/19、a11y 13/13 + `home_shot --q` 实测截图 | 12-01 |
| [`195-uv_panel_utility_2026-12-01.md`](195-uv_panel_utility_2026-12-01.md) | **UV 贴图面板实用性普查 + 四处修正**：16 份读数按三问轨量判别力——①方法 16/16 常量、②观感 `BLUR_MAJOR` 零命中、③成本唯一给过行动（莲 103 材质、8192² = 268 MB 显存）。坐实并修掉四处白跑：UV 页门禁改认 `uv_reports`（旧「指针 ≥S5」把 8 件有读数的资产锁掉 5 件，含唯一的 DRAWCALL_BAD）、指针件是灰模时自动退到带贴图件并出披露条、热区显隐认「有没有会糊岛」且配色与岛分色图同用绝对阈值（旧相对比值把会糊线 13.9 倍的岛画成「临界」，同页两张图互相打脸）、大预览加归属条（跨资产 defect 报警，与 `193` 同族）。①方法轨降为中性信息条；`e1_gate` 仍拿岛数当 pass/fail 的矛盾只记录未改 | 工具仓 viewer 侧；doctor 全绿（2 红为并行会话未登记脚本）、uv_hot 6/6（芳乃）、contract 16/16、a11y 13/13、`.work/uv_page_fix_probe.py` 12/12 | 12-01 |
| [`196-critique_viewer_arch_2026-12-01.md`](196-critique_viewer_arch_2026-12-01.md) | **锐评查看器架构**：台账从只读表格升级为「结论账」形态工作区（`sec=crit` 三视图 tab，本轮落地销账队列）；schema 升 2 的留痕/空壳指标设计 + 只读销账（可复制 CLI）+ 契约与 a11y 闸 | 本机实跑（迁移自证、双闸、浏览器截图存证） | 12-01 |
| [`189-perf_round2_stat_cache_warmup_2026-12-01.md`](189-perf_round2_stat_cache_warmup_2026-12-01.md) | **性能轮②：大头不在上一轮猜的地方**：`scan_tree` 第一名是 `Path.is_dir()` 2,663 次=134ms——`_is_asset_dir` 为问 9 个标记名「在不在」把同一目录 iterdir 18 遍。改 `_listing(d)` 一次列子项 + **按目录 mtime_ns 自失效**缓存（AGENTS「旧读数冒充」对内存缓存同样成立），is_dir 2,663→839、force 0.9→0.71s、`status.json` 深比 0 差异。②`/api/datasources` 拆开是 glob 10ms / `defect_meta` **冷 749ms 热 1.4ms** / 构造 3ms——冷读那笔恰好落在前端装载的第一次请求，改服务启动后台预热：首屏 672→26ms，新旧两服务响应体**逐字节一致**（10,204B/20 行同序）。③`bone_dump` 的 `depth_span` 注释写世界坐标、代码用局部：先实测 8 件交付 `matrix_world` 全单位阵（delta 0.0000）再改，复跑 1.0036m 不变、全 JSON deep-equal = **存量无损的正确性修正**；非单位阵情形无交付件可实测，不写成已验证收益。④**失败实验留证**：让 sha 哈希池与文档正则重叠（IO 放 GIL ∥ CPU 占 GIL）实测反而 +110–150ms，已回滚——GIL 争抢赔掉的大于重叠省下的；两条方法论比结论值钱：**只有「整入口+新进程+双向交替」的 A/B 算数**（同进程副本给过反号结论）、**连不上 ≠ 慢**（curl 打没听的端口 ~2s 重试曾被读成服务端 2s）。⑤量过不改：11 条 glob 合成一次 scandir（要复刻三级稳定排序才敢逐字节不变，10ms 不值）、md 正则本身（前缀段无界，改写=重定测量口径） | 本机实跑（cProfile 调用链归因 + HEAD 源码 exec 基线对照 + 双端口服务逐字节比 + 一 Blender 进程连开 8 件量变换） | 12-01 |
| [`188-perf_round_status_viewer_2026-12-01.md`](188-perf_round_status_viewer_2026-12-01.md) | **性能轮：大头换了地方**：上一轮子代理报告 15 条全真但逐条改下去只省几毫秒——先纠正量法（`curl` 墙钟含进程启动 ~60ms，`%{time_total}` 才是服务端；handler 合计 ~3ms，`_META_CACHE` 已在），真正能动的是 force 链与空转渲染。三件做完：① `status_scan` 成品 sha256 提到整树 4 线程超集预哈希（16 文件/174MB 串行 425→172ms，`scan_tree` 810→605ms，**落盘 status.json 深比 0 差异**；不选 post-pass 因为 flag 顺序一变就是读数一变）；② `/api/status` 基准立绘双扫合一（启发式分支不看 aj，多打一次递归 glob；新旧两服务同盘不同码并跑，响应逐字段一致）；③ **viewer 渲染环在 canvas 藏于 `display:none` 的 pane 里仍满帧**——台账页 5s 13,587 次 GL draw/303 帧，改 `offsetParent` 判据后 0 draw/724 帧、切回即恢复（计数补丁要打在 `WebGL2RenderingContext.prototype`，打在 `WebGLRenderer.prototype.render` 会得到假的 0，three 把 render 挂实例上）。两件**故意不做**并登记：`bone_dump` 的 `depth_span` 局部/世界口径（改它动验收读数，需拍板）、deliver 两次 `glb_probe` 合并（权威测量链，要配 deliver 全链复测）。`/api/defect` 每次重跑 Blender 是设计不是缺陷，「按资产并行 defect 锁」建议不采纳 | 本机实跑（同进程 A/B 3 轮 + 双端口对照 + WebGL draw 计数器；契约 13/13、a11y 14/14、doctor/viewer_js_syntax 0 失败；test_regression 16/17，1 红是存量 gitignore PNG） | 12-01 |
| [`187-hy31_bind_lab_fitlimb_smooth_2026-12-01.md`](187-hy31_bind_lab_fitlimb_smooth_2026-12-01.md) | **混元绑定策略实验台**：统一批量跑 14 组候选，收敛出「四肢实测 DEF 配准 + 分岛 heat + 多轮平滑」路线；smooth32 主体超线 168/438、最坏 62.22mm、超线边 48,624，峰值优于 Tripo，但发链 36/36 仍失败且腿骨离体未解。64 次收益趋平，候选停在 32 复核 | `python _rigcheck/hy31_bind_lab.py unicorn` + `战舰少女-独角兽/.work/hy31_trial/lab/` | 12-01|
| [`186-hy31_geodesic_weight_ab_2026-12-01.md`](186-hy31_geodesic_weight_ab_2026-12-01.md) | **测地权重 A/B**：本地 Dijkstra 表面测地使主体最坏 127.32→102.39mm，证明欧氏抄近路被抑制；但超线边 166,739→292,816，锐化后峰值反弹，局部高度带又误抓袖口。判定：测地只可作部件内部求解器，不能替代身体/裙摆/大袖语义分割 | `战舰少女-独角兽/.work/hy31_trial/` 三组脚本与探针 JSON | 12-01|
| [`185-autorig_paper_landscape_2026-12-01.md`](185-autorig_paper_landscape_2026-12-01.md) | **自动绑定论文调研**：权威路线拆为骨架适配、语义部件、测地/体积权重、附件显式控制四层；连通件只是第一层。采用 Robust Biharmonic/ASMR/Puppeteer/Auto-Connect/HumanRig 的分层思想，先本地做 bone heat vs 表面测地 A/B，不直接引入大模型 | 官方论文页 + 工业文档/专利检索（链接见正文） | 12-01|
| [`182-hy31_unicorn_component_bind_2026-12-01.md`](182-hy31_unicorn_component_bind_2026-12-01.md) | **混元独角兽五连通件绑定未过闸**：复用交付 Rigify、OBJ 逐岛热权重 5/5 成功，两条长壳 1,653 点加三级发链、两小块 71 点刚性绑胸，最终未覆盖 0；但 GLB 形变 337/474 超线、最坏 111.08mm（gate 8.83mm），不得替换交付。教训：UV 接缝会制造数百伪微岛，几何件与 UV 岛须分开；零未覆盖不等于形变合格 | `战舰少女-独角兽/.work/hy31_trial/` 脚本、GLB、`reuse_report.json`、`probe.json` | 12-01|
| [`181-ledger_over_count_truth_2026-11-30.md`](181-ledger_over_count_truth_2026-11-30.md) | **台账「超线边」是子集和，8 件实测低报 3.6~16 倍**：口径链三处各砍一刀（`probe_deform` 砍 15 → `manifest` 砍 5 → `status_scan` 求和）把「最坏 5 姿态之和」标成了总数（显示 51,293 / 真值 348,964，6.8×）。修法三层：`over_total` 全量真值 + 出处两键、`deform_summary` 三字段并存标口径、界面降级可见。**认探针报告只能认 `worst[:3]` 轮次指纹**（`armature`/`gate_mm`/`poses_run` 跨资产跨轮次会撞），按文件名找报告首版把 45,751 / 84,677 两个错轮次值写进了交付件；另两条：盘上旧 `*_anim.json` 重固化会把 R21-F2 幻影动作名写回交付件（故走外科 `--backfill-over`）、`files.glb.stale=copy_only` 早已有闸别再提新闸 | `manifest --backfill-over` 8/8 + `.work/probe_home_over.py` 5/5 + 回归 14/14 / 契约 13/13 / a11y 14/14 | 11-30 |
| [`180-hy31_quad_remesh_split_probe_2026-11-30.md`](180-hy31_quad_remesh_split_probe_2026-11-30.md) | **混元 3.1 件到底能不能"拆"**：先记我用的参数（3.1+Normal+PBR+6万面+三视图多视图）。两种"拆分"别混——兄弟 AI 的连通块拆分实测干净（5 块全 1 块/0 边界、UV 零丢失）但没用（94% 主体+2 飘带+2 碎屑）；教程的循环边摘部件则**实测推翻"几何拆不开"**：本地 Blender Quadriflow 把纯三角（0% 四边）变成 **100% 四边面、采样 50 面循环边贯通率 100%**。真正的卡点是 **UV 全丢（50,263→0）**——项目铁律 UV 只能生成端给，本地补不回；教程的"拆后混元补 UV"在本接口无入口。判词：几何可拆、贴图不可拆，两条路互斥；混元件 0% 四边不是缺陷而是保贴图的代价 | 本机实测（Blender 5.2 quadriflow 探针，只读产物 `.work/`）+ 复核兄弟 AI 拆件产物 | 11-30 |
| [`179-jiangu_animate_trial_2026-11-30.md`](179-jiangu_animate_trial_2026-11-30.md) | **简骨 Animate 0.3.0 试装裁定**：装 BLENDER 5.2 可跑、410 骨零未识别；但核心卖点「独立 IK/FK 层」被 84 条 Rigify BBone 驱动硬拒（`independent.py:193`），抽检丛雨/小春读数一致 → 不纳入交付链 | 本机实跑（两件副本只读探针 + 注册/优化/建层三探） | 11-30 |
| [`166-defect_pane_function_audit_2026-11-30.md`](166-defect_pane_function_audit_2026-11-30.md) | **形变页功能性体检**（不看排版）：同一页两个「超线边总数」（概览 3,431 vs 读数表 7,800，真值 21,292）——探针 `--top-edges/--top-seam` 是 TOP-N 样本却当总数读；`×gate` 用指针件身高而非读数自带 gate（26.6× vs 26.9×）；`bones` 两形态（串/对象）致拾取提示 `undefinedmm` 与动作读数 `[object Object]`（已修，加 `boneName`/`fmtMm`）；默认「全部姿态」与「点姿态定位」冲突（5,200 vs 400 条线） | 本机实跑（CDP 探针两种读数前后对照 + a11y 13/13 + 契约 13/13） | 11-30 |
| [`128-hunyuan_single_view_four_2026-11-29.md`](128-hunyuan_single_view_four_2026-11-29.md) | 混元单图版四资产首版对照 + 输入图三条实操 | 本机实跑 | 11-29 |
| [`126-sym_expr_anim_void_2026-11-29.md`](126-sym_expr_anim_void_2026-11-29.md) | sym 交付件表情动画真空（诊断存档，问题已修复，见 `133`/`134`/`135`） | 本机实跑（交付 GLB 逐帧） | 11-29 |
| [`125-facing_axis_2026-11-29.md`](125-facing_axis_2026-11-29.md) | 朝向判据与 front 视图修正（`facing.py` + shots 自动定 front/back/side）+ 八件镜像取证 | 本机实跑（Blender 5.2 无头 ×15） | 11-29 |
| [`127-ref_overlay_2026-11-29.md`](127-ref_overlay_2026-11-29.md) | 设定图叠模型正视图（辅助尺子非闸门）：IoU+分带+手性读数 + 抠像/渲染六坑 + 拒出数守卫 | 本机实跑（七件） | 11-29 |
| [`129-rig_mesh_frame_check_2026-11-29.md`](129-rig_mesh_frame_check_2026-11-29.md) | 骨架与网格「相对帧」体检（骨架能自洽地胡说），工具 `asset_rig_frame.py` | 本机实跑（无头 ×5） | 11-29 |
| [`130-tripo_rig_verdict_2026-11-29.md`](130-tripo_rig_verdict_2026-11-29.md) | Tripo 自带绑定判词：「不用它的骨，只用它的动」+ `rig_anatomy.py` | 本机实跑（无头） | 11-29 |
| [`131-animlib_tripo_stock_2026-11-29.md`](131-animlib_tripo_stock_2026-11-29.md) | Tripo 库存动画抽成资产无关库（3 条）+ 自动映射；每条 clip 单一来源铁律 | 本机实跑（无头 ×3 资产） | 11-29 |
| [`132-rig_weight_gate_2026-11-29.md`](132-rig_weight_gate_2026-11-29.md) | 主骨承载进闸门（`glb_gate` 硬判）+ 四次自我打脸实录 | 本机实跑（无头 + 纯 Python） | 11-29 |
| [`133-dead_anim_gate_2026-11-29.md`](133-dead_anim_gate_2026-11-29.md) | 4 件交付资产的 retarget 动画是死的（欧拉骨吃四元数键）→ `ANIM_CONSTANT` 闸门 | 本机实跑（无头） | 11-29 |
| [`134-dead_anim_fix_2026-11-29.md`](134-dead_anim_fix_2026-11-29.md) | 修掉三件死动画 + 补齐 `131` 库动作 + 真因果（一根不匹配整段降级） | 本机实跑（无头） | 11-29 |
| [`136-tripo_anim_public_scripts_2026-11-29.md`](136-tripo_anim_public_scripts_2026-11-29.md) | Tripo 线动画公共脚本：9 份手抄收敛成 2 份（sha256 逐字节验等价） | 本机实跑（无头 ×9） | 11-29 |
| [`135-animfill_two_more_2026-11-29.md`](135-animfill_two_more_2026-11-29.md) | 八件动作面收口（全齐 5 段）+ 两条旧账（rig.animations 漏更 / 有材质零贴图） | 本机实跑（无头） | 11-29 |
| [`503-koharu_frame_mismatch_2026-11-29.md`](503-koharu_frame_mismatch_2026-11-29.md) | 小春指针件网格相对骨架差一个反射（已修复并提升进交付件） | 本机实跑（无头） | 11-29 |
| [`504-fangnai_leg_rig_2026-11-29.md`](504-fangnai_leg_rig_2026-11-29.md) | 芳乃骨架左右标注不一致的根因（几何非命名）与腿骨重摆（已修并提升） | 本机实跑（无头） | 11-29 |
| [`505-fangnai_anim_tear_trials_2026-11-29.md`](505-fangnai_anim_tear_trials_2026-11-29.md) | 芳乃剩余动作超线边归因 + 四组修法全部否决（留证，不提升） | 本机实跑（无头） | 11-29 |
| [`506-anim_defect_viewer_2026-11-29.md`](506-anim_defect_viewer_2026-11-29.md) | 动作撕裂在资产控制台里看得见（`anim_defect_export.py` + viewer 接线） | 本机实跑（无头 + 浏览器） | 11-29 |
| [`201-congyu_rigify_redo_2026-11-28.md`](201-congyu_rigify_redo_2026-11-28.md) | 丛雨重做绑骨交付（抄模板前量轴向 / FACE_KEEP 对照 / heat 部分无解） | 本机实跑 | 11-28 |
| [`102-matsuri_anim_ikfk_2026-11-28.md`](102-matsuri_anim_ikfk_2026-11-28.md) | 茉子 idle/walk 交付 + Rigify IK 吞 FK 键实锤（打键前 IK_FK=1.0） | 本机实跑 | 11-28 |
| [`103-smart_metarig_trial_2026-11-28.md`](103-smart_metarig_trial_2026-11-28.md) | ARP AI 关节检测自动化 metarig 摆位试点（茉子）+ random_pairs 不可复现 | 本机实跑 | 11-28 |
| [`104-appearance_bake_2026-11-28.md`](104-appearance_bake_2026-11-28.md) | 零 UV 生成件底色烘焙管线（S5，丛雨跑通，三坑） | 本机实跑 | 11-28 |
| [`106-view_workshop_trial_2026-11-28.md`](106-view_workshop_trial_2026-11-28.md) | 视图工坊（openagi multiview）落地实测（丛雨 945 岛，回投塌） | 本机 controlled browser | 11-28 |
| [`107-genref_prompts_2026-11-28.md`](107-genref_prompts_2026-11-28.md) | 生成侧参考图提示词模板（两口径分治：手办图 vs clean lineart） | 读码（未实跑生成） | 11-28 |
| [`108-voxel-chibi-route_2026-11-28.md`](108-voxel-chibi-route_2026-11-28.md) | 体素 Q 版路线实跑（丛雨配色版真跑通）+ 形变闸门对体素风不适用 | 本机实跑（Node 24 + Blender 5.2） | 11-28 |
| [`139-route_uv_compare_glb_uv_peek_2026-11-29.md`](139-route_uv_compare_glb_uv_peek_2026-11-29.md) | 两条生成路线的 GLB 侧 UV 对照（新工具 `glb_uv_peek.py`） | 本机实跑（纯 Python GLB 解析） | 11-29 |
| [`116-tripo_mesh_redo_line_2026-11-29.md`](116-tripo_mesh_redo_line_2026-11-29.md) | Tripo 网格重做线定调 + 芦花全链试点，当晚五件千恋资产全量入库 | 本机实跑（Blender 5.2.3 全链 + deliver） | 11-29 |
| [`115-tripo_fbx_anim_retarget_2026-11-29.md`](115-tripo_fbx_anim_retarget_2026-11-29.md) | Tripo FBX 库存动画重定向（试点→五资产批量），泛化 `rtt_tripo.py` | 本机实跑（Blender 5.2.3 无头） | 11-29 |
| [`114-fbx_vs_glb_export_2026-11-29.md`](114-fbx_vs_glb_export_2026-11-29.md) | 导出格式选型实测：交付/交换一律 GLB，FBX 只在点名要时导（COPY+embed 旗标） | 本机实跑（无头往返） | 11-29 |
| [`113-seedsan_baseline_tripo_rig_2026-11-28.md`](113-seedsan_baseline_tripo_rig_2026-11-28.md) | 权威形变基线 Seed-san（探针口径被校准）+ Tripo 自带绑定判词 | 本机实跑（Blender 5.2） | 11-28 |
| [`112-voxel_three_routes_2026-11-28.md`](112-voxel_three_routes_2026-11-28.md) | 体素化三条路线实测：只有手工逐格码能产出真正的体素角色 | 本机实跑（Node 24 + Blender 5.2） | 11-28 |
| [`109-voxelize_existing_2026-11-28.md`](109-voxelize_existing_2026-11-28.md) | 存量网面体素化实测（5 档全 PASS）+ 两个硬前提 + 四个坑 | 本机实跑（Blender 5.2） | 11-28 |
| [`105-defect_viewer_2026-11-28.md`](105-defect_viewer_2026-11-28.md) | 缺陷定位工具（defect_export + three 叠加渲染，X光 + 拾取归因） | 本机实跑 | 11-28 |
| [`140-defect_viewer_audit_2026-11-29.md`](140-defect_viewer_audit_2026-11-29.md) | 控制台三教程对照质疑 + 预览器定位与局限性分析 + 两洞修复 | 本机实跑 | 11-29 |
| [`141-viewer2_stage_console_2026-11-29.md`](141-viewer2_stage_console_2026-11-29.md) | **控制台 2.0 功能清单与 E5 走查**：单角色阶段控制台 F1–F9；历史匹配热修已由 R13 替代 | 布局讨论 + 实走 | 11-30 已实施 |
| [`142-viewer2_impl_plan_2026-11-29.md`](142-viewer2_impl_plan_2026-11-29.md) | **控制台 2.0 施工计划与记录**：E1–E6 环节 + D1–D5 决策点；R13 修复补记 | 子代理调研×3 + 汇总 | 11-30 已实施 |
| [`143-distribution_test_2026-11-30.md`](143-distribution_test_2026-11-30.md) | 纯逻辑脚本分发测试（worktree + `python -I` 复现 GBK 恶劣环境），修 6 类可分发性缺陷 | worktree 实跑矩阵 | 11-30 |
| [`145-plugin_concepts_2026-11-30.md`](145-plugin_concepts_2026-11-30.md) | **插件功能概念台账**（两批截图）：四条判定规矩 + 八主题域 20 条概念；★抖骨三测（5.2 注册√/自带 bake 崩；**2 段补骨+软边界：动作 −4~−7%、单骨 292→80.5mm、全局最坏回到基线 139.31、>200 姿态归零**；改软边界前是硬切 292mm + idle/walk 回归）→ 病根=权重硬切；抖骨仍负收益 23.1mm；材质传递「材质数对齐」待验；渲染侧概念判「只影响出图」 | 本会话主代理实跑 + 检索 | 11-30 |
| [`146-viewer-codedesign_fix_2026-11-30.md`](146-viewer-codedesign_fix_2026-11-30.md) | **查看器代码设计优化（R13 落地）**：归属/匹配链/gate 单源/探针按骨架名选/富化下沉/前端可重入渲染 + `run.py serve` 与 doctor 契约闸；★否掉「骨名重叠认资产」（八件恒 0.97 无判别力）、★缓存 dict 被 pop → 归属首请求后恒 None | 真机起服务 + 匹配链复刻 | 11-30 |
| [`010-huanmao-crawler-modeling-uv.md`](010-huanmao-crawler-modeling-uv.md) | 虚幻茅场 openagi 工具链 **1/5**：AI 爬虫 + 自研建模工具 + 视图工坊 | B 站字幕 + 本机 clone 实查 | 11-28 落档，§8.3 二改 |
| [`011-huanmao-node-workstation-pipeline.md`](011-huanmao-node-workstation-pipeline.md) | **2/5**：可编程节点工作站（把 AI 当函数节点）+ 29 分钟全 AI 建模实录 | BV1RJsX6iEpu 字幕 | 11-28 |
| [`012-huanmao-morph-texturelayer-anim.md`](012-huanmao-morph-texturelayer-anim.md) | **3/5**：形态键比例重定向 + 纹理图层/UV 遮罩 + 动画四层 | B 站字幕 | 11-28 |
| [`013-huanmao-texcoords-perf.md`](013-huanmao-texcoords-perf.md) | **4/5**：纹理坐标当可编程 2D 画布 + 性能四维 | B 站字幕 | 11-28 |
| [`014-huanmao-texture-alignment-ue-deploy.md`](014-huanmao-texture-alignment-ue-deploy.md) | **5/5**：多级多角度正向投射 + 一体/拆解双贴图流程 + UE 模块化拆件绑定 | B 站字幕 | 11-28 |
| [`015-vrchat-xiaoke-modeling-tutorial-2026-11-28.md`](015-vrchat-xiaoke-modeling-tutorial-2026-11-28.md) | 外部教程原文落档（yuuki64 小克）：**只存原文不背书判据** | 社区专栏（用户粘贴转录） | 11-28 落档 |
| [`110-brief_and_shots_2026-11-28.md`](110-brief_and_shots_2026-11-28.md) | `run.py brief`（资产简报，秒级）+ `run.py shots`（标准验收三视图）+ 渲染三坑 | 本机实跑 | 11-28 |
| [`700-lian_triangle_pipeline_review_2026-11-28.md`](700-lian_triangle_pipeline_review_2026-11-28.md) | 莲「三角面原始模型」三件套观感评审（拆分无损，拦路虎是拓扑开洞） | 本机实跑（headless EEVEE/Workbench） | 11-28 落档 |
| [`701-lian_route_uv_repaint_experiment_2026-11-28.md`](701-lian_route_uv_repaint_experiment_2026-11-28.md) | 莲三角面 vs 四边面路线：补「UV 重绘」实测 | 本会话实测 | A 选项落地见 `702` |
| [`702-lian_atlas_delivery_2026-11-29.md`](702-lian_atlas_delivery_2026-11-29.md) | 莲图集版落地到交付件：103 碎图打包 1 图集，draw call 103→1 | 本机实跑（无头） | 11-29 |
| [`703-viewer_probe_wiring_gap_2026-12-01.md`](703-viewer_probe_wiring_gap_2026-12-01.md) | 形变页探针接线缺口：5 条探针×页面接入矩阵 + 「页面绿但不可用」三件实锤 + 台账 R24 落地/收口（接缝真值并进 defect/anim 导出 schema） | 双子代理只读审计 + 主代理复算 | 12-01 建 |
| [`704-GLB_variant_check_2026-12-01.md`](704-GLB_variant_check_2026-12-01.md) | **GLB 变体进控制台**：`part_peek`/`obj_three` 纯 stdlib 支持 + `status_scan`/`variant_scan`/`viewer_serve`/变体页接线；百可花 v1/v3/v4 三版 3D/四版同框实测 + 跨源泄漏与取景两修 | 本机实跑（8199 GUI 全动线 + 四项回归） | 12-01 建 |
| [`705-genintake_batch_registration_2026-12-01.md`](705-genintake_batch_registration_2026-12-01.md) | **生成批登记一条命令 `run.py genintake`**：14 分入库轮的耗时拆解（~15 条散命令 / 同批文件解析 4~5 遍 / 119 §五 有规范无入口）→ 解包改名（121 防骗名）+ 逐件体检 + 两两 Δ + 刷 status/变体页 + 可贴表收进单进程，零新判据；静羽 p2.0 实测 39.5s、与手敲读数逐项吻合 | 本机实测（同批 zip 端到端 + 上轮值对照） | 12-01 建 |
| [`111-rigfit_objdiff_docslint_2026-11-28.md`](111-rigfit_objdiff_docslint_2026-11-28.md) | `rigfit`（绑前预检）+ `objdiff`（两版 OBJ Δ表）+ `docslint`（docs 引用检查） | 本机实跑 | 11-28 |
| [`117-lian_tripo_rig_retarget_2026-11-29.md`](117-lian_tripo_rig_retarget_2026-11-29.md) | 莲 Tripo 三角面件全链实录：103 碎件剥骨重绑 + 三动作重定向一次跑通 | 本机实跑（无头全链） | 11-29 |
| [`118-route_c_unicorn_2026-11-29.md`](118-route_c_unicorn_2026-11-29.md) | 独角兽路线C实录：FBX 底模 + GLB 高模烘焙 → 自家绑骨 → 重定向 | 本机实跑 | 11-29 |
| [`119-route_generation_part_policy_2026-11-29.md`](119-route_generation_part_policy_2026-11-29.md) | **生成件处理口径定调（路线总纲）** + §五多变体登记规范 | 汇总既有实跑（113–118/200/601/603） | 11-29 |
| [`120-isomorphic_redo_sop_2026-11-29.md`](120-isomorphic_redo_sop_2026-11-29.md) | 同构模型重做链 SOP（手抄收敛成公共脚本，人看分叉点显式标出） | 本机收敛实跑 | 11-29 |
| [`121-unicorn_ijn_tripo_redo_2026-11-29.md`](121-unicorn_ijn_tripo_redo_2026-11-29.md) | 战舰少女-独角兽 Tripo 重做线（素材盘点只看文件名是盲区的反例） | 本机实跑 | 11-29 |
| [`122-shared_pipeline_tools_2026-11-29.md`](122-shared_pipeline_tools_2026-11-29.md) | Tripo 重做线共享管线工具收拢账（第三份 copy 出现即收拢） | 本机实跑 | 11-29 |
| [`900-pipeline_overview_2026-11-29.md`](900-pipeline_overview_2026-11-29.md) | **全树总览（活文档）**：S0–S6 + 快车道 + 12 资产现状表；重大变化时顺手更新 | 机读+手写快照 | 11-29 |
| [`123-deform_attribution_prior_art_2026-11-29.md`](123-deform_attribution_prior_art_2026-11-29.md) | 形变归因方法的先例普查（是否重复造轮子） | 网络检索（arXiv/ACM/教材/插件发布页） | 11-29 |
| [`144-plugin_repos_survey_2026-11-30.md`](144-plugin_repos_survey_2026-11-30.md) | 插件来源普查：哪些插件能 git 拉、哪些只能手装（落盘+sha256 纪律） | 本会话实测（git ls-remote） | 11-30 |

## 按用途读

- **进门这份资产该长什么样 / 现在处于流程哪一步、下一步是什么** → `002-ASSET_STANDARD.md` + `003-PIPELINE.md`（S0–S6 状态机）；**建全新角色骨架（别手搓 mkdir）** → `run.py new-asset X`（`142` E6，viewer F10）
- **要进引擎/VRM 复用现成动画还缺什么** → `002-ASSET_STANDARD.md` §十（DEF-* 中间件 → 最终产物五步缺口清单，2026-11-28 定调暂不动手）
- **生成侧：文件怎么被 AI 搓出来的 / 拿回来先做什么** → `004-GEN_SIDE_NOTES.md` + `006-AI_PIPELINE_NOTES.md` + `005-VRM_TUTORIAL_PIPELINE.md`；**生成件处理口径总纲（白模定位/四边面/拆件贴图形态/件→骨绑定分路）** → `119-route_generation_part_policy_2026-11-29.md`（结论全部挂 113–118 实跑证据）；**拿回来一批 zip/变体怎么登记进门（一条命令）** → `705-genintake_batch_registration_2026-12-01.md`（`run.py genintake`）
- **想换一条「无 UV、零积分、代码生成」的产线（体素/Q 版）/ 想知道体素件为什么过不了形变闸门** → `108-voxel-chibi-route_2026-11-28.md`（实跑数字 + 7 仓库验活 + 三个坑）；**想给已有资产减面降档 / 存量网面体素化** → `109-voxelize_existing_2026-11-28.md`（5 档全 PASS，3 cm 档 89 KB / 2,218 面，两个硬前提 + 四个坑）；**参考图提示词抄哪份、手办图那套该不该用**（生成网格 vs 投影贴图两条口径）→ `107-genref_prompts_2026-11-28.md`
- **柳下书 VRM 教程逐集细看（论文级长文档，15 篇）/ 面数预算怎么定 / 出 VRM 皮套走哪 10 步** → `vrm-tutorial/00-总纲-面数预算与全流程.md`（入口，含面数预算专章+全流程拓扑+逐集「能搬什么」）；逐集手法速查回 `005-VRM_TUTORIAL_PIPELINE.md`
- **布线选型：四边面 vs 三角面 vs 智能拓扑 / 智能拓扑能不能跳过重拓扑** → `009-topology-wireframe.md`（2026 面数分流表）；**拆件加速：按 UV 岛选块（拆头发 15min→1min）** → `403-tripo-rework-ledger.md` §4（UV 岛并查集算法 + bmesh 复刻，已接进 image-to-3d skill 183 行）；**Tripo 角色值不值得跑 / 返工账** → `403-tripo-rework-ledger.md` §1（实战：Tripo 贴图一坨、SP+ARP 权重还得搓、最后买可商用）
- **要照「虚幻茅场 / openagi」那套跑（爬虫→生成→拆件→贴图→动画→UE）** → `010`–`014`（五篇，全部由 B 站字幕整理，逐句原话 + ASR 勘误都标了）；**UV 岛并查集算法实现**看 `403-tripo-rework-ledger.md` §4，**仓库 docs/ 实测结论**看 `006-AI_PIPELINE_NOTES.md` §五；**这五篇怎么落进流程**（哪个阶段翻哪一节、什么条件下才准用）→ `003-PIPELINE.md`「教程 → 阶段分发表」；**他的视图工坊真跑起来值不值**（本地起页面 + 丛雨 945 岛实测：多视图/深度/遮罩可用、回投 52% 塌）→ `106-view_workshop_trial_2026-11-28.md`
- **看 yuuki64 小克那篇 VRChat 教程到底能抄多少** → `015`（原文完整落档，不背书判据）+ `006` 第六条（能搬三条 / 存疑四条，全挂证据）。**不进 `003` 分发表**：它没有新数值判据；结构图 + PS 蒙版对齐那两条搬进 `405`/`106`，Tripo 分件贴图那步先数 UV 岛再决定。
- **智能网格（quad remesh）OBJ 进门** → `400-honami_obj_health_2026-11-28.md`（另见 `600-luhua_obj_health_2026-11-28.md` 的独立复现）；**单图 PBR 路径进门**（obj_peek 三数全 0 免焊）→ `500-koharu_rigify_delivery_2026-11-28.md` §一
- **立绘重出参考图喂生成端补缺件（手指/发丝/眼窝）** → `502-koharu_refit_aposeless_2026-11-28.md`（提示词两坑 + 新旧顶点对比 + 拓扑变了必须重绑）
- **贴图阶段（S5）走哪条路线** → `404-fangnai_texture_trials_2026-11-28.md`（底色/反投/Tripo 三路实测 + 岛数前提）+ `405-fangnai_texture_figurine_pipeline.md`（手办图输入标准与四视图对齐）+ `104-appearance_bake_2026-11-28.md`（零 UV 底色烘焙）+ `602-luhua_texture_trials_2026-11-28.md`（芦花取色五版对照）；**先数岛定路线（岛>200 禁采样型取色）** → `uv_peek.py x.obj` / GLB 用 `glb_uv_peek.py x.glb`（AGENTS §贴图阶段入口）
- **判断某个形变超线是绑定问题还是动作问题** → `103` §形变归因（三探针 + 折算标签 + 实测：idle 全安全 / afraid-angry 才崩）；**先查有没有现成做法（指标撞在哪、折算为什么不建议继续投入、临界角怎么用、现成工具能不能替）** → `123-deform_attribution_prior_art_2026-11-29.md`
- **要不要上 autorig / ARP / Rigify** → `100-AUTORIG_TRIALS.md`；绑不动时先看 `200-ch_congyu_refit_trials.md`
- **Rigify metarig 怎么摆不炸（5.2 骨名 / connect chain / 关节反推）** → `500-koharu_rigify_delivery_2026-11-28.md` §二三；**抄模板前量本件轴向（VAST 件每件朝向不同）** → `201-congyu_rigify_redo_2026-11-28.md` §一
- **给 Rigify 骨架打动作键 / 存量 animated.glb 播起来不动** → `102-matsuri_anim_ikfk_2026-11-28.md`（IK_FK=1.0 + GLB 轨道 span 验真）；**动画在引擎里播起来到底真不真（观感验证 + headless 渲帧两坑）** → `402-fangnai_walk_dynamic_2026-11-28.md`
- **heat 全零 / 二级链骨在 GLB 里断成根关节 / neutral_bone** → `601-luhua_rig_2026-11-28.md`（`_rigcheck/rig_fixup.py` 四件套）；**链密度怎么调、参数扫描怎么跑** → 同文档 §方法设计+两轮实测（`sweep_driver.py` 脚手架在资产 `.work/`）
- **heat 部分顶点拿不到权重 / .blend 判 BLOCKED 但 GLB 看着没事** → `201-congyu_rigify_redo_2026-11-28.md` §三（最近骨补权已内联 `.work/rig_congyu_v3.py`；v2 独立脚本 `fix_weights_v2.py` 是错轴版留档）
- **出门前用数字证明没坏** → `001-RIGCHECK.md`（判据、五条检测、`.blend` vs GLB 的坑）+ `_rigcheck/reports/*.json`（读数）
- **同一个词不知道指哪个（交付指针 vs 阶段指针、两个台账、峰值 vs 撕边最多、五种新鲜度）** → `017-GLOSSARY.md`（规范词 + 别名映射，附全仓实测次数与复算命令；历史文档里的别名不批量替换）
- **不知道该用哪个 `_rigcheck` 工具** → `016-tool_index_2026-11-29.md`（<!--auto:tool-count-short-->131<!--/auto--> 个工具五层分流全景表：编排/秒检/探针/渲染/存档）
- **要向人指出「哪里坏了」（超线边/接缝在模型哪个位置、绑了哪根骨）** → `105-defect_viewer_2026-11-28.md`（defect_export 三条命令 + three 叠加页，缺陷审查开 X 光）
- **要改查看器/控制台布局，或问「为什么打开先见全库、白模该看哪页」** → `141-viewer2_stage_console_2026-11-29.md`（阶段页面与红线原则）+ `142-viewer2_impl_plan_2026-11-29.md`（施工记录与 R13 补记）；**当前启动、完整 API 契约与剩余边界** → `105-defect_viewer_2026-11-28.md`；**改前后端契约/读数匹配/探针挑选** → `146-viewer-codedesign_fix_2026-11-30.md`（R13 落地证据）；**变体页四版同看/全版矩阵/白模专用面板** → `155-variant_workspace_redesign_2026-11-30.md`（C→A→B 三条质疑的根治）；**纯 GLB 生成源怎么进变体页/3D 诊断** → `704-GLB_variant_check_2026-12-01.md`（GLB 读取与跨源过滤）；**改封面/各阶段渲染落点/renders 清单** → `158-render_landing_single_source_2026-11-30.md`（一阶段一域 + 单一事实源，封面 3D 主图 + 立绘角标）；**多服装/多生成源串显示、身份维度** → `159-asset_dimensions_outfit_generation_2026-11-30.md`（三层归属 + 两级选择器，台账不炸）；**分件为何不再单开阶段入口 / 变体页第五 tab** → `161-parts_tab_merge_2026-11-30.md`（选择态合一 + 深链兼容）；**白模 3D 该诊断什么 / 判据分色 / 点件看判据** → `162-white_model_diagnosis_modes_2026-11-30.md`（五种单选 + 动态指导栏）；**形变页看不懂怎么操作 / 三个 tab 各答什么 / 读数是谁的** → `163-defect_pane_tabs_2026-11-30.md`（概览先落地 + 数据源分组 + 归属黄条）；**tab 要不要塞标题行 / shadow 隔离能不能借 / tab 按能力显隐** → `164-variant_tabs_config_gate_2026-11-30.md`（配置驱动 + 门控 + 横滚，不引 shadow）；**还有啥检查该进 tab / UV 最糊岛在哪怎么办** → `165-uv_hot_spots_2026-11-30.md`（热区身高带投影 + 镜像体检为何放弃）；**UV 页三问各自值不值得看 / 某资产为什么进不去 UV 页 / 热区与分色图谁说了算** → `195-uv_panel_utility_2026-12-01.md`（16 份读数的判别力普查 + 门禁认读数不认阶段）；**锐评台账怎么核销（哪条先做、结清留痕、销账命令）** → `196-critique_viewer_arch_2026-12-01.md`（销账队列视图 + schema 2 留痕，界面只读）
- **查看器审计不要整树展开**：先读 `docs/105` 当前契约与 `docs/146` 的改前/改后证据，再按「[每轮注意力预算](#每轮注意力预算2026-11-30)」分片；大源码交给子代理回传结论与定位，主代理只复核关键链。
- **改 `_rigcheck` 工具代码前先翻债务台账**：`docs/147`（Python 工具链审计：P1×5 + A/B/C 档优化项排序，worst_edges/anim_rot_probe/gate 护栏/manifest checks 保全/目录名校验五处正确性缺口）；改前端先看 `docs/160`。
- **接手资产先看现状（阶段/版本链/known_limits/该读什么/.work 有什么）** → `python _rigcheck\run.py brief . --asset X`；**观感裁定/交付验收要每次一样的图** → `python _rigcheck\run.py shots --glb x.glb`（用法与渲染坑都见 `110`）
- **拿到一个「生成端直出贴图」的分件三角面件，想知道能不能直接交付/能不能绑** → `700-lian_triangle_pipeline_review_2026-11-28.md`（拆分是否无损、贴图是否绕过岛数闸门、开洞/浮空件怎么判、**朝向必须先量**）；**已绑交付件想消除 103 碎图 draw call（货架打包成单图集、不重画不重采样糊点）** → `702-lian_atlas_delivery_2026-11-29.md`（Blender 5.2 四坑 + 与 v1 逐毫对照）
- **生成件绑骨前预检会不会撞墙（面数/面骨比/焊接/UV/材质）** → `python _rigcheck\run.py rigfit x.obj|x.glb`；**两版生成件改了什么** → `objdiff a.obj b.obj`；**多变体逐件体检数字（件清单/健康/高度带/可疑件）** → `part_peek.py x.obj`（`--compare` 出两版 Δ）；**逐件纯色可视化（件切分/跨件错位一眼看）** → `part_color.py`（Blender 渲）；**docs 引用悬空/忘挂索引** → `docslint .`（判据与误报教训见 `111`，part_peek/color 与 §五登记规范见 `119`）
- **要不要换工具/换格式** → `101-vrmify_contrast_2026-11-27.md`、`006-AI_PIPELINE_NOTES.md` 的待验清单
- **看到模之屋/群里的插件：有没有 git 源、能不能钉版本** → `144-plugin_repos_survey_2026-11-30.md`（分流表 + `git ls-remote` 实测 + 落盘纪律）；**这功能是什么机制、该不该搬** → `145-plugin_concepts_2026-11-30.md`（概念台账 + 抖骨/材质传递两条待验）
- **要库存动画（afraid / angry / agree 等 Tripo 库存 clip）** → `_animlib/catalog.md`（**全项目唯一无法再生的生成端资产**，换机/重装前先确认它还在）；用法与读数见 `131`，提取/应用见 `_rigcheck/animlib_extract.py` / `animlib_apply.py`

## 收录规则

- **经验一律进这里**，包括逐资产的验收报告、试验记录、死路复盘；`_rigcheck/reports/` 只放 json/png。
- **决策不进编号体系**：需要人拍板的事走 [`decisions/`](decisions/README.md)（ADR，有状态 + 验收口径），
  新增一篇就在 `decisions/README.md` 的表里加一行；只有**拍板后的结果**才回到编号文档/资产 `说明.md`。
- 每份新文档落档时在本文件「全量清单」加一行（文档 / 是什么 / 来源 / 状态），并在「按用途读」挂一句。
  **索引行 ≤2 句**（2026-11-30 定）：行内不复制正文细节、坑清单与机器数字，那些只活在文档自身或「按用途读」——
  索引比正文胖 = 每篇文档多一处要同步维护的重复，也是手抄数字漂移的温床。
- 一次性结论若能并进 `AGENTS.md` 就别单开文件；但**只要带数字与复现命令，就值得单开**。
- **结论必须挂证据**（2026-11-28 三改）：渲染图/读数路径或源码行号，缺证据的判断标「未校准」。
  起因：`602` 曾写「v7 全部对」，用户渲染目检 + 源码复核（低饱和门放行白斑、classify_v 规则咬合）当场推翻——
  没挂证据的文档结论，下一轮就会变成幻觉源头。
- **文件名编号规范**（2026-11-28 二改：两位数顺序编号在并行会话下必撞号——21 号当场撞了一次，
  改**百位分段**，段内留 90 个空号）：
  - `001–099` 核心手册（冻结区，基本不加：001 闸门 / 002 标准 / 003 状态机 / 004+ 生成侧与盘点）；
  - `100–199` **跨资产通用方法试验**（autorig、AI 摆位、IK-FK 口径…）；
  - `200+` **逐资产试验记录**，每资产一个百位段：丛雨 200、茉子 300、芳乃 400、小春 500、芦花 600，
    新资产从 700 起顺次领段；段内按时间递增。
  - **新文档选号**：先判类别（手册/通用/某资产），**取该段内最小未用号**——
    「最大号 +1」在并行会话下会各写各的（105 与 116 各自撞成两篇就是这个根因）。
    **严禁与任何现有文件同号（含跨段）**：撞号时 `docs_lint` 直接红，且任何裸引用 `NNN`
    都判歧义（机器检查在 `_rigcheck/docs_lint.py` 的「编号唯一」与「裸编号歧义」两处）。
    日期后缀保留；改名必须全仓改引用（含 `_rigcheck/*.py`）。
