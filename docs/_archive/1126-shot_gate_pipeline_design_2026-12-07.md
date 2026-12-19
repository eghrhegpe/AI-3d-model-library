# 1126 · 自洽闸接进出库链路的接口设计（口径已拍板）

> 一句话：闸门默认开了却没人调用；本文定死插入点、失败分级、asset.json 结构、幂等口径与止损线，代码按此实施。
> 服役：证据
> 来源：2026-12-07 用户「先设计后写码」，同日逐条拍板，条件已并入正文；点位由「deliver 绑定后」更正为「run.py shots 渲图后」。
> 状态：设计定稿；代码分两批落地（① 插入点 + schema，② C3 激活 + 4K 归一化）；**2026-12-08 复核**：C6 门控混合式已实施（`0e7009a` level 切 ΔE2000、`a73cc19` 均值色侧 Jaccard 门控抬级），56 目录复算仅 1 条预期分歧，判据仍列「待复核」；backlog 5 条（far_big 连通性 / `--strict` / `SPECK_PX` 对齐 / chronic 旗 / 均值 vs 中位）未动。

## 一、插入点位：`run.py shots` 渲完、annotate 之前

实读 `run.py deliver`：五步（拆件闸 / 结构闸门 / 绑定 / 形变 / 动作）**全程不渲图**，
绑骨后没有 PNG 可判。产图步只有一个：`cmd_shots` → `shot_turnaround` 出 front/side/back。

```
shots render → view_selfcheck(outdir) → 写 <outdir>/selfcheck.json + 打印判词 → annotate grid
```

- 顺序不能反：`annotate_cells` 会往 grid 画字，放前面就污染判定输入。
- **视角解析复用 `resolve_views()`**，不另写一套文件名匹配；`_side` 归 right、`_side`/`_right` 并存取 right 的规则与 CLI 完全同源。
- 冻结基线（`shot_base accept`）保持独立：它管跨轮同一机位，闸门管本轮出图，两者不合并。

## 二、失败分级

| 判据 | fail 语义 | 依据 |
|---|---|---|
| C0 缺视图 / 视图歧义 | 硬（rc=2） | 没输入就不能宣称通过 |
| C1 正交标定 | 硬 | 相机/取景不一致，下游读数全不可信 |
| C2 前背剖面 | 硬 | 背面是另一个模型/另一件衣服 |
| C3 左右镜像 | 硬 | 背面被镜像、左右错位 |
| C4 断体 / 远端碎屑 | 硬 | 拆半、穿模残片、贴错小件 |
| C4 >1% 散件（无上限） | 软（warn） | 鞋/后摆等真散件，交人确认 |
| C5 反重复 | 硬 | 一图冒充两视角，验收证据造假 |
| C6 色域 | 软（warn） | 打光/贴图 LOD 也能压低 Jaccard |

**C5 的具体规则（定死，不许含糊）**：任取两视角（跳过 left/right 这一对，它们本就互为镜像），
`轮廓 IoU ≥ 0.97` **且** `共同前景像素均差 ≤ 6.0` → 判「同一张图冒充两个视角」判红；
`values` 存 `{pair, iou, mad}`。不做 pHash：感知哈希对「同轮廓异配色」会给低距离，正是 C5 想放过的情形；
精确副本另有 `images.sha16` 兜底，三档（sha / IoU / 像素均差）已覆盖「完全同图」「近乎同图」「同轮廓不同内容」。

**C6 不许当常响闹钟**：单次 warn 只记台账；`selfcheck_history` 里连续 3 轮 warn 即在 asset.json 标
`chronic_warn: true`（不硬拦、但在台账显著位）。连续计数断一次即清零。

## 三、asset.json：两个版本号分开管

- `ASSET_SCHEMA`：asset.json 整体结构，**1 → 2**（新增顶层 `selfcheck`），常量在 `tools/asset/manifest.py`。
- `SELFCHECK_SCHEMA`：自洽块内部结构，**独立常量 = 1**（在 `view/view_selfcheck.py`），与 ASSET_SCHEMA 不同步、各自校验。

```json
"selfcheck": {
  "schema": 1, "generated": "2026-12-07T…", "tool_rev": "view_selfcheck@<git短rev>",
  "views": ["front", "back", "right"],
  "images": {"front": "<sha16>", "back": "…", "right": "…"},
  "checks": [{"id": "C5", "level": "pass", "msg": "…", "values": {"pair": "back/front", "iou": 0.822, "mad": 17.7}}],
  "overall": "pass|warn|fail|untested", "gate": "hard|soft",
  "chronic_warn": false, "warn_streak": 0,
  "semantic_check": null, "semantic_reason": "not implemented（VLM rubric 未建）"
}
```

- `images` 的 sha16 = **文件字节 sha256 取前 16 位**（换编码会变，换解码参数不变，足够定位输入）。
- `checks` 逐条原样落 `level/msg/values`；`na` 必须带 reason（如 C3「left 未渲」），否则「没判」与「判过通过」不分。
- **缺 selfcheck.json 一律 `not_run`**：老件（schema 0/1）与新件（跑 deliver 没跑 shots、或 shots 中途崩）走同一条路径，
  写 `{"overall": "untested", "reason": "not_run"}`，不静默跳过、不冒充 pass。
- `semantic_check` 留 null 占位，以后接 VLM 不改结构。

## 四、幂等与历史

- 每轮先删旧 `selfcheck.json` 再写（沿用 deliver 的 `_fresh` 纪律：崩=不产出，绝不读到上一轮残留）。
- 幂等比较**只比** `checks[].values`（几何读数：counts / iou / mad / jaccard / far_px 等）与 `images` sha 集合；
  `generated` / `host` / `elapsed_ms` / `tool_rev` 一律在顶层，**不进**幂等比较，否则每跑必「不一致」。
- asset.json 的 `selfcheck` 覆盖最近一次；`selfcheck_history` 最多 10 条（generated / overall / gate / sha 集合 / 持续 warn 计数）。
- 同一目录同一轮重跑：`checks` 逐条 level+values 完全相同才算幂等；不同则记 `inputs_changed` 并保留历史。

## 五、怎么证明拦得有用

2–3 件真资产（芳乃四视图 / 私服2 / 制服）各跑一轮，记表。**计数单元 = 触发次数，不是资产数**——一次 shots 触发多条
check 就记多行；同一资产重跑算新一轮：

| 资产 | 轮次 | rc / overall | 触发项 | 硬拦 / 软 warn | 人确认 | 误报类型 | 判为 |
|---|---|---|---|---|---|---|---|
| … | … | … | C# | 硬 / 软 | 真问题 / 误报 / 看半天才懂 | 阈值边界 / 判据语义 / — | 有效 / 负担 / 盲点 |

双分母（写死，不许混算）：
- **硬拦误报率** = 硬拦中「人判为假红」的次数 ÷ 硬拦总触发次数（C1–C5 的 fail）。>50% 才对应「每两次硬拦一次冤枉」。
- **真问题确认率** = 人确认为真问题的次数 ÷ 检查器报出问题的总次数（硬拦 + 软 warn 里升到「值得看」的）。<80% 不往
  第 2、3 条资产推，先调判据。

样本量前置条件（写死）：**触发次数 <8 时，止损线只触发「复查判据」，不触发「停手项目」；≥8 时 >50% 才硬停手。**
3 次里 2 次误报点估计 67%，95% 置信下界约 20%，小样本直接停手会误杀判据。

8–15 次区间越线时的写法规矩：点估计 >50% 只支持「先停手查判据」，**不支持「硬拦不可靠」的强结论**；只有
95% 置信下界也 >50% 才写后者。例：8 次触发 5 次误报，点估计 62.5%，精确 95% CI 24.5%–91.5%——下界远低于 50%，
此例只能写「点估计越线，先停手查」，不能写「误报率过半」。n=1、x=1 同理：CP 95% 区间 [2.5%, 100%]，
点估计 100% 但下界 2.5%，按 <8 门槛只记录、不触发止损，不能写「硬拦不可靠」。

**健康基线也要进表**：4 个健康目录（`gray_制服`/`gray_私服2`/`shots_私服2`/`group_color_私服`）的 C6 双写读数
各占一行，人判栏一律「—（基线）」，误报类型栏记「阈值边界」。这批读数（dE_max 0.01–0.39）是「3.0 假红率」的直接分母，
只统计待验证资产会让健康侧的假红证据为空表；跑表时它们按 0/5 假红写入基线对照行。

误报类型二分（必须在表里标，否则停手后不知道该修哪）：**阈值边界**（读数卡在阈值附近、浮动导致假红——调阈值或加 digest
容差）与**判据语义**（判据对该类资产不适用，如发丝触发镜像——改判据或加豁免），两者修法不同。

跑表前置与现场口径（三条，都是操作纪律，不是判据）：
- **前置门禁**：`python3 _rigcheck/tools/viewer/preflight.py`（默认五项，不带 `--full`）全绿才开跑（含 `TestManifestBuildGolden`）：
  五项是「一绿或一红」，不许挑着跑、不许带已知红进表。分层纪律：默认五项每次开跑只跑一次，中途因小修需要复确认时
  只复跑对应那一项、不重跑全量；preflight 与 `diagnostics/experiment/baseline_readings.py` 运行期间不提交、不改配置（冻结窗口），跑完再提交，
  避免 hook 在门禁中途触发产生嵌套状态。金样必须常跑——
  12-07 它红了三周没人发现，`--outfit` 的 NameError 一直带病；挂了入口才算「可跑表」。
- **同批读数**：健康基线 4 目录与待验证资产用同一次 `diagnostics/experiment/baseline_readings.py --out baseline_readings.json` 落盘，
  一份 `generated`、同一轮 `run_dir`。不许拿上一轮的健康读数对照这一轮的资产读数（双写期读数随环境微抖）。
- **误报类型怎么判**：看 `values` 离阈值多远——C5 `|IoU−0.97| < 0.02`、C6 `|Jaccard−0.45| < 0.03`，
  归「阈值边界」；否则归「判据语义」。C4 的 values 原只有 `counts/far_px/far_big`，量不出边界（阈值不落盘），
  已补 `frac`（散件占主体比例，非像素数）与 `body_px`。**注意代码只有一条边界**：≤1% 主体判 fail 碎屑、>1% 报 warn，
  没有 3% 上限（旧文「1%–3%」是错的，已作废）。三档判法：① `|frac−0.01| ≤ 0.005`（离唯一边界 ≤0.5pp）→ 阈值边界；
  ② `frac > 0.015` 且裁图确认是鞋/袜口/飘带这类正常分离件 → 判据语义；③ 其余 → 必须看裁图再定，不预设归类。
  实测 `shots_制服` back `frac=0.0262`，距 1% 有 1.62pp，不属阈值边界；裁图确认 2927px 是鞋/袜口正常分离件 → 判「判据语义·误报」。
  **分母口径**：`frac` = 本次被判为散件的像素 ÷ 该视图
`body_px`；`far_big` 分支只算 `far_big` 列出的块，不含被 `NEAR_PX` 膨胀区吸收或小于 `SPECK_PX` 过滤掉的块——
所以 `counts=5` 而 `frac` 只有一个值时不是算错，是其余 4 块没被判为远端散件。
另注：`>1%` 的散件本身就是该判据最容易误伤的区间（鞋、后摆、发饰都会跨过 1%），这类误报优先归判据语义，
调阈值解决不了装饰性/穿戴件的天然误伤。**C4 对穿戴件是系统性负担，且负担分两档**：软负担 `warn` 不阻断（制服鞋，
`frac=0.0262`）；硬负担 `fail` 默认 `rc=1`、每次跑都要人工裁图确认（芳乃发带，`frac=0.0075`）。C4 的误报可同时落
`warn` 与 `fail` 两个等级，取决于装饰件占主体的比例，所以负担不能只按 `warn` 单列，`fail` 侧还要写明「会阻断默认链路」。
C4 统计单列，不混入 C1/C2/C5 的「真问题确认率」，否则会被重复负担拉低、误读成整个闸不可靠。本轮不改代码（不做穿戴件
排除、不改 chronic 语义）；若下一轮 C4 的 chronic 被穿戴件资产推高，再考虑加「负担型 warn 不进 chronic」字段。
C4 改代码的最小方案 backlog：`far_big` 加连通性排除（穿戴件通常与主体连通，真碎屑不连通）。**触发条件改为可观测的阻断代价**
而不是「误报继续累积」：① 正样本注入证明 C1/C2/C5 有效（已满足，见 §十三）；② C4 误报导致的**不必要阻断 ≥2**
或 **C4 在真资产中的误报占比 >50%**。按此口径当前已满足（芳乃默认 `rc=1` + 制服 strict 下 `rc=1` 共 2 次；
2/2 真资产为 C4 误报）。**执行时机仍推迟到双写期结束**——改 `far_big` 会动 `values` 与 `digest`，必须走
`metric_switched` 迁移，不能与双写期并行。条件不再有「等第三件穿戴件才触发」的盲点，只是时间后置。

本轮未覆盖的判据必须显式记录：C3 因缺 left 视图全部 `na`，C6 全 `pass` 且未触发（dE_max ≤0.39、Jaccard ≥0.615），
这两条在本轮**没有被验证过**，只作了读数记录；表里用「覆盖判据」列写清，跑完不能把「全绿」读成「判据通过」。

`--strict` 的实测语义（跑表前必读）：strict 只把可升级的 warn 翻成 `rc=1`，**不改 `checks[].level`、不改
`verdict`、不改 `digest`**（实测 `shots_制服`：rc 0→1，level 仍 warn，digest 不变）。因此 strict 轮的「硬拦」
只能按 `rc_strict` 记，不能看 `overall/gate`；`run.py shots` 没有 `--strict` 参数，strict 样本用
`view/view_selfcheck.py --shots <dir> --strict` 单独跑。**gate 与 rc 在 strict 下分裂是设计如此，不是 bug**：`gate` 是报告内
字段、按 `n_fail` 算，strict 下仍 `pass`；`rc` 是进程退出码、strict 下会翻。下游若用 `gate` 判「该不该停」，会漏掉
strict 的拦截；要按 `rc` 判。backlog：将来给 `run.py shots` 加 `--strict` 时，约束是**只影响退出码，不动 level/
overall/gate/digest**，否则 digest 语义被破坏。

止损线：
- 硬拦真问题率 ≥80% 且触发 ≥8 → 继续第 2、3 条；
- 50%–80% 灰区：不算通过、不算停手，先调判据再跑同一件资产；调完仍在灰区 → 停手进 backlog；
- <50%（误报过半）且触发 ≥8 → 立即停手，改判据，不接链路。

## 六、C3 澄清（回答「要 left 还是 front 自身镜像」）

代码现状：C3 = `left` 与 `flip(right)` 的 IoU ≥0.90，跨视角互证；补 left 才激活。
「front 自身左右镜像」不做——发丝/单侧装具/斜挎包会一律假红。

## 七、生成归属（可信度标注）

§一插入点位、§二分级与 C5 规则、§五止损线为**人工拍板**；§三 schema 与 §四幂等口径由 AI 起草、人工逐条修订；
§六为代码实读结论。回溯时前三段可直接当口径用，后两段改动前先复核。

## 九、复审二（同日，代码侧已落地 3/4）

**C5 阈值来源（不是拍脑袋）**：真图正样本（芳乃 front/back）IoU 0.866、像素均差 17.7；反样本（back=front 拷贝）
1.000 / 0.0。0.97 取在「距正样本 +0.10、距反样本 −0.03」，6.0 距正样本 11.7、正好压住反样本 0.0。
样本量只有 2 正 1 负，属**保守初值**；标定计划：≥5 正 / 3 负再收紧或放宽，改动须重跑本表。

**`--strict` 分级已落代码**：`checks[].escalate_under_strict` 随检查项写入；`STRICT_ESCALATE={C4: True, C6: False}`，
CLI 的 `--strict` 只翻该字段为 True 的 warn。C6 色域 warn 永远不升级——否则材质灯照偏一次，strict 就永久红。

**三态拆开 + 幂等 digest**：报告带 `status ∈ {complete, incomplete}`（`incomplete` = 跑了但某些判据因缺输入未测，
与「报告不存在 = not_run」区分）；`digest` = checks 的 `id/level/values` 规范化后 sha256 前 16 位，
`values` 的 float 统一 round4、容器递归排序。**幂等比较只比 digest**，不比 msg/时间戳/tool_rev。

**迁移路径（已落代码，`tools/asset/manifest.py`）**：`_MIGRATIONS[0]=盖章、[1]=补 selfcheck`，读侧 `migrate_doc()` 逐版本推进，
缺函数即硬失败（不静默半迁移）。真账里 schema 键缺失=0（R43 前），故链路是 0→1→2。迁移块只写
`status=not_run + tag=migrated_not_run + migrated_from=<原版本>`，不伪造任何 pass；整份重建时按旧 schema 判 tag
（`native_not_run` / `migrated_not_run`），外科补写（`_rewrite_preserving`）**不迁 schema**，保持最小 diff。

**约束 A 已落**：`validate_ledger` 认 `selfcheck` 为合法可选键并校形状（status/overall/gate/tag 枚举、not_run 必带 tag、
checks 逐条 level）；老件无 selfcheck 不报「缺块」。四个真账 dry-run（芳乃/独角兽/茉子/所长）迁移后 selfcheck 错 0
（所长另有 1 条历史 `glb_sha: null` 错，与迁移无关）。

**约束 B 已落**：chronic 计数键 =（资产或服装子块）+ check id，`prev` 只传同一资产上一块；跨资产不串。
连续 ≥3 标 `chronic_warn`，≥6 标 `chronic_stale`（只标旗；移出 active 告警待 `status_scan` 做）。

**并行会话隔离（不采纳运行期锁）**：在 `cmd_shots` 里检查 git 工作树是否干净，会把「别的文件有未提交改动」
变成「本资产判不了」，且 git 状态与判据正确性无关——正常并行开发会被误杀。改用提交期约束：
分块提取 patch / `git update-index --cacheinfo` 精确入索引（本轮已两次实践），加一条 pre-commit 检查
「staged 文件与工作树差异只能来自本会话标注的 hunk」。

## 十、复审三：三个口径缺口（本轮只写文档）

