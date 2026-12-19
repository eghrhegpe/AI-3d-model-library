# 1012 · 战舰少女-独角兽 重出绑定：p2 线复跑清单（2026-12-05）

> 摘要：交付件字节已在 12-03 清仓时真丢，必须重出；p2 线素材齐全、45.8k 底模与 `121` 读数逐项对上，重跑即可，高精度线（1.43M tri）弃用。
> 服役：证据
> 来源：Linux 云主机实跑（Blender 5.3 bpy 模块，无头）+ `docs/121` 基线
> 状态：12-05 建；metarig 摆位需 ARP AI，当前环境缺，见 §二

## 一、为什么是「重出」而不是「修指针」

- `asset.json`：`files.deliverable_lost = 2026-12-04`，`files.blend/glb` 指向 `常服/绑定工作区（tripo-p2.0）/unicorn_tripo_animated.*`，两个文件都不在盘。
- 全盘复核无存件（`known_limits` 已记）；`docs/740` 结论同：无 blend 可入库的仍报 `DELIVERABLE_MISSING`。
- 所以 `doctor` 那 4 条红是事实，不是路径写错；要消只能重跑并重新冻 sha。

## 二、本机已验证到哪一步

在 Linux 云主机上用 `pip install bpy==5.3.0`（Python 3.13 venv）跑无头 Blender：

| 步骤 | 结果 |
|---|---|
| 认源 | `生成源（tripo3d-p2）/智能网格/独角兽-带动作贴图.fbx`：**27,957 verts / 45,824 tris / 41 骨 / 动作 angry_01**，与 `docs/121` 的 45.8k 底模逐项一致 |
| `tools/part/fbx_to_obj.py` | `rest.obj` 同面数（45,824 polys / 27,957 verts），1.69 MB |
| `tools/viewer/smart_render.py` | front/side/top 三张 256² + `bbox.json`：高 **0.9995 m**、`larger_dim=0.9995`、yaw 180 时正面朝相机（三视图人工核对通过） |
| **卡点** | `smart_joints.py` 要调 AutoRigPro 的 AI 推理 exe（Windows `%USERPROFILE%\Documents\AutoRigPro\AI`），仓里没有、本机也没有 → **metarig 关节摆位必须回装 ARP 的机器做** |

结论：p2 线的前段（认源、清姿态、三视图、bbox）已在云主机跑通；后段依赖 ARP，需在你 Windows 机器上继续。
~~不要在这台 4GB 内存的云主机上硬跑 heat（会 OOM）~~
**2026-12-06 实测推翻**：这台机器上 bone heat 并不吃内存——丛雨整模 25,901 v / 49,777 f / 507 骨
`ARMATURE_AUTO` 跑完 **3.1 s、峰值 379 MB**（见 §「内存实测」）。真正占内存的是贴图解码与 glb 导出。

## 三、重跑命令（Windows，Blender 5.2/5.3）

工作目录建议 `战舰少女-独角兽\.work\rebind_p2\`，全程用仓库 `_rigcheck` 的通用脚本。

```powershell
# 0) 认源（先看面数，别又拿 1.43M 高模）
python _rigcheck\diagnostics/probes/obj_peek.py "<...>\生成源（tripo3d-p2）\智能网格\独角兽-带动作贴图.fbx"  # 或先 fbx_to_obj 再 peek

# 1) FBX → rest OBJ（45.8k）
blender -b --factory-startup -P _rigcheck\tools/part/fbx_to_obj.py -- ^
  "生成源（tripo3d-p2）\智能网格\独角兽-带动作贴图.fbx" ".work\rebind_p2\rest.obj"

# 2) ARP smart 三连（stageA）
blender -b --factory-startup -P _rigcheck\tools/viewer/smart_render.py -- ^
  --in .work\rebind_p2\rest.obj --outdir .work\rebind_p2\views --yaw 180
python _rigcheck\smart_joints.py --views .work\rebind_p2\views --out .work\rebind_p2\joints.json
blender -b --factory-startup -P _rigcheck\smart_metarig.py -- ^
  --in .work\rebind_p2\rest.obj --joints .work\rebind_p2\joints.json ^
  --out .work\rebind_p2\stageA.blend --drop-face

# 3) stageB：删 face/非流形、拆壳逐壳 heat、≤4 影响、deform-only GLB
blender -b --factory-startup -P _rigcheck\tripo/tripo_stageb.py -- ^
  --blend .work\rebind_p2\stageA.blend --glb .work\rebind_p2\stageB.glb ^
  --save .work\rebind_p2\stageB.blend --rig-name Unicorn_Rig

