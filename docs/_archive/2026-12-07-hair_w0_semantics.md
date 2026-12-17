# Hair 语义与 W0 贴图验收合卷（1113、1127–1146，2026-12-07）

> 一句话：头发归属从「30° 多块判据」修到 ANG=50°（48 块/3,020 面）、五轮拆完剩余 52 块 5,744 面；W0 实测从 2K 短边 22/48 不足 16px 推到 A′ 拆独立图集（4K 48/48、2K 43/48），并揭穿 v2 证据作废与 active UV 错位两个假结果。
> 服役：证据
> 来源：1113、1127–1146 共 20 篇（12-07 hair 归属/W0 验收）；原件已入 `_archive/` 保号。
> 状态：2026-12-07 落地；W0 未签 approved（管线与几何通过、贴图语义有缺陷）；后续落地见 `2026-12-08-hair_npr_extract_cli.md`。

## 一、20 件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1113 | 头发跟头条件 | 8 变体 × 11 姿势：整头硬挂与分层给骨到 yaw90/pitch45/roll45 全 PASS 11/11；逐点硬切 yaw45 炸到 16.9×；现状 base 0/8 |
| 1127 | A 路径第一刀（y=0.85 颈线） | 技术面通过：新增 176 条边界边全在 ±2cm 带内、带外 0、面守恒 45,689/45,689；语义只到头/身，外层发被截成两段 |
| 1128 | hair 归属 v2 | 主轴夹角 ≤30° 只命中 4 块；长发斜垂 39–50° 需放宽到 50°，但放宽后胸发混入需人工核 |
| 1129 | ANG=50° 落地 | hair=48 块/3,040 面；纠正误判：39758/36101 是两只手不是前侧长发，50° 真实代价 36 面 |
| 1130 | v2 判据分层闭合 | 64295 按共享顶点定案（与 51311 共享顶点、span 差 0.3cm）；hair 口径闭合为 48 块/3,020 面 |
| 1131 | unresolved 五轮拆分 | 鞋→腿/下裙→躯干后侧→外层发→装饰：563 块 22,536 面 → 52 块 5,744 面（12.7%）；`span 2×` 拦下 60.4cm 腿侧飘带 |
| 1132 | 52 块三分类与预筛 | 31 deco_like（F 50–99、距已归属 ≤0.2cm）/ 11 manual / 4 并入 boot / 2 drape_free；W0 两项检查操作化 |
| 1133 | 42 块裁决 | 11 manual 与 48 hair 块最近距离 4.1–36.8cm 全无接触，判 deco；31 deco_like 抽 8 块共 642 面反向验证通过批量 approved；W0 检查一改「mip4 下 gutter≥1px」 |
| 1134 | 绿区特写 + UV split 边统计 | 8 抽样为贴裙面的花纹饰片（共面 z-fighting）；全模型 4,644 条 UV 缝边（6.4%），hair 内部 18 对、202 条共享边；首轮 mip 预演失败 |
| 1135 | mip 预演 v2 | 图块分色烘焙 UV + Emission：2048 vs 128px(≈mip4) 边界软化 1–2px，仍可辨、未完全渗色 |
| 1136 | 红对 203 边 3D 分布 | 217 端点红球四视图：沿两侧长发外缘（外轮廓）密排两条链，非内部零散——mip 渗色在可见轮廓上 |
| 1138 | W0 首次 ΔE | 直接量 Tripo p2 4K PBR BaseColor：18 对里 3 对 2K 下 ΔE>15、3 对 mip4 漂移>15，三态不能签 Pass |
| 1139 | W0 判决 | 48 个 hair 块有 22 个在 2K 图集短边 <16px（最小 1.6×1.8px）——非 padding 不足，是切分粒度太细 |
| 1140 | 重打包收益 | 图集利用率 9.96%，但长宽比几乎无油水；光重排最多 +1.1–1.4×，必须 hair 独立图集(+3.16×) + 并碎块 |
| 1141 | A′ 量化验收 | pack 效率 0.70 时 k=2.650；拆集后 2K 43/48 过 16px；5 碎块并组仍 2K 15.9/10.6px——2K 过不了，4K 才 48/48 |
| 1142 | A′ 第一次真跑 | Blender pack 实测 43/48 过 16px、5 碎块 3.8–9.3px；4K Emission bake 成功；mip4 渲染黑块，验收失败 |
| 1143 | 资产源确认 | 独角兽常服三套源（p2、h3.1、混元3.1），当前 stageA/stageB 与 W0 全指 p2；h3.1 是 143 万面高精度 GLB 未参与绑定 |
| 1144 | 渲染修好 | 黑块根因：`pack_islands` 作用在 active UV 层——新建 `hpack` 没设 active；设 `uv_layers.active` 后 4K 与 mip4 三视图无黑块 |
| 1145 | AI 碎件资产 SOP | 稳定键兜底、独立 texel 预算（sqrt(面积) 定上限）、UV/坐标 API 三个陷阱——适用于高壳数/高面数并列率/共享图集 |
| 1146 | W0 证据纠错 | v2「独立 hair 4K 图集」非 hair-only（含眼/脸颊/裙褶，非空 65.3%）作废；v3 CPU 逐三角重采样（54.2%）Check1 通过；W0 降级为「管线与几何通过、贴图语义有缺陷」 |