**C5 的「跳过 left/right」精确语义**：遍历**所有**视角对，仅排除 `(left, right)` 这一对，其余任一对满足
`IoU ≥0.97 且 像素均差 ≤6.0` 即判红——`left vs front` 与 `front vs right` 都在判，不会因为「左右互证另有 C3」而漏重复。
代码与此一致（`if {a, b} == {"left", "right"}: continue`）。

**C6 的数值口径（双写期已落代码，级别仍由 Jaccard 定）**：现值 = 4bit/通道量化色集合的 Jaccard 最低值，<0.45 判 fail、
0.30–0.45 判 warn，**级别仍由它决定**。`checks[].values` 从本轮起同时带 `deltae_max` / `deltae_mean` / `deltae_views`，
只记录不判级。

ΔE2000 的比较对象已定为**配色最近邻**：每个视图的每个主色（4bit 桶中心 + 占比），取「到其他视图任一主色的最小 ΔE」，
按占比加权求视图分，再取跨视图最大值。选这个口径有实测依据——先做过「每视图前景中位色 vs 跨视图中位色」，11 个健康目录
dE_max 落在 0.9–9.6（`viewcompare_auto_制服` 9.6、`shots_制服` 8.8），3.0 会假红 4/11，因为中位色被该视图的曝光与
毛发覆盖面积带偏；换成配色最近邻后同一批健康目录 dE_max 只有 0.01–0.39。**这就是「ROI 扣底噪比阈值本身更要紧」的实证**：
不是把阈值调大，而是把「覆盖面积变化」从量里去掉。

| 口径 | 健康 11 目录 dE_max | 偏色样本（单视图染黄） |
|---|---|---|
| 前景中位色 vs 跨视图中位色 | 0.9–9.6（4/11 超 3.0） | — |
| 配色最近邻加权（采用） | 0.01–0.39 | 24.49 |

阈值仍是**初值 3.0（软 warn 上限）**，未生效：健康底噪 0.39 与真偏 24.5 之间空档很大，3.0 偏保守（会漏 1.5–3.0 的轻微偏色，
但不会假红）。下调到 1.5–2.0 的前提不是「攒够 2 个样本」，而是**这 2 个样本的 dE 落在 1.5–3.0 且人工确认确实是真偏色**——
若攒到的样本都只是 3.2–3.5，3.0 本来就该拦住，此时下调只会把健康资产的底噪波动卷进来。改动须重跑上表。已知盲点：**所有视图一起偏色**
（全局染色）在跨视图比较下不可见——C6 只抓「视图之间/配色之间不一致」，全局偏色要靠参考立绘比对，不属本闸。

**chronic 与 metric 切换（已落代码）**：`selfcheck` 块新增 `core_digest`（除 C6 外的 id/level/values 指纹）与
`transition ∈ {null, metric_switched, inputs_changed}` / `transition_from` / `transition_detail`。判定在写块时做：
`digest` 变了但 `core_digest` 没变 → `metric_switched`（只 C6 的 values 形状变了，判据扩展）；其余 → `inputs_changed`。
digest 本身不改写。chronic 的清零由 level 驱动（warn→非 warn 才清零），不由 digest 驱动；另外切换轮若 C6 从 warn 变
非 warn，`warn_streak` 保留上一轮计数（换尺子导致的不 warn 不算断点），下一轮 warn 再接着加；`transition_detail`
里带 `prev_streak_retained: <n>`，跑表时若看到 chronic 在切换轮附近异常偏高，回看这里就知道保留了多少旧计数。Jaccard 留在 `values`
里至少一版。

**chronic 的止损**：同一资产同一 soft check 连续 6 轮 warn 且期间无真问题确认 → `chronic_stale`，从 active 告警移出、
只留历史（`status_scan` 侧未接，属 backlog）。

## 八、拍板结果（2026-12-07）

① 点位认，条件：缺 selfcheck.json 的新件也走 `not_run`；
② 分级认，条件：C5 规则写死、C6 连续 warn 升级为 chronic_warn；
③ schema 认，条件：两个版本号分开、幂等排除元数据。
另补三条落地口径：视角解析复用 `resolve_views()`、sha16 = 文件字节 sha256 前 16 位、50%–80% 灰区处理。

## 十一、复审四：拍板与实测（2026-12-07 晚）

**① chronic_stale 不并入本轮。** `infrastructure/registry/status_scan.py` 全文件搜 `selfcheck` 0 命中——它目前根本不读自洽块，谈不上「移出 active」；
且现有台账仍是 schema 0/1、没有 selfcheck 块，chronic 数据一件都不存在。更关键的是分母结构：硬拦只算 C1–C5 的 fail，
C6（含 chronic）天然进不了硬拦误报率的分子，跑表期间不会污染计数。移出 active 等 `status_scan` 接 selfcheck 时一起做，
届时用 `selfcheck.overall == chronic_stale && stale_since` 做过滤条件。

**② C6 双写期的健康基线：4 个目录、2 件资产。** `gray_制服`、`gray_私服2`、`shots_私服2`，加 `group_color_私服`
作第三种配色对照，共 4 个目录、C1–C5 全绿。**`shots_制服` 已从健康基线剔除**：它有 C4 warn（back `frac=0.0262`），
按「连续两轮 digest 相同且 C1–C5 全绿」的定义不构成健康基线，改列待验证资产——这也是「>1% 散件归判据语义」的首个样本。这一批足够标定底噪（实测 dE_max ≤0.39），不必再找历史资产。
「健康」定义＝同一资产两条不同渲染路径、连续两轮 digest 相同且 C1–C5 全绿——不是「看起来正常」。

**③ 「触发 <8 只复查不停手」已接受并写进 §五 表头**，不再是口头约定。

**pre-commit 旁路提醒已落代码（路径级）**：`_rigcheck/infrastructure/ci/precommit_paths.py` 读仓库根 `.session_paths`（一行一个路径，
`*` 结尾按目录前缀），与 `git diff --cached --name-only` 比对；越界时打印每一条具体路径，`SKIP_PRECOMMIT=1` 放行并
回显放过了哪几条；无清单文件时直接 rc=0（不启用，避免新克隆被拦）。7 项回归在 `tests/test_precommit_paths.py`。
登记粒度只到路径、不到 hunk：hunk 级需要会话侧先登记 staged blob sha，维护成本高，等并行冲突真的高频再上。

## 十二、reference_anchor 占位（本轮已落代码）

`selfcheck` 块新增 `reference_anchor`，默认 `null`，语义写死为「跨视图自洽的绝对锚点（参考立绘），未接入」。
validator 只收 `dict` 或 `null`，填字符串直接报错——占位字段不许被当成已实现。迁移块不补这个键（缺席等价于 null，
不冒充接入）。

它与「全局偏色跨视图不可见」这条已知盲点配套：将来接参考图追色（参考图引导的批量颜色一致性）时，把
`{"ref": <立绘路径>, "status": "manual|auto", "roi": [...]}` 填进去即可，schema 不再动。
`semantic_check: null` 是同一纪律：占位但不声称已实现。

**归属备注**：§五/§十/§十二 的这轮修订实际落在并行整树提交 `1693811`（被 `git add -A` 卷入，未留独立 commit）。
内容已核对在 HEAD，但 bisect/回滚时它会和并行改动一起进退；后续涉及本文件的独立提交请带 `Refs: 1693811`。
提交纪律一句：提交只走 `git add <具体文件>` 或 `--cacheinfo`，不跑 `commit -a`/`add -A`；hook 的告警当
「已 staged 越界」的信号看，不当拦截看。提交期防护已从「可以跑」变成「已挂」：`_rigcheck/hooks/install.sh` 装 `.git/hooks/pre-commit`，入口是
`infrastructure/ci/precommit_paths.py`（清单 `.session_paths`，`SKIP_PRECOMMIT=1` 放行）；但对方若用 `git commit -a`，hook 只能事后告警，
挡不住已进索引的内容——所以精确暂存仍是第一道。

## 十三、正样本注入与 C4 负担分档（2026-12-07 晚）

以 `shots_私服2` 三视图（front/back/right）为基线，做六个**单点扰动**目录，每个目录只应触发一个判据：

| 注入 | 扰动 | 实测 | 其余判据 |
| --- | --- | --- | --- |
| `inject_c1` | front 整体下移 4px | C1 fail：顶/底差 4px（容差 2px） | pass/na（C3 na） |
| `inject_c2` | back 垂直翻转（bbox 不变） | C2 fail：逐行宽度相关 −0.024（下限 0.90） | pass/na |
| `inject_c3` | left = flip(right) 水平平移 30px | C3 fail：IoU 0.470（下限 0.90） | pass/na |
| `inject_c4` | right 贴 14×14 远端块（196px） | C4 fail：远端碎屑 196px（≤1% 主体） | pass/na |
| `inject_c5` | right = front，仅 +3 色差 | C5 fail：IoU 0.998、MAD 3.0 | pass/na |
| `inject_c6` | back 前景整体染黄 | C6 fail：Jaccard 0.00、dE_max 17.5 | pass/na |

6/6 只触发目标判据、其余 `pass/na`，说明判据按设计接线可检出且互不串扰。**边界**：注入幅度并不统一——C1 4px 是容差 2px 的 2 倍、C3 30px 远超 4px 临界、C2 翻转是极端破坏；
但 C4 的 196px 只比实际下限 ≈150px 高一点、C5 的 +3 色差只有 MAD 阈值的一半。因此 6/6 只证明「检出通路有效」，
不证明真实缺陷召回率，更不证明阈值合适；正样本组
digest 与真资产 digest 建立在不同输入上，**不可比、不可用于幂等比较**。该组单列进表（人判「真问题（注入）」、
误报类型「—（正样本）」），不进真资产主台账、不混 C4 统计。

踩坑记录（重做时照此，避免再次无效）：基础图背景是 **203 灰**（不是白）、RGBA alpha 全 255；填充/平移必须用 203 灰，
否则整图被判前景（`i_front` bbox `[0,0,1023,1023]`）。C2 逐像素锥化会按空行映射出一堆空洞，剖面相关变 `nan`；改用
**垂直翻转**可稳定触发且不动 bbox。但这也意味着 **C2 对「剖面整体平移」几乎不敏感**（back 下移 5px，C2 `corr=0.9998`，
只有 C1 因 bbox 顶差 5px 报 fail）；整体偏移由 C1 负责，C2 不重复管。PIL 读出的 ndarray 只读，改前 `np.array(...)` 拷贝。

**环境备注**：`which blender` 不在 PATH 不等于没装；实际 `/home/user/opt/blender-5.2.5-linux-x64/blender`（另有
`~/bin/blender` shim），`infrastructure/registry/blender_path.py` 本来就认 `~/opt`，芳乃重渲 1024²/48 秒即此路径。

### 13.1 边界注入（灵敏度标定，2026-12-07 晚）

正样本证明「接线有效」，边界注入才回答「阈值是否合适」。全部以 `shots_私服2` 为基线，单点扰动：

| 判据 | 注入 | 读数 | 结论 |
| --- | --- | --- | --- |
| C1 | front 下移 1 / 2 / 3px | 1px、2px pass；3px fail（dtop=dbot=3，tol=2） | 阈值 2px 与标定一致；2px 内放过、3px 拦 |
| C2 | 逐行水平锥化 90% / 80% / 70% | corr 0.9995 / 0.9983 / 0.9957，全 pass | 30% 宽度梯度仍抓不到，0.90 阈值**过松** |
| C2 | back 整体下移 3 / 5px | C2 corr 0.9998 pass；仅 C1 报 dtop=dbot=3/5 | C2 不管整体平移（由 C1 管），不重复 |
| C3 | left 平移 3 / 4 / 5 / 10 / 20px | 3px pass；4px fail IoU 0.8925；5px 0.8685；20px 0.6015 | 0.90 阈值对应 4px 平移，敏感度合理 |
| C4 | 远端块 144 / 169 / 729 / 784px | 144 pass；169 fail（frac 0.0023）；729 fail（0.0097）；784 warn（0.0105） | 下限被 `COMP_MIN_FRAC` 抬到 ≈150px；1% 边界 750px 翻转正确 |
| C5 | right=front 蓝通道 +3 / +18 / +20 | +3 MAD 2.98 fail；+18 MAD 5.90 fail；+20 MAD 6.55 pass | MAD 6.0 边界行为正确；但 C6 在 +6 就先生效 |
| C6 | back 整体染黄（100% / 50% / 25% 前景） | 100% Jaccard 0.00 fail；50% 0.39 warn；25% 通过（ΔE 6.8） | Jaccard 对均匀小偏色极敏感（见下） |

三条新发现（都只记录，不改代码）：

1. **C4 的可检下限是动态公式，不是固定 40px 也不是固定 150px**。`view_stats` 先用
   `min_px = max(8, fg_px × COMP_MIN_FRAC(0.002))` 过滤连通块，只有过这道闸的块才会进入 C4；因此
   **可检下限 = max(8, fg × 0.002)**，`SPECK_PX=40` 只在前景 <2 万时才会成为更紧的约束。当前 right 视图前景约 7.5 万，
   下限 ≈150px，所以 50–120px 的块连 C4 都进不了（实测 144px pass、169px fail）。同理，fail/warn 的 1% 边界也是
   **逐视图** `body_px × 0.01`（right 为 ≈750px），不是全图固定值。文档按公式写，不写死 150/750；本轮不改代码——
   0.002 很可能是为滤噪有意设的，改它会引入新噪声风险。backlog 仍记「`SPECK_PX` 与 `COMP_MIN_FRAC` 未对齐」，
   将来若要检 50–120px 碎屑，须给 far 判定单独重算小块，而不是动全局过滤。
2. **C6 的 Jaccard 对均匀偏色过敏**。back 蓝通道 +6（ΔE2000 max 仅 2.34）就把 Jaccard 打到 0.162 → C6 fail；+3 色差的
   C5 反例在 +6 时已被 C6 先判红。说明「level 由 Jaccard 定」在真实材质/灯照轻微偏差下会假红；双写期继续记 ΔE，
   结束后优先评估把 C6 的 level 切到 ΔE（当前 `deltae_max` 2.34 属肉眼可接受范围）。这是下一轮最该拍的代码口径。
3. **C2 的 0.90 阈值明显过松**。健康 7 目录 corr 实测 0.9804–0.9998；70% 锥化仍有 0.9957。0.90 只有「剖面几乎被破坏」
   才会触发（垂直翻转 −0.024）。候选阈值 0.97–0.98，但 0.9804 的健康样本会贴线，需先扩健康样本再定，不在本轮改。

C5 注：`MAD=6.0` 是「平均每通道差 6」，对应单通道 +18；+3 的 MAD 2.98 说明阈值离「轻微色差」很远，真实跨视图光照差异
（健康基线 15–35）本来就不会触发。C5 的设计意图是抓「同图复用」，不是抓偏色——偏色归 C6。

### 13.2 C6 切 ΔE 的对比表（不改代码，只出数据）

用现有双写数据（7 真资产 + 6 正样本 + 40 边界/色差样本 = 53 个目录，其中 1 个健康目录因视图歧义 C6=na，可算 52）按「Jaccard 现级」与「ΔE 假设级
（<3.0 pass、3.0–6.0 warn、≥6.0 fail）」并列，结果 44 一致、5 条 `J红/ΔE绿`、3 条等级不同、**0 条 `J绿/ΔE红`**。

- `J红/ΔE绿` 全部是均匀偏色样本：`bound_c5_p6/p9/p12/p15/p18`，ΔE 2.34–2.89（肉眼可接受）却因 Jaccard 0.00–0.16 判 fail。
  切 ΔE 后这 5 条会变 pass——这是修正假红。
- 等级不同 3 条：`bound_c5_p20`（ΔE 3.08：J fail→ΔE warn）、`bound_c6_de30`（ΔE 4.58：J fail→ΔE warn）、
  `bound_c6_50`（ΔE 6.8：J warn→ΔE fail）。都朝更合理的方向移动。
- **0 条 `J绿/ΔE红` 是这份表最大的局限**：当前没有「真实色域缺陷」样本，所以只能证明 ΔE 能纠正 Jaccard 的假红，
  **不能证明 ΔE 能抓到 Jaccard 漏掉的缺陷**。切 ΔE 的召回力仍是推断，不是证据；要补真实偏色资产才算闭环。

阈值证据：健康 7 资产 ΔE_max 0.01–0.39，3.0 是健康上限的 7.7 倍；均匀偏色 +6 色差 ΔE 2.34 不触发、+30 色差 ΔE 4.58
进 warn、+45 色差 ΔE 6.08 进 fail、50% 面积染黄 ΔE 6.8 进 fail。3.0/6.0 的映射在现有样本上行为正确，但 3.0 的
上界样本只有 4.58、6.0 的下界样本只有 6.08（蓝通道 +45 起被 255 截断，ΔE 饱和在 6.08），**两侧都缺更细的样本**，
所以 3.0/6.0 只能记为「暂定」，不作为拍板值。

切 ΔE 的迁移设计（实施时照此，不需要新机制）：level 驱动量从 Jaccard 换成 ΔE，`digest` 必变；`core_digest` 已排除 C6，
切换轮其余判据 digest 不变，因此 `_sc_transition` 会自动归因为 `metric_switched`。切换前须确认 `_core_digest` 的排除项
确实只排 C6、且 `transition_detail` 带上 `prev/jaccard→deltae` 的说明；`values` 同时保留 `jaccard` 与 `deltae_max` 至少一版。

### 13.3 C6 切 ΔE 已实施（2026-12-08）：只修假红，召回力仍不可证

代码：`view/view_selfcheck.py` 的 C6 level 改为由 `deltae_max` 驱动，`jaccard` 保留在 `values` 只作历史对照；
阈值做成 CLI 配置项 `--c6-de-warn`（默认 3.0）/ `--c6-de-fail`（默认 6.0），调阈值不改判据代码。
`values` 新增 `deltae_warn/deltae_fail` 记录当轮阈值。`tools/asset/manifest.py` 的 `_sc_transition` 文案改成
「C6 level driven by deltae_max (2026-12-08); jaccard retained; C1–C5 unchanged」；`core_digest` 继续排除 C6，
切换轮自动归因 `metric_switched`，chronic 计数按既有规则保留一轮。回归：`test_view_selfcheck 45/45`、
`test_shot_base 25/25`、`test_manifest_selfcheck 31/31`、`TestManifestBuildGolden 3/3`、`preflight` 五项全绿。

