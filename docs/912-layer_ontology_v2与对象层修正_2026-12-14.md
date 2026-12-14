# 912 · layer ontology v2 冻结：对象层与部件语义分轴（2026-12-14）

> 一句话：G3 的输入对象被正式改判——不是「服装网格」而是「含身体/头发/鞋/服装的全身角色」；因此 region 语义拆成 layer / semantic / binding_role 三个独立维度并冻结成 v2，v1 文件一律迁成 `layer=unknown`（绝不按语义反推 garment），新增 `LAYER_SEMANTIC_COMPATIBILITY` 门禁，芳乃与百可花的 `body_ring` 以 `NEEDS_SPLIT / CROSS_LAYER_REGION` 挂起。
> 服役：现役
> 来源：五套金标 reconciled v1 + 蕾娜 seg40 候选 + 词典 v1→v2
> 状态：12-14 冻结；confirmed 仍为 0（这是正确状态，不是阻塞）

## 一、被修正的前提

G3 原先默认输入是服装网格。911 的渲染证明五套都是全身角色：蕾娜 59,854 面里有眼睛、头发、手指、鞋；芳乃 `region_0001`（`body_ring`，18,081 面）z 跨 11.2→984.4 mm，把双腿和双袖都算进去了。

前提错的后果不是「分区不准」，而是「分区对象不存在」——`front_panel/back_panel` 描述的是一件只有布的衣服，而手里这件从头顶长到鞋跟。

## 二、词典 v2：三条轴，互不推导

`configs/part_ontology.json` v2（`version: 2`）：

| 轴 | 取值 |
| --- | --- |
| `layer` | `body` / `hair` / `garment` / `footwear` / `accessory` / `unknown` |
| `semantic` | 按层限定（见下） |
| `binding_role` | `deform` / `cloth_sim` / `rigid_attach` / `none` / `unknown` |

各层允许的语义（`layer_semantics`）：

- `body`：`skin_surface` / `head` / `neck` / `hand` / `foot` / `unknown`
- `hair`：`hair_mass` / `unknown`
- `garment`：v1 的 14 个服装件（`front_panel` / `back_panel` / `body_ring` / `sleeve` / `hem` / `lining` / …）
- `footwear`：`shoe` / `boot` / `sock` / `unknown`
- `accessory`：`hat` / `bag` / `jewelry` / `unknown`
- `unknown`：仅 `unknown`

三条纪律写进文件而不靠口头：

1. `skin` **不是** layer，只作为 `body` 层的 `skin_surface` 存在。
2. `layer=body` ≠ `binding_role=deform`；层与绑定角色各自裁决。
3. `footwear` 的 `boot/sock`、`accessory` 的 `hat/bag/jewelry` 标为暂定词（`layer_notes.provisional`）——任何资产上都没核过，签前先落证据。

## 三、迁移：缺 layer 一律 unknown，绝不反推

`part_region.migrate_layers()`：

- v1 region 缺 `layer` → `layer="unknown"` + `layer_migrated_from="absent"`；
- 历史条目同样补；
- 写 `region_schema_version=2` 与 `schema_migrations[]` 留痕；
- **不按 semantic 推断 garment**——`front_panel` 在 v1 里默认是服装件，但 v1 从未验证过对象是不是纯服装，按名字反推等于把未验证的前提写成事实。

五套迁移结果（`partadjudicate ... --action migrate_schema`，全部 G3 PASS）：

| 资产 | 版本 | 迁移后状态 |
| --- | --- | --- |
| 蕾娜_当地服饰 | v2 → v3 | 1×`region_unknown`（59,854 面，unknown 层） |
| 百可花_和服 | v1 → v2 | `region_0001` body_ring / layer unknown；unknown 37,071 |
| 芳乃_私服 | v1 → v2 | `region_0001` body_ring / layer unknown；unknown 11,726 |
| 丛雨寝間着 | v1 → v2 | 1×`region_unknown`（27,554 面） |
| 战舰独角兽 | v1 → v2 | 1×`region_unknown`（45,824 面） |

## 四、新门禁：LAYER_SEMANTIC_COMPATIBILITY

判据（`part_region.check_reconciled` 与 `part_adjudicate.review_problems` 两处同源）：

