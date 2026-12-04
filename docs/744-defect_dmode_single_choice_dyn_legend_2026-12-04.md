# 744 · 形变页着色三选一改单选 + 动态图例（互斥显式化）

> 一句话：形变页「显示图层」的 `tHeat`/`tComp`/`tSus` 三个复选框争同一个顶点色槽，靠 `applySurface` 的 `sus>comp>heat` 静默优先级——两个亮着只有一个生效（162 在变体页判过的骗人态）；改 **dmode 单选组**（`clay/heat/comp/sus`，`?dmode=` 承载，与变体页 `vmode` 同范式），无数据时回落 heat + 图例注明，静态 `#legend` 改**动态 `renderDefLegend()`** 按「当前着色 + 激活叠层」重画。
> 服役：现役
> 来源：用户锐评「渲染勾选项有冲突，要不要页内多 tab 分渲染」→ 锐评定调**不做多 tab**（冲突面只有 3 个开关，tab 是为 3 个开关引入一层导航，且 163 先例治「看不懂」靠显式化不靠再分层）；`docs/162` vMode 单选先例（同库同病同药）；`docs/154` 图例冗余编码原则；`docs/152` AI 操作契约（testid/URL 参数单源清单）
> 状态：12-04 建

## 一、问题（现状冲突矩阵）

形变页 10 个图层开关按真实作用分三类，**真冲突只有 1 个槽位、3 个开关**：

| 类 | 开关 | 冲突性 |
|---|---|---|
| 表面着色（争同一个顶点色槽+材质） | `tHeat` 热力 / `tComp` 连通块 / `tSus` 可疑件 | **唯一真冲突** |
| 线叠加（加法叠加） | `tWire` 线框 / `tDef` 超线 / `tSeam` 接缝 | 无冲突 |
| 姿态/材质修饰（正交） | `tXray` / `tPosed` / `tAll` / `tMesh` | 无冲突 |

旧 `applySurface()`（`app.js`）静默优先级链 `sus > comp > heat`：勾了热力+连通块，**热力复选框亮着但不生效**；勾了可疑件，另两个全被盖；数据里没 `suspect` 数组时复选框照样可勾、勾了没反应。这正是 `docs/162` 在变体页 `vMode` 单选时判过的同一个病——「互斥着色在 UI 上必须显式，两个都勾只会骗人」。

**「图文无关警告」也确认了**：`#legend`（`index.html`）旧为**静态** HTML——热力渐变条（`#bar`，纯 CSS 四档）、接缝图例、变形形态说明永远全量挂着。切到连通块/可疑件看白模时热力条就是噪音；`tSeam` 关掉后接缝图例还在。

## 二、决定：单选组 + 动态图例；否决页内多 tab

**为什么否决「着色/叠层/修饰」页内多 tab 分渲染**：

1. **冲突面只有 3 个开关**，tab 是为 3 个开关再引入一层导航（形变页已有 `dTabs` 三子页，tab 内嵌 tab）；
2. **着色态已经是 URL/快照一等公民**（变体页 `?vmode=`、208 快照字段）——单选值天然适合用参数承载，不适合藏进 tab；
3. **10 开关切 3 组后「哪些开着」跨 tab 不可见**，状态藏进 tab 反而更难理解，与用户「想看懂」的初衷相反；
4. `docs/163` 先例：治「看不懂」靠**显式化**（改名+副标题），不靠再分一层。

**为什么单选组是正解**：radio 自带互斥（勾选即排他），把「哪个生效」从**隐式优先级**变**显式选择**；`clay` 素模兜底（与旧三框全不勾走 `matClay` 灰观感一致，不引入新默认态）；`comp/sus` 本读数无逐顶点数据（`compAttr/susAttr` 为 null）时 **radio 灰 + `effDMode()` 回落 heat + 图例注「已回落」**——「选了没反应」仍是骗人，回落+说明比单纯灰牌更省交互。

## 三、改动清单（全部在 `_rigcheck/`）

