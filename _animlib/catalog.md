# `_animlib` · Tripo 库存动画库（3 条，资产无关）

**为什么有这个目录**：Tripo 的绑定坏了（`docs/130`：四肢主骨 0 权重、78% 超线），但它的
**动画曲线是好的**——纯 41 骨旋转，与权重无关。库存只有 3 条，来源散在 6 个动作包与莲的 GLB 里，
**会员已过期、重下不下来**。这是全项目唯一无法再生的生成端资产，所以抽出来固化。

## 里面有什么

```
_animlib/
  clips/        抽取后的 clip JSON（应用时只需这一个文件，不带源骨架）
    afraid.json      63 帧  1..63  @24fps   源：千恋万花-朝武芳乃.fbx
    angry_01.json    85 帧  1..85  @24fps   源：千恋万花-丛雨.fbx
    agree.json       97 帧  1..97  @24fps   源：莲-带动作.glb（唯一来源）
  src/          原始生成端文件（6 个动作包 FBX + 莲的 GLB，二进制不进 git）
```

clip JSON 结构：`{clip, source_file, fps, frame_start, frame_end, frames, bones_moved, bones}`
其中 `bones[bone] = [[w,x,y,z] × frames]`，是**相对 rest 的局部旋转增量** `d = L(f) @ R⁻¹`
（与 `docs/115` 重定向公式同源）。d 与骨架无关，所以换资产不用带源骨架。

## 怎么用

```powershell
# 装一条到某个资产的绑定件上（自动映射，会打印映射表）
& 'C:\Program Files\Blender Foundation\Blender 5.2\blender.exe' -b `
    "千恋万花-朝武芳乃/绑定成品/fangnai_sym_animated.blend" `
    --python _rigcheck\animlib_apply.py -- `
    --clip _animlib\clips\afraid.json --out 输出.blend --name animlib

# 从源文件重新抽（源丢失时不用，clips 已固化）
& 'C:\Program Files\Blender Foundation\Blender 5.2\blender.exe' -b --factory-startup `
    --python _rigcheck\animlib_extract.py -- "_animlib\src\千恋万花-朝武芳乃.fbx" --out _animlib\clips
```

映射是**自动解析**的，不再需要手工 map.json（`115` 那版按某一套 DEF 编号写死，换资产就失效）：

- 脊柱族按 rest 高度比例对位（源 7 骨 → 目标 7 骨 1:1；链长不等时按 `i·(n_t−1)/(n_s−1)`）
- 四肢族按「族 + 左右侧」唯一命中，走别名表（`L_Calf` → `DEF-shin.L`）
- 多源撞同一目标：旋转相乘复合并打印 `COLLIDE`

## 验收读数（2026-11-29，anim_probe step=4）

| 资产 | 片段 | 库版最坏 | 旧流程同名动作 | 判读 |
|---|---|---|---|---|
| 芳乃 `fangnai_sym_animated` | afraid | **19.44 mm** | 19.27 mm | 复现旧结果（差 1%） |
| 芳乃 | agree（新片段，从未用过） | 19.70 mm | — | 落在家族区间，无爆点 |
| 丛雨 `congyu_sym_animated` | angry_01 | 98.54 mm | 91.90 mm | 差 7%，与已知裙摆/侧偏极限一致（`docs/103`） |

对照基线：Seed-san 85 mm；该两件的 `idle` 分别在 1.41 / 1.59 mm。

## 两条不许踩

1. **不要混用来源**：同一条片段从 FBX 与 GLB 抽出来，局部四元数最大差 **0.219**
   （`afraid` R_Forearm 第 49 帧）——因为 FBX 与 glTF 导入器的骨轴约定不同，世界动作相同、
   局部表达不同。**每条 clip 内部必须单一来源**，否则同一动作在不同资产上会歪。
   当前定规：`afraid`/`angry_01` 走 FBX（41 骨，与 `115` 同路），`agree` 只能走莲 GLB。
2. **装完必须跑 `anim_probe`**：`115` 坑 2 说过——非 NLA 动作不会静音其它 track，
   试混合文件时 idle/walk 会持续驱动，读数被顶成假数。

## 还没做的

- 只抽了 Tripo 库存的 3 条。`idle` / `walk` 一直是手写（`docs/102` 口径），不在库内。
- 6 个 FBX 与莲的 GLB 目前只在本机 `_animlib/src/`，**未进 `backup_manifest`**（脚本按 `.blend/.glb`
  扫，`.fbx` 不在名单里）——要纳入需改 `backup_manifest.py` 的扩展名白名单。
- 库内只有旋转，没有位移（root motion）。Tripo 这几条本身就是原地动作。