**召回力声明**：52 个可算目录的对比里 0 条 `J绿/ΔE红`，含义是「现有样本中 ΔE 不会把 J 判绿的变红」，**不是召回率**。
真实色域缺陷的检出率未测；等真实缺陷资产，或等下一节的实现升级后才可能构造出真正的 `J绿/ΔE红`。

**阈值空白更精确的结论**：4.58–6.08 之间原本是空的；补齐后（`gap_de_30/35/40/45`）得到
ΔE 3.14 / 3.80 / 4.54 / 5.45，全部落在 warn 带，说明 3.0 作为 warn 下限在 3–5 区间行为连续。
但 6.08 并不是「蓝通道 255 截断」——`rgb_to_lab` 已按 sRGB 做线性化；6.08 是 **4bit 桶中心量化**造成的天花板：
颜色整桶搬到相邻桶时，桶中心距离最多约一个 bin（16 级）对应的 ΔE，继续偏色只会落在同一个最远桶。因此
6.0 的 fail 阈值几乎贴着量化上限，**6.0 不是被真实分布标定出来的，是量化尺子的边界**。3.0/6.0 继续标「暂定」。

**结构性发现（比阈值更重要）**：`palette_profile` 用 4bit 桶**中心 RGB**算 ΔE，与 Jaccard 共用同一套量化。
同桶内选择性偏色（每通道 +8–14、只改不跨桶的像素）实测 ΔE 0.22、Jaccard 0.615，两者都看不见；一旦跨桶，
Jaccard 必然下降。因此在本实现下 **`J绿/ΔE红` 结构性不可达**，不是样本不够——切 ΔE 只把「集合突变」换成
「桶心距离加权」，召回面没有变大，只是判级更平滑、假红更少。
要真正获得召回力，必须把 ΔE 的输入从「桶中心」换成「桶内实际像素均值」（或提高 PALETTE_BINS），
让同桶内的颜色漂移可见；这会改 `values` 与 `digest`，是下一处代码改动，需单独拍板，不与本次切换混做。

### 13.4 桶内均值 ΔE 最小实验：增益 <0.5，路径 A/B 都不成立（2026-12-08）

目的：在不动代码的前提下，量「ΔE 输入从桶中心换成桶内实际像素均值」能否打开同桶漂移的可见性。
基线 `shots_私服2`，构造「只改不跨 4bit 桶的像素、每通道 +8/+10/+12/+14」的选择性偏色（Jaccard 桶集合不变，
现判级仍 pass），分别算两套口径：

| 样本 | 桶中心 ΔE_max | 桶内均值 ΔE_max | Jaccard |
| --- | --- | --- | --- |
| 基线 | 0.22 | 0.39 | 0.615 |
| 同桶 +8 | 0.22 | 0.47 | 0.615 |
| 同桶 +10 | 0.22 | 0.46 | 0.615 |
| 同桶 +12 | 0.22 | 0.44 | 0.615 |
| 同桶 +14 | 0.22 | 0.40 | 0.615 |
| 跨桶 30% 局部（对照） | 3.14 | 3.16 | 0.41 |

结论一：**路径 A 的召回增益不显著**。桶内均值最多把 ΔE 从 0.22 抬到 0.47（+0.25），两套口径都 <0.5，
离 3.0 的 warn 线仍差一个量级。原因是「保持 Jaccard 桶集合不变」约束下，可移动的像素只是桶内一部分，
桶均值位移被面积占比和「最近邻配色匹配」一起稀释；不是输入源读错了，而是同桶漂移的感知色差本身太小。

结论二：**路径 B（提桶数）也不划算**。同一批数据改量化位数后：4bit J 0.615 / ΔE 0.22；5bit J 0.707 / ΔE 0.17；
6bit J 0.617 / ΔE 0.18。桶变细并没有提高同桶漂移的 ΔE（桶心步长变小，ΔE 反而更低），Jaccard 也没有稳定变敏感。
提桶数只会同时动两个判据的标定，收益为负或零。

因此 C6 的召回瓶颈不在「桶中心 vs 桶均值」这个输入源，而在更上层：`palette_deltae` 是「每视图主色到其他视图最近主色」
的面积加权距离，天然对「整体轻微漂移」不敏感；再加上 4bit 量化把 <1 bin 的漂移直接归零。要扩召回，得改度量
（例如按对应区域/同位置比较，或引入跨视图绝对锚点 `reference_anchor`），而不是改量化器或输入源。

本轮决定：**不实施路径 A/B**，接受 C6「只抓跨桶/明显偏色」的设计边界，3.0/6.0 继续标暂定；把「度量层改造」列入
backlog，等 `reference_anchor` 接入或真实色域缺陷资产出现后再评估。该实验为负结果，不产生代码改动。

### 13.5 「整体同桶/整体跨桶」实验：palette ΔE 尺度被压缩，切换需复核（2026-12-08）

补 13.4 缺的「整体」格：把 back **全部前景**每通道 +1..+14，统计跨桶比例、Jaccard、palette ΔE，
并算逐像素真值 ΔE（原始像素 vs 平移像素，CIEDE2000）作参照：

| 整体平移 | 跨桶像素占比 | Jaccard | palette ΔE | 逐像素 ΔE 均值 | 真值等级 |
| --- | --- | --- | --- | --- | --- |
| +1 | 15.4% | 0.615 | 0.22 | 0.31 | pass |
| +2 | 34.7% | 0.615 | 0.11 | 0.62 | pass |
| +3 | 44.6% | 0.593 | 0.09 | 0.93 | pass |
| +4 | 50.6% | 0.593 | 0.09 | 1.23 | pass |
| +6 | 92.6% | 0.241 | 0.20 | 1.84 | pass |
| +8 | 94.8% | 0.276 | 0.23 | 2.45 | pass |
| +10 | 96.5% | 0.280 | 0.26 | 3.05 | **warn** |
| +12 | 97.9% | 0.269 | 0.30 | 3.64 | **warn** |
| +14 | 99.2% | 0.250 | 0.35 | 4.23 | **warn** |

结论（对 13.3/13.4 的修正）：

1. **「整体同桶」只存在于 +1..+4**（跨桶 15–51%，且逐像素 ΔE ≤1.23，本来就小）；+6 起 93% 像素已跨桶。
   所以二维表的「整体 / 跨桶」格不能用一句「可见」概括。
2. **palette ΔE 对整体漂移严重欠报**：+10 时逐像素 ΔE 已到 3.05（warn 级），palette ΔE 只有 0.26；+14 真值 4.23、
   报 0.35。原因是 `palette_deltae` 的「每视图主色 → 其他视图最近主色」会在对方调色板里找到相近的现存颜色，
   **把整体偏移吸收掉**；这与面积加权无关（整体漂移不受面积稀释），是最近邻匹配的盲区。
3. **Jaccard 在 +6 就 fail（0.241），真值只有 1.84**：这是量化过冲（95% 像素跨桶、集合几乎不重叠），
   不是真缺陷。J 和 palette ΔE 在整体漂移上**一个过度、一个欠报，3.0/6.0 都不对应真实的 ΔE 单位**。
4. **13.3 的「J绿/ΔE红 结构性不可达」要收窄**：同桶内确实不可能（两指标共用桶中心）；但整体跨桶时
   J 会红、palette ΔE 会绿，这是最近邻吸收造成的真实漏检面，不是样本不足。之前 5 条 `J红/ΔE绿` 的逐像素真值
   为 1.09–3.14（p18 已到 3.14），说明其中并非全是「假红」。

对照：局部跨桶 30% 的 palette ΔE 3.14、逐像素真值 3.47，两者一致；局部同桶（+10，选中 3.5% 面积）真值均值 0.11，
确实小。**边界取决于「颜色往哪偏」——偏到远离现存配色（如染黄）可见，偏到相近色/亮度方向会被最近邻吸收。**

处置建议（需拍板，本轮未改代码）：当前「palette ΔE 驱动」在整体漂移上会漏 warn 级（+10..+14），而 Jaccard 会过报。
更稳的最小改法是 **`max(palette ΔE, 前景均值色 ΔE)`**：整体 +10 的均值色 ΔE 实测 3.16（与逐像素真值 3.05 一致），
能补上整体漏检；局部 30% 仍由 palette ΔE 3.14 兜住。在拍板前，当前 C6 切换视为**待复核**，不宜当最终判据；
若要保守，可先回滚到 Jaccard 驱动，等该改法验证后再切。

### 13.6 全目录验证：裸 `max()` 不成立，门控混合式才是可行版本（2026-12-08）

按「先验证判级、不改代码」的要求，在 56 个可算目录（5 个真资产 + 6 个正样本 + 45 个边界/补样）上
复算 `palette ΔE`、跨视图前景均值色 ΔE（两两取 max）、`max()` 判级与现行判级的分歧。

**裸 `max()` 的结论：不成立。** 56 个目录中 4 条分歧，其中 2 条是健康真资产被顶到 warn：

| 目录 | palette ΔE | 均值色 ΔE | max() 级 | 现行级 | 说明 |
| --- | --- | --- | --- | --- | --- |
| shots_制服 | 0.23 | 4.36 | **warn** | pass | 健康资产，三视图可见材质构成不同（鞋/袜/制服面积占比差异） |
| shots_私服2_tex | 0.39 | 3.20 | **warn** | pass | 健康资产，同上 |
| bound_c5_p18 | 2.89 | 3.35 | warn | pass | 期望升级（真值 3.14） |
| bound_c6_25 | 2.52 | 3.72 | warn | pass | 与 palette 判级方向一致，可接受 |

关键教训：**跨视图前景均值色 ΔE 混入了「哪些部件可见、面积占比多少」，不是纯光照/色偏量**。
front 与 back 的可见材质不同，均值天然差 3–4 ΔE；把它无条件并进 C6，会让正常资产假红。均值色侧只能作为
「集合已崩」时的幅度门，不能作为独立判据。

**门控混合式（验证通过，2026-12-08 已实施：`0e7009a` + `a73cc19`）**：palette ΔE 仍为主判据；仅当 Jaccard <0.45（颜色集合已崩）时，
才用均值色 ΔE 抬级。规则：

```
if palette_de >= 6.0:      fail
elif palette_de >= 3.0:    warn
elif jaccard < 0.45 and mean_de >= 6.0:  fail
elif jaccard < 0.45 and mean_de >= 3.0:  warn
else:                      pass
```

56 目录复算：**1 条分歧**，即 `bound_c5_p18` pass→warn（真值 3.14，符合预期）。其余全部一致：
- 健康 5 目录全 pass（shots_制服 J=0.656≥0.45，均值色 4.36 被门控挡住）；
- 整体 +6（J=0.241、均值色 1.91）仍 pass，不恢复 Jaccard 的过报；
- 整体 +10（均值色 3.16）→ warn，补上漏检；
- 局部 30%（palette 3.14）仍 warn，不丢；
- 3 条等级不同（c5_p20 / c6_de30 / c6_50）方向不变。

**残留盲区要写明**：
1. 均值色参考基准是「跨视图两两比较取 max」，**所有视图一起偏移仍不可见**（互相之间无差异），归 `reference_anchor`，不归 C6；
2. 门控依赖 Jaccard，若某缺陷只改颜色不改集合且 palette 也低，仍会漏——当前样本未出现；
3. 均值 vs 中位数版本记 backlog，换资产后再评估（异常像素拉偏均值的问题当前不明显）。

实施时才改代码：第二次 `metric_switched`，`transition_detail` 写清
`max(palette, mean)-gated by jaccard`、palette-only 漏整体漂移（+10: 0.26 vs 真值 3.05）、Jaccard 保留；
3.0 语义升级为「均值色侧锚定的真实 ΔE warn 下限」，6.0 仍暂定（+14 均值色 4.23 未到 6.0，无真实锚点）；
C6 触发项加「palette 侧 / 均值色侧」标注；C5/C6 语义重叠（都是颜色差异）需在表里能区分触发者。

### 13.7 门控已实施（2026-12-08，`a73cc19`）：验证标准 56/56 一致

代码落地：

- `c6_level()`：palette ΔE 主判据；仅 `Jaccard < gate` 时均值色 ΔE 抬级。`side` 取 `"palette"` / `"mean_gated"` / `None`。
- 新增 `mean_color_deltae()`（前景均值色、跨视图两两取 max）与 `C6_GATE_JACCARD=0.45`；
  CLI `--c6-gate-jaccard` 可配，换资产调门控不改代码。
- C6 values 新增 `mean_color_deltae_max`、`gate_jaccard`、`deltae_side`；原 `deltae_max/jaccard/...` 保留。
- `manifest._sc_transition` 第二次 `metric_switched` 文案已写清因果（palette-only 漏整体漂移、裸 max 假红材质构成差）。
- 单测 `test_view_selfcheck` 45→53（门控决策 5 条 + 构成差集成 3 条），preflight 五项全绿。

**硬标准复算**：56 个可算目录用实现出的代码重跑，与 §13.6 的 CSV 判级 **0 条分歧**；
关键行：`shots_制服` pass（palette 0.23 / mean 4.36 / side None）、`bound_c5_p18` warn（mean_gated 3.35）、
整体 +6 pass（mean 1.91）、+10 warn（mean 3.16）、局部 30% warn（palette 3.14）。

**3.0 / 6.0 的准确语义（补前提）**：3.0 是「门控打开（Jaccard <0.45）时，均值色侧对应真实 ΔE 的 warn 下限」；
门控关闭时均值色不参与判级，`shots_制服` 的 4.36 不适用 3.0。把 3.0 调低而不打开门控，不会多抓任何东西。
6.0 同理仍暂定：+14 均值色 4.23 未到 6.0，fail 侧没有真实锚点。

**残留盲区（第四条）**：`Jaccard <0.45` 且 `mean <3.0` → pass。整体 +6（J 0.241、mean 1.91、真值 1.84）放过是对的，
但它同时意味着「集合崩了、均值却被大面积稳定像素拉低」的偏色会被整体放过——典型是局部颜色替换
（袖口红换蓝，面积小、桶集合变、均值不动）或纯色相偏移（桶成员变、亮度不变）。这是度量层已知边界，
不是门控 bug；等真实缺陷资产验证是否构成实际漏检，再决定是否值得再改。

**backlog**：均值 vs 中位数版本；Jaccard 门控相对化（复杂材质资产 Jaccard 基线可能天然接近 0.45，门控易误开），
等换资产后再评估。当前 0.45 是小样本下的固定值，可配。

### 13.8 C2 扩样本前的归因与渐进畸变（2026-12-08，未改代码）

**0.9804 的真实来源**：健康 7 目录里最低的是 `gray_私服2`（不是 gray_制服）。归因结果：

- 不是整体比例偏差：最优乘性比例 1.0014，残差 corr 仍是 0.9804；整体平移也不解释（加性偏移 2.14 后 corr 不变）。
- 是局部单行错位：profile 第 39 行 front 348 px、back 102 px（差 246），第 127 行 front 89、back 17（差 72）。
  profile 是 128 行缩略，**1 行 ≈ 1024 图上的 8 px**；即手臂末端的垂直位置差约 8 px、脚底边缘差约 8 px，其余行差 ≤7 px。
- 所以 0.9804 不是「天然不对称资产的一类基线」，而是「局部 8px 相位差」把 corr 从 0.999 拉到 0.980。是否算缺陷需人判；
  但它说明 **0.98 会误伤这类资产**，0.97 只剩 0.0104 余量。

**渐进畸变标定**（以 `shots_私服2` 为基线，只改 back 轮廓，逐行绕中心缩放，余弦窗）：

| 畸变 | 全剖面 corr | 带内 corr | 带内 max 宽度差（profile px） |
| --- | --- | --- | --- |
| 腰部缩窄 5% | 0.9997 | 0.9984 | 9 |
| 腰部缩窄 10% | 0.9992 | 0.9952 | 16 |
| 腰部缩窄 15% | 0.9984 | 0.9897 | 24 |
| 肩部缩窄 5% | 0.9997 | 0.9964 | 7 |
| 肩部缩窄 10% | 0.9994 | 0.9885 | 15 |

结论：**C2 对真实缺陷量级的局部形变几乎不敏感**。腰部缩窄 15%（1024 图上约 192 px、3.6% 体宽）全剖面 corr 仍 0.9984，
带内 corr 才 0.9897；把阈值从 0.90 提到 0.97 或 0.98 都抓不到。C2 只能抓「整体轮廓关系崩坏」（如垂直翻转 -0.024），
不能当局部形变判据。阈值调整不是当前主要动作，真正缺的是局部度量：候选 `max_row_width_dev / body_width`
（15% 腰部 ≈ 3.6%），需在更多资产上标定阈值后再定，本轮不改代码。

**C1/C2 分工缝（写入口径）**：C2 只测剖面形状相关性；整体平移/偏移由 C1 的 bbox 覆盖。
「形状不变但局部位置错」——如上面的手臂末端 8px 垂直错位、脚底边缘错位——两者都不管，是判据分工的缝。
因此 **C2 pass 只能读成「剖面形状相关性达标」，不能读成「剖面没问题」**。等真实缺陷资产验证是否需要补局部位置判据。

视觉证明：`C2_gray私服2_profile_2026-12-08.png`（front/back 轮廓叠图 + 宽度曲线）、
`C2_waist15_visual_2026-12-08.png`（腰部缩窄 15% 的原图/合成图/轮廓叠图）。这两张是本轮唯一的视觉回归材料；
数值回归（45→53 单测、preflight、56 目录）只证明判据代码没漂，不证明渲染图对。

### 13.9 局部宽度偏差已落记录项，但跨视图绝对值不能定阈值（2026-12-08，`e6c17f4`）

C2 values 新增（**只记录、不判级**）：`profile_dev_max_px`、`profile_dev_max_row`、`profile_dev_frac`、
`profile_dev_p95_px`。`manifest._core_digest` 排除 `profile_dev_` 前缀，补读数不会被误判成 `inputs_changed`；
transition 对「只补 C2 记录项」单独写 `metric_switched: C2 profile_dev... record-only`。单测 57/57、manifest 34/34、preflight 全绿。

