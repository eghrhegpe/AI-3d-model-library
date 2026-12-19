# 绑定工作室（§二十.151 重开）

从**未绑定 obj** 重开。旧绑定产物全部移出，见 `_archive/binding-2026-12-11/MANIFEST.json`。

## 入场契约（不满足就不许进来）

| 条目 | 规则 |
|---|---|
| 唯一入口 | `rigcheck-assets/<角色>/<件>/生成源（tripo3d-p2）/智能网格/*.obj` |
| 姿态 | 必须实证 T_POSE。按肩带和臂轴先筛、再复核；横竖包围盒比值和 ARMS_OUT 只供挑候选 |
| 尺寸 | 单件顶点 ≥ 20k（低于此判为低模噪声件，如 `鞍马小春-和服-obj8K.obj` 1800v） |
| 动画 | 带 `FbxAnimCurveNode` 的 fbx **不得**用于 rest 统计或权重统计，只可作对照 |
| 袖口 | `KIMONO_WIDE` 族（和服/神刀服）单独一条线，不与 `FITTED` 混做统计 |

## 资产台账

`SOURCES.json`（由 `_rigcheck/scripts/studio_ledger.py` 生成，可重跑）

- `SOURCES.json` 保存入场扫描，不是 S3 或绑定放行单。旧「132 件均非 T-Pose」已由 [ADR-009](../docs/decisions/ADR-009-无骨架优先与权重降级.md) §二十.152 撤回；茉子制服 v8/v9 和莲水手服四边面有实测 T 姿记录。
- 真实 T 姿仍需过 [U1 绑定前检查](../.agents/skills/rig-binding/references/u1-pre-bind-check.md)：几何闸、结构人工复核、拆件与贴图检查分别验收；形态候选或白模带限制通过都不是正式交付。
- 台账的袖口风险和 FBX 动画标记用于挑候选，按记录日期解读；有动画的上游件只作对照。

## 目录

```
bind-studio/
  SOURCES.json                       # 入场台账（随主仓 git 跟踪）
  <角色>/<件>/                        # 每件从这里重开，00_src → 01_pose → 02_rig → 03_weights（WIP .blend 不入库）
```

- 唯一 T-pose 种子参考件已收存到 `rigcheck-dist/_seed/congyu_tpose_p2_bind.blend`（2026-12-19 从主仓忽略区迁出，随成品区 git 跟踪）；旧 `bind-studio/_seed/` 仅作历史路径，不再保留第二份副本。
