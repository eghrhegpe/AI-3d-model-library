# 1198 · 截图链语义审计与 status 口径收口（2026-12-09）

> 一句话：**`status` 只量证据信封，不量 QA**。本轮给 `shot_manifest/v2` 加 `status_scope="evidence"` 与 `evidence_status` 镜像，`shot_audit` 并列汇总并检测漂移；同时更正上一稿「grid 判据已过期」的错误结论——判据早已换成 sidecar，BLOCKED 只是 e3 段还没有新行。
> 服役：现役
> 来源：用户「看看项目位置，你能不能继承上述对话」→「试试看」
> 状态：2026-12-09 两刀收口：`status_scope`/`evidence_status` 落地；`contact_index` 升 v2（几何只留引用）。实测为当日重跑

工程：`~/dev/AI-3d-model-library/_rigcheck`（独立仓库，master）。
本文替代上一轮留在会话目录里的同名草稿（`38458855970923010/screenshot_tooling_semantic_audit_2026-12-09.md`）。

## 结论

`grid` 退役后 `shot.py hits` 的判据**已经修好**，不是过期判据：`covered`/`full` 已改为看 `pose_sidecar.json`，`CURRENT_EPOCH=e3`，旧的 `grid_emitted` 只作历史字段。

当前 `shot.py hits` 仍报 BLOCKED，原因是 **e3 段还没有新行**（`ev=e3:0/0`），下一次带 sidecar 的渲染才开始填。旧草稿把这条写成「判据本身已过期」，与 §1 自相矛盾，此处更正。

## 本轮改动：status 只代表证据信封

`shot_manifest/v2` 新增两个加法字段（不升版本，加法字段不升）：

| 字段 | 含义 |
|---|---|
| `status_scope` | 恒为 `"evidence"`，声明 `status` 的度量范围 |
| `evidence_status` | `status` 的规范名镜像，两者应恒等 |

口径：

- `status = verified` 只表示「四视图齐 + selfcheck 在」，**不表示 QA 通过**。
- 验收结论只看 `qa_verdict`。生产 12 件当前是 `verified + pass`，所以过去不炸；但 fixture 里确实存在 `verified + fail`，说明混读会误导。
- `shot_audit --root` 现在同时输出 `status`（原始字段）与 `evidence_status`（规范口径）与 `qa_verdict`，并新增 `status_scope_drift`：两者不等或 `status_scope` 非 `evidence` 时进 warnings，不再静默。

改前已备份 12 件原清单到 `reports/archive/status_scope_2026-12-09/`（`reports/shots` 不在 git 跟踪内，没有版本回退）。

## 当前实测（本次重跑，非引用）

| 项 | 实测 |
|---|---|
| 生产资产 | 12 件，12 contact，12 sidecar，12 manifest |
| `_grid.png` | 0 |
| manifest 合计 | 67,672 B（加字段前 66,940 B，+732 B / +1.1%） |
| contact_index 合计 | 124,688 B |
| `shot_audit --root` | errors=0，warnings=2 |
| `layout.status` / `evidence_status` / `qa` | `{verified:12}` / `{verified:12}` / `{pass:12}`，drift=[] |
| `dual_evidence_audit`（12 件） | 12/12 PASS |
| `tests/test_regression.py` | 353 OK（expected failures=6） |
| `shot.py hits` | BLOCKED，`ev=e3:0/0(0%)`、`covered 2/20` |
| koharu 朝向 | `front_dir=[0,-1,0]`、`front_source=manual_override` |

剩余 2 条 warning 未变：顶层 `reports/vrt` 14 个历史 fixture 目录、5 个测试仍引用 `visual_proof` 路径（删链前必须先清这两处）。

## 本轮改动二：contact_index 升 v2（几何只留一份）

- `CONTACT_INDEX_SCHEMA = "contact_index/v2"`。硬约束：有 `info.selfcheck` 引用时，`info.views` 必须缺省。
- 写入端：`vrt_report.index_violations()` 在落盘前检查，违约直接 `ValueError`，宁可不产卡也不产两套几何。
- 审计端：`shot_audit --root` 同时对同一组合报 error（写入硬拒 + 审计兜底）。
- 读取端不变：`tools/viewer/sheet.py` 仍按「有 views 用 views，否则读 selfcheck.views」取几何。
- 12 件生产清单已从 v1 就地升到 v2（无 `info.views`，只改 `schema`），改动前备份在 `reports/archive/contact_index_v1_2026-12-09/`；合计仍 124,688 B，零字节变化。

## 实测：真渲一轮验写入路径

