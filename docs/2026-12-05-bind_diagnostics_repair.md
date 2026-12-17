# 绑定诊断、权重修护与闸门接线合卷（774–791，2026-12-05）

> 一句话：12-05 绑定线 18 篇——misbind 改「转骨 20° 看谁真动」、GWN 缠绕数/方位覆盖判手袖、实测定位丛雨 DEF-hand 198.7mm（芦花 57.0mm）并用本件镜像/重摆把 EXPOSED 12→6；补齐 `status.json` schema、生成块 CI 守卫、拆件闸门接首屏与验收图规范。
> 服役：证据
> 来源：774–791 共 18 篇（12-05 绑定诊断与闸门）；原件已入 `_archive/` 保号。
> 状态：2026-12-05 落地；合卷 2026-12-17；不借件修补已到本件上限（前臂/躯干无几何可捞）。

## 一、18 件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 774 | 权重探针改动态 | misbind 欧氏距离在 T-pose 结构性放行；改「转骨 20° 看谁真动」：丛雨 hand.L purity 40.8%（1039 点主导骨 thigh.L）、莲 100% |
| 775 | `status.json` schema | 六条可变性轴共同出口此前无 schema；现从产物反推字段契约，未知键即违规 |
| 776 | 闭合壳测量 | 该资产 0 个闭合壳（48 壳全带边界边）；合并体射线奇偶穿 6 层、单壳失效；退距离口径四件 73 根 DEF 骨全在内、最浅 49mm（芳乃 shoulder.R） |
| 777 | 整件生成表情预算 | 单网格+单 atlas 只能口型+假眨眼；真开合眼须准入时要求独立眼部 UV 区，`run.py eyeprobe` 一条命令验 |
| 778 | 缠绕数可加性 | 不必真 hide：w=Σw_piece；GWN 下芦花手骨 0.89（袖里有手），丛雨 −0.03 / 芳乃 −0.34 / 莲 −0.02（手骨在几何外），丛雨脚 0.01 |
| 779 | 手臂扫缠绕数 | 8 条手臂仅芦花左臂包住手（t=+1.35 仍 0.84），其余 7 条 t≈+0.3 掉 0——袖子没盖过手；丛雨袖是开口薄片 |
| 780 | 芳乃局部翻面 | t=+0.8 的 w=−1.03 源于片内局部翻面（整片翻转 0）；`recalc_face_normals` 翻 661/48,512 面压到 −0.30，仍 <0.5——确实没袖子 |
| 781 | 生成块进 CI | 三次 CI 红两次是生成块漂了（README 索引/016 计数/根 README）；文档写 `table --check` 但 argparse 不认 → 修正并进 CI |
| 782 | 方位覆盖判据 | `bone_inside` 误判丛雨 hand.L −231.4mm→OK（半径 50mm 内 0 顶点、26 向射线 19 向打空）；改方位覆盖：丛雨 hand.L 0.42/forearm 0.08，芦花 hand.L 1.00；四件 EXPOSED 12/0/2/4 |
| 783 | 椭圆管补皮 + walk 修正 | 沿骨链扫 72 顶点椭圆管补上：丛雨左臂 cover 0.42/0.08→1.00/0.92/1.00，walk w 0→0.92–0.99；`--walk arm` 原来肘→指尖直线插值，弯臂中段偏 70mm，改后莲 0.6–0.8 才断 |
| 784 | 臂段密度盘点 | 骨轴 85mm 内：丛雨上臂 433(L)/929(R)、前臂 29/52、手 34；方位桶上臂「[##........##]」只建一半（右 0.92 / 左 0.33）——手臂只建到肘 |
| 785 | DEF-hand 骨长根因 | 丛雨 DEF-hand 198.7mm vs 芦花 57.0mm（3.5×）——「手周围没点」与「借来的手变大 3.5 倍」同源；镜像右上臂 0.33→0.92，借芦花前臂+手 cover 全 1.00 但成巨手 |
| 786 | 不借件修补上限 | 仅本件镜像右上臂（upper_arm.L 0.33→0.92）+ 五指质心重摆 DEF-hand（198.7→107.7mm、方向 61.7°、缩放 0.542）：hand.L 0.42→0.67、EXPOSED 12→9；前臂/左小腿本件无几何可捞 |
| 787 | 腿部镜像修补 | 右腿 55mm 内 1,429 顶点/2,355 面镜像到左：shin.L 0.42→1.00、foot.L 0.42→1.00，EXPOSED 9→6（余 4 根前臂+2 根躯干半包可接受） |
| 788 | cover 可见性修正 | `bone_cover` 原不看可见性，裙/发/对侧腿被算进同一圆柱；`COVER_REV=2` 补隐藏跳过与区间隔离 |
| 789 | 拆件规范有闸门无 | `1003` 只许两条正当理由且反对 100+ 件乱拆，但 status_schema/asset.json/glb_gate 无 parts/split 字段，该拆未拆仍 PASS |
| 790 | 拆件闸门接首屏 | `checks.split`/`reports/split/<资产>.json` 缺失→`SPLIT_UNKNOWN`；`MONOLITH`→`SPLIT_BLOCKED`（优先形变）；`PARTIAL` 在形变绿时 `SPLIT_PARTIAL`；丛雨/芳乃/芦花从 PASS_WITH_LIMITS 掉到 SPLIT_BLOCKED |
| 791 | 验收图规范 | 四视 rest 骨架图 + 12 帧侧面连拍为标准件；机位/光照/分辨率/骨管空间/判定项全固定，禁止 rest 骨架叠 pose 网格类假象 |

## 二、诊断与修补主线

1. **判据纠偏**（774/776/778/779/780/782/788）：T-pose 距离放行→转骨 20° 动态验证；无闭合壳→退距离口径+GWN 缠绕数（可加性免 hide）；`bone_inside` 误判→方位覆盖；`bone_cover` 加入隐藏/区间隔离（COVER_REV=2）。
2. **根因与修补**（783–787）：手臂只建到肘且仅半边方位；丛雨 DEF-hand 198.7mm 是芦花 3.5 倍，导致手周围无顶点/借件成巨手；本件镜像右上臂 + 五指质心重摆（107.7mm），再镜像右腿，EXPOSED 12→9→6；本件天花板由前臂/躯干无几何决定，不借件不硬凑。
3. **契约与闸门**（775/781/789–791）：`status.json` schema 未知键违规；生成块进 CI 并纠正 `table --check` 误记；拆件闸门接首屏（SPLIT_BLOCKED 优先于形变）；验收图固定四视 rest+12 帧侧拍规范。

## 三、验证与遗留

- 验证入口：`misbind_audit`、`bone_cover`（COVER_REV=2）、`run.py eyeprobe`、拆件闸门（checks.split / reports/split）、`table --check` CI 守卫。
- 遗留：丛雨前臂/左小腿/躯干无几何可捞，EXPOSED 6 中 4 根前臂+2 根躯干半包；不借件前提下需新几何或重生成；`hand.L` 重摆后 0.67 仍未到 1.00；拆件闸门下三件标 `SPLIT_BLOCKED`，待按 1003 规范真拆或补正当理由。

## 四、原件索引（`_archive/`，保号留档）

- [774-weight_probe_dynamic_2026-12-05.md](_archive/774-weight_probe_dynamic_2026-12-05.md)
- [775-status_schema_2026-12-05.md](_archive/775-status_schema_2026-12-05.md)
- [776-bone_inside_measure_2026-12-05.md](_archive/776-bone_inside_measure_2026-12-05.md)
- [777-整件生成模型的表情预算与眼部准入_2026-12-05.md](_archive/777-整件生成模型的表情预算与眼部准入_2026-12-05.md)
- [778-winding_number_bone_inside_2026-12-05.md](_archive/778-winding_number_bone_inside_2026-12-05.md)
- [779-sleeve_reach_walk_2026-12-05.md](_archive/779-sleeve_reach_walk_2026-12-05.md)
- [780-normals_consistency_2026-12-05.md](_archive/780-normals_consistency_2026-12-05.md)
- [781-generated_block_gate_2026-12-05.md](_archive/781-generated_block_gate_2026-12-05.md)
- [782-bone_cover_azimuth_2026-12-05.md](_archive/782-bone_cover_azimuth_2026-12-05.md)
- [783-arm_skin_patch_and_walkfix_2026-12-05.md](_archive/783-arm_skin_patch_and_walkfix_2026-12-05.md)
- [784-arm_segment_density_2026-12-05.md](_archive/784-arm_segment_density_2026-12-05.md)
- [785-arm_repair_playbook_2026-12-05.md](_archive/785-arm_repair_playbook_2026-12-05.md)
- [786-self_repair_no_borrow_2026-12-05.md](_archive/786-self_repair_no_borrow_2026-12-05.md)
- [787-leg_mirror_and_floor_2026-12-05.md](_archive/787-leg_mirror_and_floor_2026-12-05.md)
- [788-visible_isolate_bone_check_2026-12-05.md](_archive/788-visible_isolate_bone_check_2026-12-05.md)
- [789-split_gate_missing_2026-12-05.md](_archive/789-split_gate_missing_2026-12-05.md)
- [790-split_gate_wired_2026-12-05.md](_archive/790-split_gate_wired_2026-12-05.md)
- [791-shot_spec_2026-12-05.md](_archive/791-shot_spec_2026-12-05.md)