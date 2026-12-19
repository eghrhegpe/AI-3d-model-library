# 120 · 同构模型重做链标准作业（SOP）：公共脚本收敛 + 一件同构件进门该跑什么

> 一句话：同构模型重做链 SOP（手抄收敛成公共脚本，人看分叉点显式标出）
> 服役：证据
> 来源：本机收敛实跑
> 状态：11-29

**触发**：用户指出「遇到一个同构的模型，各路想法五花八门」——同构件（Tripo/VAST 生成 + 带库存绑定）近三天连进五件（116 redo 批量 + 117 莲 + 118 独角兽），
同一套链在各资产 `.work/` 里被手抄了 N 份（5 份 `anim_*_tripo.py` 只差 6 行常量、stageB 三抄、weld_clean 多抄），下一个同构件（蕾娜/静羽/樱花云）进门会再抄一轮。
本文把链收敛成**公共脚本 + 标准作业顺序**，把「必须人看 30 秒」的分叉点显式标出来，其余全自动。

> **2026-11-29 晚补**：本文点名的那 5 份 `anim_*_tripo.py`（只差 6 行常量）与 4 份
> `move_anim_to_sym.py`（只差配置行）**已收敛成两个公共脚本**：
> `_rigcheck/tripo/tripo_anim_apply.py` 与 `_rigcheck/tripo/tripo_move_to_sym.py`，
> **等价性用 sha256 逐字节验过（9/9 一致）**，原件归档各资产 `.work/tripo_redo/_orig/`，
> 原地留薄壳（旧调用路径不变）。详见 `136-tripo_anim_public_scripts_2026-11-29.md`。
> **下一个同构件（蕾娜/静羽/所长/百可花）直接调公共脚本，不要再抄。**

## 一、公共脚本（本轮收敛，全在 `_rigcheck/`，照 `rtt_tripo.py` 样板：方法进公共层，常量走 CLI）

| 脚本 | 收敛了什么 | 常量入口 |
|---|---|---|
| `redo_weld.py` | 各资产 `weld_clean.py` 的 join+删零面+0.1mm 焊接+法线（碎件进门第一步，117 类 103 件先归并） | `<in.obj\|glb\|blend> <outdir> --name X --blend-out x.blend` |
| `tripo/tripo_stageb.py`（122 收拢版，`redo_stageB.py` 的超集） | stageB 全管线：face 删除→退化/非流形清理→拆岛逐岛 heat→join（含最大岛）+单网格断言→吸附兜底→≤4→deform GLB | `--blend stageA.blend --glb out.glb --save out.blend [--rig-name X_Rig] [--mesh-name Body]` |
| `redo_idlewalk.py` | 5 份 `anim_*_tripo.py`（IK_FK=1.0→idle 120 帧/walk 60 帧→NLA 叠放→导出；122 的 finale 没有这步，链第 7 步用它） | `<stageB件.blend> <out_glb> <out_blend> --arm X_Rig --mesh Body [--clean-fbx]` |
| `tripo/tripo_finale.py`（122，`rtt_tripo.py` 超集） | 重定向 + 贴图回接（单/双张）+ 清源 action + 先存 blend 再导 GLB（ACTIONS） | `--fbx <动作> --blend <stageB件> --out-blend X.glb 侧 --out-glb X.glb [--tex 4K.png] [--map map.json]` |
| `rtt_tripo.py`（115） | 纯重定向（不需要贴图回接/清场时用它，轻） | `<fbx> <out_blend> <map.json>` |
| `smart_render/smart_joints/smart_metarig`（103） | ARP 摆位出 stageA | 见 `103` |

**与 `122` 的关系**：122 是「散落账 + 工具收拢」，本文 120 是「进门标准作业顺序」；两者共用同一套
`_rigcheck/` 通用件，唯一分工 = 120 管「先跑什么、哪两步要人看 30 秒」，122 管「每个脚本内置了哪些修复」。

**存量 `.work/` 里的抄写版不删不迁**（Sandbox 纪律：`.work` 只放私有中间件，公共脚本已在上表）；
下一件同构件直接用 `_rigcheck/redo_*`，不再抄。

## 二、一件同构件进门的标准作业（一条链，两处目检）

