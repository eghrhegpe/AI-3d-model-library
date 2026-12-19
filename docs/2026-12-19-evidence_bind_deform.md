# 2026-12-19 · 证据合卷：绑定 / 骨架 / 形变 / 动作

> 主张：自动绑定、骨架与关节、形变归因、动作和形变基线证据合卷
> 类型：实测
> 前提：本卷合并 20 篇原始证据；原件保持编号/文件名不变，统一移入 `docs/_archive/`，需要完整读数、命令与复现步骤时按原件号回查。
> 证据：见文末「原件清单」；每行保留原文档头的一句话/摘要，正文只留主题主线结论。
> 边界：本卷不复写原始实验数据，不改原件结论；新读数或冲突先回原件，再更新对应卷。
> 服役：证据
> 状态：2026-12-19 由 20 篇证据合卷；原件已归档

## 主线结论

- 绑定流程收成六阶段一张表（792）；autorig 结论是 Rigify/ARP 对照后「只搬权重回 24 骨」，Tripo 自带绑定只借动作不借骨（100/117），VRMify 不能转存量（101）。
- 准入实测：joints_from_skeleton 可替换 ARP AI 关节步但仅 4/12 件域内、与基线同档；U3 烟测用 blend_sha 防旧 ran 放行（2026-12-08-joint_source_and_motion_fingerprint）。
- 形变不能只看边长：bend_probe 发现闸门判过的姿态里 4/26 有 >90° 硬折、16/26 面积塌到 <50%；rest 自交 7,367 对严格穿透只出读数不定阈值（718/719）；超线根因归到权重硬边界（761）。
- 基线：PMX 20 件 20/20 FAIL 但 p99 超线率中位 0%，差距在软过渡权重分布（1085）；小春 Tripo 拆件 C 路线峰值 124.7mm、walk 缩幅 0.42×（755）。
- 走路假动作根因是 IK_FK=0 吞 FK 键，按世界脚轨迹重生成后落脚误差 ≤0.5mm（2026-12-05-bind_diagnostics_and_walk_cycle）；12-09 合卷记裙摆链弯 13/15 不可分件、zone v3.1 校服 arm 60° 231.9→64.8mm。
- 骨骼映射查 1070 四表对照、1071 五层判据、1080 参照骨位；论文路线与 UniRig/SkinTokens 评价见 185/1013。

## 原件清单（20 篇）

