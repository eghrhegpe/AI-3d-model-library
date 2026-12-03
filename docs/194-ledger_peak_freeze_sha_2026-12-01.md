# 194 — 台账显示可靠性：峰值口径 / 冻结指纹 / 报警进界面（2026-12-01）

> 一句话：**台账显示可靠性三轮：峰值口径 / 冻结指纹 / 报警进界面 / 坏台账连坐 / 锐评台账进控制台**：①`docs/181` 那族只修了边数，**峰值 mm 仍在低报**——`worst` 按 `gt_edge` 排序截断，`worst[0].max_mm` 是「撕边最多姿态的峰值」，8 件复算 7 件低报（芳乃 64.87 显示 vs 139.31 真值，2.15×；归因骨也从 DEF-spine 错到上臂），×gate 倍数跟着骗人 → 固化 `peak_*`（`peak_of(all_poses)`），界面拆「形变峰值 / 撕边最多」两个数，存量件 `--backfill-over` 已补全 8 件；②**新鲜度基准是自证的**：`copy_only` 比的是 `backup_manifest.sha256`，而它被 `doctor` 全树重算覆盖、`manifest` 从不记交付件指纹 → 判据只到「上次重算以来」，真重导跑一次 doctor 就永久洗白（实测 8 件 mtime 晚于冻结 1.3~16.3h，仓内最早快照已晚于该 mtime，不可证伪）→ 改比 `files.*_sha`（随读数冻结，`sha_src=freeze`），清单退为兜底并记 `stale_baseline`，只有清单可比发 `STALE_NO_FROZEN_SHA`、事后补写发 `STAMPED_BASELINE`（当前 12 条即此，消它要重跑 deliver）；③`status_scan.flags` 决定退出码却在 viewer **零消费**（卡片只显聚合黄数），后端 `status_stale` 无人读 → 报警条进卡片与首页（`vw-asset-flag-row`，红■/黄▲双通道）+ 分类计数 + `超线姿态 N/M`（探针 `failed_poses` 语义是超线姿态数不是跑失败，另带 `over_line_poses`；实测 141~333/438）；④**坏台账连坐**：`ledger.json` 截断一个字节 → `critique_log.load` 的 SystemExit 让整条 `run.py table`（check 与 --write）退出、其余生成块同时不刷新 → `load(strict=False)` 双模式 + `docgen._ledger_for()` 降级成明确警告块，`check` 先报病因再说连坐；⑤**锐评台账进控制台**（只读）：`GET /api/critique` = `critique_log.api_view`，台账第五子页 `?tab=ledger&sec=crit`，筛选（域/档位/状态/关键词/只看未结清）+ **证据变可点链接** + `snapshot().crit`；截图抓出 `<td>${cell()}` 嵌套导致整行列位左移（「结论」列显示状态值），`viewer_contract_check` 补 3 项（真取到数 / 每行 7 格 / 筛选行数==快照 open）；端点契约只认 `fetch(`，`cachedJson(…,'/api/x')` 扫不到 → 补 `_RE_JS_API_LITERAL`，前端 13/后端 13 对齐
> 服役：证据
> 来源：工具仓 `517185d`+`673f690`+本轮；`test_ledger_metrics.py` 25/25、全套 42 项（1 红为存量 PNG 忽略）、viewer_js_syntax/ai_contract(146 静态)/a11y_contract 全绿 + 运行时 contract 19/19、a11y 13/13 + `home_shot --q` 实测截图
> 状态：12-01

**缘起**：`docs/193` 从「形变页」三维评估了 defect_viewer，本轮按同一条问法换靶子——
**台账（资产总览 + 首页指标）那几个数到底是什么**。结论：`docs/180/181` 修的「超线边子集和」
这一族只补了**边数**那一半，**峰值 mm 那一半仍在低报**；另外新鲜度判据的基准是自证的
（会被 doctor 洗白），而 status_scan 的报警字段根本没进界面。三条都已修，证据与复算命令在下面。