# 4) finale：angry_01 重定向 + 4K 贴图回接 + 清源 action + GLB
blender -b --factory-startup -P _rigcheck\tripo/tripo_finale.py -- ^
  --fbx "生成源（tripo3d-p2）\智能网格\独角兽-带动作贴图.fbx" ^
  --blend .work\rebind_p2\stageB.blend --out-blend .work\rebind_p2\unicorn_tripo_animated.blend ^
  --out-glb .work\rebind_p2\unicorn_tripo_animated.glb ^
  --tex "生成源（tripo3d-p2）\贴图生成（4Kpbr）\战舰少女-独角兽-v1_战舰少女-独角兽_basecolor.jpg" ^
  --rig-name Unicorn_Rig
```

第 5 步交付与探针按 `docs/121 §复现` + `run.py brief/deliver` 走：`glb_gate` → `deform_probe`（438 姿态）→ `anim_probe` → `deliver --poses` → 回写 `asset.json`。

## 四、判据（对照 `docs/121` 基线，±10% 内算复现）

| 指标 | 121 基线 |
|---|---|
| heat 覆盖 | 27,957 / 27,957（逐壳 331/331） |
| torso_twist 复合 | 189 mm |
| 重定向 angry_01 | 35.0 mm（22 对全中） |
| spine 单骨 | 79–107 mm |
| 贴图 | 0 烘焙（FBX 自带 4K 直接回接） |

## 五、四个坑（121 已踩，别重踩）

1. 332 个碎壳合体 heat 会全灭 → `separate(LOOSE)` 逐壳 heat 后 join；
2. 拆出来的原对象 = 最大壳，循环里别漏；
3. 拆壳必须在 rigify `generate` 之前（generate 会生成 ~140 个 WGT 网格）；
4. GLB 一换，`glb_gate` / `anim_probe` 全要重跑，否则静默指向旧读数。

## 六、重出后的台账回写

- 删 `files.deliverable_lost`；
- `files.blend/glb` 指到新文件，`blend_mb/glb_mb` 重算，`sha_src` 从 `freeze` 改 `deliver`，`sha_stamped` 刷新；
- `known_limits` 第二条（字节丢失）删掉，保留第一条（Tripo 线工艺约束）；
- 跑 `doctor` 确认 4 条红清零，`brief` 判定回到 `PASS_WITH_LIMITS`。

## 七、云主机环境备注（bpy 模块模式）

- 跑法：`python -c "exec(open('_rigcheck/<脚本>.py').read())" -- <args>`；直接 `python xxx.py` 会触发 Blender 的 glog 双初始化崩溃（`InitGoogleLogging() twice`）。
- 别把 `addon_enable('io_scene_fbx')` 和 `wm.read_factory_settings` 混用（同样会炸）；`tools/part/fbx_to_obj.py` 自带 factory-reset + 直接 import 是安全组合。
- 无 GPU 时渲染走 CPU，日志里 `Unable to initialize a Vulkan 1.1 instance` 可忽略，三视图正常出图。
- 该机内存 4GB / 2 核。**2026-12-06 实测**（`/proc/self/status` 的 VmHWM，`ulimit -v 2.8G` 兜住）：

  | 操作 | 规模 | 耗时 | 峰值 |
  |---|---|---|---|
  | 打开 blend（基线） | — | — | 300 MB |
  | bone heat 整模 | 25,901 v / 49,777 f / 507 骨 | 3.1 s | 379 MB |
  | bone heat 另一资产 Body | 25,011 v / 48,248 f / 501 骨 | 3.0 s | 385 MB |
  | 48 件一次 heat | 25,901 v 合计 | 2.7 s | 314 MB |
  | 逐件 heat ×48 | 同上 | 3.5 s | 320 MB |
  | `rigify_generate` | 135 对象 | 0.3 s | 309 MB |
  | 105 张图全解压 | 4096 主图 + 小图 | — | 415 MB（+100） |
  | glb 导出（小春 8K） | 5 张 8192 | 2.2 s | 637 MB（+337） |
  | heat 缩放（细分 1 级） | 101,703 v / 199,108 f | 2.5 s | 487 MB |
  | heat 缩放（细分 2 级） | 227,282 v / 447,993 f | 6.1 s | 720 MB |

  结论：**绑定阶段的峰值约 380 MB，不是内存瓶颈**；heat 的内存随顶点数近似线性
  （+0.5 KB/顶点量级），按这条线推到 ~70 万顶点才碰 2 GB，墙不在 p2 线这个规模上。
  heat 失败通常是网格本身（零面积面/孔洞 → `failed to find solution for one or more bones`），
  不是资源。别把「机器小」当成「heat 跑不动」的借口，也别反过来以为贴图改 2K 能救 heat（两回事）。

## 置信度

- 高：§一（台账与 740 文档）、§二 的读数（本机实跑，面数与 121 完全一致）。
- 中：§三 命令按 121/117 的通用脚本参数推得，`--rig-name`、`--map` 等次要参数需按实际资产名核对。
- 局限：未在 Windows + ARP 环境实跑后段，`smart_joints` 之后的结果只能以 121 基线为预期。
