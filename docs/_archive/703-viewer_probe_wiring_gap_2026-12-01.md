# 703 · 形变页探针接线缺口与「页面绿但不可用」实锤（2026-12-01）

> 一句话：形变页探针接线缺口：5 条探针×页面接入矩阵 + 「页面绿但不可用」三件实锤 + 台账 R24 落地/收口（接缝真值并进 defect/anim 导出 schema）
> 服役：证据
> 来源：双子代理只读审计 + 主代理复算
> 状态：12-01 建

> 缘起：用户要「继续与子代理探索形变检测」。先把概念钉死——形变检测量的是 **S2 绑骨之后、
> 可动交付件（GLB）的权重形变**（`002` §九：OBJ 装不下骨架/权重，生成件/白模/道具短路件无从谈形变），
> 不是检测「某阶段的原始模型」。主问题据此收窄为：**形变页（defect tab）实际接住了 5 条形变相关
> 探针里的哪几条？漏接的信号落到哪类「页面绿着但资产不可用」的权重病？**
> 两子代理只读分片（不重跑 blender，读数与死路表已存在；重跑 = 串行抢 GPU 的既定死路），
> 主代理按符号名 grep + 现成 JSON 独立复算。台账见 R24-2026-12-01-viewer-probe-wiring（F1~F4）。

## 一、概念钉死：「形变检测」检测什么

| 项 | 口径 |
|---|---|
| 对象 | **S2+ 可动交付件（GLB）的权重**——单骨/复合姿态转 ±45°，量边长绝对增量 mm vs gate（身高 × 0.9%） |
| 为什么必须 GLB | OBJ 装不下骨架/权重/形态键/动画（`002` §九）；`.blend` 视口 ≠ 引擎（`DEF-*` 的 `COPY_TRANSFORMS` 在 blend 里转是空跑假通过） |
| 不检测谁 | S0 生成件 / S1 白模（无骨架权重，形变无从谈起）；道具短路件（`003` S5 跳过 S2–S4） |
| 与动作（S4）区别 | 形变检测 = 「权重质量」尺子（`glb_probe`/`defect_export` 静态姿态扫描）；动作 = 「关键帧」尺子；**两条探针都只认 GLB** |

## 二、5 条探针 × 形变页接入矩阵（子代理 A 审计 + 主代理 grep 复核，file:line 均为 2026-12-01 快照）

| 探针 | 进形变页? | 接在哪 | 主代理复核结论 |
|---|---|---|---|
| 1 `glb_probe`→`probe_deform` | **已接（主力）** | 概览「最坏形变/超线边」+ 姿态表 `max_mm/over/×gate` + 台账侧 `peak_*/over_total/超线姿态 N/M` | 复核通过 |
| 2 `defect_export` | **已接（页面数据源本身）** | 3D 线框/热力 + 姿态行「接缝样本」列 + 读数表逐边 | 复核通过 |
| 3 `seam_slip` | **半接**：借了它的**配对逻辑**（`defect/defect_export.py:40 import seam_slip as SS`，KD 树近邻 + 主导骨不同 = 接缝对），但**汇总字段一条没进 defect schema** | 已接：同壳线/跨件点/筛选器；未接：`p95_mm`/`in_mm`/`cross_mm`/`in_over`/`cross_over`/`over_gate`（`defect/defect_export.py` 全域 0 命中） | **复核通过** |
| 4 `asset_rig_frame`(J1–J4 骨在肢体里) | **未接** | 无任何卡/表。`defect_viewer/` 全域 grep `same_axis/mesh_arm_axis/rig_arm_axis/bone_axis_outside` **0 命中** | **复核通过，且修正 A 一处**：`bone_axis_outside` **已固化**进 8 件 `asset.json`（`tools/asset/manifest.py:486`，8/8 grep 命中）——缺口精确表述是「**固化了但页面没接**」，不是「没固化」 |
| 5 `glb_gate` | **未接（只接住 status 三态字母）** | 页面只见 `●通过/▲超标/■阻断`；findings 明细（`RIG_NO_SKIN/UNWEIGHTED_VERTS/WEIGHT_SUM/TWIST_FED`）丢弃 | **复核通过**：`reports/status.json` 资产条目顶层 36 键**无 `glb_gate`/`checks`**（实测键表），`status_scan` 只搬 `status` 字符串 |