- `layer=garment` 却用 `skin_surface` → 红；
- `layer=body` 却用 `front_panel` → 红；
- `layer=unknown` 进 `confirmed` → 红；
- `layer` 写成多值（列表）→ 红；
- 缺 `layer`（未迁移）→ 红。

边界特意收在「要签字/已签字」：draft 允许暂挂（`layer=unknown` + 旧服装语义），但它**永远签不成**——这就是「跨层未拆不得确认」的可执行版本。检查器不为 draft 制造噪音，也不会放过任何一次确认。

`add_region` 同步收紧：新 region 必须给合法 `layer`，且 `semantic` 必须在该层允许表内，否则 `DECISION`，不落盘。

## 五、芳乃 / 百可花：NEEDS_SPLIT，不是 REJECTED

| 资产 | 证据 | 裁决 | 原因码 |
| --- | --- | --- | --- |
| 芳乃_私服 | 18,081 面，z 11.2→984.4 mm（973 mm），含双腿、双袖 | `needs_split` | `CROSS_LAYER_REGION` |
| 百可花_和服 | 11,564 面，z 395.0→967.8 mm（573 mm），x 跨 ±292 mm | `needs_split` | `CROSS_LAYER_REGION` |

`needs_split` 现在也必须带原因码（闭表 `CROSS_LAYER_REGION / MIXED_STRUCTURE / SIZE_TOO_LARGE / OTHER`）+ note + reviewer + at，否则 `SPLIT_REASON` / `REVIEW_EVIDENCE` 判红。

选择 `NEEDS_SPLIT` 而不是 `REJECTED`：z 跨度足以否定「它是一个可信腰环」，但不足以否定「里面含有可独立识别的服装部件」。旧 region、面集、审核记录全部留在版本链里（`_history/`），没有原地改写。

## 六、P1 骨架：候选带出结构读数，层留白

蕾娜 seg40 重出一版（`candidates/蕾娜_当地服饰_seg40_v2.json`），每块增加：`z_mm`、`height_band`（相对全网格高度）、`touches_ground`、`layer="unknown"`、`layer_hint_note`。

| 候选 | 面 | z 范围 mm | 高度带 | 接地 | layer |
| --- | --- | --- | --- | --- | --- |
| cand_0001 | 30,722 | −211.4 → 108.8 | 0.000–0.979 | 是 | unknown |
| cand_0002 | 19,387 | −93.5 → 115.5 | 0.361–1.000 | 否 | unknown |
| cand_0003 | 7,111 | −30.9 → 76.0 | 0.552–0.879 | 否 | unknown |

三块的高度带互相重叠（cand_0001 从地面一直到 97.9% 身高），这从数据上再次说明它们不是按「上身/下身」分的。**候选层全部 unknown 是结论，不是偷懒**：一块同时盖住鞋、腿和裙的候选，没有任何一个层名是诚实的。

顺带一个 schema 后果：`add_region` 现在要求合法 layer 与层内语义，所以「折角块」在人工给出层之前**无法变成 region**——这正是想要的，候选不再能冒充区域。

## 七、验证与提交

- 测试：`tests/test_part_layer.py` 12 项（L-01…L-08）全绿；`test_part_region` 19 项、`test_part_adjudicate` 23 项、`test_part_binding` 15 项、`test_part_seg` 8 项、`test_part_manifest` 16 项、`test_part_classify` 18 项、`test_part_review` 17 项、`test_part_viewer` 6 项、`test_part_blender_check` 8 项无回归。
- 修掉两个真 bug：`needs_split` 不在 `draft` 的可迁移集合里（人工无法直接从 draft 判拆）；重算面集时把 `region_unknown` 自己算进「已认领」，导致兜底桶被自己吃掉（百可花 37,071 面一度丢失）。
- 账本：五套 v2/v3 与 `_history/` 留档、`decisions/_migrate_schema_v2.json`、`decisions/queue_2026-12-14_v2.json`。

## 八、还没做（按你的分级）

- P2 六视图人工审查：现有 4 视图（`+Z/−Z/+X/−X`）已在交付目录，等你看交界。
- P3 签署：`confirmed` 仍为 0；dry-run PASS 不升级为 confirmed。
- 下一步只剩人的动作：先给蕾娜第一块 `layer=body`（腿/鞋/头/发可指认），再谈衣服内部结构。