单测覆盖不到的「有 `geometry_ref` 的真实渲」用一件资产走通：丛雨刀服 `congyu_jindoufu_v4.glb`（7.5M，无 spec，走 legacy `shot_turnaround`），512px、输出到 `/tmp/v2verify`（不碰生产目录）。

- 渲染 43.4s，四视图齐，`SELFCHECK PASS`（C0–C6 全 pass，C3 IoU 0.994、C5 IoU 0.831）。
- `contact_index.json`：`schema=contact_index/v2`，`info` 里**无 `views`**、有 `selfcheck` 引用 → 写入端没有触发硬拒。
- `contact_sheet.png` 正常出图（1518×1178），说明 `tools/viewer/sheet.py` 在「只有 selfcheck 引用」时仍能取到几何。
- `shot_manifest.json`：`status=verified`、`status_scope=evidence`、`evidence_status=verified`、`qa_verdict=pass`。
- `shot/shot_audit.py /tmp/v2verify`：条目 5 / 硬错 0 / 告警 0。
- 生产目录 `reports/shots/congyu_jindoufu_v4/` 的 `contact_sheet.png` mtime 未变（20:39），确认未覆盖。

## 本轮改动三：入口税再降两个 verb

`shot.py` 的自我定位是「截图栈唯一入口」，但上轮实际用的时候撞到两个缺口：

| 之前 | 现在 |
|---|---|
| `shot.py audit` → `invalid choice`，审计得记另一条命令 `shot/shot_audit.py` | `shot.py audit [目录\|--root reports/shots] [--json]`，转发同一实现 |
| `shot.py list` 只列 spec（还没渲的图），看不到已落盘资产的状态 | `shot.py assets [--root] [--json]`：一件一行，视图数/信封/QA/sidecar/卡版本/生成时间 |

`assets` 只读 manifest 与 contact 摘要，不重算几何（重算是另一条账）。实测 12 件：`4/4 verified pass 有 contact_index/v2`，sidecar 缺 0；带 `--json` 可机读。中文资产名的列宽按全角 2 列算，不再错位。加 `--strict` 后只闸结构完整度（视图 4/4 + sidecar + 卡 v2），任一不合格退出 1；QA 过不过仍归 `qa_verdict`，不在这道闸里判。生产 12 件实测 `STRICT 通过`。

回归：`test_shot_contract` 33 → 38（新增 verb 注册、摘要读取、旧清单回退、空目录退出码、strict 闸）；`test_regression` 353 OK 不变（该文件不在总套内，单独跑）。

## 本轮改动四：render 记账目录与引擎单源（真 bug）

`shot.py render` 不传 `--outdir` 时，引擎按 `spec["output"] or reports/shots_spec` 落图，但记账只用 `--outdir` 数视图 → `outdir=""` → `views_emitted=0` → **`covered` 恒 False**。图渲了却不进台账，这是 e3 段长期 0/0 的直接原因之一。

修法：新增 `_spec_outdir(s, outdir)`，显式 `--outdir` 优先，否则用 spec 的 `output`（相对路径按仓库根），与 `shot/shot_engine.py` 同一口径；记账、sidecar 检查、视图计数都从这一处取目录。

实测（临时账本 `RIGCHECK_SPEC_HITS=/tmp/hits_check.jsonl`，不污染生产）：

- `shot.py render --asset 千恋万花-丛雨 --spec four_view_gray --size 512`：`SHOT_OK` 4 视图，3.2–4.5s。
- 台账行：`epoch=e3`、`spec_hit=True`、`rendered_by=spec`、`views 4/4`、`covered=True`、`sidecar_emitted=True`。
- 临时账本汇总：`covered=1 full=1 ev=e3:1/1(100%)`（修前同样这次渲染会记成 covered=False）。

顺带：上一轮渲 `/tmp/v2verify` 时未隔离账本，生产账本多出 1 条指向已删目录的 bare 行；已删除，备份 `reports/shot_spec_hits` 原样留在 `/tmp/shot_spec_hits_backup_2026-12-09.jsonl`，恢复到 `runs=21 / bare=19`。

渲速对照：legacy eevee 512 四视图 43.4s，spec 灰度 512 四视图 3.2–4.5s。灰度档快约 10 倍，是 shading 与启动参数的差别，不是并行化收益——「提速」这条要先证明是不是同一个量，别拿两个档位比。

## 本轮改动五：第三件 spec + 绑定核验

上 spec 之前先查「绑定到底成不成立」，用 `glb/glb_gate.py ../rigcheck-dist` 扫 15 件（含非交付）：