**既成定案不许推翻**（`docs/149` §一）：`seam_slip`（#5）与 `asset_rig_frame`（#10）都是
「报告项 / 不进闸门」，`rig_frame` 那行同时写着**必须跑**。所以「不进 pass/fail」是设计；
真缺口是 **#10 必须跑但页面上 0 留痕、#5 的汇总口径没接进页面**——AGENTS 硬规矩
「四条闸门全过 ≠ 资产可用」正落在这一层：两条探针的读数页面没接，绿屏是真实的。

## 三、「页面绿但不可用」三件实锤（子代理 B 挖，主代理按 JSON 独立复算坐实）

> 口径提醒（不互相冒充）：`in_mm/cross_mm/p95_mm` 是 seam_slip 的**逐对位移差** `|Δi−Δj|`；
> `over/peak_mm` 是**边长绝对增量**口径；defect 的 seam 采样是每姿态 top-200、姿态覆盖比
> seam_slip 全姿态扫描窄，只能看量级、不能当绝对计数（`001` §五条第 4 条：`over` 是下界）。

| 件 | 漏法 | 复算坐实的数（带口径） |
|---|---|---|
| **碧蓝/战舰 独角兽**（当前指针） | 主指标最绿一档、同壳错位大 | defect 采样 seam 最坏 **448.3 / 536.7 mm**，该记录 `same=True`，采样内同壳/跨件记录 **2,600 / 0**（`seam_pairs_total` 30,195 / 22,818）；而这俩恰是 8 件里 `asset.json` 主指标最绿的一档。页面「接缝最坏」卡有这个数（`app.js:1919/1923`）但**不进 pass/fail**，主看 over/peak 的人读到绿 |
| **莲**（`lian_tri_animated.glb` 当前指针） | 同壳裂口大 + 形变页无数据 | `lian_seam_slip.json`（source = 当前指针 `lian_tri_animated.glb`）：DEF-spine Z±45° 同壳 **272.08 mm / p95 266.17 / 28,383 对超线**；但 `reports/defect/` 下**没有莲目录** → 形变页对莲零读数。8 件里最危险 |
| **朝武芳乃**（当前指针） | 动作通道接缝池恒空 | `ch_fangnai_seam.json`（当前指针 `fangnai_sym_animated.glb`）同壳 **178.31 mm**；但 `animdefect_fangnai.json` **85 帧 seam 非空 = 0**、`seam_pairs_total=0`（`anim/anim_defect_export.py:225` 硬写 0，frame_rec 初始化就写空）→ 形变页看不到这个 178mm 裂口 |
| 附·口径漂移 | 非指针件挂名 | 丛雨 `reports/defect/` 指 `congyu_textured.glb`，当前指针是 `congyu_sym_animated.glb`——形变页按资产目录加载，把**非指针件**读数挂在丛雨名下（`docs/193` 误读窗口同源） |

## 四、未采信项（锐评只读、数值类回源复核的纪律）

- 子代理 B 列的「8 件 `asset.json` over_total 排行」（茉子 105,733…）**未采信**：主代理直读
  `asset.json` 顶层 `over_total`/`peak_mm` 为 `None`（这些数在 `checks.deform_probe` 子结构 /
  `status_scan` 侧），B 的排行来源未独立复算，不进台账。三件实锤只靠 defect 采样 + seam_slip +
  anim 接缝池恒空，这些均已独立验证。

## 五、收口与下一步

- 本文件 + 台账 R24-F1~F4（挂起/已复核）为**证据叙事**，锐评只读，**不改交付件 / `asset.json`**。
- 回归口径：本探索零代码改动，无 `doctor`/运行时检查需重跑；`run.py critique .` 0 问题。

## 六、落地（R24-F1~F4，同日）

四件挂起项全部落地，台账转「采纳」（`run.py critique .` 0 问题）。**锐评只读红线守住**：
只动「只读搬运层」——`infrastructure/registry/status_scan.py` 把已固化/已存在的读数搬进 `status.json` + 形变页加
**报告卡**，**不改任何交付件 / `asset.json` 内容、不把报告项升级成闸门**（`docs/149` 定案）。

