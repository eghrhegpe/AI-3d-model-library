# limbprobe · 部位级验收（说「这条腿没问题」之前）

判据来源：`docs/1022`。硬规矩「部位验收只认本段图」的执行卡——全身图代替部位图等于没验收。

## 一条命令

```powershell
python _rigcheck\run.py limbprobe <绑定件>.blend --bone foot.L --deg 35 --tag footL
```

产物：「静息 | 摆后 | 差异」三联图，左右腿同框同标尺，差异图按顶点位移上色。

## 取景按骨段给

| `--bone` | 框多大 |
|---|---|
| `foot` / `toe` | 只框脚 |
| `shin` / `calf` | 小腿到脚 |
| `thigh` | 整条腿 |

框大了等于没框：跨段取景会把相邻部位的穿模算进本段。

## 两种「没真动」的读数

- `MODE ctrl(...)` = 控制骨真带动了，这一段可用。
- `RAW ... 空转(xx mm) → 改在 DEF-...` = 控制层没通（Rigify IK 时 FK 空转、DEF 被 COPY_TRANSFORMS 覆盖）。这段的控制骨当前不可用，按「不可用」处理。
- 真空转就修：`blender -b 件.blend -P _rigcheck/ikfk_wire.py -- --out 新件.blend --bone foot.L`，把成对 FK/IK 拷贝归一（FK=1、IK=0）并双模验证；修完重跑 limbprobe，`MODE ctrl` 才算过。

## `CONTAM` 与 `probe_deform` 的边界

- `CONTAM`（`LIMB_CONTAM` 退 1）= 本腿之外的骨被带动：先查对侧 / 裙骨 / 约束串，再继续。
- `probe_deform` 对 Rigify 骨架常整段 `blocked_by_constraints` 跳过：它给的是毫米数，部位图给的是「到底长什么样」，两者都要——只有毫米数不构成通过。
