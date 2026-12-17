# 长发拆分、UV 裁决、s3gate rev2 与白模口径合卷（1183–1195，2026-12-08）

> 一句话：长发按几何连通分量切 `Hair_Long`（7,484 面拓扑守恒）并算清 4K UV 装不下；`s3gate` 改同产线分位输出并冻进 checks、另起 `defect_inv.py` 双轴绝对判词（10 件 GLB 全 FAIL）；白模定位为形体真相锚点，镜像 IoU 降级为同件回归量，12 件交付四视图帧已在盘上可回填。
> 服役：证据
> 来源：1183–1195 共 13 篇（12-08 长发/UV/s3gate/白模）；原件已入 `_archive/` 保号。
> 状态：2026-12-08 落地；合卷 2026-12-17；s3gate 无标签未重估阈值、defect_inv 未接 deliver、mm 单位未解。

## 一、13 件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1183 | 长发候选统计 | `Body` 无长直发，长条发束全在 `Body_hair`（1,877 面 / 1,142 顶点 / 8 长条块）；整块静默切会撕口 |
| 1184 | manifest 闭合与 UV 提交审计 | `breadth_manifest/1` 6 资产 `problems=0`（23 行、pending 4、suspect 0）；够格切 `klass_for` 但先不切；近 30 天 371 提交里 UV 关键词 23 条=6.2% |
| 1185 | 长发拆分落地 | `stageB_a3.blend` 按几何连通分量切 `Hair_Long`（7,484 面 / 3,811 顶点 / 3 分量）；拓扑完全守恒（开口 252、非流形 14 均为原件，零新增，顶点增量 0） |
| 1186 | UV 面积裁决 | 长发 3D 面积 4,195.7cm²（占 89.8%），现有 UV 已占图集 49.36%；同密度重展需 ~49.4%，4K 图集空白仅 44.96% → 装不下 |
| 1187 | UV 交叉核验封样 | 无可校验切缝（3 分量与其余件共享顶点 0，本就不连通）；真查是跨对象 UV 重叠——`hpack` 层重叠 0 像素（红 49.44% / 蓝 5.68%） |
| 1188 | s3gate rev2 输出契约 | 全库固定 0.02 分位 → 同产线报分位 + 前 3 件带坐标；清单经 `s3_block` 冻进 `checks.s3gate`，判据与阈值未动；n<30 降级、join 率 86.4%、deliver 未跑可见 |
| 1189 | selfint 批量提速 | 扫描/共顶点过滤/穿透判定三段向量化，端到端 14–16×；与逐对版逐件对拍一致，唯一差异是深度下限剔掉 1e-15mm 浮点噪声；`--legacy` 可回退，43 份旧报告未重算 |
| 1190 | 缺陷双轴盘点 | s3gate 在 14 件 GLB 全是 `PASS_WITH_LIMITS`，同批却有 1 万对自交、47 条翻转边、0 件水密；新 `defect_inv.py` 拆「印得出 / 看得见」两独立判词，10 件全 FAIL 两轴；mm 单位未解 |
| 1191 | 碎片 vs 连续壳 | 混元直出不是更干净，是面切成泡沫：60k 面切成 1,437–4,190 壳、每壳中位 3–11 面；碎壳间无连续曲面可互穿，自交读数天然漂亮；tripo 是连续壳 |
| 1192 | 白模范围与读数 | 白模是形体真相锚点：不撒谎（同件白模/贴图轮廓差 5.8%），但回答不了 UV 拉伸/贴图色差/水密/壁厚/内部穿模；须另走几何读数 |
| 1193 | 取景修正与分组 | 先版本标记与列注释再谈取景；上轮「主体占画幅 11%」是面积占比，画高占比实为 86.9%——取景无病，是指标口径病；版本冻结与分组照做 |
| 1194 | clay 标定无对称基线 | 全库找不到 T-pose+无单侧饰物对称基准；镜像 IoU 改用途为同件版本回归量（Δ<0.02）；新增剪影透光洞读数（破洞渲染直接透光） |
| 1195 | clay 钩子现场状态 | 12 件交付 GLB 四视图帧全在 `reports/shots/<stem>/`（front/left/right/back 标准灰模），白模读数可全量回填；deliver 链只有 GLB 无帧，钩子挂 `run.py shots` |