- **结构**：全部 `weight_sum_range = 1.000~1.000`、`unweighted_vertices = 0`、`max_influences ≤ 4`、`anatomy verdict = OK`；`PASS 13 / WARN 2 / FAIL 0`。
- **两个真问题**（WARN 只报其一）：
  - `matsuri_tripo_animated.glb`：`max_influences = 1`——每点只吃一根骨，关节处会硬折，属硬绑定而非平滑蒙皮。
  - `koharu_dessert_2k_refit_bind.glb` 与 `koharu_tripo_refit_final_anim.glb`：35 骨版本 `toe 整族 0 权重`，脚趾链在引擎里不会动。
- 结论：**「绑上了」成立，「绑好了」不成立**——权重数据合法但有两处质量缺口，动画资产还得看实际形变。

第三件 spec 选芳乃（73 骨、权重全绿、带 5 段动画，系列 `千恋万花: +Y` 已实测登记）：

- 新文件 `shots/specs/验收/four_view_gray_fangnai.yaml`，`asset: 千恋万花-朝武芳乃`。
- 实测 `shot.py render --asset 千恋万花-朝武芳乃 --spec four_view_gray_fangnai --size 512`：3.45s，四视图齐，`SHOT_OK`。
- 台账（临时账本）：`epoch=e3`、`rendered_by=spec`、`4/4`、`covered=True`、`sidecar=True`。
- 目检：front 为正脸、back 为后脑勺，`+Y` 与注册表一致。

spec 覆盖从 2 件（丛雨、莲）扩到 3 件；`hits` 的 `命中资产` 上限随之抬到 3，但生产账本仍不加行（临时账本隔离，不制造突击账）。

## 本轮改动六：形变体检（数据合法 ≠ 形变可用）

新增 `_rigcheck/deform_extreme_probe.py`（Blender 入口，只读）：导入 glb → 指定骨绕局部 X 旋转 N 度 → 取 evaluated mesh → 逐边比较「变形后长度 / 静止长度」，跨主骨的边单独统计。

`DEF-shin.L` 弯 60° 对照：

| 资产 | 影响数 | p99 | max | >2x 边 | >10x 边 | 跨骨边 max |
|---|---|---|---|---|---|---|
| `matsuri_tripo_animated` | 1 | 4.595 | **166.86** | 1015 | 338 | 166.86 |
| `fangnai_sym_animated` | 4 | 1.26 | 10.44 | 69 | 1 | 2.85 |

读数解读：p50/p95 都是 1.0（绝大部分点刚性跟随，正常）；差异全在尾部——单影响资产的跨骨边被拉开 166 倍，等于膝关节撕开；4 影响资产同一位置只到 2.85 倍，是平滑过渡。

视觉证据（膝部特写，同一机位同一角度）：
`_rigcheck/reports/analysis/deform_extreme_2026-12-09/knee_matsuri.png`（膝部硬折 + 袜口锯齿）、`knee_fangnai.png`（平滑）。

结论：`matsuri_tripo_animated` 属「能绑不能弯」——静止四视图完全正常，一旦做动作膝部撕裂。它适合当静态展示件，不适合当动画件交付。

探针未注册进 `run.py`（该文件此刻有其它会话在改），用法：
`blender -b --factory-startup -P _rigcheck/deform_extreme_probe.py -- <glb> <bone> <deg> [--json out]`

## 本轮改动七：源在哪、能不能救（修复试验）

**源本身的状态**（直接开 .blend 读，不是猜）：

| 资产 | 骨架 | 顶点数 | 影响数分布 | toe 权重和 |
|---|---|---|---|---|
| `matsuri_tripo_animated.blend` | 410 骨（DEF 73） | 25,817 | **{1: 25,817}** | L 3.0 / R 205.0 |
| `koharu_dessert_2k_refit_bind.blend` | 222 骨（DEF 35） | 13,576 + 7,432 | {1:105, 2:1720, 3:5104, 4:6647} 等 | **L 0 / R 0** |

结论：茉子的单影响是**源就单影响**，不是导出压的；小春相反，源是多影响，只有 toe 两组是 0。

**修复试验 A（茉子，几何法）**：Blender heat 求解在这个网格上直接失败（0 点拿到权重）。改用「到 DEF 骨段距离四次方反比取 top3 + 沿边 Laplacian 平滑 3 轮」，导出后复测：

| 关节（角度） | 原 max | 重算后 max | 原 >2x | 重算 >2x |
|---|---|---|---|---|
| thigh 45° | 191.3 | 64.2 | 1736 | 729 |
| shin 60° | 166.9 | **6.09** | 1015 | 43 |
| upper_arm 45° | 533.8 | 176.9 | 1750 | 2063 |
| forearm 60° | 457.1 | 152.7 | 1599 | 1219 |
| spine 20° | 166.9 | 25.5 | 1184 | 498 |

