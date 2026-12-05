# 服饰改名之后：两条浏览器检查为什么整段判红

> 一句话：数据侧把 `和服→私服 / 校服→制服 / 居家服→寝間着 / 神刀服→刀服` 改完之后，`dimension_check` 与 `render_registry_check` 的九条判据里有一半变红——**红的是判据不是功能**。写死服装名、默认 3s 超时、算完就丢的死判据、`url=None` 直接崩，四处都属「数据一变就误报」的同一类病。
> 服役：证据
> 来源：本机实测（改名后磁盘/status 实况 + 两条检查实跑 + 197 条回归）
> 状态：现役

## 一、触发：改名是真的，快照曾被我改回旧名

磁盘与账仓不一致的账先记在这里：

| 位置 | 丛雨 | 小春 / 芦花 |
|---|---|---|
| `rigcheck-dist/千恋万花-丛雨/` | `刀服 制服 寝間着 私服`（+`设定集`） | — |
| `_rigcheck/reports/status.json`（重跑后） | `常服 私服 制服 寝間着 刀服` | `和服 → 私服` |

12 件资产里 3 件服装名变化。中途我为了「清探针污染」执行过一次 `git checkout -- status.json`，把正确的新快照退回了旧快照——**这是我自己造的回归**，重跑 `run.py status .` 才恢复。教训：账仓的脏改动先看 diff 语义，别一律当污染回滚。

## 二、四条病，逐个说

### ① 写死服装名（真会挂）

`dimension_check.py` 在 DOM 里 `o.value='和服'`，再断言角标含「和服」、参考图 rels 全含「和服」、深链 `?outfit=和服`；`render_registry_check.py` 深链同样写死。改名后这些服装在数据里根本不存在，检查必红。

改法：**一律从 `/api/status` 派生**。

- `dimension_check`：先读页面上 `outfitSel` 的**实际值**（改名后首屏直接落在 `私服`，不是清单首位的 `常服`），再按这个值过滤 `gen_names`；目标服装取「与当前不同、有 art、且 art 落在自己同名目录下」的第一套——最后这条「自证」很关键：过渡期 `常服` 的 art 仍指向 `私服/`，拿它当目标会让「不得串味」判成假红。
- `render_registry_check`：取「有登记立绘」的第一套服装拼深链；一套都没有时直接 `FAIL` 并给理由，而不是带着空名字去请求。

### ② `force=1` 撞上默认 3s 超时（一直存在，只是没人踩）

`cdp_harness.http_json(url, timeout=3)`，而 `/api/status?force=1` 会**同步**重跑 `run.py status`，本数据量实测 11.4s。两条检查的第一句就是这个请求，于是必然 `TimeoutError`——我一开始误判成端口被占，清了三次端口才定位到超时。

改法：两处调用显式 `timeout=120`。

### ③ `v_ok` 算完就丢（死判据）

`dimension_check` 的 `variant_filter` 判据算出来了，但 `verdict = all([...])` 里没有它——变体过滤真挂了，verdict 照样 PASS。顺带这条判据本身也不稳：它断言 `.guide` 文案里含「生成源」「登记」，而 Blender 缺失时那段 guide 被环境告警顶掉（实测 `note = "⚠ Blender 未找到…"`），**测的是环境不是过滤**。

改法：判据说结构性事实——两源各自有卡片、且卡片集合随生成源变化（`sorted(names)` 不同）；`v_ok` 接回 verdict。

### ④ `cover["url"] is None` 直接崩

`render_registry_check` 的 `cover_matches_registry` 写的是 `hero["mainSrc"].endswith(cover["url"])`；登记里 cover 存在但图不存在时 `url=None` → `TypeError`，连 `checks` 都出不来，只剩 traceback。

改法：`cover_url = (cover or {}).get("url")`，判据加 `cover_url and`，并在输出里分开报 `coverRegistered` / `coverAvailable`——「登记了但图没有」和「压根没登记」是两种病，别糊成一个 False。

## 三、验收

- `dimension_check` 实跑 **PASS**，九条全绿：`multi_outfit / single_gen_hidden / switch_basis / refimg_no_cross / landscape_ratio / deeplink / ledger_stable / multi_gen / variant_filter`，切换路径 `私服 · 设计基准 → 制服 · 设计基准`。
- `render_registry_check` 不再崩，产出结构化 FAIL：`renders_api ✓ / basis_is_art ✓ / no_js_errors ✓`，`cover_is_3d ✗ / cover_matches_registry ✗ / ledger_follows ✗`，`coverRegistered=true / coverAvailable=false`。**这三条是真数据缺口**：全仓 `find -name '*_p_front.png'` 命中 0，只有 `_p_meta.json`，且本机 Blender 未找到 → 3D 分色封面暂无来源，hero 回落 2D 立绘。留红，不掩盖。
- 回归 **195 → 197**：新增 `TestOutfitLiteralFree` 两条——①两条检查的**字符串字面量**里不得出现四个旧服装名（注释里提旧名属史料，不算）；②`force=1` 的 `http_json` 必须显式给 `timeout=`。

## 四、下一步

- `_p_front.png` 缺 12 件资产的封面：要么装 Blender 重渲，要么把分色图纳入成品仓（当前 `.gitignore` 把 `_rigcheck/` 整段忽略，`_parts` 只剩 meta）。
- 旧名残留在**读数档案**里：`docs/1010 §五` 的改名范围是资产区 + 成品区 + `asset.json` 指针（14 个目录），没覆盖 `_rigcheck/reports/part/<资产>/<旧名>_parts.json`；而变体页正是按这些文件名建档，所以小春卡片仍显示「鞍马小春-和服」（全树 66 个含旧名的文件，全在 `reports/` 下）。要么把读数档案一起改名，要么在 UI 上标注「旧名档案」——属数据侧收尾，不阻塞本次修复。
- `run.py check --list` 还没标出「需要位置参数」的 `head-split` / `e1-gate`，直接 `check head-split` 会吃 argparse usage。
