> 标题：开发阶段 OBJ 素材库起步——5 件同源 GLB→OBJ 转档
> 一句话：把 5 件同源绑定 GLB 转成 OBJ 补进开发素材库，先验证可用性、不动 viewer 判读链
> 服役：现役
> 来源：本机实跑（Blender 5.2 + glb_uv_peek 读数逐项核对）
> 状态：2026-12-04

# 背景与目标

`docs/749` 全模型扫描发现判读页 3D 的三问读数有 35 条，其中 6 条有同源 GLB 却缺同 stem OBJ
（全是 `*_sym_animated` 绑定工作区件）。用户拍板「开发阶段先统一素材库为 OBJ，先直接转，后续再考虑建库/改 viewer」，
本轮即先把这 6 条（5 个唯一 GLB，matsuri 占两条读数）转成 OBJ，验证可用性，不动 viewer。

# 盘点结果（35 条三问按几何源分桶）

| 分桶 | 条数 | 处置 |
|---|---:|---|
| 有同源 GLB、缺 OBJ | 6 | 本轮转档（5 唯一 GLB） |
| 已有同 stem OBJ | 6 | 无需转（芳乃四档 + 智能UV、莲拆件） |
| 无源（历史输入名，盘上 GLB/OBJ 都已不在） | 23 | 本轮不转，留台账 |

后两类里「已有 OBJ」的 6 条与 GLB 同目录同 stem（Tripo 同一次导出的两种格式），天然同源；
「无源」的 23 条是 `*_textured` / `eye_px_*` / `莲-水手服三角面*` 等历史诊断读数，
真正要恢复得回生成端或 `.blend` 重导，不属于「直接转」范围。

# 工具：_rigcheck/glb_to_obj.py

```
blender -b --factory-startup -P _rigcheck\glb_to_obj.py -- <in.glb> <out.obj>
```

复用 `fbx_to_obj.py` 的轴口径（forward=NEGATIVE_Z / up=Y，与 Tripo 原始 OBJ 同系），
导出保留 UV 与法线、不写 mtl（贴图分色另走 uvmap）、`apply_modifiers=True` 把骨架静态姿势烘进几何。
OBJ 格式不存骨架/动画——动作仍以原 GLB 为准，转出的 OBJ 只服务开发阶段几何判读。

# 转档与校验（5 件逐项对齐）

| OBJ | v | vt | f | GLB 读数 vt/tri | 结果 |
|---|---:|---:|---:|---|---|
| congyu_sym_animated | 31,878 | 31,524 | 49,777 | 31,878 / 49,777 | OK |
| matsuri_tripo_animated | 30,889 | 30,740 | 49,890 | 30,889 / 49,890 | OK |
| fangnai_sym_animated | 50,040 | 49,969 | 48,512 | 50,040 / 48,512 | OK |
| koharu_sym_animated | 179,874 | 43,137 | 59,968 | 179,874 / 59,968 | OK |
| luhua_sym_animated | 35,114 | 35,062 | 52,158 | 35,114 / 52,158 | OK |

- 落点：`_rigcheck/reports/objlib/<资产>/<stem>.obj`（生成物，不进 git）。
- `obj_peek` 逐件可读，尺寸/连通块/边界边/绕向读数与对应 GLB 的 uv_peek 一致。
- `obj_three.py` 逐件可消费：5 件均产出 `uvs` 与 `uv_density` 逐顶点数组（长度 = v），
  可直接喂变体页 three 几何与 UV 密度热力图，schema 与 defect 读数一致、前端零改动。

# 边界与后续

- 这 5 件的 GLB 都带 1 套 TEXCOORD_0 + 骨架 + 5 段动画；OBJ 只保留静态几何 + UV，动作不进 OBJ。
- OBJ 库在 `reports/objlib/`，与主仓生成物同待遇：重跑工具可复现，但不在 backup_manifest/git 内。
- 本轮**未改 viewer**：判读页 3D 仍读 GLB；OBJ 供变体页/obj_three/obj_peek 等开发视图消费。
- 后续「统一素材库」的完整落地（建正式 OBJ 库、判读页优先读 OBJ、23 条无源件补料）另案。
