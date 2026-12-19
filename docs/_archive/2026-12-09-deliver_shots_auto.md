# deliver --shots auto：交付那一刻自动留一张「现状图」（2026-12-09）

> 一句话：**把「图只在人记得跑 shots 时才有」改成交付的副作用**——`run.py deliver --shots auto` 在固化 asset.json 之前渲一份四视图 contact 到 `<件目录>/体检图/交付现状/`，manifest 冻结 `checks.shots`（目录 + contact/source 双 sha256 + epoch）；默认关，失败只落 error.log 不拦交付。
> 服役：证据
> 来源：用户「把 --shots 挂到 deliver 的复检分支上，让每次交付自动留一张现状图」
> 状态：现役；落点 run.py deliver --shots / deliver/deliver_shots.py / tools/asset/manifest.py --shots / deliver/deliver_snapshot.py；静态件端到端已验，绑定件等能过拆件闸的件再补

## 一、为什么现在是这一环

图与数的分工已经定死：metrics 回答「差多少毫米」，视差/现状图回答「谁在前、哪一层」。此前图的产生完全靠人记得跑 `run.py shots`，交付那一刻零留痕；下一轮盘点又回到「只有数字、没有图」，然后重新争论「这条边到底撕没撕」。

真正的缺口不是「工具不会看」，而是**证据不随交付自动落袋**。这一轮只补这一段，不改任何判据。

## 二、三条硬约束（照 --g1gate auto / --defects auto 同款）

1. **不拦交付**：渲染失败只落 `deliver_shots_error.log` + 打印，`checks.shots.ok=false`，退出码仍由闸门决定；
2. **不吃生产台账**：`shot.py` 的 `record_hit` 会往 `reports/shot_spec_hits.jsonl` 追行，这里用 `RIGCHECK_SPEC_HITS` 指到临时文件、渲完即删（2026-12-09 已踩过「未隔离账本多出一条指向已删目录的 bare 行」）；
3. **可审计**：`deliver_shots.json` 落 dir / contact sha256 / source glb sha256 / epoch / size / sidecar，manifest 读它冻结成 `checks.shots`——没有血缘，这张图 view_signature 无从认领。

## 三、实测

| 项 | 读数 |
|---|---|
| 单次四视图 512（koharu final_anim） | 47.4s，contact sha `504ac221…` |
| 单次四视图 512（obj8k 58 件） | 30.8s，contact sha `7a32a1ad…` |
| 端到端（obj8k 静态件，split PASS → gate PASS → shots → manifest） | 全程约 1 分钟，asset.json 写出 `checks.shots.ok=true` |
| source sha 与 asset.json `files.glb_sha` | 逐位一致（`8f95c9c7…` / `8ba8cc77…`），血缘可对 |
| 生产账本 `shot_spec_hits.jsonl` | 渲染前后行数不变（28 行），临时账本已删 |
| 12 件交付件快照（`deliver/deliver_snapshot.py --check`） | `SNAPSHOT_IDENTICAL`，默认路径零漂移 |

## 四、用法与代价

```
python _rigcheck/run.py deliver ... --shots auto            # 默认 512、四视图
python _rigcheck/run.py deliver ... --shots auto --shots-size 1024
python _rigcheck/run.py deliver ... --shots auto --shots-front-axis=-Y   # 方向判反的件必须显式给
```

- **默认关**：四视图是 30–50s 量级，不该拖慢每次交付；只在「这一轮要留现状」时开。
- **正面轴**：不给就按骨架自动判；koharu 这类脸在 `-Y`、骨向 `+Y` 的件必须显式 `--shots-front-axis=-Y`，否则 FRONT 拍成后脑勺（与 `shots --front-axis` 同一条教训）。
- 产物跟件走（`<件目录>/体检图/交付现状/`），换机、换工作区都不丢；`palette_panel.png` 是配色标尺，不计视角数。

## 五、改 deliver 之前的现状快照

`_rigcheck/deliver/deliver_snapshot.py` 把 12 件 asset.json + `reports/legacy` 全部交付读数按 sha 钉住：

