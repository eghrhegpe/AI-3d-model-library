# G1 白模·格式（G1 白模·格式）· 格式选型（FBX / OBJ / GLB）

## 这张卡解决什么

白模体检后、归档/交接前，选**用哪种格式保存与交换**。只讲格式生态位，不讲拓扑判据
（拓扑体检见 [g1-white-model-check](g1-white-model-check.md)）。

## FBX 防呆（docs/714）

- FBX 是**权威几何源**：`part_peek.load_mesh` 遇 `.fbx` **显式报错**并给转换命令，不再静默读垃圾。
- 入库前必须经 `_rigcheck/fbx_to_obj.py` 转成焊后 OBJ；`genintake.py` 已自动接线。
- FBX 与原 OBJ 焊后拓扑逐项一致（面数 / tri+quad / 尺寸 / 连通块 / 边界 / 非流形）；
  差异仅原 OBJ 多 6k–8k 未焊重合点。**FBX 自带焊接，更干净**。

## 三条腿各有生态位（docs/114，往返实测）

| 格式 | 定位 | 关键事实 |
|---|---|---|
| **GLB** | **交付 / 交换一律 GLB** | PBR 完整、贴图自动内嵌、动画名干净，唯一往返零丢项的格式；glTF 只认三角面 → 导出必然三角化，这是「四边面件不进交付腿」的结构性原因 |
| **OBJ** | **素模交换腿** | 纯文本；`obj_peek` / `uv_peek` / `objdiff` / `rigfit` 全套工具直接读；贴图外挂不藏旧色 |
| **FBX** | 只在目标引擎点名要时导（UE/Unity 传统管线） | 有蒙皮和动画但 PBR 降级：Blender FBX 导出器只有 diffuse/normal/specular 映射，PBR 四件套进 FBX 只剩两件；旗标必须 `path_mode='COPY'` + `embed_textures=True`（只给 embed 无效，导回空图 `size=[0,0]`）；导入后改动画名 |

- **四边面不是换 FBX 的理由**：FBX 与 OBJ 往返 quad 22,377 → 22,377 全无损，打平；
  tiebreaker 是工具链可读性，OBJ 胜。二进制 FBX 无纯 Python 读取器，每次都得开 Blender。
- 生成端骨架只作预览 / 动画源，**不进交付**；交付骨架仍走本项目 Rigify 线（见 [tripo-rig-animation](tripo-rig-animation.md)）。

## 停止条件

- 原始件按上游格式归档（`智能网格/vN/` 或生成源目录），体检用焊后 OBJ；
- 交付/交换件选 GLB；FBX 只在引擎点名时导且旗标齐；
- 格式选择写进 `说明.md` 一句话，不把「四边面」当换格式理由。

## 详读指针

`docs/714`（FBX 等价与拓扑四版）· `docs/114`（FBX/GLB/OBJ 往返实测）· `docs/002` §九（格式三腿分治）

## 对用户怎么说（口径句）

- 一句话选法：交付和交换用 GLB；素模交换用 OBJ；只有目标引擎点名要 FBX 时才导 FBX。
- FBX 进库前要先转成 OBJ；「它是四边面」不是选 FBX 的理由。
- 生成端自带的骨架只当预览和动画来源，不进最终交付。

措辞按 [voice](voice.md)。