**62 目录读数（健康 vs 合成畸变）**：

| 目录 | corr | max_dev_px | max_dev_row | max_dev_frac | p95_px |
| --- | --- | --- | --- | --- | --- |
| gray_制服 | 0.9991 | 15 | 2 | 5.8% | 3.0 |
| gray_私服2 | 0.9804 | 246 | 39 | 36.8% | 5.0 |
| shots_私服2 | 0.9998 | 23 | 30 | 3.4% | 2.0 |
| shots_制服 | 0.9876 | 45 | 109 | 17.4% | 20.6 |
| shots_私服2_tex | 0.9916 | 129 | 31 | 19.3% | **31.7** |
| gap_c2_waist15 | 0.9984 | 24 | 69 | 3.6% | 20.7 |
| gap_c2_waist10 | 0.9992 | 23 | 30 | 3.4% | 13.7 |
| gap_c2_waist5 | 0.9997 | 23 | 30 | 3.4% | 7.0 |

**结论（负结果）：跨视图 `max_row_width_dev` 不能直接当阈值。** 健康资产的最大值 45–246 px，
反而大于腰部缩窄 15% 的 24 px；p95 也一样（健康 tex 31.7 > 腰 15% 20.7）。
根因是 front/back 的天然轮廓不同（手臂末端单行相位差 246 px、发梢/衣摆边缘、脚底 8 px），
这些不是缺陷，但会被绝对值度量当成最大偏差。**“健康资产最大值就是天然阈值”在这批真资产上不成立。**

下一步只能走**同视角基线相对化**：固定机位、固定资产，比较「本次 front vs 上次 front」「本次 back vs 上次 back」，
而不是 front vs back；基线 profile 落 JSON（128 行），用平滑后的 `max |current - baseline| / baseline_max`
或「连续超差行数」做判据。这样天然 front/back 差异被消掉，只剩绑定/形变引入的变化。
在该度量未验证前，C2 阈值保持 0.90 不动，0.97/0.98 不落地；现有 `profile_dev_*` 仅用于积累真资产分布。

VRT（visual regression）仍按 §13.8 的建议：固定资产 + 固定机位渲 3 视图，闸门结果与图并排留档；
数值回归证明代码没漂，VRT 证明度量的语义没漂。

### 13.10 同视角重渲的底噪实测：逐像素全等，μ+3σ 会退化为 0（2026-12-08）

用同一 blend、同一参数（1024、同 seed）重渲 `朝武芳乃-私服-v4` 到 `reports/shots_朝武芳乃-私服-v4-2k_r2`：

- 三视图（front/back/right）逐像素 mean abs diff **0.0**，mask IoU **1.0**；
- 同视角 profile corr **1.0**，`profile_dev_max_px` **0**、p95 **0**。

结论：

1. **渲染是确定性的**：同环境同 seed 重渲不会产生底噪，「最近 N 次健康渲染 μ+3σ」会得到 μ=0、σ=0、阈值=0，
   任何真实改动都会报红——这不是可用的动态带，必须加**容差地板**（如 1 个 profile 行 ≈ 1024 图 8 px，或 1% 体宽），
   否则一次重渲就会把整批资产判红。
2. 真实「健康抖动」不来自渲染，而来自**资产本身的合法变化**（姿势微调、绑定修正、材质边缘）。要标定 μ/σ，
   需要同一资产的多次**不同但都健康**的版本，而不是同一文件重渲多次。当前没有这批样本，所以 μ+3σ 暂不可得。
3. 因此顺序必须是：先补固定机位重渲（已做，确认底噪 0）→ 再补健康变体（标定合法抖动）→ 才谈动态带；
   现有 62 目录的 `profile_dev_*` 全是跨视图量，**不能用来标定同视角基线**。

合成基线相对化的梯度（baseline back vs 畸变 back）：腰 5/10/15% = 9/16/24 px，肩 5/10% = 7/15 px。
若地板取 8 px（1 profile 行），腰 5% 刚好越线、腰 10/15% 明确越线；肩 5% 贴线。地板取 1% 体宽（约 7 px）时同样。
这只是「判定逻辑能跑通」，真实阈值仍要等健康变体样本。

### 13.11 姿势变体不是「健康抖动」：姿势必须像相机一样冻结（2026-12-08）

在芳乃私服固定机位基线上，构造 4 个姿势变体（`upper_arm_fk` 绕全局 Y 旋转 5°/10°、`torso` 绕全局 Z 旋转 3°/5°），
按同视角 profile 与基线比较：

| 变体 | front max / frac / p95 | back max / frac / p95 | right max / p95 | 连续 >5px 行数 |
|---|---|---|---|---|
| arm5 | 232 / 35.2% / 86.0 | 232 / 35.2% / 84.6 | 65 / 7.0 | 大段连续 |
| arm10 | 200 / 30.3% / 137.5 | 200 / 30.3% / 135.9 | 81 / 13.0 | 大段连续 |
| twist3 | 16 / 2.4% / 5.0 | 51 / 7.7% / 5.0 | 10 / 4.2% / 5.0 | 2 / 2 |
| twist5 | 131 / 19.9% / 8.65 | 131 / 19.9% / 8.0 | 17 / 7.1% / 9.0 | 6 / 9 |

视觉上 arm5 的振袖整体下摆位置改变、twist5 的和服前襟与头发外轮廓整体移位——**这是内容变化，不是噪声**。
只有 twist3 的 p95≈5px 可读成「小幅扰动」，但其 back 仍有单行 51px 的发梢尖峰。

由此得到两条协议级结论：

1. **姿势必须与相机一起冻结进环境指纹。** 姿势一旦变化，基线理应整体重建，而不是指望容差地板吸收。
   把 5°–10° 的姿势改动当「健康变体」会直接把地板抬到 30–80px，腰 5%（9px）将永久漏检。
2. **静置 T-pose 下，绑定权重与材质改动不会改变剪影。** 实测把 `DEF-thigh.L` 的权重整体 ×0.9（2273 个顶点）后，
   三视图 profile 偏差仍全 0（逐像素 max 3/2/7）；把唯一材质 Roughness 0→0.9 后逐像素也全 0（该材质在渲染中不产生可见高光差）。
   原因是静置姿势没有蒙皮形变、材质也不参与 alpha 剪影；因此**静置基线只能测几何/姿势，测不了权重质量**。

这直接修正了「用姿势变体标定健康噪声」的路线：不可行。可行的路线是：

- **姿态冻结基线**：地板取 1–2px（亚像素/抗锯齿余量），主判据为「连续超差行数 ≥ 3」，单行发梢尖峰不判红；
  腰 5%（9px、覆盖数十行）明确越线，twist3（连续 2 行）不判红。
- **若要验证绑定权重**，必须建立**标准姿势基线**（如统一 idle pose），在该姿势下重算 profile；
  静置 T-pose 基线的 C2 只能声明「几何/姿势未变」，不能声明「权重正常」。

当前 C2 仍 record-only，阈值 0.90 不动；地板与连续行判据在有了标准姿势基线后再切判级。

### 13.12 标准姿势基线与四宫格 VRT 落地：地板 2px、连续 3 行（2026-12-08）

**标准姿势基线。** 以「双臂下沉 5°」为固定姿势（`pose_std_base.blend`），同机位渲三视图作为基线；
在该姿势下对绑定权重做微调，构造三个健康变体：

| 变体 | 改动 | front max/p95 | back max/p95 | right max | 判级（地板 2, 连续 3） |
|---|---|---|---|---|---|
| pose_w_thigh90 | `DEF-thigh.L` ×0.9（2741 顶点） | 1 / 0.65 | 1 / 0.65 | 1 | PASS |
| pose_w_shin85 | `DEF-shin.L` ×0.85（442 顶点） | 0 | 0 | 0 | PASS |
| pose_w_pelvis95 | `DEF-pelvis.L` ×0.95（964 顶点） | 0 | 0 | 0 | PASS |

姿势化后权重改动终于能进入剪影，但 10–15% 的权重偏移只产生 **≤1px** 偏差：健康噪声的真实上界是 1px。

**判定规则定版（C2 record-only 口径）：**

- 地板 `FLOOR_PX = 2`（覆盖 1px 健康权重抖动 + 亚像素抗锯齿余量）；
- 主判据 `max_run_over_floor >= 3`，单行发梢/边缘尖峰不判红；
- 合成梯度复算（baseline back vs 畸变 back）：腰 5% max 8px / 连续 14 行，腰 10% 16px / 17 行，腰 15% 24px / 18 行；
  肩 5% 7px / 11 行，肩 10% 15px / 14 行。**腰 5% 与肩 5% 均能越线，健康权重变体全绿**。
- `corr` 只记录不判级；C2 阈值 0.90 仍不动。姿势与相机、seed 一起冻结进环境指纹。

**四宫格 VRT。** 新增 `_rigcheck/tools/viewer/vrt_report.py`：基线 / 当前 / 差异热力图 / 指标与判级；
指标含 corr、max、p95、over-floor 占比、连续超差行数与 verdict，落 `reports/vrt/<run_id>/`（`*_panel.png` + `metrics.json`）。
自检 `--selfcheck`（自比对必须 0/PASS），单测 `tests/test_vrt_report.py` 4/4。

演示：

- 绿样：`reports/vrt/run_pose_weight90/front_panel.png`（权重 ×0.9，max 1px，run 0，PASS）；
- 红样：`reports/vrt/run_waist5/back_panel.png`（腰 5%，max 8px，run 14，FAIL），热力图只亮在腰侧，人工一眼可判。

基线冻结流程：基线图与 profile 一起入库；基线只在确认合法后更新并打 `baseline_approved`；
判级变化时四宫格即评审材料。C2 仍 record-only，累计 2–3 个资产的标准姿势基线后再切判级。

### 13.13 同帧左右边缘差：用全分辨率替换 128 段行宽（2026-12-08）

新增 `_rigcheck/tools/viewer/edge_diff.py`：不做 bbox 高度重采样，直接在同分辨率画布上逐行取 `x_left(y)`、`x_right(y)`，
比较两条边缘。画布不一致直接拒绝（要求重建基线），连续超差按图像像素行计（`run_min = max(3, H/256)`，
1024 图 = 4 行），并记录质心平移、收缩/扩张面积。

**健康样本（pose_std_base，1024）：**

| 变体 | front max/run | back max/run | right max/run | 收缩面积占比 | 判级 |
|---|---|---|---|---|---|
| thigh90 | 1 / 0 | 1 / 0 | 1 / 0 | 0.02% | PASS |
| shin85 | 0 / 0 | 0 / 0 | 0 / 0 | 0 | PASS |
| pelvis95 | 0 / 0 | 0 / 0 | 1 / 0 | 0 | PASS |

同机位重渲 r2：三视图 max 0 / run 0 / shift 0，仍全等。

**合成梯度（baseline `shots_私服2` back）：**

| 样本 | max edge | p95 | 连续 >2px | 收缩面积 | 质心位移 | 判级 |
|---|---|---|---|---|---|---|
| 腰 5% | 4px | 3.0 | 77 行 | 0.53% | (-0.01, -0.55) | FAIL |
| 腰 10% | 8px | 6.0 | 106 行 | 1.05% | (-0.02, -1.05) | FAIL |
| 腰 15% | 13px | 9.85 | 116 行 | 1.58% | (-0.03, -1.60) | FAIL |
| 肩 5% | 4px | 3.0 | 61 行 | 0.36% | (-0.08, 0.98) | FAIL |
| 肩 10% | 9px | 6.0 | 82 行 | 0.74% | (-0.18, 2.02) | FAIL |

**结论：**

1. 健康上界仍是 1px，腰 5% 在图像像素口径下为 4px、连续 77 行——不再是旧口径里「8 个 profile 单位」的模糊读数，
   `2px 地板 + 连续 4 行` 有 2px / 数百行量级的余量，误报与漏报不再贴线。
2. 旧的 128 段行宽把腰 5% 读成 8px（每段约 5–6 图像行），实际边缘只偏 4 个图像像素；
   旧口径放大了小形变、又可能跳过 1–2 行高的真实缺陷，已废弃作为判级输入。
3. 补了三类盲区测试：横向平移 5px（FAIL）、纵向平移 5px（质心位移 FAIL）、局部缩窄 20 行（FAIL）；
   单行 40px 尖峰（run=1）PASS，符合「不把发丝单行当缺陷」。
4. **质心位移 > 地板也判红**：同机位同姿势下整体平移本身就是变化；肩 10% 的 dy=2.02 会同时命中平移与连续行。
   这也补上了「均匀竖移在逐行边缘上不可见」的角落。

**仍未覆盖（登记）：** 边缘差仍是二维投影，前后层遮挡、身体内部破洞、左右宽度相同但内部拓扑变化仍看不见；
这些需要深度/法线通道或面积/连通域补测。标准姿势只压到肩 5°，肘膝大角度未覆盖。

C2 暂时仍 record-only；下一步把 `edge_diff` 的 `max_edge_dev_px / max_run / shrink_area_frac / centroid_shift` 写进 values，
不动判级，等 2–3 个资产的标准姿势基线齐了再切。

### 13.14 C2 接边缘差 + 基线库：corr 退役，pose_hash 稳定（2026-12-08）

**C2 统一口径。** C2 改为 record-only：`corr` 与 `profile_dev_*` 只记不判，level 恒为 pass（缺视图才 untested）；
同帧边缘指标写入同一 C2 values：

- `edge_max_px / edge_max_run / edge_shrink_frac / edge_centroid_shift / edge_verdict / edge_views`
- `edge_detail`：逐视图 `max_edge_dev_px / max_run / shrink / centroid_shift / verdict`

实测 `pose_w_thigh90` 对标准姿势基线：三视图 `edge_views=3`、`edge_max_px=1`、`edge_max_run=0`、
`shrink=0.02%`、`verdict=PASS`；横移 5px 的合成样本 `edge_max_px=5 / verdict=FAIL`，但 C2 level 仍 pass——
这正是 record-only 的预期。

`manifest._core_digest` 排除 `corr`、`profile_dev_`、`edge_` 前缀；过渡文案改为
「C2 metric upgraded to edge_diff, record-only; corr/profile_dev retired from verdict」。
历史健康资产 core_digest 不变；C2 由 fail 变 pass 的资产会显式记 `metric_switched`，不会冒充 inputs_changed。

**pose_hash。** 新增 `_rigcheck/pose/pose_hash.py`（Blender 内运行）：所有 armature 的 `pose.bones[*].matrix`
与 `matrix_world`，统一 round 4 位后排序哈希。实测：

- `pose_std_base` 与 `pose_w_thigh90`（只改权重）→ `bc2bf44e2dfff55e`，一致；
- 同 blend 连跑两次 → 一致；
- `healthy_pose_arm10`（姿势改 10°）→ `809245a19dd22372`，区分成功。

姿势不变、只改权重/材质不会伪造环境变化；姿势一变 hash 必变，基线必须重建。

**baseline_edges.json。** 新增 `_rigcheck/infrastructure/reports/baseline_store.py`：

```
assets[asset][view][env_hash] = {
  env_hash, pose_hash, height, left_edges[], right_edges[],
  floor, run_min, approved_by, approved_at
}
```

- `env_hash = stable_hash({engine,w,h,seed,pose_hash,blender})`，数值 round 4；
- `record` 显式要求 `--approved-by`，同 env 重复记录默认 `exists`，必须 `--force` 才覆盖——**不做 EWMA 自动漂移**；
- 已登记 `pose_std_base` 三视图到 `.work/c2_baseline/baseline_edges.json`（env `2dd8d7f86067ed9b`）。

用法：

```
python3 infrastructure/reports/baseline_store.py env --width 1024 --height 1024 --seed 1 \
    --pose-hash bc2bf44e2dfff55e --blender 5.2.5
python3 infrastructure/reports/baseline_store.py record --store baseline_edges.json --shots DIR \
    --env-hash ... --pose-hash ... --approved-by user --views front,back,right
python3 run.py viewselfcheck --shots DIR --baseline-store baseline_edges.json \
    --asset-id pose_std_base --env-hash 2dd8d7f86067ed9b
```

`run.py shots` 也接 `--baseline-store / --asset-id / --env-hash`；未给 env 时直接 `BASELINE_MISS`，不猜其他环境。

**回归：** `test_edge_diff` 5/5、`test_baseline_store` 4/4、`test_vrt_report` 4/4、`test_view_selfcheck` 62/62、
`test_manifest_selfcheck` 34/34、`test_shot_base` 25/25、`test_precommit_paths` 通过；preflight 五项全绿。

**未完成：** `run.py shots` 尚未自动从 blend 生成 pose sidecar 并推导 env_hash，目前需显式传；
基线库入 git、`baseline_approved` tag 与三视图聚合仍未做。

### 13.15 全自动 sidecar + env_hash；三视图聚合；3 资产闭环（2026-12-08）

**渲染侧 sidecar。** `shot/shot_turnaround.py` 渲完三视图后落 `<outdir>/pose_sidecar.json`：

- `pose_hash`（复用 `pose/pose_hash.py`，全部 armature 的 `pose.bones.matrix` + `matrix_world`，round 4）；
- `blender_version / engine / resolution / seed / frame / film_transparent`；
- `cams`：front/side/back 三台相机的 `matrix_world`（round 6）。

无骨架资产 `pose_hash` 记 null 并写 `pose_error`，不阻断仅渲图；但基线流程会拒绝。

**run.py shots 推导 env_hash。** 渲染完成后读 sidecar，`baseline_store.env_from_sidecar()`：

- 版本号取主版本（`5.2.5-alpha → 5.2`），避免小版本抖动全局失效；
- `env = stable_hash({engine,w,h,seed,pose_hash,blender_major})`；
- 手传 `--env-hash` 与推导值不一致 → 硬错误，不静默采信；
- sidecar 缺失 / pose_hash 为空且用了 `--baseline-store` → 硬错误，不猜默认值。

实测闭环（无需再手敲 hash）：

```
python3 run.py shots --blend .work/c2_variants/pose_w_thigh90.blend \
  --outdir reports/visual_proof/pose_std_auto_w90 --size 1024 \
  --baseline-store .work/c2_baseline/baseline_edges.json --asset-id pose_std_auto
→ ENV_HASH 3f4bea6baf2fcb46 pose=bc2bf44e2dfff55e
→ C2 同帧边缘 max 1px / 连续 0 行 / 收缩 0.02% / 聚合 PASS
```