```
python _rigcheck/deliver/deliver_snapshot.py --out _rigcheck/baselines/deliver_snapshot_2026-12-09.json
python _rigcheck/deliver/deliver_snapshot.py --check _rigcheck/baselines/deliver_snapshot_2026-12-09.json
```

- 退出码 0 = 零漂移；1 = 逐条点名（asset 的 status/bind 变化单独标，因为可能是别路在交付）。
- mtime 不入账：重跑 deliver 必变，会把快照变成假红。
- 本轮的实测时序：加代码前 `IDENTICAL` → 加完代码未跑 deliver 仍 `IDENTICAL` → 跑完 auto（写的是 /tmp 探针件与唯一的探针 id）仍 `IDENTICAL`，生产 12 件一个字节没动。

## 七、同类界面与用量台账（2026-12-09 追加）

`tools/viewer/sheet.py` 是「网格 + 右栏信息卡」类界面的唯一落点（568 行；`contact_sheet` / `preview_sheet` 已并入，`legend_render` 退役）。实际消费者与产物口径：

| 界面 | 入口 | 版式 | 判词来源 |
|---|---|---|---|
| 交付验收 contact | `run.py shots` → `vrt_report.make_contact_sheet` → `tools/viewer/sheet.py --mode index` | 2×2 + 信息卡 | view_selfcheck C0–C6 |
| 交付现状图（本卡） | `deliver --shots auto` → `run.py shots`（同上） | 同上 | 同上 + `checks.shots` 血缘 |
| 绑骨对照表 | `bind/bind_views.py` → `tools/viewer/sheet.py --mode index` | 件 × 状态 × 视角，每格读数 | 每格 metrics |
| 版本对比表 | `shots_compare_sheet.py` | 三态 × 两版 + 判词 | `metrics.json` 同尺 |
| 拆件图册 / spec 预览 | `part/part_sheet.py` / `preview/preview_parts.py` → `--mode panels` | 图 + 数据卡 | part_suite / spec 自检 |

历史频率（按文件盘点，12-09 18:00）：`reports` 里 `contact_sheet*.png` 134 张（fixture 108 / 生产 shots 12 / legacy 7 / vrt 4），`*_sheet.png` 全仓 199 张（12-08 一天 149 张，12-09 后新增 20 张）。结论是**排障高频、交付低频**——图不缺工具，缺的是交付时的自动留痕（本卡就是在补这一环）。

从本轮起，`tools/viewer/sheet.py --caller` 每次成功出图往 `reports/sheet_usage.jsonl` 记一行（失败不记），`tools/viewer/sheet_usage.py` 按 caller 汇总：

```
python _rigcheck/tools/viewer/sheet_usage.py            # 谁在调、调多少、最近一次
python _rigcheck/tools/viewer/sheet_usage.py --json out.json
```

实测（隔离账本）：`run.py shots` 一轮 → `vrt_report index×1`，路径与 sha 齐；出图失败（index 缺 rows/columns）→ 0 行。以后回答「这套界面谁在用」不再靠 `find -newermt` 数文件（那会把 fixture、重渲、归档重复计数）。

## 八、新件默认开 + 现状图体检（2026-12-09 追加）

- **触发策略改了**：`--shots` 留空时，`--out` 指向的 asset.json 不存在（=这件第一次交付）自动按 `auto` 走；老件重交付仍默认关。判据写在 `run.py::_resolve_shots_mode`，单测覆盖三种组合。
- **体检入口**：图落在 `<件目录>/体检图/交付现状/`，`shot_audit --root reports/shots` 扫不到，所以单列一支：

```
python _rigcheck/deliver/deliver_shots_audit.py --root rigcheck-dist --json out.json
```

三问：`contact_sheet.png` 与 `deliver_shots.json` 在不在；contact 的 sha256 与账是否一致（防手改）；账里的 `source_sha256` 是否等于同件 `asset.json` 的 `files.glb_sha`、`checks.shots.contact_sha256` 是否与盘上一致。

| 判词 | 条件 |
|---|---|
| PASS | 图文账三方一致 |
| WARN | 渲染失败有账无图；老件未冻结 `checks.shots`（预期，不该判红） |
| FAIL | 缺账/缺图/图被改/血缘不符 |