膝部目检：`knee_fixed.png` 平滑，已无锯齿撕裂（对照 `knee_matsuri.png`）。副作用：弯小指 40° 时腿部有 1 个顶点位移 5 mm（原线圈 0）。

判读：**方向对，质量不够**。膝/髋降到个位数~两位数，但肩和肘仍有 150–180x——几何最近骨法在 A-pose 手贴腿时会焊手指，这正是 `weight_rebind` 文档里记过的坑。要交付得走件级骨白名单 + 逐件 reheat，不能靠一刀切的距离权重。

**修复试验 B（小春 toe，未成立）**：`DEF-toe.L` 只有 4.2cm、位于足尖，脚部主导顶点的投影参数 `t` 全为 0（都在趾骨起点之前），距离最近也有 12.6cm。自动分配没有可用的前段区域，必须手选顶点或按鞋型分件画——自动转移这条否掉。

**结论**：两件都不是“再跑个脚本就好”的量级；茉子要重绑（可行但有工作量），小春 toe 要手动。已把试验脚本与读数归档在 `_rigcheck/reports/analysis/deform_extreme_2026-12-09/`（含 `geom_reweight_trial.py`），生产 blend/glb 一律未改。

## 本轮改动八：`weight_rebind --rebuild` 试跑（单件全身网格不适用）

`weight/weight_rebind.py` 此时已提交、工作树干净，可直接用。在副本上跑两条：

| 跑法 | 结果 |
|---|---|
| `--rebuild --k 4 --power 4 --roles --smooth 6` | 角色判成 `skin_shell`，`parts=1 max_inf=4 min_sum=1.0`，但**臂骨权重为 0**（`DEF-upper_arm.L`/`forearm.L`/`hand.L` 全是 0） |
| `--rebuild --k 4 --power 4 --smooth 6`（不带角色） | `no_zone=['Matsuri_Tripo_Body']`，结果同上，仍只有 23 根骨挂上权重 |

对照原始：45 根骨有权重（`upper_arm.L` 721、`forearm.L` 313）。重建版把臂链整段剪掉，`upper_arm/forearm` 旋转 45°/60° 时逐边比恒为 1.0——**手臂不会动**。

原因：`zone_bones` 是按**件名**给白名单的工具，单件全身网格没有可匹配的件前缀，落到 `skin_shell` 或 `no_zone`，两种都不含臂骨。这不是参数能调的，是工具的前提假设（件已拆开）不满足。

结论与路径：

- 现成的 `--rebuild` 不能直接救茉子；`--fix` 只剪枝不改单影响，也救不了。
- 我的几何草稿（top3 反四次方 + 平滑）能把膝 166→6.1，但肩/肘仍 150–180x，同样不能交付。
- 真正可行的是**先拆件再逐件重建**（仓库已有 `part_split`），或给 `weight_rebind` 增加「整模空间分区」白名单（按顶点所在肢体给候选骨）。两条都不是十分钟的活。

产物归档：`_rigcheck/reports/analysis/deform_extreme_2026-12-09/`（`rb_with_roles.json`、`rb_no_roles.json`、`multi_rebuild.json`、`rebuild_trials.json`）。生产 blend/glb 未改。

## 本轮改动九：拆件 / 分区两条修复路线的实测

### 根因复盘

`weight/weight_rebind.py` 里有 `arm_reach`：件横向跨度 < 0.40 × 身高即判「无手臂」，再由 `strip_arm_bones` 剪掉臂骨。茉子整模 xspan ≈ 0.30 × 身高，正好落在阈值下——臂骨不是没算出来，是被规则主动剪掉。

### 路线 A：先拆件再重建（`part_split` → `weight_rebind --rebuild`）

- `part_split` 干跑 41 件（head 18 / cloth_top 9 / foot 7 / leg 3 / hand 2 / arm 1 / cloth_long 1），`maxdelta=0.0mm`。
- 拆分后重建：`parts=41 rigid=21 zero=0 max_inf=4 min_sum=1.0`，但**臂骨依旧 0**（`upper_arm.L`=0、`forearm.L`=28.3、`hand.L`=209），全模型只剩 36 根骨有权重。
- 结论：拆件并不能绕过 `arm_reach`——arm 件只有 1 个，尺寸仍不足以触发；且 21 件被判 rigid（单骨），动态质量更差。

### 路线 B：`region_rebind.py`（新增，按肢体分区重绑）

