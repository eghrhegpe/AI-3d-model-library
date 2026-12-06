# 195 · UV 贴图面板到底实不实用：判别力普查与四处修正（2026-12-01）

> 一句话：**UV 贴图面板实用性普查 + 四处修正**：16 份读数按三问轨量判别力——①方法 16/16 常量、②观感 `BLUR_MAJOR` 零命中、③成本唯一给过行动（莲 103 材质、8192² = 268 MB 显存）。坐实并修掉四处白跑：UV 页门禁改认 `uv_reports`（旧「指针 ≥S5」把 8 件有读数的资产锁掉 5 件，含唯一的 DRAWCALL_BAD）、指针件是灰模时自动退到带贴图件并出披露条、热区显隐认「有没有会糊岛」且配色与岛分色图同用绝对阈值（旧相对比值把会糊线 13.9 倍的岛画成「临界」，同页两张图互相打脸）、大预览加归属条（跨资产 defect 报警，与 `193` 同族）。①方法轨降为中性信息条；`e1_gate` 仍拿岛数当 pass/fail 的矛盾只记录未改
> 服役：证据
> 来源：工具仓 viewer 侧；doctor 全绿（2 红为并行会话未登记脚本）、uv_hot 6/6（芳乃）、contract 16/16、a11y 13/13、`.work/uv_page_fix_probe.py` 12/12
> 状态：12-01（12-06 转证据：判别力纪律已并入 `docs/210` §零）
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

> **口径已并入 `docs/210` §零（2026-12-06）**：本轮的判别力结论（方法轨零信息、成本轨唯一给过行动）
> 现在是审核分工的依据；面板四项修正属过程记录。

> 缘起：用户问「分析模型检测器的 UV 贴图面板是否实用」。答案是**部分实用**——
> `docs/192` 把 UV 页从「9 列一行表」重排成三问块之后，页面形态对了，但**四件事仍然让白跑**：
> 有读数的资产有一半进不去这一页；①方法轨还是常量；热区面板把富余岛画成「最糊岛」且与岛分色图互相打脸；
> 占版面最大的一块画布不回答任何 UV 问题、还不说自己是谁的读数。本文记实测数字与四项修正。
> 判据本体（阈值、三轨码）在 `docs/192`/`docs/139`，本文不重复。

## 一、判别力普查（16 份读数，rev 全为 `2026-12-01b`，无陈旧）

复现：`python _rigcheck\glb_uv_peek.py <glb> --json _rigcheck\reports\uv\<资产>\<件>_uv.json`，
或读 `_rigcheck/reports/uv/*/*.json` 统计 `check_*.code`（本轮统计脚本是一次性的，未收编）。

| 轨 | 实测分布 | 判别力 |
|---|---|---|
| ①方法 | `SAMPLE_FORBIDDEN` **16/16** | 零。岛数最低 404（茉子）、最高 6,549（莲），闸门 200 → 每件同一句。`192` 把它移出主判词是对的，但整块仍按 warn 着色 = 页面第一屏的视觉重心还是那句人人相同的话；而且它回答的「本地能不能采样取色」在 AGENTS 里已定案不做。有判别力的一支是 `NO_UV`：标记**未展 UV 的贴图入口**；单网格可走 S4a 网页 Smart UV 后重跑读数，拆分件直接 S5a。 |
| ②观感 | `OK` 6 / `BLUR_MINOR` 9 / `NO_TEX` 1 / `BLUR_MAJOR` **0** | 中。低密度岛合计占表面最多 0.081%，真树上从未触发「要修」。 |
| ③成本 | `OK` 15 / `DRAWCALL_BAD` 1 | **强，且是唯一给过行动的轨**。莲 103 材质（`docs/120` 的 103→1 draw call 出自这里）；显存第一次量化：茉子/芦花 8192² = 268 MB、小春 201 MB、碧蓝独角兽 134 MB（RGBA8 解码后）。`pot_ok` 全 True，属廉价回归闸。 |

主判词分布：`PASS` 7 / `BLUR_MINOR` 8 / `DRAWCALL_BAD` 1。

## 二、四处实测出来的「白跑」

1. **阶段闸门挡住了有数据的资产**。`STAGE_MIN.uv = 5` 只认指针阶段，而 UV 读数是 `variant_scan`
   认 `files.glb` 指针跑的，S4 指针件同样有读数。对照 `reports/status.json`：8 件有读数的资产里
   **5 件被锁**（芳乃、小春、战舰独角兽、莲、碧蓝独角兽，指针都停在 S4）——被锁的正好包含唯一的
   `DRAWCALL_BAD`（莲）与两件 `BLUR_MINOR`。`viewer_contract_check` 默认只测丛雨（S5），所以这条
   在自检里永远不显形；页面还在解锁提示里让你跑 `glb_uv_peek`，产出一张你打不开的页。
