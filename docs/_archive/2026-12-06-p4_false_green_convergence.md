# 2026-12-06 · P4 假绿收敛合卷：12 项异常 / 退出码 / 缓存修复合集（原 1032–1043）

> 一句话：P4 不追求「把 180 处 `except` 全改掉」，而是把四类假绿做实——读不到输入却判合格、兜底把「不知道」画成「没事」、启动失败装成正常、聚合层把 rc=2 压成 1；共 12 件单发改动归并为一卷。
> 服役：证据
> 来源：合卷自原 `docs/1032`–`docs/1043`（12 篇 2026-12-06 单件；原件原样在 `docs/_archive/`，编号不变可检索）
> 状态：已落地（各条均带单测；验收口径与记债见 §四–§五）

## 一、12 件总览

| 原编号 | 对象 | 拆前假绿 / 问题 | 改法与判据 |
|---|---|---|---|
| 1032 | 前端 `#stats` 空态 | `loadJson()` 与 `renderStats()` 各写一套，后者覆盖前者，失败原因被吞 | `statsEmpty()` 单函数，顺序 `no_source > load_error > not_defect`；`metas` 显式入参、漏传直接抛 |
| 1033 | `spec --check` | 规格表指向的脚本缺失 / 语法坏（`_consts` 吞 `SyntaxError`→`{}`）仍 rc=0 | `verdict()`：缺件或坏语法 → rc=2；数值复述 → 1；计数复述仍只报不拦；`_consts()` 不再吞 `SyntaxError` |
| 1034 | `toollint` | `_buckets()` 吞 import 失败把工具全归错桶；`check_blender_dep()` 吞后报「0 处分叉」 | `CheckUnavailable` → rc=2 且**不打印正常统计行**；`check_index_coverage` 缺 016 由 1 升 2 |
| 1035 | `status_scan` 14 处 `except` | 接缝读数坏时页面显示 `—`，与「0.0mm」同形 | 逐处分诊：会翻判词者修（接缝坏 → 黄旗 `SEAM_JSON_BAD`），方向安全不动，只隐藏读数补旗标 |
| 1036 | `viewer_serve` 启动期 | 缺 `index.html`/`app.js` 照常监听（全 404）；端口被占 `main` 返 1 被 `__main__` 吞成 0 | `preflight()` 缺壳 rc=2 不 bind；端口占用 rc=2；`__main__` 改 `sys.exit(main(...))`；缺 vendor 只警告 |
| 1037 | `run.py` 三处兜底 | 坏 `asset.json` → `continue` 印「未执行 0」；`known_limits` 读不出与「无限制」同形；`_run_check` 把 2 压成 1 | 坏账本收进 `broken`、总结多一列、rc=2；`known_limits` 读不出打一行原因；`_run_check` 保留 0/2/1 三态 |
| 1038 | UV / 贴图读数全坏 | `_uvreports`/`_texreports` 逐份 `except: pass`，全坏时 `reports: []` 与「没有读数」同形 | 逐份失败收进 `skipped`；全坏写 `error`（含文件名）；一好一坏不判红 |
| 1039 | `_asset_dir_names()` 缓存中毒 | 读 `status.json` 失败把空表写进 60s 缓存 → 一分钟内归属全 null 且修好不自愈 | 失败不写缓存、沿用上次好值并打 stderr；`/api/status` 加 `dirs_error` |
| 1040 | 选版 / Δ 坏读数 | `_selection.json` 坏 → 画「无选版读数，先跑 variant_scan」（错建议，重跑会毁证据）；Δ 坏少一组对比 | 后端 `selection_error` / `diffs` 加 `broken`；前端先判错再画，不劝重跑 |
| 1041 | 进门报告兜底风险行 | `intake_watch.risk_lines` 导入失败退化成「只收 ⚠ 前缀」→ 空 → 绿勾「无风险」；单份读不出使整页 500 | 纯函数 `_intake_rows()`：`risk_source` 自报 `fallback`、兜底不进缓存、单份读不出留 `broken` 行；缓存读出 `deepcopy` 防别名污染 |
| 1042 | P4 收口 | 四类假绿没有统一判据与验收口径 | 提炼两条判据（§二）、退出码口径（§三）、验收口径（§四）与记债（§五） |
| 1043 | `obj_facing` 退出码 | 读失败 / 0 顶点返回 `ok=False` 与「朝向往负」同码 rc=1 | 读失败 / 0 顶点 / blender 无产出标 `refused` → rc=2；剔屑后 <500 点与朝向异常仍 rc=1 |

## 二、两条可复用判据（原 1042 §二）

1. **兜底之后，界面会不会变成「没事」？** 会 → 必须修（补旗标或拒绝执行）；变成「更红」→ 可不动（fail-closed）；只是少一行展示 → 不动。
2. **失败能不能写进缓存 / 写盘？** 不能。读取失败只许记错、打 stderr，不许产生「确定状态」（空表、`null`、`0`、`PASS`）。