```
进门(生成件 .glb/.obj, 可能自带坏绑定)
 1. 30秒量轴向 ────────────────────────────── 目检点①
    脸朝哪/臂沿±X还是±Y(201 量法: 手臂带内 |x|max vs |y|max); 需转正则绕Z转, 别抄上件角度
 2. rigfit 预检   python _rigcheck/run.py rigfit x.glb   BLOCKED 就停(AGENTS 预检三行)
 3. 焊接          blender -b --factory-startup --python _rigcheck/redo_weld.py -- x.glb .work/redo --name X
 4. 摆位出 stageA (103 三命令: smart_render → smart_joints → smart_metarig)
 5. 绑骨          blender -b --factory-startup --python _rigcheck/tripo/tripo_stageb.py -- --blend stageA.blend --glb X_rigged.glb --save X_rigged.blend --rig-name X_Rig
 6. 重定向(可选)  blender -b --factory-startup --python _rigcheck/tripo/tripo_finale.py -- --fbx 库存.fbx --blend X_rigged.blend --out-blend X_anim_src.blend --out-glb X_anim_src.glb [--tex 贴图.png]
                   （无贴图回接需求时轻量替代：rtt_tripo.py）
 7. idle/walk     blender -b --factory-startup --python _rigcheck/redo_idlewalk.py -- X_anim_src.blend X_animated.glb X_animated.blend --arm X_Rig --clean-fbx
 8. 出库          python _rigcheck/run.py deliver --asset X --blend X_animated.blend --glb X_animated.glb --out 资产目录/asset.json --poses
                   带动画件 --note 必须把 known_limits 全带回(AGENTS: 重跑 deliver 会被洗)
```

**目检点①（轴向）** 与「删不删 face」是仅有的两个必须人看的分叉——前者 30 秒量法（`201` §一），
后者看该角色有无清晰五官（`201/500` FACE_KEEP 对照：有五官也删，face 骨只贡献撕裂）。
其余全是数字闸门（`rigfit` 的 BLOCKED/PASS + `deliver` 的 status），不靠感觉。

## 三、同构件的判据（什么算"同构"，该走本文链）

1. **几何**：生成端直出（Tripo/VAST/WorkBuddy），可能自带坏权重（`113` 判词：结构像样权重是坏的→剥骨，
   别在坏权重上增量修补）；件数不限（103 碎件实测可绑，`117`）。
2. **姿态**：站立 A/T-pose（`103` smart_metarig 的输入前提；坐姿走手写 stageA 回退路）。
3. **贴图**：生成端 UV+PBR 直出件→直用（`603` PBR 直用判据）；**零 UV 单网格 → S4a 网页展 UV，Save 后导出 UV-only 件，再跑 `glb_uv_peek`/`uv_peek` 数岛**（零 UV 件直接数岛只会 `BLOCKED [NO_UV]`）；拆分件直接 S5a、不展 UV（`docs/730`）；>200 岛只禁采样型取色与岛选拆件（`602` 闸门）；单图集需求→`702` 的货架打包（draw call 103→1，糊点原样）。
4. **动画**：有库存 FBX/GLB 动作→`rtt_tripo` 重定向 + `redo_idlewalk` 补 idle/walk；
   验收成对读 anim_probe mm + GLB 轨道 span（`102` 假动画判据）。

**不是同构**（别走本文链）：静帧高模（直接 S5/S6）、道具（`013` §2.1 短路 S0→S1→prop→S5/S6）、
体素件（`108/109` 独立路线，形变闸门不适用）。

## 四、为什么不收成一个 `run.py redo-all` 大脚本

会踩死两条已实测的墙：轴向每件不同（抄模板=骨摆进空气，`201`）、face 开关按角色定（`201/500`）。
把 30 秒目检塞进自动链，产出的就是「读数全骗」的假通过。
**分叉点留给人，链路留公共脚本，数字留闸门**——这就是「最优解」的边界。

## 五、待收敛（本次范围外，记档）

- 存量 5 资产 `.work/tripo_redo/` 的抄写版：下次各资产回炉时原地换公共调用（本次按用户定范围不动）。
- `retexture.py` 式的逐件贴图回接（117 坑4）：图集化（`702`）之后，103 件碎图路线整体退场，
  新件直接走生成端单图集或 `702` 货架打包，暂不公共化。

## 复现

```powershell
blender -b --factory-startup --python _rigcheck\tripo/tripo_stageb.py -- --blend .work\redo\stageA.blend --glb .work\redo\X_rigged.glb --save .work\redo\X_rigged.blend --rig-name X_Rig
```
（`redo_weld` / `tripo_finale` / `redo_idlewalk` / `rtt_tripo` 同构，头部注释有各自 CLI。）
