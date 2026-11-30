# 195 · UV 贴图面板到底实不实用：判别力普查与四处修正（2026-12-01）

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
| ①方法 | `SAMPLE_FORBIDDEN` **16/16** | 零。岛数最低 404（茉子）、最高 6,549（莲），闸门 200 → 每件同一句。`192` 把它移出主判词是对的，但整块仍按 warn 着色 = 页面第一屏的视觉重心还是那句人人相同的话；而且它回答的「本地能不能采样取色」在 AGENTS 里已定案不做。只有 `NO_UV` 一支有用（白模件真会阻断 S5）。 |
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

- **③成本轨的数只活在页面上**：显存/draw call 是本轮唯一给出过行动的读数，但没进 `asset.json`
  也没进台账生成块。要不要进、以什么字段进（`known_limits` 语义不符），属验收口径问题，先拍板再动。
- `e1_gate.py` 的岛数 pass/fail 与 `192`「岛数不是质量分」相反，本轮只记录不改：改它等于改 E1 执行卡口径。
- 热区配色阈值在 `configs.js` 是**显示镜像**（同 `UV_GATE_ISLAND` 的先例），判据单源仍是 `rigcheck_util`；
  漂移由 `doctor` 抓不到。要根治得把 band 边写进读数 JSON（加字段不翻 REV，但旧读数缺字段要兜底）。
- 芦花 6 份读数里 v3–v7 五份数字完全相同（岛数/median/低密度岛数一致，`vt` 差 15），逐件表因此有 5 行同数。
  表按件不按版去重是既定口径（认 `files.glb` 与版本链），没改；要收敛应在变体登记侧合并同读数版本。
- 面板隐藏后 `uv_hot_check` 的 E 项在单读数资产会走「跳过」分支——本轮改用芳乃（两份都有会糊岛）跑真分支。
