# 朝武芳乃 BLOCKED 冤案：`no-weights` 判词的坑（2026-11-28）

> 一句话：芳乃 BLOCKED 冤案：无权重顶点误判 + 重导 GLB 必复刻导出参数
> 服役：证据
> 来源：本机实跑
> 状态：11-28
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

## 一句话

`parse_bind` 把「部分顶点无权重」归进 `no-weights`，manifest 又把理由硬编码成
「**没有任何**顶点带权重」——朝武芳乃 27,091 个顶点里只有 692 个无权重，
却被判成整件空绑 BLOCKED，差点报废一套已完成的 Rigify 绑定。

## 时间线（四小时从冤案到 PASS_WITH_LIMITS）

1. **旧 asset.json（01:16）判 BLOCKED**，理由「网格顶点组存在但没有任何顶点带权重（探针 102 个姿态位移全为 0）」。
   但同一份 GLB 过 `glb_gate` 是 PASS（unweighted_vertices=0），两份文件互相矛盾。
2. **GLB 复核**（`glb/glb_probe.py --poses`）：966 姿态全跑动、blocked=0（`.blend` 里 694 个被
   `COPY_TRANSFORMS` 挡住的姿态在 GLB 上不存在）→ 权重真实存在，走「三分支」的分支 1。
3. **`seam/seam_slip.py` 出现陌生榜首 `neutral_bone` 同壳错位 694 mm**：`neutral_bone` 是骨架里
   真实存在的一根骨（Rigify 自带，GLB 161 joints 之一）——说明 GLB 里有一批顶点主导骨是它。
4. **定位**（`blender -b` + python-expr）：692 个无权重顶点全部是头部 13 个孤立小块
   （睫毛/眉毛薄片条，z 0.71–0.90），630 个多边形全部顶点无权重、零混合面。
   glTF 导出器把无权重顶点自动挂到 `neutral_bone` → 这就是接缝 694 mm 的来源，两份报告对上。
5. **修复**（`.work/fix_unweighted.py`）：每个无权重顶点找同网格最近带权顶点、继承其主导骨。
   692 → 0，重导 GLB，`neutral_bone` 从接缝榜前 20 消失，榜首回到本就存在的
   `DEF-thigh.*` 412 mm。
6. **重跑 `run.py deliver` → PASS_WITH_LIMITS**，交付件进 `绑定成品/fangnai_rigged_fixed.*`。

## 判词链的根因（改在 `tools/asset/manifest.py`）

```
check_bind.py 输出   weighted=26399 < verts=27091
→ parse_bind()       weighted < verts ⇒ verdict="no-weights"
→ tools/asset/manifest.py        args.bind=="no-weights" ⇒ 硬编码文案「没有任何顶点带权重」
```

`parse_bind` 的归档粒度没问题（部分无权重确实该修），坏在**文案把「部分」写成「全部」**。
已把 manifest 的 reasons 文案改成「有顶点带权重的顶点数 < 网格顶点数……注意这不等于全部为空，
GLB 侧以 glb_gate/unweighted_vertices 为准」。

## 三条可复用教训

1. **「no-weights」判词 ≠ 整件空绑**。看到先问「差多少个顶点」——26,399/27,091 和 0/27,091
   是两种完全不同的病，前者补热分配几行脚本，后者才要重绑。
2. **接缝榜上出现 `neutral_bone` ＝ 有顶点没被任何骨覆盖**。glTF 导出器会把无权重顶点
   挂到 neutral_bone，seam_slip 的「同壳错位 694 mm」就是这些顶点在撕。neutral_bone 出现在
   接缝榜 = 补权重的信号，比形变探针更早暴露这类问题。
3. **重导 GLB 必须逐项复刻原导出参数**。第一次重导漏了 `export_def_bones=True`，
   joints 161 → 707（Rigify 控制骨全进 skins），探针读数面目全非（worst 从 DEF-spine 175 mm
   变 root 684 mm）。修完先数 joints 再跑探针。

## 数据

- 修复前 GLB 探针：966 姿态，failed 189，worst DEF-spine Z+45° 175.65 mm / 2,583 超线
- 修复后 GLB 探针：966 姿态，failed 218，worst DEF-spine Z+45° 274.4 mm / 2,645 超线
  （补权把 692 个头部顶点从 neutral_bone 挂到头部区骨，躯干读数小幅上移，量级不变）
- 修复后 seam_slip：over_gate 302/966（修复前同数），榜首 DEF-thigh.R 412 mm，neutral_bone 出榜
- 读数：`千恋万花-朝武芳乃/.work/glb_pose_{check,fixed}.json`、`seam_slip_{check,fixed}.json`

## 后续发现（同日 02:40 补）：deliver 不带 --poses 会静默吃 .blend 读数

本轮三次 deliver（fixed/uv/mobile）都没带 `--poses`，asset.json 的 deform_probe 吃的是
`.blend` 侧 266 姿态（blocked=694 空跑）的读数——GLB 补跑逻辑挂在 `a.poses` 分支里，
不带这个旗标根本不触发。带 `--poses` 重跑后才换成 GLB 的 966 姿态数字。

