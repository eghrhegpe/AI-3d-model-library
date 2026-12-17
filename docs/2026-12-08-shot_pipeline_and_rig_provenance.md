# 出图口径与骨架来源审计合卷（1164–1169，2026-12-08）

> 一句话：出图工具四层盘点后纠偏——`render_common` 与 `shotlib` 已有两层单源（第三层是重复建设），四模块分工与唯一出图出口固化，34 处渲染只剩 5 处该接守门；同期查明「脖子没了」是 HeadShell 遮挡、`head/neck` 是 Rigify 控制骨，真问题是 1,551 顶点挂在死组 `head`。
> 服役：证据
> 来源：1164–1169 共 6 篇（12-08 出图口径纠正与骨架来源审计）；原件已入 `_archive/` 保号。
> 状态：2026-12-08 落地；合卷 2026-12-17。

## 一、6 件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1164 | 视觉工具盘点 | `_rigcheck` 渲染/视图类 65 个工具按四层（基础设施/出图/对比审计/布局规范）盘点：丰富过头、缺统一看门狗 |
| 1165 | 出图口径纠偏 | 更正 1164：出图口径本来已有 `render_common` 与 `shotlib` 两层单源，我加的第三层是重复建设 |
| 1166 | 出图链路一页纸 | 四模块分工（pixlib/shotlib/render_common/shot_util）、唯一出图出口与接线顺序交接 |
| 1167 | 出图点名单 | 34 处 `bpy.ops.render.render(write_still=True)`：只有 5 处该接守门（已接完），其余 26 个文件不判 |
| 1168 | 「脖子没了」归因 | 转台图脸下直接接胸＝HeadShell 扣在颈部遮挡，不是拆件或权重损坏；四张对照 |
| 1169 | 骨架来源审计 | `head`/`neck` 是 Rigify 自生成控制骨（parent `MCH-ROT-head/neck`），非外来骨，从 `stageA.blend` 重 generate 同样出现；真问题是头发 1,551 顶点写在 `use_deform=False` 的死组 `head` |

## 二、两条主线

1. **出图链路**（1164–1167）：先盘点后纠偏，确认两层单源已存在（`render_common`、`shotlib`），模块分工固定为 pixlib/shotlib/render_common/shot_util；只保留唯一出图出口与 5 处必须接守门的渲染点，其余 26 个文件不判，避免把口径再加一层。
2. **骨架与视觉诊断**（1168–1169）：颈部消失定位为 HeadShell 几何遮挡而非绑定问题；骨架来源查明 `head`/`neck` 属 Rigify 控制骨（不可变形），头发权重错挂死组是后续修复对象（见 `2026-12-08-bind_contract_gate.md` 1170）。

## 三、原件索引（`_archive/`，保号留档）

- [1164-visual_tool_inventory_2026-12-08.md](_archive/1164-visual_tool_inventory_2026-12-08.md)
- [1165-shot_caliber_verdict_2026-12-08.md](_archive/1165-shot_caliber_verdict_2026-12-08.md)
- [1166-shot_pipeline_onepager_2026-12-08.md](_archive/1166-shot_pipeline_onepager_2026-12-08.md)
- [1167-render_site_triage_2026-12-08.md](_archive/1167-render_site_triage_2026-12-08.md)
- [1168-headshell_occludes_neck_2026-12-08.md](_archive/1168-headshell_occludes_neck_2026-12-08.md)
- [1169-rig_provenance_audit_2026-12-08.md](_archive/1169-rig_provenance_audit_2026-12-08.md)