# 资产用途分级验收契约（拟议）

> 一句话：把「结构完整」从一刀切硬阻断改成按资产用途分级的验收契约，但**不降低 H1/H3 的几何事实，也不自动豁免**。
> 服役：证据
> 来源：莲-休闲裙 v2/v3 第四轮绑定与动态工程验证、第三轮 A–D 实验
> 状态：拟议文档，未接入 `s3gate` / `bindgate`；现有阈值、现有 `bind-intent`（`bind|static`）、`known_limits` 与正式 `asset.json` 均不修改。
> 试件：莲-休闲裙 v2 原版（多壳对照组）与 v3 ankle-repaired（优先工程候选）第四轮工程验证。

## 1. 背景

第二轮至第四轮已经证明：

- Tripo 生成的完整人物视觉上连续，但几何上可能是多个独立壳（莲 v2 0.1mm 虚拟焊后 190 壳，H1 身体断裂、H3 臂为独立壳）。
- 多壳 **不等于** 不可绑定。莲 v2/v3 原版 Blender heat 均返回 `HEAT_EMPTY weighted_frac=0.000`，改用壳分类包络权重后 v2/v3 均达到 **100% 顶点加权、最多 4 影响**，25 根变形骨的 FK/IK 与动态姿态可运行。
- 因此真正的验收问题不是「有没有独立壳」，而是「在目标用途下，独立壳是否会破坏外观、绑定、变形或交付」。

## 2. 三级用途契约

| 验收项目 | 完整可换装人体 | 固定服装角色 | 静态展示模型 |
|---|---|---|---|
| H1 身体完整连通（膝带/胸带各 ≥5 顶点同件） | **硬阻断** | **条件验收** | 非必要（记录） |
| H3 手与躯干同件 | **硬阻断** | **条件验收** | 非必要（记录） |
| 隐藏人体缺失 | **硬阻断** | 条件允许（遮挡必须成立） | 条件允许 |
| 权重覆盖（变形骨全件） | 必须（如 ≥99%） | 必须（如 ≥99%） | 非必要 |
| 每点影响数 / 归一 / 侧别串权 | 必须 | 必须 | 非必要 |
| 静态权重/几何 contract | 必须 | 必须 | 按交付要求 |
| 动态接缝稳定性（手腕、踝、肩袖、裙摆） | 必须 | 必须 | 非必要 |
| 动态穿插（含遮挡下深穿） | 必须检测 | 必须检测 | 非必要 |
| UV 可用性（UV 岛数、重叠、畸变、缝密度） | 必须 | 必须 | 按交付要求 |
| 外观保真（对照参考图） | 必须 | 必须 | 必须 |

口径说明：

- **必须**：该档位签收前必须有合格实测证据，不能以说明文字替代。
- **条件验收**：原硬阻断项不作为 NO-GO 的唯一理由，但必须由下列替代证据全部补齐；任一缺失即回到阻断。
- **非必要**：不作为放行闸，但仍应输出读数留档，供以后用途升级时复用。

## 3. 条件验收的替代证据（H1/H3 仅限固定服装角色）

对 `固定服装角色`，H1/H3 不通或 H1 失败，须同时提供以下四类证据：

1. **遮挡证据**：失败连通件在目标镜头/动作范围内的可见性统计；隐藏人体缺失区域必须被服装或配件遮挡（含边界运动后）。
2. **权重证据**：全件变形骨覆盖率、每点影响 ≤4、权重归一、左右侧不串权、无回填最近骨的不可靠区；`heat` 失败时须有明确后端诊断（`HEAT_EMPTY`）与替代后端记录。
3. **动态接缝证据**：腕/肩袖/踝/裙摆在约定动作集（抬臂上/下、肘 90°、腕弯 45°、抬腿、屈膝、下蹲、踝弯 25°/35°）下的跨壳间隙变化、相对位移与拉伸 p95/p99/max；不得出现可见断裂、异常拉伸、袖口脱离或跨壳运动不一致。
4. **动态穿插证据**：静态真深度 + 约定动作下的遮挡区穿插复测；修复区新增穿插须给出来源、可见性分类（`strong_exposed` / `opening_excluded` / hidden）和处置结论。

