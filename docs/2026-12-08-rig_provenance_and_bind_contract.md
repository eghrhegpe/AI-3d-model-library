# 出图口径、骨架来源与绑定契约闸合卷（2026-12-08）

> 主张：出图两层单源已够、34 处渲染只 5 处该接守门；脖子没了是 HeadShell 遮挡，真问题是 1,551 顶点挂死组 `head`，随后迁权修复并以顶点位移设绑定契约闸。

> 类型：实测
> 前提：1164–1182 原篇与 a3 头发/绑定重跑；原件均在 `_archive/` 保号。
> 证据：两节 6 件 + 13 件总览表；`used_deform 71 / covered 71`；`rig_audit` 回到 `OK`。
> 边界：语义层明确降级为资产级定制；绑定契约闸的三处假通过已修，但语义白名单仍需按资产维护。
> 服役：证据
> 状态：2026-12-08 落地；2026-12-17 两卷合一，原件入 `_archive/` 保号。

## 一、出图口径纠偏与骨架来源审计（1164–1169）

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1164 | 视觉工具盘点 | `_rigcheck` 渲染/视图类 65 个工具按四层（基础设施/出图/对比审计/布局规范）盘点：丰富过头、缺统一看门狗 |
| 1165 | 出图口径纠偏 | 更正 1164：出图口径本来已有 `render_common` 与 `shotlib` 两层单源，我加的第三层是重复建设 |
| 1166 | 出图链路一页纸 | 四模块分工（pixlib/shotlib/render_common/shot_util）、唯一出图出口与接线顺序交接 |
| 1167 | 出图点名单 | 34 处 `bpy.ops.render.render(write_still=True)`：只有 5 处该接守门（已接完），其余 26 个文件不判 |
| 1168 | 「脖子没了」归因 | 转台图脸下直接接胸＝HeadShell 扣在颈部遮挡，不是拆件或权重损坏；四张对照 |
| 1169 | 骨架来源审计 | `head`/`neck` 是 Rigify 自生成控制骨（parent `MCH-ROT-head/neck`），非外来骨，从 `stageA.blend` 重 generate 同样出现；真问题是头发 1,551 顶点写在 `use_deform=False` 的死组 `head` |

### 二、两条主线

1. **出图链路**（1164–1167）：先盘点后纠偏，确认两层单源已存在（`render_common`、`shotlib`），模块分工固定为 pixlib/shotlib/render_common/shot_util；只保留唯一出图出口与 5 处必须接守门的渲染点，其余 26 个文件不判，避免把口径再加一层。
2. **骨架与视觉诊断**（1168–1169）：颈部消失定位为 HeadShell 几何遮挡而非绑定问题；骨架来源查明 `head`/`neck` 属 Rigify 控制骨（不可变形），头发权重错挂死组是后续修复对象（见 `2026-12-08-bind_contract_gate.md` 1170）。

### 三、原件索引（`_archive/`，保号留档）

- [1164-visual_tool_inventory_2026-12-08.md](_archive/1164-visual_tool_inventory_2026-12-08.md)
- [1165-shot_caliber_verdict_2026-12-08.md](_archive/1165-shot_caliber_verdict_2026-12-08.md)
- [1166-shot_pipeline_onepager_2026-12-08.md](_archive/1166-shot_pipeline_onepager_2026-12-08.md)
- [1167-render_site_triage_2026-12-08.md](_archive/1167-render_site_triage_2026-12-08.md)
- [1168-headshell_occludes_neck_2026-12-08.md](_archive/1168-headshell_occludes_neck_2026-12-08.md)
- [1169-rig_provenance_audit_2026-12-08.md](_archive/1169-rig_provenance_audit_2026-12-08.md)