2. **热区面板与岛分色图判据不同源**。分色图按**绝对**阈值（`<500` 红 / `<2000` 橙 / `<10000` 蓝 / 绿），
   热区点按**相对中位数比值**（`<0.08` 红 / `<0.15` 橙）。茉子 median 65,177 px/m、最稀岛 6,936 px/m：
   分色图判蓝=富余，热区判橙=临界，而 6,936 是会糊线的 **13.9 倍**。同一座岛，同页两张图相反结论。
3. **「N 个最糊岛」是常量标题**。投影点取 `worst_islands_world` = 密度最低 5 岛（探针里恒 5 条），
   与「有没有岛低于 500px/m」无关 → `blurred_lt500 = 0` 的件（茉子、芦花_sym、两件独角兽…）
   照样亮 5 个点，点下去「占表面 0.0%」。
4. **大预览的归属不自证**。`drawUV()` 画的是**当前 defect 数据**的网格连通块 + 贴图底，与上方三问块
   （`/api/uv`）不同源；旧文案只说「连通块≠UV岛」，不说这份 defect 是谁的。换资产不换 defect
   是 `docs/193` 已定性的跨资产误读窗口，形变页有警告条，UV 页这块没有。

另记一条**内部矛盾**（本轮不动，见 §五）：岛数 200 在 `192` 被宣布「不是质量分」，
但 `e1_gate.py:116` 仍把 `uv_islands < 200 且材质 ≤20` 当 pass/fail——对存量 Tripo 件恒为 ❌。

## 三、四项修正（工具仓 `_rigcheck`，页面侧为主，零新指标）

| 改动 | 落点 | 判据 |
|---|---|---|
| UV 页门禁改认「有没有读数」 | `status_scan.py` 记 `rec["uv_reports"]`；`app.js/applyGating` + 概览「阶段检查」同口径 | `uv_reports === 0` 才置灰（给补跑命令）；字段缺失（旧 status.json）**不锁**，让页内空态去说话 |
| 指针件无贴图时自动退档 + 披露 | `app.js/renderUVPane` 选行逻辑 | 指针件 `total_texels` 为 0 且同资产有带贴图读数 → 选后者，并出 `vw-uv-ptrnote` 写明切了什么；手动点行仍可回灰模件 |
| 热区：显隐认会糊岛、配色认绝对阈值 | `app.js/renderUVHot` + `js/configs.js` 的 `UV_BLUR_PX_PER_M`/`UV_AMPLE_PX_PER_M`/`UV_HOT_COLORS`/`UV_HOT_LEGEND` | 面板只在 `island_density.blurred_lt500 > 0` 时出现；档位与 `glb_uv_peek --uvmap` 的 band 同档同色；会糊点实心、其余空心虚线（形状冗余，154 口径）；标题改「会糊岛 k/n（<500px/m，全件共 m 个）」，会糊线值优先读读数里的 `blur_px_per_m` |
| ①方法轨降级 + 大预览归属条 | `app.js`（`UV_DISPOSE_METHOD_MUTED`、`vw-uv-srcnote`）、`index.html` 画布标签、`viewer.css` | `SAMPLE_FORBIDDEN` 走中性 `info` 样式 + 「存量件恒定」标记，只有 `NO_UV` 保留告警色；归属条认 defect 读数的 `asset` 归属，跨资产时报警并说「换资产不会自动换 defect」 |

契约同步：`contract.json` 动态段新增 `vw-uv-ptrnote`、`vw-uv-srcnote`，`vw-uv-hot-pt` 描述改「密度最低岛，实心/空心」；
画布 `vw-uvcv` 的 `role=img` + `aria-label` 不变（a11y 静态契约仍绿）。

## 四、验证

- `run.py doctor`：`viewer_js_syntax` 6 源 0 失败、`viewer_ai_contract` testid/URL/`__V` 全对齐、
  `viewer_a11y_contract` 全对齐。唯二红项 `hy31_bind_lab` 未挂索引 + Blender 路径旁路，
  属并行会话的未登记脚本（`docs/192` §五同款），非本轮改动。
- `uv_hot_check.py --asset 千恋万花-朝武芳乃 --serve-port 8123`：**6/6 PASS**（芳乃指针 S4，
  正是旧规则会锁掉的件；E 项走「两份读数切换」真分支）。
  注：默认参数不启服务，`--serve-port` 要指到在跑的 8123，否则以「pts=0」假失败（`192` §四已记）。