实跑：`rigcheck-dist` 当前 0 处（12 件老件尚未重交付），判 OK。四档判词由 `tests/test_deliver_shots_audit.py` 7 条用例钉住。

## 九、端到端验证：新件 + 绑定路径（2026-12-09 追加）

老件全 `SPLIT_FAIL_REGEN`，所以绑定路径一直没验过。改用 obj8k 拆件当「新件」跑了一次完整 deliver（`--shots` 留空）：

```
python _rigcheck/run.py deliver --asset e2e_new \
  --blend "rigcheck-dist/千恋万花-鞍马小春/私服/绑定工作区（obj-8K 重绑）/bind_koharu_obj8k_split.blend" \
  --glb  ".../bind_koharu_obj8k_split.glb" --out /tmp/e2e_new/asset.json --shots-front-axis=-Y
```

- 总耗时 **1m38s**，其中现状图 **53.5s**（四视图 512）；`asset.json` 不存在 → 默认 auto 生效，五行日志 `复检：交付现状图（--shots auto）`。
- 链路 1/5 SPLIT_PASS → 2/5 glb_gate PASS → 3/5 check_bind（bind 路径） → 4/5 probe_deform 23.3s（FAILED_POSES 82/438，koharu 权重老债） → 5/5 glb_probe 5.0s（无 action，anim 为空）。
- `deliver_shots_audit --root /tmp/e2e_new` → **[PASS]**：contact sha 7a32a1ad…、`source_sha256` = `files.glb_sha` 8ba8cc77…、`checks.shots` 已冻结。这是这套工具第一次拿到端到端 PASS 的样本。

顺带补了体检的**分母**：原来只数「有图目录」，12 件老件无图会让判词显示「0 处 OK」，读起来像全仓健康。现在多一行「交付件覆盖：0/12 件有图，缺 12 件（老件未重交付）」，`--json` 也拆成 `{"dirs": [...], "uncovered": [...]}`。

## 十、分母的答案：12 件老件今天全部补不了图（2026-12-09 追加）

现状图覆盖 0/12，不是「忘了跑」，是这 12 件在当前闸下都不合格。用 `deliver/deliver_whitelist.py` 实测（GLB 走 `probe_glb` 3–4s/件，源 blend 走 `run.py splitgate` 7–8s/件，不估）：

| 档 | 件数 | 含义 |
|---|---|---|
| REDELIVER_OK | **0** | 可直接重跑 deliver 补图 |
| RESPLIT_NEEDED | **0** | 重导即可 |
| REWORK_NEEDED | **1** | 莲 `ch_lian`：源 blend 105 件，但 103/104 未绑定、最大件占 50% 顶点——是 tripo 碎件，不是拆好的绑定形态 |
| REGEN_NEEDED | **5** | 丛雨/茉子/芳乃/小春/露华：源 blend 与交付 GLB 都是 1 件整模，拆不开，只能回生成端重出 |
| HISTORICAL | **6** | 两份独角兽的交付件已清仓丢失（12-03 记账）；蕾娜/所长/百可花/静羽心愿的 asset.json 根本没有 `files` 字段 |

关键反例是莲：只看「blend 105 件」会误判成 RESPLIT_NEEDED，实测重导出后 `splitgate` 判 `SPLIT_FAIL`（G2 大头 + G5 无绑定）。所以白名单判档必须看 blend 的**门禁判词**，不是件数。

结论：分母 0/12 短期内无解，除非接受「历史件」标记；`deliver_shots_auto` 的价值只在**新件**和**重出件**上兑现。快照：`_rigcheck/baselines/deliver_whitelist_2026-12-09.json`。

## 十一、12 件老件标历史（2026-12-09 拍板）

拍板：不再追 12 件老件的现状图，全部标「历史件」，从体检分母里摘出去。台账是 `_rigcheck/baselines/deliver_historical.json`，由白名单一次生成：

```
python _rigcheck/deliver/deliver_whitelist.py --root rigcheck-dist --mark _rigcheck/baselines/deliver_historical.json
```