范围：只动测量链的**呈现与固化**，不重跑探针、不改验收口径。`_rigcheck/` 侧改动见工具仓提交；
8 件交付资产的 `asset.json` 只加键（`peak_*` / `files.*_sha`），读数与 `status` 未变。

---

## 一、峰值口径：台账的「形变最坏」不是最坏（P1，已修）

口径链（与 `docs/181` §一同一条链，坏在另一头）：

```
probe_deform.py:355   worst = sorted(results, key=(gt_edge, max_mm), reverse=True)[:15]   ← 按超线边数排序
manifest.py           "worst": probe["worst"][:5]                                          ← 再截 5
status_scan.py        worst_mm = worst[0]["max_mm"]                                        ← 拿首条的 mm 当峰值
app.js                「形变最坏 X mm」+「(X/gate)×」                                       ← 首页大数 + 台账卡
```

`worst[0]` 是**撕边最多**的姿态，不是**撕最大**的姿态。用盘上同轮探针报告复算
（配对判据 = `armature` 相同 **且** Σ`all_poses[].gt_edge` == 固化的 `over_total`，8 件全中）：

| 资产 | 台账原显 | 全量峰值 | 低报 | 真峰值所在（台账归因骨） |
|---|---|---|---|---|
| 朝武芳乃 | 64.87 | **139.31** | 2.15× | DEF-upper_arm.L X−45（DEF-spine） |
| 碧蓝航线-独角兽 | 48.77 | **83.38** | 1.71× | DEF-upper_arm.L Z45（DEF-spine） |
| 鞍马小春 | 118.91 | 169.43 | 1.42× | DEF-thigh.R Z45（DEF-spine） |
| 常陆茉子 | 227.45 | 269.38 | 1.18× | DEF-upper_arm.R X−45（DEF-spine） |
| 战舰少女-独角兽 | 93.81 | 107.18 | 1.14× | DEF-spine Z−45（同名） |
| 丛雨 / 马庭芦花 | 85.98 / 187.2 | 95.35 / 207.61 | 1.11× | DEF-upper_arm.L X−45（同名） |
| 莲 | 268.47 | 268.47 | — | 恰好同一条（唯一巧合） |

两处危害：**×gate 倍数跟着低报**（芳乃 7.2× 看着像可谈，真值 15.5×）；
**worst_bone 归因偏**（芳乃指 DEF-spine，最大撕裂在上臂）——按台账去「修哪根骨」会修错地方。

修法：`manifest.py` 固化 `peak_mm/peak_bone/peak_axis/peak_deg/peak_gt_edge`（`peak_of(all_poses)`），
`--backfill-over` 同步补写（8 件已补，命令见 §四），`status_scan` 带 `peak_src`
（`peak` / `worst0`），界面把「形变峰值」与「撕边最多」拆成两个数显示，退回口径时明标「未取全量」。

## 二、新鲜度基准是自证的：`copy_only` 可能是假清白（P1，已修）

`status_scan` 的 mtime 复核（AGENTS「重导过没重固化看 sha256 不只看 mtime」）拿
`backup_manifest.sha256` 当基准，而那份清单由 `backup_manifest.py` **全树重算覆盖**、
`doctor` 每次都跑；`manifest.py` 固化时**不记交付件指纹**（全文无 sha 写入）。于是：

- 判据实际有效期 = 「距上次清单重算以来」，不是「距冻结以来」；
- **真重导只要跑过一次 doctor 就永久洗成 `copy_only`**。

实测（修前）：8 件 GLB 的 mtime 比 `asset.json` 的 `generated` 晚 1.3~16.3 h，6 件被判
`copy_only`；但工具仓最早的清单快照是 11-29 20:45（已晚于 18:30 的 mtime 抬升），
带 `glb_sha256` 的 overlay 读数自身 mtime 也是 12-01 00:33 的批量拷贝——
**没有任何快照能证明「冻结时的内容 = 现在的内容」**，判据不可证伪。

