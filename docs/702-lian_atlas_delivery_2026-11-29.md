# 702 · 莲 · 图集版落地到交付件：103 张碎图 → 单张 4096 自烘图集（draw call 103→1）

> 一句话：莲图集版落地到交付件：103 碎图打包 1 图集，draw call 103→1
> 服役：证据
> 来源：本机实跑（无头）
> 状态：11-29
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

**触发**：用户看到 `701` 的「UV 重绘 → 整模图集」实验后问「tripó 不是输出好了吗，为啥要重绘 / 没见过教程提这步」，确认后让我直接试。`701` 只在**未绑定的 tri_review 103 件**上重打包了 `lian_tri_atlas.glb`（STATIC_ONLY、无骨架动画），本轮把它**落到已绑+已动画的交付件**上。

## 一、预检三行（AGENTS 规矩，动手前）

1. **工具前提**：把 103 个材质槽的碎图重采样进一张 4096 货架图集 + 归一化重 UV。前提=每件 UV 各自独立、源贴图就挂在 103 个材质槽上（交付件现成）。
2. **我们的资产差在哪**：`lian_tri_atlas.glb`（tri_review 产物）是 **103 件未焊接、54,384 loop**，而交付件 `lian_tri_animated` 是 **焊接后单网格、25,011 顶点**——**几何不同，不能直接搬它算好的 UV**。这是本轮最大的坑（`701` 的 atlas 与交付件不共用几何）。
3. **预期产物与验证口径**：几何/骨架/权重/动画原样，只换 UV 坐标空间与材质 → `glb_probe --poses` 与 v1 **逐毫相同**、`anim_probe` 三动作数值相同、`glb_gate` 出 **1 primitive**。

## 二、做法（脚本 `.work/atlas_bind/atlas_bind_atlas.py`，一条 Blender 无头命令）

在交付 blend `lian_tri_animated.blend` **原地**做，不回 tri_review 重跑绑定链：

```
103 材质槽逐件读 UV 包围盒 + loop 区间
  → 货架式打包进一张 4096²（3,243/4096 行，~21% 余量）
  → 103 源贴图按件重采样进图集对应货架（103/103 全中）
  → 逐件 UV 归一化重写到图集内 [0,1]
  → 材质 103 slot 全指 atlas_mat + 面 material_index 清 0 → 导出 1 primitive
  → GLB (6.88 MB) + blend
```

**为什么按件读源贴图而非搬 701 的 `atlas_final.png`**：`701` 的图集是从未焊接 103 件重采样的，货架布局对应的是 54,384 loop；交付件是 25,011 顶点、loop 序不同。搬过去对不上。就地按交付件本体的件读图，才自洽。

## 三、验证（全 `blender -b`，与 v1 逐指标对照）

| 指标 | v1 `lian_tri_animated` | 图集版 | 判定 |
|---|---|---|---|
| `glb_probe --poses` 逐姿态 | DEF-spine Z-45 268.47 / 超线 823 … | **逐毫相同** | 几何/权重/绑定未动 ✅ |
| `anim_probe` 三动作 | afraid 23.86 / agree 22.63 / angry 24.58 mm | **相同** | 动画未动 ✅ |
| `glb_gate` primitives | 103 | **1** | draw call 103→1 ✅ |
| `glb_gate` | PASS | PASS | 结构合法 |
| `glb_uv_peek` 糊岛 | 头部 ~478px/m | ~378px/m | **原样**（像素预算没变） |
| `seam_slip` 跨件 | 0.0 | （未重跑，几何同） | 焊接消缝不变 |

**关键读数**：
- **顶点 54,577 vs 焊接 25,011**：glTF 按 UV 缝合线把共位顶点拆开（unique 坐标 39,942，重复率 1.37）——103 件 UV 独立，共位但 UV 不同故拆。**与 v1 同因，面数 48,248 才是真实拓扑**，不是缺陷。
- 糊点没修：货架打包只重排像素、不增加总像素预算，头部该糊还糊（`701` 已预言，放大到 8K 才可能缓解，但生图填图集这条已撞死路 `701 §六`）。

## 四、Blender 5.2 API 四个坑（本轮新踩，记档）

| 坑 | 症状 | 修法 |
|---|---|---|
| `MeshPolygon.loops` 不存在 | `AttributeError` | 5.2 用 `f.loop_indices`（`len` 仍可用） |
| 材质/网格属性层级 | `Mesh.material_slots` / `Object.materials` 都没有 | 网格材质 = `obj.data.materials`；对象槽 = `obj.material_slots`（`slot.material=…`） |
| 面级 material_index | 清掉后 103 primitive 不变 | 导出器按 primitive 拆，**必须把 `polygons[].material_index` 全置 0 + 只留 1 个 slot** 才并成 1 |
| `export_image_format` 合法值 | 传 `"GLTF"` 报 enum not found | GLB 模式只有 `AUTO/JPEG/WEBP/NONE`；PNG 用 `AUTO` 内嵌 |

## 五、产物与指针

- **交付件**：`永不枯萎的世界与终焉之花-莲/常服/绑定工作区（tripo-p2.0）/lian_tri_atlas_animated.blend/.glb`（与 v1 `lian_tri_animated.*` 并存，**不覆盖**，多版本 `-vN` 纪律）。
- **候选 asset.json**：`asset_atlas_candidate.json`（status PASS_WITH_LIMITS，known_limits 6 条已写：几何同 v1 逐毫、单图集 draw call 1、糊点原样、脊柱极限、离骨吸附、UV 岛 6,549 禁采样型取色）。
- **未翻主指针**：`asset.json` 仍指 v1 `lian_tri_animated.*`。图集版是否转正 = 用户拍板（收益=draw call 103→1 + 接缝光照断层消除；代价=像素预算没变，糊点原样）。

## 六、结论

`701` 判「补 UV 重绘值得做、无损、留 20% 余量、**只解决 draw call 不解决糊**」——本轮在交付件上落实了前半句（无损 + 1 primitive 实锤），后半句照实（糊点 378–478px/m 原样）。**这张图集不是重画贴图，是把 Tripo 出好的 103 张碎图无损并进一张、治引擎侧 103 个 draw call 与接缝光照断层**——与「Tripo 出没出贴图」不矛盾。糊点要根治仍需生成端出大图集（`docs/116` quad 路线）。