台账每行 `dir/asset/level/why`，理由保留判档依据（6 件 HISTORICAL 是文件丢失/无 files 字段，5 件 REGEN 是整模，1 件 REWORK 是 105 件未绑碎件）。体检默认读它：

```
python _rigcheck/deliver/deliver_shots_audit.py --root rigcheck-dist
# 交付件覆盖：有图 0 / 标历史 12 / 待补 0（共 12）
```

规则：**重出或重拆之后再删台账对应行**，否则那件重交付出的图会被这条历史标记从分母里吞掉。`--historical` 可换路径（测试用）。

## 十二、补上 3/4 视角（q34）：四正交看不见的那条斜向（2026-12-09 追加）

动因：行业 turnaround 的标准第五视图是 3/4（前/3-4/侧/后），它的作用是暴露「两个正交极端都成立、转到中间才走形」的体积问题；我们的裙腰撕裂和染色管网层间错位，最清楚的一帧恰恰是 3/4。

改动三处，视图数量 4 → 5：

| 位置 | 改动 |
|---|---|
| `shot/shot_turnaround.py` | 渲染循环加 `("q34", q34_dir(front, side))`（45° 平分向）；取景改走 `shot_framing.ortho_frame`；`tool_rev` 4 → 5 |
| `tools/viewer/vrt_report.py` | 5 视图排版 3 列 3+2 单页（2 列会切出 `contact_sheet_p2`，而交付只认首张）；末行空位按「版式空位」留白，不画 MISSING / 视图名 |
| `shot.py` | `assets --strict` 的「视图必须 4」改 `views < 4` 才红（rev5 新件 5 张、老件 4 张都合格） |

取景口径单独下沉成 `shot/shot_framing.py`（纯计算不 import bpy）：正交框 = max(相机右轴投影宽, 上轴投影高) × 1.15。立姿角色 q34 与四视图同档，才谈得上「同尺度可比」；宽帽/深裙时自动放宽。

实测（obj8k，512）：**5 帧 69.2s**（原四视图 53.5s），q34 与四正交同一档视野；C1 顶差/底差 0/0、C3 镜像 IoU 0.993 不变——`view_selfcheck._ORTHO` 本就只含四个正交视图，q34 不参与 C1/C3，判词不被污染；`shot_manifest.view_order = front/left/right/back/q34`，`qa_verdict=pass`。

留白处曾画成「MISSING c2」，读起来像一格失败证据；已改成空白格 + 不画视图名（sheet 的 `allow_blank`）。

测试：`test_shot_turnaround` 6 条（取景/方向纯函数）、`test_vrt_report` 增 5 视图单页用例（11/11）；回归 354 条仍只 viewer 那条 1 红。

## 十三、图是网格，但骨骼信息不缺位（2026-12-09 追加）

拍板口径：不给骨骼截图（armature 不进最终渲染；骨代理叠加要双倍渲且只证「骨在这儿」），但**骨骼读数必须跟着图一起落盘**，避免「图里没有 = 信息没有」。

- `shot_turnaround` 把骨架事实写进 `pose_sidecar.json` 的 `rig`：`armatures / armature / bones / bones_deform / bones_def_named / meshes / meshes_weighted / meshes_armature_mod`，并打一行 `RIG armatures=… bones=…`；无骨架件记 `armatures=0` + `note=静态件`，读不出记 `error`（不让静默缺省）。
- `vrt_report` 读 sidecar，把 `rig` 与 `pose {hash, mode}` 放进 `contact_index.info`；
- `sheet` 信息卡新增「RIG / 骨骼」块：`armatures 1 · bones 73（DEF 73 / deform 73）`、`meshes 59 · 带权重 58 · 骨骼修改器 58`、`pose 6a5301e8…（as-saved）`。

实测（obj8k，五视图）：信息卡读数为 73 骨 / 59 网格 / 58 带权重（差的那 1 件是卡片件，无顶点组），与 `weight_slot_fix` 后的对象表一致。

这套的分工写死在流程里：**网格图答「形状走没走样」，RIG 块答「骨架规模与绑定覆盖」，JSON 答「差多少毫米」**——三者各管一段，任何一段不出现就算缺信息。

