# 121 · 战舰少女-独角兽 Tripo 重做线：动作包里挖出整套底模（2026-11-29）

> 一句话：战舰少女-独角兽 Tripo 重做线（素材盘点只看文件名是盲区的反例）
> 服役：证据
> 来源：本机实跑
> 状态：11-29

**触发**：用户问「都知道有 FBX 智能拓扑模型，为啥不在 FBX 基础上开发战舰少女独角兽」——
答案：一直没拆开看过。`战舰少女-独角兽-动作.zip` 名字写「动作」，里面的 FBX 却是
**45,824 tri 底模 + 自带 UV + 4K 贴图 + 41 骨 angry_01 动作**的全套（`.fbm/` 里还有贴图 jpg）。
素材盘点只看文件名是预检三行没覆盖的盲区。**当日全链跑通，PASS_WITH_LIMITS。**

## 链路（`.work/route_c/`，与 `118` 碧蓝路线C同构，少一步烘焙）

```
FBX 底模(45.8k, UV+4K贴图齐) → 清姿态出 rest OBJ → ARP smart 三连 → 删face → rigify 73 deform
  → heat 全灭 → 二分: 单岛逐块 heat 331/331 全 OK → 逐岛 heat + join 合并 → 27,957/27,957 全覆盖
  → 重定向 angry_01 (41骨→DEF 22对全中, worst 35.0mm) → FBX 自带 4K 贴图直接回接(零烘焙)
  → 清源action → GLB → deliver 固化
```

## 读数（对照 `118` 碧蓝 / `117` 莲）

| 关卡 | 战舰少女 v1 (本轮) | 碧蓝路线C | 家族 |
|---|---|---|---|
| torso_twist 复合 | 189 mm | 128 mm | 茉子 134 / 丛雨 268 |
| 重定向 angry_01 | 35.0 mm | 25.4 mm | Seed-san 85 |
| spine 单骨 | 79–107 mm | 48–64 | — |
| 贴图 | **0 烘焙**（FBX 自带 4K 直接用） | 高模烘 2×4K | — |
| 旧线 | 1.43M tri / 24 骨 → 降存档 unicorn_girl_* | — | — |

## 教训（本轮新增）

1. **「动作包」里藏着整套底模**：Tripo convert FBX 永远带 mesh+UV+贴图+骨架，
   盘点时只看文件名（`*动作.zip`）就把 45.8k 可绑底模当成了纯动画。**zip 必须解包看内容再定用途**。
2. **Blender heat 会被碎件集合搞出全局奇异**：332 个连通块合成一(mesh)时 heat 全灭
   （0/27,957），**逐岛单独 heat 331/331 全过**。修法 = `separate(LOOSE)` → 逐岛 `ARMATURE_AUTO`
   → `join` 合并顶点组（同名自动合并）→ ≤4 影响。`118` 的非流形处方在这件上不够
   （9,630 NM 边全是边界边不是重复面）——**岛级二分是 heat 排障的最终手段**，5 分钟定位。
3. **`separate(LOOSE)` 拆分保留的原对象 = 最大岛**，写循环时 `o is not mesh` 排除它 = 漏掉最大块。
   本轮第一版 GLB 因此丢了 6,710 面（下身/裙摆全没），shots 渲染直接暴露——**观感验收又一次抓住了探针漏掉的缺件**（探针只报 covered/verts，对象级缺失不报）。
4. **rigify generate 会生成 ~140 个 WGT-* 权重手感网格**，拆岛脚本若按「MESH 对象」全量收
   会把它们当岛一起 join；generate 前拆岛、generate 后只碰 Body 是顺序纪律。

## 状态

- `绑定成品/unicorn_tripo_animated.blend/.glb` + `unicorn_tripo_basecolor.jpg`（PASS_WITH_LIMITS，asset.json 2026-11-29）（dangling-ok：绑定成品已清理）
- 旧 24 骨线 `unicorn_girl_*` 保留在绑定成品/ 降为存档；1.43M 高模只留作参考。
- 动作仍只有 angry_01 一条（其余动作包未产出）。

## 复现

```powershell
# 战舰少女-独角兽\.work\route_c\: rest_pose → smart 三连 → stageB_su3(逐岛heat) → finale_su → purge
# 读数: _rigcheck/reports/unicorn_tripo_{deform,anim,gate}.json + shots_unicorn_tripo_animated/
```