权重变体与基线姿势 hash 相同，env 自动命中，C2 记录直接写进 `selfcheck.json`。

**三视图聚合（`edge_diff.aggregate_views`）。**

- `back` FAIL → 全局 FAIL（主视角一票否决）；
- `back` PASS 时，front/right 单视图 FAIL 先记 flagged；若该视图 `shrink > 1%` 或 `shift_over_floor` → 全局 WARN；
- front 与 right 同时 FAIL → 全局 WARN；
- 其余 PASS，flagged 仍写进 values 供人工看。

C2 values 增加 `edge_reason / edge_flagged_views`；聚合 verdict 仍 record-only，不改 C2 level。
单测覆盖：back veto、单边 FAIL 不红、双边 FAIL 升 WARN、面积/位移单票升 WARN、缺 back 单边 WARN。

**3 资产基线登记（首遍渲染即基线，`--approved-by cli`）：**

| 资产 | env_hash | pose_hash | C2 自比对 |
|---|---|---|---|
| pose_std_auto（芳乃私服） | `3f4bea6baf2fcb46` | `bc2bf44e2dfff55e` | edge 0px / run 0 / PASS |
| pose_std_fangnai_uniform（芳乃制服） | `17621d5fc3f58a4c` | `20a8dd36f7262d75` | edge 0px / run 0 / PASS |
| pose_std_congyu_uniform（丛雨制服） | `e4497e2818797aff` | `a320f0424abc17d0` | edge 0px / run 0 / PASS |

芳乃制服 `SELFCHECK PASS`（0 fail）；丛雨制服 C6 因跨视图配色构成判 fail，C2 仍 0/0 PASS，互不干扰。
基线库现为 `.work/c2_baseline/baseline_edges.json`，显式审批、无自动漂移。

**回归：** `test_edge_diff` 6/6、`test_baseline_store` 5/5、`test_vrt_report` 4/4、`test_view_selfcheck` 62/62、
`test_manifest_selfcheck` 34/34、`test_shot_base` 25/25、precommit 通过；preflight 全绿。

**下一步：** 基线库入 git + `baseline_approved` tag；对另外两资产做权重压力变体；积累 10+ 资产后回看
front/right 的 flagged 误报率，再决定是否给 right 降权。

### 13.16 蒙皮压力样本：剧烈塌陷召回、30% 权重微调不误伤；分带面积与动态地板（2026-12-08）

**肘 90° 压力基线。** 从 `pose_std_base` 把 `forearm_fk.L/R` 绕局部 Z 各转 90°（左右镜像），
得到 `stress_elbow90_clean`；env `b49ae10a242443d7`、pose `3ea3013d9f66b43b`，登记为基线。

| 变体 | 改动 | max edge | 连续行 | 收缩 | shift | 聚合 |
|---|---|---|---|---|---|---|
| stress_elbow90_w70 | `DEF-forearm.L` ×0.7（768 顶点） | 193px | 4 行（front） | 0.40% | -1.21px | **PASS**（flagged front） |
| stress_elbow90_w0 | `DEF-forearm.L` 权重清零（871 顶点） | 190px | 892 行 | 0.51% | -4.99px | **FAIL**（back_veto） |

- w70 的 193px 只是一处发梢单行尖峰，run 仅 4 行、人眼两图几乎无差；front 单视图 FAIL 被聚合压成 PASS，
  只记 `flagged_views=['front']`——这正是「单视图尖峰不误伤」的预期。
- w0 是真实的左袖塌陷：back 主视角触发连续超差，聚合直接 FAIL；人眼可见左袖缩短、手部消失。
  说明「back 一票否决」抓住的是轮廓级真实形变，不是单行毛刺。

**分带面积（`band_fg`）。** `edge_diff.band_fg()` 按 16 行分带统计前景像素；基线库存 `band_fg`，
比较记 `band_fg_delta_max_frac / band_fg_delta_bands`（阈值 >3%）。合成测试：内部挖洞 10×40px 时
`max_edge_dev_px=0`（左右外沿不动），但 band 面积差 >3% 且列出所在带——补上「外沿不变的内洞/间隙」盲区。
C2 values 加 `edge_band_delta_max`；与 C4 分工：C4 管连通域碎屑/断体，C2 分带管主体内部空洞，暂不判级。

**动态地板。** `floor_for(H)=max(2, round(H/512))`：1024→2、2048→4、4K→8。
`baseline_store.record` 按图高自动写 floor/run_min；`edge_diff.compare_*` 未传 floor 时按当前图高推导；
VRT 与 C2 都读 entry 的 floor。单测 `floor_for(1024/2048/4096)=2/4/8`。

三个资产基线已重录，带 `band_fg` 与动态 floor；自比对 band 差 0、edge 0/0。

**回归：** `test_edge_diff` 8/8、`test_baseline_store` 5/5、`test_vrt_report` 4/4、`test_view_selfcheck` 62/62、
`test_manifest_selfcheck` 34/34、`test_shot_base` 25/25、precommit 通过；preflight 全绿。

**未完成：** shoulder45 专项与真实 2048/4K 重渲未做（公式和单测已覆盖，实际抗锯齿读数待验）；
分带面积尚未参与聚合判级。

### 13.17 shoulder45 专项与 2048 实测：分带抓腋下，run_min 高分辨率仍有余量（2026-12-08）

**shoulder45。** 在 `pose_std_base` 上把 `upper_arm_fk.L/R` 绕局部 Y 各转 ±45°，得到 `shoulder45_clean`
（env `48c1cff57a453973`、pose `f4c96bdbec8681b2`）。

| 变体 | 改动 | max edge | 连续行 | shrink | band 最大差 | 聚合 |
|---|---|---|---|---|---|---|
| 单组清零 | 仅 `DEF-upper_arm.L` = 0（1335 顶点） | 52px | 1 行 | 0.01% | 0.78% | PASS |
| 整臂清零 | shoulder/upper_arm/forearm/hand 六组 = 0（5881 顶点） | 89px | 96–99 行 | 0.01% | **13.2%（band 17–22）** | **FAIL（back_veto）** |

单组清零在人眼图上几乎无差：其他权重把袖子撑住了，C2 判 PASS 是正确的不误伤。
整臂清零后左袖明显塌陷，front/back/right 三视图全部 FAIL，back 一票否决；**`shrink_area_frac` 只有 0.01%，
但 `band_fg_delta_max_frac` 到 13.2%、命中 band 17–22（腋下/上臂高度）**——分带面积正是抓这种「外沿还在、内部面积没了」的补盲。

这说明：边缘差对腋下遮挡/穿插不一定敏感，分带面积必须一起看；两者同时亮才是强证据。

**2048 实测。** 用 `shoulder45_clean` 在 2048 重渲：

- env `10b1b4114633788f`、floor 自动 = 4、run_min = 8；
- 同参数重渲 r2：三视图 `max 0px / run 0 / shift 0`，2048 下 EEVEE 仍确定性，AA 没有产生随机游走；
- 整臂清零变体在 2048：`max 179px / 连续 201 行`，对 run_min=8 有 25 倍余量，floor 4 也远低于 179px。
  高分辨率下 `H//256` 的 run_min 缩放没有把真实缺陷放过。

**4K 未实测**（单帧成本高）；`floor_for(4096)=8`、`run_min=16` 只有公式与单测覆盖，待补一轮真实重渲。

**manifest 金样刷新：** 发现 `checks.deform_probe.blend` 的被测件归属字段已进 manifest 但金样未更新（与本轮 C2 无关），
已把 3 个 golden 与 outfit 子块补上 `blend`，preflight 恢复全绿。

**回归：** `test_edge_diff` 8/8、`test_baseline_store` 5/5、`test_vrt_report` 4/4、`test_view_selfcheck` 62/62、
`test_manifest_selfcheck` 34/34、`test_shot_base` 25/25、precommit 通过；manifest 金样 3/3；preflight 全绿。

### 13.18 C2 接 WARN：聚合 verdict 进 overall；VRT 自动归档；台账固化（2026-12-08）

**C2 从 record-only 升 WARN。** `edge_verdict ∈ {FAIL, WARN}` 时 C2 level = `warn`；否则 `pass`。
`--strict` 只对 `edge_verdict=FAIL` 生效（`escalate_under_strict=True`），单视图 WARN 不升红；
默认不阻断，跑完 `n_fail` 不变、rc 仍为 0。

实测：

- `shoulder45_broken2`（整臂清零）：C2 `warn`，值 `max 89px / 连续 99 行 / band 13.2% / 聚合 FAIL(back_veto)`；
  其余 C6 也 fail，所以整体仍 FAIL。
- `stress_elbow90_w0`：C2 `warn`，`max 190 / 892 行 / 聚合 FAIL`。
- 单视图横移 5px：聚合 WARN、C2 warn、`escalate_under_strict=False`，`--strict` 不升红。

`run.py shots` 的 `overall` 改为三态：`fail`（有 fail）、`warn`（无 fail 但有 warn）、`pass`；
`gate` 对应 `hard/soft/pass`。C2 的 warn 现在能进 `selfcheck.json.overall`，但默认 rc 不变。

**VRT 自动归档。** `run.py shots` 检测到 C2 `edge_detail` 且命中基线时：

- 逐视图生成四宫格到 `reports/vrt/<outdir名>/<env_hash>/<view>_panel.png` + `metrics.json`；
- `selfcheck.json` 写 `vrt_report_path`；
- 基线库 entry 新增 `shots_dir`（基线图目录），否则只报 `VRT_ERROR`，不阻断。
- 实测 `shoulder45_broken2`：`VRT_REPORT .../reports/vrt/shoulder45_broken2/48c1cff57a453973`，
  selfcheck `vrt_report_path` 同步落盘。

**台账固化。** `manifest.selfcheck_block()` 在 selfcheck 块新增 `c2` 摘要：

```
c2 = {level, edge_verdict, edge_max_px, edge_max_run, edge_band_delta_max, flagged_views}
```

checks 里的完整 `edge_detail` 仍原样保留；下游不用翻 values 才能看到「过了但有腋下塌陷警告」。

**4K：** 暂缓，留 TODO。2048 已实测确定性（0px）且 201 行缺陷对 run_min=8 有 25 倍余量；
4096 的 floor=8/run_min=16 仅公式覆盖。

**未做：** `profile_dev_*` / `corr` 仍留在 values 作历史记录，尚未删除或移入 legacy；
下一个版本清理。VRT 归档目前只在 `run.py shots`，`run.py viewselfcheck` 单跑不生成图。

**回归：** `test_edge_diff` 8/8、`test_baseline_store` 5/5、`test_vrt_report` 4/4、`test_view_selfcheck` 64/64、
`test_manifest_selfcheck` 34/34、`test_shot_base` 25/25、precommit 通过；manifest 金样 3/3；preflight 全绿。
另修了 `rigcheck_util.py` 一处被合并成一行的 `rel, sha = ... if not rel:` 语法损坏（与本轮 C2 无关）。

### 13.19 left 视图激活 C3、VRT max-row 标注、全量批量回归（2026-12-08）

**left 视图。** `shot/shot_turnaround.py` 增加 `left = -side_dir`，四视图顺序 front / left / side / back；
`pose_sidecar.cams` 同步多一个 `left`。三宫格仍只用 front/side/back（`grid_tags` 过滤），
避免改航拍拼图与 run.py 三格标注；left 单独成 PNG 供 C3。

**C3 去头顶。** 直接跑 left vs flip(right)，健康芳乃资产全身 IoU 0.856（单侧马尾/发饰），会假红。
改为只比 bbox 顶部 20% 以下的身体（`C3_HEAD_FRAC=0.20`），全身 IoU 只记录：
- `shoulder45_clean` 512：全身 0.857 → 身体 0.933，C3 pass。
- `pose_std_base` 1024：全身 0.856 → 身体 0.938，C3 pass。
合成边界 `bound_c3_1/2/3px` pass，`4/5/10/20px` 与 `inject_c3` fail，说明去头顶没有把 C3 废掉。
values 新增 `iou_full`、`head_frac_cropped`；判级仍用 `iou`（身体）。

**VRT max-row 标注。** `edge_diff` 返回值新增 `max_dev_row` / `max_dev_side`；
`vrt_report.make_panel` 在 baseline/current/heatmap 三格画 `row N` 粉色虚线，
右下文本写 `max edge ... @ row N (left/right)`。`metrics.json` 同步落 `max_dev_row`。
实测 `shoulder45_broken2` front：max 89px @ row 574 (left)。

**全量批量回归。** 对 `reports/visual_proof` 下 115 个目录跑 `run.py viewselfcheck`（8 线程）：
- 21 个是 overlay/limb/viewcompare 产物目录（同视角多张 diff/heat/panel/pose），
  触发「视图歧义」rc=2，不属渲染目录；有效 94 个。
- 有效 94：PASS 30 / FAIL 49 / WARN 12 / UNTESTED 3。
- C3：pass 4 / fail 5 / na 85；C2：pass 91 / na 3。
- **C2 误报率本轮不能测**：94 个目录里只有 6 组登记过基线，绝大多数 C2 走 record-only，
  必然 pass。要测误报率必须先给每件资产建 baseline（render + accept），不是重跑 selfcheck 能得到的。
- VRT 产出成本：`shoulder45_broken2` 3 视图 1.2MB（约 0.4MB/视图）；全量 60 件 × 4 视图约 100MB/轮。
- 台账 `batch_selfcheck_2026-12-08.json` 已落聊天目录。

**清理。** C2 values 顶层 `corr` / `profile_dev_*` 移入 `legacy_metrics`；
`manifest._RECORD_ONLY` 增加 `legacy_metrics`，core_digest 仍不受影响。
下游读旧字段会失效，这是有意的破窗；旧 CSV 与飞书备注暂留作历史。

**回归：** edge_diff 8/8、baseline_store 5/5、vrt_report 4/4、view_selfcheck 66/66、
manifest 34/34、shot_base 25/25、precommit 通过。

### 13.20 误报审计：C4 发型配件降级；其余工具的收敛结论（2026-12-08）

**审计口径。** 取 15 个已知健康目录（3 个基线资产、芳乃/丛雨制服、权重变体、材质变体、gray/shots 原图），逐项看 C1–C6。
结论：

- C1：15/15 pass，无假红；4 个 fail 全在 `bound_c1_*`。
- C2：15/15 pass；但只有 1 个可比基线（`pose_std_auto_w90`），仍不能算误报率。
- C3：有 left 的 2 个健康样本全 pass（0.933/0.938）；5 个 fail 全是 `bound_c3_4/5/10/20px` 与 `inject_c3`。
- C4：**8/15 健康资产假 fail**，全部是芳乃私服双马尾在 back 被拆成远端块（约 1141 px）。
- C5：15/15 pass；9 个 fail 全在 `bound_c5_*`。
- C6：14/15 pass；1 个假 fail `pose_std_congyu_uniform`（palette 0.75 但 mean_gated 8.76，J 0.42）。

**C4 收敛。** 远端小块若起点落在主体 bbox 顶部 25% 内（`C4_HAIR_ZONE=0.25`）
且 ≤5% 主体（`C4_HAIR_MAX_FRAC=0.05`），判为发型/配件，C4 降 `warn` 并 `escalate_under_strict=False`。
真实散件仍 `fail`：`bound_c4_169px`、`bound_c4_729px`、`inject_c4`。
效果：健康芳乃私服从 C4 fail 变 warn（`far 1141px` 仍记录在 values），全量 C4 fail 25 → 3。
但 `shots_制服` 的 2927px 大块仍走原 `far_big` warn；C4 warn 全量 29，需要靠 baseline 白名单再收敛，
否则 35 个 WARN 会稀释报告注意力。

**C6 未动。** `mean_gated` 的 fail 线仍是 6.0；`pose_std_congyu_uniform` 仍 fail。
这条是 C6 唯一健康假红，根因是「均值色混入材质构成」的已知盲区。建议把 mean-only 的 fail 上限压到
warn（palette 仍是唯一 fail 主判据），但这会改已接受的 C6 语义，等拍板，不先斩后奏。

**全量前后对比（有效 95 个目录）：**

| 状态 | C4 降级前 | C4 降级后 |
|---|---|---|
| FAIL | 49 | 27 |
| WARN | 12 | 35 |
| PASS | 30 | 30 |
| C4 fail | 25 | 3 |

剩余 FAIL 全部是 `bound_*` / `inject_*` 合成反例 + `pose_std_congyu_uniform`；
健康资产不再被 C4 硬拦。C4 现在是「发型配件 warn、真实散件 fail」，但 warn 仍偏多。

**回归：** `test_view_selfcheck` 68/68，其余同 §13.19。

### 13.21 C4 发饰放行、C6 mean-only 封顶 warn；出图审计（2026-12-08）

**C4 再收敛。** 顶部 25% 内、≤5% 主体的远端小块，从 `warn` 改 `pass`（`hair_far_px` 仍写 values）。
理由：这是发型/配件的合法分离，不是缺陷；warn 29 条会把报告稀释成噪声。
真实散件仍 fail：`bound_c4_169px`、`bound_c4_729px`、`inject_c4`。

**C6 收敛。** `mean_gated` 单独越 6.0 不再 fail，只 warn；C6 的 fail 只由 palette 给出。
依据：`bound_c6_50/de45/de60/de80/inject_c6` 全部是 palette 侧触发，mean-only 封顶不影响合成召回；
`pose_std_congyu_uniform`（palette 0.75 / mean 8.76）由 fail 变 warn。

**最终全量（95 个有效目录）：**

- PASS 53 / FAIL 26 / WARN 13 / UNTESTED 3。
- FAIL 26 全部是 `bound_*` / `inject_*` 合成反例，**无真实资产 fail**。
- C4：pass 86 / warn 6 / fail 3。
- C6：pass 81 / warn 8 / fail 5。
- 剩余 warn：`bound_c4_*` 超大散件、`bound_c5_p20`/`bound_c6_de30`、`gap_de_30..45`、
  `pose_std_congyu_uniform`（C6 构成差）、`shots_制服`（C4 脚部大块 2927px）。

