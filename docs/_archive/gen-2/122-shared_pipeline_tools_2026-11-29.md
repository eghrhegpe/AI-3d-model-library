# 122 · Tripo 重做线共享管线工具：把散落脚本收拢进 `_rigcheck/`（2026-11-29）

> 一句话：Tripo 重做线共享管线工具收拢账（第三份 copy 出现即收拢）
> 服役：证据
> 来源：本机实跑
> 状态：11-29

**触发**：用户问「过程中的通用逻辑有没有工具/文档传承，散在各角色目录不一定好」。盘点结论：

## 收拢前的散落账（本轮实测）

| 逻辑 | 散落版（.work/ 里, copy-paste 演化） | 各版本踩的坑只在最后一版集齐 |
|---|---|---|
| stageB 绑骨 | 莲 `stageB_rigify` / 碧蓝 `stageB_uni` / 战舰 `stageB_su/su2/su3` ×5 份 | 非流形删面（碧蓝）、逐岛 heat+含原对象 join（战舰）、WGT 顺序纪律 |
| finale/重定向 | 莲 `rtt_lian+retexture` / 碧蓝 `finale_uni` / 战舰 `finale_su` ×3 份 | StructRNA 先收集后删、按顶点数选网格、清源 action、先存 blend 再导 GLB |
| heat 排障 | `heat_diag` / `heat_bisect` / `heat_fixdup` / `heat_islands` ×4 份 | 岛级二分法只在战舰版成型 |
| **重定向** | **`_rigcheck/rtt_tripo.py` 早已存在（115 芦花泛化）** | **本轮没查 `_rigcheck/` 就重写了三份 copy——传承缺口在人不在库** |

## 收拢后的通用件（全部在 `_rigcheck/`，.work 里只留资产特调部分）

| 工具 | 覆盖 | 与散落版的等价性验证 |
|---|---|---|
| `_rigcheck/rtt_tripo.py` | 重定向（map.json 可换映射表, 115） | 芦花/芳乃/小春/莲已实战 |
| `_rigcheck/tripo/tripo_stageb.py` | stageB 全管线：face 删除→退化清理→非流形删面→拆岛逐岛 heat→join（含最大岛）→单网格断言→吸附兜底→≤4→deform GLB | 战舰少女复跑: worst 93.8mm 与散落版逐毫一致, 超线 276→277（拆岛随机噪声） |
| `_rigcheck/tripo/tripo_finale.py` | finale 全管线：按顶点数选网格→贴图回接（单/双张）→FBX 动作重定向（22 对缺省 MAP, --map 可换）→清源 action→**先存 blend 再导 GLB**→ACTIONS 导出 | 战舰少女复跑: 22 对全中, blend/GLB 双侧无源 action 残留 |
| `_rigcheck/smart_render/joints/metarig.py` | stageA ARP 三连（103） | 已通用 |

**新链配方**（下一件 Tripo 件的完整入口）：
```powershell
# 1. rest: 导入 FBX/GLB → 清姿态 → apply 骨架修改器 → 出 OBJ (资产 .work 里 10 行, 或手写)
# 2. stageA: blender -b -P _rigcheck\tools/viewer/smart_render.py -- --in x.obj --outdir <abs> ; smart_joints ; smart_metarig
# 3. stageB: blender -b -P _rigcheck\tripo/tripo_stageb.py -- --blend stageA.blend --glb sb.glb --save sb.blend --rig-name X_Rig
# 4. finale: blender -b -P _rigcheck\tripo/tripo_finale.py -- --fbx 动作.fbx --blend sb.blend --out-blend f.blend --out-glb f.glb --tex 贴图.jpg
# 5. 验收: glb_probe --poses + anim_probe(blend) + glb_gate + manifest --note + run.py shots
```

## 写进纪律的教训（本轮新增）

1. **动手前先 `ls _rigcheck/ | grep <关键词>`**——AGENTS「先查已撞的墙」的脚本版。本轮
   `rtt_tripo.py` 已存在却重写三份 finale，共享逻辑的传承缺口首先是**查**，其次才是**写**。
2. **收拢的时机**：同一管线第三份 copy 出现时必须收拢。三份 stageB 里每份各自踩新坑
   （StructRNA、选错网格、join 漏最大岛）——copy-paste 的 bug 不会自动移植，集齐只在最后一版。
3. **共享工具的断言是资产**：`join 后单网格断言`、`deform 覆盖率打印` 把两轮返工提前暴露；
   散落脚本没有断言，靠 shots 渲染兜底（多花一轮）。
4. `.work/` 里的旧脚本**保留不删**（历史试验记录），但文档标注 superseded；下一件资产
   一律从 `_rigcheck/` 通用件起步，.work 只写「资产特调」的差量脚本。

## 附：进门分析器（2026-11-29 补，响应「无脑可分发」需求）

`_rigcheck/tools/asset/intake_watch.py` —— 监听下载目录，新模型落地自动跑快速层分析（纯 Python，
不开 Blender）出风险报告到 `reports/intake/`。定位澄清：**不是渲染器**（AGENTS 禁重建
HTML viewer，本机 blender + `run.py shots` 是唯一视口口径），是「落地即报」的进门闸机。
通道：GLB/OBJ 全分析、**zip 先解包再分析**（121 教训：包名会骗人）、FBX 快速层跳过
（114：纯 Python 读不了）只提示深检命令。风险行：岛数闸门/无 UV/绑定异常/gate FAIL。
报告尾部附 `run.py shots`/`rigfit` 深检命令。轮询模式配 cron：
`python _rigcheck/tools/asset/intake_watch.py`（状态落 `reports/intake_state.json`，增量幂等）。