用**原始主导骨**当区域标签，每个顶点只在「主导骨 ±2 跳、同肢体组」的骨里取 top3 反四次方 + 同区域 Laplacian 平滑。不受件名白名单与 `arm_reach` 影响。

结果（骨质量，原始 → 重绑）：`upper_arm.L` 721→866、`forearm.L` 313→401、`hand.L` 16→124、`thigh.L` 1115→1168、`shin.L` 241→338，53 根骨有权重——**臂链完整保留**。

### 形变读数（新增 `--min-mm` 边长下限，剔除退化边）

原探针报的 `max` 被退化边污染：存在 rest 长 ≈0.02 mm 的重合顶点，比值恒 51.6 且与摆哪根骨无关。加 `--min-mm 1` 后读数才有可比性（原始 166.9 实为 104.3）。

| 版本 | 膝 60° p99 / max / >10x | 肩 45° p99 / max / >10x |
|---|---|---|
| 原始（1 影响） | 4.995 / 104.28 / 334 | 9.914 / 241.20 / 752 |
| 拆件重建 | 臂骨 0，不可用 | — |
| 区域重绑 | 2.585 / 44.56 / 53 | 9.080 / 96.61 / 662 |
| 芳乃（4 影响参照） | 1.278 / 10.44 / 1 | 1.510 / 39.32 / 7 |

膝部改善约 2 倍（p99 5.0→2.6，>10x 334→53），肩肘改善约 2.5 倍但绝对值仍差一个量级（p99 9.1，>10x 662）。**仍未达交付线。**

### 另一个坑：DEF 骨受 Rigify 约束驱动

在 .blend 里直接转 `DEF-*` 骨的 pose 无效（Copy Transforms 覆盖），必须转到控制骨，或像探针那样先导 glb。本轮因此写废了一版「两次评估」的度量脚本，读数全 1.0。凡在 blend 内测形变，一律走 glb。

产物：`region_rebind.py`、`deform_extreme_probe.py --min-mm`、`reports/analysis/deform_extreme_2026-12-09/`（`region_trials.json`、`mm_*.json`、`rr*.json`、`srb.json`）。

## 本轮改动十：接缝带二次平滑（膝已收敛，肩仍有残差）

在 `region_rebind.py` 上加 `--seam-rings / --seam-iters`：先算出「跨区边」（两端主导骨不同且边长 ≥1 mm，退化边不计），取这些边两侧 N 环内的顶点，只在带内做额外平均。全局权重不动。

扫了三档：

| 档位 | 膝 60° p99 / max / >10x | 肩 45° p99 / max / >10x | 前臂 60° p99 / max |
|---|---|---|---|
| 仅全局平滑 | 2.585 / 44.6 / 53 | 9.08 / 96.6 / 662 | 5.14 / 44.8 |
| rings3 / iters10 | 1.698 / 15.7 / 9 | 6.35 / 56.7 / 416 | 4.73 / 48.8 |
| rings4 / iters20 | 1.564 / 14.5 / 12 | 5.35 / 40.2 / 288 | 4.11 / 34.3 |
| rings5 / iters30 | **1.491 / 13.2 / 6** | 4.76 / 53.2 / 202 | 3.69 / 44.5 |

膝：p99 4.995 → 1.491，参照芳乃 1.278 —— 已进入同一档。继续加档只剩边际收益，且 `lt03` 从 0 涨到 23（轻微压缩），不建议再往上推。

肩/肘：p99 9.9 → 4.8，仍差芳乃（1.51）约 3 倍，残差集中在腋下/袖口一带的跨区边（>10x 剩 202 条）。

**视觉复核（侧视，膝 60°）**：原版与 rings5 版的差别比读数小得多——原来的「166x 硬折」有一大半是退化边造成的虚高；真实观感是「略硬」，不是「折断」。这说明此前基于 max 的严重度判断需要按 1 mm 下限重做。

产物：`seam_trials.json`、`m4/m5/m6_*.json`、`knee60_orig_side.png`、`knee60_region_seam_side.png`。

## 本轮改动十一：收口决定 + 固定相机对比报告

**决定（2026-12-09）**：肩部不再加档平滑。理由：膝已进芳乃档（p99 1.491 vs 1.278），肩部残差（4.76）性质是跨部件权重归属冲突，继续平滑只会稀释体积并把 `lt03` 推高；视觉复核显示原版与重绑在 60° 摆位下差异极小，读数严重度被退化边历史性放大。稳定态固化为 `rings5 / iters30`。

