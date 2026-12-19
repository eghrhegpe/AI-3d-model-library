# 视觉证据链与视图自洽闸合卷（1100–1107、1121–1122，2026-12-07）

> 一句话：截图链统一单帧 1024²、剥掉 `shot_diff` 三处假读数并加基线闸，新增 `view_selfcheck` 六条跨视角自洽判据并修正 `viewcompare` 相机 180° 反向。
> 服役：证据
> 来源：1100–1105、1107、1121–1122 共 9 篇 + 2026-12-09 deliver_shots_auto；原件已入 `_archive/` 保号。
> 状态：2026-12-07 落地（`test_shot_diff` 43、`test_shot_track` 24、`test_shot_base` 19、`test_view_selfcheck` 27 等）；`shot_base` 当时未接 `run.py shots`；`view_selfcheck` 语义层（VLM）未做。

## 一、九件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1100 | 截图链与读数对账 | 按序跑 `shots/views/limbprobe/viewcompare/shotdiff/overlay`：`views` rev1 清 `matrix_basis` 把 Tripo 25 根骨对齐姿态清掉，双臂读数 160.6mm/25,640v 是假的，rev2 保姿态后 132.3mm/2,682v；私服2 四张贴图全 MISSING（洋红），texlink 接 4K 贴图后 shotdiff over32=11.79%、IoU 0.8287；`cloth 6.94× vs 1.56×` 是峰值边拉伸不是面积（热区 50,954 vs 53,180px，side 只差 1.4×）；`eyediag` 拒跑=眼睛是画在脸上的像素 |
| 1101 | 截图差读数诚实 | 三处假读数：空前景 iou=1.0 → `NO_SUBJECT`、退化帧（前景>90%）iou → `None`、终端 `REPORT` 的 `OK` → `可比`；新建 `tools/part/pixlib.py` 单源（`iou_geom` 空并集=0、`iou_fg` 空=None、`bbox/components/seam_candidates`：宽≤2px、长≥24px、长宽比≥6）；实拍注入 1px×62 竖线被 `SEAM v 62x1 @[634,307,634,368]` 命中（面积仅 0.01%）；`shot_audit.compare` 补盘上 sha 校验（不符归 `stale`）；仍不进闸、无验收基线 |
| 1102 | 截图画布统一 | 单帧统一 1024×1024：`views` 380×540→1024²、`limbprobe` 700²→1024²（三联 3072×1024）、`viewcompare` 800²→1024²（拼图 2048²）、`overlay` 910×1450→1024² 居中补底、`eyediag` 900×700→1024²；拼表 2×2 分页（约 2084×2238）；顺修 `views` 自动拼表一直无产出（子进程落 Blender python 缺 PIL 且 WARN 被吞）；`shotlib.stamp` 绝对路径改相对 |
| 1103 | 对标社区截图差工具 | pixelmatch 8.0.0 / odiff / pytest-regressions 只读对照：AA 豁免对 1px×59 缝只差 3px（59→56），对 1px 漂 22,624→22,506，等于没用；0.1% 容差把 59px 缝（0.006%）放过；1px 平移改 22k 像素但 bbox ±1px 放过 → 新增 `frame_moment` 质心读数，**≥0.5px 记疑漂**（缝 0.02 vs 漂 1.00，差 50 倍），`shot_track` 五态；值得抄的是基线模型/区域豁免/退出码语义 |
| 1104 | 截图基线落地 | `shot_base accept` 冻结带 sha256 的基线副本、默认拒绝覆盖（`--force` 才可）；`check` 先验指纹（手改 rc=2）再走 `shot_track` 同套判据；rc 0 PASS / 1 DIFF（疑漂、细缝、换帧、无主体、血缘变、新帧未入册）/ 2 基线不可用 / 4 没配上；同参 0 差 PASS、注入 1px×59 缝 rc=1、1px 漂 rc=1、改 blend sha 像素不动也 rc=1；Workbench/EEVEE 两件各两轮 0 差 |
| 1105 | 截图读数微调与图上文字 | `views` 热力量程按跨状态峰值向上取整 25mm（不再固定 60/200mm，制服峰值 151.8→量程 175）；caption 统一 `max 132.3 mm · 2,682 v`；`shotdiff` 补 p99 与 p95=0 注记；`annotate_cells` 用系统 python PIL 给 shots/limbprobe/overlay/viewcompare 格内写字（overlay/viewcompare 改 `pos="top"` 半透明底、字号上限 30px） |
| 1107 | viewcompare 选图与相机方向 | 原无自动选图且相机放 `-forward` 实际拍背面；改 `--ref-auto` 按 `三视图输入源→整件三视图→权威源立绘` 逐视角取图；相机改 `+forward*dist`；参考图三步归一（切人物框→按模型高缩放→换底色+18px 羽化），拼图 3072×2048 逐列对齐；残差：参考人物仍矮 5–6%、q34/top 机位未复核 |
| 1121 | 视图自洽闸 | 新增 `view/view_selfcheck.py` 纯 numpy+PIL 判据 C0 视图齐全 / C1 正交标定（顶差≤max(2px,0.2%)）/ C2 前背逐行宽度相关≥0.90 / C3 左右镜像 IoU≥0.90 / C4 连通块 / C5 反重复（轮廓 IoU≥0.97 且均差≤6，双条件防对称白模误判）/ C6 色域 Jaccard≥0.45；三级 `fail/untested/na`；默认接进 `shot_base accept|check`；补测：剪影对深度偏移恒等映射，悬浮检出靠 3D `part_gap`（离群件最小距离，升 postbind_suite 第三环 critical）；L0 契约五项仍未落工具 |
| 1122 | 自洽闸多资产试跑 | 18 个真机目录：8 个规范视图全绿；C4 从「块数一致」改「最大块<60% 前景=断体硬红 + 离主体≥20px 且≤1% 孤立块=碎屑硬红、1–3% warn」（像素距离用 MaxFilter 膨胀 20px，非 bbox 间隔）；`auto_views` 同视角多候选不猜、报歧义留空用 `--map` 点名（`*_diff_front` 不再冒充 front）；`--selfcheck` 改默认开、`--no-selfcheck` 显式跳过 |