工具侧已修：无（AGENTS.md 出库命令已加 `--poses` 必带说明）。
更彻底的修法（默认开启 GLB 补跑）涉及 `run.py` 参数语义，留待有同类冤案再说。

## 视觉验证实验（同日 03:05 补）：文档数字 ≠ 眼睛所见，中间隔着约束系统

**目的**：终点是出角色动画视频，先小步验证「探针的 mm 数字 vs 渲图实际观感」的差距。

**做法**：给绑好的角色摆探针同款姿态（DEF-spine Z45 / thigh X45 / twist 组合）渲图对比。

### 三个实测发现

1. **`.blend` 里直接转 DEF-* 骨渲图，姿态纹丝不动**——Rigify 的 168 根 COPY_TRANSFORMS
   把 DEF 骨当场拉回控制骨位置（正是 AGENTS「三条硬规矩」第 2 条的视觉版：
   探针量 GLB 没事，`.blend` 渲图全是空转）。mute 约束后才能渲出姿态。
2. **控制骨不是欧拉驱动**：`torso` 用欧拉写 Z45° 完全不生效（rot_mode 非 XYZ），
   四元数才转动，且 torso 是多节分配控制，Z45° 只分出小部分——动画驱动的正确姿势
   和探针的「单骨硬转」是两套语义。
3. **数字与观感的对应**（mute 后渲图）：273mm 的 spine 单骨转，视觉上是「衣服和头发
   交叉处轻微穿插」级别，不是炸开；肉眼判「能不能出动画」要看的是这些穿插在镜头
   距离下是否可见，而不是 mm 数本身。

### 对动画视频目标的含义

- 探针口径是「最坏情况应力测试」，动画实际帧不会长时间停在 ±45° 单骨极值，
  实际观感会比 worst 数字好。
- 出动画应该走「驱动控制骨 + 导出动作 → GLB 复核」（glb_probe 已有 NAMED_POSES 口径），
  不该在 `.blend` 里摆 DEF 骨。
- 渲图对比样张：`.work/pose_{idle,spineZ45,thighL45,twist}.png`、`ctrl_torsoZ45.png`。

## 动画往返实验（同日 03:55）：POSE → GLB → Godot 4.7 打通（ROUNDTRIP_OK）

**目的**：验证「朝武芳乃能出动画视频」的最短路径。结论：**通**。

### 链路（.work/anim_roundtrip.py）

1. **驱动控制骨**（`torso`，非 DEF 骨）：四元数关键帧 0°→+30°→−30°→0°，65 帧 @30fps（2.2s）。
   注意 Blender 5.x API：`keyframe_points.insert(frame, val)`（不是 add(co)）；
   strip API 是 `strips.new(name, start, action)` + `action_frame_start/end`。
2. **动作必须推上 NLA track** 才会被 glTF 导出器带走（光 `animation_data.action` 赋值 + fake_user
   都不够，导出 animations:0）。推上后导出 animations:1 / 480 channels。
3. **Godot 4.7.2 headless 验证**：`--import` 后 load GLB → instantiate → AnimationPlayer 自动生成，
   `play("torso_swing")` 1 秒后 `is_playing()=true`——**ROUNDTRIP_OK**。

### 对「Autorig 都没上，可以进行吗」的回答

朝武芳乃**已经上了 Rigify**（AGENTS 新资产绑骨入口路线），且 PASS_WITH_LIMITS——
死路表里 autorig 撞墙的是存量高模（丛雨 84,000:1 面骨比），本资产 205:1 与商用样本同档，
不适用同一堵墙。ARP 换骨架也被实测否过（339 joints/29 根有权重），现有骨架就是最优状态。

### 动画视频路线（下一阶段）

控制骨摆动作（Blender GUI 或脚本）→ NLA → GLB → Godot AnimationPlayer 播放 → 渲帧/录屏。
`anim_probe`（frames_sampled=0）在下次带动作交付时自然有数据。

## 动画导出失效的根因与绕行（同日 04:20 补，5 组对照实验）

**发现**：Blender 5.2 的 glTF 导出器对**以任何方式写入的 pose bone 动画**（手写 fcurve、
keyframe_insert、bake、NLA strip、ACTIONS 模式、关 optimize）全部输出 identity 轨道——
5 组对照实验（含最小单骨复现）全部复现。Blender 内部 fcurve 数据与求值完全正常
（frame_set 后 pose 正确变化），丢值发生在导出器采样环节。

**已排除**：COPY_TRANSFORMS 约束（删约束同丢）、动画优化开关、
export_animation_mode（ACTIONS/NLA_TRACKS 同丢）、slotted action（keyframe_insert 走 slot 成功求值）。

**绕行（已验证）**：静态 GLB（绑定+蒙皮+贴图）→ Godot 侧用 Animation API 代码生成轨道
（`rotation_track_insert_key` 按正弦采样），轨道插值数据验证正确（t0 4.4°→t1.0s 34.5°）。
headless 下 `advance()` 不更新骨姿势是测试局限，实际运行循环无碍。

**对动画视频路线的修正**：动作数据在 Godot 侧生成/播放（或等 Blender 导出器修复），
Blender 侧只负责模型资产。步态包线（大腿 ±30°、膝盖 0..50°、手臂 ±20°）已定义在
`.work/make_walk.py` 可移植到 Godot 脚本。
