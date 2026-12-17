> 一句话：**同一件事只留一个判据**——`split_audit` 曾自带一套阈值（4 件/3 材质/0.40）与 `split_gate` 的 G1–G6（8 件/3 材质/0.45）打架，现已改为薄封装；生成侧的 `s4-rigging`/`tripo-rig-animation` 迁入 `rig-binding`，原位置留指针，两包 0 断链
> 服役：证据
> 来源：本机实跑（四件 `split` 重测、链接校验脚本）
> 状态：12-06 建

# 793 · 判据收敛与绑定文档归位

日期：2026-12-06
涉及：`_rigcheck/split/split_audit.py`、`status_scan.py`、`.agents/skills/rig-binding/`、`.agents/skills/3d-asset-pipeline/`

## 一、收敛前的双份标准

| | `split_audit`（旧） | `split_gate`（现行） |
|---|---|---|
| 件数 | ≥4 | **≥8** |
| 材质 | ≥3 | ≥3 |
| 最大件占比 | ≤0.40（连通壳口径） | ≤0.45（顶点口径） |
| 眼部件 | 不查 | **G4 左右各≥1** |
| 逐件绑定 | 不查 | **G5** |
| 单件面数 | 不查 | **G6 ≤0.60** |
| 判词 | SPLIT_OK / PARTIAL / MONOLITH | SPLIT_PASS / SPLIT_FAIL |

同一资产两套结论，正是「标准零散」的最坏形态：丛雨在旧口径是 `MONOLITH`，在新口径是 `SPLIT_FAIL`，看起来像两件事。

## 二、收敛后

- 判据只有一处：`split_gate.judge()`；
- `split/split_audit.py` 只做三件事：调 `probe_blend()`、补一个 `named_parts`（部位词计数）、落 JSON；
- `status_scan` 的拆件拦截改为 `SPLIT_FAIL → SPLIT_BLOCKED`，旧档 `MONOLITH` 仍兼容；
- `test_split_audit` 改成**去重守卫**：源码里不许再出现 `MIN_PARTS` / `MAX_VERT_SHARE` / `MIN_MATERIALS` / `MAX_TRI_SHARE`，也不许把旧三档写进字符串字面量。
- **归因（12-06 增补，`discrim_power`）**：只留一个判据还差一步——G1 成立时 G2/G3/G4/G6 是同一事实的四种说法。13/15 件盘上 GLB 的 ERROR 集合一字不差（G1,G2,G3,G6,G4），所以下游降 `INFO` + `cause: "G1"`，`stats.errors` 只数独立失因；判词与退出码不动（`SPLIT_FAIL` / rc=1）。见 `1018` 判定口径。

四件重测（全部 `SPLIT_FAIL`）：

| 资产 | 件数 | 材质 | 最大件 | 失败判据 |
|---|---|---|---|---|
| 丛雨 | 1 | 1 | 100% | G1 G2 G3 G4 G6 |
| 芳乃 | 1 | 1 | 100% | G1 G2 G3 G4 G6 |
| 芦花 | 1 | 1 | 100% | G1 G2 G3 G4 G6 |
| 莲 | 105 | 2 | 31.4% | **G3 G4 G5** |

莲之前在我的旧口径里是 `PARTIAL`（105 件算「拆了」），新口径判它 G3 材质不足、G4 无眼部件、G5 有未绑定件——比旧结论更接近事实：105 个 `tripo_part_*` 是碎片，不是部件。


## 二点五、rev2（2026-12-07）：G3 由「材质≥3」换成「UV 岛分离」

**为什么改**：用户一句「不是通过 UV 去拆件的吗」点破——G3 想保证「换皮不用整件重做」，
却把手段写成「材质分离」，那条来自多材质资产模板。本线是单图集 + 智能 UV，材质数天生 1，
8/8 资产（含 72 件、105 件的拆件版）材质数都是 1–2 → **G3 恒红，等于整条交付链不可达**。

**换成什么**：`uvsep.report()` 把各件 UV 三角形栅格化 256² 两两求交。

| 文件 | 件数 | UV 重叠格 | 判词 |
|---|---|---|---|
| 芦花拆件版 | 72 | 0 / 2,556 对 | G3 过 |
| 莲常服 | 105 | **13,624 / 118 对**（`Icosphere↔LianBody` 7,239） | G3 红（且 G5 也报它未绑定） |
| 丛雨 ver3h | 46 | 0（无 UV） | SKIP |

新尺子**不是放宽**：莲的多余 `Icosphere` 与主体共用 UV 被当场抓出，旧口径下它只是「材质 2」。
材质数改成 `G3m` 只记账；`parts_with_uv < 2` 或全无 UV → SKIP。
`SPLIT_GATE_REV` 1→2，旧读数（rev1）按材质判，不可与新读数直接比。

## 二点六、rev3（2026-12-07）：G4 由「名字命中」换成「有效眼件 / 画眼 WARN」

同一种病在 G4 上重演：旧 G4 只在件名里找 `eye/iris/pupil/eyelid/lash/brow` + `_L/_R`。
丛雨拆成 48 件后 G1/G2/G3/G6 全过，只剩 G4；往同一份 blend 里塞两张 **4 顶点、无 UV、
无材质、无权重**的空平面并命名 `eye_L/eye_R`，`SPLIT_FAIL` 当场变 `SPLIT_PASS`——
**名字能骗过闸**，而 `eyeprobe` 的真实读数是 `EYE_PAINTED_NO_ISLAND`（眼带 100% 脸件、UV 摊满）。

