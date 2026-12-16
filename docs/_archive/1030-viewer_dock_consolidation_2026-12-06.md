# 3D 控制上浮：白模/形变左栏瘦身（2026-12-06）
> 一句话：形变与白模的 3D 页不再把「着色 / 图层 / 图例 / 视角」全塞进左栏；着色常驻视口右上角，图层与图例进抽屉，左栏只留对象、对照和姿态；姿态列表带名称/主骨筛选与只看超线，dock 支持 Esc/点外收起。
> 服役：现役
> 来源：用户「形变页左栏内容巨多，拆了好几个 tab 都不顶用」
> 状态：已落地（工具仓未推送）；没有新增 tab

## 一、为什么拆 tab 不顶用

形变页的三个 tab（概览 / 3D 定位 / 读数表）切的是**数据视图**，不是左栏控件。只要进 3D 定位，250px 的左栏就同时背着：

- 姿态序列（唯一需要长滚的列表）
- 显示图层（基础显示 + 着色四选一 + 缺陷叠加 + 高级修饰）
- 颜色与判读图例（随着色动态重画）

列表要高度，控件也要高度，最后互相挤。白模页同构：262px 左栏里同时有摘要、实渲对照、多版拼图、诊断模式、图例、显示开关、视角和诊断提示。问题不是 tab 数量，是**控件与列表争同一列**。

## 二、统一后的形态

两页采用同一套「左栏 + 右上检查器」：

| 位置 | 白模 3D | 形变 3D |
|---|---|---|
| 左栏 | 版本摘要 / 单版实渲对照 / 多版横评 / 诊断提示 | 姿态序列（占满剩余高度） |
| 右上常驻 | 五档着色（素模/连通块/可疑块/判据分色/高度带） | 四档着色（素模/热力/连通块/可疑块） |
| 抽屉（默认收起） | 颜色与判读图例；显示与视角 | 显示图层；颜色与判读图例 |
| 操作顺序 | 着色 → 叠加 → 图例 | 着色 → 叠加 → 图例 |

关键约束：dock 是 `#viewport` 的**兄弟节点**，不是它的子节点。视口被 UV/动作页借走时，dock 留在原页并随 tab 隐藏，不会跟着搬到别的流程。

## 三、实现

- 形变：`#dDock` 放进 `#dViewStage`，与 `#panel`、`#viewport` 平级；CSS `position:absolute; top:12px; right:12px`。
- 白模：`#vDock` 放进 `#v3dHost`，与 `#vPanel` 平级；`#v3dHost` 补 `position:relative`。
- 共用 `wire3DDock(btnId, bodyId)`：默认收起，按钮维护 `aria-expanded` 与「图层 / 图例 ▾/▴」文案。
- 所有既有 id / `data-testid` / `name="dmode"` / 键盘绑定原样保留，只改父容器；新增 `vw-defect-dock`、`vw-variant-dock` 两枚契约项。
- 窄屏（≤920px）左栏 250→210、dock 250→190，避免挤掉视口。

## 四、实测（1500×1150，chromium headless）

- 形变 3D：左栏 250×943，姿态列表 916 高（此前被图层/图例压掉大半）；dock 收起 250×71，展开 250×415。
- 白模 3D：左栏 262×883；dock 收起 250×103（五档着色 3+2 两行），展开 250×420。
- 收起/展开按钮的 `aria-expanded` 分别为 false/true，抽屉 `hidden` 同步；着色 radio 与按钮 `.on` 仍由 `setDMode`/`setVMode` 驱动。
- 截图：`/tmp/defect_dock_closed.png`、`/tmp/defect_dock_open.png`、`/tmp/variant_dock.png`、`/tmp/variant_dock_open.png`（临时验证图，可能被清理）。

## 五、追加：姿态筛选与 dock 收起（同日）

左栏腾出来后，形变姿态仍有 438 行；只靠滚，最坏的那几条之外很难找特定姿态。补两件：

- 列表头加 `名称/主骨` 搜索 + `只看超线`；计数改成「筛选后 / 总数」，空态分开「暂无姿态读数」与「没有匹配」。
- 匹配逻辑收进 `pose_rows.poseMatches(hay, over, q, overOnly)`：overOnly 优先、大小写不敏感、空查询放行；`pose_rows.test.mjs` 从 16 条加到 24 条。
- 顺手修了测试计数口径：`pose_rows.test.mjs` 原来收尾是英文 `OK — N passed`，`viewer_js_tests` 的正则只认「N 通过 / M 失败」，这 24 条一直在跑但没被计数。改成中文收尾后，闸门从 58 项变 82 项，覆盖不再少报。
- 两个 dock 都支持 Esc 关闭并回焦按钮、点 dock 外部收起；避免展开后挡住模型还得回去找按钮。