## 二、三条主线

1. **图先否读数**（1100、1101、1105）：`views` rev2 保保存姿态、私服2 接贴图、`shot_diff` 空前景/退化帧/OK 标签、质心疑漂与 p99、热力量程与图上文字——所有「图与数对不上」先修口径再谈结论。
2. **从报告到回归闸**（1101–1104、1121–1122）：`pixlib` 单源 + `SEAM` 细缝候选 + 质心疑漂 + `shot_base` 指纹基线闸 + `view_selfcheck` C0–C6 默认开；进闸的是「要不要人看」，不是「好不好看」。
3. **对标与纠偏**（1103、1107、1121）：AA 豁免/百分比容差无效，抄基线冻结与显式接受；`viewcompare` 修相机方向与参考图归一；纯剪影检不出深度偏移，L0 3D 契约（`part_gap`）→ L1 图像自洽 → L2 VLM 语义。

## 三、验证与遗留

- 验证：`test_pixlib` 16、`test_shot_diff` 43、`test_shot_track` 24、`test_shot_base` 19、`test_shot_audit` 8、`test_view_selfcheck` 27；真机同参 0 差、注入 1px×59 缝被 `SEAM`/`shot_base` 拦截、1px 平移疑漂拦截、改 blend sha 血缘拦截；18 目录试跑零假阳。
- 遗留：0.5px 疑漂门槛仅一件资产两轮标定；`shot_base` 未接 `run.py shots`；`view_selfcheck` 阈值仅三套资产背书、语义层 VLM 未做、L0 五项契约未落工具；`viewcompare` 参考图高度残差 5–6% 与 q34 机位未复核；`shot_audit` 血缘仍是 blend sha；多进程并发渲染噪声未测。

