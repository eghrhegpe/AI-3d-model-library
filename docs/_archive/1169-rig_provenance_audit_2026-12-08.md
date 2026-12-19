# 1169 骨架来源审计（rig/rig_audit.py）：head/neck 是 Rigify 控骨，真问题是死组

> 服役：证据
> 来源：2026-12-08 本机实测会话
> 状态：2026-12-08 落档（头部 2026-12-08 补）
> 一句话：`head`/`neck` 是 Rigify 自己生成的控制骨（parent `MCH-ROT-head/neck`），不是外来骨——从 `stageA.blend` 重新 generate 同样出现。真正的问题是头发 1,551 个顶点写在 `head` 这个 `use_deform=False` 的死组里，头转时不动。审计判词 `FAIL_DEAD_GROUP`。

## 1. 骨从哪来（三层拼合）

| 层 | 来源 | 证据 |
|---|---|---|
| 形变骨 73 根 | Rigify，由 `_rigcheck/smart_metarig.py` 摆的 metarig 生成 | `stageA.blend` 的 `Metarig` 159 骨，含 `spine.006`，**无 `head`/`neck`** |
| 权重 | Blender `ARMATURE_AUTO`（bone heat） | `tripo/tripo_stageb.py:104` |
| `head`/`neck` | **Rigify 控骨** | 从 stageA metarig 重新 generate 同样生成；parent `MCH-ROT-head/neck`，`use_deform=False` |

Rigify 的头本来就是 `DEF-spine.006`，`head` 只是控制骨（驱动 `ORG-spine.006`）。控制骨合法，**但把权重写在它身上就错了**——那 1,551 个顶点因此不跟任何形变骨。

## 2. 审计判据（`_rigcheck/rig/rig_audit.py`）

1. `FOREIGN_BONE`：骨名回溯不到 metarig（去前缀、去 `.\d+`、控骨族后缀后仍不命中）。
2. `GRAFT`：任意骨的约束 `subtarget` 指向外来骨。
3. `DEAD_GROUP`：网格权重组名对应骨 `use_deform=False` 且非控骨。
4. `FAIL_NO_METARIG`：找不到权威 metarig 时直接无法判。

跑法：

    blender -b x.blend -P _rigcheck/rig/rig_audit.py -- --out audit_rig.json

## 3. 实测（stageB_a2）

- verdict `FAIL_DEAD_GROUP`
- foreign `[]`（`head`/`neck` 已证实为 Rigify 控骨）
- graft `0`（`ORG-spine.006`←`head` 是 Rigify 正常结构）
- dead_group 3 件：`Body` / `Body_hair` / `HeadShell` 的 `head` 组（`Body_hair` 1,551 顶点）

## 4. 权重三方案复测（补做，因无 modifier 之前全部无效）

先补 `Body_hair`/`HeadShell` 的 Armature modifier（拆分时丢了），再以 `DEF-spine.006` 为目标骨、`head` 骨为转头通道：

| 方案 | 顶点 | none | bad_sum | 头转 45° 位移 |
|---|---|---|---|---|
| 现状（权重原样） | 4,875 | 0 | 0 | **0.0**（不动） |
| A 全指 `DEF-spine.006` | 4,875 | 0 | 0 | 0.2587 |
| B `DEF-spine.006`↔`DEF-spine.005` 渐变 | 4,875 | 0 | 0 | 0.2444 |
| C 加 `hair_01/02` 发骨链 | 4,875 | 0 | 0 | 跟随 |

袖口蕾丝 420 顶点三种方案都保持原权、未参与重指。对照图 `_rigcheck/.work/trials/fanai_face_fixture/hair_weight_4way.png`。

## 5. 结论与下一步

- 修补（加 `DEF-head`、迁权重）能救这一件；**规范层面已定：外来骨一律删，rig 必须能回溯 metarig**（docs/002 §12）。
- 干净路线：用 `stageA.blend` 重出 rig（无 `head`/`neck`），重算权重，头发走「B+C 组合」：z≥0.78→`DEF-spine.006`、0.62–0.78→`hair_01`、<0.62→`hair_02`。
- 抬臂对照未完成：`upper_arm_fk.L` 旋转读数为 0，控制通道仍被约束锁住，需再定位。