## 六、模式组统一：两边都是原生 radio（同日）

- 白模 `#vModes` 从 5 个 `button + aria-pressed` 改成 `role="radiogroup"` + `input[type="radio"]`，与形变 `#dmode` 共用 `.dmode` 的样式和键盘语义；视觉仍是 pill，行为不再两套。
- `setVMode` 只写 `checked` 与 `label.on`，不再维护 `aria-pressed`；点 label、方向键切换都交给浏览器原生 radio。
- 修深链：`?vmode=flags` 原先会被 `openVariant3D` 的「按页归位」覆盖成 `sus`；现在 `startTabFromUrl` 同时写回 `_vModeByStage.variant`，深链着色与界面都留在 `flags`。
- 顺手修 `#vCompareBtn`：它借了 `.vmode` 类，但 `.vmode` 的样式只在 `.seg-modes` 父级下生效，实际一直是浏览器白底按钮；补了独立按钮样式。
- 实测：点「连通块」→ `checked=comp`、URL `vmode=comp`；焦点在 comp 按 ArrowRight → `sus`；`?vmode=flags` 进入 → `checked=flags`、URL 保留 `flags`。

## 七、形变子页也进 URL（同日）

最后一处状态缺口：形变页三 tab（概览/3D 定位/读数表）此前只改内存 `dTab`，刷新或把链接发给别人会回到概览。

- `syncUrl` 新增 `dtab`：`curTab==='defect' && dTab!=='overview'` 时写入，否则删除；概览仍是默认值，不把 URL 撑长。
- `startTabFromUrl` 读 `dtab` 并用 `D_TAB_BY_KEY` 白名单校验，未知值回落概览。
- `setDefectTab` 在 `_dReady` 之后调用 `syncUrl()`：点 tab、从概览排行点行、从动作页跳回，都会把当前子页同步进 URL；初始化阶段不写，避免默认概览覆盖深链。
- `__V.snapshot()` 补 `dtab`（非形变页为 null），与 `vtab`/`utab` 同口径；AI 契约 URL 参数 14→15、快照字段 34→35。
- 实测：`?tab=defect&dtab=3d` 进入即 3D 面板可见、快照 `dtab=3d`；点「读数表」→ URL `dtab=table`；带 `dtab=table` 刷新仍在读数表；点回概览 → URL 删除 `dtab`。

## 八、UV 就地 3D 模式组也收成 radio（同日）

白模与形变都统一后，UV 判读页的 3D 工具条还留着两个 `button`（素模 / UV 密度），是最后一套「按钮 + `.on`」状态机。

- `index.html`：两个按钮改成 `role="radiogroup"` 内的原生 `input[type="radio"][name="uv3dMode"]`；`id` / `data-testid` 留在 `label` 上，测试与脚本入口不变。
- `setVMode` 同步 `input[name="uv3dMode"]` 的 `checked` 与 label `.on`，与白模 `vMode`、形变 `dmode` 同一套状态口径；UV 预览打开时仍由 `setVMode('uvdensity')` 点亮。
- `wireUV3DControls` 只保留「收起」，模式切换改挂 radio `onchange`；不再给 label 挂 `onclick`，避免一次点击走两遍 `setVMode`。
- CSS 新增 `.uv3d-modes` 小胶囊样式，保持工具条高度不变。
- 实测：借 UV 阶段（面积预览）时 `setVMode('clay')` → `input[value=clay]` 选中、`#uv3dClay.on`；点击 `#uv3dDensity` label → 选中切到 `uvdensity`、`.on` 跟随。

## 九、UV 密度预览入口：`registered` 过滤是误判（同日）

上一轮把入口打不开归到「资产没登记」，继续查后真正原因是候选筛选多了一道 `registered`：

