# 1000 · 控制台「选版图表」：把判优结论从对话搬回 GUI，但不新增指标

> 一句话：**控制台选版图表**：把「哪版更好」从对话搬回 GUI——`variant/variant_select.py` 从已落 parts 读数聚合 `_selection.json`，viewer 只画候选基准版与五项读数；不新增指标、不说最优
> 服役：证据
> 来源：工具+前端实跑（717 口径）
> 状态：12-01 建

日期：2026-12-01　前置：`141` §三.1（viewer 不算指标）· `155` §一.2（只画不判）· `717`（基准版五要素）· `119` §五.2（拓扑级比焊接健康）

## 一、问题与结论

用户质疑：GUI 的变体页只给数据表，「哪版更好」还得问 AI，而 AI 在对话里画的图表并不在 GUI 里。
结论：**把选版线索做成 GUI 图表，但判优不在前端算**——`variant/variant_select.py` 从已落盘的 `part_peek` 读数
聚合成 `reports/part/<资产>/_selection.json`，viewer 原样读取并画图。图表给「候选基准版 + 五项读数 + 名次」，
不给质量分、不说「最优」，这是 `717` 的基准版口径。

为什么不直接写个评分公式：`141` / `155` 红线要求 viewer 只呈现探针读数，页面现算权重 = 新指标；
`155` §四也写明「若要公式化评分需先改 `part/part_peek.py` 落盘新读数」。本轮选择**不引入新指标**，
只把既有读数按 `119` §五.2 的焊接健康次序排成同批候选。

## 二、落盘契约

`python _rigcheck\variant/variant_scan.py --asset <资产> [--force]` 在原有 parts/diffs/uv 之外多落一份：

```
_rigcheck/reports/part/<资产>/_selection.json
{
  "schema": 1, "asset": "...", "level": "topology",
  "metrics": [{key,label,lower_better}, ...],        // 五项：可疑件/非流形/绕向/焊后块/边界边
  "order": ["nonmanifold","flip","n_suspect","components"],
  "tie_break": ["boundary","name"],
  "caveat": "同批互比…碎≠碎…基准版非最终/非最优（717）",
  "variants": [{name, group, source, metrics, rank, is_baseline,
                registered_baseline, pointer_matches, basis}, ...]
}
```

- **数据真源**：`reports/part/<资产>/*_parts.json`（`part_peek.analyze` 已落），按生成源 `group` 分组，跨源不混排。
- **次序**：非流形 → 绕向 → 碎裂率（可疑件）→ 焊后块 → 边界边 → 文件名。取 `119` §五.2 的焊接健康顺序；
  `717` §四的四项全低时同结论。2026-12-01 `part_peek` 收紧 suspect（开壳薄片不再算可疑）后，
  私服 v1 可疑件 10 < v4 的 11，但非流形 908 > 622、绕向 186 > 28——若仍以可疑件为首键，
  1 件之差就会翻盘。所以非流形为主序；这是**展示排序，不改任何判据**。
- **指针核对**：读 `asset.json.files.gen_fbx/gen_obj` 的 stem，与读数候选不同则 `pointer_matches=false`，
  GUI 显示黄色提示但**不静默改指针**（`717`：替换基准版要同步改 `asset.json`）。
- **可复核**：`python _rigcheck\variant/variant_select.py --asset <资产>`（只打印，不落盘）；`--write` 落盘。
  `variant/variant_scan.py` 每次扫描都覆写 `_selection.json`，无需额外缓存失效判断。

## 三、GUI 改动

- 后端 `viewer_serve._partmap()` 把 `_selection.json` 原样塞进 `selection` 字段透传（前端零计算）。
- 前端 `app.js renderVariantSelection()` 渲染到变体页「数据」tab 的 `#variantSelection`：
  候选基准版 + 指针一致性提示 + 五项横向条（条长按本批最大值归一，**仅展示映射**）+ 口径注记 + 复核命令。
  按当前生成源过滤，与卡片/矩阵同源；新 testid 登记 `contract.json`。
- 措辞固定「候选基准版」；`717` 五要素里的「留局部重绘出口」在图表脚注的 `caveat` 里给指针。

## 四、验证与分叉记录

- 芳乃实跑：`variant/variant_select.py --asset 千恋万花-朝武芳乃` → 居家服 tripo 候选 v4（可疑 8 / 非流形 856 /
  绕向 84 / 焊后块 31 / 边界 2289）；私服候选 v4，`pointer_matches=true`（与 `asset.json.gen_version=v4` 一致）。
