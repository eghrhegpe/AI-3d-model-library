# 1169 骨架来源审计（rig_audit.py）：head/neck 是外来骨，不是 Rigify 的

> 一句话：`stageB_a2.blend` 里 `head`、`neck` 两根骨在 metarig 里根本不存在，却被 5 条约束架在脊柱-头链上当家；头发 1,551 个顶点还写在 `head` 这个 `use_deform=False` 的死组里。审计闸已立，判定 `FAIL_FOREIGN_BONE`。

## 1. 骨从哪来（三层拼合）

| 层 | 来源 | 证据 |
|---|---|---|
| 形变骨 73 根 | Rigify，由 `_rigcheck/smart_metarig.py` 摆的 metarig 生成 | `stageA.blend` 的 `Metarig` 159 骨，含 `spine.006`，**无 `head`/`neck`** |
| 权重 | Blender `ARMATURE_AUTO`（bone heat） | `tripo_stageb.py:104` |
| `head`/`neck` | **外部骨**（非 metarig、非 Rigify 生成） | `use_deform=False`；`ORG-spine.006` 的 COPY_TRANSFORMS 源是 `head` |

Rigify 的头本来就是 `DEF-spine.006`，没有独立 `DEF-head`——这点正常。异常的是有人把外部 `head` 接成了方向盘。

## 2. 审计判据（`_rigcheck/rig_audit.py`）

1. `FOREIGN_BONE`：骨名回溯不到 metarig（去前缀、去 `.\d+`、控骨族后缀后仍不命中）。
2. `GRAFT`：任意骨的约束 `subtarget` 指向外来骨。
3. `DEAD_GROUP`：网格权重组名对应骨 `use_deform=False` 且非控骨。
4. `FAIL_NO_METARIG`：找不到权威 metarig 时直接无法判。

跑法：

    blender -b x.blend -P _rigcheck/rig_audit.py -- --out audit_rig.json

## 3. 实测（stageB_a2）

- verdict `FAIL_FOREIGN_BONE`
- foreign `["neck", "head"]`
- graft 5 条：`ORG-spine.005` STRETCH_TO←`head`；`ORG-spine.006` COPY_TRANSFORMS←`head`；`MCH-STR-neck` STRETCH_TO←`head`；`MCH-spine.005` COPY_ROTATION←`head`；`MCH-spine.005` COPY_SCALE←`neck`
- dead_group 3 件：`Body` / `Body_hair` / `HeadShell` 的 `head` 组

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