- `partmap.variants` 里明明有 `寝衣装/…/智能UV/朝武芳乃-居家服-v4_副本.obj`、`私服/…/智能UV/朝武芳乃-私服-v4-uv.obj`，但它们的 `registered=false`——`registered` 只表示有没有 `_parts.json` 分件读数，不代表 OBJ 不可画。
- `openUVDensityPreview` 先 `filter(v => v.registered && !v.broken)`，把这些智能 UV 件全部排掉，后面自然找不到 `uvObj`，函数静默 `return`，按钮点了没反应。
- 改为只要求「未损坏的 OBJ」，不要求分件读数；`registered` 仍留给变体页/分件表，不再当 3D 预览的前置条件。
- 候选选择抽成 `js/uv_preview.js` 的 `pickUvPreviewVariant(variants, outfit, genDir)`：先按生成源、再按服装收窄；服装无匹配时退回该生成源，不跨归属借件；优先级为 `智能UV/` 目录 > 路径段含 uv > 文件名含 uv。
- 失败不再静默：无资产 / 变体清单失败 / 无 OBJ / 无智能 UV 件 / 3D 读数加载失败 / 视口被占用，分别给 toast。
- 新增 `js/uv_preview.test.mjs` 8 条断言，锁住「registered=false 仍可选」「不跨生成源/服装借件」「智能UV 优先」「损坏/GLB 排除」。
- 实测：朝武芳乃判读页点「3D 密度预览」→ `#uv3dHost` 打开，标题 `朝武芳乃-私服-v4-uv`，`29,807 面 · 40,117 vt`，`uvdensity` 选中；方向键从 UV 密度切到素模、点击再切回，`.on` 与 `checked` 同步。

## 十、动作页 3D 模式组收成 radio（同日）

动作页就地 3D 的「热力 / 素模」是最后两个 `button + .on`，与形变 `dmode` 共用 `setDMode`，但控件语义仍是按钮。

- `index.html`：两个按钮改成 `role="radiogroup"` 内的 `input[type="radio"][name="anim3dMode"]`；`id` / `data-testid` 留在 `label` 上。
- `setDMode` 同步 `anim3dMode` 的 `checked` 与 label `.on`，与形变页 `dmode` 同一状态；`openAnim3D` 的 `setDMode('heat')` 仍自动点亮「热力」。
- `wireUV3DControls` 只保留「收起」，模式切换改挂 radio `onchange`。
- 实测：动作页手动打开 `#anim3dHost` 后点「素模」→ `checked=clay`、素模 `.on`；焦点在素模按 ArrowLeft → `checked=heat`、热力 `.on`。

## 十一、左栏收起 / 展开（同日）

左栏控件上浮后内容少了，但 250–262px 仍一直占着；看模型细节时没必要陪跑。

- 白模 `#vDock`、形变 `#dDock` 各加一枚「收起左栏 ⟨ / 展开左栏 ⟩」按钮，`aria-pressed` 与文案同步；`aria-controls` 指向 `vPanel` / `panel`。
- 收起用 host class（`#v3dHost.d3d-folded`、`#dViewStage.d3d-folded`）控制 `display:none`，不用 `panel.hidden`——`#panel`/`.vpanel` 的 `display:flex` 会压过 UA 的 `[hidden]`。
- 两页共用 `wire3DFold(btnId, hostId)`，不新增 tab、不改变 dock 默认收起行为。
- 实测 1500×1150：白模左栏 262→0，视口 994→1256；形变左栏 250→0，视口 1060→1310；再点恢复原宽。
- 新契约项 `vw-variant-fold`、`vw-defect-fold`；静态 testid 202→204。

## 十二、partmap 缓存归位（同日）

`partmap` 是 Promise 缓存、没有 TTL；跑完 `run.py multipart` 切回浏览器，当前资产的语义部件数/变体清单仍是旧的。

- `visibilitychange` 回到 `visible` 时只 `cacheDel('partmap', curAsset.dir)`，不整体清缓存；下一次开 3D / 分件预期自然重拉。
- 保留顶栏 `⟳` 的整体清缓存语义，两者不冲突。

## 十三、左侧阶段轴要不要折叠？（同日）

结论：桌面不手动折叠。它是五段流程的唯一全局导航，190px 换来的是一直可见的阶段上下文；再加一个折叠开关，等于让用户为了 190px 多学一次「怎么找回来」。窄屏已经有响应式图标轨：

- `--rail-w` 桌面 190px，≤1040px 168px，≤920px 64px；≤920px 隐藏 `.nav-text/.nav-stage/.nav-label/.rail-note`，只留图标。
- 但审计发现图标轨只有 `.locked:hover::after` 才显示 `data-tip`，未锁按钮收成图标后既没有文字、也没有悬停说明，屏幕阅读器也拿不到名字。
- 给 7 个 rail 按钮补 `aria-label`（含阶段号），并把 tooltip 规则扩到 `:hover` 与 `:focus-visible`；a11y 契约 required_attrs +7（33→40）。
- 900px 实测：rail 64px、`.nav-text` display:none、`aria-label` 可读、悬停 tooltip `opacity:1`。桌面仍保持 190px 展开。

## 十四、UV 与贴图：合页保留，但按两道工序命名（同日）