**出图审计。** 对有效渲染目录逐视图检查：空白、出界、分辨率混杂、跨视图同图复用。
结果 0 个异常；四视图（front/left/side/back）背景一致（203,203,203,255），
`pose_std_left1024` C3 身体 IoU 0.938。三宫格仍只拼 front/side/back，left 单图存在。

**C2 仍缺口径。** 95 个目录中 C2 仍 92 pass / 3 na，但没有真实基线分母；不能据此算误报率。
下一步若继续收敛，应给 C4 建「已审批配件连通块」白名单，而不是继续调 25%/5% 阈值。

### 13.22 输出契约重构：evidence / zoom / checks_summary / 审批说明（2026-12-08）

按 3-3-1 证据预算落地第一刀，不动判据数学。

**evidence 契约。** `view_selfcheck.add()` 增加 `cause / summary / evidence / crop`：
- `summary` 限制 72 字，`text()` 优先打印 summary，不再把整条 msg 刷到命令行；
- `evidence` 最多 3 条，每条必须有 `metric`，尽量带 `view + row/bbox`；
- C2 写 `edge_dev_px(row,side) / run_over_floor / band_fg_delta_frac`；
- C4 写 `far_px(bbox)` 或 `body_frac(bbox)`；
- C6 写 `palette_deltae(view) / mean_color_deltae(view) / jaccard`；
- C1/C3/C5 补 `cause/summary/evidence`，`values` 全量保留为溢出层。

实测 `shoulder45_broken2` 的 CLI 从 7 行长句压到：
`C2 warn 边缘聚合 FAIL（back_veto） [edge_dev]`，完整 metric 仍在 JSON。

**VRT 放大带。** `vrt_report.make_zoom()` 输出 `<view>_zoom.png`：
`crop_height = max(80, round(H/8))`（1024→128px，4K→512px），三联 baseline/current/diff，
`metrics.json` 新增 `zoom_path`；`make_panel` 原有四宫格不动。
`row 574` 的实例：全局横线仍只粗定位，zoom 里能直接看袖口末端变化。

**无 baseline 的降级图。** `vrt_report.make_evidence_panel()` 输出 current + 红框 + px 标签；
`run.py shots` 对 C4 fail/warn 且有 `boxes` 的视图生成 `<view>_evidence.png`，
落到 `reports/vrt/<outdir>/no_baseline/`，并写 `vrt_report_path`。
C2 仍走 baseline 四宫格；C4 这种“只有当前图”的检查不再只报数字。

**checks_summary。** `manifest.selfcheck_block()` 保留 `c2` 兼容字段，新增通用
`checks_summary`：非 pass 结论前置，最多 3 条，含 `id/level/cause/summary/evidence/crop`。
`checks` 数组不再丢弃 cause/evidence/crop。

**基线审批。** `baseline_store.record_views()` 与 CLI `record` 强制 `--note`（变更说明/参考原画），
entry 写 `approval_note`；无 note 直接 ValueError。已有 entry 无 note 是历史欠账，
下次 force 覆盖时必须补说明。基线库仍未入 git/tag，作为下一阶段治理项，不阻塞本轮。

**回归：** edge_diff 8/8、baseline_store 5/5、vrt_report 4/4、view_selfcheck 71/71、
manifest 37/37、shot_base 25/25、precommit 通过；manifest 金样 3/3；preflight 全绿。
**未做：** `shot_turnaround` 的 2×2 evidence contact sheet；C6 无 bbox，暂不出图。

### 13.23 基线治理落地：入库快照 + 审批 tag + 强制说明（2026-12-08）

- 受控副本：`_rigcheck/baselines/c2/baseline_edges.json`（约 580KB，7 资产 / 21 视图条目），
  原 `.work/c2_baseline/baseline_edges.json` 保留为工作副本。
- 治理说明：`_rigcheck/baselines/c2/README.md`。
- 审批快照：annotated git tag `baseline-approved-c2-2026-12-08` 指向首次入库提交 `ccdc8e2`。
- 迁移字段：历史 entry 补 `approval_note=migrated from .work pre-governance (initial baseline)`
  和 `approved_tag=baseline-approved-c2-2026-12-08`；只补说明，不改边缘数据。
- 新记录：`record_views()` 与 CLI `record` 强制 `--note`；entry 写 `approval_note`。
  同一 `asset/view/env` 仍默认拒绝，覆盖要 `--force` + note。
- 验证：用受控副本对 `pose_std_auto_w90` 比对，C2 PASS，C0–C6 全绿（C3 仍 na）。
- 局限：基线文件 580KB 未上 LFS；`shots_dir` 仍是绝对路径，换机需同步渲染图。

### 13.24 C4 配件白名单：从阈值启发式到基线签名（2026-12-08）

- `view_selfcheck.far_component_signatures(mask)`：提取远端块签名 `bbox/px/cx/cy`。
- `baseline_store.record_views()` 在 entry 写 `far_components`；受控基线已回填 18/21 条，
  其余 3 条无远端块。`pose_std_auto` back 有 2 个、`stress_elbow90_clean` back 2 个、
  `shoulder45_clean` back 1 个。
- C4 判定：当前远端块若与基线签名中心距 ≤`max(4, H*1%)` 且面积比 0.5–2.0，放行；
  未命中的远端块才走原 hair/far 规则。这样“已审批发型”不依赖顶部 25% 阈值。
- 实测：`pose_std_auto_w90` 对 `pose_std_auto` 基线，C4 从「发型/配件远端块放行」变成真正
  `pass 无断体、无远端碎屑`；新增块仍 fail（单测）。
- 受控基线 tag 更新为 `baseline-approved-c2-2026-12-08-r2`（新增签名，不改边缘数据）。
- 局限：白名单签名是 bbox/中心/面积，强形变/换装后需重新审批；仍不能区分“同位置的新缺陷”。

### 13.25 2×2 evidence contact sheet 与 C6 色板（2026-12-08）

- `shot_turnaround` 仍输出 4 单视图 + 3 宫格；新增 `vrt_report.make_contact_sheet()`：
  按 front/left/right/back 拼 2×2，每格标注 `view · 该视图的 fail/warn cause`；
  不依赖 Blender 字体，纯 PIL，输出 `reports/vrt/<outdir>/contact_sheet.png`。
- `make_palette_panel()`：C6 出图降级方案，按视图列 top 6 量化色 + 占比（按占比排序，
  4bit 桶中心 RGB），输出 `palette_panel.png`。
- `run.py shots` 自动生成 contact sheet；C6 fail/warn 时同时生成 palette panel，
  `selfcheck.json` 写 `contact_sheet_path` / `color_report_path`；
  `manifest.selfcheck_block()` 同步 `contact_sheet` / `color_report`。
- 实测 `pose_std_left1024`：contact 四格齐全（front/left/right/back），
  C6 色板 top 色与渲染主色一致。
- 回归：view_selfcheck 73/73、vrt_report 5/5、manifest 37/37，preflight 全绿。

### 13.26 输出层契约收敛：view_contract + contact_sheet 单源（2026-12-08）

- 新增 `_rigcheck/view/view_contract.py` 作为视图命名唯一真相源：
  `CANONICAL=(front,left,right,back,q34)`；别名 `side→right`、`side_left→left`、
  `side_right→right`、`persp/perspective→q34`。`normalize_views()` 撞名直接报错；
  `order()` 统一排序；`require_pair()` 给 C3 这类成对检查显式报缺。
- `view_selfcheck._ALIAS` 已删除，改为 import `normalize_view`；`side_left` 现在落 `left`，
  C3 不再因为文件名没别名而静默 na。
- `shot_turnaround` 输出标签改为 `front/left/right/back`（旧 `side` 仍由契约映射为 `right`）；
  `shotlib._VIEW` 同时登记 `left/right` 与旧名；`run.py` 三宫格标签同步为 `right`。
- `vrt_report.make_contact_sheet()` 不再自己 numpy/PIL 拼 2×2：改为组装 index 后调用
  `contact_sheet.main()`，复用其标题/判词/MISSING/分页/CJK 字体；单格 caption 用
  `labels` 显式覆盖。`contact_sheet.tile_caption()` 新增 `labels` 优先分支。
- 输出落点：`run.py shots` 默认 `reports/shots/<asset>/`；contact sheet / palette 写到资产目录内
  `outdir/contact_sheet.png`、`outdir/palette_panel.png`；C2/C4 证据改写到
  `outdir/vrt/<env_hash>/`、`outdir/vrt/no_baseline/`。新输出不再写顶层 `reports/vrt/<outdir>`。
- 验证：`test_view_contract` 4/4；view_selfcheck 73/73；vrt_report 5/5；
  bind_views 25 项；baseline 5/5；edge_diff 8/8；manifest 37/37；shot_base 25/25；
  precommit 通过；preflight 全绿。
- `shot_manifest.json`：`run.py shots` 作为总导演聚合 `views/pose/selfcheck/contact_sheet/color_report/vrt`，
  对外只给这一份；`pose_sidecar.json`、`selfcheck.json`、`manifest.json` 保留为内部兼容字段。
- 端到端：`contact_right` 512 与 1024 均输出 `front/left/right/back` 四单图 + 共用
  contact sheet；C3 由 na 激活为实际比较。
- 遗留（不调阈值掩盖）：`pose_std_base` 在 512/1024 下 C3 身体 IoU 0.881/0.891，
  低于 0.90；同源 `pose_std_left1024` 为 0.938。需先查是发丝/镜像相机还是资产真不对称，
  再决定是否给 C3 加“1px 膨胀容差”，不得直接降阈值。

### 13.27 迁移/回填脚本收口（2026-12-08）

- `migrate_shots_layout.py`：只收真实目录，已迁移的兼容软链不再计入候选；
  加 `--vrt`（顶层 `reports/vrt/<asset>` → `<asset>/vrt`）与 `--report` JSON 审计。
  实测二次 dry-run 候选为 0；`--vrt --apply` 收进 `contact_right`、`contact_test`、
  `shoulder45_broken2` 三个有对应资产的目录，旧路径留软链。
- 顶部 `reports/vrt` 剩余 14 个 `rowcheck* / sheetcheck* / c4check / run_*`：
  它们是测试 fixture，没有同名资产，不能硬塞进 `reports/shots`；保留为 fixture 根。
- `backfill_shot_manifest.py`：默认 dry-run；给历史 `reports/shots/<asset>/` 补
  `shot_manifest/v1`。有 selfcheck 且四视图→`verified`；缺视图→`partial`；
  无图→`empty` 跳过；不伪造 pass/fail，统一 `legacy=true`。实测写入 119、跳过已有 2、
  空目录 23。
- 新增 `shot/shot_manifest.py` 唯一构造器；`run.py shots` 与 backfill 共用同一 schema，
  避免再次出现“清单字段各写各的”。
- 回归：`test_shot_manifest` 2/2、`test_backfill_shot_manifest` 2/2、
  `test_migrate_shots_layout` 3/3；其余 9 项与 preflight 全绿。

### 13.28 布局体检与兼容软链清理前置闸（2026-12-08）

- `audit_shots_layout.py`：只读体检 `reports/shots`，输出目录数、manifest 状态、
  缺 manifest 列表、兼容软链数量与坏链、顶层 VRT fixture、基线旧路径与测试旧引用。
  实测 144 目录：`verified 6 / partial 114 / missing 24`；119 个 `visual_proof` 软链
  目标全部有效；顶层 VRT 14 个真实 fixture + 3 个迁移软链；错误 0。
- `infrastructure/ci/prune_compat_links.py`：默认 dry-run。只有目标存在且在 `reports/shots` 内、且
  基线 JSON/测试源码无旧路径引用时才删；实测 115 个可清、7 个仍被引用跳过。
- 这两步把“删软链”从手工操作变成可审计的前置闸：先体检，再 dry-run；有引用就不删。
- 归档：`<work>/layout_audit_2026-12-08.json`。

### 13.29 基线路径改写 + 安全软链清理落地（2026-12-08）

- `rewrite/rewrite_stored_paths.py`：只改 `baseline_edges.json` 的 `shots_dir`，目标必须存在；
  dry-run 18/18，apply 18 条，`visual_proof` → `reports/shots`。不改任何测量字段。
- `rewrite/rewrite_manifest_paths.py`：修 `shot_manifest` 内旧 `visual_proof` 路径；
  实测 8 份、0 missing，覆盖 `viewcompare_* / manifest_test`。
- `infrastructure/ci/prune_compat_links.py --apply`：在基线路径改写后执行，删除 120 个无引用兼容软链，
  保留 2 个（`pose_std_left1024`、`gray_制服`，测试仍引用）；顶层 VRT 迁移软链全删。
- 清理后 `audit_shots_layout.py`：144 目录、errors 0；顶层 VRT 14 个 fixture、
  2 个 `visual_proof` 软链、6 个测试源码旧引用（仅测试 fixture，非运行路径）。
- 回归：新增 `test_rewrite_stored_paths` 1/1、`test_rewrite_manifest_paths` 1/1、
  `test_layout_scripts` 2/2；全量 14 项 + preflight 全绿。基线仅路径变化，无边缘数据 diff。

### 13.30 测试路径收口与零兼容软链（2026-12-08）

- `tests/test_vrt_report.py`、`tests/test_baseline_store.py` 的实际素材路径从
  `reports/visual_proof/<asset>` 改为 `reports/shots/<asset>`；
  `pose_std_base` 标准目录重渲为 1024，避免 512 临时渲染污染 1024 基线口径。
- 清理最后 2 个兼容软链：`pose_std_left1024`（测试已改规范路径后无引用）、
  `gray_制服`（`test_pathwarn/test_viewer_thumb` 使用的是各自临时 `rep`，不依赖真实软链）。
- 结果：`reports/visual_proof` 软链 **0**；`reports/vrt` 迁移软链 **0**；
  `audit_shots_layout` errors 0；剩余 6 个顶层文件是历史分析产物，不是资产目录。
- 回归：17 项（含 `test_pathwarn 15/15`、`test_viewer_thumb 8/8`）+ preflight 全绿。

### 13.31 路径解析层前置（2026-12-08）

- 新增 `_rigcheck/paths.py`：`asset_root / fixture_root / analysis_root / legacy_root /
  vrt_fixture_root` 唯一解析；`compat_visual_proof_root / compat_vrt_root` 只给迁移/体检用。
- `audit_shots_layout / backfill / migrate / prune / rewrite_* / vrt_report / run.py` 与
  `test_vrt_report / test_baseline_store` 改用解析函数；测试不再直接拼资产根。
- `tools/gate/check_path_literals.py`：源码出现 `reports/shots`、`reports/visual_proof`、`reports/vrt`
  即告警（`paths.py` 为唯一白名单）；当前 39 处，主要是迁移脚本、历史 fixture 和文档字符串。
- `classify_shots.py` dry-run：144 目录 → `asset 8 / fixture 59 / analysis 16 / legacy 61`。
  这个结果说明 `asset` 仍混有 `contact_right / manifest_test` 等测试稿，必须先人工过边界，
  不能直接按前缀 mv；拆分尚未执行。
- 回归：paths 2/2、view_contract 4/4、view_selfcheck 73/73、vrt_report 5/5、
  baseline 5/5、edge_diff 8/8、manifest 37/37、shot_base 25/25、迁移/回填/清单/布局/
  路径改写全绿；preflight 全绿。

### 13.32 目录拆分前置边界表（2026-12-08）

- `classify_shots.py` 增加理由与 CSV 输出；边界规则：
  `viewcompare_/views_/overlay_` → analysis；`bound_/inject_/stress_/gap_/pose_std_/
  shoulder45_/healthy_/contact_/manifest_/...` → fixture；真实资产前缀但缺 `left` →
  `asset_pending_left`；无四视图 → legacy。
- 144 目录结果：`asset 0 / asset_pending_left 17 / fixture 89 / analysis 16 / legacy 22`。
  **没有真实四视图资产**：`pose_std_base`、`contact_right`、`manifest_test` 等均属测试稿；
  真实资产目前只有 front/right/back 三视图。
- 因此拆分前必须先决策 17 个真实资产：补渲 `left` 升级为四视图，还是先作为
  `asset_pending_left` 留在资产根；不能直接按前缀移动。
- `test_classify_shots` 1/1 通过；`test_paths` 2/2。

### 13.33 reports/shots 拆分执行（2026-12-08）

- `split/split_shots_tree.py`：按边界 dry-run → 硬链接复制 → `_count`/`samefile` 校验 → `--delete` 删旧；
  不移动、不复制 `asset_pending_left`。
- 本次复制 **127 个**目录：`fixtures/shots 89`、`analysis 16`、`legacy 22`；
  `--verify` 文件数与硬链接校验 **0 mismatch**，再删旧 127。
- `reports/shots` 从 144 → **17 个真实三视图资产**（`asset_pending_left`）；真实资产没有四视图，
  不伪装成 `asset`。`legacy` 目标已有文件，新增 22 个目录。
- `test_vrt_report / test_baseline_store / vrt_report.selfcheck / edge_diff` 的测试素材
  已从原 `reports/shots` 改读 `reports/fixtures/shots`，验证新树可独立支撑测试。
- `audit_shots_layout` 新口径：17 目录、errors 0、3 个缺 manifest；不再拿 144 的旧数做趋势。
- 回归 19 项 + preflight 全绿；`test_split_shots_tree` 1/1、`test_classify_shots` 1/1。

### 13.34 view_contract 内部去 side / left 试渲（2026-12-08）

- `view_contract` 增加 `DEFAULT_VIEWS=(front,back,right)`；`side` 只保留为外部输入别名。
- `shotlib._VIEW` 删除 `side/side_left`；`view_selfcheck._ORTHO` 去 `side`；
  `view_compare` 默认改 `front,back,right`，视图表改 `left/right`；
  `run.py viewcompare` 默认同步，`_cel_artifacts` 从查 `side` 改查 `right`；
  `bind_views` 的 `VIEW_ANGLES` 去 `side`，输入边界经 `normalize_view()` 归一；
  `contact_sheet` 示例改 `right`；`shot_turnaround` 文档改四视图。
