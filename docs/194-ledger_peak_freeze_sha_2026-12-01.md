# 194 — 台账显示可靠性：峰值口径 / 冻结指纹 / 报警进界面（2026-12-01）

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

- `test_ledger_metrics.py` 14 用例全绿（峰值按 max_mm、`--stamp-sha`/`--backfill-over` 只动目标键且保 CRLF、
  **冻结指纹优先于已被 doctor 重算的清单**（旧判据在此给假清白）、无冻结指纹时降级报警、
  存量件缺 `peak_*`/`over_total` 各发一条点名补法的黄旗）。
- 全套 `python -m unittest discover -s _rigcheck` 31 项：仅 `test_regression/test_ledger_evidence_is_shippable`
  1 红，**存量红**（工具仓 `17de6e4` 全局忽略 `*.png` 后，台账里 PNG 证据必然判红，与本轮无关）。
- viewer：`viewer_js_syntax`（6 JS ESM check 0 失败）、`viewer_ai_contract`（静态 132 + 动态 19 testid 对齐）、
  `viewer_a11y_contract` 全绿；运行时 `viewer_contract_check.py` 16/16、`viewer_a11y_check.py` 14/14 通过。
- 界面实测：台账卡显示「峰值 DEF-upper_arm.L 95.35mm · 撕边最多 DEF-upper_arm.L 85.98mm ·
  超线边 53,281 · 超线姿态 268/438（61%） / gate 9.11mm（⌈10.5× gate）」+ 两条 `STAMPED_BASELINE` 黄条。

## 六、未做与边界

- **没重跑探针**：本轮只改固化/呈现逻辑，8 件的 `peak_*` 来自盘上同轮报告（指纹已核对）。
  清单里那 12 条 `STAMPED_BASELINE` 要消掉，只能重跑 `deliver --poses` 让指纹与读数同时冻结。
- `anim_summary.edges_over_gate` 在存量读数里仍是 `None`（`docs/181` §139 那条）：固化代码已写
  （`manifest.py` 的 `by_action[k].edges_over_gate`），是**存量件没重跑**，界面按缺省不显示。
- `sha_src=stamped` 只保证「补写以来」；`sha_src=freeze` 才保证「读数所测那份」。
  新交付件走 `deliver` 自动冻结，无需手工补。
- 台账页仍不做闸门：数值权威在探针与 `asset.json`，界面只是搬运（`docs/193` 同规则）。
