# docs/808 — 贴图（2K + PBR）的权威源是 tripo 原生导出，不是 `.blend`

2026-12-06 · 关联 `docs/807`（重导 GLB）、`docs/806`（账盘脱节）

> 一句话：tripo 原生导出给了 4 张 2K PBR（basecolor / normal / roughness / metallic），而 `.blend` 里只留了 1 张 `tripo_rgb_*.jpg`——丛雨那张是 2048² 且打包可用，**芳乃 / 芦花那两张是 0×0、未打包、引用的 jpg 全仓不存在**。所以「从 `.blend` 重导 GLB」对三件里有 1 件会出白模；贴图不该从 blend 走，`relink --write` 已加贴图门禁。
> 服役：现役
> 来源：用户「贴图生成（2K）我不是已经放了 tripo 原生导出吗，带贴图加 PBR，那里还需要从 blender 重新导入？」；实测 mtl / blend images / 重导 GLB 的 JSON
> 状态：已落地（`tex_probe` 门禁）；**`texlink` 已无对象（2026-12-12 核实关闭）**：3 个旧 `*_sym_animated.blend` 全不在盘上，v21+ 新件自带 4 张 2Kpbr

## 一、两条链路各有什么

**tripo 原生（`rigcheck-assets/**/生成源（tripo3d-p2）/智能网格/`）**

```
丛雨-校服-v4.obj + .mtl
  map_Kd  丛雨-校服-v4_basecolor.jpg
  map_Kn  丛雨-校服-v4_normal.jpg     （map_Bump 同图）
  map_Pr  丛雨-校服-v4_roughness.jpg
  map_Pm  丛雨-校服-v4_metallic.jpg
```

4 张、2K、完整 PBR。注意：不是每件都有——`丛雨-和服1.mtl` 只有 `Kd 0.8` + `illum 1`，**没有一张图**，那是纯色件。

**`.blend`（`rigcheck-dist/**`）**

| 件 | images | 尺寸 | packed | 状态 |
| --- | --- | --- | --- | --- |
| 丛雨 `congyu_sym_animated.blend` | 1 | 2048×2048 | True | 可用 |
| 芳乃 `fangnai_sym_animated.blend` | 1 | **0×0** | **False** | 引用 `tripo_rgb_22749613….jpg`，全仓搜不到 |
| 芦花 `luhua_sym_animated.blend` | 1 | **0×0** | **False** | 同上（`92b15838….jpg`） |

材质只有一个节点：`tripo_mat_27b36663 [TEX_IMAGE tripo_rgb_ca337127….jpg]`——**没有 normal / roughness / metallic 的接入**。

**重导出来的 GLB**（丛雨）：`images 1 / materials 1`，`pbrMetallicRoughness` 只有 `baseColorTexture`，**无 `normalTexture`、无 `metallicRoughnessTexture`**。

## 二、所以回答那句问

- 贴图不需要、也不该从 Blender 重导。`.blend` 里只有 basecolor 一份副本，PBR 的另外三张从来没进去过。
- 更糟的是副本本身也不可靠：3 件里 2 件的那张已失联（0×0、未打包）。
- 但 tripo 原生 GLB 也**不能直接当交付件**：它没有我们改过的骨架、权重、动作（`docs/805` 那套）。它只能当**贴图源**。

结论：贴图源 = tripo 原生 4 张 2K；几何/骨架源 = `.blend`；交付 GLB = 由 `.blend` 导出**且贴图先接回去**。三者不能互相替代。

## 三、落地：重导前先问「图在不在」

新增 `_rigcheck/tex_probe.py` + `run.py texprobe <blend>`：

- 判据（故意松）：`packed_file` 或 `size[0]>0` 算在，否则 `MISSING`。
- 退出码：全在 0 / 有 MISSING 2。
- `relink --write` 每件重导前先跑它，**MISSING 就跳过**——否则会把白模 GLB 写进交付账，比缺 GLB 更坏（账上写着有图）。

实测：

```
run.py texprobe …/congyu_sym_animated.blend   → exit=0  2048x2048 packed=True
run.py texprobe …/fangnai_sym_animated.blend  → exit=2  0x0 packed=False MISSING
```

## 四、下一步

- **`texlink`**：按 tripo 的 `.mtl`（`map_Kd/Kn/Pr/Pm`）把 4 张接回 blend 材质（Principled 的 Base Color / Normal / Roughness / Metallic），再重导。这是让「从 blend 重导」重新变得可信的唯一办法。风险：tripo 材质节点结构不统一，需先在 3 件上做小样。
- 纯色件（私服和服 1 那类）本来就没有图，`texlink` 应识别 `mtl 无 map_*` 并跳过，不算 MISSING。
- 交付口径要写清：`asset.json` 的贴图信息应指向 tripo 原生 4 张（含分辨率），而不是 blend 里那张副本。

## 四、texlink 关闭依据（2026-12-12）

`texlink` 的原计划是「按 `.mtl` 把 4 张接回旧 blend 材质」。核实后无对象：

- 旧件 `congyu_sym_animated.blend` / `fangnai_sym_animated.blend` / `luhua_sym_animated.blend` 在 `rigcheck-dist` 全树已不存在（`find rigcheck-dist -name "*_sym_animated.blend"` 空）。
- 现存的 8 个 blend 是莲 v17–v24 与上游参照；v21+ 已按 docs/763 的方案直接换了 2Kpbr 原件，材质里 4 张图齐全（实测 `莲_2Kpbr` 节点：basecolor/metallic/roughness/normal 全在）。
- 因此「从 blend 重导丢贴图」这个风险在新件上不存在，旧件已退役，`texlink` 没有实现价值。

保留 `tex_probe` 门禁：它防的是「重导前没检查图在不在」，与件的新旧无关。
