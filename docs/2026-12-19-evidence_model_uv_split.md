# 2026-12-19 · 证据合卷：白模 / 拆件 / 壳 / UV / 贴图 / hair

> 主张：白模体检、拆件、壳与 UV 岛、贴图与 hair 证据合卷
> 类型：实测
> 前提：本卷合并 20 篇原始证据；原件保持编号/文件名不变，统一移入 `docs/_archive/`，需要完整读数、命令与复现步骤时按原件号回查。
> 证据：见文末「原件清单」；每行保留原文档头的一句话/摘要，正文只留主题主线结论。
> 边界：本卷不复写原始实验数据，不改原件结论；新读数或冲突先回原件，再更新对应卷。
> 服役：证据
> 状态：2026-12-19 由 20 篇证据合卷；原件已归档

## 主线结论

- 白模进门用 obj_facing + joint_loops；朝向以几何为准，tools/geometry/facing.py 的 canonical_facing 认 +Y（172/184）；back-IoU 只做同批辅助比值，不进闸（223）。
- 资产契约五项（变换/枢轴/零面积面/缺材质/微小几何壳——旧称孤岛）单 bpy 进程按位退出码，几何壳硬线 1.0mm²/1.0mm（1137）。
- 拆件正当理由只有材质分区/遮盖、长壳自建骨链两路（1003）；壳用稳定键不用 Sxx（1120）；multipart 直读 GLB/OBJ 清点逐件 UV 岛/贴图/draw call（751）。
- UV/贴图：脸串色根因是生成端碎壳多 UV 岛（721）；组件按语义组和组件级 UV 读数选法（1112）；睑卡件用 eye diagnostic 量内外/挂骨/行程（842）。
- hair 线：48 块/3,020 面与 4K 48/48（2026-12-07-hair_uv_and_springbone）；Hair_Long 7,484 面守恒、4K UV 装不下（2026-12-08-hair_extract_uv_and_g1gate）；雪菜马尾/裙片试展均未胜 Tripo，整模 FAIL_GEOM（2026-12-19-*）。
- 验收分档与动态证据要求见 2026-12-17 拟议；2026-12-07 intake 复核记录社区成品裸蒙皮 82 姿态 63 超、p99 4.1mm。

## 原件清单（20 篇）