## 十四、抬头信息统一：图离开会话也要读得懂（2026-12-09 追加）

判词、关键数、sha、工具版本、时间，以前散在图外的 stdout 与 JSON 里；把图发给别人或过两周再看，只剩「一张网格图」。这一轮给四个截图工具补同一行抬头，口径下沉成纯函数 `shot/shot_meta.py`（不 import bpy / PIL）：

\`\`\`
资产 · 判词 · 关键数 · sha <前8> · 工具 rev · 时间 [· extra]
\`\`\`

- 缺项跳过、不伪造；时间恒在；sha 只取前 8 位（全值仍在 sidecar / manifest）。
- 装不下一行时按「·」折两行（宁可占两行，也不截掉时间）。

| 工具 | 抬头落点 | 内容来源 |
|---|---|---|
| \`shot_turnaround\` | \`pose_sidecar.json\` 写 \`source_name/source_sha8/tool_rev/rendered_at\`（rev 5→6） | 源 GLB 绝对路径的 sha256 |
| \`vrt_report\`（contact） | \`contact_index.info.meta\` → 信息卡首行；标题也用资产名（不再是临时 outdir 名） | 读 sidecar，判词取 C0–C6 |
| \`bind_views\` | \`doc["info"]\`（subtitle/meta/rig/extra）+ 信息卡；打印 \`VIEWS META worst=…\` | 每格 \`max_mm\` 取最坏一格；骨架规模 |
| \`part_sheet\` | 页眉第二行（难度/空间/单部位三套图册同一行） | \`FAIL n/总格 · gate mm\` |
| \`shots_compare_sheet\` | 顶部一行（三态对照表） | \`tag · gate mm · 判词\` |

信息卡同时补了「没有就不画」：无几何读数时不画空表头 \`VIEW GEOMETRY\`（bind_views 的 mm 读数在每格标题里）、判词为空不画「判词」行、无 profiles 不画空坐标图、无 checks 不画 \`CHECK DIGEST\`/\`ANCHOR\` 的空壳——空壳比缺省更像 bug。

实测：
- 五视图 contact（obj8k 512）：\`bind_koharu_obj8k_split · WARN · 5 images · sha 8ba8cc77 · shot_turnaround rev6 · 12-09 21:05\`（折两行）；sha 与 \`files.glb_sha\` 一致。
- \`bind_views --preset parts --views front,right\`（约 6s）：卡面 \`armatures 1 · bones 410（DEF 73 / deform 73）\`、\`meshes 58 · 带权重 58 · 骨骼修改器 58\`，抬头带 sha \`d9acff9f\` 与 rev3。
- \`part_sheet\` 老样本（.work/bind_2026-12-08/diag/part_suite）：页眉 \`diag · PASS · 0/12 格 FAIL · gate 10.5mm · part_sheet rev1 · 12-09 21:03\`。
- \`shots_compare_sheet\` 用合成三态图验版式（真实 metrics 样本本轮没找到，字段全部按缺省跳过），抬头正常。

测试：\`test_shot_meta\` 6 条（\`meta_line\` 顺序/缺项跳过/空 sha/短 sha、\`footer\` 不改像素），\`test_vrt_report\` 12/12（含 sidecar→info 透传），\`test_sheet\`、\`test_shot_turnaround\` 全绿；回归仍只 viewer 1 红。

**同日第二轮：把抬头铺到剩下三件工具，并修掉两处「抬头说错话」**

- \`part_suite\` 落盘加 \`asset / source_sha8 / generated\`（来自 \`bpy.data.filepath\`），\`part_sheet\` 页眉随之能带 sha；老 \`part_suite.json\` 没有这些键就只显示目录名，不补造。
- \`eyediag_draw\`：右栏标题下加一行抬头（\`02C_eyelid_open.blend · EYEDIAG_OK · sha a4b84d66 · eyediag · 12-09 21:25\`）；rev 已在下一行「正交 … rev」里，抬头不再重复，否则两行 rev 互相打岔。
- \`preview_parts\` 页脚补 \`sha d9acff9f  when 12-09 21:28\`（实测 obj8k 两视图，5.2s）。
- \`shots_compare\` 的抬头/图例语义**被真实样本纠正过一次**：最初以为 \`now.red\` 是阈值、把图例改成读 \`red\`，真跑一帧（obj8k，\`DEF-spine z:30\`，max 22.4mm，红线 9 条、橙 205 条）才看清 \`red\` 是**超线边数**、\`red_mm\` 才是**阈值（2×gate）**。最终：抬头写 \`max 22.4mm · red 9 / 橙 205 · gate 9.0mm\`，图例仍按 \`red_mm=18\`；抽成纯函数 \`header_lines()\` 由 3 条测试锁住（阈值不是计数、资产取 blend 名不是目录名、缺 \`red_mm\` 回落 2×gate）。
- \`shots_compare_sheet\` 状态不足三态时不再留第三个黑格（宽随状态数收）；抬头资产名改取 \`rep["blend"]\` 的文件名，真实样本的 \`/tmp\` 目录名不再冒充资产。
- \`shot_meta.meta_line\` 修一处悬空：只给 tool 不给 rev 时，原会输出「eyediag rev」半截；现在有 tool 无 rev 就只写 tool（\`test_shot_meta\` 增 1 条锁住）。

- **摆姿自检（\`shots_compare\`）**：渲完 \`now\` 前先比 rest/now 顶点最大位移（\`shot_framing.max_disp_mm\`，米→毫米）。<0.1mm 直接 \`POSE_NO_EFFECT\` 退出码 2，不再产出「两张一模一样的对照图」；确认要拍静息对照加 \`--allow-static\`。实测：\`--mode local\` 0.000mm（rc=2，只剩 rest 图）；\`--mode world\` 31.163mm 正常出图（max 22.4mm、红线 9 条）。这条把上一轮「local 模式静默空摆」的坑变成了显式失败。

**拿最近生成的件实测（甜品店服 \`koharu_dessert_2k_refit_bind\`，2026-12-09 10:43 生成）**

- 摆姿 \`DEF-spine X45\`、world 模式、512：\`红线 20 橙 44 max 38.3mm\`（pose_move 107.0mm），三态表里能直接看到腰前屈与围裙/裙片拉伸；读数与 \`checks.deform_probe\` 同口径（该件 known_limits 记 spine X±45 最坏 spike）。
- \`--preview\` 加 1 环（.017 z0.42–0.62）**只补新边、老边拉伸不变**：20/44/38.3 与现状逐项相同 → 新增 \`PREVIEW_NO_EFFECT\`：清掉旧 expected 图、不写预期态，避免「预期＝现状」被当改善证据。
- 加 \`--preview-smooth 3\`（环线代理上做 3 轮权重平滑）才有真实预期：**19/29/37.1mm**，静息峰值 69.5→68.2mm；expected 标题不再带 \`_PREVIEW\` 代理件名。
- 复现：\`blender -b <blend> -P _rigcheck/tools/viewer/shots_compare.py -- --outdir /tmp/x --tag dessert_x45 --pose "DEF-spine:x:45" --view side --res 512 --mode world --dist 1.6 --preview "<obj>.017:z:0.42:0.62:1" --preview-smooth 3\`，再 \`python _rigcheck/shots_compare_sheet.py --dir /tmp/x --tag dessert_x45 --view side\`。

## 七、形变归因：灰模 / 骨色 / 隔离件

贴图渲染会把轮廓拉伸藏进布料花纹里，看「人体怪不怪」只能靠猜。`shots_compare` 新增三个开关，同一姿势、同一机位才能互相印证：

- `--shade clay`：142 件全换中性灰（0.55 灰、roughness .62），只留形体与光照。第一眼该看的是它。
- `--shade bones`：按每顶点主权重骨上色（红=脊柱链、绿=腿、蓝=臂、黄=裙/布骨、灰=未绑或其余），看「这一块到底被哪根骨拖走」。
- `--hide <前缀[,前缀]>`：渲前 `hide_render`，读数与图都只算剩下的件，用来定量「哪一件贡献了多少」。
- `--shade wire`：线框替面（thickness 1.8mm），看被拉长的具体边；142 件较重，只在锁到单件后再开。

**甜品店服 `DEF-spine X45` 实测（side / world / 1.6m）**：现状 `红线 20 · 橙 44 · max 38.3mm`；灰模下背后的尖刺肉眼可见；骨色图显示裙子上半截归脊柱、下摆归裙骨，腰线上下是硬剪；`--hide .017`（14155v「上衣裙」）后同一姿势变 `红线 0 · 橙 4 · max 10.7mm`——**96% 的异常来自这一件**，不是腿、不是鞋，也不是「裙子形状本身」。.017 里跨腰的肩带/背片一段挂脊柱、一段挂裙骨，单关节 45° 一折就被拉成触手。

复现：`blender -b <blend> -P _rigcheck/tools/viewer/shots_compare.py -- --outdir /tmp/x --tag clay45 --pose "DEF-spine:x:45" --view side --res 512 --mode world --dist 1.6 --shade clay`（bones 换 `--shade bones`，隔离加 `--hide "<obj>.017"`）。

**通用改法试了三版，都不成立（2026-12-09 夜）**：`--heal-smooth N` 对跨腰件整体做权重扩散（限 4 影响），6 轮只把橙区 44→27、max 38.3→36.0，红线仍 20；`--heal-loops 1` 只在权重跳变 >0.35 的边上补环，这件只找到 46 条，红/橙几乎不动（20/30/36.5）。把髋线以下的脊柱权重硬改到裙骨更糟（33/152/37.8）——髋口出现新断层。原因：这件的问题不是权重跳变，而是整块裙面跟着腰/胸刚性转，裙摆又钉在裙骨上，45° 单关节下就是一块板绕腰折；权重怎么抹都只是把橙区挪位置。结论：`--heal-*` 保留为诊断实验开关（默认关），不作为修法；真要修得动裙子拓扑/加裙骨梯级（下一轮专项）。

## 八、测法更正：单骨 45° 是假弯

`pose_util.mute` 只静音被摆那根骨的约束；这件 rig 的 `DEF-spine.001/.002/.003` 各自挂着 `COPY_TRANSFORMS → tweak_spine.*`，父骨转了 45°，子孙照样被约束钉在原方向（只跟到平移）。于是早前「`DEF-spine X45`：红 20 / 橙 44 / max 38.3mm」其实是**只转了下段、上身没跟着弯**的假读数。

`shots_compare` 现在默认 `--chain-mute 1`：摆 `DEF-*` 时自动静音整条子孙链的约束，让弯真的传下去。同一姿势重测（甜品店服，side/world/1.6m）：**红 181 / 橙 495 / max 69.5mm**，灰模下后背整片炸成碎片——这才是 45° 单点折腰的真实读数。改成三节共 15°（5°×3）：**红 0 / 橙 4 / max 15.8mm**，整件正常。

所以「动起来怪」的归属要分两层：45° 单点折腰既超出这件连体衣（14,155 顶点单岛、从胸连到摆）的承受范围，也不是日常动作；walk 账上 max 5.88mm 本来就正常。真要在 45° 下好看，得在腰线把衣服拆成上/下两件或加腰带缝份（建模级），权重抹不平——`--heal-smooth`、`--heal-loops`、`--skirt-grad` 三个通用改法在真弯下全部更差（181→200 红线），已留作诊断开关、默认关。

## 六、没覆盖的

- **绑定件全链**没跑通端到端：现有 12 件交付 GLB 在今天的新拆件闸下全是 1 件（`SPLIT_FAIL_REGEN`），重跑 deliver 会在 1/5 就被拒；这不是本轮的回归，是「老件不可复现」那条旧债。静态件路径（obj8k 58 件）已端到端验证，绑定件路径的代码与静态路径共用同一个 `_deliver_shots` 与同一段 `--shots` 透传，等有能过拆件闸的件再补一次实测。
- stereo_pair（抖动/红青/并排）**没有**挂进 deliver：单次交付多渲一对 L/R，成本收益不如抖动 GIF 现场看，等 1–5 稳定再谈。
- 现状图只回答「长什么样」，不替代 metrics 的毫米读数，也不替代验收判词。
