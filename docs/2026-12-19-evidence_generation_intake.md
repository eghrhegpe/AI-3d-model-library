# 2026-12-19 · 证据合卷：生成 / 入库 / 交付

> 主张：生成侧参考图、存储命名、多服饰、交付格式与资产治理证据合卷
> 类型：实测
> 前提：本卷合并 30 篇原始证据；原件保持编号/文件名不变，统一移入 `docs/_archive/`，需要完整读数、命令与复现步骤时按原件号回查。
> 证据：见文末「原件清单」；每行保留原文档头的一句话/摘要，正文只留主题主线结论。
> 边界：本卷不复写原始实验数据，不改原件结论；新读数或冲突先回原件，再更新对应卷。
> 服役：证据
> 状态：2026-12-19 由 30 篇证据合卷；原件已归档

## 主线结论

- 参考图两口径分治（手办图 vs clean lineart），T-pose/clean lineart 是主配方；分件应在参考图阶段解决，不能靠分件提示词补救（107/708/710/734）。
- 存储与交付分层：生成源走「生成源（端-版本）/选项/变体」三层（138/148）；dist 是成品区，绑定成品、权威 asset.json、S4–S6 日记同址（740/1001/742）。
- 多服饰以 files.outfits.<服装> 为真源，顶层保留兼容主指针，状态取最坏；服装目录名对齐官方名，缺口分素材缺口与台账缺口（1001/1010/1011）。
- 选版 v 号是下载顺序不是质量；选版表述用五要素，偏置审计落到 src_sha/freshness/rank_trusted（717/720）。
- 交付/交换默认 GLB，FBX 只在点名时导；VRM 用纯 Python 注入 VRMC_vrm（114/728）；贴图目录与命名见 901。
- 写死资产名、默认目标、检查名单要改成从 status/config 派生（1014–1017）；服装归属由产出端写 outfit、后端打水印、前端按顶栏过滤（746/752）。

## 原件清单（30 篇）

