> 一句话：**拆件规范有（`1003`），闸门没有**：`1003` 只允许「材质分区/遮盖」「跨关节长壳自建骨链」两条正当理由，且明确反对 100+ 件乱拆；但 `status_schema`/`asset.json`/`glb_gate` 里没有 `parts`/`split` 字段，四件交付「该拆未拆」照样 PASS
> 服役：证据
> 来源：本机实测四件 `*_walkik.blend` + `docs/1003` 口径
> 状态：12-05 建（12-06 转证据：阈值与判词以 `docs/793` 为准）

# 789 · 拆件：规范有，闸门没有

> **后续更正（2026-12-06，`793`）**：本文表格里的 `MONOLITH/PARTIAL` 是当时 `split_audit` 的口径，已废弃；按 `split_gate` 六判据重测，三件单对象仍 FAIL，莲也由 `PARTIAL` 改判 `SPLIT_FAIL`（G3/G4/G5）。



日期：2026-12-05
工具：`_rigcheck/split/split_audit.py`（新）、`run.py split`、`tests/test_split_audit.py`（13 项）

## 一、先回答：规范里有没有「必须拆件」

**有规范，但不是「必须拆」，是「按理由拆」。** `docs/1003-part_split_bind_guide_2026-12-02.md` 定调得非常明确：

1. **材质分区 / 遮盖关系**：不同部件要不同材质槽，或存在前后遮盖（头发压脸、裙摆压腿），引擎里要独立 mesh 排序；
2. **跨关节长壳自建骨链**（裙摆、长发、大袖）：不拆出来，自动权重会把一整件切给多根骨分食，抬腿裙片被拖走、抬肩双马尾被拉断。

并且明确反对无差别拆：莲 103 件逐件贴图 = 6,569 岛 / 103 张碎片 / 103 draw call。

另有两条旁证：`docs/001-RIGCHECK.md` 用「分件（Body/Head）」做跨件错位测量；`docs/002-ASSET_STANDARD.md` 把拆件列为不可逆拓扑分叉、要建二级目录。

**缺的是闸门。** `status_schema`、`asset.json`、`glb_gate`、`deform_probe` 里没有任何 `parts` / `split` 字段或门限。按 `1003` 两条理由该拆而未拆的资产，现有流程照样 PASS——这才是「不会拆件」拦不住的原因。

## 二、交付件实际长什么样

| 资产 | 真实网格对象 | WGT 辅助件 | 材质 | 最大连通壳占比 | 判定 |
|---|---|---|---|---|---|
| 丛雨 | **1**（`Body` 25,901 v / 49,777 f） | 132（2–52 v，共 4,280 v） | **1** | 21.4% | MONOLITH |
| 芳乃 | **1**（`Fangnai_Sym_Body` 25,966 v） | 132 | **1** | 22.7% | MONOLITH |
| 芦花 | **1**（`Body` 27,196 v） | 132 | **1** | 22.3% | MONOLITH |
| 莲 | **105**（`LianBody` + 104 个 `tripo_part_*`） | 132 | 2 | 100%（单件内） | PARTIAL |

三件是「一块几何 + 132 个 Rigify 权重点云」，`asset.json` 里 `geometry.materials = 1`，`glb_gate` 照样 PASS。

莲看着有 105 个对象，但 `tripo_part_0` 一个对象内部就有 **813 个连通壳**、最大壳仅 337 顶点，命名全是 `tripo_part_N`（`named=0`）。这是**碎**，不是**拆**：没有部位语义，换皮/换材质/上物理时比单件更难用。

## 三、判据

```
parts           真实网格对象数（排除 WGT-*）
materials       跨件去重材质数
max_shell_share 最大连通壳顶点占比
named_parts     名字含部位词的件数

SPLIT_OK  parts ≥ 4 且 materials ≥ 3 且 max_shell_share ≤ 0.40
PARTIAL   parts ≥ 2 且（materials ≥ 2 或 max_shell_share ≤ 0.60）
MONOLITH  其余
```

拆件的实际用途决定了这几个字段：不拆就不能局部换皮、局部改材质、局部上布料/物理、局部重绑，任何一处出问题都得整块返工。`parts` 量「能不能单独选中」，`materials` 量「能不能单独贴」，`max_shell_share` 量「是不是焊死成一体」，`named_parts` 量「拆出来的东西有没有语义」。

## 四、建议的交付门槛（未启用，等定）

`parts ≥ 4`、`materials ≥ 3`、`max_shell_share ≤ 0.40`、`named_parts ≥ 3`，四项全过才允许 `PASS`；否则 `PASS_WITH_LIMITS` 并写明「单对象交付，局部不可替换」。现行四件按这条线全部降级。