| 编号 | 原摘要 | 原件 |
|---|---|---|
| 172-facing_axis_audit_2026-11-30 | 朝向轴审计：Tripo 源本身朝 +X，8/8 交付件实测朝 +Y（=引擎 −Z）；§七 拍板选 A——改判据不改件，tools/geometry/facing.py 的 canonical_facing 认 +Y | `172-facing_axis_audit_2026-11-30.md` |
| 184-white_model_intake_checks_2026-12-01 | 白模进门两件判据：obj_facing（无骨架件朝向）+ joint_loops（圈数可测化）。三条反直觉：轴向按生成线成族、Tripo 实为四边面为主、圈数量不出来 | `184-white_model_intake_checks_2026-12-01.md` |
| 210-texture_review_gap_and_plan_2026-12-01 | 贴图审核现状盘点与路线：判据已写全但缺收编——PBR 槽位、外链贴图、散图尺寸无脚本，全压 `G2贴图观感.json` 手填；给判据×脚本矩阵与 11 步落点。 | `210-texture_review_gap_and_plan_2026-12-01.md` |
| 223-white_model_backview_contrast_calibration_2026-12-02 | 白模 back 视图标定证伪预设：整体 back-IoU 对桥无判别力（0.757 vs 0.768–0.790），判别器是躯干带宽度误差；只做同批横向比值、不进闸。 | `223-white_model_backview_contrast_calibration_2026-12-02.md` |
| 721-face_crosstalk_shell_fragmentation_2026-12-02 | 脸串色根因 = 生成端碎壳多 UV 岛：按单 UV 岛分层看似 edge bleed，实为左右两片加几十碎壳；逐 UV 岛单色补边证伪（脸马赛克），先数壳再谈 padding | `721-face_crosstalk_shell_fragmentation_2026-12-02.md` |
| 751-multipart_part_audit_2026-12-04 | `run.py multipart` 直读 GLB/OBJ：一层查格式引用闭合，一层出逐件 UV、UV 岛、贴图/POT/小图/draw call；莲 103 件 GLB 6,569 个 UV 岛与 OBJ 图集版 6,571 个 UV 岛对齐。 | `751-multipart_part_audit_2026-12-04.md` |
| 842-eyediag_eye_diagnostic_2026-12-07 | **睑卡片这类"贴在已成型的脸上"的补件，靠看图看不出三件事**——它在脸壳内还是外、挂的骨到底推不推得动、行程够不够露出来。本工具把这三件做成读数 + 一张带描边/色标/数值的图。 | `842-eyediag_eye_diagnostic_2026-12-07.md` |
| 1003-part_split_bind_guide_2026-12-02 | 部件拆分定调：拆的正当理由只有材质分区/遮盖、长壳自建骨链两路；拆完绑定按件-骨域分四路，长壳独立壳加链、焊合壳只平滑。 | `1003-part_split_bind_guide_2026-12-02.md` |
| 1063-tripo_hair_curve_ab_2026-12-07 | 小春 Tripo P2 头三档实测：A 侧 20,122 个 UV 岛太碎不可用，B 侧空间归并 10 束可绑但丢细节，转曲线只值手改发型、不进产线。 | `1063-tripo_hair_curve_ab_2026-12-07.md` |
| 1112-component_texture_methods_2026-12-07 | **没有一种方法能贴好所有组件**——先把组件拆到语义组、量组件级 UV 读数，再按「组件类型 × 形态」选法；本表把 CXP 第 5 步的方法层借过来（不拷脚本），落成判据表 + 一件真资产的 2–3 天试跑单。 | `1112-component_texture_methods_2026-12-07.md` |
| 1120-shell_list_audit_and_slice_2026-12-07 | 壳清单 65 行的面数/顶点/UV岛/开边/非流形/尺寸/质心与源 OBJ **65/65 对得上、29,807 面守恒**；但 **Sxx 序号在 10 组面数并列（22 壳）上不唯一**，已给每行加“稳定键”，并新增按稳定键找壳的切片工具；9 组切片 P1 通过，P5 有三组按原 1% 口径不过。 | `1120-shell_list_audit_and_slice_2026-12-07.md` |
| 1137-asset_contract_five_checks_2026-12-07 | 资产契约五项（变换/枢轴/零面积面/缺材质/微小几何壳——旧称孤岛）做成单 bpy 进程、按位退出码门禁；几何壳硬线 1.0mm²/1.0mm，已接 postbind_suite，DeepSeek_Reset 20→0。 | `1137-asset_contract_five_checks_2026-12-07.md` |
| 2026-12-07-hair_uv_and_springbone | 12-07 三条线合卷：hair 归属与 W0 验收收敛到 48 块/3,020 面与 4K 48/48；UV 按连通域/焊后口径决策、五官瓶颈是眼 cell 面积；SpringBone node 无头可复算但独角兽常服只到骨级 demo。 | `2026-12-07-hair_uv_and_springbone.md` |
| 2026-12-07-intake_visual_and_skin_baseline | 12-07 三卷合一：社区成品过不了裸蒙皮闸（82 姿态 63 超、p99 4.1mm）；入库默认值/体检/G4 眼件与肢端越区纠偏；截图链单帧 1024²、剥三处假读数并加 view_selfcheck 六条。 | `2026-12-07-intake_visual_and_skin_baseline.md` |
| 2026-12-08-hair_extract_uv_and_g1gate | 12-08 hair 线合卷：贴图语义纠偏仅 9.9% 皮肤错配，NPR/程序化底图与 CPU 遮瑕落地；长发按几何连通分量切 `Hair_Long`（7,484 面守恒），4K UV 装不下，g1gate 分位输出冻结。 | `2026-12-08-hair_extract_uv_and_g1gate.md` |
| 2026-12-17-use_tier_and_region_semantic_proposals | 12-17 两份拟议合一：结构完整按固定服装/完整人体/静态展示三档验收，H1/H3 conditional 须四类动态证据否则回退 BLOCKED；连通壳只是拓扑单位，共享绑定升级为壳内区域语义 + 区域候选骨，不改切割也能约束权重。 | `2026-12-17-use_tier_and_region_semantic_proposals.md` |
| 2026-12-19-hair-root-tip | 雪菜马尾用莲 v24 的刚体对齐思路，局部平均方向误差降到 14.93°，UV 接缝仍长于 Tripo。 | `2026-12-19-hair-root-tip.md` |
| 2026-12-19-pmx-uv-references | 换机只需准备五个原始模型目录，即可对照雪菜的衣袖、裙片和装饰分件。 | `2026-12-19-pmx-uv-references.md` |
| 2026-12-19-semantic-panels | 雪菜休闲裙 v2 零 UV 展开，16 轮加袖底试展得 978 UV 岛，正面可见缝 9.08 m，未胜 Tripo。 | `2026-12-19-semantic-panels.md` |
| 2026-12-19-strand-cut | 雪菜马尾白模从零规划纵缝，二次展开基准版真实 UV 跳缝 4958.9 mm，单件 OK，整模 FAIL_GEOM。 | `2026-12-19-strand-cut.md` |