**新增 `shot/shot_compare.py`**：写死三组相机预设（全身正面 / 左肩前 30° scale 0.55m / 左膝正侧 scale 0.34m）+ 姿态（none / arm45 / shin60），对两个 glb 各渲一组，算逐像素差异并输出静态 HTML 报告 + `compare_metrics.json`。纯 Blender + numpy，不依赖浏览器自动化。

首份报告（原版 vs region_rebind rings5）：

| 预设 | 姿态 | 平均差 % | >5% 灰阶像素 % |
|---|---|---|---|
| front | none | 0.297 | 1.21 |
| shoulder_L_arm45 | arm45 | 0.999 | 3.83 |
| knee_L_shin60 | shin60 | 0.000 | 0.00 |

膝部摆位下两版**像素级几乎相同**——说明 60° 弯膝处重绑带来的只是权重分布改善，轮廓没有可见变化，与读数一致地表明「原版并不像 166x 那么糟」。肩部 3.83% 是真实可见差，也是后续唯一值得投入的位置。

## 本轮改动十二：真正的肩部根因——右臂骨链建坏

肩部「恐怖」不是权重问题，先量骨几何。

新增 `bone/bone_geom_audit.py`（左右同名骨长度比 + 子骨 head 到父骨 tail 的断开距离）。实测：

| 骨对 | 茉子 L / R | 芳乃 L / R |
|---|---|---|
| `DEF-upper_arm` | **59.8 / 14.2 mm（4.21×）** | 30.7 / 30.7 mm |
| `DEF-forearm` | 84.4 / 131.2 mm（1.56×） | 137.7 / 137.7 mm |
| `DEF-shoulder` | 30.3 / 47.8 mm（1.58×） | 23.0 / 47.8 mm（同型，可接受） |
| `DEF-hand` | 33.7 / 39.6 mm | 22.0 / 22.0 mm |

茉子的右臂是**上臂只剩 1.4 cm 残桩、前臂 13.1 cm**，两侧肘部高度差约 100 mm。芳乃在上臂/前臂上完全对称，所以同一个 45° 动作两边看着一致。骨链断开计数为 0（DEF 骨的父子常隔着 ORG/MCH，需按最近 DEF 祖先算，已记入待办）。

新增 `tools/rig/arm_mirror_fix.py`：以左臂为真值镜像右臂 DEF 骨的 head/tail 与 roll。修完后：

- `ASYM_COUNT 5 → 1`（只剩 `DEF-pelvis` 1.15×，属正常范围）
- `upper_arm` 59.8 / 59.8、`forearm` 84.4 / 84.4、`shoulder` 30.3 / 30.3、`hand` 33.7 / 33.7

**但修完骨后抬右臂仍出尖刺**：袖口布料被手臂拽出长条三角（见渲染）。说明骨长只是第一层病灶，第二层是袖口跨部件权重归属——和平滑无关，属于结构性归属冲突，需要袖口单独件/辅助骨（路径一）才能根治。

另外记一笔度量教训：同一次修骨后，膝部 p99 从 1.491 变 3.537，但**渲染像素几乎完全一致**——p99/gt10 对少量顶点极敏感，不能单凭读数判断「有没有变坏」，必须配图像。

产物：`bone/bone_geom_audit.py`、`tools/rig/arm_mirror_fix.py`、`geom_matsuri.json`、`geom_fangnai.json`、`/tmp/matsuri_armfix.blend`（试验副本，未进仓库）。

## 本轮改动十三：对齐度指标与袖口隔离试验（两条都出结论）

### 骨-网格对齐：没有可靠的量化口径

新增 `bone/bone_align_audit.py`：沿骨取 7 个采样点，找最近顶点算距离与法线朝向。实测：

| 骨 | 茉子原始 | 茉子镜像修复后 | 芳乃（能正常动） |
|---|---|---|---|
| `upper_arm.R` | 12.0 mm / inside 0.29 | 9.5 mm / 0.29 | 8.9 mm / 0.14 |
| `forearm.R` | 16.1 mm / 1.00 | 18.7 mm / 1.00 | 16.1 mm / 0.00 |
| `shoulder.L` | 27.6 mm / 0.86 | 27.6 mm / 0.86 | 8.6 mm / 0.43 |

**芳乃这个公认正常的资产，在同一阈值下同样不合格**（`forearm.R inside=0.00`）。说明最近顶点距离+法线朝向对布料件天生失真，不能当门禁。镜像能保证的是骨长与位置对称（`upper_arm` 59.8/59.8），不是“贴合”。

### 袖口隔离：整壳/子集两种切法都把衣服抻成布片

`sleeve_isolate.py` 用连通壳 + 主导骨占比判袖口：