修法：`files.*_sha` 随读数一起冻结（`deliver`/`manifest` 路径写 `sha_src=freeze`），
`status_scan` **优先比冻结指纹**，`backup_manifest` 退为兜底并记 `stale_baseline`
（`freeze`/`manifest`/`none`）；只有清单可比时发 `STALE_NO_FROZEN_SHA`（黄）。
存量 8 件用 `--stamp-sha` 事后补写，标 `sha_src=stamped` + `sha_stamped` 时刻，
并**如实降级**：内容相符仍报 `STAMPED_BASELINE`（黄）——事后指纹只覆盖「补写以来」，
冻结→mtime 那段仍查不出来，要真自证得重跑 `deliver`/`manifest` 一起冻结。
当前 12 条该黄旗（6 件 × blend/glb）就是这句话。

## 三、报警与成对数没进界面（P2，已修）

`status_scan` 的 `flags[]` 决定 `run.py status` 退出码，但 `defect_viewer` 全目录 grep
**零消费**（原先只有 3D 顶点色 `flags` 模式与 intake 报告 flags 撞名），卡片只显聚合
「红 0 黄 N」；同一条记录里更软的 `actions` 反而进了卡片。后端按 `docs/156` B3 已发
`status_stale:true`，前端无人读 → 刷新超时/失败时页面静默回旧读数。

已修：① 台账卡与首页加报警条（`vw-asset-flag-row`，红■/黄▲ + code + 摘要，title 全文，
形状与文字双通道按 `docs/154`）；② 概览状态行给**分类计数**（`STALE_NO_FROZEN_SHA×12 NOT_DELIVERED×4`）
+ `status_stale` 常亮；③ 显示 `超线姿态 N/M（%）`——它来自探针的 `failed_poses`，
语义是「`gt_edge>0` 的姿态数」而不是「跑失败」，`status_scan` 另带自说明键 `over_line_poses`
给界面用（字段名保留兼容，坑写在注释里）。实测 8 件超线姿态 141~333 / 438（32%~76%，
芦花最高），AGENTS 要的「量级」判断此前在台账上缺位。

## 四、复算与补写命令

```powershell
# 峰值 + over_total 补写（认报告按 worst[:3] 指纹，不符直接拒）
python _rigcheck\manifest.py --asset 千恋万花-朝武芳乃 --probe _rigcheck\reports\ch_fangnai_deform.json `
  --backfill-over --out 千恋万花-朝武芳乃\asset.json
