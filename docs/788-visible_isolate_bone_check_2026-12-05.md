# 788 · 骨骼包含检查必须「隐藏隔离」：此前所有 cover 读数都统计了隐藏件
> 一句话：`bone_cover` 从来没看可见性，裙子/发丝/对侧腿都被圈进同一个圆柱，所以「腿缺件」的读数不是缺皮，是圈里全是别人的皮；`COVER_REV=2` 补上隐藏跳过与区间隔离。
> 服役：证据
> 来源：本机实测（bone/bone_cover.py `COVER_REV=2` 的可见性/区间隔离实现 + test_bone_cover 30 项守卫）
> 状态：已落地

日期：2026-12-05
工具：`_rigcheck/bone/bone_cover.py`（`COVER_REV=2` 满口径，新增可见性与区间隔离）、`_rigcheck/riglib.py`（`is_hidden` / `visible_meshes`）

## 一、违规：脚本从来没看可见性

`riglib.mesh_children()` 只判断「有没有指向该骨架的 Armature 修改器」，`bone_cover._main()` 直接拿它的结果当统计源。于是：

- `hide_viewport=True`、`hide_get()=True`、集合/层集隐藏的网格，**照样进方位桶统计**；
- 检查左小腿时，裙子、发丝、对侧腿、袖口全在同一根 R=40mm 圆柱里；
- 「腿缺件」这个结论就是在这里出来的——不是皮缺，是圈里全是别人的皮。

规范要求本来就是：**绑一个区间时隐藏其余部件，脚本只对显示的东西做判断**。工具缺这一步，前面 12/32、6/32 这类读数不能当缺件证据。

## 二、改法

1. `riglib.is_hidden(ob)`：`hide_viewport` / `hide_render` / `hide_get()` / `visible_get()`，任一为真即隐藏。
2. `riglib.visible_meshes(arm)`：绑到骨架且真的可见的网格。
3. `bone_cover._main()`：先取 `cand`，再过 `is_hidden`，差额写进 `hidden_skipped`；全隐藏时直接 `NO_MESH`（不返回空壳全绿）。
4. `--isolate leg.L | arm.L | hand.R`：只取「主导骨落在该区间顶点组集合」的顶点（集合由 `CHAIN_PREFIX` 推出，含 `.001` 变体）。
5. `in_scope()`：隔离时非本区间的骨标 `SKIPPED`，`judged` 不计入，避免 30 条假 EXPOSED 刷屏。

实证（`/tmp/sl/c3_hid.blend`，全部 mesh `hide_viewport=True`）：

```
NO_MESH
```

证明隐藏件确实不再参与。

## 三、隔离后的读数（丛雨，R=40mm）

未修骨（`congyu_walkik.blend`）：

| 范围 | 骨 | cover | n |
|---|---|---|---|
| `leg.L` | `DEF-shin.L` | **0.00** | **0** |
| `leg.L` | `DEF-foot.L` | **0.00** | **0** |
| `leg.L` | `DEF-thigh.L.001` | 0.67 | 132 |
| `arm.L` | `DEF-hand.L` | 0.17 | 6 |
| `arm.L` | `DEF-forearm.L` | 0.33 | 9 |

重排左腿骨链后（`/tmp/sl/c3.blend`）：`leg.L` 判 7 根，EXPOSED 只剩 `DEF-toe.L`（脚尖边界），`thigh/shin/foot` 全 `COVERED`。

## 四、结论

- **n=0 才是「缺件」**：隔离后骨周围一个顶点都没有。丛雨左小腿属这一类，但原因是骨偏出肉约 100mm（见 787 的更正），不是皮缺失——重排骨骼后立刻 1.00。
- **手臂是真缺**：隔离后 `hand.L` 只有 6 个顶点、`forearm.L` 9 个，改骨救不回来。
- **半径口径**：默认半径按骨长比例算（阈值见 `docs/782`），对细长肢体过大——骨长 355mm 时会顶到上限、把裙子圈进来；区间隔离时必须同时固定 `--radius 40`。

## 五、守卫（tests/test_bone_cover.py，30 项）

- 必须过 `is_hidden`；
- 必须输出 `hidden_skipped`；
- 必须有 `isolate` + `in_scope`，隔离外标 `SKIPPED`；
- 隔离必须按主导骨筛顶点（`max(v.groups)`）。
