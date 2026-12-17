# 903 · GSD 第一阶段：面级资产基线（part_manifest）2026-12-14

> 一句话：验收标准不是「识别出多少部件」，而是对任意输入 OBJ 都能证明每个原始面去了哪里、为什么在那里、这份记录属于哪个版本。
> 服役：证据
> 来源：22 套服装 G1 七项实测（22/22 PASS）
> 状态：12-14 建；入口 `python3 _rigcheck/run.py partmanifest`，读数 `_rigcheck/reports/part/manifest/` + `GSD_baseline_2026-12-14.json`（已出库，现存数据仓 `rigcheck-reports/part/`）

## 一、五条设计约束（冻结，改动需另开 ADR）

1. **唯一焊接入口**：`rigcheck_util.weld_remap`（round4 = 0.1mm 量化）+ `uf_find/uf_union`。本阶段不新增任何焊接或并查集实现。
2. **壳体是区域基线**：以焊后连通壳（≈ Blender「P 键 By Loose Parts」）作初始分组。原始松散块不分组——实测 1400+ 块里 97% 是 UV/法线缝合假边界（docs/902）。
3. **原始面索引不可变**：`face_runs` 只指向原始 OBJ 面号。链条：原始顶点 →`weld_remap`→ 焊接顶点 →`uf_find`→ 壳体 →面首顶点→ 原始面索引。
4. **几何与语义分离**：壳体存在 ≠ 语义成立，初始一律 `semantic=unknown / confidence=0.0 / binding_role=null`。
5. **版本绑定**：manifest 带 `source_sha256`；哈希不符即 `STALE`，拒绝把旧 manifest 绑到新网格。

三个禁区（保护基线不被污染）：不自动命名、不按 `tripo_part_N` 推语义、不引入视觉识别 / Blender 节点分析 / asset_id 体系。

## 二、schema（schema_version=1）

```json
{
 "schema_version": 1, "generator": "part/part_manifest.py",
 "asset": {"asset_id": "路径派生标签", "source_path": "rigcheck-assets/…/*.obj",
           "source_sha256": "…", "weld_tolerance_mm": 0.1, "weld_quant_digits": 4,
           "source_vertex_count": 39831, "source_face_count": 28603},
 "components": [{"component_id": "shell_0001", "face_runs": [[0, 3], [5, 9]], "face_count": 9,
                 "vertex_count": 8, "bbox_min": [x,y,z], "bbox_max": [x,y,z],
                 "semantic": "unknown", "confidence": 0.0, "binding_role": null}],
 "coverage": {"source_face_count": 28603, "assigned_face_count": 28603,
              "unknown_face_count": 28603, "unassigned_face_count": 0, "unassigned_faces": []}
}
```

- `face_runs` 是闭区间压缩，`decode_runs(·)` 无损还原；区间必须升序、不重叠、不空。
- `component_id` 按**最小原始面号**排序取名 → 同内容必然同 id；但它**不是跨版本身份**，换版本就重建。
- `asset_id` 只是路径派生标签（`资产/服装`），本阶段不做独立身份体系。

## 三、G1 覆盖率断言（六项 + 版本）

| 检查 | code | 要求 |
|---|---|---|
| 面覆盖 | `COVERAGE` | 每个原始面必须归属某壳，或显式进 `unassigned_faces` |
| 无重复 | `DUPLICATE` | 同一面不得被两壳认领 |
| 无越界 | `IN_RANGE` | 面号 ∈ [0, 面总数) |
| 无丢失 | `NO_LOSS` | manifest 面数与源文件当前面数（及实际扫描）一致 |
| 可逆 | `REVERSIBILITY` | 区间解码无损，`face_count` 与展开数一致 |
| 语义初始态 | `SEMANTIC_INITIAL` | 一律 unknown / 0.0 / null |
| 版本绑定 | `STALE` | sha256 不符即拒 |

**UNKNOWN 是合法显式状态，未归属才是违规**——空面（`f` 后无顶点）不会被静默吞掉，会记进 `coverage.unassigned_faces` 并让 G1 FAIL。

## 四、四组盲测（先四组、后全量，按纪律执行）