只有上述证据全部通过，才允许在报告里写「条件验收通过（固定服装角色）」，并保留 `H1/H3 conditional` 标记；禁止把 `FAIL` 改写成 `PASS`。

## 4. 验收结论分类（报告必须分栏）

每条检测发现必须归入以下四类之一，不能混写：

| 分类 | 含义 | 处置 |
|---|---|---|
| `confirmed_defect` | 真实几何/权重/UV 缺陷，有实测与复现 | 修复或按用途条件验收/拒收 |
| `expected_design` | 资产设计或生成方式的预期结果（如固定服装下的隐藏独立手壳） | 记录，不伪造修复 |
| `suspected_false_positive` | 疑似误差/口径差异，证据不足以定性 | 补夹具或复测后再判 |
| `insufficient_evidence` | 缺动态/下游实测，无法下结论 | 阻塞放行或降级用途 |

补充原则：

- 任何几何修复必须同时检查 **raw 拓扑、0.1mm 虚拟焊拓扑、空间几何、下游可用性**；仅改善 raw 非流形计数、轮廓 IoU≈1 的 split 路线记为无效修复回归样本。
- 静态权重覆盖 100% 与 IK 误差 0.0mm 只证明「分配完成、骨架驱动正常」，不能单独证明蒙皮质量合格。
- 修复区必须做局部质量约束（边长比、面积比、法线/二面角变化、翻面、自相交、动态穿插），不能只看全局深穿下降。

## 5. 与现有闸门的关系（不改变现状）

- `s3gate.py` 当前只支持 `--bind-intent bind|static`；本契约的三档用途是**拟议扩展**，建议未来增加 `--use-tier full_outfit|fixed_costume|static_display` 或等价字段，默认行为不变。
- 在闸门实现之前，固定服装角色的条件验收只能作为实验报告/工程评审证据，不能写入正式放行或修改 `asset.json`。
- 任何阈值调整必须单独立项并留回归数据，不能借用途分级名义放宽。

## 6. 放行记录模板（固定服装角色）

```text
asset: <id/outfit/variant>
use_tier: fixed_costume
geometry_facts:
  raw_nonmanifold_edges: <n>
  edge_manifold_nonmanifold_edges: <n>
  shells_after_weld: <n>
  H1: FAIL|CONDITIONAL_PASS
  H3: FAIL|CONDITIONAL_PASS
conditional_evidence:
  occlusion: <report path / metrics>
  weights: <coverage / max_inf / side_leak / backend / HEAT_EMPTY diag>
  dynamic_seams: <poses / gap range / stretch p95,p99,max / pass|fail>
  dynamic_penetration: <true_depth / poses / visible classification>
uv: <islands / overlap / p95 / seam density / gate verdict>
appearance: <IoU / reference review>
known_limits: <未关闭项；不得写“不会影响” unless tested>
decision: <CONDITIONAL_PASS|BLOCKED|REJECTED>
signer / date / evidence hashes: ...
```

## 7. 莲-休闲裙第四轮试点结论

- v3 ankle-repaired：作为**优先工程候选**（非正式选版）；具备固定服装角色条件验收所需的几何修复、绑定基线与动态/UV 实验数据，但外观细节（脚踝褶皱变平、IoU 0.93–0.95）与 UV 岛数仍不足以放行。
- v2 原版：保留为**对照基线**；多壳独立结构在固定服装用途下不再等同于不可绑定，但 dynamic/UV/外观证据尚需同口径对照。
- 本契约不授权修改原始四版 OBJ、`asset.json`、`known_limits` 或硬裁阈值。