| 文件 | 改动 |
|---|---|
| `defect_viewer/index.html` | 着色三 checkbox（`tHeat/tComp/tSus`）删掉，换 `input[name="dmode"]` 单选组（radiogroup，4 个 radio + testid `vw-dmode-*`）；静态 `#legend` 内联文字换成 `#defLegend` 动态容器（testid `vw-defect-legend`），热力标尺 `#bar` 保留但改由 JS 按 heat 态显隐 |
| `defect_viewer/js/util.js` | `TOGGLE_IDS` 缩员去掉 `tHeat/tComp/tSus`（剩 7 个真复选框）；新增 `D_MODES` 着色值全集（纯数据无状态，与 TOGGLE_IDS 同址） |
| `defect_viewer/app.js` | ① import `D_MODES`；② 新增 `dmode` 状态 + `setDMode()`（单源 setter，radio 同步 + `applySurface` + `renderDefLegend` + `syncUrl`）+ `effDMode()`（回落逻辑）；③ `applySurface` 形变页分支改按 `effDMode()` 分发 attr/material；④ 旧 `$('tHeat')/$('tComp')/$('tSus')` 的 `onchange` 与两处 `.disabled` 换成 `input[name="dmode"]` radio；⑤ 新增 `renderDefLegend()`（动态图例：着色行随 eff、`#bar` 仅 heat 显、叠层行随 `tDef/tSeam/tPosed`、回落态注「已回落」）；⑥ 图例挂钩：`setDMode` / `applyToggles` 尾 / `tDef·tSeam·tPosed` 的 `onchange`；⑦ `STAGE_LAYERS.variant` 预设去掉 `tComp/tSus`（着色改走 vMode/dmode，预设只管 `tMesh`）；⑧ URL 写 `?dmode=`（默认 `clay` 不写省一截）+ `restoreUrlState` 读回；⑨ 快照加 `dmode` 字段（含回落态，脚本能区分「真热力」与「comp 无数据被迫回落」） |
| `defect_viewer/contract.json` | 删 `vw-layer-heat/comp/suspect` 三 testid；加 `vw-dmode-group/clay/heat/comp/sus` + `vw-defect-legend`；`url_params` 加 `dmode`、改 `off` 描述（只剩 7 复选框）；`js_api.snapshot_fields` 加 `dmode` |
| `viewer_contract_check.py` | `?off=` 深链由 `off=tHeat` 改 `off=tWire`；断言 `layers.tHeat` 改 `layers.tWire`（`tHeat` 已退出 layers 字典） |

## 四、语义保持

- **线叠加 7 个复选框不动**（`tWire/tDef/tSeam/tXray/tPosed/tAll/tMesh` 仍进 `?off=` 快照与 `layers`）——它们的加法组合价值保留；
- **变体页 `vMode` 单选完全不受影响**（744 只动形变页，`curTab === 'variant'` 分支原样）；
- **深链 `?tab=` 直达语义不变**；灰态/回落是着色态内部事，不碰门控；
- `#bar` 热力四档渐变条仍由 CSS 画，JS 只按 `effDMode()==='heat'` 控制显隐——判据仍走 `SEV_HEX`/`STOPS`（configs.js 单源，未手抄第五色）。

## 五、验证

- `node --check app.js` / `js/util.js`：ESM 语法过；
- `run.py doctor .`：`viewer_js_syntax`（10 源 0 失败）/ `viewer_ai_contract`（静态 173·动态 49·URL 参数 12·快照字段 31 全对账）/ `viewer_a11y_contract`（ARIA/CSS/键盘对齐）全绿；
- 残留红项（与本次无关，既有）：`toollint` 红在 `glb_export` 未挂工具索引 + `status_scan.py` 死兜底（R15 存量），`status` 红在跨机交付缺盘。

## 六、没做与理由

- **没给着色做「预设一键组合」**：单选 + 叠层复选已把组合空间表达清楚，再叠预设层是第三套状态，收益不抵成本（163 同款教训：不靠再分层）。
- **没把 `tXray` 并进图例行**：它是材质透明度修饰（改 `matClay/matHeat.opacity`），不是颜色编码，进图例会误导「有个 X 光图层在画」；图例只列真正做颜色/形状编码的着色与叠加。
- **回落选 heat 不是 clay**：`comp/sus` 无数据说明「逐顶点分类读不出来」，回落热力仍能看到形变严重度（本读数必有 `severity`），比退回素模灰更有信息；图例显式注「已回落」防误读。