| 台账 | 落地修法 | 浏览器实测（决定性证据） |
|---|---|---|
| R24-F1 骨位 J2 未接 | `status_scan` 把 `asset.json` 已固化的 `checks.deform_probe.bone_axis_outside`（`tools/asset/manifest.py:486`）搬进 `status.json.bone_axis`；形变页概览加「骨位体检（J2·报告项）」卡（`util.js boneAxisHtml` 纯函数 + `app.js renderAssetLevel`，testid `vw-rigframe`） | 丛雨 **6 根越轴**（`DEF-shoulder.R` 491.03mm 最远）、莲 `DEF-breast.L` 300.03mm 出数；空态显「无越轴骨」不静默成绿 |
| R24-F2 seam_slip 汇总未接 | `status_scan` 扫 `reports/*_seam*.json`，**归属只认 `source` 绝对路径的资产目录段**（不猜文件名，`ch_`/裸名两套兼容）；指针匹配优先 + 组内 mtime 最新；形变页加「接缝错位（seam_slip·报告项）」卡成对读 峰值+p95+超线对数+超线姿态/总数，非指针件打「旧线≠指针件」徽章（testid `vw-seam-slip`） | 莲 `lian_seam_slip.json`（指针件）272.08mm/p95 266.17/28,383 对出数、`ch_lian` 旧线 68.74mm 不再盖它；碧蓝独角兽显「无归属读数」空态 + 补跑命令（**没**给它编个假数） |
| R24-F3 glb_gate 明细未上页 | `status_scan` 把 `checks.glb_gate` 摘成 `glb_gate_brief{verdict,findings[]}` 搬进 `status.json`；形变页加「结构闸门（glb_gate）」卡显 FAIL/WARN 明细（testid `vw-glbgate`） | 8 件 `verdict=PASS` 无 findings，卡片显「无 FAIL/WARN」 |
| R24-F4 结构模式无警示 | `renderAssetLevel` 在已加载 `DATA mode==='structure'` 时渲染黄边警示行（testid `vw-defect-structnote`，复用 193 第 4 步 `dstep-note` 范式，独立于操作指引） | 丛雨 `defect_congyu_quad.json`（结构模式）深链直达该警示行显形 |

**机读出口**：`snapshot().asset_level` 补 `{dir, bone_axis[], seam_slip{…}|null, glb_gate{…}|null}`——
脚本答「这资产骨悬空/接缝错位/结构病」不再解析 `dlvl-*` DOM；`null`/空 = 该资产无对应读数（**非「无病」**）。
`contract.json` 静态段登记 `vw-defect-asset-level`、动态段登记 `vw-rigframe`/`vw-seam-slip`/`vw-glbgate`/`vw-defect-structnote`。

**仍挂起的 plan（本轮未做，下轮）**：`seam_slip` 汇总口径进 `defect_export` 的输出 schema（目前形变页
的接缝侧仍只靠 defect_export 的 `p.seam` top-N 采样，`seam_slip` 的全姿态 `in_over/cross_over` 真值只经
`status.json` 透出、没进 3D 叠加层）；`anim_defect_export` 补接缝池（F2 提到的「动作通道接缝池恒空」）。
> 收口指针（同日）：两条 plan 均在 **§七** 落地，台账销账为 R25-F1/F2。

**回归口径**：改动落 `infrastructure/registry/status_scan.py`（新字段）+ `defect_viewer/{index.html,app.js,js/util.js,viewer.css,
contract.json}`（报告卡 + snapshot + 契约登记）。`run.py doctor` viewer_js_syntax（ESM）+ viewer_ai_contract
+ viewer_a11y_contract 全绿；`run.py status .` 重算 `status.json`（新三字段在位）；浏览器三件实测（丛雨/莲/
碧蓝）+ 结构模式深链全过；`run.py critique .` 0 问题。**AGENTS 触发器改口**：从「未接」改「已补报告卡，
下轮做 schema 并入」。

## 七、收口（R25：两条挂起 plan 同日落地，`docs/149` 台账 R25-F1/F2）

§六 挂起的两条 plan 本轮全做，**仍守「锐评只读」红线**——只改探针输出 schema 与前端呈现层，
不碰交付件 / `asset.json`、不把报告项升级成闸门。