| 编号 | 原摘要 | 原件 |
|---|---|---|
| 100-AUTORIG_TRIALS | 自动绑定试验决策记录（Rigify/ARP 对照、「只搬权重回 24 骨」结论） | `100-AUTORIG_TRIALS.md` |
| 101-vrmify_contrast_2026-11-27 | VRMify 转存量资产为什么不行 | `101-vrmify_contrast_2026-11-27.md` |
| 113-seedsan_baseline_tripo_rig_2026-11-28 | 权威形变基线 Seed-san（探针口径被校准）+ Tripo 自带绑定判词 | `113-seedsan_baseline_tripo_rig_2026-11-28.md` |
| 117-lian_tripo_rig_retarget_2026-11-29 | 莲 Tripo 三角面件全链实录：103 碎件剥骨重绑 + 三动作重定向一次跑通 | `117-lian_tripo_rig_retarget_2026-11-29.md` |
| 185-autorig_paper_landscape_2026-12-01 | **自动绑定论文调研**：权威路线拆为骨架适配、语义部件、测地/体积权重、附件显式控制四层；连通件只是第一层。采用 Robust Biharmonic/ASMR/Puppeteer/Auto-Connect/HumanRig 的分层思想，先本地做 bone heat vs 表面测地 A/B，不直接引入大模型 | `185-autorig_paper_landscape_2026-12-01.md` |
| 718-deform_metric_blindspot_bend_collision_2026-12-02 | 形变口径盲区：我们只有边长一条腿；bend_probe 实测闸门判「通过」的姿态里 4/26 有 >90° 硬折、16/26 面积塌到 <50%；bend 本轮只报告不定阈值 | `718-deform_metric_blindspot_bend_collision_2026-12-02.md` |
| 719-selfintersection_rest_census_2026-12-02 | rest 面-面自交普查补 `selfint_peek.py`：试点即出 7,367 对严格穿透（≥10mm 506 对、最大 268.5mm），故只出读数、不定阈值。 | `719-selfintersection_rest_census_2026-12-02.md` |
| 755-koharu_tripo_split_bind_capability_2026-12-05 | 小春换 Tripo 拆件实测：源件自带 41 骨已蒙皮但 twist 分权过不了闸；C 路线 sym metarig 重绑+手指刚性绑 hand+动画转正，峰值 124.7mm、walk 缩幅 0.42×。 | `755-koharu_tripo_split_bind_capability_2026-12-05.md` |
| 761-deform_edge_forensics_2026-12-05 | deform_edge_forensics：不开 Blender 直读 GLB，把「哪条边超线」变成两端顶点/top3 权重/权重缺口/壳归属；结论不是壳间撕裂，是权重硬边界 | `761-deform_edge_forensics_2026-12-05.md` |
| 792-bind_pipeline_sop_2026-12-06 | **把散在 60+ 命令、20+ 判据里的绑定流程收成六阶段一张表**：每阶段给入口条件、唯一命令、判词、产物、失败回退；`run.py task` 一条命令出任务卡，`run.py task --all` 出进度总览 | `792-bind_pipeline_sop_2026-12-06.md` |
| 1013-autorig_unirig_skintokens_eval_2026-12-05 | UniRig/SkinTokens 不是 p2 交付产地，价值在骨架预测可顶掉 ARP AI 关节步；需 ≥14 GB 显存，本机与匿名 Demo 均跑不了。 | `1013-autorig_unirig_skintokens_eval_2026-12-05.md` |
| 1070-骨名四表对照 | 同一根骨头在五个体系里有五个名字，这张表是它们的唯一对照处——**改顶点组名、配 Humanoid、注 VRM 都查这里，不许凭记忆写**。 | `1070-骨名四表对照.md` |
| 1071-骨骼映射五层判据 | **骨名 15/15 全中也可能整份废掉**——先查是不是一棵树（L0），再查名字、父链、比例、驱动；这张表就是判据与阈值，别只查骨名存在。 | `1071-骨骼映射五层判据.md` |
| 1080-参照骨位落地与关节表 | PMX 参照骨位可以落地成真骨架——解析朝向 + 立面消歧后，五档已知真值变换里四档 19/19 通过，侧倾档被 `TILTED` 拦下。 | `1080-参照骨位落地与关节表.md` |
| 1085-pmx_baseline_band_2026-12-08 | 20 件 PMX 同口径复测：20/20 判 FAIL 但 p99 超线率中位 0%——商用成品的「好」不在裸蒙皮；自家 e/ktri 约为 PMX 的 10 倍，差距在软过渡权重分布 | `1085-pmx_baseline_band_2026-12-08.md` |
| 1124-deepseek_pure_upstream_reproduction_2026-12-07 | 社区件 `deepseek_pure.blend` 落本机 `upstream/`（不入库）并跑通配骨盘点（143 件）、头发跟头（中位 76.2mm / max 376.1mm）与裙骨链。 | `1124-deepseek_pure_upstream_reproduction_2026-12-07.md` |
| 2026-12-05-bind_diagnostics_and_walk_cycle | 12-05 绑定/动作线合卷：权重探针改转骨动态+方位覆盖，角色本件修补把 EXPOSED 12→6；走路假动作根因是 IK_FK=0 吞 FK 键，按世界脚轨迹重生成后四件落脚误差 ≤0.5mm。 | `2026-12-05-bind_diagnostics_and_walk_cycle.md` |
| 2026-12-08-joint_source_and_motion_fingerprint | U2/U3 准入两条实测归一卷：有现成骨架的件可用 `joints_from_skeleton` 替换 ARP AI 关节步（4/12 件域内、与基线同档）；U3 烟测按证据路径复算 `blend_sha`，重刷权重后旧 `ran` 不再放行。 | `2026-12-08-joint_source_and_motion_fingerprint.md` |
| 2026-12-08-rig_provenance_and_bind_contract | 出图两层单源已够、34 处渲染只 5 处该接守门；脖子没了是 HeadShell 遮挡，真问题是 1,551 顶点挂死组 `head`，随后迁权修复并以顶点位移设绑定契约闸。 | `2026-12-08-rig_provenance_and_bind_contract.md` |
| 2026-12-09-uv_skeleton_script_and_weight_zone | 12-09～11 五卷合一：白模对 UV 盲、眼睛清晰度主因是绘制、薄片判据 <0.1mm；biped 立骨与 PMX 参照边界；脚本收敛 B0 快照；裙摆链弯 13/15 不可分件；zone v3.1 校服 arm 60° 231.9→64.8mm。 | `2026-12-09-uv_skeleton_script_and_weight_zone.md` |