判据 1 用来挡「把一件资产的图坏了升级成整棵树拒绝出报表」的方向性错误；判据 2 是 1039 与 1041 共同暴露的「缓存放大 / 别名污染」。

## 三、退出码口径（贯穿各条）

- `rc=0`：检查跑完且通过。
- `rc=1`：检查跑完，有违规（读数选择、阈值超标、朝向异常）。
- `rc=2`：**拒绝执行 / 没判**——缺输入、规格脚本缺失或语法坏、读盘失败、0 顶点、启动期缺壳、端口被占；优先于 1（1033/1034/1036/1037/1043 同口径）。

## 四、验收口径（每批同一套，原 1042 §四）

1. 单测：这批共新增 8 个测试类 30 条（`TestSpecGateVerdict` 8、`TestToollintRefusal` 4、`TestSeamReadingBad` 2、`TestViewerServePreflight` 4、`TestArchivedPlanRefusal` 4、`TestViewerReportsAllBad` 3、`TestAssetDirNamesCache` 3、`TestIntakeRowsHonesty` 4；另有前端 `empty_stats.test.mjs` 23 条、`TestPartmapBrokenReads` 4 条、`tests/test_obj_facing_rc.py` 4 条）。
2. 全量回归逐批 245 → 286 → 290 条全过（约 35s）。
3. js 12 件单测全过。
4. 四闸：`table --check` 0 过期、`docs_lint` 0 问题、`toollint` rc=0、`test_regression` 绿。
5. 真浏览器契约 `viewer/viewer_contract_check.py --fixture` 全通过。
6. 两仓提交 + 推送 + CI 绿（CI 只在工具仓 push 时触发）。

## 五、记债（未修，明码，原 1042 §六）

- `scan_md_pointers` 单文件读失败 `continue`（fail-open，少报悬空）；
- `_split_summary` 的 `None` 一码双义（没测 / 读坏），当前落 `SPLIT_UNKNOWN`，方向安全；
- `_refimgs` 读目录失败回空表（「本资产无参考图」），不进任何判词；
- `_partmap` 的 `*_meta.json` 坏件静默跳过（只影响 part_color 图数量）；
- `/api/uv` 部分坏读数只落 stderr，页面「判词基于剩余几份」仍不可见（1038 只做了全坏）；
- `/api/intake` 的 `risk_lines` 正则兜底仍是 fail-open（已有 `fallback` 自报与不缓存兜底）；
- `toollint` 的 `scripts-increment` import 兜底仍返回空（「新增未收编 0」）。

不改的理由：只影响展示完整性、不翻判词、或全改成 rc=2 会把局部小坏升级成整树拒绝出报表。

## 六、教训（写给下一个改 `except` 的人）

1. **`viewer/viewer_serve.py` 里同形状的 `except: pass` 有十几处，别拿它当补丁锚点**——第一版补丁误匹配 `_partmap` 的同形块，把贴图判断插进部件页函数（1038 §四）；改用函数内独有字符串定位。
2. **索引生成必须在工具仓干净时跑**：`table --write` 数工作树、CI 数已提交树，并行会话留未跟踪 `.py` 时本地绿、CI 红（1034 §五）。
3. **账仓的料要跟着文档一起推**：本机 `docs_lint` 绿、CI 红是「没 push」这一层的常见来源（1042 §五）。
4. **测试必须继承 `unittest.TestCase`**：裸 `def test_*` 被 `unittest discover` 静默跳过，收集到 0 条也不报错（1043 §三）。
5. **垃圾内容写成 `.obj` 时 `load_obj_faces()` 不抛异常，返回 `nv=0`**：只加 `except` 不够，必须单判「0 顶点」（1043 §四）。

## 七、原件索引（12 篇原样在 `_archive/`，编号与节号不变）

- [1032 空态三支收成单源](_archive/1032-empty_stats_single_source_2026-12-06.md) · [1033 spec --check 拒绝执行](_archive/1033-spec_gate_refuses_2026-12-06.md) · [1034 toollint 拒绝判合格](_archive/1034-toollint_refuses_2026-12-06.md) · [1035 status_scan 14 处分诊](_archive/1035-status_scan_except_audit_2026-12-06.md)
- [1036 serve 启动期失败](_archive/1036-serve_preflight_2026-12-06.md) · [1037 run.py 三处兜底](_archive/1037-run_py_except_audit_2026-12-06.md) · [1038 UV/贴图全坏报红](_archive/1038-viewer_uv_texture_bad_2026-12-06.md) · [1039 资产目录表缓存中毒](_archive/1039-dirs_cache_poison_2026-12-06.md)
- [1040 选版/Δ 坏读数](_archive/1040-partmap_broken_reads_2026-12-06.md) · [1041 进门报告兜底风险行](_archive/1041-intake_fallback_visible_2026-12-06.md) · [1042 P4 收口](_archive/1042-p4_wrapup_2026-12-06.md) · [1043 朝向判据 rc=2](_archive/1043-facing_refusal_rc_2026-12-06.md)
