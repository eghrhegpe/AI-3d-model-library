# 740 · 成品区定稿：绑定成品入 dist + 日记按阶段拆书（2026-12-04）

> 摘要：dist 仓从「冻结壳」改判为**成品区**——绑定成品字节、权威 `asset.json`、S4–S6 日记三者同址；资源区（assets）禁止再塞成品/状态/交付日记；8 资产日记按阶段无损拆成两本（assets 管 G0–G4、dist 管 S4–S6），互设指针，历史小节原文搬移不改写
> 服役：证据
> 来源：用户拍板（「禁止往资源区塞绑定成品」「禁止往 assets 塞状态、日记文件」「把绑定成品放入产物区域」「dist 顶层与资源区层级一致」「说明与 glb 咋处理是最难考虑的」→ AskUserQuestion 选「按阶段拆成两本」）+ 拆书实跑（`run.py selftest` 36/36、`docs_lint` 0 问题、`table` 三根 0 过期、hub `status` 8/8 认「说明.md（成品区）」）
> 状态：12-04 建，已执行

## 一、定案

1. **成品区 = `rigcheck-dist`**：每资产目录形状与资源区同层级——`<资产>/<服装>/绑定工作区（<生成线>）/` 放 .glb/.blend，`<资产>/asset.json` 是唯一权威台账，`<资产>/说明.md` 是 S4–S6 绑定验证件日记。
2. **资源区 = `rigcheck-assets`**：只留生成侧不变量（生成源、参考图、G0–G4 日记）。**禁止**：绑定成品字节、`asset.json` 状态、S4–S6 交付日记。
3. **日记同址规则**（工具侧已实现，`infrastructure/registry/status_scan.py`）：权威阶段指针认**账本旁边的说明.md**——`ledger_path` 所在目录≠资产目录时读 `<账本目录>/说明.md`，status 渲染 `说明.md（成品区）→S{n}`；未登记台账的资产（蕾娜/所长/百可花/静羽）仍读资源区日记，无回归。
4. **拆书分界线**：G2（选版/入库完成）归 assets，S4（绑骨开工）起归 dist。两本互设一行指针（TO_DIST / TO_ASSETS），任何一侧接手都一跳到达另一侧。
5. **字节交付层**：~~glb/blend 走 GitHub Release 挂回（清单进 git、字节挂 Release）尚未建立~~ **12-04 拍板改道**：绑定工程 `.blend` 直接入 dist 仓（工程源，clone 即得，`6df1f43` 17 件 62MB）；glb 等派生产物不入库防双源分歧，按需走 Release（`pack_stage.py`/`fetch.py`）。战舰/碧蓝独角兽字节已真丢的部分不受影响——无 blend 可入库的仍报 `DELIVERABLE_MISSING`。

## 二、为什么「说明与 glb」最难、以及解法

单本日记两头不讨好：往生成侧塞绑定说明，资源区读者被无关交付史污染；反之成品区读者看不到底模来源。解法是**不选边、按阶段拆**：日记的读者本来就按阶段分（生成侧 agent 只关心 G0–G4，绑定 agent 只关心 S4–S6），阶段边界即仓库边界，与 `docs/003` 状态机天然对齐。台账单源在 dist，`brief`/`status`/`table` 全从台账找日记，不找第二份。

## 三、执行记录（无损拆书）

- 8 资产 × 两本：`丛雨 35/136、小春 21/139、芳乃 88/103、芦花 55/73、莲 59/73、战舰 58/42、碧蓝 34/25、茉子 352/269`（assets/dist 行数）。
- 所有 `##` 小节按原文行号区间**逐字搬移**，只新写头部/产物表/指针；产物表用 dist 相对真路径并标注主指针。
- 历史小节里的 `绑定成品/` 落点是搬家前布局，**不改写历史**，由 dist 日记头部 LAYOUT_NOTE 自陈；docs 正文里的旧路径提及属 prose，docs_lint ⑤a 只查表格首列，不受影响。
- 验证链：`selftest` 36/36 → `docs_lint` 0 问题（原 32）→ `table` 主仓/dist/assets 三根 0 过期 → hub `status` 8/8 成品区指针、0 `STAGE_LEDGER_CONFLICT`、0 `NO_SHUOMING` → `brief` 下一步取自 dist 日记。
- 提交序（工具仓先行）：`rigcheck-tools 8092009` → `rigcheck-dist c12adc2` → `rigcheck-assets 9d7c913` → 主仓本条 + AGENTS 触发器。

## 四、遗留（如实）

- 战舰/碧蓝独角兽 `DELIVERABLE_MISSING`×2（字节真丢，待 Release 层挂回）
- 丛雨 `primary_outfit=常服` vs 主指针件住和服，标注错位待改
- docs 正文历史 `绑定成品/` 悬空提及（prose 级，LAYOUT_NOTE 口径覆盖，不做批量改写）