- 整壳隔离：只选中 2 个小壳（92 / 72 点），真正带袖的是 3966 点的大壳（手臂占比 0.58）；
- 子集隔离（大壳里只处理 arm 主导顶点）：选中 2484 点，抬臂 45° 后**衣身被拉成一整片布**（见 `sleeve_isolate_fail.png`）。

根因：袖子与衣身是**同一个连通壳**，拓扑上连在一起；按顶点硬切必然把壳撕开。`part_split` 只能按连通壳拆，拆不开它。要真正解决必须动几何（腋下切缝/分件），或加壳内辅助骨做受限渐变——两者都不是权重层能完成的。

结论：在当前资产上，袖口撕裂属于**已知局限**，应写进交付文档并用姿态上限规避（上限角度尚未实测，45° 已知会裂，30° 需补测后才能写进规格）。

## 本轮改动十四：为什么不是 T-pose

实测静置臂角（`upper_arm` 相对水平线）：

| 资产 | L | R | 形态 |
|---|---|---|---|
| 茉子 | 72.1° 下垂 | 35.6°（坏骨残桩造成的假值，修复后 72.1°） | 接近 I-pose（手臂几乎垂直） |
| 芳乃 | 54.4° | 54.4° | A-pose |

原因（2026-12-09 修正）：**姿态在生成阶段就已固定**。骨架与网格姿势完全吻合（`upper_arm` 72° 正沿手臂肉走向，网格无被拽痕迹），说明是网格先以垂手站姿生成，自动绑定只是拟合它，并不存在「绑定器摆姿」这一步。

链路：参考图/提示 → 出 OBJ（已定姿态）→ 智能拓扑（只重拓扑不改姿态）→ 贴图 → 自动绑定（拟合当前姿态）。要改姿态，唯一的入口是**生成阶段的输入**，rig 侧无从下手。

后果：静置时腋下与袖口已经贴着躯干压在一起，蒙皮权重也是按这个折叠状态解的，抬臂就是把折进去的布料拉开——这正是袖口撕裂的结构性来源。T-pose 的价值就在于让腋下先"打开"，布料有余量。

可行做法只有上游：生成阶段就指定 A-pose（长袖角色用 T-pose 通常更糟），或在几何层先摆姿再重绑。**不能靠旋转骨骼现摆**——蒙皮会把褶皱烘死在网格里。

## 本轮改动十五：12 件静置姿态盘点 + T-pose 对照

实测 `upper_arm` 相对水平线角度（负=上仰）：

| 资产 | L/R | 形态 |
|---|---|---|
| 莲/常服 | 0.6 / -0.3 | 标准 T |
| 茉子/私服2 | 10.6 / 9.1 | 近 T |
| 小春/甜品店服、私服 | 12.8 / 13.1 | 近 T |
| 丛雨/私服 | 14.1 / 14.1 | 近 T |
| 丛雨/刀服 | 26.5 / 19.3 | 半 T |
| 芳乃/寝衣装 | 25.9 / 17.1 | 半 T |
| 芳乃/私服 | 32.7 / 34.7 | A |
| 茉子/忍者服 | 37.9 / 38.7 | A |
| 丛雨/制服 | 41.7 / 45.7 | A |
| 芳乃/制服 | 54.4 / 54.4 | A |
| 丛雨/私服（另一版） | 65.2 / 65.2 | 深 A |
| 茉子/制服 | 72.1 / 35.6 | I + **左右不对称** |
| 芦花/私服 | 81.2 / 89.1 | I |

结论一：**这批资产从未统一姿态**，从 0° 到 89° 都有；唯一左右不对称的是茉子制服。

结论二：绑定链路对 T-pose 是干净的。同一次抬臂 45°：

| 资产 | p99 | max | >10x 边 |
|---|---|---|---|
| 莲/常服（0°，T） | 1.201 | 10.9 | 4 |
| 茉子/制服（72°/36°，I+不对称） | 9.914 | 241.2 | 752 |

所以不是「程序绑不了 A 姿态」，而是**姿态越收紧、且袖与衣身同壳时，腋下越没有展开余量**。

## 本轮改动十六：真 T 姿参考图入库 + 袖衣同壳的分件实证

### 参考图口径的一次纠偏

`参考图/整件三视图/常陆茉子-制服-Tpose-三视图.png`（1536×1024）文件名写 Tpose，实测手臂下垂约 40°，**是 A-pose**。12 件静置臂角盘点（§十五）里茉子制服左右 72.1°/35.6° 的不对称，源头就在这张图。

用户补充提供真 T 姿正面图，已入库：

