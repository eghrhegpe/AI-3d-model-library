# gen-2 — 代际归档（100–199 段「服役=证据」，共 69 篇）

> 一句话：**第二代试错记录**（11-28~12-01 的 UV/defect/tripo/viewer 首轮试验与调研），结论已并入 `002`/`003`/各 hub 页与后续判据页。
> 服役：归档（不进 `docs/_archive/INDEX.md` 全量清单，不做头部四行与 doclint 判据；编号仍参与「引用存在性」判定）
> 来源：`docs/*.md` 原位迁入（2026-12-09 D13 第二刀，编号不变）
> 状态：2026-12-09 归档；正文对编号的文字引用（`` `160` ``、`docs/183-…`）按本表回查

**回查表**（编号 → 文件；原 `docs/<编号>` 路径已失效）

| 编号 | 文件 | 是什么 |
|---|---|---|
| 102 | [`102-matsuri_anim_ikfk_2026-11-28.md`](102-matsuri_anim_ikfk_2026-11-28.md) | 茉子 idle/walk 交付 + Rigify IK 吞 FK 键实锤（打键前 IK_FK=1.0） |
| 103 | [`103-smart_metarig_trial_2026-11-28.md`](103-smart_metarig_trial_2026-11-28.md) | ARP AI 关节检测自动化 metarig 摆位试点（茉子）+ random_pairs 不可复现 |
| 104 | [`104-appearance_bake_2026-11-28.md`](104-appearance_bake_2026-11-28.md) | 零 UV 生成件底色烘焙管线（S5，丛雨跑通，三坑） |
| 105 | [`105-defect_viewer_2026-11-28.md`](105-defect_viewer_2026-11-28.md) | 缺陷定位工具（defect_export + three 叠加渲染，X光 + 拾取归因） |
| 106 | [`106-view_workshop_trial_2026-11-28.md`](106-view_workshop_trial_2026-11-28.md) | 视图工坊（openagi multiview）落地实测（丛雨 945 岛，回投塌） |
| 108 | [`108-voxel-chibi-route_2026-11-28.md`](108-voxel-chibi-route_2026-11-28.md) | 体素 Q 版路线实跑（丛雨配色版真跑通）+ 形变闸门对体素风不适用 |
| 109 | [`109-voxelize_existing_2026-11-28.md`](109-voxelize_existing_2026-11-28.md) | 存量网面体素化实测（5 档全 PASS）+ 两个硬前提 + 四个坑 |
| 112 | [`112-voxel_three_routes_2026-11-28.md`](112-voxel_three_routes_2026-11-28.md) | 体素化三条路线实测：只有手工逐格码能产出真正的体素角色 |
| 115 | [`115-tripo_fbx_anim_retarget_2026-11-29.md`](115-tripo_fbx_anim_retarget_2026-11-29.md) | Tripo FBX 库存动画重定向（试点→五资产批量），泛化 `rtt_tripo.py` |
| 118 | [`118-route_c_unicorn_2026-11-29.md`](118-route_c_unicorn_2026-11-29.md) | 独角兽路线C实录：FBX 底模 + GLB 高模烘焙 → 自家绑骨 → 重定向 |
| 120 | [`120-isomorphic_redo_sop_2026-11-29.md`](120-isomorphic_redo_sop_2026-11-29.md) | 同构模型重做链 SOP（手抄收敛成公共脚本，人看分叉点显式标出） |
| 121 | [`121-unicorn_ijn_tripo_redo_2026-11-29.md`](121-unicorn_ijn_tripo_redo_2026-11-29.md) | 战舰少女-独角兽 Tripo 重做线（素材盘点只看文件名是盲区的反例） |
| 122 | [`122-shared_pipeline_tools_2026-11-29.md`](122-shared_pipeline_tools_2026-11-29.md) | Tripo 重做线共享管线工具收拢账（第三份 copy 出现即收拢） |
| 124 | [`124-generation_source_naming_2026-11-29.md`](124-generation_source_naming_2026-11-29.md) | 生成件命名规范（目录名写「生成端-版本」）+ 通用驱动 `tools/rig/gen3d_drive.py` |
| 126 | [`126-sym_expr_anim_void_2026-11-29.md`](126-sym_expr_anim_void_2026-11-29.md) | sym 交付件表情动画真空（诊断存档，问题已修复，见 `133`/`134`/`135`） |
| 128 | [`128-hunyuan_single_view_four_2026-11-29.md`](128-hunyuan_single_view_four_2026-11-29.md) | 混元单图版四资产首版对照 + 输入图三条实操 |
| 130 | [`130-tripo_rig_verdict_2026-11-29.md`](130-tripo_rig_verdict_2026-11-29.md) | Tripo 自带绑定判词：「不用它的骨，只用它的动」+ `rig/rig_anatomy.py` |
| 131 | [`131-animlib_tripo_stock_2026-11-29.md`](131-animlib_tripo_stock_2026-11-29.md) | Tripo 库存动画抽成资产无关库（3 条）+ 自动映射；每条 clip 单一来源铁律 |
| 134 | [`134-dead_anim_fix_2026-11-29.md`](134-dead_anim_fix_2026-11-29.md) | 修掉三件死动画 + 补齐 `131` 库动作 + 真因果（一根不匹配整段降级） |
| 135 | [`135-animfill_two_more_2026-11-29.md`](135-animfill_two_more_2026-11-29.md) | 八件动作面收口（全齐 5 段）+ 两条旧账（rig.animations 漏更 / 有材质零贴图） |
| 136 | [`136-tripo_anim_public_scripts_2026-11-29.md`](136-tripo_anim_public_scripts_2026-11-29.md) | Tripo 线动画公共脚本：9 份手抄收敛成 2 份（sha256 逐字节验等价） |
| 137 | [`137-dual_vendor_ab_2026-11-29.md`](137-dual_vendor_ab_2026-11-29.md) | 双供应商同角色 A/B（混元 vs Tripo 同口径出表） |
| 139 | [`139-route_uv_compare_glb_uv_peek_2026-11-29.md`](139-route_uv_compare_glb_uv_peek_2026-11-29.md) | 两条生成路线的 GLB 侧 UV 对照（新工具 `glb/glb_uv_peek.py`） |
| 140 | [`140-defect_viewer_audit_2026-11-29.md`](140-defect_viewer_audit_2026-11-29.md) | 控制台三教程对照质疑 + 预览器定位与局限性分析 + 两洞修复 |
| 141 | [`141-viewer2_stage_console_2026-11-29.md`](141-viewer2_stage_console_2026-11-29.md) | **控制台 2.0 功能清单与 E5 走查**：单角色阶段控制台 F1–F9；历史匹配热修已由 R13 替代 |
| 142 | [`142-viewer2_impl_plan_2026-11-29.md`](142-viewer2_impl_plan_2026-11-29.md) | **控制台 2.0 施工计划与记录**：E1–E6 环节 + D1–D5 决策点；R13 修复补记 |
| 143 | [`143-distribution_test_2026-11-30.md`](143-distribution_test_2026-11-30.md) | 纯逻辑脚本分发测试（worktree + `python -I` 复现 GBK 恶劣环境），修 6 类可分发性缺陷 |
| 144 | [`144-plugin_repos_survey_2026-11-30.md`](144-plugin_repos_survey_2026-11-30.md) | 插件来源普查：哪些插件能 git 拉、哪些只能手装（落盘+sha256 纪律） |
| 145 | [`145-plugin_concepts_2026-11-30.md`](145-plugin_concepts_2026-11-30.md) | **插件功能概念台账**（两批截图）：四条判定规矩 + 八主题域 20 条概念；★抖骨三测（5.2 注册√/自带 bake 崩；**2 段补骨+软边界：动作 −4~−7%、单骨 292→80.5mm、全局最坏回到基线 1 |
| 146 | [`146-viewer-codedesign_fix_2026-11-30.md`](146-viewer-codedesign_fix_2026-11-30.md) | **查看器代码设计优化（R13 落地）**：归属/匹配链/gate 单源/探针按骨架名选/富化下沉/前端可重入渲染 + `run.py serve` 与 doctor 契约闸；★否掉「骨名重叠认资产」（八件恒 0.97  |
| 147 | [`147-py_toolchain_audit_2026-11-30.md`](147-py_toolchain_audit_2026-11-30.md) | **Python 工具链多子代理审计**（编排/服务/探针/台账四片）：P1×5（worst_edges 绕 riglib 硬编码 9mm、anim_rot_probe 裸挂 action 不绑 slot、`gate`  |
| 151 | [`151-simulate_new_user_variant_gap_2026-11-30.md`](151-simulate_new_user_variant_gap_2026-11-30.md) | **模拟新用户动线**：素体进门只见数字不见图 = v3 多层 model_dirs 契约断（四处修）；分色图已落地为变体页按需渲（`/api/render-variant` + env.blender 配境指导） |
| 152 | [`152-viewer_ai_contract_2026-11-30.md`](152-viewer_ai_contract_2026-11-30.md) | **查看器 AI 操作契约**：无障碍审计结论（无 ARIA/键盘/focus）+ 第一轮落地（`contract.json` 清单 84/7/5、姿态与图层进 URL、超线边读数表文本出口、`__V.snapshot( |
| 153 | [`153-variant_advice_three_2026-11-30.md`](153-variant_advice_three_2026-11-30.md) | **白模建议引擎 + 变体页 3D**：`part_peek` suspect/y_band 组装「送生成端局部重建」建议（119 口径；「四边面→UV拓展」旧分流作废）；`tools/part/obj_three.py` 纯 Python  |
| 154 | [`154-viewer_a11y_2026-11-30.md`](154-viewer_a11y_2026-11-30.md) | **查看器无障碍（第二轮）**：152 §五 五条全落（ARIA 20 条属性、键盘 9 键、focus 陷阱/交还、prefers-reduced-motion、接缝形状冗余）+ `contract.json` 加 a |
| 155 | [`155-variant_workspace_redesign_2026-11-30.md`](155-variant_workspace_redesign_2026-11-30.md) | **变体工作区重做（C→A→B）**：白模专用面板（不借形变页 10 开关）、四版同看（单 renderer + scissor 四象限 + 共享相机同步转/缩）、全版矩阵（y_band 五档 × 变体，suspect  |
| 157 | [`157-backup_cleanup_2026-11-30.md`](157-backup_cleanup_2026-11-30.md) | 备份清理（并行会话线，未复核） |
| 158 | [`158-render_landing_single_source_2026-11-30.md`](158-render_landing_single_source_2026-11-30.md) | **渲染落点规范 + 单一事实源**：S0–S6 一阶段一域；`status_scan` 生成 `renders` 清单（role=cover/design_basis 等）下发，封面主图翻成 S1 分色 3D、立绘降角 |
| 159 | [`159-asset_dimensions_outfit_generation_2026-11-30.md`](159-asset_dimensions_outfit_generation_2026-11-30.md) | **资产次级维度（服装 × 生成源）**：身份三维被压扁成单 dir 的根治——主档仍 12 项，`outfits[]`/`generations[]` 从 refs 与磁盘目录名只读派生；页头两级选择器、角标按服装取图 |
| 160 | [`160-viewer_quality_audit_2026-11-30.md`](160-viewer_quality_audit_2026-11-30.md) | **查看器代码质量多子代理审计**：前端 P1–P10（TDZ 温床/`__V` 无契约/单文件 2454 行/状态双源/dispose 手工配对）+ 后端 `mode` 零校验/new-asset 吞错/校验重复；R1 |
| 161 | [`161-parts_tab_merge_2026-11-30.md`](161-parts_tab_merge_2026-11-30.md) | **分件预期并入变体页第五 tab**：阶段轴删独立分件入口（8→7），逐件表搬进变体页并共用 `_vFocus` 选择态与生成源过滤；新增 `vtab` 深链、兼容旧 `?tab=part`；顺手修无图卡片点不开 3D |
| 162 | [`162-white_model_diagnosis_modes_2026-11-30.md`](162-white_model_diagnosis_modes_2026-11-30.md) | **白模 3D 诊断模式**：两个互斥开关改五种单选（素模/连通块/可疑件/判据分色/高度带）；摘要=身份、图例=颜色语义、指导栏=下一步动作三分；`obj_three` 补 flags/bands 逐顶点数组（零新指标 |
| 163 | [`163-defect_pane_tabs_2026-11-30.md`](163-defect_pane_tabs_2026-11-30.md) | **形变页三 tab（概览 / 3D 定位 / 读数表）**：概览先落地（四卡 + 姿态排行点行进 3D 并聚焦）、数据源按「本资产/其他资产/不可渲染」分组、读数归属提示条三 tab 共用；顺手修 `p.bones[0 |
| 164 | [`164-variant_tabs_config_gate_2026-11-30.md`](164-variant_tabs_config_gate_2026-11-30.md) | **变体页五 tab 配置驱动 + 能力门控**：四处硬编码收成 `V_TAB_SPECS` 一份（DOM/显隐/键盘/深链/门控同源）；不足 2 版禁 4模同框、原因条独立成行；窄屏横滚；顺手修切 tab 不写 URL |
| 165 | [`165-uv_hot_spots_2026-11-30.md`](165-uv_hot_spots_2026-11-30.md) | **UV 热区定位**：最糊岛从数字变可点部位——身高带 2D 投影（不叠 3D 避免 GLB/OBJ 串源）+ 点选详情 + 橙色处置栏；镜像体检三种口径实测不成立故放弃；零新指标 |
| 166 | [`166-defect_pane_function_audit_2026-11-30.md`](166-defect_pane_function_audit_2026-11-30.md) | **形变页功能性体检**（不看排版）：同一页两个「超线边总数」（概览 3,431 vs 读数表 7,800，真值 21,292）——探针 `--top-edges/--top-seam` 是 TOP-N 样本却当总数读； |
| 167 | [`167-tab_insights_2026-11-30.md`](167-tab_insights_2026-11-30.md) | **三项补进现有 tab**：预算汇总（同 run.py 口径，指针件非白模）/ 跨关节长壳（bbox 覆盖带数，非重心；实测 3 件）/ 边界边色阶（展示非判据）；无逐顶点 boundary 故不新增 3D 模式 |
| 168 | [`168-weight_source_ab_2026-11-30.md`](168-weight_source_ab_2026-11-30.md) | **权重源 A/B（骨架固定）**：ARP 权重搬 73 骨 → 峰值 −32% 是假象（超线边 +35%、手指 30 骨 0 权重）；骨热 → 超线边 −11% 但手指弥散 205mm。结论：不换权重源，Rigify  |
| 169 | [`169-viewer_split_2026-11-30.md`](169-viewer_split_2026-11-30.md) | **defect_viewer 前端拆分（五批 + 双代理复审）**：3,101 行 app.js → 2,913 行 + util/stage3d/cache/configs/ui 五模块 + viewer.css（i |
| 170 | [`170-autoskin_core_probe_2026-11-30.md`](170-autoskin_core_probe_2026-11-30.md) | **autoskin_core 接口实测 + 体素法适用性判定**：44 必填参数的 dtype 契约、`set_bind_env` 的 RAM 单位是字节、`auto_iters`/`ghost_cull` 实为 bo |
| 171 | [`171-obj_uv_vs_split_2026-11-30.md`](171-obj_uv_vs_split_2026-11-30.md) | **「缺 UV / 分件」两个假设双双证伪 + 撤回 170 归因**：原版 obj 实测 `vt=0`（真无 UV）、`o=0 g=2` 同名（单件非同件）、852 壳 / 16,239 边界边；加 UV 后数组逐元素 |
| 173 | [`173-arp_kimono_hair_failure_2026-11-30.md`](173-arp_kimono_hair_failure_2026-11-30.md) | **ARP 自动权重只适合素体**：用户手工绑的和服件实测，27.1% 顶点离主导骨 >8cm（裙摆挂 `root.x` 最远 238mm、大袖挂 `shoulder` 370mm、长发整片挂 `head.x` 垂到胸下 |
| 174 | [`174-hair_split_rebind_2026-11-30.md`](174-hair_split_rebind_2026-11-30.md) | **长发分件重绑试点**：双马尾 3,217 点原被 head/root/双肩/双腿 6 根骨分食；拆件 + `hair_01/02` 二级骨链（父 `head.x`）+ z 分层权重后，**抬肩 30° 头发位移 0. |
| 175 | [`175-skirt_split_rebind_2026-11-30.md`](175-skirt_split_rebind_2026-11-30.md) | **裙摆分件重绑**：外层百褶 1,224 + 内衬 998 点，原被 `root`/`thigh_twist`/`thigh_stretch` 分食；8 向 × 2 级裙骨链（父 `root.x`）+ 角度扇区插值 + |
| 176 | [`176-sleeve_welded_shell_2026-11-30.md`](176-sleeve_welded_shell_2026-11-30.md) | **大袖=焊合壳，只能平滑不能加骨链**：侧向只有 2 个巨壳（1,877 / 1,340 点，z 0.34~1.00），袖片与躯干/长发同壳，「剥壳重绑」无对象；但袖片骨归属本来正确（96% 主导骨在肩/臂系、每点中位 |
| 177 | [`177-hy31_same_input_multiview_ab_2026-11-30.md`](177-hy31_same_input_multiview_ab_2026-11-30.md) | **同输入图混元 3.1 vs Tripo A/B（剩余 7 角色）**：同一套 T-pose 正/侧/背三视图喂两侧，5/7 件完成（莲/碧蓝独角兽撞每日提交上限 5/5）。混元 5 件全 1-2 连通块/0 边界/0 |
| 179 | [`179-jiangu_animate_trial_2026-11-30.md`](179-jiangu_animate_trial_2026-11-30.md) | **简骨 Animate 0.3.0 试装裁定**：装 BLENDER 5.2 可跑、410 骨零未识别；但核心卖点「独立 IK/FK 层」被 84 条 Rigify BBone 驱动硬拒（`independent.py |
| 180 | [`180-hy31_quad_remesh_split_probe_2026-11-30.md`](180-hy31_quad_remesh_split_probe_2026-11-30.md) | **混元 3.1 件到底能不能"拆"**：先记我用的参数（3.1+Normal+PBR+6万面+三视图多视图）。两种"拆分"别混——兄弟 AI 的连通块拆分实测干净（5 块全 1 块/0 边界、UV 零丢失）但没用（94 |
| 181 | [`181-ledger_over_count_truth_2026-11-30.md`](181-ledger_over_count_truth_2026-11-30.md) | **台账「超线边」是子集和，8 件实测低报 3.6~16 倍**：口径链三处各砍一刀（`probe_deform` 砍 15 → `manifest` 砍 5 → `status_scan` 求和）把「最坏 5 姿态之和 |
| 182 | [`182-hy31_unicorn_component_bind_2026-12-01.md`](182-hy31_unicorn_component_bind_2026-12-01.md) | **混元独角兽五连通件绑定未过闸**：复用交付 Rigify、OBJ 逐岛热权重 5/5 成功，两条长壳 1,653 点加三级发链、两小块 71 点刚性绑胸，最终未覆盖 0；但 GLB 形变 337/474 超线、最坏  |
| 183 | [`183-defect_texture_externalize_2026-12-01.md`](183-defect_texture_externalize_2026-12-01.md) | **defect 读数的贴图外置**：工具仓 pack 22.6 MB 里 `reports/` 占 86%，最贵两件是**同一张 4096² JPEG 被 base64 内联两次**（9 MB）→ 改像素写到读数同目录 |
| 186 | [`186-hy31_geodesic_weight_ab_2026-12-01.md`](186-hy31_geodesic_weight_ab_2026-12-01.md) | **测地权重 A/B**：本地 Dijkstra 表面测地使主体最坏 127.32→102.39mm，证明欧氏抄近路被抑制；但超线边 166,739→292,816，锐化后峰值反弹，局部高度带又误抓袖口。判定：测地只可作 |
| 187 | [`187-hy31_bind_lab_fitlimb_smooth_2026-12-01.md`](187-hy31_bind_lab_fitlimb_smooth_2026-12-01.md) | **混元绑定策略实验台**：统一批量跑 14 组候选，收敛出「四肢实测 DEF 配准 + 分岛 heat + 多轮平滑」路线；smooth32 主体超线 168/438、最坏 62.22mm、超线边 48,624，峰值优 |
| 190 | [`190-hy31_v3_legfit_glb_retarget_2026-12-01.md`](190-hy31_v3_legfit_glb_retarget_2026-12-01.md) | **混元独角兽 v3 腿骨实测与动作重定向**：同名骨从源 GLB 直解世界姿态增量，v2 直接继承旧曲线不可信；v3 将髋/膝/踝/趾改按横截面质心落位，`walk` 超线边 4,599→1,275、侧视腿部不再拧麻花 |
| 195 | [`195-uv_panel_utility_2026-12-01.md`](195-uv_panel_utility_2026-12-01.md) | **UV 贴图面板实用性普查 + 四处修正**：16 份读数按三问轨量判别力——①方法 16/16 常量、②观感 `BLUR_MAJOR` 零命中、③成本唯一给过行动（莲 103 材质、8192² = 268 MB 显存 |
| 196 | [`196-critique_viewer_arch_2026-12-01.md`](196-critique_viewer_arch_2026-12-01.md) | **锐评查看器架构**：台账从只读表格升级为「结论账」形态工作区（`sec=crit` 三视图 tab，本轮落地销账队列）；schema 升 2 的留痕/空壳指标设计 + 只读销账（可复制 CLI）+ 契约与 a11y  |
| 197 | [`197-topbar_outfit_always_visible_2026-12-01.md`](197-topbar_outfit_always_visible_2026-12-01.md) | 顶栏常驻服装徽标 + 双入口同源，单套也显示 |
| 198 | [`198-single_source_of_truth_outfit_audit_2026-12-01.md`](198-single_source_of_truth_outfit_audit_2026-12-01.md) | 渲染器不判服装，断链在派生层；补写 primary_outfit + source 标记 |
| 199 | [`199-topbar_context_single_source_2026-12-01.md`](199-topbar_context_single_source_2026-12-01.md) | 顶栏资产上下文单一化 + 判定认读数内部 src_name 而非 json 文件名，只做减法 |