- `test_view_contract` 加硬断言：内部公开默认集合不得含 `side`，5/5。
- 试渲 `congyu_jindoufu_v4`（`--fast 1024`）到临时目录：生成 `left`，
  旧 `front/right/back` 与新图 MAE 0.001–0.002，说明同一口径；
  但 C3 `left/right` 身体镜像 IoU **0.854 fail**。
- 结论：批量补 `left` 前先解决 C3；当前 17 个 `asset_pending_left` 不直接覆盖成 C3 fail。
- 相关回归：`test_view_selfcheck 73/73`、`test_shot_base 25/25`、`test_shot_audit 8/8`、
  `test_vrt_report 5/5`、`test_baseline_store 5/5`、`test_edge_diff 8/8`、`pathwarn 15/15`；
  `test_regression` 4 个失败均为既有无关项（baseline_store 写盘、shell_bbox 并查集、docs 索引）。

### 13.35 C3 隔离实验：0.854 是掩膜口径，不是相机/发丝（2026-12-08）

- 透明 alpha 对照：`congyu_jindoufu_v4` 的 `left` vs `flip(right)` 身体 IoU **0.998**；
  自建的完全对称测试件 **0.999**。相机镜像矩阵没有系统性错误。
- 同一图走工作台不透明底：默认 `bg_tol=12` 时，`congyu 0.854`、对称测试件 **0.859**；
  对称件也低于 0.90，说明阈值不是资产问题，是背景边缘被吃掉一圈。
- 同一对图单独调 C3 容差：`bg_tol=2` → `congyu 0.986`、`pose_std_base 0.988`、
  对称测试件 0.990；`bg_tol=6` 已回落到 0.93 左右。
- 修复：`C3_BG_TOL=2`；`judge()` 只给 C3 重载 left/right 掩膜，C2/C4/C6 仍用 `--bg-tol`；
  CLI 增加 `--c3-bg-tol`（默认 2）。**不改 `MIRROR_IOU_MIN=0.90`**，不引入 0.82 三档。
- 回归：`test_view_selfcheck 75/75`，新增“同一对称件 c3_bg_tol=2 pass / 12 fail”钉住旧口径；
  其余 focused 套件全绿。
- 结论：17 个真实资产批量补 `left` 的 C3 阻塞已解除；但补图仍是独立动作，先不混进本次 C3 修复。

### 13.36 单资产落盘验证：朝武芳乃-私服-v4-4k_rigged（2026-12-08）

- 源 GLB：`rigcheck-dist/千恋万花-朝武芳乃/私服/绑定工作区（tripo-p2.0）/朝武芳乃-私服-v4-4k_rigged.glb`；
  `--fast 1024` 重渲，旧 front/right/back 与新图 MAE 均 **0.002**，同帧。
- 正式落 `reports/shots/朝武芳乃-私服-v4-4k_rigged`：
  `shot_manifest status=verified`、`view_order=front,left,right,back`；
  `selfcheck PASS`，C3 **0.988**；C4/C6 pass。
- 删除旧 `_side.png` 重复图后重跑 `view_selfcheck`，仍 PASS，不再出现 side 歧义。
- `audit_shots_layout errors 0`；`classify_shots` 变为 `asset 1 / asset_pending_left 16`。
- `contact_sheet.png`（1076×1230）四格齐全，`contact_index.json` 路径全部指向 canonical 目录；
  `vrt_report --view left` 读新路径，`max_edge_dev_px=0 / PASS`。
- 发现两个坏目录：`朝武芳乃-私服-v4-2k`、`朝武芳乃-私服-v4-2k_r2` 的目录名/manifest 是 2k，
  但三张图和 views 全部是 `朝武芳乃-私服-v4-4k_rigged_*`；批量补 left 前必须先归到 legacy 或重渲。

### 13.37 C3 容差全量统计（2026-12-08）

- 范围：`reports/shots`、`reports/fixtures/shots`、`reports/analysis`、`reports/legacy` 中所有
  同时有 `left/right` 的四视图目录，共 **16 组**；其中 8 组干净对照、8 组包含已知左右偏移/注入缺陷。
  17 个真实资产目前只有 1 个四视图，因此不是 17 资产的 C3 统计，不能拿这 16 组冒充全资产分布。
- 干净对照：`bg_tol=12` 有 **5/8 fail**，`bg_tol=2` 为 **0/8 fail**；
  中位数 **0.8914 → 0.9863**，最小值 **0.8807 → 0.9831**。
- 缺陷对照：`bg_tol=12` 与 `bg_tol=2` 都 **5/8 fail**；中位数 0.8758 → 0.8772；
  4/5/10/20px 偏移与 `inject_c3` 在 2 下仍 fail，说明修掩膜没有吞掉真缺陷。
- 透明 alpha 对照：`congyu` 0.9985、完全对称测试件 0.9995；与工作台 `bg_tol=2` 同向。
- 结论：C3 的假 fail 集中在干净对照，`bg_tol=2` 修复 5 个；缺陷侧 fail 数不变。阈值 0.90 不动。

### 13.38 批量落盘 11 个 pending：C1 同源掩膜修复 + 四视图清账（2026-12-08）

- 批量前置：从各资产旧 `manifest.json` 提取真实源 `.blend`，11 个 pending 全部可解析；
  先移到 `reports/legacy/quarantine_2026-08` 的 5 个坏/空目录不参与批量。
- 探针 `congyu_sym_animated` 暴露 C1 顶差 3px（tol=2）fail，front/right/back 与旧图 MAE 全 **0**。
  逐容差取 bbox：`bg_tol=12` tops=67/70/69/67（dtop=3）；`bg_tol=2` tops=66/68/68/66（dtop=2）。
  与 C3 同源：工作台明暗边缘被默认 12 吃掉，不是正交高度真的漂移。
- 修复：新增 `C1_BG_TOL=2`；`judge()` 给 C1 单独重载全部视图掩膜，C2/C4/C6 仍用 `--bg-tol=12`；
  CLI 增加 `--c1-bg-tol`（默认 2）。**C1 tol 仍 2px，不改阈值**。
  回归新增“默认 mask 顶差 3px fail / 专用 mask 顶差 2px pass”，`test_view_selfcheck 77/77`。
- 正式批量：11 个资产用真实源 `.blend` 重渲到 `reports/shots/<asset>/`，逐目录先备份到
  `/tmp/batch_actual_backup/`；删除旧 `_side.png` 后重跑 selfcheck。11/11 `verified`、`PASS`：
  C1 顶差 0–2px；C3 **0.9861–0.9948**；旧 front/right/back MAE 全 **0**（同帧）。
- 总账：`classify_shots` 变为 **asset 12 / asset_pending_left 0**；`audit_shots_layout errors 0`；
  `reports/shots` 无 `_side` 重复图；12 个 `contact_sheet.png` 均 1076×1230、2×2 四格齐全；
  `vrt_report --view left` 读新路径，`max_edge_dev_px=0 / PASS`。
- 边界：本次 C1 修复只有 `congyu_sym_animated` 一例真实反例 + 合成回归，不据此放宽 C1 tol；
  若后续出现真正顶差 ≥3px 的资产，仍应 fail。
- 收尾：12 份 `shot_manifest` 的嵌套 `selfcheck` 用最终 `selfcheck.json` 重写，清掉旧 `_side` 提示；
  `contact_sheet` / `selfcheck_path` 统一为绝对路径，避免清单里残留相对路径。

### 13.39 contact sheet 诊断网格：left/right 同排（2026-12-08）

- 问题：2×2 按 canonical 顺序切两行，`front/left` 在上、`right/back` 在下，
  `left/right` 落到对角。作为 C3 证据表，镜像对没法一眼对照，比 1×4 还差。
- 修复：`vrt_report._contact_order()` 对四视图固定排成
  **上排 left/right、下排 front/back**；非四视图仍按 `view_contract.order()` 切块。
  不改 2×2 尺寸（仍 1076×1230），只改格子里放谁。
- 12 个 `contact_sheet.png` 全部重排；`test_vrt_report` 增加 `_contact_order` 断言，6/6。
- 边界：这是证据表排版，不是视图契约；`view_contract` 的 canonical 顺序不变，
  渲染、manifest、VRT 的视图路径都不受影响。

### 13.40 诊断网格推广：12 个资产正式 + 15 个 fixture 灰度（2026-12-08）

- 正式面：12 个 `reports/shots` 资产的 `contact_index.json` 第一行全部是 `left/right`，
  0 个反例；2×2 尺寸仍 1076×1230。
- 灰度面：`reports/fixtures/shots` 里 15 个同时有 `front/left/right/back` 的目录，
  全部用 `_contact_order` 生成新表到 `/tmp/contact_pair_promo`，**不覆盖测试资产**；
  15/15 生成成功。
- 缺陷件验证：`bound_c3_10px` 顶排 `left` / `right` 两格直接并排，标题分别带
  `C3 fail mirror_asym`，判词 `FAIL`；`inject_c3` 同理。干净件顶排两格都是 `pass`。
- C3 fail 分布：`1/2/3px` pass（0.971/0.943/0.916），`4/5/10/20px` fail
  （0.890/0.865/0.758/0.583）；与 0.90 阈值一致，新排版没有改变判据。
- 边界：`bind_views` 的 state×view 矩阵不走这个 4 视图配对逻辑；本规则只在
  「单状态四视图证据表」生效。

### 13.41 继续推广并收口复用：15 个 fixture 正式写回（2026-12-08）

- 复用收口：`diagnostic_order()` 移入 `contact_sheet.py`，`vrt_report.make_contact_sheet()`
  直接 `CS.diagnostic_order(VC.order(paths))`，不再在 `vrt_report` 保留私有排序副本。
  单测改从 `contact_sheet` 导入，`test_vrt_report 6/6`。
- 正式写回：15 个 `reports/fixtures/shots` 四视图目录，全部复用
  `view_selfcheck.judge()` 生成 `selfcheck.json`、复用 `vrt_report.make_contact_sheet()`
  生成 `contact_sheet.png` 与 `contact_index.json`；不再另写渲染/拼图路径。
  写前备份 `reports/fixtures/shots` 到 `/tmp/fixture_contact_promo_backup.tar.gz`。
- 结果：15/15 生成；`bound_c3_10px` / `inject_c3` / `4/5/10/20px` 共 **5 个 C3 fail**，
  `1/2/3px` 与 10 个干净件 pass；顶排 `left/right` 同排，fail 标题直接落在两格上。
- 总覆盖：`reports/shots` 12 个资产 + `reports/fixtures/shots` 15 个 fixture = **27 个四视图
  证据表**全部使用诊断对排；`reports/analysis` / `reports/legacy` / `reports/vrt` 无四视图目录。
- 验证：`test_view_selfcheck 77/77`、`test_vrt_report 6/6`、focused 套件全绿，
  `audit_shots_layout errors 0`。
- 边界：`bind_views` 的 state×view 矩阵不套用四视图配对；fixture 的 `selfcheck.json`
  是派生检查记录，旧内容已被新读数覆盖，回滚可用上述备份。

### 13.42 2×2 + 右栏信息卡：把视图信息拉满（2026-12-08）

- 版式：左 2×2 四视图（顺序仍是 left/right、front/back），右栏 `--info-w 430`
  信息卡；成图 **1518×1230**，2×2 尺寸不变。`contact_sheet.py` 里新增
  `draw_info()` / `draw_guides()`，右栏由 `contact_sheet` 统一画，不在 `vrt_report` 另起画布。
- 信息卡内容：
  - `VIEW GEOMETRY`：每视图 bbox、fg%、连通块数；
  - `Y-PROFILE / 纵坐标分布`：四条曲线，x=该行前景宽度、y=图像纵坐标；
  - `CHECK DIGEST`：C0–C6 逐条判级与摘要；
  - `ANCHOR / 等比`：top/bottom/height、canvas、C1 tol/dtop/dbot、C3 body/full/head-crop、
    C4 各视图块数、C6 ΔE；
  - 四格叠加等比线：所有视图共用 median top/bottom 两条虚线、体高 25/50/75% 三条虚线 + 中轴虚线。
- 数据复用：`vrt_report.make_contact_sheet()` 复用 `view_selfcheck.load_mask()` /
  `view_stats()` 取几何，复用 `contact_sheet.diagnostic_order()` 排格；只组装 index，
  不复制渲染或拼图逻辑。`make_contact_sheet` 的单测新增 `info.profiles` 断言。
- 推广范围：`reports/shots` 12 + `reports/fixtures/shots` 15 = **27 个四视图证据表**
  全部生成信息卡，全部 1518×1230；`test_view_selfcheck 77/77`、`test_vrt_report 6/6`、
  focused 套件全绿、`audit errors 0`。
- 边界：2×2 + 信息卡只对四视图成立。试推时曾把 3 视图目录也套进 2×2，产生“缺 1 格”；
  已从 `/tmp/sheets_info_backup.tar.gz` 恢复 fixtures，只保留 15 个四视图，3 视图不生成。

### 13.43 继续推广：3 视图走 3×1 + 紧凑信息卡（2026-12-08）

- 版式自适应：4 视图仍 **2×2（1518×1230）**；3 视图改 **3×1（2170×698）**，
  右栏信息卡压缩（chart 120px、几何单行、C3 无 left/right 时明确 `n/a`），
  仍复用 `contact_sheet.draw_info()` / `draw_guides()`，不另起渲染器。
- 顺序收口：`info["view_order"]` 由 `make_contact_sheet` 写入；三视图几何表按
  `front / right / back` 展示，不再被四视图的 `left/right/front/back` 硬排序带偏。
- 推广范围：27 个四视图 + **82 个三视图** = **109 张新证据表**：
  `fixtures/shots` 73、`analysis` 2、`legacy` 7；另有 1 张历史 `contact_right/vrt`
  仍是旧 2×2 无信息卡，未纳入。
- 2 视图不推广：两件 `analysis/viewcompare_*` 只有 front/right，`rep.verdict=UNTESTED`，
  套 2×1 会出现 “PASS 判词 + untested 检查”的假绿，已删除生成物，不写入。
- 验证：`test_vrt_report 7/7`（新增 3×1 尺寸钉住）、`test_view_selfcheck 77/77`、
  focused 套件全绿、`audit errors 0`；回滚备份 `/tmp/non4_view_promo_backup.tar.gz`。

### 13.44 3 视图重复审计：先兼收并蓄，不按目录铺（2026-12-08）

- 对 73 个 3 视图 fixture 做图像重复审计：按文件名可归为 **15 个测试家族**
  （`bound_c1` 3、`bound_c2` 5、`bound_c4` 11、`bound_c5` 9、`bound_c6` 6、`gap_c2` 5、
  `gap_de` 4、`healthy` 6、`inject` 5、`pose_std` 4、`pose_w` 3、`shoulder45` 7、
  `stress_elbow90` 3、`test_arm10_fk` 1、`trial_elbow` 1）。
- 按 front 16×16 aHash 距离 ≤6 聚合，73 张只有 **5 个视觉族**：48 / 19 / 4 / 1 / 1；
  也就是说大多数 3×1 图只是同源模型的读数变体，单独铺 73 张必然“示意图重合”。
- 精确重复：`bound_c6_de60` 与 `bound_c6_de80` 的 front/right/back 三张图逐字节相同，
  只有 C6 ΔE 读数不同。
- 推广策略调整：**不删变体**；下一版按 15 个测试家族生成族表（一行一个变体，右栏信息卡列
  全量成员与 verdict），个体 `selfcheck.json` 保留。当前不继续按目录追加 3×1 图，避免重复。
- 审计产物：`variant_audit_2026-08.json` / `.csv`，列出每个目录的 family、visual group、
  exact-duplicate 标记和 verdict。

### 13.45 三视图族表：15 家族一行一变体（2026-08）

- 模块合并：原 `contact_sheet.py` 已并入 `tools/viewer/sheet.py --mode index`；族表复用同一个
  `draw_info()` / `draw_guides()` 与 `diagnostic_order()`，不再新起渲染器。
- 新增 `vrt_report.make_family_sheet()`：按 15 个测试家族归组，**一行一个变体、三列
  front/right/back**；右栏信息卡在原有 VIEW GEOMETRY / Y-PROFILE / CHECK DIGEST /
  ANCHOR 之后新增 `VARIANTS (n)`，列出全量成员与 verdict。
- 输出：`reports/fixtures/families/<family>/contact_sheet.png`，共 **15 张族表**；
  宽度统一 1570，高度按成员数 498–4618。`families_index.json` 记录 family → members、
  每张尺寸和路径；`family.json` 留族内成员清单。个体 `selfcheck.json` 与单目录
  `contact_sheet.png` 全部保留，作为变体原始证据，不删除、不覆盖。
- 覆盖校验：15 张族表共 73 行，73 个成员各出现一次；`bound_c6_de60` 与 `bound_c6_de80`
  仍作为两行并列，视觉重复但读数不同，不被去重掉。
- 验证：`test_vrt_report 8/8`（新增族表 3×1 尺寸与 variants 断言）、`test_sheet 1/1`、
  `test_view_selfcheck 77/77`。
- 边界：族表以“文件名测试家族”为准，不按 5 个视觉族强行合并；单成员家族
  （`test_arm10_fk`、`trial_elbow`）仍生成 1 行族表，保持 15 个族名齐全。

### 13.46 族表分页 + 独立族索引页：长族不靠一张巨图（2026-08）

- 分页：族表每页最多 **6 行**，超过则写 `contact_sheet_p1.png` / `_p2.png`；
  `bound_c4`（11）2 页、`bound_c5`（9）2 页、`shoulder45`（7）2 页，其余 1 页。
  单页尺寸上限回到 **1570×2558**，不再出现 4618px 的巨图。
- 信息卡解耦：族表右栏只保留 VIEW GEOMETRY / Y-PROFILE / CHECK DIGEST / ANCHOR 和
  每格 `variant · view｜verdict`；不再把全量成员表塞进每页信息卡。
- 独立族索引页：`reports/fixtures/families/family_index.png`，用 `tools/viewer/sheet.py --mode panels`
  的 text card 生成 15 张家族卡，列全量成员与 verdict；新增 `card_w` / `card_h`
  spec 字段，索引页 2810×2030，4 列×4 行卡片（card_h 420）。
- 覆盖：15 家族、73 变体、18 页族表；`family.json` 记录每族成员与 pages，
  `families_index.json` 记录 page_count / pages / page_size；
  单目录旧 `contact_sheet.png` 与 `selfcheck.json` 仍保留，不删。
