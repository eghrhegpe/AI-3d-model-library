# 名字从哪来：把「该派生的」和「该冻结的」分开

> 摘要：`docs/773` 轴 2 的病根不是「有人写了名字」，而是**没有一条能自动判「这个文件该不该出现具体名字」的规则**——于是官方设定集推翻服装名时，只能靠人搜一遍（`docs/772` 就是这么过的）。现在这条规则有了：判据从 `status.json` 派生，只罚增量。
> 服役：证据
> 来源：本机实测（`toollint` 全量扫 + 注入反证 + 215 条回归）
> 状态：已落地（规则 25，`toollint/hardcoded-asset-name`）

## 一、先量：77 处 / 26 文件

口径写死，免得以后互相说不清：**只算代码字面量**——模块/函数文档字符串、`help=`/`description=` 这类写给人看的文案不算。判据名表从 `_rigcheck/reports/status.json` 派生（资产目录全名、目录末段短名、`asset_id`、每件资产的服装名），剔除 `默认`（它是 `derived:default` 合成的，不是真名）。

```
toollint/hardcoded-asset-name：新增 0 / 存量 77
```

按文件的前几名：

| 文件 | 处 | 长什么样 |
|---|---|---|
| `batch_shots_backfill.py` | 16 | 一串「朝武芳乃-居家服-v4_4K」这类历史产物名 |
| `tripo/tripo_anim_apply.py` | 11 | 配置表：每件资产的源 blend 名 / `prefix` / `relink` |
| `tripo/tripo_move_to_sym.py` | 6 | 同上，每件的旧件落点与 `rig_match` |
| `joints/joints_symcheck.py` | 5 | 写死的 `.work/tripo_redo/joints.json` 路径 |
| `tools/gate/vtabs_config_check.py` | 5 | 断言里点名具体资产 |

全部 77 处里，**没有一处是「随手写个名字」**。它们几乎都是「某件资产的例外」：源文件叫 `matsuri_tripo_afraid.blend`、Rig 前缀是 `Matsuri`、旧件落在 `绑定成品/` 而不是 `.work/`。也就是说，这 77 处其实是**一张还没搬家的资产例外表**——`docs/773` 想说的正是它。

所以正确的动作**不是**一次性全改成从 `status` 派生的泛型代码：那些例外本身是事实，硬改成「猜」只会让它们从「看得见」变成「散在代码里」。正确的动作是两件事分开做：

1. **新写死的名字**——立刻拦住（本轮）；
2. **既有例外**——逐件搬进数据（下一步，见 §四）。

## 二、规则本身：三条边界，缺一条就变成噪音源

- **不算**：文档字符串、`help=` / `description=` / `epilog=` / `metavar=` / `usage=` / `title=` / `caption=`。`--asset` 的帮助里举「如 千恋万花-丛雨」是给人看的例子；判它只会逼人把说明改成空洞的话。
- **豁免文件**：`test_*.py`（夹具就得写真名，否则测试测不到真形状）、`readout/readout_fp_baseline.py` 与 `infrastructure/ci/reports_root_baseline.py`（冻结基线——它们的存在意义就是「某时刻的名字快照」）。
- **豁免行**：行尾 `# name-ok: 理由`。留给「这个字面量就是冻结的旧件路径，且没有别的表达方式」的个别情况；有理由才允许，扫一遍 `name-ok` 就知道借口的全貌。

## 三、只罚增量：按文件计数冻结

存量 77 处落在 `toollint_rules_baseline.STOCK["hardcoded-asset-name"]`（26 个文件）。机制照规则 18–24 那一组：同一文件里这类写法**变多**即红，变少就提示下调名单。为什么不用逐行白名单——行号会随无关编辑漂移，一漂就误报「新增」，人烦了就把规则加白。

反证（注入一处再撤回）：

```
× 脚本代码字面量里写死资产名/服装名（该从 status 派生，改名会静默失效；docs/773 轴 2）：新增 1 处（存量 77 处已冻结）：
   - tools/geometry/obj_facing.py:672  千恋万花-丛雨
（toollint rc=1 → 撤回 → rc=0）
```

注意它会把该文件**全部**命中都打出来（上面连带打出 324 行的存量）：文件的额度被突破了，这个文件里每一条都值得看。

## 四、下一步：资产例外表

目标形态：`asset.json` 里有 `exceptions` 段，放「本件特有的、不能从通用规则推出来的事实」——源 blend 名、Rig 前缀、旧件落点、`relink` 模式。搬一件就把 `STOCK` 里那件对应的行数下调一个。判据仍然只从数据来（`docs/773` 不变量 1「改名可跑」）。

不一次性搬的理由：`tripo_anim_apply` / `tripo_move_to_sym` 是 Blender 直跑件，改了要真跑一次五件资产才算验证过；`batch_shots_backfill` 里那串是历史产物名，多半该整体删除而不是搬家。**分件搬、每件都跑一遍**，比一轮大改安全。

## 五、验收

- `toollint/hardcoded-asset-name：新增 0 / 存量 77`（`python _rigcheck/toollint.py`）
- `TestHardcodedAssetName` 5 条：命中 / 文案不命中 / 三类豁免 / 无快照时跳过 / 规则真挂在 toollint 里
- 回归 210 → **215**
- 边界口径的二次确认：`默认` 不进名表（12 件里 6 件是它，进了会天天误报）
