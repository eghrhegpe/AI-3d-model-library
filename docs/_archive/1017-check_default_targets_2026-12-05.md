# 默认查哪一件：把 10 个浏览器检查件的默认目标交回数据

> 摘要：`--asset` 的默认值写死某件资产，是「名单」病的一个变体（`docs/1016`）——改名之后默认目标直接 404，人改一个字符串、下一件再忘。这一步把 10 个检查件的默认目标改为按**性质**从 `status.json` 派生，当前数据下派生结果与原来的字面量**逐件相同**，所以页面行为不变。
> 服役：证据
> 来源：本机实测（10 件 `--help` 构造通过 + 派生等价夹具 4 条 + toollint 254 脚本 + 230 条回归）
> 状态：已落地（P2 第二档；浏览器那一遍的跑法见 §四）

## 一、这次的「名单」长什么样

10 个 CDP 检查件，11 处写死（`dimension_check` 有两处默认：主资产 + 多生成源资产）：

```
ap.add_argument("--asset", default="千恋万花-丛雨")
```

它们大多是「拿一件资产，验页面某一块」。所以写死一件并不会**报错**——只会在改名后 404，或者更糟：那件资产被删/合并之后，检查还去敲一个不存在的目录，人以为功能坏了，其实是默认值坏了。

## 二、三条性质，不三个名字

`tools/part/target_pick.py` 只认三条性质（名字由 `status.json` 决定）：

| profile | 选谁 | 谁在用 |
|---|---|---|
| `first_multi_outfit` | `assets[]` 里第一件「≥2 套服装」的资产 | `render_registry` / `tab_insights` / `vmode` / `viewer_a11y` / `viewer_contract` / `variant_redesign` / `dimension --asset` |
| `max_parts` | 分件读数（`obj_by_outfit`）合计最多的一件 | `parts_tab` / `v3d` / `variant_selection` |
| `multi_gen_single_outfit` | 同一套服装有 ≥2 个生成源、且总共只有 ≤1 套服装的一件 | `dimension --multi-gen-asset` |

当前数据下的派生结果恰是原来的默认值：丛雨 / 芳乃 / 小春。这不是巧合——这些检查当初就是挑「最能覆盖该页面的那件」当默认，性质本来就写在数据里，只是被人手抄成了名字。

**派生不出就报错，不许猜**：

```
SystemExit: status.json 里没有满足「…」的资产——请显式指定 --asset，别让检查件自己猜
```

宁可红一句「请指定」，也不要随便挑一件跑出绿——猜出来的绿比红贵（`docs/1016` §一）。

## 三、为什么不是「自动遍历所有资产」

最激进的改法是每个检查件都跑全部 12 件。这在**语义**上是升级（覆盖率 12 倍），在**成本**上是灾难：

- 每个检查件都是 CDP + 起 serve + 截图，单件 30–90 秒 → 一件全量跑完要十几分钟；
- 每件资产的判词基线不同（有的页面本来就没有多生成源、没有分件），「不适用」要么逐件写例外、要么整段放宽到测不出东西；
- 最重要的是：这些检查件的判词是**人工看过**的，换了目标资产，绿/红的意义就变了，需要重新校准一轮。

所以这一轮只做「默认目标不再写死」，把语义升级留给有浏览器会话的时候做。

## 四、浏览器那一遍怎么跑（这一步我没跑）

默认值与原来相同，行为应等价；但要真正确认，需要两个终端：

```
# 终端 1：起查看器（不带 --open，别抢浏览器）
python _rigcheck/viewer/viewer_serve.py

# 终端 2：逐件跑
python _rigcheck/tools/part/parts_tab_check.py            # 期望默认 朝武芳乃
python _rigcheck/tools/gate/v3d_check.py                  # 期望默认 朝武芳乃
python _rigcheck/tools/gate/dimension_check.py            # 期望 丛雨 + 小春
python _rigcheck/tools/gate/vmode_check.py                # 期望默认 丛雨
python _rigcheck/viewer/viewer_a11y_check.py          # 期望默认 丛雨
```

每个检查件自己会打印 `asset=…`；对不上就是派生选错了，不用看后面的判词。截图会落 `_rigcheck/reports/`。

## 五、等价性是怎么钉住的

`TestCheckDefaultsDerived` 4 条：