`docs/730` 的工序事实是：整模 S3 → S3.5a Smart UV → 导出 UV-only 件 → 本地 `uv_peek` 过闸 → S3.5b/S5 贴图；拆分件 S3 → S3.6 拆分+补全 → 直接贴图，不展 UV。贴图是两条分支的共同下游，UV 只属于整模分支。

因此没有把「S5 贴图」拆成独立 rail 页，而是把现有入口明确成**两道工序的交接页**，避免让「贴图材质」看起来像 UV 的第五个子步骤：

- 页面标题 `贴图与 UV` → `UV 与贴图`；副标题写明 `S3.5 UV 判读/桥接 → S5 贴图；拆分件跳过 UV 直接贴图`。
- 第五个 tab `贴图材质` → `S5 贴图`；空态标题从 `G2 贴图生成·结构读数` 改为 `S5 贴图·结构读数`，并补一句「S5 不以 UV 为前置：整模先走 S3.5 UV；拆分件可直接出贴图，不展 UV」。
- rail 从「贴图 UV / S3.5」改为「UV / 贴图 / S3.5–S5」，`aria-label` 与 tooltip 同步；资源条分支说明改为「两道工序：整模 S3.5 UV→S5 贴图；拆分件直接 S5（不展 UV）」。
- UV 判读页从「3D 独占一行 + 三问数据全压下面」改成宽屏双栏：`.uv-read-split` 包住 3D 卡与三问数据，`grid-template-columns:minmax(0,1.15fr) minmax(360px,.85fr)`，`gap:14px`；≤1200px 自动单列。1500×1150 实测列宽 715.3 / 528.7，3D 与三问同屏。
- split CSS 放在 `js/uv3d.js` 注入的样式里，避免与并行会话改 `viewer.css` 冲突。
- 3D 卡由 `align-items:start` 改为 `stretch`，卡内 `display:flex`、`uv-3d-wrap` `flex:1`，把右栏 567px 的高度吃满（3D 画布 300→435px），不再在 3D 下方留 130px 空白。
- 修正操作顺序：S3.5 应先定产物、再判这一版。原判读页底部把当前服装 4 版 GLB 读数并排成表，等于让用户先横比全部产物；现把该表整体移到「选版」顶部（`vw-uv-threeq-pick`），判读页只留一条「当前判读件 + 换版 →」。
- 选版表行支持点击/Enter 或「判读这版」按钮，选中后锁 `_uvManual` 并切回判读；自动退指针件不会把刚选的版弹回去。判读页不再出现 `vw-uv-row`；第五个 tab 的「源选版」也顺手改名为「选版」，与「换版 →」同一词。
- 闸门：`viewer_js_syntax` 24 源 0 失败、`viewer_js_tests` 15 件 / 98 断言 0 失败、AI 契约静态 204 / 动态 84 / URL 15 / 快照 35、a11y 40 条全过；`js/uv_order.test.mjs` 8 条锁住选版表位置与指标块/密度尺。

## 十五、UV 判读数据可视化：指标块 + 密度尺 + 受光 3D（同日）

用户反馈「数据看得眼花缭乱」。问题不在数据量，而在三张卡把 4–5 个数字塞进一行、判据说明与结论同权重；3D 又是 `MeshBasicMaterial` 纯白平涂，没有 uvmap 时只剩一块白剪影。

- 三张卡改成「结论 → 指标块 → 密度尺 → 折叠判据」：
  - 标题行独立：`①/②/③` 标题 + 中文结论 pill + `S5 本地判据` 标签；机器码收进 `title`。
  - 每卡 3–4 个 `.uv-metric` 指标块，标签小字、数值大字、单位更小；`UV 顶点 / UV 岛 / 材质`、`岛级密度中位 / 大岛最糊 / 低密度岛 / 最密-最疏差`、`贴图 / 贴图像素 / 显存 / 尺寸·零面积三角` 各就各位。
  - `c.text` 与 `q.ask` 收进 `<details class="uv-q-why">依据与原始读数</details>`，默认只留结论与下一步；要看依据再展开。
  - 质量卡加密度尺：横轴 log10，从会糊线一半到最大读数；红/橙/蓝/绿四段对应会糊/临界/富余/过密，中位与大岛两个游标按实际档位着色。卡内 median/大岛数值也按档位着色，0 低密岛显绿。
- 3D 判读从 `MeshBasicMaterial` 改为 `MeshLambertMaterial`，补一盏主光；有 uvmap 仍按纹理着色，没有 uvmap 也能看出衣服/身体起伏，不再是一块白剪影。
- 1500×1150 实测：三卡 216 / 285 / 181px，右栏 703px；3D canvas 713×571，与右栏齐高。

### 15.1 判读页文案清理：去开发词、去重复防御（同日）