| 台账 | 修法 | `blender -b` 复算坐实（新读数） |
|---|---|---|
| R25-F1 seam 全量真值进 defect schema | `defect/defect_export.py` 每姿态补 `seam_over`（全量超线接缝对数）+ `seam_p95_mm`，顶层 `seam_over_total`/`seam_worst_mm`；前端 `seamWorst` 改「全量真值优先、老读数仅样本降级」两态，姿态表加「接缝超线（真值）」列，`snapshot().seam_truth` + `poses[].seam_over` 机读，`contract.json` 登记 | 丛雨 `defect_congyu_sym_seamverify.json`（12 姿态）：顶层 `seam_over_total=46060`、`seam_worst_mm=245.5`；姿态 0 `seam_over=1956`/`seam_p95_mm=58.7`、`seam` 样本 200 条全落 JSON |
| R25-F2 动作通道接缝池 | `anim/anim_defect_export.py` 补 `seam_slip.build_pairs` 接缝池（tol 0.006 同 defect 口径）+ 每帧 `seam_over`/`seam_p95_mm`/`seam[]`；**保留条件 `over` → `over∪seam_over`**（「边干净、缝错开」帧不再静默丢）；顶层 `seam_over_total`/`seam_worst_mm` + `--top-seam` 参数 | 芳乃 `animdefect_fangnai_seamverify.json`（5 动作 step2，123 帧）：顶层 `seam_pairs_total=56880`（**旧版硬写 0**）、`seam_over_total=982704`、`seam_worst_mm=34.0`；`angry_01 f53` 帧 `seam` 非空（12,093 对超线，`seam[0]`=DEF-shoulder.R↔DEF-spine.001 34.0mm 同壳）——§三「85 帧 seam 非空=0」的恒空坐实消掉 |

**口径分叉提醒**（写进读数 docstring + 前端标注）：新字段 `seam_worst_mm` 取的是「已导姿态/帧样本里的
top-200 接缝最坏值」，与 `seam_slip` 报告的全姿态真值**不同源**——前者是导出器的截断口径
（`top_seam` 随读数走，`docs/166`），后者是独立全量扫描。形变页概览卡两态标注「全量真值 / 仅导出样本」
即为此分叉，老读数（无 `seam_worst_mm` 字段）一律降级为「仅样本」，**不冒充全量**。

**回归口径**：`python _rigcheck/run.py doctor .` viewer 三契约全绿（js_syntax 6 源 ESM 0 失败 /
ai_contract 快照字段 24 / a11y）；`critique .` 0 问题（R25-F1/F2 入册）；`docs/README.md` 全量清单补 703
行（docslint 销账）。`AGENTS` 触发器再改口：「形变页接缝侧已并进全量真值 schema（R25），动作通道接缝池
不再恒空」。

## 八、收口（R26：接缝侧端到端可信度 —— 全量真值只对新读数成立，存量 8 件全 sample-only + 指针件漂移 + 旧骨架假干净洞，台账 R26-F1~F3）

> 主问题：R25 把「全量真值」并进 schema 后，形变页接缝侧对**存量 8 件**真的可信吗？
> 答：R25 的 `seam_worst_mm` 全量真值**只对重出过的新读数成立**；存量 8 件全是 R25 前的老读数
> （无该字段）→ 页面接缝侧**全降级「仅样本」**，且「指针件↔所读读数」漂移是**系统性**的（非 §三 单点孤例）。
> 双子代理只读分片（A：8 件漂移/口径矩阵；B：莲重跑命令 + 静默降级审计），主代理 blender -b 逐项复算坐实，
> 并对 A 的一处矩阵误差回源纠偏。锐评只读红线守住：只出读数 + 加守卫，不改交付件 / `asset.json`、不升级报告项为闸门。

**三条决定性发现（`blender -b` 复算坐实）**：