1. **等价**：造一份与今天同形状（顺序也照抄）的快照 → 三条 profile 的派生结果**逐件等于**原来的字面量。这条是「页面行为不变」的书面保证；
2. **真快照只钉性质**：选中件确实「≥2 套服装」/「分件数最大」/「≤1 套服装且同服装 ≥2 生成源」——不钉名字，数据变了不会误红；
3. **缺快照要拒绝**：临时空目录 → `SystemExit` 且文案含「请显式指定 --asset」；
4. **源码里不许再有字面量默认**：10 个文件都不得出现 `default="千恋万花`，且必须含 `target_pick.pick("`。

另外 10 个脚本都跑了 `--help`（argparse 构造期就会求值默认值，等于把派生链真跑了一遍），全部 rc=0。

## 六、歧义与跨工程：这三处现在会「说出来」

派生目标 + 数据搬家带来两个真实风险，都在这一轮补了守卫：

**① 歧义（同一性质有两件满足）**。`max_parts` 原来直接 `max()` 取第一个，两件零件数一样多时默认目标会无声漂移。现在并列就拒绝：

```
SystemExit: 零件数并列最多：甲、乙 —— 有歧义，请显式 `--asset`
```

`first_multi_outfit` 仍然带顺序依赖（取 `assets[]` 里第一件），这是**有意的**：`status_scan` 的输出顺序稳定，且 `--explain` 会把「共 N 件满足、选了第一件」打出来，换库后第一件事就是跑它看。

**② 跨工程/跨 cwd（选到另一个库的资产）**。根定位顺序固定，且每一步都写明：

```
RIGCHECK_ROOT=<资产库根>   →  工具仓所在库（<lib>/_rigcheck/tools/part/target_pick.py）  →  从 cwd 往上找
```

第二顺位是关键：工具仓住在库里时，从任意 cwd（CI、计划任务、别的目录）调用都落在同一个库——不会因为 cwd 换了就换库。派生不出时错误里列出「找过：…」并提示 `RIGCHECK_ROOT`，不猜。

**③ 配置键随改名失效（跨工程最阴的一种）**。`configs/tripo_pipeline.json` 的键是资产全名，脚本按 `--asset <全名>` 取配置：改名之后旧键**永远不会被读到**——那件资产看着还在表里，其实每次都被跳过，不报错也没有读数。新增 `toollint/tripo-config：漂移 N`：键不在当前 `status.json` 里就红。

**④ 顺带修了规则 25 本身的「判据随数据变」**。名字表从 `status.json` 派生，数据一加名字（今天兄弟会话把 `和服` 等旧名写进资产），存量代码里**一行没动**的字面量会突然多匹配——按「每文件 N 处」冻结就会假红。改成**按字面量计数**冻结（`name_lint_baseline.FROZEN`：`{文件: {字面量: 允许次数}}`）：同一行原地不动永不红，多写一遍、改一个字、新写一条才算新增。

## 七、验收与余量

- `toollint/hardcoded-asset-name：新增 0 / 冻结 45`（口径改为按字面量；`toollint/tripo-config：漂移 0`）
- `toollint/index：261 个脚本 / 未挂 0`（`target_pick` / `name_lint_baseline` / 兄弟会话的 `split_audit`、`rig_task` 均已挂 `016`）
- 回归 226 → **238**
- 余下 43 处 / 13 文件：`batch_shots_backfill`(16，退役前先跑它自己的 dry-run：默认不渲图，逐件看 `shots_<stem>/<stem>_front.png` 在不在盘上，全 SKIP 才叫补完了。**别看账仓**——账仓 `.gitignore` 是 `*.png`，位图工件本来就不入库，「库里没有」推不出「没渲」)、`asset_facing_sheets`(4)、`vtabs_config_check`(5)、`uv_hot_check`(2)、`graft_summary`(2)、`hy31_bind_lab`(2)、`inspect_koharu`(3)、`batch_*` 之外的一次性件若干、以及 `run.py` 的 `ASSET_SEG`（资产短名 → 文档百位段，属于文档编号惯例，暂时保留）。

**⑤ 推送顺序也是判据的一部分**。`016` 的行在主仓，脚本数取工具仓 `HEAD` 的 `git ls-files`——两条一起改时，先推工具仓会让 CI 抓到**旧 main**，报「未挂进 016 的工具 1 个」（`rig_task` 那次就红在这）。正确顺序：工具仓本地提交 → 主仓 `table --write` 并提交 → **先推主仓，再推工具仓**。这和「`table --write` 必须在工具仓提交之后」是同一条约束的两端，写在这里免得再踩。