用户第二轮反馈「截图重复信息很多，还用了适合开发但不适合用户查看的词语，防御表述重复出现」。这一轮不改判据，只改读法：

- 三卡标题改成用户问句：`① 取色方式 · 能不能直接在这套 UV 上取色`、`② 清晰度 · 贴到人身上会不会糊`、`③ 贴图成本 · 占多少显存、几张图`。
- 新增 `CODE_LABEL` 与 `codeLabel()`：`PASS/OK`→`通过`、`SAMPLE_FORBIDDEN`→`不做本地取色` 等；原始码只留在 `title`。`plain` 摘要用一句话回答标题问题，原始 `c.text`/`q.ask` 收进「依据与原始读数」。
- `S5 本地判据` 从每卡移除，只在顶部 verdict 条保留一次；`rev` 正常态不显示，只有判据版本过旧才提示。
- 3D 头部收成 `3D 判读 / 交付 GLB`，脚注只留「颜色按岛密度档；圆点为会糊/临界岛」；文件名不再在 3D 覆盖层重复。
- 读数范围/其他服装读数合并为默认收起的 `读数范围` details；`scopeNote` 统一改成「另有 N 份其他服装的 X，切顶栏服装可看」。
- 选版表从判读页移到「选版」，并改成用户列：`版本 / UV 岛 / 岛级密度中位 (px/m) / 低密度岛 / 大岛最糊 (px/m) / 贴图 / 材质数 / 显存 / 结论`；贴图列把 `2048x2048` 折成 `2K · N 张`，并写明 `贴图默认 2K；4K 只给特写、贴图迁移或对照`。
- 面积预算改成 `UV 面积分配`：只列前 8 个连通块，列名改 `连通块 / 占 3D 面积 / 占 UV / UV 岛`；`密度倍率` 与 `提示` 只在确实有差异/标记时出现；缺三视图时不显示图例，也不吐出图命令。行点击在 3D 里高亮该连通块，`整件密度` 改标 px/m（4K）并与判读页的 `岛级密度` 明确分开。
- 生成源区改成 `生成源 UV 读数`，只留 `UV 岛 / UV 顶点`，整表默认收起；不再显示 `uv/uv_peek.py` 工具列和「不能当观感判据」长注。
- S3.5 桥接页标题改 `贴图前检查`；12 项每项只留名称 + 状态 pill，`详情与补法` 默认收起，`局部重试` 等说明压成一句；不再显示 `docs/729`、`known_limits`、`pass` 等开发词。
- S5 贴图空态去掉 `glb/glb_texture_peek.py` 命令与 `docs/210/730` 尾注，只留「整模先 UV 再贴图；拆分件可直接贴图；灰模件没有贴图正常」。
- `uv-srcnote` 从判读页移到「定位」页的 `#uvcv` 下方，改由 `#uvLocateNote` 承载；无 defect 数据时不再重复空态提示。
- 资源条计数改成人话：`贴图前检查 2/12 项已过`、`选版 4 版可选`；`指针`/`判读件`/`红线`/`采样线`/`退化面` 等换成交付件、正在判读、没问题、采样上限、零面积三角。

## 十六、边界

- 没有新增 tab；左栏可手动收起/展开（默认展开），姿态列表仍是形变 3D 的主导航。
- UV 判读仍是独立 canvas，工具条贴在看板上；本轮把「素模 / UV 密度」与动作页「热力 / 素模」都收成 radio，UV 壳色工具条未动。
- dock 浮在视口右上角，展开时会盖住一块模型；这是「控件不占列表高度」的代价，默认收起。窄屏仍可能挡视线，后续可做可拖拽或记忆展开状态。
- 两页目前是同一套 CSS 类 + 同一个接线函数，但 HTML 仍各写一份；要抽成 Web Component 还需把 `vModes`/`dmode` 两套状态机进一步同构，属于下一步。

## 十七、S3.5 贴图前检查：检查结果 / 下一步分栏（同日）

用户看 1440 截图后指出「右边很空」，且计划与产物不应和逐项检查挤在一张长卡里。桥卡改为两栏：

- 左卡「检查结果」：AI 观察、12 项检查、三态/决策/读数入口；仍按原顺序，不把五项观感拆散。
- 右栏两张最小宽度卡：「下一步」压成五行状态（去光照 / 分辨率 / PBR 槽位 / 接缝 / 四视图观感），
  「已识别产物」只放权威源 basename、在判读页看这版、登记预览图；不重复 12 项明细。