- `viewer_contract_check.py --asset 千恋万花-丛雨`：**16/16 PASS**（含 UV 三块在活 DOM、岛图 1024px 真取得到、点行换读数）。
- `viewer_a11y_check.py`：**13/13 PASS**。
- 本轮新写的运行时探针 `_rigcheck/.work/uv_page_fix_probe.py`（临时件，不进 016 索引）：**12/12 PASS**，
  覆盖门禁四件（莲/芳乃/小春开、蕾娜锁 + 给命令）、小春自动退档与披露条、①轨 `info` 类、
  茉子热区隐藏、芳乃实心/空心点数与 src 的 k/n 一致、跨资产 defect 报警。截图 `.work/uv_page_fix_probe.png`。

## 五、边界与余项

- **顺手抓到一处手抄漂移（`docs/192` §二与 `docs/139` §五轮同句）**：两处都写「重跑后分档 9 件 PASS /
  5 件 BLUR_MINOR / 1 件 DRAWCALL_BAD」，相加 15 而盘上是 16 份读数；机器重算（`reports/uv/*/*.json` 的
  `verdict_code`，与 `139` 的 `uv-census` 生成块一致）= **7 PASS / 8 BLUR_MINOR / 1 DRAWCALL_BAD**。
   两处已就地订正并加指针。**这类分档数以后别手写**：`docgen` 的 `uv-census` 才是源，`doctor/table` 只盯生成块，
  盯不住正文里复述的那一句。
  **同句第四次漂移（2026-12-01 本轮实证）**：上一轮订正写的 7/8/1 是「16 份」时的机器值，`table --write` 重出后
  块已 17 行 / 8 PASS / 8 BLUR_MINOR / 1 DRAWCALL_BAD（新增芳乃 `朝武芳乃-私服-v4-uv.glb` = PASS）——
  订正本身也会过期，所以 `139` §五轮与 `192` §二已删掉正文分档数、只留指向生成块的指针。

- ~~**③成本轨的数只活在页面上**~~ → **不落 `asset.json`/台账**（2026-12-01 拍板，理由见 §七）：
  读数唯一归口 `reports/uv/*.json`，跨件汇总已有 `docgen` 的 `uv-census`；唯一有行动的莲已由
  **ADR-002**（图集版 draw call 103→1 实测）覆盖，翻不翻指针在那边拍。
- ~~`e1_gate.py` 的岛数 pass/fail 与 `192` 矛盾~~ → **已改为相对基线**（§七）。
- ~~热区阈值双源镜像~~ → **已根治**：分档边随读数落 JSON + `toollint/uv-mirror` 硬检（§七）。
- 芦花 6 份读数里 v3–v7 五份数字完全相同（岛数/median/低密度岛数一致，`vt` 差 15），逐件表因此有 5 行同数。
  表按件不按版去重是既定口径（认 `files.glb` 与版本链），没改；要收敛应在变体登记侧合并同读数版本。
- 面板隐藏后 `uv_hot_check` 的 E 项在单读数资产会走「跳过」分支——本轮改用芳乃（两份都有会糊岛）跑真分支。

## 六、第二轮：实现层核对（子代理报告逐条验真/证伪）

报告里的「文件:行号」是写作快照，本轮按符号重核，结论分三类：

**核实为真，已修**

- `#uvHotTip`（index.html）是死元素：全仓无任何写入点，处置文案实际写进 `#uvHotDetail` 内层的 `.uv-hot-tip`。已删元素，CSS 类保留（内层还在用）。
- `uvReady` 只写不读（声明 + 两处赋值，零消费方）。已整体删除。
- `total_texels` 缺字段时 `(undefined/1e6).toFixed(1)` 会显示「NaN M」；同块其它字段都有 `?? '—'` 兜底，唯独这处没有。已改为缺字段显示「—」。
- 未载入 defect 时 `#uvcv` 是一块纯黑，只有画布外一行小字说明。已在画布内写空态说明（「本画布画网格分块，不是 UV 岛；到台账→数据源载入；UV 岛看上方②」）。

**核实为假/已过期**

- 「PASS 件（blur=0）仍亮 5 个空心点」：195 第一轮已把热区显隐改为认 `island_density.blurred_lt500 > 0`，探针实测茉子 `hidden=true`、0 点。该条报告读到的是改动前的行为。

**读数字段面（不动）**

