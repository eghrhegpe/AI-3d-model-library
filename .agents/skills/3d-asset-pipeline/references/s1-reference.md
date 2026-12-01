# S1 · 立绘导入 / T-pose / 三视图 / 裁图 / 分区核读

## 入口

用户给原始立绘 → 要产出喂生成端的参考图。本阶段只出图，不建模。

## 生图策略表（docs/710 S0-a~f）

| 步 | 做什么 | 停在哪 |
|---|---|---|
| a | 原始立绘存档 `参考图/原始立绘/` | 不动原图 |
| b | 要求 **T-pose**（禁止 A-pose） | 出图后目检姿态 |
| c | 三视图**一次出图**（front/right/back 同一张拼图），AI 指令依从性高于单张分出 | sheet 存档 |
| d | 裁图：全白间隙切三张单图，pad 到 1024² | 单图边界干净 |
| e | 侧视严格 90°、单眼可见、双脚对齐；袖子与躯干留缝 | 失败只重炼侧视，别动正/背 |
| f | 裁后按**上半身/下半身分区核读**（袖/领/裙/腿分别看是否合规范） | 分区逐项过 |

## 成功配方（docs/708，已实测）

- T-pose 提示词：明确 `T-pose, arms straight out to sides, palms down`；
  A-pose 一律替换成 T-pose（用户明确偏好）。
- 侧视翻车后的修法：`strict 90-degree side profile` + `only one eye visible` + `feet aligned`。
- 袖分离：`visible gap between sleeve inner edge and body side`（和服类必须，防袖粘躯干）。
- 三视图拼图指令一次生成，别分三次——分次出的侧视容易歪。

## 工具与路径

- 生图用 ImageGen / WorkBuddy 3D 生成接口；多视图生成需公网直链带 sharecode
  （本地图进不了多视图，docs/004 输入互斥）。
- 产物落 `参考图/views/`：front.png / right.png / back.png / t-pose.png / 三视图.png。
- 登记进 `asset.json.refs.outfits.<服装>.views`（五槽位），`manifest.py --ref-view` 写，别手改。
- 生成件有问题 → **告知用户局部重绘**，不要带着坏图往下走（AGENTS §生成侧入口）。

## 停止条件

- 三视图姿态/视角/袖分离三项全过 → 进 S2。
- 侧视不合格 → 只重炼侧视，正/背不动。
- 参考图页出现跨服装串素材 → 查 `refs.outfits` 是否漏登记主服装（docs/716）。

## 详读指针

`docs/708` T-pose 成功配方 · `docs/710` 策略表与分区核读 · `docs/711` 混元实测（已弃用留证）·
`docs/004` 生成侧接口约束 · `docs/714` 顶部命名注记（居家服→私服）。