## 二、三条主线

1. **长发与 UV**（1183–1187）：长条发束只在 `Body_hair`，按几何连通分量切 `Hair_Long` 且拓扑零新增；面积裁决给出硬约束——长发占 3D 面积 89.8%，4K 图集空白 44.96% 装不下同密度重展；`hpack` 跨对象重叠 0 像素封样。
2. **s3gate 与缺陷盘点**（1188–1191）：s3gate 改为同产线分位 + 前 3 件坐标并冻结到 `checks.s3gate`（阈值不动，先把读数记下）；`selfint_peek` 向量化 14–16× 对拍一致；发现 s3gate 判词无区分力后另起 `defect_inv.py` 双轴绝对判据（10 件全 FAIL）；混元自交漂亮源于碎壳泡沫（每壳中位 3–11 面）。
3. **白模口径**（1192–1195）：白模只回答轮廓/体积/受光，不回答 UV/贴图/水密/壁厚/内部穿模；取景占比口径纠正（画高 86.9%）；镜像 IoU 无对称基线，降级为同件回归（Δ<0.02）；12 件四视图帧已在盘，钩子挂 `run.py shots` 可回填透光洞等读数。

## 三、验证与遗留

- 验证：`Hair_Long` 切分拓扑守恒、`hpack` 重叠 0 像素、`selfint_peek` 对拍一致 + 8 项测试、`s3gate` 清单冻结、`defect_inv` 10 件双轴全 FAIL、12 件四视图帧存在。
- 遗留：4K UV 装不下长发同密度重展（需更高分辨率/再分配/降密度）；s3gate 无标签、未重估阈值，30 天 UV 提交占比仅 6.2%；`defect_inv` 未接 deliver 且 mm 单位未解；43 份 selfint 旧报告未重算；混元碎壳属生成形态，不能靠自交读数评判；镜像 IoU 只作同件回归，不作质量阈值。

## 四、原件索引（`_archive/`，保号留档）

- [1183-longhair_candidate_stats_2026-12-08.md](_archive/1183-longhair_candidate_stats_2026-12-08.md)
- [1184-manifest_closure_and_uv_commit_audit_2026-12-08.md](_archive/1184-manifest_closure_and_uv_commit_audit_2026-12-08.md)
- [1185-hair_long_split_landed_2026-12-08.md](_archive/1185-hair_long_split_landed_2026-12-08.md)
- [1186-uv_area_verdict_2026-12-08.md](_archive/1186-uv_area_verdict_2026-12-08.md)
- [1187-uv_cross_check_seal_2026-12-08.md](_archive/1187-uv_cross_check_seal_2026-12-08.md)
- [1188-s3gate_rev2_output_contract_2026-12-08.md](_archive/1188-s3gate_rev2_output_contract_2026-12-08.md)
- [1189-selfint_batch_16x_2026-12-08.md](_archive/1189-selfint_batch_16x_2026-12-08.md)
- [1190-defect_inventory_two_axis_2026-12-08.md](_archive/1190-defect_inventory_two_axis_2026-12-08.md)
- [1191-fragmentation_vs_continuous_shell_2026-12-08.md](_archive/1191-fragmentation_vs_continuous_shell_2026-12-08.md)
- [1192-white_model_scope_and_reads_2026-12-08.md](_archive/1192-white_model_scope_and_reads_2026-12-08.md)
- [1193-framing_rev_and_clay_readout_groups_2026-12-08.md](_archive/1193-framing_rev_and_clay_readout_groups_2026-12-08.md)
- [1194-clay_calibration_no_symmetric_baseline_2026-12-08.md](_archive/1194-clay_calibration_no_symmetric_baseline_2026-12-08.md)
- [1195-clay_hook_actual_state_2026-12-08.md](_archive/1195-clay_hook_actual_state_2026-12-08.md)