- 路径：`rigcheck-assets/千恋万花-常陆茉子/制服/参考图/整件三视图/常陆茉子-制服-T姿正面.png`
- 规格：1440×1440 RGB，sha256 前 16 位 `e02ea341001d9d1c`
- 实测：左右手臂带纵向中心线同落在 y=350 行（`diff 0 px`），即手臂水平；翼展/身高 0.82
- 存储口径更正：`rigcheck-assets/` 虽被主仓 `.gitignore:32` 忽略，但它**本身是独立 git 仓**（`eghrhegpe/rigcheck-assets`），资产图要在该仓提交、不在主仓提交。此前记成"不能入库"是错判，已据此修正（独立仓提交 `853c6a6`）

### 袖衣同壳：分件图在这个角色上也是一整块

对 `贴图生成（8Kpbr）/常陆茉子-校服4-v1.obj`（25,817 点）做连通壳分解（`mesh_topo.component_labels`）并着色渲染：

- 全网格 **41 个连通壳**
- 外套壳 **3,966 点**，横向（角色侧向为 Y）跨 **-228 ~ +245 mm**，左右两袖都在同一个壳里
- 在 z 550–800 mm 区间：该壳含手臂侧顶点 **1,602 个**、躯干侧 **1,078 个**
- 次大跨臂壳 2,938 点，但臂侧仅 40 点（属裙撑/内衬连带）
- 工具已入仓：`_rigcheck/shell/shell_map.py`（`--axis` 相机轴、`--highlight` 单壳高亮、`--report` 输出 JSON，`FUSED` 判据见 JSON）

结论：分件算法只按连通性拆，"白模分件图"打上去同样是**一件外套连两袖**，不存在"背心 + 左右袖"三件。这解释了 §十三 袖口隔离为什么必然失败——袖没有独立壳可隔离，切出来的子集仍与衣身共享三角形。

要袖独立，只能在上游生成阶段让袖与衣身分离（重生成 / 几何或材质分离后重网格），绑定阶段改不了这个拓扑事实。

### 四视图 T 姿输入源（2026-12-09 补）

用户补齐 `参考图/四视图输入源（T姿）/{front,left,right,back}.png`（各 1024×1024），作为下一次生成的正规输入；旧 `三视图输入源/` 与 `常陆茉子-制服-Tpose-三视图.png` 明确标注为 A-pose，不再当 T 姿用。

像素实测（剔除低饱和高亮背景后取人物 bbox，左右各 4% 宽度列的手臂带中点）：`front` 左 248 / 右 248（差 0 px），`back` 左 247 / 右 248（差 1 px），翼展/身高 0.82 与 0.84 —— 左右同高即真 T。侧视的 144 px 差是侧影前后不对称，不作判据。

哈希与视图朝向登记在 `rigcheck-assets/.../四视图输入源（T姿）/说明.md`（`left.png` 脸朝右，与旧 `三视图输入源/left.png` 同向，沿用该仓既有朝向约定）。

## 剩余语义债（更新后）

1. ~~`shot.py` grid 判据~~：已换 sidecar/evidence 口径（`ed838c9`）。
2. ~~`status` 语义~~：本轮加 `status_scope` + `evidence_status`，审计并列汇总并检测漂移。
3. ~~`contact_index` 升 v2~~：`schema=v2`，`selfcheck` 与 `views` 并存时写入硬拒、审计报错；12 件已升。
4. **20 个无 `view_signature` baseline entry**（低）：基线 68 entry，48 有签名，20 无签名，集中在 `fangnai`/`congyu_sym`/`lian`/`luhua`/`matsuri_tripo` 的旧 env。最新一轮重渲会自然淘汰，不建议回填。
5. **结构层**：`run.py` 5,507 行、两套渲染入口。「砍半」未批准为执行项，Tier 1 只做不丢能力的收口。

## 不建议现在做

- 继续削 `check_meta` 的 `cause/summary`：约 5 KB，收益小。
- 回填 20 个旧 env 签名：风险大于收益。
- 直接删 `visual_proof` 旧 grid 兜底：`reports/vrt` 与 5 个测试还引用。

## 工作树提醒

`_rigcheck` 当前有 8 个未提交改动（`asset/asset_contract.py`、`part/part_split.py`、`tools/uv/postbind_suite.py`、`split/split_contract.py`、`split/split_head_body.py`、`tests/test_part_split_unrig.py`、`tests/test_xatlas_pack.py`、`tests/make_clean_fixture.py`、`tools/uv/xatlas_pack.py`）与未跟踪 `b1probe/`，属于「白模×UV」线，不属于截图链，提交时不要混进来。
