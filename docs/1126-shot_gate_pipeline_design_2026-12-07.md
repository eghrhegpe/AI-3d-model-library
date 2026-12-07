# 1123 · 自洽闸接进出库链路的接口设计（先定口径，后写码）

> 一句话：闸门默认开了却没人调用；本文只定四件事——插哪一步、失败怎么分级、asset.json 写什么、怎么证明拦得有用。
> 服役：证据
> 来源：2026-12-07 用户「接链路是边际收益最大」，并要求先出半页设计再写码。
> 状态：设计稿，待用户拍板三条后实施。

## 一、插入点位：不是 deliver 的「3/5 绑定后」，是「出图步」

实读 `run.py deliver`：五步是 拆件闸 → 结构闸门 → 绑定 → 形变 → 动作，**全程不渲图**。
自洽判据要的是 N 张 PNG，插在 bind 之后没有输入可判。真正产图的是 `run.py shots`：
`shot_turnaround` 出 front/side/back →（可选）annotate grid →（可选）`--diff-prev`。

因此点位定为 `cmd_shots` 渲图成功之后、annotate 之前（annotate 会往 grid 写字，别让它污染判定输入）：

```
run.py shots → 渲完 → view_selfcheck(outdir) → 写 <outdir>/selfcheck.json + 打印判词
delivered 时由 manifest.py 读该 json 固化进 asset.json；deliver 自身只读不渲
```

`shot_base accept`（冻结基线）保持独立：它是「同一机位回归」的入口，不是出库必经步。
闸门拦的是**本轮出图**，冻结拦的是**跨轮基线**，两件事不合并。

## 二、失败语义：几何刚性硬失败，材质/色域软失败

| 判据 | fail 语义 | 依据 |
|---|---|---|
| C0 缺视图 / 视图歧义 | 硬（rc=2） | 没输入就不能宣称通过 |
| C1 正交标定 | 硬 | 相机/取景不一致，下游读数全不可信 |
| C2 前背剖面 | 硬 | 背面是另一个模型/另一件衣服 |
| C3 左右镜像 | 硬 | 背面被镜像、左右错位 |
| C4 断体 / 远端碎屑 | 硬 | 拆半、穿模残片、贴错小件 |
| C4 1%–3% 散件 | 软（warn 写台账） | 鞋/后摆等真散件，人看一眼 |
| C5 反重复 | 硬 | 一图冒充两视角，验收证据造假 |
| C6 色域 | 软（warn） | 材质朝错值得报，但打光/贴图 LOD 也能压低 Jaccard |

硬失败 = `shots` 退出码非 0，链路停；软失败 = 退出码 0 + `overall=warn` 写进 asset.json。
全硬会把好资产逼到绕闸，全软等于没闸——与碎屑分级同一逻辑。

## 三、asset.json schema（ASSET_SCHEMA 1 → 2，读侧迁移）

```json
"selfcheck": {
  "schema": 2, "version": "v2", "generated": "2026-12-07T…", "tool_rev": "<view_selfcheck rev>",
  "views": ["front", "back", "right"],
  "images": {"front": "sha16…", "back": "…"},
  "checks": [{"id": "C4", "level": "pass", "msg": "无断体、无远端碎屑", "values": {"counts": {}}}],
  "overall": "pass|warn|fail|untested",
  "gate": "hard|soft",
  "semantic_check": null,
  "semantic_reason": "not implemented（VLM rubric 未建）"
}
```

- **checks 必须逐条落**（id/level/msg/values 原样搬），否则只能重跑不能定位。
- `na` 必须带 reason（如 C3「left 未渲」），否则「没判」与「判过通过」混为一谈。
- `semantic_check` 留 null 占位：以后接 VLM 不改结构；老件按 `null + not_run` 读，不算破坏性变更。
- 老件（schema 0/1 无 selfcheck）读侧一律视为 `untested: not_run`，不冒充 pass。

## 四、幂等与历史：覆盖当前 + 追加历史

- 每轮 `shots` 先删旧 `selfcheck.json` 再写（沿用 deliver 的 `_fresh` 纪律：崩溃=不产出，绝不读到上一轮残留）。
- asset.json 的 `selfcheck` 为「最近一次」覆盖写；另存 `selfcheck_history`（最多 10 条：generated / overall / gate / 图像 sha 集合 / 命令），
  否则「这次过了」看不出「上次为什么没过」。
- 幂等判据：同一目录同一轮重跑，`checks` 逐条 level 与 values 完全相同（sha 集合相同）；不同则记 `inputs_changed`。

## 五、怎么证明拦得有用（不是「跑通一次」）

拿 2–3 件真资产（建议：芳乃分色四视图、私服2、制服）各跑一轮，记一张表：

| 资产 | 结果 | 拦下/放行 | 人确认 | 判为 |
|---|---|---|---|---|
| … | rc / overall | 硬拦 / 软记 / 放 | 真问题 / 看半天才懂 / 误报 | 有效 / 负担 / 盲点 |

止损线（写死，不靠感觉）：
- 硬拦里「人确认是真问题」≥ 80% 才继续往第 2、3 条推；「误报 > 50%」立即停手改判据；
- 放行后仍出问题的，记成判据盲点进 backlog，不算闸门失败。

## 六、C3 的澄清（回答「到底要 left 还是 front 自身镜像」）

实读代码：`view_selfcheck.py` 的 C3 是 `left` 与 `flip(right)` 的 IoU ≥0.90，即**跨视角左右互证**。
所以「补 left」确实能激活它；「front 自身左右镜像」是另一条判据，且对发丝/单侧装具/斜挎包一律假红，不做。

## 七、待拍板（三条都定了我再动代码）

1. 点位接受「挂在 `run.py shots`」而非 deliver（deliver 不渲图，插进去得先加一步渲染）。
2. C6 定软失败、C1/C2 定硬失败；C3/C4/C5 硬失败。
3. `ASSET_SCHEMA` 1→2，老件读成 `untested: not_run`（不冒充 pass）。
