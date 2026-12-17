# SpringBone 物理层可行性与 DeepSeek 权重对照合卷（1111、1114–1118，2026-12-07）

> 一句话：T5 最小验证收口——VRM SpringBone 在 node 无头 runtime 真算、Blender 5.2.5 + addon 4.10.5 出件闭环打通；探针收编为 `run.py spring`；多链无耦合、inside 球 collider 生效但改写静息；独角兽常服件目前只到骨级 demo，不具真实发/裙接入条件。
> 服役：证据
> 来源：1111、1114–1118 共 6 篇（12-07 DeepSeek 权重盘点 + T5 物理层验证）；原件已入 `_archive/` 保号。
> 状态：2026-12-07 落地；合卷 2026-12-17；Houdini 未验、独角兽 humanoid 链与变形链不共祖。

## 一、6 件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1111 | DeepSeek 娘配骨盘点 | mixamo 67 骨、54 根有权重、13 根零权重；头发 58% 挂头 / 29% 挂 Spine2，裙 96% 挂 Hips，无肢端串扰；存在「过归一」与 4 骨截断风险 |
| 1114 | T5 SpringBone 可行性 | node 无头 runtime 真算（解析层+运行时两层证据、三组对照、跨件复算）；Blender 5.2.5 + addon 4.10.5 出件闭环打通；Houdini 本机无运行时未验 |
| 1115 | DeepSeek deformer 开关 | Hair/Skirt 骨骼修改器 viewport+render 全关→本来不跟骨架动；接上后头发用 hn 直接对；裙全 Hips 漏大腿，下摆侧向补 0.5–0.9 大腿权重把越界顶点 375→个位数 |
| 1116 | `run.py spring` 探针转正 | 纯 Python 解析（humanoid/链/参数/collider）+ `--run` 才调 node 无头测垂落/超调/收敛；2,716 B 仓内 fixture；默认 SKIP 的离线回归；读数与 1114 基线逐位吻合 |
| 1117 | 多链 + inside collider | 同 head 加第二条链，第一条链垂落 Δ=0.000 mm（无 collider 链间不耦合）；inside 球 collider 生效（末帧 8/8 关节球内，对照全程球外），但改写静息：A 链 3D 垂落 158.26→193.46 mm、Y 118.22→68.32 mm |
| 1118 | 独角兽常服件 spring 接入 | 骨架在、VRM 1.0 能导出、spring 链能摆；但 humanoid 链 `hips.001→spine→head.001` 与变形链 `DEF-spine…006→SPR-hair` 并行不共祖：转 humanoid head 链位移 0.000 mm，转 `DEF-spine.006` 才 13.60 mm；仅骨级 demo + 40 顶点权重迁移 |

## 二、结论与证据链

1. **可行性**（1114）：VRM SpringBone 在 node 无头 runtime 可复算，Blender 侧可出件；Houdini 未验证。解析层与运行时两层证据、三组对照、跨件复算构成 T5 收口。生产用例收编成 `run.py spring`（1116），默认 SKIP，只有 `--run` 才调 node，离线回归用 2,716 B fixture，读数与基线逐位一致。
2. **机制边界**（1117）：无 collider 时链间互不影响（Δ=0.000 mm）；inside 球 collider 真生效但会吸附加载、重写静息垂落，不能当纯防穿开关用。
3. **权重对照**（1111/1115）：DeepSeek 资产先查功能开关（Hair/Skirt 修改器 viewport+render 关着），接上后再看权重；头发权重挂头/Spine2 可直接参照，裙全挂 Hips 会使下摆越界，侧向补 0.5–0.9 大腿权重后越界顶点从 375 降至个位数。
4. **真资产接入**（1118）：独角兽常服件导出后 humanoid 链与变形链并行不共祖，humanoid 驱动传不到 `SPR-hair`，不具备真实发/裙 spring 接入条件，当前只到骨级 demo 与 40 顶点权重迁移。

## 三、验证与遗留

- 验证入口：`run.py spring`（解析 + `--run`）、仓内 2,716 B fixture、与 1114 基线逐位对拍；VRM 1.0 导出闭环（Blender 5.2.5 + addon 4.10.5）。
- 遗留：Houdini 运行时缺失未验；collider 对静息态的影响需在正式参数里纳入；独角兽需先解决 humanoid 链与变形链共祖（或改用可驱动的挂点）才谈真实发/裙 spring；DeepSeek 过归一与 4 骨截断需在换权重时复核。

## 四、原件索引（`_archive/`，保号留档）

- [1111-deepseek_weight_inventory_2026-12-07.md](_archive/1111-deepseek_weight_inventory_2026-12-07.md)
- [1114-vrm_springbone_feasibility_2026-12-07.md](_archive/1114-vrm_springbone_feasibility_2026-12-07.md)
- [1115-deepseek_deformer_enable_2026-12-07.md](_archive/1115-deepseek_deformer_enable_2026-12-07.md)
- [1116-spring_probe_tool_2026-12-07.md](_archive/1116-spring_probe_tool_2026-12-07.md)
- [1117-spring_multichain_collider_2026-12-07.md](_archive/1117-spring_multichain_collider_2026-12-07.md)
- [1118-unicorn_spring_access_2026-12-07.md](_archive/1118-unicorn_spring_access_2026-12-07.md)