- 桌面 1440 实测左 848px、右 340px；视口 ≤1120px 时两栏堆叠，右栏两张卡再并成两列，避免窄屏又变一条长卡。
- 左卡仍保留 `vw-s35-retrywin` 的局部重试限制，但移入右栏「下一步」底部，作为计划约束而不是又一条检查项。
- 命名同步：原「判读」tab 改「UV 检查」，原「贴图前检查」tab 改「阶段概览」。后者已是 UV→贴图准入的聚合页，
  不再假装只是贴图前清单；前者补四步引导条（整件 / 岛 / 密度 / 接缝），把「在哪个界面看」说清楚。
- 引导条只给顺序和入口（看 3D 整件、看 2D 岛图、开 3D 密度、去阶段概览），不复制读数卡；
  目前还没有逐步高亮/接缝预设视角，属于下一刀。

## 十八、UV 检查改为生成源页（同日）

用户指出 `UV 检查` 仍不像 UV 页：顶上一排“查看其他资源”，可选版本里 3/4 是 2K/4K 贴图后 GLB。根因是 `_uvreports` 按 mtime 排序，默认选中 `v4_2K.glb`，真正的生成源 `v4-uv.glb` 排在最后。

- 默认件改为生成源优先：`uvStageOf` 按文件名区分「生成源 / 贴图后 / 其他」；排序 `source` → 其他 → `texture`，精确指针只在同阶段内优先，不能把贴图后件顶回第一屏。
- 选版表每行加阶段标签，表头改为「生成源先选，贴图后对照」，生成源排第一；`2K/4K` 明写“只用来对照密度和成本”。
- 顶部资源条只留「阶段概览 X/12」和「选版 N 版」；删掉「3D 密度预览」「两道工序」两个重复入口。
- `UV 检查` 的 3D 卡后来改成「UV 双视图」：左侧 2D UV 线框、右侧同源 3D 角色，不再用静态 `uv-layout.png` 冒充实时岛图；旧静态布局切换按钮已删。
- 生成源 GLB 无贴图时不伪造读数；有同源 2K PBR 时 `②/③` 借其密度/成本并标“2K PBR 读数”，没有才隐藏空指标块、verdict 说明只能看布局（§二十）。
- 四步引导按钮改为滚动定位：「看 3D 整件」滚到双视图卡，「看 2D 岛图」滚到 2D 侧；旧的单图/单模型切换不再保留。
- 当前 2D UV 只做点击选岛，没有悬停预览、缩放/拖拽、框选和接缝预设视角；这是下一刀，不在本轮冒充“手把手”。
- 闸门：`node --test js/*.test.mjs` 20 项、`TestViewerPostEndpoints` 17 项、doctor viewer 端点 21/22 对齐、AI 契约静态 204 / 动态 90 均过；doctor 全量仍红 `status, critique, viewer_types`（既有项）。
## 十九、UV 双视图双向选岛（同日）

用户回忆 Tripo 网页版是「2D UV 图 + 3D 角色同屏，点一边的岛，另一边高亮同一部位」，要求按 Blender 的联动体验在 Three 里再实现一次。本轮把静态 2D 布局换成实时 2D UV 线框，并让 2D/3D 共享一个 island 选择状态。

### 19.1 岛口径

- 岛不是按 3D 网格拓扑并，而是按共享 UV 边并：一条边的两个角点键为 `(位置, UV)`，只有两端键都相同的边才并岛。
- 只用 UV 边会把不同 3D 位置的重复 UV 并成一个岛。芳乃私服实测：只用 UV 边 382 岛，加位置键后 390 岛，与 UV 报告 `uv_islands=390` 一致；382 是错误口径，不能回退。
- 纯函数放在 `js/uv_islands.js`：`computeUvIslands` 返回 `tri`（每个三角形所属岛号）和 `counts`；`hitUvTriangle` 做 2D 点在三角形内测试。
- 当前模型有 UV 全落在 `(0,1)` 的退化三角形（如 13/14）。2D 拾取必须跳过零面积三角形，否则所有点击都会命中同一个 `#5 / 2 面`。

### 19.2 交互

- 2D 点击：鼠标位置换算成 UV 坐标，`hitUvTriangle` 找到三角形，经 `triIsland` 映射成岛号，调 `selectUvIsland(id)`。
- 3D 点击：`pointerdown` 保留热区 marker 拾取；`pointerup` 只有移动不超过 5px 才做 `Raycaster.intersectObject(mesh)`，取 `faceIndex` 查 `triIsland`，回传同一个 `selectUvIsland(id)`。拖动旋转不会误选。
- 选中态：2D 用黄色填充该岛所有三角形；3D 用 `0xffd166` 的 `MeshBasicMaterial` 覆盖该岛所有面，`depthWrite:false` + `polygonOffset` 防 z-fight，其余模型材质透明度降到 `0.28`。
- 读数：2D 脚注写 `已选岛 #N / 390 · M 面`；3D canvas 写 `data-island` / `data-island-faces` 便于测试。
- 默认态不预选任何岛，2D 脚注报总岛数；点空白处不清空当前选择，避免误触丢上下文。