## 二、三条主线

1. **hair 归属收敛**（1113/1127–1133）：跟头条件从 1113 的 8 变体 × 11 姿势定界（逐点硬切不稳定）；归属判据经 ANG 30°→50°、纠正手部误判、64295 按共享顶点定案后闭合为 48 块/3,020 面；剩余按五轮顺序拆至 52 块 5,744 面（12.7%），再按贴附距离+面数预筛分 deco/manual/boot/drape_free 并批量裁决。
2. **W0 验收判据化**（1132–1139）：两项检查落成可判定操作——检查一 mip4 下 gutter≥1px、检查二红对连续（蓝对 warning）；18 对/202 条缝边定位到长发外轮廓；ΔE 实测 2K 3 对 >15、mip4 3 对 >15；进一步量出 22/48 短边不足 16px，判为切分过细而非 padding。
3. **A′ 拆独立图集**（1140–1146）：重打包无收益 → hair 独占图集 + 并碎块；量化 k=2.650、2K 43/48、4K 48/48；真跑 pack/bake 通过后 mip4 黑块，查出是 active UV 层错位并修复；v2 图集被揭非 hair-only 作废，v3 CPU 重采样 54.2% 通过 Check1。

## 三、当前状态与遗留

- W0 未签 approved：状态为「管线与几何通过、贴图语义有缺陷」；2K 仍有 5 个碎块过不了 16px，需 4K 或并组；v3 图集证据（54.2%）替代 v2。
- 资产源以 p2 为准（h3.1 未参与绑定）；AI 碎件流程固化为 1145 SOP；`pack_islands` 必须确认目标 UV 层为 active。
- 待续：独立图集后的贴图语义修复/程序化底图/NPR 与拆分 CLI 见 `2026-12-08-hair_npr_extract_cli.md`（1147–1163）。

## 四、原件索引（`_archive/`，保号留档）

- [1113-hair_follow_conditions_2026-12-07.md](_archive/1113-hair_follow_conditions_2026-12-07.md)
- [1127-cut_plane_first_cut_2026-12-07.md](_archive/1127-cut_plane_first_cut_2026-12-07.md)
- [1128-hair_attribution_v2_2026-12-07.md](_archive/1128-hair_attribution_v2_2026-12-07.md)
- [1129-hair_ang50_hand_correction_2026-12-07.md](_archive/1129-hair_ang50_hand_correction_2026-12-07.md)
- [1130-v2_criteria_layered_parts_closed_2026-12-07.md](_archive/1130-v2_criteria_layered_parts_closed_2026-12-07.md)
- [1131-unresolved_five_rounds_2026-12-07.md](_archive/1131-unresolved_five_rounds_2026-12-07.md)
- [1132-island52_classify_w0_checks_2026-12-07.md](_archive/1132-island52_classify_w0_checks_2026-12-07.md)
- [1133-verdict42_w0_three_states_2026-12-07.md](_archive/1133-verdict42_w0_three_states_2026-12-07.md)
- [1134-green_zone_closeup_and_uvsplit_edges_2026-12-07.md](_archive/1134-green_zone_closeup_and_uvsplit_edges_2026-12-07.md)
- [1135-mip_preview_v2_2026-12-07.md](_archive/1135-mip_preview_v2_2026-12-07.md)
- [1136-hair_seam_3d_distribution_2026-12-07.md](_archive/1136-hair_seam_3d_distribution_2026-12-07.md)
- [1138-w0_deltae_first_pass_2026-12-07.md](_archive/1138-w0_deltae_first_pass_2026-12-07.md)
- [1139-w0_verdict_2k_structural_2026-12-07.md](_archive/1139-w0_verdict_2k_structural_2026-12-07.md)
- [1140-repack_gain_and_split_atlas_2026-12-07.md](_archive/1140-repack_gain_and_split_atlas_2026-12-07.md)
- [1141-a2_quantified_acceptance_2026-12-07.md](_archive/1141-a2_quantified_acceptance_2026-12-07.md)
- [1142-a2_pack_bake_run_2026-12-07.md](_archive/1142-a2_pack_bake_run_2026-12-07.md)
- [1143-asset_source_confirmation_2026-12-07.md](_archive/1143-asset_source_confirmation_2026-12-07.md)
- [1144-w0_render_fixed_4k_plus_mip4_2026-12-07.md](_archive/1144-w0_render_fixed_4k_plus_mip4_2026-12-07.md)
- [1145-ai_shattered_asset_sop_2026-12-07.md](_archive/1145-ai_shattered_asset_sop_2026-12-07.md)
- [1146-w0_evidence_correction_v3_2026-12-08.md](_archive/1146-w0_evidence_correction_v3_2026-12-08.md)