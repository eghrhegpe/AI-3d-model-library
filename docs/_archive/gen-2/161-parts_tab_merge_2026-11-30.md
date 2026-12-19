# 161 · 分件预期并入变体页第五 tab（2026-11-30）

> 一句话：**分件预期并入变体页第五 tab**：阶段轴删独立分件入口（8→7），逐件表搬进变体页并共用 `_vFocus` 选择态与生成源过滤；新增 `vtab` 深链、兼容旧 `?tab=part`；顺手修无图卡片点不开 3D
> 服役：证据
> 来源：本机实跑（CDP 第五 tab PASS + 六项回归全绿）
> 状态：11-30

## 起因

用户在就地 3D 复核时提出：变体页已经能读出每件顶点/面/边界/非流形/高度带与 suspect 判据，
阶段轴再单独开一个「分件」入口属于重复建模——同一个 `partmap` 读了两遍、两套选择态、两次页头。
结论：**分件不再是独立阶段页，收敛成变体页的第五个 tab「分件预期」**。

## 落地

| 位置 | 改动 |
|---|---|
| `index.html` | 删 `#rail button[data-tab=part]` 与 `#pane-part`；变体页 `.vtabs` 加 `vTabParts`，新增 `#vViewParts`（内含原 `partAsset/partPick/partBody`）。阶段轴 8 项 → 7 项 |
| `app.js` | `PANESET` / `PAGE_META` / `STAGE_MIN` / `STAGE_CMD` / `TABFN` / 检查器阶段表统一删 `part`；`V_TABS` 4 → 5（`overview/3d/quad/data/parts`） |
| 选择态 | `_pFocus`/`_pAsset` 删除，与 `_vFocus` 合一：概览卡选中 → 3D → 分件预期看同一版；分件 tab 切 chip 反向同步概览卡高亮 |
| 生成源 | 分件 tab 与概览共用 `curGen` 过滤（159 口径）：纯 GLB 源不再拿别源逐件结果冒充 |
| URL | `?tab=part` 兼容映射到 `variant` + `vtab=parts`；新增 `vtab` 参数与快照字段。`startTabFromUrl()` 统一深链入口 |
| 契约 | `contract.json` 删 `vw-tab-part`/`vw-pane-part`，加 `vw-variant-tab-parts`/`vw-variant-parts`；`vw-part-body` 描述改为变体页内 |

### 两个坑（同轮修掉）

1. **启动 TDZ**：深链落到第五 tab 时若在同步初始化段直接调 `setVariantTab()`，会踩
   `Cannot access 'quadOn' before initialization`（`quadOn` 在模块末尾才 `let` 声明）。
   改为 `setTimeout(..., 0)` 延到同步脚本跑完再切。
2. **无图卡片点不开 3D**：旧代码 `c.querySelector('.vrender')` 让整张无 part_color 图的卡
   永远命中渲图分支。改为只认 `e.target.closest('.rendobtn')`——点卡进 3D，点按钮才渲图。
   有渲图的丛雨一直正常，无图的芳乃必现，属此前「取消独立 3D 按钮」改版的漏修。

## 验证

- `_rigcheck/tools/part/parts_tab_check.py`（CDP，1500×1150）：**PASS**
  - 阶段轴 7 项无分件、第五 tab 文案「分件预期」、独立 pane 已消失
  - 逐件表 42 行 / 4 个版本 chip、切 tab 时视口借还正常（`v3dHost` ⇄ `pane-defect`）
  - 旧深链 `?tab=part` 落到 `tab=variant&vtab=parts` 且逐件表渲染
  - 截图：`_rigcheck/reports/parts_tab_parts.png`（已出库，按 docs/219 料不进库）、`parts_tab_legacy.png`（已出库，按 docs/219 料不进库）
- 回归全绿：`viewer/viewer_contract_check.py`（99 testid / 17 快照字段）、`variant/variant_redesign_check.py`、
  `tools/gate/v3d_check.py`、`viewer/viewer_a11y_check.py`、`tools/gate/dimension_check.py`、`tools/viewer/render_registry_check.py`
- 顺手对齐两个验证脚本里早已失效的 `.btn3d` 选择器（现为点卡进 3D）。

## 边界

- 阶段语义 `S0→S1(变体)→S2–S3` 不变，只是 UI 不再给分件单开入口；台账「阶段轴语义」
  与检查器阶段表同步改为 5 项。
- `vw-part-body` / `vw-part-asset` 两个 testid 保留（DOM id 未变，只是换了父容器），
  避免外部脚本因改名断裂；契约描述已更新。