| 编号 | 原摘要 | 原件 |
|---|---|---|
| 107-genref_prompts_2026-11-28 | 生成侧参考图提示词模板（两口径分治：手办图 vs clean lineart） | `107-genref_prompts_2026-11-28.md` |
| 114-fbx_vs_glb_export_2026-11-29 | 导出格式选型实测：交付/交换一律 GLB，FBX 只在点名要时导（COPY+embed 旗标） | `114-fbx_vs_glb_export_2026-11-29.md` |
| 116-tripo_mesh_redo_line_2026-11-29 | Tripo 网格重做线定调 + 芦花全链试点，当晚五件千恋资产全量入库 | `116-tripo_mesh_redo_line_2026-11-29.md` |
| 119-route_generation_part_policy_2026-11-29 | **生成件处理口径定调（路线总纲）** + §五多变体登记规范；§一按现行口径写 G2 网页 UV 网页 Smart UV（Save → 导出 UV-only 件，skill `g2-smart-uv`） | `119-route_generation_part_policy_2026-11-29.md` |
| 138-asset_storage_v2_2026-11-29 | 资产素材存储 v2：服装层 + 参考图槽位 + refs 登记三层（丛雨试点全槽命中） | `138-asset_storage_v2_2026-11-29.md` |
| 148-generation_source_naming_2026-11-30 | **存储 v3 生成源命名**：`生成源（端-版本）/选项/变体` 三层 + 两条归类规则（同拓扑=一份、出处定生成源vs绑定成品）+ 12 件迁移映射 | `148-generation_source_naming_2026-11-30.md` |
| 708-tpose_refimg_success_2026-12-01 | T-pose 参考图炼图配方（芳乃私服）：A-pose/flat colors 是打回配方；侧视偏 3/4 用 strict 90-degree + one eye 修好，宽袖需显式写 sleeve/torso 分离 | `708-tpose_refimg_success_2026-12-01.md` |
| 710-refimg_sop_strategy_2026-12-01 | 立绘→三视图→单图策略表：S0-a~f 六步（立绘合规→一次出三视图→裁图 pad 1024²→分区核读→水印核查→merge 登记），含提示词与三条红线。 | `710-refimg_sop_strategy_2026-12-01.md` |
| 713-outfit_local_gen_src_support_2026-12-01 | 服装层内生成源支持（B 方案）：`status_scan` 三处修同名串与 outfit 字段、`app.js` visibleGens 双维过滤，多服饰生成源归属按服装层。 | `713-outfit_local_gen_src_support_2026-12-01.md` |
| 715-multi_outfit_breakpoints_2026-12-01 | 多服饰断点矩阵：五条链各自的单服装假设逐条列清；本轮修 overlay --outfit、refs 登记、主指针优先、跨生成源读数加前缀，交付指针见 1001 | `715-multi_outfit_breakpoints_2026-12-01.md` |
| 716-refimg_outfit_crosstalk_2026-12-01 | 参考图页串素材：主服装在顶层、refs.outfits 只登记旁套时推测图归属丢失；修隐式主服装 tab + 归属判据改为「注册过或含参考图/」，实跑 UNOWNED=[] | `716-refimg_outfit_crosstalk_2026-12-01.md` |
| 717-version_selection_statement_spec_2026-12-01 | 选版推荐五要素表述：基准版≠最优、判据分级、读数带口径、留局部重绘出口、给可复核命令；核心是选加工起点而非定稿，未选版留作零件库。 | `717-version_selection_statement_spec_2026-12-01.md` |
| 720-variant_selection_bias_audit_2026-12-02 | 选版偏置审计：v 号 = 下载顺序不是质量；真偏置在别处——同版派生件排序键逐位相等，名次由文件名字典序决出；落地 src_sha/freshness/rank_trusted | `720-variant_selection_bias_audit_2026-12-02.md` |
| 728-vrm_inject_tool_2026-12-02 | 给已导出的 rigged GLB 纯 Python 注入 `VRMC_vrm` 扩展（52 骨语义映射），不动几何/权重/动画，探针数字逐毫一致。 | `728-vrm_inject_tool_2026-12-02.md` |
| 734-part_prompt_landscape_2026-12-02 | 分件从来不靠「分件提示词」解决——上游竞品（Charakuru / cxp-character-forge）的做法是参考图阶段就拆成多部位零件、一体生成后按部件分组分别出图；提示词只写全局描述，起作用的是每个部位的前后参考图。 | `734-part_prompt_landscape_2026-12-02.md` |
| 740-dist_deliverable_split_2026-12-04 | dist 仓从「冻结壳」改判为**成品区**——绑定成品字节、权威 `asset.json`、S4–S6 日记三者同址；资源区（assets）禁止再塞成品/状态/交付日记；8 资产日记按阶段无损拆成两本（assets 管 G0–G4、dist 管 S4–S6），互设指针，历史小节原文搬移不改写 | `740-dist_deliverable_split_2026-12-04.md` |
| 742-repo_ownership_crossmachine_2026-12-04 | 六仓职责边界与跨机流转纪律：子代理按路径语义读对应仓、不越界；跨机靠 clone+Release+指纹（文档带 `docs/740`、blend 随成品仓、glb 按需 Release）。 | `742-repo_ownership_crossmachine_2026-12-04.md` |
| 746-读数服装归属单一判据与顶栏收敛 | 把 UV/贴图/形变/选版读数在后端统一打上服装水印，前端只按顶栏服装过滤，杜绝开发和服时看到校服的 UV、贴图或姿态数字 | `746-读数服装归属单一判据与顶栏收敛.md` |
| 752-产出端写服装归属与存量读数补齐 | 白模靠源路径自带服装层天然收敛，形变/贴图读数的「特殊」是工具落盘时抹掉服装层——给产出端加 outfit 字段并补齐 177 份存量，viewer 不再靠推定 | `752-产出端写服装归属与存量读数补齐.md` |
| 901-贴图存放与命名规则_2026-12-14 | 每套服装只有一种贴图摆法：目录名只描述「来源 + 分辨率 + 变体」，文件名只描述「件 + 通道」。 | `901-贴图存放与命名规则_2026-12-14.md` |
| 1001-multi_outfit_delivery_schema_2026-12-01 | 多服饰交付 schema：单 `asset.json` + `files.outfits.<服装>`；顶层 `files` 保留兼容主指针 + `primary_outfit`，每套独立 `checks/known_limits`，状态取最坏。 | `1001-multi_outfit_delivery_schema_2026-12-01.md` |
| 1010-outfit_naming_official_vs_guess_2026-12-05 | 千恋六角色的服装目录名有 7/13 不是官方名（「和服」类名盖住了私服/刀服），先逐件钉死官方标签与对应关系，再分批改名。 | `1010-outfit_naming_official_vs_guess_2026-12-05.md` |
| 1011-asset_library_gaps_2026-12-05 | 服装目录名与参考图文件名已经对齐官方设定集，剩下的问题分两类——**素材缺口**（官方有、库里没有）和**台账缺口**（有目录、没登记），都不是改名能解决的。 | `1011-asset_library_gaps_2026-12-05.md` |
| 1012-unicorn_rebind_p2_runbook_2026-12-05 | 交付件字节已在 12-03 清仓时真丢，必须重出；p2 线素材齐全、45.8k 底模与 `121` 读数逐项对上，重跑即可，高精度线（1.43M tri）弃用。 | `1012-unicorn_rebind_p2_runbook_2026-12-05.md` |
| 1014-hardcoded_asset_name_gate_2026-12-05 | `docs/773` 轴 2 的病根不是「有人写了名字」，而是**没有一条能自动判「这个文件该不该出现具体名字」的规则**——于是官方设定集推翻服装名时，只能靠人搜一遍（`docs/772` 就是这么过的）。现在这条规则有了：判据从 `status.json` 派生，只罚增量。 | `1014-hardcoded_asset_name_gate_2026-12-05.md` |
| 1015-tripo_exception_table_2026-12-05 | `docs/1014` 把「写死名字」的闸门立起来了，但那 77 处不是垃圾，是**一张还没搬进数据的资产例外表**。这一步把最大的一块（Tripo 线的 `anim` / `sym` 两腿，17 处）搬进 `configs/tripo_pipeline.json`，并用快照测试把「一个字符都不许变」钉住。 | `1015-tripo_exception_table_2026-12-05.md` |
| 1016-joints_sym_scan_2026-12-05 | `joints/joints_symcheck.py` 原来写死 5 条 `…/.work/tripo_redo/joints.json`。名单不会跟着资产长，于是新件/换了 `.work` 子目录的件**永远不被查**——而输出看起来完全正常。改成扫盘后，读数一落盘就自动进检查，原来那 5 条一条不丢。 | `1016-joints_sym_scan_2026-12-05.md` |
| 1017-check_default_targets_2026-12-05 | `--asset` 的默认值写死某件资产，是「名单」病的一个变体（`docs/1016`）——改名之后默认目标直接 404，人改一个字符串、下一件再忘。这一步把 10 个检查件的默认目标改为按**性质**从 `status.json` 派生，当前数据下派生结果与原来的字面量**逐件相同**，所以页面行为不变。 | `1017-check_default_targets_2026-12-05.md` |
| 1199-绑定阶段共享脚本清单 | 清空 `.work/` 之前的共享脚本交接单——20 项逐条给「消失后还能不能跑」的判据与体检入口 | `1199-绑定阶段共享脚本清单.md` |
| 2026-12-12-外部对照-hello-3dneko | **hello-3dneko 的强项是"模型返回之后的五步合成链"（重拓扑/UV/烘焙/反投/表情/发束），我们的强项是"可追责的验收链"；差的是能判的对象，不是判据。** | `2026-12-12-外部对照-hello-3dneko.md` |
