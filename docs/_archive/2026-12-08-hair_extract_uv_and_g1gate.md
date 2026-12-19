# Hair 贴图/几何提取与长发 UV/g1gate 合卷（2026-12-08）
> 主张：12-08 hair 线合卷：贴图语义纠偏仅 9.9% 皮肤错配，NPR/程序化底图与 CPU 遮瑕落地；长发按几何连通分量切 `Hair_Long`（7,484 面守恒），4K UV 装不下，g1gate 分位输出冻结。
> 类型：实测
> 前提：1147–1156/1160–1163 与 1183–1195 原篇及四件/裤装实测；原件均在 `_archive/` 保号。
> 证据：两节 14 件与 13 件总览表；W0 语义判据见 `2026-12-07-hair_uv_and_springbone.md`。
> 边界：自动遮瑕只换色非终稿；`g1gate` 无标签未重估阈值、`defect_inv` 未接 deliver、mm 单位未解；长发拆分落地但未改交付动画。
> 服役：证据
> 状态：2026-12-08 落地；2026-12-17 两卷合一，原件入 `_archive/` 保号。

## 一、Hair 贴图重制、几何提取与拆分 CLI（1147–1163）
| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1147 | C 路径程序化发丝 | 不改贴图/不重绘：Object 坐标各向异性噪声 + 花饰遮罩，把布褶/肤色/灰块覆盖成竖向发丝，花饰保留（Eevee 原型） |
| 1148 | B 路径底图 | Blender bake 二次验证失败（UV 坐标 median \|du\|=0.23/\|dv\|=0.44）；改 CPU 光栅化 3D 位置→UV 空间直接算纹理，产 4K 底图可直接当手绘底层 |
| 1149 | NPR 三渲二原型 | 不读贴图：Principled→ShaderToRGB→硬色阶 + 边缘光 + 环绕高光带 + 竖向发丝暗线；单层壳纸片感无法靠 Shader 消除 |
| 1150 | NPR 首版 SOP | 几何/UV 合格、贴图错配时先 NPR 算明暗画稿 → 美术填色 → CPU 烘静态贴图 |
| 1151 | Hair 贴图语义纠偏 | 只保留 hair 块内 basecolor 渲染：白/浅蓝长发 + 头顶花环；块内空白 0.00%、无采样越界；错配仅 9.9% 皮肤，花环 11.9% 属设计 |
| 1152 | 自动遮瑕 | 脚本把 hair 图集 9.9% 皮肤错配压到阈值以下，产只换色底图（非终稿） |
| 1153 | 拆分口径对比 | UV 岛 / 壳级 / 并集覆盖面 4.35% vs 22.35% vs 26.70%；推翻「UV 岛=头发」完备性 |
| 1154 | 几何提取 hair | 355 壳分解 + 壳内高度切一刀：hair_all 5,514 面 / UV 20.16%，反证壳#2 不是头发 |
| 1155 | 真 A′ 独立图集 | 9,558 面实测：4K 填充 55.43% / 2K 55.83%；head_top 实为发顶+刘海不是头骨，输入集据此修正 |
| 1156 | A′ 拆分落地 | 73 顶点组全继承、归一化后不足 1 的顶点 0、面数账 45,367 与源一致；转头 45° 不通过 |
| 1160 | A′ 第三轮 | 黑球=132 个 Rigify 控件（非内衬球）；`Body_hair` 无 head 顶点组（整头挂胸椎），新建 head 组后 45° 转头通过 |
| 1161 | `hair/hair_cut.py` CLI | obj 模式只算账出件；blend 模式真拆+权重+reroot+可选内衬头壳；两模式共用同一面账口径 |
| 1162 | 442 面清单与边界 | 442 面清单属芳乃私服、不能跨资产搬；auto 候选 11 壳挑不出 6 个；头壳改可选件 |
| 1163 | 私服 face 夹具 | 私服 442 面按固定拼接顺序做成独立夹具（face 面 id `[10968,11410)`），断言从 unverified 变 pass 且不污染独角兽 |

### 二、四条落地线

1. **贴图语义与底图**（1151/1152/1147/1148）：先纠偏——错配仅 9.9% 皮肤、花环 11.9% 属设计，块内空白 0；自动遮瑕压到阈值下产可用底图；程序化 C 路径覆写发丝、B 路径用 CPU 光栅化出 4K 手绘底层（Blender bake 在本资产不可信）。
2. **NPR 路线**（1149/1150）：不读贴图先算明暗画稿，再让美术填色、CPU 烘静态贴图；主要边界是单层壳几何的纸片感。
3. **几何提取与 A′ 图集**（1153–1156）：停用 UV 岛口径，改 355 壳分解 + 高度切刀提 hair_all 5,514 面；9,558 面独立图集 4K/2K 填充 55% 级；拆分 73 顶点组全继承、归一化漏点 0、45,367 面账一致。
4. **reroot 与 CLI**（1160–1163）：黑球为 Rigify 控件、head 组缺失是转头 45° 不通过根因，补组后通过；`hair/hair_cut.py` 固化为 obj/blend 双模式；442 面清单只属私服，拆独立夹具 `[10968,11410)` 且不污染独角兽。