rev3 判法：

- 眼件 L/R 各至少一件，且**有 UV 且带材质或权重** → 过；
- 有眼件但无 UV / 无材质且无权重 → `ERROR`（空壳，名字不算件）；
- 只有单侧 → `ERROR`；
- 一件眼件都没有 → `WARN` `EYE_PAINTED_NO_ISLAND`，**不拦交付形态**，开合/表情交 `eyeprobe` + S5 观感；
- G1 已红时仍降 `INFO` + `cause: G1`。

`SPLIT_GATE_REV` 2→3；退出码 0 包含画眼 WARN。实测三例见 [docs/1099](1099-split_gate_g4_eyes_2026-12-07.md)。

## 二点七、rev4（2026-12-17）：按用途分档 `use_tier`

**为什么**：莲 v24 绑定/形变/VRM 全过，`deliver` 却在 1/5 拆件闸被 `SPLIT_FAIL_REGEN` 拒（G1 件数 1<8，单图集 UV 跨件）。拆件闸防的是「交付后改不动」，不是「绑不上」——用它否掉固定服装展示件的交付，是拿一种用途的验收口径卡另一种用途。

**口径**（详见 [docs/2026-12-17-split_gate_use_tier_fixed_outfit](2026-12-17-split_gate_use_tier_fixed_outfit.md)）：

| `files.use_tier` | G1 / G2 / G3 / G4 / G6 | G5 逐件带绑定 / G9–G11 拓扑缺陷 |
|---|---|---|
| `full_swap`（缺省） | 硬判（与 rev3 一字不变） | 硬判 |
| `fixed_outfit` | 只记录（`INFO` + `tier_waived`，判词 `SPLIT_NA_TIER`，rc=0） | **仍硬判** |

- 档位是资产级声明（`files.use_tier`，`manifest.py --use-tier` / `deliver --use-tier`），未知档位抛 `ValueError` / rc=2；
- 真拆件仍 `SPLIT_PASS`；`status_scan._verdict` 对 `SPLIT_NA_TIER` 出 `PASS_TIER_NA`（不是 `SPLIT_BLOCKED`，也不是 `PASS`）；
- 负控：`tests/test_split_tier.py`。

`SPLIT_GATE_REV` 3→4；既有阈值（`MIN_PARTS / MAX_VERT_SHARE / MAX_TRI_SHARE / UNBOUND_TOLERANCE`）未动。

## 三、绑定文档归位

| 原位置（生成侧） | 现位置（绑定侧） | 生成侧 |
|---|---|---|
| `3d-asset-pipeline/references/s4-rigging.md` | `rig-binding/references/s3-bind-core.md` | 6 行指针 |
| `3d-asset-pipeline/references/tripo-rig-animation.md` | `rig-binding/references/route-tripo.md` | 6 行指针 |

生成侧 `SKILL.md` 的 S4 / S4.5 两行与索引项全部改为指向绑定侧入口；`tutorial-binding-routes` / `tutorial-deform-attribution` / `tutorial-rig-mesh-frame` 属教程层，留在生成侧，绑定侧按需外链。

迁移后两份文件的内链重指回 `../../3d-asset-pipeline/references/`，全包校验 0 断链（`rig-binding` 18 个链接 + 生成侧 30+ 个链接全通过）。

## 四、遗留

- `AGENTS.md` 与 `docs/1019` 有另一会话的未提交改动，本次没碰；
- `reports/split` 仍是快照，`STALE_FREEZE` 未覆盖；
- 骨架对称、骨长/尺度比仍无命令。

## 五、status 性能（12-06 后续）

发现层是单源的（`_mesh_files` = `_mesh_files_by_outfit` 的 flatten），代价是**同一资产目录被反复走盘**：12 件资产 × 多个后缀 × 被 flatten 再走一遍，实测 36 次整树遍历。改成 `_walk_files()` —— **每个资产目录一次 `os.walk`、按后缀分桶**，走完再按路径分类（服装层只进 `生成源*`、其他目录只看一层、`_split` 整棵不剪枝见 R19）。

读数：`status` 11.1s → 8.3s（上一轮子树缓存）→ **5.4s**；`brief --asset` 2.4s → 0.95s；`brief` 无参 0.41s → 0.38s。输出逐字未变（真树 12 件 × `.obj/.blend/.glb` 发现结果逐文件对比 0 差异；`status`/`brief` 三条路径输出 diff 为空；`test_variant_scan` 8/8 守脏结构口径）。

守护改成两条红例：`scan_tree` 不清 `_WALK` → FAIL；三次发现调用走盘次数 ≠ 1 → FAIL。顺带修掉 `tests/test_status_split.py` 结尾 `PASS 12 项` 是手写的死数字（实算后为 19 项）。

**修订（同日）**：首版把「走完再按路径分类」写成了两份规则——剪枝一处、归属一处，且服装层身份靠「同后缀文件出现在哪些子目录」反推。服装层里只有 `参考图`、`生成源` 为空时反推落空，层根散件被当普通目录收进来（旧实现 `[]` / 首版 `['服装甲/散件.obj']`）。改成**边走边定组**：进入视野即归属，`_WALK` 存 `{后缀: [(组, 路径)]}`，`_mesh_files` / `_mesh_files_by_outfit` 退化为同一趟结果的两个视角；判据抽成 `_is_outfit_names`，`_is_outfit_dir` 共用。`test_variant_scan` 加 case I（空生成源服装层，期望 0），判据失效时实测 0→1 变红。
