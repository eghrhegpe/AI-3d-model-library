# 211 · 职责边界续审：判据表与显示层的越界（2026-12-01）

> 一句话：**职责边界续审**：处置权重手抄表与 FLAG_SPEC.rank 语义反转、身高带阈值三处各写一份且热区标签按等分错位；前者改从 rank 派生、后者收进 rigcheck_util 单源，toollint 镜像闸扩至 8 项
> 服役：证据
> 来源：toollint 8 项镜像 + ES module 权重逐档对拍 + 分档 12 点比对
> 状态：12-01 建

> 缘起：用户「继续分析职责清晰问题吧」。承接 `docs/209`（主服装传递链）与
> `docs/208`（刷新出口），把查看器里**前端自己算判据**的残留扫了一遍。
> 结论：写路径、归属判定都是干净的；真越界集中在两张表——处置权重和身高带。

## 一、审计结论

| 关注点 | 判定 | 证据 |
|---|---|---|
| 谁写 `asset.json` | 清晰 | 只有 `deliver` / `tools/asset/manifest.py`（CLI）写；viewer 全是 GET，写 API 只落 refs/intake/defect |
| 归属判定 | 清晰 | 后端 `_asset_of(src)` 判读数归属，前端 `matchAssetDefect` 按指针 stem **选版**——判归属与选版本是两层，不是两套实现 |
| 派生缓存失效 | 已修 | `_invalidate_status_derived`（208 续篇）、`three.json` 缓存键入 `parts.json` mtime（R28-F9） |
| **处置权重** | **越界，本轮修** | `app.js` 手写 `PART_ACTION_WEIGHT`，而 `FLAG_SPEC.rank` 已是真源，且语义相反（rank 0=最重 vs 权重 4=最重） |
| **身高带阈值** | **越界，本轮修** | 三处各写一份；标签还按 `k*20` 等分排，与真实档宽 20/25/25/15/16% 错位 |
| `STAGE_MIN` | 已知边界（不改） | UI 置灰判据，阶段权威是 skill 决策表；见 209 §五 |

## 二、处置权重：手抄表 + 语义反转

`app.js:348` 原先：

```js
const PART_ACTION_WEIGHT = { '回生成端补面': 4, '本地翻法线': 3, '本地修边': 2,
                             '正常薄壳': 1, '未识别': 1, '健康': 0 };
```

而 `rigcheck_util.FLAG_SPEC` 的 `rank` 是 `碎裂/开壳=0 → 负体积=1 → 非流形=2 → 薄壳=3`，
**0 才是最严重**；`configs.js` 的 `partActionOf()` 原样透出这个 rank。
两张表方向相反，新增一个判据类别时前端不会跟着变，排序静默错位。

**修法**：`configs.js` 新增 `partActionWeight(act)`，从 `FLAG_SPEC` 派生
`maxRank+1-rank`（当前 = 4−rank），哨兵档（薄壳 4 / 未识别 8 / 健康 9）单独落 1/1/0；
`app.js` 只调函数，删掉手抄表。实测逐档等价：
`回生成端补面 4 / 本地翻法线 3 / 本地修边 2 / 正常薄壳 1 / 未识别 1 / 健康 0`。

## 三、身高带：三处阈值 + 等分标签

原先同一组分界 `0/.20/.45/.70/.85/1.01` 写在：

1. `part_peek.band_label()`（决定件的 `y_band` 与部位名）
2. `app.js` 的 `BAND_EDGES`（`bandSpan()` 数跨关节长壳覆盖几档）
3. UV 热区标签位置 `bottom:${k*20+2}%`——**按五等分排**，而真实档宽是
   20% / 25% / 25% / 15% / 16%，标签与档位错位最多 5 个百分点。

**修法**：阈值与名称提成 `rigcheck_util.BAND_EDGES` / `BAND_NAMES`，走
`toollint --write-viewer-contract` 生成件 → `configs.js` import → `app.js` 消费；
`part_peek.band_label()` 也改读同一份常量。UV 热区标签改按档位中心
`(BAND_EDGES[k]+BAND_EDGES[k+1])/2*100` 定位。
`part_peek` 分档行为逐点比对未变（0.19→脚、0.2→腿/臀、0.85→头/顶）。

## 四、闸门

`toollint/uv-mirror` 从 6 项扩到 **8 项**：新增 `BAND_EDGES` / `BAND_NAMES`
按生成件原文逐字比对；`_viewer_duplicate_guards` 同时拦 `configs.js` 里
再手抄 `BAND_EDGES` / `BAND5` 字面量数组。

上一轮新增的 `toollint/outfit-source`（主服装三处同口径）继续通过。

## 五、边界与验证

- 没改任何判据数值与运行期排序结果，只换了真源位置；`FLAG_SPEC` 五条类别不变。
- 没有动写路径：`asset.json` 仍然只有 CLI 写，viewer 保持只读。
- 验证：`node --check` 三个 JS 件通过；`py_compile` 三个 Python 件通过；
  `part_peek.band_label` 12 个边界点逐点比对一致；ES module 实测导出权重与原表逐档等价；
  `python toollint.py` → `uv-mirror 8 项一致 / flag-spec-mirror 5 条一致 / outfit-source 三处同口径`，rc=0。
- 已知边界不变：`STAGE_MIN` 是 UI 显示判据、skill 决策表才是阶段权威（209 §五）。