| 台账 | 洞 | 复算坐实的数 |
|---|---|---|
| R26-F1 旧骨架 probe 假干净 | 拿**旧线 probe**（`lian_tri_anim_probe_v2`：`armature=Armature`/`L_CalfTwist01`，11-28 跑的）喂**指针 GLB**（`Lian_Rig`/`DEF-*`）→ 骨名全对不上 → 13 姿态**全静默 skip** → 写出**零姿态 4.6MB 假干净件**（`seam_worst_mm` 字段**在场但恒 0**）→ 前端 `seamFull=(!=null)` 误读「全量真值·干净」，把最危险件的缝病报成无缝 | 重放该调用：`13 SKIP → REFUSED_EMPTY_DEFORM → 退 2、未写文件`（守卫已堵死）；改指 `ch_lian_deform`（`Lian_Rig`/`DEF`，缺 0 骨）同 GLB 重跑 `13/13 skips=0` 出 `seam_worst_mm=543.7`。**死路第三变体**：不是读数挂错名，是 **probe 骨架 ≠ 目标 GLB 骨架 → 全静默 skip**；选 probe 先对 `armature`/骨名，别按文件名猜（`lian_tri_anim_probe_v2` 名字含指针名，实则旧骨架） |
| R26-F2 系统性漂移 + 全 sample-only（挂起） | `reports/defect/` 实盘**仅 4 目录**（丛雨/芳乃/战舰/碧蓝），茉子/小春/芦花/蕾娜/所长/百可花/静羽 7 件**零 defect 目录**；有目录的件里页面按 `matchAssetDefect` 的 mtime 最新 + `defect_` 前缀回退，加载的多为旧线/非指针件 | 丛雨 `defect_congyu_textured.json`（已出库，按 docs/219 料不进库） 挂旧 `textured.glb`、芳乃 `defect_fangnai_obj.json`（已出库，按 docs/219 料不进库） 挂**生成输入 OBJ**、战舰 `defect_unicorn_tripo_posed.json`（已出库，按 docs/219 料不进库） 是 posed 变体；8/8 存量读数无 `seam_worst_mm` → 全降级「仅样本」 |
| R26-F3 指针线全量真值收口 | §三「莲 0 读数」危险件 + 芳乃唯一真漂移件（页面挂生成输入）各出一条指针线全量真值 | 莲 `defect_lian_tri.json`（`ch_lian_deform`/`Lian_Rig`）`13/13 skips=0`、`seam_worst_mm=543.7`/`seam_over_total=373852`（对照独立 `lian_seam_slip.json` 全量基线 `DEF-spine 272.08mm/over 28383`，指针件 defect 通道已放大坐实）；芳乃 `defect_fangnai_sym.json`（`ch_fangnai_deform`/`RIG-Fangnai_Sym_Rig`）`13/13 skips=0`、`seam_worst_mm=313.5`/`seam_over_total=131459` |

**子代理误差纠偏**（AGENTS「子代理快照非事实，数值类回源复算」纪律正撞中）：A 首版矩阵给茉子/小春/芦花
列了「有 defect 目录 + 指针匹配」，主代理按 `status.json` + `reports/defect/` 实盘重算——**那 3 件根本没
defect 目录**（A 把「指针 glb 存在」误当成「有指向它的读数」）；权威矩阵以主代理实盘为准（4 目录 + 7 无）。
B 也纠对了主代理 prompt 里的指针名笔误（`lian_tri_animated` 非 `liani_tri`）。

**静默 vs 标注**（B 审计结论，主代理 grep `app.js` 复核）：R25 的「仅样本」降级在**两表面都是标注非静默**——
inspector/概览卡显「仅导出样本最大（老读数；重出 defect 出全量）」、姿态表显 `—`+tooltip、`asset_level.seam_slip`
卡空态显「无归属读数」而非绿「无病」。R26-F1 的假干净是**唯一一处**真静默（字段在场但恒 0），已由
`REFUSED_EMPTY_DEFORM` 守卫堵死。

**回归口径**：改动落 `defect/defect_export.py`（`REFUSED_EMPTY_DEFORM` 守卫）+ 两份新指针线读数
（`defect_lian_tri.json` / `defect_fangnai_sym.json`，**只读数、非交付件**）。`doctor` viewer 三契约全绿；
`critique .` 0 问题（R26-F1/F3 采纳、F2 挂起）；`blender -b` 串行 3 次（莲旧骨架重放→拒、莲指针线→出、
芳乃指针线→出）。**AGENTS 触发器再改口**：「接缝全量真值只对新读数成立——存量 8 件全 sample-only、指针件
漂移系统性，重出前 select probe 先对骨架名，deform 全 skip 已被 REFUSED_EMPTY_DEFORM 拦下」。