### 三、状态与验证

- A′ 拆分与图集：面数账 45,367、73 组继承、归一化漏点 0、转头 45° 通过；2K 仍有 5 个碎块过不了 16px（见 W0 卷），4K 48/48。
- 边界：Blender bake 在本资产二次失败，改 CPU 光栅化/重采样；`hair/hair_cut.py` 的 auto 候选（11 壳挑 ≤6）能力有限，头壳为可选件；私服 442 面夹具独立，不可移植到独角兽。
- 入口：`_rigcheck/hair/hair_cut.py`（obj/blend）、face 夹具测试。

### 四、原件索引（`_archive/`，保号留档）

- [1147-hair_c_procedural_proto_2026-12-08.md](_archive/1147-hair_c_procedural_proto_2026-12-08.md)
- [1148-hair_b_base_underlay_2026-12-08.md](_archive/1148-hair_b_base_underlay_2026-12-08.md)
- [1149-hair_npr_proto_2026-12-08.md](_archive/1149-hair_npr_proto_2026-12-08.md)
- [1150-npr_first_sop_2026-12-08.md](_archive/1150-npr_first_sop_2026-12-08.md)
- [1151-hair_texture_semantics_correction_2026-12-08.md](_archive/1151-hair_texture_semantics_correction_2026-12-08.md)
- [1152-hair_skin_inpaint_2026-12-08.md](_archive/1152-hair_skin_inpaint_2026-12-08.md)
- [1153-hair_split_scheme_compare_2026-12-08.md](_archive/1153-hair_split_scheme_compare_2026-12-08.md)
- [1154-hair_geometry_extraction_2026-12-08.md](_archive/1154-hair_geometry_extraction_2026-12-08.md)
- [1155-hair_a1_atlas_2026-12-08.md](_archive/1155-hair_a1_atlas_2026-12-08.md)
- [1156-hair_a2_split_impact_2026-12-08.md](_archive/1156-hair_a2_split_impact_2026-12-08.md)
- [1160-hair_a3_shell_and_head_reroot_2026-12-08.md](_archive/1160-hair_a3_shell_and_head_reroot_2026-12-08.md)
- [1161-hair_cut_cli_2026-12-08.md](_archive/1161-hair_cut_cli_2026-12-08.md)
- [1162-hair_cut_face442_and_shell_optional_2026-12-08.md](_archive/1162-hair_cut_face442_and_shell_optional_2026-12-08.md)
- [1163-fanai_face_fixture_2026-12-08.md](_archive/1163-fanai_face_fixture_2026-12-08.md)

## 二、长发拆分、UV 裁决、g1gate rev2 与白模口径（1183–1195）
| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1183 | 长发候选统计 | `Body` 无长直发，长条发束全在 `Body_hair`（1,877 面 / 1,142 顶点 / 8 长条块）；整块静默切会撕口 |
| 1184 | manifest 闭合与 UV 提交审计 | `breadth_manifest/1` 6 资产 `problems=0`（23 行、pending 4、suspect 0）；够格切 `klass_for` 但先不切；近 30 天 371 提交里 UV 关键词 23 条=6.2% |
| 1185 | 长发拆分落地 | `stageB_a3.blend` 按几何连通分量切 `Hair_Long`（7,484 面 / 3,811 顶点 / 3 分量）；拓扑完全守恒（开口 252、非流形 14 均为原件，零新增，顶点增量 0） |
| 1186 | UV 面积裁决 | 长发 3D 面积 4,195.7cm²（占 89.8%），现有 UV 已占图集 49.36%；同密度重展需 ~49.4%，4K 图集空白仅 44.96% → 装不下 |
| 1187 | UV 交叉核验封样 | 无可校验切缝（3 分量与其余件共享顶点 0，本就不连通）；真查是跨对象 UV 重叠——`hpack` 层重叠 0 像素（红 49.44% / 蓝 5.68%） |
| 1188 | g1gate rev2 输出契约 | 全库固定 0.02 分位 → 同产线报分位 + 前 3 件带坐标；清单经 `s3_block` 冻进 `checks.g1gate`，判据与阈值未动；n<30 降级、join 率 86.4%、deliver 未跑可见 |
| 1189 | selfint 批量提速 | 扫描/共顶点过滤/穿透判定三段向量化，端到端 14–16×；与逐对版逐件对拍一致，唯一差异是深度下限剔掉 1e-15mm 浮点噪声；`--legacy` 可回退，43 份旧报告未重算 |
| 1190 | 缺陷双轴盘点 | g1gate 在 14 件 GLB 全是 `PASS_WITH_LIMITS`，同批却有 1 万对自交、47 条翻转边、0 件水密；新 `defect/defect_inv.py` 拆「印得出 / 看得见」两独立判词，10 件全 FAIL 两轴；mm 单位未解 |
| 1191 | 碎片 vs 连续壳 | 混元直出不是更干净，是面切成泡沫：60k 面切成 1,437–4,190 壳、每壳中位 3–11 面；碎壳间无连续曲面可互穿，自交读数天然漂亮；tripo 是连续壳 |
| 1192 | 白模范围与读数 | 白模是形体真相锚点：不撒谎（同件白模/贴图轮廓差 5.8%），但回答不了 UV 拉伸/贴图色差/水密/壁厚/内部穿模；须另走几何读数 |
| 1193 | 取景修正与分组 | 先版本标记与列注释再谈取景；上轮「主体占画幅 11%」是面积占比，画高占比实为 86.9%——取景无病，是指标口径病；版本冻结与分组照做 |
| 1194 | clay 标定无对称基线 | 全库找不到 T-pose+无单侧饰物对称基准；镜像 IoU 改用途为同件版本回归量（Δ<0.02）；新增剪影透光洞读数（破洞渲染直接透光） |
| 1195 | clay 钩子现场状态 | 12 件交付 GLB 四视图帧全在 `reports/shots/<stem>/`（front/left/right/back 标准灰模），白模读数可全量回填；deliver 链只有 GLB 无帧，钩子挂 `run.py shots` |