### 19.3 已验证

- 2D 点击左袖大岛：`岛 #52 / 390 · 4740 面`，3D 双袖同时黄色高亮。
- 3D 点击裙摆：`岛 #62 / 390 · 1856 面`，2D 对应扇形岛黄色高亮。
- 两向都走同一个 `_uvIslandSel`，不是两套独立选中，避免 2D/3D 各亮各的。
- 测试：`js/uv_islands.test.mjs` 覆盖共享 UV 边并岛、UV 相同但位置不同不并岛、退化三角形跳过；`node --test js/uv_islands.test.mjs` 3/3 通过。

### 19.4 边界

- 生成源本身无贴图；同源 2K PBR 存在时 3D 显示 2K PBR（见 §二十），没有同版本 PBR 时保持白模。当前不伪造纹理。
- 390 岛超过 200 的采样上限，这里只做视觉选岛/高亮，不做岛均值取色或反投烘；两者边界不要混。
- 2D UV 与 3D 高亮都在前端现场算；当前 33,257 顶点 / 54,465 三角形可接受，换更大资产是否需要后端预计算 `triIsland` 尚未测。
- 还没有悬停预览、缩放/拖拽、框选和多选；Blender 式 hover/zoom 未拍板。
## 二十、2K PBR 接入 UV 双视图（同日）

上一轮说“生成源无贴图，3D 是白模”只对源 GLB 成立，漏了 `贴图生成（2Kpbr）`：那里已经有
BaseColor / Normal / Roughness / Metallic 四张 2K 散图，`v4_2K.glb` 实测 `images=3`。
本轮把 2K PBR 接到 3D 侧，2D UV 仍取生成源，不改 UV 口径。

### 20.1 为什么能直接贴

`v4-uv` 与 `v4_2K` 的顶点数不同（33,257 vs 33,263），但逐三角形比对
POSITION + TEXCOORD_0 完全一致，54,465 个三角形的面序也一致；差异只是 6 个重复顶点被拆开。
因此 `v4-uv` 算出的 `triIsland` 可以直接用于 `v4_2K` 的 3D 网格，不会出现“2D 选左袖、
3D 高亮裙摆”的错位。这个前提写进测试，不靠肉眼。

### 20.2 后端定位

- 新增 `_uv_pbr_maps(adir, stem)`：在资产目录里按 `<件>_(basecolor|normal|roughness|metallic).jpg` 分组。
- 版本键 `_pbr_base_key` 把 `v4-uv` / `v4_2K` / `v4-4k` 归一成 `...-v4`，要求完全相等；
  带 4K 的请求只接受 4K 候选，避免把 2K 图当 4K 贴。
- 优先 `pbr` 目录 + 槽位齐全的组；当前私服命中
  `贴图生成（2Kpbr）/朝武芳乃-私服-v4_2K_*`，四张齐全。
- `4Kpbr` 目录里的件名是旧「居家服」，版本键不等于私服，直接排除，不跨套贴图。
- `/api/uvmesh` 只多返回 `pbr` 元数据（槽位 URL、res、complete），几何仍走原 accessor，不二次读 GLB。

### 20.3 前端渲染

- `uv3d` 有 PBR 时改用 `MeshStandardMaterial`：BaseColor 走 sRGB，Normal / Roughness / Metallic
  走 NoColorSpace，`flipY=false` 与 glTF UV 原点一致；缺某张就按已有槽位渲染。
- 没有 PBR 时仍用原 `MeshLambertMaterial` + 岛分色图，白模/密度视图不退化。
- 双视图卡头新增「3D 2K PBR」标签；无同版本 PBR 时显示「3D 白模」，不把 4K BaseColor 冒充 PBR。
- `② 清晰度` 与 `③ 贴图成本` 在源件无读数时借同源 2K PBR 的 `island_density` / `total_texels`，
  标题旁改标「2K PBR 读数」，不再显示「没有贴图」却给出密度数字的矛盾态。
- 阶段概览的 `pbr_set=partial` 不再显示「GLB 缺件」，改「2K 齐 / 4K 缺」；4K 只有 BaseColor 时 3D 标「4K BaseColor」，不冒充 PBR 四件套。
- 顶部 verdict 同步改为「生成源 GLB 无贴图；同源 2K PBR 已生成（3 张），3D 显示这版贴图；
  密度/成本看该版读数」。