## 九、收口（R27：剩余 5 件指针线全量真值全收口，8 件可动交付件 7 件全量件落位，台账 R27-F1/F2）

> 主问题：R26-F2 plan①「8 件按指针 GLB 逐件重出全量真值」收掉剩下 5 件（茉子/小春/芦花/战舰/碧蓝）。
> 预检（R26-F1 洞不许重蹈）：便宜解 5 个指针 GLB 的 skin 骨名（全同构 73 根 DEF-*）× 53 个候选
> probe/deform 报告逐一对骨架——**全 `缺=[]`**，各件选自己的指针线 probe（茉子 `matsuri_tripo_deform`
> RIG-Matsuri_Tripo_Rig / 小春 `koharu_tripo_deform` / 芦花 `luhua_tripo_deform` / 战舰
> `unicorn_tripo_deform` SU_Rig / 碧蓝 `unicorn_deform` Uni_Rig，骨名全对得上，骨架侧零风险）。
> 196 会话冲突核查（子代理只读）4 项全 CLEAR：idle 1h+、app.js WIP 全在 variant 渲染区、不碰
> `matchAssetDefect`、7 个接缝 testid 已在 HEAD——**本轮零前端改动**（R25 渲染逻辑已通用），
> 纯数据层收口正好绕开 196 的 `app.js` 未提交流。

| 件 | 指针线全量件 | seam_worst_mm | 坐实 |
|---|---|---|---|
| 茉子 | `defect_matsuri_tri.json` | **575.1** / over 35,583 | 13/13 skips=0、指针件✓ |
| 小春 | `defect_koharu_sym.json` | **172.5** / over 10,650 | 同上（原 0 defect 目录→首次有） |
| 芦花 | `defect_luhua_sym.json` | **314.4** / over 14,697 | 同上 |
| 战舰独角兽 | `defect_unicorn_tripo_seam.json` | **536.7** / over 112,778 | §三 采样反例 536.7mm → 全量真值坐实 |
| 碧蓝独角兽 | `defect_unicorn_animated.json`（精确 stem 覆盖旧 sample-only 件） | **448.3** / over 200,001 | §三 采样反例 448.3mm → 全量真值坐实 |

加 R25 丛雨 245.5 / R26 莲 543.7 + 芳乃 313.5：**8 件可动交付件 7 件指针线全量真值全落位**
（所长无指针 glb，不可重出，唯一例外）。浏览器 `matchAssetDefect` 默认加载路径 5/5 自动落到新全量件
（小春/战舰/茉子/芦花走 mtime 最新回退、碧蓝走精确指针 stem），`seam_truth.full=true` 全坐实。

**新发现（R27-F2，挂起）**：`matchAssetDefect` 的**精确指针 stem 优先**规则会把某件钉死在旧
sample-only 件上——碧蓝旧 `defect_unicorn_animated.json` 恰好带精确 stem，页面优先选它（`seam_truth.full`
假降级 false），新全量件 `defect_unicorn_seam.json` 反而不被选。本轮**数据层规避**（同指针 GLB + 同 probe
重出精确 stem 名全量件、覆盖旧件——旧件 13 姿态无接缝字段、新件严格超集，纯升级）；**规则层未修**：
需给 `matchAssetDefect` 加「同 stem 里全量真值优先」硬规则，但 `app.js` 有 196 未提交流，撞了不能动
（R26-F2 plan② 同源，下轮先查 196 是否已提交/放弃）。

**回归口径**：`blender -b` 串行 6 批（5 件批跑 + 碧蓝重出），全 `13/13 skips=0`；`critique .` 0 问题
（R27-F1 采纳 / F2 挂起）；零前端改动 → viewer 三契约无需重跑。锐评只读红线守住：只出读数 + 覆盖旧
sample-only 件，不改交付件 / `asset.json`。`AGENTS` 触发器收口：「8 件指针线全量真值 7 件落位（所长
无指针 glb 除外）；精确 stem 规则仍可能钉死旧件（R27-F2 挂起，下轮修 matchAssetDefect）。」

