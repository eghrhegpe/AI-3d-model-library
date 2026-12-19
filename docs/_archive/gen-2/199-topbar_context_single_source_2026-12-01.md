# 199 · 顶栏上下文单一化 + 自相矛盾黄条修复

> 一句话：顶栏资产上下文单一化 + 判定认读数内部 src_name 而非 json 文件名，只做减法
> 服役：证据
> 来源：本机实跑
> 状态：—

**2026-12-01 定。** 用户锐评形变页「信息叠太多、是来看模型问题还是看负面信息」，
列出三处：橙色「超标带限制 · S4」、服装/生成源在页头而非顶栏、混元源「多几个弹窗」。
本文记录根因（含一处归因错位）、修复与浏览器证据。

## 一、三处现象的根因

| 用户观察 | 真相 |
|---|---|
| 橙色「超标带限制 · S4」没指导作用 | **用户锐评成立**：`PASS_WITH_LIMITS` 确实有机读定义（过闸门但有 `known_limits`，`003`/`017`），但**全库 8/8 件已绑定资产都是这个状态**（`AGENTS.md` 出库清单），AI 侧技能文档零处引用它、从不据此判坏——它没有区分度也没有行为指导作用，常驻橙灯只会吓唬萌新。同一信息还写了三遍（顶栏徽章、资产下拉后缀、底部状态栏）。**R2 结论：顶栏徽章整个移除**，不再辩解「留一处足够」 |
| 服装/居家服/生成源在页头 | `docs/197` 上一轮按用户「不知道在看哪套衣服」的抱怨加了**顶栏**服装徽标，但页头 `#dimPick` 那份没撤，出现双份归属选择器 |
| 混元源「多几个弹窗」 | **归因错位**：黄条走的是绑定件 defect 归属判定（`defect_fangnai_sym.json` vs 指针 GLB），与当前选中的生成源（混元/tripo）无关。真正问题是它是 **bug**：判定读 json 文件名 `fangnai_sym`（截断 `_animated`），展示读读数内部 `src_name = fangnai_sym_animated.glb`，渲成「来自 X，不是指针件 X」——**两端同一个名字** |

根因一句话：**同一事实在多处、以不同字段重复表达**，要么冗余（状态/服装），要么字段不同源导致自相矛盾（黄条）。

## 二、修复

| 文件 | 改动 |
|---|---|
| `_rigcheck/defect_viewer/app.js` | `matchAssetDefect()` 与 `srcNoteFor()` 判 `exact` 改为**认读数内部 `src_name`**（后端 `defect_meta` 已透出，是权威字段），json 文件名只作兜底；资产下拉 option 去掉状态后缀；`updateAssetStatus()` 整个删除（R2）；`renderDimPicker()` 单套服装常驻显示；`bindDimPicker()` 删对已移除的 `topOutfitSel` 的绑定 |
| `_rigcheck/defect_viewer/index.html` | `#dimPick`（服装/生成源）从页头 `#pageHeader` 移入顶栏 `#topbar`；删 `topOutfitWrap`/`topOutfitSel`（197 的顶栏徽标，功能并入 `#dimPick`）；**删 `assetStatus` 徽章（R2）**。所有 `vw-dim-picker`/`vw-outfit-select`/`vw-gen-select` testid 原样保留 |
| `_rigcheck/defect_viewer/viewer.css` | `#dimPick` 沿用 197 顶栏高对比徽标样式；`#topOutfitWrap`/`#topOutfitSel` 旧样式删除；`.status-badge` 样式保留（概览页 hero 卡仍用，非顶栏） |
| `_rigcheck/defect_viewer/contract.json` | 删 `vw-top-outfit-wrap`/`vw-top-outfit-select` 两条（DOM 已无声明点）；删 `vw-asset-status`（R2）；`vw-dim-picker` 描述改为顶栏资产上下文 |

关键决策：

- **只做减法，不新增指标**。黄条修复是让判定认对字段（`src_name`），不是放宽阈值——`exact` 只在读数自报的源件与指针 stem 真正相同时成立，仍守「文件名不等于指针、宁空勿错」。
- **testid 不删则已、删则连带契约同步**。移动的 id 保留原 testid，故 `viewer_ai_contract` 零漂移；删除的 `topOutfit*`/`vw-asset-status` 连带契约一起删，避免清单漂移红灯。
- **顶栏合并后 1600px 宽即可正常显示**，不需要用户提到的 1980 分辨率。
- **R2 顶栏再减一项**：用户追评顶栏已有「5 个资产栏 + 1 个进度栏」，不该再塞一个「除了过闸门啥也没用」的徽章。首轮「状态是真判据，留一处即可」的辩护**撤回**——判据归判据（数据层 `asset.json` 不动），但它是面向机读/交付的全局状态，不该常驻在面向浏览的形变页顶栏。移除后顶栏只剩：品牌 / 资产 / 服装 / 生成源 / 阶段指针 / 刷新。

## 三、证据（浏览器实测，2026-12-01）

起点：`?asset=千恋万花-朝武芳乃&tab=defect`，1600×900。

- `dimPick.closest('#topbar')` → `in-topbar`；服装/生成源下拉值分别 `校服` / `校服·tripo3d-p2`；
- 资产下拉 option 文本 → `千恋万花-朝武芳乃`（无状态后缀）；R1 状态徽章曾为唯一一处，**R2 已整个移除**（`#assetStatus` 不存在、`vw-asset-status` 契约条目亦删）；
- `dWarn.hidden = true`、innerText 空——自相矛盾黄条消失；
- `vw-defect-srcnote` → `指针件精确匹配`（原为「非指针件，先核对版本」）；
- 页头仅剩「形变定位」标题与副标题；
- `node --check app.js` 通过；`run.py doctor .` **全绿**（含 `viewer_ai_contract` / `viewer_a11y_contract`）。

## 四、边界与后续

- 状态语义未动：`PASS_WITH_LIMITS` 仍是 `asset.json`/概览页 hero 卡里的交付判据；R2 删的是**畸形显示位置**（形变页顶栏常驻橙灯），不是数据、也不是交付判据本身。
- 别再把「状态是真判据」当成 UI 常驻的理由：判据不等于提示。全库清一色状态 + AI 侧零引用 = 对浏览者零信息量、且制造「白模不佳」错觉。
- **R3 修复 HTML 注释泄漏**：R2 编辑时把 `<!-- 198：… -->` 提前闭合，原注释第二行「两套 testid 都保留… -->」裸露成顶栏可见文本。用户截图发现。**`run.py doctor` 的静态闸门（JS 语法 / testid 契约 / a11y）查不到这类未闭合注释泄漏**——必须靠真浏览器截图或 `topbar.innerText` 断言才能发现；改 `index.html` 注释块后务必人工核对闭合。
- `docs/197` 的「顶栏服装徽标」设计意图（常驻、单套也可见）被 `198` 合并进 `#dimPick`，该文件是历史决策留档，不回改。
- 并行任务的 `configs.js`/`.gitignore`/`run.py`/`glb/glb_uv_overlap_peek.py`/`diagnostics/experiment/hy31_bind_lab.py`/`reports/status.json` 改动与本轮无关，未纳入本次提交。
