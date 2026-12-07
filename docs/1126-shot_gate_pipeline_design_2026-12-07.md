# 1126 · 自洽闸接进出库链路的接口设计（口径已拍板）

> 一句话：闸门默认开了却没人调用；本文定死插入点、失败分级、asset.json 结构、幂等口径与止损线，代码按此实施。
> 服役：证据
> 来源：2026-12-07 用户「先设计后写码」，同日逐条拍板，条件已并入正文；点位由「deliver 绑定后」更正为「run.py shots 渲图后」。
> 状态：设计定稿；代码分两批落地（① 插入点 + schema，② C3 激活 + 4K 归一化）。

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

- `ASSET_SCHEMA`：asset.json 整体结构，**1 → 2**（新增顶层 `selfcheck`），常量在 `manifest.py`。
- `SELFCHECK_SCHEMA`：自洽块内部结构，**独立常量 = 1**（在 `view_selfcheck.py`），与 ASSET_SCHEMA 不同步、各自校验。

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
- **前置门禁**：`python3 _rigcheck/preflight.py`（默认五项，不带 `--full`）全绿才开跑（含 `TestManifestBuildGolden`）：
  五项是「一绿或一红」，不许挑着跑、不许带已知红进表。分层纪律：默认五项每次开跑只跑一次，中途因小修需要复确认时
  只复跑对应那一项、不重跑全量；preflight 与 `baseline_readings.py` 运行期间不提交、不改配置（冻结窗口），跑完再提交，
  避免 hook 在门禁中途触发产生嵌套状态。金样必须常跑——
  12-07 它红了三周没人发现，`--outfit` 的 NameError 一直带病；挂了入口才算「可跑表」。
- **同批读数**：健康基线 4 目录与待验证资产用同一次 `baseline_readings.py --out baseline_readings.json` 落盘，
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
`view_selfcheck.py --shots <dir> --strict` 单独跑。**gate 与 rc 在 strict 下分裂是设计如此，不是 bug**：`gate` 是报告内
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

**迁移路径（已落代码，`manifest.py`）**：`_MIGRATIONS[0]=盖章、[1]=补 selfcheck`，读侧 `migrate_doc()` 逐版本推进，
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

**① chronic_stale 不并入本轮。** `status_scan.py` 全文件搜 `selfcheck` 0 命中——它目前根本不读自洽块，谈不上「移出 active」；
且现有台账仍是 schema 0/1、没有 selfcheck 块，chronic 数据一件都不存在。更关键的是分母结构：硬拦只算 C1–C5 的 fail，
C6（含 chronic）天然进不了硬拦误报率的分子，跑表期间不会污染计数。移出 active 等 `status_scan` 接 selfcheck 时一起做，
届时用 `selfcheck.overall == chronic_stale && stale_since` 做过滤条件。

**② C6 双写期的健康基线：4 个目录、2 件资产。** `gray_制服`、`gray_私服2`、`shots_私服2`，加 `group_color_私服`
作第三种配色对照，共 4 个目录、C1–C5 全绿。**`shots_制服` 已从健康基线剔除**：它有 C4 warn（back `frac=0.0262`），
按「连续两轮 digest 相同且 C1–C5 全绿」的定义不构成健康基线，改列待验证资产——这也是「>1% 散件归判据语义」的首个样本。这一批足够标定底噪（实测 dE_max ≤0.39），不必再找历史资产。
「健康」定义＝同一资产两条不同渲染路径、连续两轮 digest 相同且 C1–C5 全绿——不是「看起来正常」。

**③ 「触发 <8 只复查不停手」已接受并写进 §五 表头**，不再是口头约定。

**pre-commit 旁路提醒已落代码（路径级）**：`_rigcheck/precommit_paths.py` 读仓库根 `.session_paths`（一行一个路径，
`*` 结尾按目录前缀），与 `git diff --cached --name-only` 比对；越界时打印每一条具体路径，`SKIP_PRECOMMIT=1` 放行并
回显放过了哪几条；无清单文件时直接 rc=0（不启用，避免新克隆被拦）。7 项回归在 `test_precommit_paths.py`。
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
`precommit_paths.py`（清单 `.session_paths`，`SKIP_PRECOMMIT=1` 放行）；但对方若用 `git commit -a`，hook 只能事后告警，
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
`~/bin/blender` shim），`blender_path.py` 本来就认 `~/opt`，芳乃重渲 1024²/48 秒即此路径。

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

代码：`view_selfcheck.py` 的 C6 level 改为由 `deltae_max` 驱动，`jaccard` 保留在 `values` 只作历史对照；
阈值做成 CLI 配置项 `--c6-de-warn`（默认 3.0）/ `--c6-de-fail`（默认 6.0），调阈值不改判据代码。
`values` 新增 `deltae_warn/deltae_fail` 记录当轮阈值。`manifest.py` 的 `_sc_transition` 文案改成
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
