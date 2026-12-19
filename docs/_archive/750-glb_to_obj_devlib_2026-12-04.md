> 标题：GLB→OBJ 按需转档——不建库，给什么转什么用什么
> 一句话：GLB 当场转成 OBJ 供素模判读链消费，撤掉零消费者的 objlib 库存；同内容 no-op 保住下游 mtime 缓存
> 服役：证据
> 来源：本机实跑（Blender 5.2 + glb_uv_peek 读数逐项核对 + mtime 复验）
> 状态：2026-12-04

# 口径

开发阶段素材统一走 OBJ：用户给什么格式，当场转成 OBJ 用什么。不建 OBJ 库——
`reports/objlib/`（已出库，按 docs/219 料不进库） 那 5 件转档结果已撤（2026-12-04），理由三条：

| 理由 | 证据 |
|---|---|
| 库无消费者 | 全仓搜 `objlib` 只命中本文旧稿，没有任何代码读它 |
| 转换成本可忽略 | 单件 31,920 顶点，Blender 冷启动 + 导入 + 导出共 2 秒 |
| 库会与权威源分叉 | `tools/asset/genintake.py:275` 早有「避免权威 FBX + 手改 OBJ 两套事实」；GLB 更新后库里的 OBJ 不会自动跟上 |

`_rigcheck/glb/glb_to_obj.py` 与 `tools/part/fbx_to_obj.py` 同级，是**按需转档工具**，不是建库脚本。
`genintake` 对 GLB 有意不转（GLB 属交付腿，`analyze_one` 走 gate / `glb_uv_peek`），本轮不改入库链。

# 用法

```
blender -b --factory-startup -P _rigcheck\glb/glb_to_obj.py -- <in.glb> [out.obj]
```

- 不给 `out.obj` → 输出到 `<in.glb>` 同目录同 stem 的 `.obj`。
- 重复调用同内容 no-op：先写 `.tmp<pid>` 再比对，内容一致就删临时文件、不碰目标 mtime
  （`viewer/viewer_serve.py` 的 `obj_three` 按 mtime 缓存，避免误触发重生成）；内容不同则原子替换。
- 失败不留半个 OBJ。

轴口径 `forward_axis=NEGATIVE_Z` / `up_axis=Y`，与 `tools/part/fbx_to_obj.py` 一致、与 Tripo 原始 OBJ 同系；
导出保留 UV + 法线、不写 mtl，`apply_modifiers=True` 把骨架静态姿势烘进几何。
OBJ 不存骨架 / 动画 / 内嵌贴图——动作与贴图仍以原 GLB 为准，不拿 OBJ 冒充交付件。

# 5 件转档校验（留档，OBJ 已撤，可按需重转）

| GLB | v | vt | f | GLB 读数 vt/tri | 结果 |
|---|---:|---:|---:|---|---|
| congyu_sym_animated | 31,878 | 31,524 | 49,777 | 31,878 / 49,777 | OK |
| matsuri_tripo_animated | 30,889 | 30,740 | 49,890 | 30,889 / 49,890 | OK |
| fangnai_sym_animated | 50,040 | 49,969 | 48,512 | 50,040 / 48,512 | OK |
| koharu_sym_animated | 179,874 | 43,137 | 59,968 | 179,874 / 59,968 | OK |
| luhua_sym_animated | 35,114 | 35,062 | 52,158 | 35,114 / 52,158 | OK |

- `obj_peek` 逐件可读，`tools/part/obj_three.py` 逐件产出 `uvs` 与 `uv_density` 逐顶点数组（长度 = v），
  schema 与 defect 读数一致、前端零改动。
- 这 5 件来自 35 条三问读数里「有同源 GLB 缺 OBJ」的 6 条（5 唯一 GLB，matsuri 占两条读数）；
  另有 6 条已有同 stem OBJ，23 条是历史输入名（盘上无源，得回生成端或 `.blend` 重导）。

# 边界

- 判读页 3D 仍读同源 GLB：texel density 来自内嵌贴图，OBJ 算不出这个数。OBJ 只走素模判读链。
- 单参数输出的 OBJ 紧挨源 GLB，源在 `rigcheck-dist/` 时会把派生件写进成品区。
  正式用法显式给 `out.obj`，落 `reports/part/<资产>/` 或临时目录。
- 本轮撤库、改按需工具、未改 viewer、未改 `genintake`。