### 20.4 已验证

- 页面加载后卡头显示 `3D 2K PBR`，3D 角色为彩色贴图，不再是白模。
- 2D 点岛仍可选中；3D 点裙摆仍回到 `岛 #62 / 390 · 1856 面`，PBR 材质其余部分压暗。
- 2D/3D 画布改为绝对定位，修掉 PBR 纹理加载后 `ResizeObserver loop` 导致的截图超时。
- 新增 `TestUvPbrCompanion` 3 项：2K 四槽完整、4K 不偷「居家服」、`/api/uvmesh` 带 PBR 且三角形数不变。

### 20.5 边界

- 目前只有 2K PBR 完整；4Kpbr 目录是旧「居家服」件，4K 只有 BaseColor，因此 4K 仍不能称 PBR 四件套。
- `S5贴图观感.json` 的 `pbr_set` 从 `missing` 改为 `partial`：2K 四图已齐，4K PBR 待重出；不把 2K 当 4K 过关。
- PBR 贴图只用于 3D 观感；390 岛超过 200 采样上限，仍不做网页本地取色/反投烘。
- 3D 侧只挂同版本 PBR，不跨服装、不跨版本；找不到就白模，不猜。

## 二十一、2D UV / 贴图 / 叠加三态（同日）

`UV 双视图` 的左侧 2D 画布原本只有 UV 线框。用户要能在同一块画布上看
“UV 布局 → 2K BaseColor 贴图 → 两者叠看”，但不做通用图层系统；因此只给 2D 侧一个三态开关，
3D 侧仍只保留当前 PBR 贴图和选中岛高亮。

### 21.1 交互

- 卡头新增 segmented：`UV` / `贴图` / `叠加`，默认 `UV`；切换不重置已选岛，`_uvIslandSel` 保持。
- `贴图` 只画同源 2K BaseColor，不画 54,465 三角形的 UV 线；没有同源 PBR 的版本禁用这两个按钮，
  并回落到 `UV`，不拿 `uv-layout.png` 或岛密度图冒充贴图。
- `叠加` 以 BaseColor 垫底（固定 alpha 0.62），UV 线框压上（alpha 0.55、线宽 0.9）；
  选中岛仍填黄色，2D/3D 双向选岛逻辑不变。
- 贴图加载是异步的：URL 变化时重新 `Image()`，加载完成再重绘；加载失败保留 UV 线框，不白屏。
- 2D 状态写到 canvas 的 `data-mode` / `data-tex`，便于脚本验收；按钮用原生 `aria-pressed`。

### 21.2 方向校准

2D 线框使用 `Y = 1 - v`，而 2K BaseColor 的像素行号直接跟 `v` 走；两者相差一次 Y 翻转。
覆盖绘制时用 `translate(ox, oy + size) + scale(1, -1)` 翻一次，贴图才和 UV 岛重合。
校准不是靠肉眼：抽 `岛 #52`（左袖）与 `岛 #62`（裙摆）的 UV 顶点，按 `v` 与 `1-v` 分别采样 BaseColor，
裙摆 `v` 方向得到深紫 `(72,60,83)`，`1-v` 得到灰 `(195,186,187)`；左袖 `v` 方向得到橙棕
`(231,182,129)`，与 3D 材质一致。方向错时最明显的裙摆会先变成灰白。

### 21.3 已验证

- 1440 / 900 / 700 三档宽度：`UV`、`贴图`、`叠加` 都能切换；700px 时卡头自然换行，2D/3D 仍上下堆叠。
- `贴图` 模式只显示 BaseColor；`叠加` 模式能同时看到裙摆紫色块与 UV 扇形线；默认 `UV` 与旧行为一致。
- `叠加` 下点 2D 左袖仍得到 `岛 #52 / 390 · 4740 面`，3D 双袖黄色高亮；3D 点裙摆仍能反选到 2D。
- 页面无 JS pageerror；PBR 图片加载后无 `ResizeObserver loop`。
- 前端 `node --test` 23 项通过；doctor 的 viewer 契约静态 204 / 动态 97 对齐，a11y 契约通过。

### 21.4 边界

- 只做 2D 侧三态，不做任意图层排序、混合模式、透明度滑杆；3D 不铺全量 UV 线，避免 54,465 三角形成噪声。
- `贴图` 只取 BaseColor；Normal / Roughness / Metallic 仍只用于 3D PBR，不在 2D 画布上叠。
- 当前仍是单资产、单服装的 2K PBR；4K 四件套不齐时不显示为可选贴图。