| 组 | 资产 | 形态 | 壳 | 面 | 最大壳 | top5 | G1 | 确定性 | 耗时 |
|---|---|---|---|---|---|---|---|---|---|
| A | 丛雨/刀服 | UV 假断裂（1500+ 松散块） | 88 | 28603 | 25.7% | 69.1% | PASS | ✓ | 0.32s |
| B | 百可花/和服 | 多 Object `tripo_part_*` | 119 | 48635 | 11.0% | 32.6% | PASS | ✓ | 0.22s |
| C | 蕾娜/当地服饰 | 单一连通壳 | 1 | 59854 | 100.0% | 100.0% | PASS | ✓ | 0.26s |
| D | 静羽/魔法少女 | 中间形态（o 段 1） | 95 | 54648 | 12.9% | 43.9% | PASS | ✓ | 0.23s |

六项对比全部做过：面总数与 manifest 一致（A 28603、B 48635、C 59854、D 54648）、壳集互斥（G1 DUPLICATE 0）、同内容重复运行逐字相同、换运行顺序无影响、内容不变时面索引稳定、改文件后旧 manifest 判 `STALE`（单测 16 条覆盖，含 `f` 空面必须显式记账）。

## 五、全量 22 套基线（G1 22/22 PASS，全部 unknown）

| 服装 | 壳 | 面 | 最大壳 | top5 |
|---|---|---|---|---|
| 丛雨/刀服 | 88 | 28603 | 25.7% | 69.1% |
| 丛雨/制服 | 47 | 28433 | 52.3% | 76.2% |
| 丛雨/寝間着 | 21 | 27554 | 70.6% | 95.5% |
| 丛雨/私服 | 46 | 50956 | 21.6% | 62.8% |
| 茉子/制服 | 41 | 49895 | 27.0% | 67.2% |
| 茉子/忍者服 | 47 | 26370 | 26.2% | 70.5% |
| 茉子/私服1 | 73 | 28406 | 30.9% | 54.8% |
| 茉子/私服2 | 26 | 28262 | 47.3% | 88.2% |
| 芳乃/制服 | 56 | 49833 | 23.0% | 57.9% |
| 芳乃/寝衣装 | 31 | 27890 | 63.7% | 87.0% |
| 芳乃/私服 | 65 | 29807 | 36.8% | 69.9% |
| 蕾娜/当地服饰 | **1** | 59854 | 100.0% | 100.0% |
| 小春/制服 | 38 | 27509 | 39.5% | 71.3% |
| 小春/甜品店服 | 35 | 27065 | 32.6% | 59.2% |
| 小春/私服 | 53 | 50801 | 15.5% | 44.5% |
| 芦花/私服 | 63 | 52594 | 40.0% | 68.0% |
| 战舰独角兽/常服 | 332 | 45824 | 14.6% | 44.9% |
| 所长/常服 | **1** | 59938 | 100.0% | 100.0% |
| 莲/常服 | 67 | 48273 | 28.1% | 78.1% |
| 碧蓝独角兽/幸福乐章 | 77 | 52052 | 16.3% | 47.0% |
| 百可花/和服 | 119 | 48635 | 11.0% | 32.6% |
| 静羽/魔法少女 | 95 | 54648 | 12.9% | 43.9% |

## 六、基线自己暴露的三件事

1. **「一个壳 = 一个语义部件」根本不成立。** 最大壳占比 11.0%–100%：丛雨寝間着 70.6% 的壳体（一件长衫）不可能只对应「一个部件」；蕾娜/所长整件就是一个壳，五个语义区却在一个壳里。**壳只是「不会被撕裂的最小单元」，不是语义单元。**
2. **Tripo 的 `tripo_part_N` 拆件也不是干净分区。** 百可花 `o` 段 169 个 → 焊 0.1mm 后只剩 **119** 壳（50 段彼此相接被并）；小春私服 118 → 53，莲 103 → 67。所以它的编号既无语言意义，也非稳定分区，只能当「曾经切过」的提示。
3. **面级基线本身已经能当回归锚**：332 壳（战舰独角兽）和 1 壳（蕾娜）是同一套流程跑出来的，说明这套映射不依赖「模型长什么样」，只依赖字节。

## 七、本阶段明确未做

- 语义词典（`configs/part_ontology.json`）与几何候选规则（下一阶段，路径 A 弱版）。
- 视觉路径（路径 B）：本机无图像理解通道与凭证，留待有通道时；输出仍只允许 `region_id → semantic`，不回写网格。
- `binding_role` 与 G4 绑定适用性：需要骨架/权重侧读数，暂无。

## 八、复现

```bash
python3 _rigcheck/run.py partmanifest rigcheck-assets/…/x.obj --out /tmp/m.json   # 建 manifest
python3 _rigcheck/run.py partmanifest /tmp/m.json --check                        # G1 + STALE
python3 _rigcheck/tests/test_part_manifest.py                                    # 16 条契约
```