- 验证：`test_vrt_report 9/9`（新增长族 2 页尺寸与“info 不带 variants”断言）、
  `test_sheet 1/1`、`test_view_selfcheck 77/77`。


### 13.47 页内信息卡补页码与页成员（2026-08）

- 分页族表不再复用一张全局 info：`make_family_sheet()` 逐页写 `contact_index_pN.json`，
  每页 info 增加 `page` 块；`draw_info()` 顶部显示 `PAGE x/y · n/total variants`，
  底部显示 `THIS PAGE` 成员/verdict 和 `NEXT PAGE → contact_sheet_pN.png`。
- 信息卡不再列全量成员（全量仍在 `family_index.png`）；页内只负责导航和本页证据。
- 索引页同步压缩：`card_h` 420，`family_index.png` 从 2810×2430 降到 2810×2030。
- 验证：`test_vrt_report 9/9`、`test_sheet 1/1`、`test_view_selfcheck 77/77`。

### 13.48 族表布局与留白分析：6 行/页是紧凑性最优，不是留白最优（2026-08）

- 量化口径：对 18 张族表页右栏 430px 信息卡扫描非背景像素，得内容底边；
  留白率 =（卡底−内容底）/卡高。逐页数据见
  `family_page_layout_audit_2026-08.csv`，逐族汇总见 `family_evidence_audit_2026-08.csv`。
- 结果：**9/18 页留白 >50%**；6 行页 57–64%，5 行页 50–57%，4 行页 46%，
  3 行页 29%，1 行页约 0%。留白随行数近似线性增长，不是数据缺失，而是卡内容高度固定。
- 代价对照：改 4 行/页会把 18 页增到 **25 页**（+39%），5 行/页增到 21 页（+17%）；
  6 行/页仍是紧凑性最优。当前不为了填白把页数抬上去。
- 归组语义：14/15 家族只落 1 个视觉族；唯一跨族的是 `pose_std`（vis49/68/69）。
  8 个家族共用 vis1（48 个变体），5 个家族共用 vis49（19 个），说明“测试家族”比
  “5 个视觉族”更细；按视觉族硬并会丢掉参数/判据语义，维持 15 家族。
- 判据分布：`bound_c5` 8/9 fail、`inject` 4/5、`bound_c6` 4/6、`bound_c4` 2/11、
  `bound_c2` 2/5、`bound_c1` 1/3；其余 9 族全 pass。失败集中在少数压力族，不是全库红。
- 结论与局限：留白是版式问题，不是证据缺失；下一步应把空白区用于页级 C0–C6
  失败矩阵/页导航，或让信息卡按内容高度收缩，而不是减少每页行数。留白统计基于
  像素扫描，抗锯齿文字可能低估 1–2%；样本仅 18 页族表，不外推到四视图资产页。

### 13.49 页级 C0–C6 失败矩阵：把右栏留白换成判据（2026-08）

- `make_family_sheet()` 的每页 `page.members` 增加 `checks`（C0–C6 的 level）；
  `draw_info()` 在 `THIS PAGE` 后画 `C0–C6 MATRIX`：`P` pass、`W` warn、`F` fail、
  `-` 缺测（三视图 C3 自然为 `-`）；矩阵行名去掉 family 前缀，只留变体后缀。
- 覆盖所有页：单页家族也写 `page` 块；1 行页高度 498，`show_page=false` 跳过，
  避免矩阵把 compact 卡挤爆。
- 留白复测：**>50% 的页从 9/18 降到 2/18**；平均留白 **29.2%**（原 45.9%），
  最大 50.6%；6 行页内容底 1263–1289px，3 行页 1164px，1 行页 479px。
- 这一版不减少每页行数，页数仍 18；矩阵补的是判据密度，不是把图缩小。
- 验证：`test_vrt_report 9/9`（新增 page1 matrix checks 断言）、`test_sheet 1/1`、
  `test_view_selfcheck 77/77`。
- 边界：矩阵只汇总已有 `selfcheck`，不重算判据；缺 C 项显示 `-`，不能当 pass 读。

### 13.50 其余 shot/evidence 工具的信息流审查（2026-08）

- 实锤 bug：`vrt_report.make_panel()` 四个视图依次调用时都写同一个 `metrics.json`，
  最后一个视图覆盖前面三个；`reports/fixtures/shots/shoulder45_broken2/vrt/<env>/`
  有 3 张 `*_panel.png` 却只有 1 份 `metrics.json`，就是该链路的现场。
  修复为每视图 `metrics_<view>.json`，并生成 `vrt_index.json`（views / entries / evidence）；
  旧 `metrics.json` 只在不存在时写一次，保留兼容，不再承担“当前视图”语义。
- `archive/dead_tools/2026-12-08/asset_facing_sheets.py` 过去只出 20 张裸 PNG（4 视角 × 4 资产 + 4 拼图），没有
  `manifest.json`；现给单图与拼图都补 `shotlib.stamp`，拼图带 `derived_from`，
  这样 `shot_audit` 不会再把这些图判成“来历不明”。未实跑 Blender，仅做语法检查。
- `shot_turnaround` 的 `_grid.png` 原来没有 `derived_from`，`shot_audit` 会对拼图
  报“缺机位”；现补派生来源，并让 `shot_audit` 对带 `derived_from` 的派生图跳过
  机位告警（单图仍要求 ortho_scale/loc/rot）。
- 不需要改：`view_compare`（单图 + grid 都 stamp，grid 带 derived_from）、
  `shot_track` / `shot_diff`（都有可选 `--json`，且只报不判）、`classify_shots`
  （有 `--json`）。`shot_audit` 仍只有文本输出，作为 advisory 由 `postbind_suite`
  消费，暂不强行加 JSON。
- 验证：`test_vrt_report 10/10`（新增每视图 metrics + index 断言）、
  `test_shot_audit 9/9`（新增派生图不报缺机位）、`test_shot_manifest 2/2`。

### 13.51 相对归一：`shot_manifest` 增 `view_evidence`，辅助表补身份头（2026-08）

- 审计 470 份产物后发现，信息能力相近但容器不统一：`views` 有 geometry_map /
  path_map / info.geometry_map 三种形状；`checks` 有完整 list、摘要 list、
  id→level map 三种载体；状态词混了 `PASS/FAIL`、`pass/fail`、
  `verified/partial`、`complete` 四条轴。
- 不重命名旧字段，先做 additive 归一：`shot_manifest` 新增
  `evidence_schema="view_evidence/v1"` 与 `view_evidence`，以 view 为键携带
  `path / size / bbox / fg_px / fg_frac / ncomp / checks / vrt`；同时暴露
  `check_verdict`、`qa_verdict`、`vrt_index`。旧 `views` 路径映射保持不动。
- `selfcheck` 增 `asset / view_order / generated`；`shot_manifest` 嵌的
  `selfcheck` 也补齐这三个身份字段，旧 `selfcheck.json` 不批量重写。
- `contact_index` 增 `schema="contact_index/v1" / asset / generated`（普通页、
  族表页、分页同构）；`family.json` 增 `schema="family/v1" / view_order`；
  `vrt_index` 增 `asset / view_order`，与 `views` 同序。
- 这批是“相对归一”，不是把所有旧产物重写：新产出自带 canonical
  `view_evidence`；旧 470 份仍按旧结构可读。`view_evidence.checks` 只放
  id→level，完整 `values/evidence` 仍在 `selfcheck.checks`，不重复搬运大字段。
- 验证：`test_shot_manifest 3/3`（新增 view_evidence/checks/vrt 断言）、
  `test_vrt_report 10/10`（contact/family/vrt index 头断言）、
  `test_view_selfcheck 77/77`、`test_shot_audit 9/9`、`test_sheet OK`。

### 13.52 Schema Registry、双写验证与消费者切换清单（2026-08）

- 版本常量集中到 `_rigcheck/tools/viewer/schema_constants.py`，各序列化对象独立演进：
  `view_evidence/v1`、`shot_manifest/v1`、`contact_index/v1`、`family/v1`、
  `selfcheck=1`、`vrt_index=1`、`render_manifest schema_rev=1`。加法字段不升版；
  只有语义破坏才升，不能因为改版式误 bump 证据信封版本。
- `shot_manifest` 进入双写：旧 `views` 路径映射保留，新 `view_evidence` 以 view
  为键同时写 `path/size/bbox/fg_px/fg_frac/ncomp/checks/check_meta/vrt`。
  `check_meta` 额外保留 `cause`、`edge_verdict`、`edge_reason`，避免 C2 的
  `level=warn` 掩盖 `edge_verdict=FAIL` 这一层粒度。
- 兼容读取：`shot_manifest.evidence_views(doc)` 优先读 `view_evidence`；
  旧 manifest 自动回退到 `views + selfcheck.checks + selfcheck.views`，
  新消费者不必自己写两套解析。
- 双写并行验证脚本 `_rigcheck/tools/gate/dual_evidence_audit.py`：对 3 个活跃 fixture
  （`pose_std_base` / `bound_c4_1024px` / `bound_c5_p1`）同时跑旧读法和新读法，
  比较 view 集合、路径、checks、verdict、view_order、edge_verdict。当前
  `PASS/PASS`、`PASS/PASS`、`FAIL/FAIL`，计数与判词完全一致。
- 新增 schema 头的下游宽容性：已核 `contact_index` / `family.json` /
  `vrt_index` 的现有消费者（`tools/viewer/sheet.py`、`tools/viewer/vrt_report.py`、`audit_shots_layout.py`、
  `rewrite/rewrite_manifest_paths.py`）均按具体键读取或 `.get()`，没有严格键集合校验；
  新增头不会触发硬失败。
- 消费者切换清单（收割期按此放行）：
  - `shot_manifest.build`：已双写；唯一写入器，无需切换。
  - `run.py`：只写不读；继续调用 `shot_manifest.build`。
  - `backfill_shot_manifest.py`：已通过同一 builder 获得 `view_evidence`。
  - `audit_shots_layout.py`：当前读 `views/status`；目标读 `evidence_views`，
    切换条件为 3 资产双写验证 + 报告路径检查仍全绿。
  - `tools/asset/manifest.py`：当前读 `selfcheck`；目标读 `evidence_views` + `check_meta`。
  - `infrastructure/registry/status_scan.py`：当前读 `shot_manifest.status/generated`；保持旧读，待
    `view_evidence` 稳定后再切。
  - `tools/gate/dual_evidence_audit.py`：已按新读法；作为 contract 放行依据。
- 纪律：旧 470 份不批量重写；`views` 在 contract 前仍是双写字段。只有所有活跃
  消费者确认迁移、双写验证连续全绿后，才允许把 `view_evidence` 设为唯一入口。

### 13.53 单资产升级：先补证据信封，再谈批量 left（2026-08）

- 现状对账：当前工作树 `reports/shots` 是 **12 个真实资产、12/12 四视图、
  `asset_pending_left=0`**；17 个 pending 不在当前根上，批量脚本按同一入口可复用，
  但不拿旧快照硬跑。
- 单资产 `congyu_jindoufu_v4`：四视图已在盘，`selfcheck` PASS；C3 身体镜像
  IoU 0.986。先建 `reports/baseline_edges.json`（env `291c5b7c689a66e7`，
  pose `1d092fa8e52d4444`，`approved_by=cli`，四视图全录），再跑带
  `--baseline-store` 的 `run.py shots`；C2 从 record-only 变为 **PASS**
  （四视图 `edge_max_px=0`），VRT 生成 4 张 panel + 4 张 zoom + `vrt_index.json`。
  `enrich_shot_manifest.py --apply` 给旧 manifest 加法补了 `view_evidence`（4/4）、
  `check_meta`、`check_verdict`，原 `status/source/views` 保留。
- 双读回归：`tools/gate/dual_evidence_audit.py congyu_jindoufu_v4 --root reports/shots` 旧/新
  两侧均 PASS；再把 12 个真实资产全量跑一遍，12/12 PASS，说明旧读法在四视图上
  不会因多出 left 错位。
- 真实缺口已缩小到基线覆盖：当时 congyu 已有四视图基线，其余 11 个资产尚未建
  `baseline_edges.json`；`vrt_index` 的 `views/view_order` 已修成
  `front,left,right,back` 与 `shot_manifest` 同序。13.55 已把当前 12 个资产全部补齐。


### 13.54 Contact Sheet: front-first 排版与信息密度（2026-12-08）

**问题**：四视图 2×2 之前按诊断顺序排成 `left/right` 上排、`front/back` 下排，
第一眼看到的是侧脸，`front` 被推到左下；右栏 Y-PROFILE 四条线同宽、颜色饱和，
和 `VIEW GEOMETRY / ANCHOR` 的数字叠在一起，视觉上“零散、没有整体感”。

**落点**：
- `tools/viewer/sheet.py` 新增 `VISUAL_ORDER=("front","left","back","right")`；
  `diagnostic_order()` 对四视图返回该顺序，2×2 行优先即
  `front / left` 上排、`back / right` 下排（方案 A，Z 字阅读）。
- 证据索引不跟视觉顺序绑定：`vrt_index` 与 `shot_manifest` 仍是 canonical
  `front,left,right,back`；只有 `contact_index.info.view_order` 和拼图格位使用
  `front,left,back,right`。
- 单资产 contact sheet 启用 `top_labels`：每格图上方 28px 深色条，18px 粗体
  `FRONT / LEFT / BACK / RIGHT`，右侧同字号 `PASS`（按 fail/warn/pass 上色）；
  去掉原来图片下方的重复小字。family sheet 不启用，保留行末 `variant · view｜verdict`。
- Y-PROFILE 改为 1px 细线并混白 45%，只作为四视图外轮廓参考；`CHECK DIGEST`
  下新增一行 `MAX EDGE <px> · run <n> · flagged <views>`，从 C2 `values` 直接取。
- 四视图 contact sheet 尺寸从 1518×1230 收到 1518×1178；三视图 3×1 从 2170×698
  收到 2170×686（top label 增加 28px、底部重复标签减少 40px）。

**复核**：12 个真实资产 contact sheet 全部按新顺序重生成；`test_vrt_report` 10/10；
三视图/族表尺寸测试同步更新；`test_sheet` OK。

**基线进度**：当前 12 个真实资产已全部建四视图 baseline 并跑带
`--baseline-store` 的 `run.py shots`；C2 均为 `edge_max_px=0`、`PASS`，
VRT 各有 4 panel + 4 zoom + `vrt_index`（详见 13.55）。


### 13.55 12 资产四视图基线闭环与 C2 语义修复（2026-12-08）

**结果**：当前工作树 12 个真实资产全部完成 `infrastructure/reports/baseline_store.py record` 四视图登记，
并用 `run.py shots --baseline-store` 重跑；12/12 `selfcheck=PASS`、
`shot_manifest.status=verified`、`C2 edge_views=4`、`edge_max_px=0`、
`edge_verdict=PASS`。VRT 12 个资产各 4 panel + 4 zoom + 4 `metrics_<view>.json`
+ `vrt_index.json`；contact sheet 12 个全部按 front-first 重生成（1518×1178）。

**C2 语义 bug**：`view/view_selfcheck.py` 原先在 `add("C2", ...)` 里写死
`edge_record_only=True`，即使 `baseline_edges` 已命中，JSON 仍显示 record-only。
修复为 `edge_record_only=not bool(edge_detail)`，并且只在 `worst is None` 时把
`（record-only）` 拼进消息。重跑 12 个后 `edge_record_only` 全为 false，C2 才真正
从“记录”进入“同帧边缘比对”；12/12 自比 `edge_max_px=0` 可作为基线稳定性的直接证据。

**源格式**：`朝武芳乃-私服-v4-4k_rigged` 的源是 `.glb`，`run.py shots` 必须走
`--glb`；走 `--blend` 会报 `File format is not supported`。批量脚本需按源后缀路由，
不能把 blend/glb 都塞给 `--blend`。

**测试**：`test_view_selfcheck 77/77`、`test_manifest_selfcheck 37/37`、
`test_vrt_report 10/10`、`test_baseline_store 5/5`、`test_shot_manifest 5/5`、
`test_sheet OK`、`dual_evidence_audit 12/12 PASS`。审计表在
`<work>/four_view_baseline_audit_2026-12.{csv,json,md}`。


### 13.56 Pose mode: as-saved / rest（2026-12-08）

**问题**：`shot_turnaround` 之前固定渲染源文件 `as-saved` 的当前动作帧；
`koharu_tripo_refit_final_anim` 的 `walk_cycle` 在 `frame=1` 是走路中间态，
四视图看起来“姿势奇怪”，C5（最像一对）只有 `0.4423`。C2 并不无视动作：
它用 `pose_hash` 把当前姿势钉住，换动作/换帧会变成 `BASELINE_MISS`；但
资产形状验收不应拿动作中间态当基准。

**落点**：
- `run.py shots --pose-mode {as-saved,rest}`，默认 `as-saved`，不改变现有 12 个基线。
- `shot/shot_turnaround.py` 在 `rest` 模式下只在本渲染进程内：
  清 armature 的 action，并设 `armature.data.pose_position="REST"`；
  不 `save_mainfile`，源件零改动。
- `pose_sidecar.json` 新增 `pose_mode`；`shotlib.stamp` 的 `pose` 字段写
  `a.pose_mode`，不再写死 `as-saved`。
- `--pose-mode rest` 暂只支持 legacy `shot_turnaround`；若资产有 spec 路由，
  `run.py` 显式拒绝，不静默忽略。
- rest 会改变 `pose_hash` → `env_hash`；旧基线不可复用，必须重新
  `infrastructure/reports/baseline_store.py record` 并重跑。

**koharu 探针**：
`walk_cycle@frame1`：`pose_hash=dce6464916a9bf21`，C3 `0.9948`、C5 `0.4423`
（front/right）。`--pose-mode rest`：`pose_hash=ababb8afdb14edd9`、
`env_hash=484f2cbfdd0d38b6`，C3 `0.9942`、C5 `0.9023`（back/front）。
结论：奇怪姿势来自动作中间态；rest 模式能给出可比的 T-pose 形状基线。
探针在 `koharu_rest_pose_probe_2026-12.json` / `koharu_pose_mode_rest_2026-12.png`。
