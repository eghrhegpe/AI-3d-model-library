# 绑定工作室（§二十.151 重开）

从**未绑定 obj** 重开。旧绑定产物全部移出，见 `_archive/binding-2026-12-11/MANIFEST.json`。

## 入场契约（不满足就不许进来）

| 条目 | 规则 |
|---|---|
| 唯一入口 | `rigcheck-assets/<角色>/<件>/生成源（tripo3d-p2）/智能网格/*.obj` |
| 姿态 | 必须 T_POSE。**当前 132 个 obj 中一个都不是**（x/y 0.33–0.77），需先解决姿态来源 |
| 尺寸 | 单件顶点 ≥ 20k（低于此判为低模噪声件，如 `鞍马小春-和服-obj8K.obj` 1800v） |
| 动画 | 带 `FbxAnimCurveNode` 的 fbx **不得**用于 rest 统计或权重统计，只可作对照 |
| 袖口 | `KIMONO_WIDE` 族（和服/神刀服）单独一条线，不与 `FITTED` 混做统计 |

## 资产台账

`SOURCES.json`（由 `_rigcheck/scripts/studio_ledger.py` 生成，可重跑）

- 132 个 obj：`ARMS_DOWN` 107 / `A_POSE` 23 / `T_POSE_CAND` 2（两件都是误判：一件 1800v 低模、一件靠宽裙撑 bbox）
- 袖口风险：`high` 18（和服系）/ `mid` 83 / `low` 30 / `unknown` 1
- fbx 67 个，真带曲线（`FbxAnimCurveNode`）**只有 4 个**：丛雨-和服、茉子-校服4、芳乃-校服、独角兽-41骨（各 1 个 take）

## 目录

```
bind-studio/
  _seed/congyu_tpose_p2_bind.blend   # 唯一的 T-pose 构造件，作参考基准（来源不可复现，见 §二十.148）
  SOURCES.json                       # 入场台账
  <角色>/<件>/                        # 每件从这里重开，00_src → 01_pose → 02_rig → 03_weights
```
