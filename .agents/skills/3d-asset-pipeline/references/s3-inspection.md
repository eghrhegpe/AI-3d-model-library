# G1 出口体检 · 白模体检总入口（路由）

**本卡只做路由**：G1 出口体检的活拆成三件，按顺序做，每件一张卡。判据落在各自的卡里。

| 顺序 | 卡 | 回答什么 |
|---|---|---|
| 1 | [s3-white-model-check](s3-white-model-check.md) | 这版几何能不能当基准版？出口硬闸 5 条 |
| 2 | [s3-format-selection](s3-format-selection.md) | FBX / OBJ / GLB 各存哪条腿？ |
| 3 | [s3-variant-selection](s3-variant-selection.md) | 多版里推荐哪版？怎么表述？ |

## 30 秒命令速查

```powershell
python _rigcheck\run.py s3gate x.obj|x.glb   # 一条链出总判定（pass/fail 进退出码）
python _rigcheck\run.py raw obj_peek -- x.obj           # 焊接三数
python _rigcheck\run.py raw part_peek -- x.obj --json out.json
python _rigcheck\run.py raw part_peek -- a.obj --compare b.obj
```

## 出口（硬）

G1 出口体检出基准版后**只能**在两条分支里二选一，**直接进 U2 属于跳级**：

- G2 贴图·整模 UV → 贴图（工具卡 s4a → s5a）：[s4a-smart-uv](s4a-smart-uv.md) → [s5a-texture-first](s5a-texture-first.md)
- G2 贴图·拆分 → 补全（工具卡 s4b）：[s4b-cloud-split](s4b-cloud-split.md)

**进 G2 贴图（网页 UV 或拆分）前必须过 [s3-white-model-check](s3-white-model-check.md) §出口硬闸**：
本地落盘 + 同件 `s3gate` 读数 + 原始件归档 + 局部重试决定 + 分支二选一。
没有本地读数 = 留在本地，网页展 UV 前先出读数。

## 旧锚点迁移

原 `s3-inspection.md` 的 `§对照闸` / `§判据口径` 已拆进 [s3-white-model-check](s3-white-model-check.md)
（`§目检` / `§判据口径`）；`§格式选型口径` → [s3-format-selection](s3-format-selection.md)；
`§选版规范` → [s3-variant-selection](s3-variant-selection.md)。

## 详读指针

`docs/001` 闸门手册 · `docs/119` §五判据 · `docs/712` b/χ · `docs/714` FBX ·
`docs/717` 选版 · `docs/704` §八 非流形≠重生成理由 · `docs/222` s3gate · `docs/223` 白模 overlay 标定。
