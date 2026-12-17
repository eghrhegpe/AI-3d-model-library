# 进门报告：兜底算出的风险行不许画成「无风险」（2026-12-06）

> 一句话：`/api/intake` 在 `intake_watch.risk_lines` 导入失败时退化成「只收 `⚠` 开头的行」，而 142/E1f 落地后报告正文里的真风险行已被中性化改写——正文里根本没有 `⚠` 行，于是**每份报告都显示绿勾「无风险」**。现在兜底行带 `risk_source="fallback"`，前端画「⚠ 兜底 / 可能少报」；读不出的 txt 留一行「⚠ 报告读不出」，不再把整页打成 500。
> 服役：证据
> 来源：本机实测（`TestIntakeRowsHonesty` 4 条）
> 状态：已落地

## 一、为什么这条是「兜底把不知道画成没事」

142/E3 把 `flags`/`neutral` 的来源定成「对全文现算」，因为 txt 本体在 E1f 之后**已经不含** `⚠` 前缀行（中性化改写就是把「⚠ 无 UV」变成普通陈述）。历史兜底逻辑仍按 `⚠` 前缀抓：

- 正常路径：`risk_lines()` 给出结构化 `flags` + `neutral`；
- 导入失败：`flags = [以 ⚠ 开头的行]` = **空**，`neutral = []` → 前端 `!flags.length && !neutral.length` 分支 → `<span>无风险</span>`。

也就是说，最需要看到风险的那一次（依赖坏了），界面反而最干净。这比 `docs/1035` 的接缝读数更隐蔽：那一处至少显示 `—`，这一处直接显示了一个肯定的结论。

顺带修的第二个洞：`open(fp)` 无 try，一份 txt 读不出（权限/被删/同名目录）就把 `/api/intake` 整个 500，前端只剩「加载失败」一句，其余 79 份报告一起不可见。

## 二、改法

把内联循环抽成纯函数 `_intake_rows(idir)`（好单测），三处：

1. **兜底要自报家门**：`risk_source` 取 `"intake_watch"` 或 `"fallback"`；兜底时往 stderr 打 `[intake] <文件>：risk_lines 不可用（…）——按 ⚠ 前缀近似，可能少报`。
2. **兜底结果不进缓存**：`_INTAKE_CACHE` 只存 `intake_watch` 算出来的行，导入修好后同一份报告立刻重算，不用等 mtime 变化。
3. **单份读不出留一行**：`{"broken": "IsADirectoryError: …", "text": "", "flags": [], "neutral": []}`。

前端 `app.js` 的 `loadIntake()`：

| 状态 | 头部 chip | 正文 |
|---|---|---|
| 正常有风险 | `⚠N` | 逐条 `flags` |
| 正常无风险 | `✓`（绿） | 「无风险」（绿） |
| **兜底无风险** | `⚠ 兜底` | 「风险行按 ⚠ 前缀近似（intake_watch 不可用），可能少报——别当『无风险』」 |
| **读不出** | `⚠ 读不出` | 「报告读不出：…——不是『没风险』」 |

## 三、顺手抓到的别名 bug（真 bug，不是测试噪音）

`out.append(dict(c[2]))` 只复制顶层：缓存行的 `flags`/`neutral` 两个 list 与缓存**共用引用**，调用方 append 一次就永久污染缓存（60s/直到 mtime 变）。现在缓存写入与读出都走 `copy.deepcopy`。`test_cached_row_copied_not_shared` 是这个 bug 的回归守卫——它第一次跑就是红的。

## 四、验收

`TestIntakeRowsHonesty` 4 条：

1. `sys.modules["intake_watch"] = None`（令导入抛）→ `risk_source == "fallback"`、`flags == []`、**不在缓存**；
2. 正常导入 → `risk_source == "intake_watch"`、**在缓存**；
3. 同名目录冒充 `intake_c.txt` → 出一行带 `broken`、`text == ""`（整页不再 500）；
4. 缓存读出的行被调用方改 `flags` 后，再取一次仍是原值（别名守卫）。

真树冒烟：`reports/intake` 20 份全为 `intake_watch`、`broken` 0。全量回归 290 条全过。

## 五、没做的

- 前端只在「无 flags 无 neutral」时才画兜底提示；有 flags 的兜底行仍按普通风险行显示——兜底只会**少报**不会多报，已有 flags 的部分是真的。这一取舍写在这里，免得下次有人问「为什么有的行没提示」。
- `_refimgs` 读目录失败回空表（「本资产无参考图」）仍是同形状的假绿，但它不进任何判词，继续记债。