- **注意口径分叉**：早期对话里的「非流形 269 / 绕向 42」来自 `genintake` 的体检器；本图表只读
  `part_peek` 的逐件聚合（856 / 84）。两者同批同排序结论，但数字不可混引——查数先看来源。
- 真浏览器：`python _rigcheck\variant/variant_selection_check.py` → 20 行（5 指标 × 4 版）、候选 v4、无 `__vlog` 错误，
  截图 `reports/variant_selection_check.png`（已出库，按 docs/219 料不进库）。首次导航偶发 readiness 竞态，脚本重试 3 次。
- 静态闸门：`run.py doctor .` 的 `viewer_ai_contract` / `viewer_a11y_contract` / `viewer_js_syntax` 全绿；
  `node --check app.js` 通过。

## 五、边界

- 不新增质量分、不新增探针判据、不改 `FLAG_SPEC` / `suspect` 算法；任何「总分」都得另立读数与回归。
- 混元单版源只有 1 个变体，排序无意义，GUI 仍显示但不应据此说「最优」。
- 本图表解决「GUI 里没有结论」，不解决「结论是否适合跨资产外推」——`717` 明确不对其他资产外推。
- 与 `docs/716` 的状态词规范一致：目录/文件名仍不得出现「最优/最终」。

## 六、补记：数据表回归「纯表格」（2026-12-01 晚）

用户反馈：数据表 tab 堆了「一个不是数据表的东西」——`152` 的「下一步建议」把每版前 8 件铺成圆点文字列表，
同一份 `part_peek` 读数在「分件预期」tab 已有正经表格（件号 / 处置 / 顶点 / 面 / 拓扑 / 边界 / 非流形 / 绕向 /
高度带 / 跨度 / 标记），文字版既重复又挤占矩阵，观感远差于逐件页。

- **定位**：`app.js renderVariantAdvice()` 由 `renderVariantDiff()` 调进 `#vViewData`（`#variantDiff` 尾部），
  与 `docs/152` 的旧布局一脉相承；`docs/164` 已明定「数据表=矩阵、分件预期=逐件体检」，两者职责重叠。
- **修正**：数据表只保留每版一句结论（可疑件数 + 处置类别计数 + 是否命中回生成端补面），
  删掉 8 行圆点列表；加「📋 去分件预期看逐件处置清单 ↗」按钮，`btnAdviceToParts` 点击 → `setVariantTab('parts')`。
  **不新增指标**，排序与判据仍全部来自 `part_peek` / `docs/707`；逐件页表格不动。
- **复核**：`node --check app.js` 通过；`variant/variant_redesign_check.py` PASS；
  真浏览器（私服 gen）实测 `bulletCount=0`、按钮存在、点击后 `vViewParts.hidden=false` 且逐件表 42 行；
  截图 `_rigcheck/reports/variant_data_compact_check.png`（已出库，按 docs/219 料不进库；点击后落在分件预期页，可见表格与分色图）。
- **边界**：局部重绘候选卡（带红绿框正视图）仍留数据表——那是 `docs/1000` / `162` 明确的人工确认入口，
  不是逐件表的副本；「下一步建议」标题保留（`variant/variant_redesign_check.py` 的 `advice` 断言读它）。

## 七、可疑件计数的唯一真源（2026-12-01 晚，R28-F8/F9）

**页面上所有「可疑几件 / 按处置分几件」的数字，唯一真源 = part_peek `*_parts.json`。**
`obj_three` 的 `*_three.json` 只是它的显示派生快照（`tools/part/obj_three.py:71` 自称「part_peek 的 suspect/parts
作权威口径」），允许落后于判据重跑——`docs/709` 明定 `vol_na` 不进 suspect，旧 three.json 仍会带旧
负体积标记。3D 分色/点选走 three.json 的几何同源数组，宏观计数必须回读 parts.json。

- 旧缓存键只看源 OBJ mtime + `facing`（`viewer/viewer_serve.py` 旧 876-881）：判据重跑、OBJ 未动 →
  three.json 继续端着旧 suspect。实测 24 组活跃变体中 12 组 suspect 数不等（百可花 v3 23 vs 67、
  静羽 v2 8 vs 29、丛雨 v1 12 vs 16），parts.json 新 4~12h。
- **修法**：缓存键并入对应 parts.json 的 mtime；指导栏宏观计数改读 partmap → parts.json；
  `toollint/three-cache-fresh` 闸拦「three.json 落后 parts.json」。旧平铺 `*_three.json`
  （如 `朝武芳乃-v1_three.json`，25 可疑）已不是页面取数键，见 R28-F10，勿按 basename 取数。