## 四、交付现状图自动留痕（2026-12-09 补）

`deliver --shots auto` 在固化 `asset.json` 前渲四视图（后扩为 5 视图）contact 到 `<件目录>/体检图/交付现状/`，manifest 冻结 `checks.shots`（目录 + contact/source 双 sha256 + epoch）。默认关；`asset.json` 不存在的新件自动按 auto；渲染失败只落 `deliver_shots_error.log` 不拦交付；用临时 `RIGCHECK_SPEC_HITS` 不污染生产账本。

- 实测：四视图 512 单次 30.8–47.4s；obj8k 新件端到端 1m38s（现状图 53.5s、`deliver_shots_audit` PASS、source sha 与 `files.glb_sha` 一致）；5 视图（+q34 3/4 视图，45° 平分向）69.2s，版式 3+2 单页。
- 体检：`deliver/deliver_shots_audit.py` 三问（账/图在不在、contact sha 一致、血缘相符），PASS / WARN（有账无图或老件未冻结）/ FAIL；覆盖分母显式报「有图 / 标历史 / 待补」。12 件老件 0 可补图（6 HISTORICAL / 5 REGEN / 1 REWORK，莲 105 件未绑碎件），已拍板全部标历史，重出后再删台账行。
- 界面与台账：`tools/viewer/sheet.py` 是「网格 + 右栏信息卡」唯一落点；`sheet_usage.jsonl` 按 caller 记账；`shot_meta` 统一图抬头（资产·判词·关键数·sha 前 8·rev·时间，缺项跳过）；contact 信息卡加 RIG/骨骼块（armatures/bones/DEF/meshes/带权重，obj8k 73 骨/59 网格/58 带权重）。
- `shots_compare`：默认 `--chain-mute 1`（静音子孙链约束，修「单骨 45° 假弯」：甜品店服 20/44/38.3mm → 真弯 181/495/69.5mm，改三节各 5° 后 0/4/15.8mm）；新增 `--shade clay|bones|wire`、`--hide` 隔离件、`--preview-smooth`；`POSE_NO_EFFECT`（位移 <0.1mm，除 `--allow-static`）与 `PREVIEW_NO_EFFECT` 防假对照图；三个通用修法 `--heal-smooth`/`--heal-loops`/`--skirt-grad` 在真弯下更差，只留诊断默认关。

## 五、原件索引（`_archive/`，保号留档）

- [1100-visual_proof_chain_2026-12-07.md](_archive/1100-visual_proof_chain_2026-12-07.md)
- [1101-shotdiff_readout_honesty_2026-12-07.md](_archive/1101-shotdiff_readout_honesty_2026-12-07.md)
- [1102-review_canvas_unified_2026-12-07.md](_archive/1102-review_canvas_unified_2026-12-07.md)
- [1103-shotdiff_vs_community_2026-12-07.md](_archive/1103-shotdiff_vs_community_2026-12-07.md)
- [1104-shot_baseline_gate_2026-12-07.md](_archive/1104-shot_baseline_gate_2026-12-07.md)
- [1105-screenshot_readout_tuning_2026-12-07.md](_archive/1105-screenshot_readout_tuning_2026-12-07.md)
- [1107-viewcompare_ref_selection_and_facing_2026-12-07.md](_archive/1107-viewcompare_ref_selection_and_facing_2026-12-07.md)
- [1121-view_selfcheck_gate_2026-12-07.md](_archive/1121-view_selfcheck_gate_2026-12-07.md)
- [1122-view_selfcheck_multiasset_2026-12-07.md](_archive/1122-view_selfcheck_multiasset_2026-12-07.md)
- [2026-12-09-deliver_shots_auto.md](_archive/2026-12-09-deliver_shots_auto.md)
