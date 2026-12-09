# 1099 · 拆分门禁 G4 从「名字命中」改判「有效眼件 / 画眼告警」

> 一句话：旧 G4 只认名称，**两张 4 顶点、无 UV 的空平面叫 `eye_L`/`eye_R` 就能把 `SPLIT_FAIL` 翻成 `SPLIT_PASS`**；改成「眼件必须有 UV 且带材质或权重」后空壳被拦，一件眼件都没有的「画眼件」降 WARN、不再卡死交付链。判据版本 `split_gate rev3`。
> 服役：现役
> 来源：2026-12-07 用户「卡点在眼睛比较离谱」→ 丛雨拆分试验 + 空卡片验证
> 状态：2026-12-07 落地；`split_gate rev3`，`test_split_gate` 16/16（新增画眼 WARN、空壳拦截、单侧三例）

## 一、怎么发现的

丛雨私服（`congyu_sym_animated.glb`，1 件 / 1 材质）的拆分门禁是 5 条红（G1/G2/G3/G6/G4 全挂，其中 G2/G4/G6 是 G1 的连带）。用 `part_split.py` 拆成 48 件后，G1/G2/G3/G6 **全过**，只剩 G4：

```
件数=48  UV重叠=0  最大件顶点=21%  最大件面数=22%
[ERROR] G4 眼部件不齐（命中 []）：左/右各至少一件
```

为了确认 G4 到底量什么，在同一个 `blend` 里用 Blender 造了**两个 4 顶点、1 个面、无 UV、无材质、无权重**的平面，命名为 `eye_L` / `eye_R`：

```
件数=50  无绑定=2
判词: SPLIT_PASS   exit=0
```

即：G4 不查几何、不查 UV、不查材质，只在 `p["name"]` 里找 `eye/iris/pupil/eyelid/lash/brow` 加 `_L/_R`。**这是和 12-07 之前 G3「材质数」同一类判据错位**（`docs/1067`）：用交付形态的名字，代替了「眼睛能不能换贴图、能不能开」。

## 二、真实读数（eyeprobe）

```
== 眼部 UV 岛探针 congyu_sym_animated.glb ==
  眼带内各件占比：Body 100%
  脸件眼带 UV 跨度 [0.996, 0.987]（摊满 0–1 = 画在 atlas 上）
  FAIL EYE_PAINTED_NO_ISLAND
```

眼睛是画在脸贴图上的像素，没有独立 UV 岛；形态键只能「盖」不能「改」。所以「卡在眼睛」的资产并不离谱，**离谱的是闸在问名字**。

## 三、rev3 的新判法

| 形态 | 判词 | 理由 |
|---|---|---|
| 眼件 L/R 都有，且各自有 UV、带材质或权重 | G4 过 | 能换贴图、能被骨驱动 |
| 有眼件，但无 UV / 无材质且无权重 | G4 **ERROR**（空壳） | 名字骗不过；这类件也不能进交付 |
| 有眼件，但只有单侧 | G4 **ERROR**（半对眼） | 表情与对称都不可用 |
| 一件眼件都没有 | G4 **WARN** `EYE_PAINTED_NO_ISLAND` | 画眼是交付形态内的合理选择，不拦形态闸；**开合/表情能力交 `run.py eyeprobe` + S5 观感单独判**，`asset.json` 记 `eyes: painted` 与限制 |
| G1 已红（整模） | G4 降 INFO + `cause: G1` | 沿用 12-06 的归因规则，不重复报红 |

退出码：`SPLIT_PASS`（含画眼 WARN）为 0，`SPLIT_FAIL` 为 1。`stats.eye_mode` 记 `parts / painted / invalid / one_side` 四态，便于 status 与后续报表区分。

## 四、验证

| 输入 | 结果 |
|---|---|
| 丛雨拆 48 件（画眼） | `SPLIT_PASS` + G4 WARN（exit 0） |
| 同件 + 两张空卡片 | `SPLIT_FAIL` + G4 ERROR「眼部件是空壳」（exit 1） |
| 丛雨整模 GLB（1 件） | `SPLIT_FAIL`，G1 唯一独立失因，G4 INFO(cause G1) |
| `test_split_gate.py` | 16/16（新增画眼 WARN、空壳拦截、单侧三例） |

## 五、边界与下一步

- **画眼不是免费通行证**：它只说明「形态闸不卡」，不等于能眨眼/做表情。`eyeprobe` 仍是独立读数；S5 观感五项里眼睛一项必须签字。
- **别再用空件凑数**：`G5` 非 strict 仍允许 ≤20% 的 eye/card 件无绑定，但空壳会先在 G4 被拦，堵住了「无绑定 + 假名字」的组合。
- 想真过眼件：从脸壳抽出眼区成 `eye_L/R`，带 UV + 权重，代价是重烘眼区（`docs/1007`、`eyediag` 那条线）。
- 拆件解决的是形态，**不解决形变**：丛雨拆完权重不变，`162/438` 个姿态仍判坏（峰值 95.3mm / gate 9.11mm）。动作回归的入口在权重与骨位，不在 G4。

## 相关

- [docs/793](793-dedup_split_and_skill_move_2026-12-06.md) — 拆分门禁 G1–G6 与 rev2 的 G3 换尺子
- [docs/1067](1067-voxelbind_feasibility_2026-12-06.md) — 「G3 判据错位」的原始论证（同一种病）
- [docs/1007](1007-texture_first_pipeline_2026-12-02.md) — 贴图优先与画眼件的观感口径
- [docs/010](010-huanmao-crawler-modeling-uv.md) — 「UV 岛即部件」的上游方法论