# 冻结指纹事后补写
python _rigcheck\manifest.py --asset X --stamp-sha --out X\asset.json
# 复算本表（不开 Blender，纯读盘上探针 JSON）
python _rigcheck\run.py status .   # 台账字段：deform_summary.peak_mm / over_line_poses / files.glb.stale_baseline
```

## 五、验证

- `test_ledger_metrics.py` 25 用例全绿（峰值按 max_mm、`--stamp-sha`/`--backfill-over` 只动目标键且保 CRLF、
  **冻结指纹优先于已被 doctor 重算的清单**（旧判据在此给假清白）、无冻结指纹时降级报警、
  存量件缺 `peak_*`/`over_total` 各发一条点名补法的黄旗、`api_view` 坏 JSON 降级、
  `--set-status` 六种坏处置在落盘前拒写且不改台账 + 采纳清 plan / 挂起保留欠账）。
- 全套 `python -m unittest discover -s _rigcheck` 42 项：仅 `test_regression/test_ledger_evidence_is_shippable`
  1 红，**存量红**（工具仓 `941a53a` 全局忽略 `*.png` 后，台账里 PNG 证据必然判红，与本轮无关）。
- viewer：`viewer_js_syntax`（6 JS ESM check 0 失败）、`viewer_ai_contract`（静态 146 + 动态 23 testid 对齐）、
  `viewer_a11y_contract` 全绿；运行时 `viewer_contract_check.py` 19/19、`viewer_a11y_check.py` 13/13 通过
  （`AGENTS.md` 写的「a11y 14 项」是连「全通过」汇总行一起数的行数，项数认这里的 13）。
- 界面实测：台账卡显示「峰值 DEF-upper_arm.L 95.35mm · 撕边最多 DEF-upper_arm.L 85.98mm ·
  超线边 53,281 · 超线姿态 268/438（61%） / gate 9.11mm（⌈10.5× gate）」+ 两条 `STAMPED_BASELINE` 黄条。

## 六、追加一轮：台账 JSON 坏一个字节会连坐整条 `table`（12-01 同日复核两份子代理报告后落地）

两份并行子代理报告（锐评台账的新手友好性 / 单点脆弱）里，决定性的一条实测复现成立：

`critique_log.load()` 对坏 JSON `raise SystemExit`，而 `docgen` 的三个 critique 渲染器直接调它，
`cmd_table` 又不接 `SystemExit` → **`ledger.json` 截断一个字节，`run.py table` 的 check 与 --write
整条退出**，其余所有生成块同时停止刷新，而报错只指向 ledger，看不出「是 table 死了」。
复现：临时树放一份 `{"schema":1, "rounds": [` + 真 `docs/critiques/README.md` →
`docgen.check()` 直接 SystemExit（修前）。

修法（按 147 B6「单体检崩不得让整条 doctor 断」的同族纪律）：
`critique_log.load(root, strict=True)` 增加 `strict=False` 分支（返回空台账 + `_error`），
三个渲染器改用 `docgen._ledger_for()`，坏数据时渲染一条明确警告块而不是崩；
`docgen.check()` 先单独报「锐评台账 JSON 坏了」，并说明那三条「已过期」是**连坐不是文档漂了**。
CLI 侧（`run.py critique` / `--add-*` / `--stats`）保持 `strict=True`——写路径必须硬停。
现在坏台账下 `table --check` 报 4 条红（1 条病因 + 3 条连坐）而不是进程退出；
`table --write` 会把三张表写成警告，修好 JSON 再写即复原（真源是 `ledger.json`，不是 README）。

同批报告里**不成立/需纠正**的两条：

- 「字段缺失在 docgen 静默降级为 `—`，check 抓不到」——**只对可选字段成立**：
  `landed`/`plan`/`evidence`/`falsified_by` 缺了确实显示 `—`，但必填四项由 `critique_log.check`
  逐项报红（`claim` 空、`status`/`tier`/`category` 不在枚举、轮次未声明域都报），
  且 `run.py critique` 已挂进 `doctor`。显示层不重复报警是分工，不是漏。
- 「`poses[0]` 最坏姿态假设」——那是 `docs/193` 的**形变页**问题（已按 `util.worstPose()` 修），
  与本轮的 `worst[0]` 峰值口径是两码事：前者是 defect 读数数组的首条，后者是探针 `worst` 列表首条。

另外坐实一条命名陷阱（报告 A）：控制台里的「台账」页 = **资产与读数台账**，
锐评台账只在 `docs/critiques/README.md`（`viewer_serve.py` 无 `/api/critique`，前端零引用）。
本轮不改这个分工（要不要在控制台开锐评页是产品决定），先在「口径速查」加一条
「本页台账是哪一个」把两者分开，防止新手在资产台账里找锐评发现。

回归：`test_ledger_metrics.py` 增 `LedgerRobustness` 4 用例（strict 仍终止 / lenient 带 `_error` /
三渲染器降级不崩 / check 报病因不报连坐），共 18 用例全绿；viewer 四道静态闸 0 失败。

## 七、锐评台账进控制台（只读页 + `/api/critique`）

报告 A 的结论「锐评台账唯一人读入口是 Markdown，控制台里没有」是真的，本轮把它补上——
**只读**，写路径仍只有 `critique_log.py --add-round/--add-finding`（AGENTS：锐评只读）。

- **后端**：`critique_log.api_view(root)` 出聚合（轮次 / 发现全量 / 分类覆盖 / 统计 / 台账 `sha12`），
  走 `load(strict=False)`——坏 JSON 回 `error` 字段而不是把请求打崩（§六 同族）。
  路由 `GET /api/critique`，`viewer_serve.py` 顶部清单同步。
- **前端**：台账第五子页「锐评台账」（`?tab=ledger&sec=crit` 深链直达，`sec` 已登记进契约的 URL 参数），
  筛选 = 主题域 / 档位 / 状态 / 关键词（150ms 防抖，R14 同款）/ 只看未结清；
  **证据列变成可点链接**（服务根就是仓库根，`docs/505-….md` 直接 200 `text/markdown`），
  报告 A 说的「证据是纯文本要自己复制去文件系统找」在这页不再成立。
  `window.__V.snapshot().crit` 给脚本读数（loaded/error/sha12/rounds/findings/open/shown/filters）。
- **闸门**：`viewer_contract_check.py` 新增 3 项——真取到数、**每行恰好 7 格**、筛选行数 == 快照 `open`。
  第三条不是装饰：首版把状态格写成 `<td>${cell(x.status)}</td>`，而 `cell()` 自带 `<td>` →
  HTML 解析器就地拆行、整行列位左移，界面上「结论」列显示的是「采纳」——**截图抓出来的，静态检查看不见**。
  端点契约的盲区也顺手补了：`_RE_JS_FETCH` 只认 `fetch(`，而 `cachedJson('表','键','/api/x')` 与模板串
  写法（obj-three/refimgs/critique）扫不到 → 拼错的 URL 会静默漏判；加 `_RE_JS_API_LITERAL` 后
  前端 13 / 后端 13 对齐，「未被前端调用」的假告警也消了。
- **实测**：台账 23 轮 / 206 发现 / 未结清 40，档位 已复核 182 · 待复核 23 · 线索 1，
  状态 采纳 155 · 拒绝 10 · 证伪 9 · 挂起 32（`sha12=6299b896f5c4`，随读数一起显示取数时点）。
  覆盖表把 0 发现的域（绑定 / 动作 / 贴图）明列出来——那是下一轮的靶子，不是噪音。
- **补一个合法写出口 `--set-status`**（同日，页面本身仍只读）：结清一条挂起项原先只能手编
  `ledger.json`——那正是 R8-F4 建写路径时要消灭的东西。护栏与 `--add-finding` 同严（枚举先判、
  采纳必带 `--landed`、`landed` 含「待落地/未落地」类词即拒、点名的脚本必须存在、线索档不许直接判采纳、
  挂起只改 `--plan` 保留欠账），拒写发生在落盘之前；测试见 `test_ledger_metrics.py::CritiqueSetStatus`。
  本轮用它结清 **R7-F17**（术语表 → `docs/017-GLOSSARY.md`），并把 **R21-F7** 的 plan 改成
  「术语部分已结，只欠 `docs/502` 那条漏网活指针」——该条仍算未结清，台账数没被假降。

## 八、未做与边界

- **没重跑探针**：本轮只改固化/呈现逻辑，8 件的 `peak_*` 来自盘上同轮报告（指纹已核对）。
  清单里那 12 条 `STAMPED_BASELINE` 要消掉，只能重跑 `deliver --poses` 让指纹与读数同时冻结。
- `anim_summary.edges_over_gate` 在存量读数里仍是 `None`（`docs/181` §139 那条）：固化代码已写
  （`manifest.py` 的 `by_action[k].edges_over_gate`），是**存量件没重跑**，界面按缺省不显示。
- `sha_src=stamped` 只保证「补写以来」；`sha_src=freeze` 才保证「读数所测那份」。
  新交付件走 `deliver` 自动冻结，无需手工补。
- 台账页仍不做闸门：数值权威在探针与 `asset.json`，界面只是搬运（`docs/193` 同规则）。
