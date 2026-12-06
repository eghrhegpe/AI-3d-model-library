# S2 · 生成 3D / Tripo / 变体登记 / 多服饰目录

## 入口

两条路，按用户意志选：

| 路 | 做法 | 详读 |
|---|---|---|
| WorkBuddy 3D 接口 | `--face-count 60000`（默认 50 万是灾难源）；obj 格式 + 四边面；输入互斥、ViewType 白名单 | `docs/004` |
| 指导用户去 Tripo P2 网页版 | 用户自己跑，下载 zip/fbx 交回；本仓只做归档与体检 | 本文件下节 |

## Tripo P2 四变体入库（docs/705 + 713 + 714）

一条命令登记：

```
python _rigcheck\run.py genintake <资产目录> --zip <包/文件/通配> --dst <服装>/生成源（tripo3d-p2）/智能网格
```

- `--zip` 认 `.zip/.obj/.glb/.fbx`，单文件/目录/通配均可；包名会骗人，按扩展名改名（docs/121）。
- **FBX 原样归档为权威几何源**；genintake 当场调 `fbx_to_obj.py` 产焊后 OBJ 进体检链
  （12-07 起转换保留生成端原生 UV，`uv_peek` 能直接读到 vt；之前丢 UV 的存量件需重转），
  同 stem 的生成端原始 OBJ 不入库（docs/714 防呆规范）。
- 转换命令（手动补救时）：
  ```
  "C:/Program Files/Blender Foundation/Blender 5.2/blender.exe" -b --factory-startup -P _rigcheck/fbx_to_obj.py -- "<in.fbx>" "<out.obj>"
  ```
- 同内容跳过、异内容无 `--force` 拒绝；Blender 缺失/转换失败显式报错，不留半个 OBJ。

## 目录形状（docs/148 + 713 B 方案）

```
<服装>/生成源（tripo3d-p2）/智能网格/
├── v1/  X-服装-v1.{fbx,obj,mtl}    ← FBX 权威 + OBJ 派生
├── v2/  ...
├── v3/  ...
└── v4/  ...
```

- 目录名**不加服装后缀**；服装归属由路径层级 + `status.json.generations[].outfit` 表达。
- 服装层内生成源与顶层校服源**同名共存**（docs/713 B 方案，`visibleGens()` 按当前服装过滤）。
- 四变体归属：同 prompt 异 seed = 设计级；同底模异 remesh = 拓扑级（docs/119 §五，判据不同，分开记）。

## 多服饰提醒

第二套服装进门会撞五个单服装假设（参考图/叠加、变体读数、状态闸门、交付、绑定）——
断点矩阵见 docs/715；参考图串台修法见 docs/716。**第二套放候选目录**，顶层生成源只留一套。

## 停止条件

- 四版全部归档 + genintake 体检读数落 `.work/variants/` 和 `reports/part/` → 进 S3。
- 选版结论写 `asset.json.files.gen_*`（基准版，不说最优，docs/717）。
- 生成件有拓扑/轮廓缺陷 → 告知用户局部重绘，不带病进 S4。

## 详读指针

`docs/004` 生成侧约束 · `docs/119` §五变体判据 · `docs/121` 防骗名 · `docs/705` genintake ·
`docs/713` 服装层内生成源 · `docs/714` FBX 防呆 · `docs/148` 命名法规。