### 二、三条主线

1. **长发与 UV**（1183–1187）：长条发束只在 `Body_hair`，按几何连通分量切 `Hair_Long` 且拓扑零新增；面积裁决给出硬约束——长发占 3D 面积 89.8%，4K 图集空白 44.96% 装不下同密度重展；`hpack` 跨对象重叠 0 像素封样。
2. **g1gate 与缺陷盘点**（1188–1191）：g1gate 改为同产线分位 + 前 3 件坐标并冻结到 `checks.g1gate`（阈值不动，先把读数记下）；`selfint_peek` 向量化 14–16× 对拍一致；发现 g1gate 判词无区分力后另起 `defect/defect_inv.py` 双轴绝对判据（10 件全 FAIL）；混元自交漂亮源于碎壳泡沫（每壳中位 3–11 面）。
3. **白模口径**（1192–1195）：白模只回答轮廓/体积/受光，不回答 UV/贴图/水密/壁厚/内部穿模；取景占比口径纠正（画高 86.9%）；镜像 IoU 无对称基线，降级为同件回归（Δ<0.02）；12 件四视图帧已在盘，钩子挂 `run.py shots` 可回填透光洞等读数。

### 三、验证与遗留

- 验证：`Hair_Long` 切分拓扑守恒、`hpack` 重叠 0 像素、`selfint_peek` 对拍一致 + 8 项测试、`g1gate` 清单冻结、`defect_inv` 10 件双轴全 FAIL、12 件四视图帧存在。
- 遗留：4K UV 装不下长发同密度重展（需更高分辨率/再分配/降密度）；g1gate 无标签、未重估阈值，30 天 UV 提交占比仅 6.2%；`defect_inv` 未接 deliver 且 mm 单位未解；43 份 selfint 旧报告未重算；混元碎壳属生成形态，不能靠自交读数评判；镜像 IoU 只作同件回归，不作质量阈值。

### 四、原件索引（`_archive/`，保号留档）

- [1183-longhair_candidate_stats_2026-12-08.md](_archive/1183-longhair_candidate_stats_2026-12-08.md)
- [1184-manifest_closure_and_uv_commit_audit_2026-12-08.md](_archive/1184-manifest_closure_and_uv_commit_audit_2026-12-08.md)
- [1185-hair_long_split_landed_2026-12-08.md](_archive/1185-hair_long_split_landed_2026-12-08.md)
- [1186-uv_area_verdict_2026-12-08.md](_archive/1186-uv_area_verdict_2026-12-08.md)
- [1187-uv_cross_check_seal_2026-12-08.md](_archive/1187-uv_cross_check_seal_2026-12-08.md)
- [1188-g1gate_rev2_output_contract_2026-12-08.md](_archive/1188-g1gate_rev2_output_contract_2026-12-08.md)
- [1189-selfint_batch_16x_2026-12-08.md](_archive/1189-selfint_batch_16x_2026-12-08.md)
- [1190-defect_inventory_two_axis_2026-12-08.md](_archive/1190-defect_inventory_two_axis_2026-12-08.md)
- [1191-fragmentation_vs_continuous_shell_2026-12-08.md](_archive/1191-fragmentation_vs_continuous_shell_2026-12-08.md)
- [1192-white_model_scope_and_reads_2026-12-08.md](_archive/1192-white_model_scope_and_reads_2026-12-08.md)
- [1193-framing_rev_and_clay_readout_groups_2026-12-08.md](_archive/1193-framing_rev_and_clay_readout_groups_2026-12-08.md)
- [1194-clay_calibration_no_symmetric_baseline_2026-12-08.md](_archive/1194-clay_calibration_no_symmetric_baseline_2026-12-08.md)
- [1195-clay_hook_actual_state_2026-12-08.md](_archive/1195-clay_hook_actual_state_2026-12-08.md)

## 三、原件索引（`_archive/`，保号留档）
- [`2026-12-08-hair_npr_extract_cli.md`](_archive/2026-12-08-hair_npr_extract_cli.md)
- [`2026-12-08-hair_uv_g1gate_clay.md`](_archive/2026-12-08-hair_uv_g1gate_clay.md)
