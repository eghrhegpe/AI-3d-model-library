# 默认查哪一件：把 10 个浏览器检查件的默认目标交回数据

> 一句话：`--asset` 的默认值写死某件资产，是「名单」病的一个变体（`docs/1016`）——改名之后默认目标直接 404，人改一个字符串、下一件再忘。这一步把 10 个检查件的默认目标改为按**性质**从 `status.json` 派生，当前数据下派生结果与原来的字面量**逐件相同**，所以页面行为不变。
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

`target_pick.py` 只认三条性质（名字由 `status.json` 决定）：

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
python _rigcheck/viewer_serve.py

# 终端 2：逐件跑
python _rigcheck/parts_tab_check.py            # 期望默认 朝武芳乃
python _rigcheck/v3d_check.py                  # 期望默认 朝武芳乃
python _rigcheck/dimension_check.py            # 期望 丛雨 + 小春
python _rigcheck/vmode_check.py                # 期望默认 丛雨
python _rigcheck/viewer_a11y_check.py          # 期望默认 丛雨
```

每个检查件自己会打印 `asset=…`；对不上就是派生选错了，不用看后面的判词。截图会落 `_rigcheck/reports/`。

## 五、等价性是怎么钉住的

`TestCheckDefaultsDerived` 4 条：

1. **等价**：造一份与今天同形状（顺序也照抄）的快照 → 三条 profile 的派生结果**逐件等于**原来的字面量。这条是「页面行为不变」的书面保证；
2. **真快照只钉性质**：选中件确实「≥2 套服装」/「分件数最大」/「≤1 套服装且同服装 ≥2 生成源」——不钉名字，数据变了不会误红；
3. **缺快照要拒绝**：临时空目录 → `SystemExit` 且文案含「请显式指定 --asset」；
4. **源码里不许再有字面量默认**：10 个文件都不得出现 `default="千恋万花`，且必须含 `target_pick.pick("`。

另外 10 个脚本都跑了 `--help`（argparse 构造期就会求值默认值，等于把派生链真跑了一遍），全部 rc=0。

## 六、验收与余量

- `toollint/hardcoded-asset-name：新增 0 / 存量 43`（54 → 43）
- `toollint/index：254 个脚本 / 未挂 0`（新增 `target_pick.py` 已挂 `016`）
- 回归 226 → **230**
- 余下 43 处 / 13 文件：`batch_shots_backfill`(16，退役前先跑它自己的 dry-run：默认不渲图，逐件看 `shots_<stem>/<stem>_front.png` 在不在盘上，全 SKIP 才叫补完了。**别看账仓**——账仓 `.gitignore` 是 `*.png`，位图工件本来就不入库，「库里没有」推不出「没渲」)、`asset_facing_sheets`(4)、`vtabs_config_check`(5)、`uv_hot_check`(2)、`graft_summary`(2)、`hy31_bind_lab`(2)、`inspect_koharu`(3)、`batch_*` 之外的一次性件若干、以及 `run.py` 的 `ASSET_SEG`（资产短名 → 文档百位段，属于文档编号惯例，暂时保留）。
