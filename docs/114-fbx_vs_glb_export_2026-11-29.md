# 114 · 导出格式对照：FBX vs GLB 同资产往返实测（2026-11-29）

> 一句话：导出格式选型实测：交付/交换一律 GLB，FBX 只在点名要时导（COPY+embed 旗标）
> 服役：现役
> 来源：本机实跑（无头往返）
> 状态：11-29

**触发**：Tripo 抢救批产出一批 FBX（`tripo_convert_*.fbx`，7400 二进制），用户问以后导出该选什么格式。

## 实验

样本：`千恋万花-马庭芦花/绑定成品/luhua_animated.glb`（189 骨 / 28,173 顶点 / idle+walk，无贴图）（dangling-ok：绑定成品已清理）
+ `千恋万花-鞍马小春/绑定成品/koharu_textured_pbr.glb`（73 骨 / 179,732 顶点 / 3 张 4096² PBR）。（dangling-ok：绑定成品已清理）
流程：GLB 导入 Blender → 分别导出 FBX / GLB → 再导回 → 逐项对比读数。脚本一次性探针（Blender 5.2.3 无头）。

## 读数

| 维度 | GLB 往返 | FBX 往返 |
|---|---|---|
| 骨骼数 | ✓ 189 / 73 原样 | ✓ 原样 |
| 权重 | ✓（顶点 +58 是导入端按材质切分造成的重数，非丢失） | ✓ 逐顶点原样 |
| 动画 idle/walk | ✓ 轨道原样、**名字干净** | ✓ 轨道原样，但名字带骨架前缀 `RIG-Luhua_Rig_V1\|...\|idle`——引擎里要手工改名 |
| **几何（顶点世界坐标）** | ✓ | ✓ 逐顶点一致（骨架对象包围盒读数会变大，是 rest/pose 读法假象，量几何要按顶点世界坐标） |
| **贴图** | ✓ 自动内嵌，3/3 张 | **默认旗标全丢**（见下）；`path_mode='COPY' + embed_textures=True` 才嵌入，且只有 diffuse+normal **2/3** |
| **PBR 次贴图** | ✓ roughness/metallic 都在 | ✗ FBX 7400 无 PBR 槽，roughness/metallic 结构性丢失 |
| 文件体积（小春 PBR 件） | 12.1 MB（贴图内嵌） | 6.7 MB（嵌入后，JPG 不重编码所以更小） |
| morph/形态键 | ✓ morph targets | ✓ blendshape（本批资产 0 morph，未实测） |
| 修改器栈 | 均不导出（corrective 类引擎侧一律没有，`001` 已知） | 同 |

## FBX 两个实锤坑

1. **`embed_textures=True` 单独给是无效的**：必须同时 `path_mode='COPY'`，否则贴图既不嵌入也不引用，导回来 `size=[0,0]` 空图。测试 `path_mode='ABSOLUTE'` 的 out.fbx 实测丢全部 3 张。
2. **PBR 四件套进 FBX 只剩两件**：Blender FBX 导出器只有 diffuse/normal/specular 映射。小春 4 张 PBR 实测只活 basecolor + normal。**要 PBR 就没有理由选 FBX。**

## Tripo 转换件的格式习惯（本批观察）

- 二进制 FBX 7400，贴图外挂 `.fbm/` 目录 JPG（不内嵌），单位 cm；
- 统一 41 骨 UE twist 命名 + 单条库存动画（afraid/angry_01）——绑定质量判词见 `113`，动画轨道是可重定向资产，绑定不是。

## 补充实测：四边面存活（2026-11-29 二轮，用户引用小克教程问 FBX 是否保四边面）

样本：莲四边面件 `莲-水手服2 (1).obj`（32,449 顶点 / 22,377 quad / 4,880 tri），Blender 内 FBX / OBJ 各导出导回一次：

| | SRC | FBX 往返 | OBJ 往返 |
|---|---|---|---|
| quads | 22,377 | **22,377（无损）** | **22,377（无损）** |
| tris / verts | 4,880 / 32,449 | 同 | 同 |

- 教程说法属实：**FBX 保四边面**（FBX 支持多边形），OBJ 也保。
- **但四边面存活不构成换 FBX 的理由**：quad 交换两格式打平，tiebreaker 是其余因素——OBJ 纯文本（obj_peek/uv_peek/objdiff/rigfit 全套工具直接读）、贴图外挂不藏旧色、二进制 FBX 无纯 Python 读取器（每次都得开 Blender）、cm 单位与贴图路径坑（上节）。
- **GLB 确认出队**：glTF 规范只认三角面，GLB 导出必然三角化——这就是「四边面件不进交付腿」的结构性原因，选型口径不变。

## 结论（选型口径）

- **交付/交换一律 GLB 不变**（AGENTS 既定）：PBR 完整、贴图自动内嵌、动画名干净、体积可接受，是唯一往返零丢项的格式。
- **FBX 只在目标引擎点名要 FBX（UE/Unity 传统管线）时导**，且导出旗标必须 `path_mode='COPY'` + `embed_textures=True`，导入后改动画名。本项目带 PBR 的资产（小春）没有理由走 FBX。
- **OBJ 已定素模交换腿**（`002` §九）；FBX 的生态位 = 老引擎互操作，与 OBJ 不冲突：OBJ 无蒙皮无动画，FBX 有但 PBR 降级。四边面交换两格式打平，OBJ 靠工具链可读性胜出。

## 复现

```powershell
# 探针脚本（一次性，未入库）与产物在 $TEMP/fbxdemo/；
# 核心旗标对照：
bpy.ops.export_scene.fbx(filepath=..., path_mode='COPY', embed_textures=True, use_mesh_modifiers=False)
bpy.ops.export_scene.gltf(filepath=..., export_format='GLB')
```