## 二、绑定契约闸、死组修复与 riglib 统一（1170–1182）

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1170 | hair 死组修复 a3 | `Body_hair` 补回丢失 Armature modifier；1,551 死组顶点迁 `DEF-spine.006`，长发按 z 分三段（`DEF-spine.006`/`hair_01`/`hair_02`），袖口 420 顶点原权不动；`rig_audit` 回到 `OK` |
| 1171 | head 骨长试验 | metarig `spine.006` tail z 0.833→0.900（骨长 34.9→101.8mm），重 generate 后 73 根 DEF 骨 head 位置最大偏差 0.00mm，tail 仅 `DEF-spine.006` 变 67.16mm |
| 1172 | head_tip 止损闸 | `smart_metarig.py` 导入网格后、摆位前断言：`head_tip.z` 低于网格顶超过 `--head-tip-tol`（默认 0.05m）即拒跑；独角兽原关节被拦 167mm，修正后 gap 44.5mm 正常出 metarig |
| 1173 | 绑定契约闸 | 顶点位移是唯一同时依赖顶点+权重+骨矩阵+约束链+modifier 的量，拿它做判据「一量顶五」 |
| 1174 | 判词升级 | 修三处假通过：按件按链 `NO_BIND`、通道有效性（`deform_affected==0` 不算过）、Rigify IK_FK 自动切换 |
| 1175 | 覆盖矩阵 | `used_deform 71 / covered 71 / uncovered []`（a2 为 69/69）：骨架层无「有权重却谁也驱动不了」的隐形死骨 |
| 1176 | 部件-骨骼语义层 | 权重和=1、绑定正常、覆盖完整、契约一致，仍可能「合法但错」（长发挂手臂全过）——该层只能靠白名单 |
| 1177 | 批量回归 | 六闸在 a2/a3：9 条行为用例 + 4 条单测 + 3 处静态接线全 PASS，两条未覆盖已注明 |
| 1178 | rig 闸设计 | 不优雅的是**第二个内核**：`riglib.py` 已被 17 个脚本共用，`bind/bind_contract.py` 未引用、自写一套 pose 实现 |
| 1179 | 并回 riglib | 删第二个内核，几何口径回到唯一实现；行为逐字未变 `ALL_IDENTICAL True` |
| 1180 | gate 统一规则 | 「打印 + 落盘 + 判词 + 规则」四件散事各收一个地方；9 条快照仍 0 diff |
| 1181 | 判据边界兼容 | 六层判据只有三层同时具备真跑证据+真实拦截+已知失效史；语义层成本最高、通用性最低，降级为资产级定制 |
| 1182 | 规则接通与阈值 | 基线 `10e4ffc` 起三类改动差异性质逐条写清：规则表接通、阈值相对化、适用范围声明 |

### 二、三条主线

1. **死组与头骨**（1170–1172）：头发权重从不可变形控制骨 `head` 迁到 `DEF-spine.006` 并按 z 分三段，袖口保持原权；head 骨长试验证明延长 tail 不改 72 根骨 head；`smart_metarig` 加 `head_tip` 止损（0.05m 容差），独角兽原 167mm 误差被先拦后修到 44.5mm。
2. **契约闸与判词**（1173–1177、1181）：改用顶点位移作主判据，修 `NO_BIND`/通道有效性/IK_FK 切换三类假通过；覆盖矩阵 71/71（a2 69/69）；权重语义层靠白名单防「合法但错」；批量回归全绿；六层判据只有三层具真跑/拦截/失效史，语义层降级为资产级定制。
3. **单一内核与规则收口**（1178–1180、1182）：`bind_contract` 的第二套 pose 实现并回 `riglib`（17 脚本共用，行为逐字一致）；打印/落盘/判词/规则各收一处，9 条快照 0 diff；规则表接通、阈值相对化、适用范围声明三类改动逐条定性。

### 三、验证与遗留

- 验证：`rig_audit` 回到 OK、`ALL_IDENTICAL True`、9 条快照 0 diff、批量回归（9 行为+4 单测+3 静态）全 PASS。
- 遗留：两条批量回归未覆盖项已注明；语义层仍只能白名单（资产级定制）；1181 指出其余判据缺「真跑+真实拦截+失效史」三类证据；head 骨长试验只改 tail 不改 head 的结论需在后续 metarig 继续沿用。

### 四、原件索引（`_archive/`，保号留档）

- [1170-hair_deadshell_fix_a3_2026-12-08.md](_archive/1170-hair_deadshell_fix_a3_2026-12-08.md)
- [1171-headbone_length_trial_2026-12-08.md](_archive/1171-headbone_length_trial_2026-12-08.md)
- [1172-headtip_gate_2026-12-08.md](_archive/1172-headtip_gate_2026-12-08.md)
- [1173-bind_contract_gate_2026-12-08.md](_archive/1173-bind_contract_gate_2026-12-08.md)
- [1174-contract_judgement_upgrade_2026-12-08.md](_archive/1174-contract_judgement_upgrade_2026-12-08.md)
- [1175-coverage_matrix_2026-12-08.md](_archive/1175-coverage_matrix_2026-12-08.md)
- [1176-part_bone_semantic_2026-12-08.md](_archive/1176-part_bone_semantic_2026-12-08.md)
- [1177-batch_regression_2026-12-08.md](_archive/1177-batch_regression_2026-12-08.md)
- [1178-rig_gate_design_2026-12-08.md](_archive/1178-rig_gate_design_2026-12-08.md)
- [1179-bind_contract_into_riglib_2026-12-08.md](_archive/1179-bind_contract_into_riglib_2026-12-08.md)
- [1180-gate_unify_rules_2026-12-08.md](_archive/1180-gate_unify_rules_2026-12-08.md)
- [1181-boundary_compat_2026-12-08.md](_archive/1181-boundary_compat_2026-12-08.md)
- [1182-rules_wired_threshold_2026-12-08.md](_archive/1182-rules_wired_threshold_2026-12-08.md)

## 三、原件索引（`_archive/`，保号留档）

- [`2026-12-08-shot_pipeline_and_rig_provenance.md`](_archive/2026-12-08-shot_pipeline_and_rig_provenance.md)
- [`2026-12-08-bind_contract_gate.md`](_archive/2026-12-08-bind_contract_gate.md)
