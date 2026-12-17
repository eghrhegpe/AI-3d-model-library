# Hair 贴图重制、几何提取与拆分 CLI 合卷（1147–1163，2026-12-08）

> 一句话：A′ 独立图集落地后的 14 篇——贴图语义纠偏（仅 9.9% 皮肤错配 + 花环 11.9% 属设计）、NPR/程序化底图、CPU 遮瑕、几何提取（停用 UV 块口径）、9,558 面图集与 45,367 面账平、head 顶点组 reroot 后 45° 转头通过，并固化成 `hair/hair_cut.py`。
> 服役：证据
> 来源：1147–1156、1160–1163 共 14 篇（12-08 hair 落地）；原件已入 `_archive/` 保号。
> 状态：2026-12-08 落地；合卷 2026-12-17；W0 语义判据见 `2026-12-07-hair_uv_and_springbone.md`。

## 一、14 件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1147 | C 路径程序化发丝 | 不改贴图/不重绘：Object 坐标各向异性噪声 + 花饰遮罩，把布褶/肤色/灰块覆盖成竖向发丝，花饰保留（Eevee 原型） |
| 1148 | B 路径底图 | Blender bake 二次验证失败（UV 坐标 median \|du\|=0.23/\|dv\|=0.44）；改 CPU 光栅化 3D 位置→UV 空间直接算纹理，产 4K 底图可直接当手绘底层 |
| 1149 | NPR 三渲二原型 | 不读贴图：Principled→ShaderToRGB→硬色阶 + 边缘光 + 环绕高光带 + 竖向发丝暗线；单层壳纸片感无法靠 Shader 消除 |
| 1150 | NPR 首版 SOP | 几何/UV 合格、贴图错配时先 NPR 算明暗画稿 → 美术填色 → CPU 烘静态贴图 |
| 1151 | Hair 贴图语义纠偏 | 只保留 hair 块内 basecolor 渲染：白/浅蓝长发 + 头顶花环；块内空白 0.00%、无采样越界；错配仅 9.9% 皮肤，花环 11.9% 属设计 |
| 1152 | 自动遮瑕 | 脚本把 hair 图集 9.9% 皮肤错配压到阈值以下，产只换色底图（非终稿） |
| 1153 | 拆分口径对比 | UV 块 / 壳级 / 并集覆盖面 4.35% vs 22.35% vs 26.70%；推翻「UV 块=头发」完备性 |
| 1154 | 几何提取 hair | 355 壳分解 + 壳内高度切一刀：hair_all 5,514 面 / UV 20.16%，反证壳#2 不是头发 |
| 1155 | 真 A′ 独立图集 | 9,558 面实测：4K 填充 55.43% / 2K 55.83%；head_top 实为发顶+刘海不是头骨，输入集据此修正 |
| 1156 | A′ 拆分落地 | 73 顶点组全继承、归一化后不足 1 的顶点 0、面数账 45,367 与源一致；转头 45° 不通过 |
| 1160 | A′ 第三轮 | 黑球=132 个 Rigify 控件（非内衬球）；`Body_hair` 无 head 顶点组（整头挂胸椎），新建 head 组后 45° 转头通过 |
| 1161 | `hair/hair_cut.py` CLI | obj 模式只算账出件；blend 模式真拆+权重+reroot+可选内衬头壳；两模式共用同一面账口径 |
| 1162 | 442 面清单与边界 | 442 面清单属芳乃私服、不能跨资产搬；auto 候选 11 壳挑不出 6 个；头壳改可选件 |
| 1163 | 私服 face 夹具 | 私服 442 面按固定拼接顺序做成独立夹具（face 面 id `[10968,11410)`），断言从 unverified 变 pass 且不污染独角兽 |

## 二、四条落地线

1. **贴图语义与底图**（1151/1152/1147/1148）：先纠偏——错配仅 9.9% 皮肤、花环 11.9% 属设计，块内空白 0；自动遮瑕压到阈值下产可用底图；程序化 C 路径覆写发丝、B 路径用 CPU 光栅化出 4K 手绘底层（Blender bake 在本资产不可信）。
2. **NPR 路线**（1149/1150）：不读贴图先算明暗画稿，再让美术填色、CPU 烘静态贴图；主要边界是单层壳几何的纸片感。
3. **几何提取与 A′ 图集**（1153–1156）：停用 UV 块口径，改 355 壳分解 + 高度切刀提 hair_all 5,514 面；9,558 面独立图集 4K/2K 填充 55% 级；拆分 73 顶点组全继承、归一化漏点 0、45,367 面账一致。
4. **reroot 与 CLI**（1160–1163）：黑球为 Rigify 控件、head 组缺失是转头 45° 不通过根因，补组后通过；`hair/hair_cut.py` 固化为 obj/blend 双模式；442 面清单只属私服，拆独立夹具 `[10968,11410)` 且不污染独角兽。

## 三、状态与验证

- A′ 拆分与图集：面数账 45,367、73 组继承、归一化漏点 0、转头 45° 通过；2K 仍有 5 个碎块过不了 16px（见 W0 卷），4K 48/48。
- 边界：Blender bake 在本资产二次失败，改 CPU 光栅化/重采样；`hair/hair_cut.py` 的 auto 候选（11 壳挑 ≤6）能力有限，头壳为可选件；私服 442 面夹具独立，不可移植到独角兽。
- 入口：`_rigcheck/hair/hair_cut.py`（obj/blend）、face 夹具测试。

## 四、原件索引（`_archive/`，保号留档）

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