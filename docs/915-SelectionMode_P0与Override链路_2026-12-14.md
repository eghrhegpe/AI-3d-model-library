# 915 · Selection Mode P0 与 Override 链路（2026-12-14/15）

> 一句话：圈选 P0 直接扩 `part_viewer.py`（不新起页面），只产出原始面号集合；Override 独立文件绑源 SHA 与候选版本，SHA 不符直接拒；蕾娜第一份 Override 458 面已跑通「校验→重放→六视图一致→hash」，拾取忠实性用 Blender `ray_cast` 120/120 零分歧佐证。
> 服役：现役（P0 只验蕾娜，不做语义签署）
> 来源：`part/part_viewer.py`、`part/part_override.py`、`part/part_measure.py`（截面）
> 状态：六项硬校验全绿；`boundary_confidence=pending`，`confirmed` 仍为 0

## 一、Selection Mode P0：扩展现有 Viewer

不新起页面的理由（用户 12-15 裁决）：另起页面会复制一套拾取身份、相机、映射与 SHA 校验，后续两套行为必然漂移。

落点：`part_viewer.py` 新增第 6 个模式「选择模式」，与 Review Mode 互不干扰。

| 能力 | 实现 |
| --- | --- |
| 拾取 | 复用同一套三角表 + `S` 映射，只记原始 `source_face_id`；点空处显式清空面板 |
| 加选/减选 | 点击加、Shift/Alt 点击减；集合操作，不碰网格 |
| 隔离显示 | 选中 `#e8873d` 高亮，其余 `globalAlpha=0.16`；「只看选中」可完全隐藏其余 |
| 六视图 | 沿用 `+X/−X/+Z/−Z/+Y/−Y`，面集与相机无关 |
| Override | 面板出 JSON（`source_sha256` 全量 + `candidate_version` + 面号），CLI 校验后落盘 |

冻结项：Proxy 的拓扑、三角化（扇形）、顶点顺序、面号映射全部不动；圈选只多一个 `Set<face_id>`。

## 二、Override 数据结构与失败码（闭表）

```json
{
  "source_sha256": "...",
  "candidate_version": "crease25-min60",
  "selected_face_ids": [],
  "boundary_method": "manual_face_selection",
  "boundary_evidence": [],
  "boundary_confidence": "pending"
}
```

- `excluded_face_ids` 只在「从候选里减面」时出现，且**必须与选中集不相交**，否则 `OVERRIDE_EXCLUDED_CONFLICT`；最终面集 = `selected − excluded`，确定性可重建。
- `boundary_confidence` 值域 `pending / checked / rejected`，只表示边界证据审核状态，不等于语义置信度，不能触发 `confirmed`。
- 失败码：`OVERRIDE_MISSING_FIELD` / `BAD_TYPE` / `FACE_OUT_OF_RANGE` / `SHA_MISMATCH` / `CANDIDATE_VERSION_MISSING` / `METHOD_UNKNOWN` / `CONFIDENCE_UNKNOWN` / `EXCLUDED_CONFLICT` / `NOT_OBJECT`。任一不过**整份拒用**，不做「尽量恢复」。

## 三、六项验收（全部实测）

| 测试 | 结果 |
| --- | --- |
| 拾取忠实性 | **Blender `ob.ray_cast` 120 条射线，首命中面号与 viewer 三角首命中 120/120 一致**（`overrides/蕾娜_pick_parity.json`）；数据级另有 200 个随机三角逐点验顶点归属 |
| 加减选可逆 | A 加 B 再减 B → 面集与 hash 精确回到 A（O-02） |
| 跨视角重放 | 六视角 replay 三角集合完全相同（O-03） |
| SHA 失效 | 换 SHA → 仅报 `OVERRIDE_SHA_MISMATCH`，无部分接受（O-04） |
| 面号越界 | `-1` / `999999` → `OVERRIDE_FACE_OUT_OF_RANGE`，整份拒（O-05） |
| 确定性序列化 | 洗牌输入 → `norm_json` 与 hash 一致（O-06） |

补充两条：`excluded` 冲突拒（O-07）、点空处清空（`_TEMPLATE` 含显式清空分支，O-01 内断言）。

## 四、蕾娜第一份 Override

`overrides/蕾娜_鞋底_v1_195b4cc9bc84.json`（458 面，hash `88e25b5a1453`）：

- 起点是 crease25 的 `cand_0004 + cand_0005`（15.5/15.0mm 鞋底纵带），**等效一次「整块全选」，未人工增删**，`boundary_confidence=pending`；
- 校验通过（`face_count=59854`、SHA 一致）、重放 458 个三角、六视图一致；
- 它不是语义结论：只证明「面集 → 文件 → 重放」这条路是通的，鞋口边界等人工在 Viewer 里改。

## 五、厚底鞋：新增真实截面，不扩张接地块

`part_measure.cross_section(height_mm)`：水平面与原始边求交，无交返回 `null` 不插值。`--sections` 报高度/周长/面积/宽深/交点数。`ground_contact` 保留原定义并标 `GROUND_CONTACT_ONLY`（芳乃 73.2mm 即此义，不当整鞋长度）。

实测（五套 20/60/120/180/240mm）暴露一条必须记的纠错：

- 百可花 178mm 处截面 215.9×279.2mm、182mm 处 240.2×495.9mm——是**和服下摆**进入整层凸包，不是靴口；真正的靴口在 60→70mm（宽 50.2→80.9mm）。
- 战舰 120mm 起同理（119.6×365.2mm），属于同一种「下摆污染」，只能当审查线索。

结论：整层凸包在「下摆进入」的高度以上失去读脚/腿尺寸的资格；这条边界必须靠截面宽深同时跳变来判，不能只看周长。

## 六、合流高度：null 拆成原因码

`merge_status ∈ {OK, NOT_APPLICABLE_MULTISHELL, NO_VALID_INTERSECTION, NOT_MERGING_IN_RANGE}`：

- 芳乃/百可花 → `NOT_APPLICABLE_MULTISHELL`（两脚属不同壳）；
- 战舰 → `NO_VALID_INTERSECTION`（2% 高度处连两个脚块都不足 30 顶点）；
- 不引入跨壳最近距离；将来若做，单列 `nearest_shell_distance_mm`，不得进 `merge_height`。

## 七、下一轮

1. 在 Viewer 里用蕾娜把鞋口边界真正圈一遍（不是 bootstrap），产出 `v2` Override；
2. 芳乃三件分审、百可花花瓣、战舰鞋体与飘带区分；
3. 头部候选重跑（当前仍在 `INVALIDATED_AXIS_ERROR` 名单里）；
4. INDEX 等并行会话收口后统一补。