- 登记资产 8/8 有读数（100% 覆盖），15/16 份带 `uvmap`，仅 `koharu_sym_animated` 零贴图走 NO_TEX 空态。
- 前端未用的字段（`uv_tri`/`uv_area_sum`/`uvmap_bytes`/`mat_note`/`images`/`texel p10,p90`/`island.n,worst,major_island_area_pct`）不是孤儿：`glb_sha256` 被 run.py 过期校验与 docgen 用，其余是读数冗余。读数多带字段没有成本，不删。

**一条环境教训（不是前端坏）**：8123 上跑的是**旧后端**，`/api/critique` 返回 404，`viewer_contract_check` 当场三条红（锐评台账页取不到数）。
这说明「后端改了没重启」会让自检把环境问题报成界面问题——本轮新起 8124 复跑即 **16/16 全绿**。
排查顺序：先看 `/api/status` 的 `viewer.sha` 与 `/api/critique` 是否 200，再怀疑前端。

验证：doctor 的 `viewer_js_syntax` / `viewer_ai_contract` / `viewer_a11y_contract` 全绿；
8124 上新跑 `viewer_contract_check` 16/16、`.work/uv_page_fix_probe.py` 12/12。
docslint/table 的红项来自并行会话的 `docs/017` 未挂索引与锐评生成块待 `table --write`，非本轮。

## 七、判据改动落地（2026-12-01：三条待决 → 两改一结论）

**① ③成本轨不落库（结论）**。读数唯一归口 `reports/uv/*.json`；`asset.json` 的语义是「指针 + 四闸门 +
`known_limits`」，塞非闸门数字会破坏「status 由事实推导」。跨件汇总已有 `docgen` 的 `uv-census` 生成块。
唯一有行动的莲，答案已在 **ADR-002**（图集版已落地、draw call 103→1、几何骨骼逐毫相同）——翻指针
则 `DRAWCALL_BAD` 自动消失，不翻就写一条 `known_limits` 指向读数路径，数字不进文档。

**② `e1_gate.py` 改「相对基线不恶化」**（改的是 E1 执行卡口径，`603` 已同步）：

- 新参数 `--baseline <上一版.glb|上一版.obj|上一份UV读数.json>`；`.json` 直读、`.glb`/`.obj` 现跑探针。
- 判定：岛数 ≤ 基线×1.05（向上取整 +1）且材质数不增；基线零 UV 视为「从无到有」PASS；
  **不给基线输出「未比较」（⬜），不再假装失败**——绝对 200 是「能否本地采样取色」的方法门槛（`192`）。
- 机读：`gates.uv_material` 增 `rule` 与 `baseline{uv_islands,materials,cap_islands}`，`pass` 可为 `null`。
- 实测四例：无基线 →「未比较」；自基线（莲 6549/103）→ ✅ 岛数 6549→6549（上限 6877）；
  负例（基线芦花 sym 691/1）→ ❌「岛数恶化 +5858、材质增加」；`.glb` 基线（小春 1265→1322）→ ✅。
- **顺带修一个真 bug**：`run()` 里 `text=True` 不传 encoding，GBK 控制台下探针中文输出解码失败 →
  `stdout=None` → `re.search(None)` 崩。已按 `viewer_serve` 同款补 `encoding="utf-8", errors="replace"`
  （本机直跑 e1_gate 此前必崩，属既有坏件）。

**③ 热区阈值双源 → 单源 + 静态闸**：

- `rigcheck_util` 新增 `UV_OVER_PX_PER_M = UV_AMPLE_PX_PER_M * 5`（原先是 `glb_uv_peek` 里的裸 `* 5`）；
- `glb_uv_peek --json` 的 `island_density` 增 `ample_px_per_m` / `over_px_per_m`；前端三档边一律
  **先读读数自带值、缺字段才回退 `configs.js` 镜像**；
- `toollint` 加第 9 条 `uv-mirror`：逐值比对 `configs.js` 与 `rigcheck_util`，不一致硬失败
  （反向验证：把 10000 临时改 12000 → `漂移 1` 红，还原后绿）；
- **REV 不翻**：它是指纹的是「解析/判据口径」，加显示字段不改任何判据；旧读数缺字段由前端兜底。
- 16 份读数已重跑（带 `--uvmap`，与本轮改动前的快照逐键比对：**除两个新字段外零差异**，`glb_sha256` 全部对得上）。

**验证**：`toollint/uv-mirror` 三值一致 · `test_uv_verdict` / `test_image_size` ALL PASS ·
doctor 的 js-syntax / ai_contract / a11y_contract 全绿 · 新起服务（8125）上 UV 探针 12/12、
`uv_hot_check`（芳乃）6/6。`doctor` 余红仍是并行会话的 `hy31_bind_lab` 未挂索引 + Blender 路径旁路。
