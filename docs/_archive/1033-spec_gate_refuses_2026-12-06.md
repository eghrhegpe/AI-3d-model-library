# spec --check 现在会拒绝执行：检查器自己不可信时不许判合格（2026-12-06）

> 一句话：`spec --check` 原来只判「谁复述了阈值」，可它对**规格表自身**的两类损坏视而不见——脚本不存在、脚本语法坏（`_consts` 吞 `SyntaxError` 返回 `{}`）——照样 rc=0 报「合格」；现在这两类判 **rc=2 拒绝执行**，判据抽成纯函数 `verdict()` 由单测钉住。
> 服役：证据
> 来源：本机实测（`test_regression.TestSpecGateVerdict` 8 条 + 全量回归）
> 状态：已落地

## 一、拆前的两条假绿

| 场景 | 拆前行为 | 为什么危险 |
|---|---|---|
| `AUTHORITY` 指向的脚本被删/改名（今天真实发生过：`legacy/bone_dump.py`、`workflows/binding/arp_headless_patch.py`、`tools/part/crop_turnaround.py` 被挪进 `legacy/`） | `collect()` 记 `exists=False`，`--check` 分支完全不看这个字段，rc 仍 0 | 「阈值口径没被复述」这个结论建立在**读不到任何阈值**之上——等于公证人没到场就盖章 |
| 判据脚本语法坏 | `_consts()` 里 `except SyntaxError: return {}` → 该工具一张常数都读不出 → 循环 `if not vals: continue` 跳过 | 脚本坏得越彻底，检查越「干净」：这是最坏的一种假绿 |

这是 P4 的典型形态：不是异常被抛出，而是异常被吞掉之后**语义反转**。

## 二、改法

1. `_consts()` 不再捕获 `SyntaxError`，让它冒到 `collect()`；`collect()` 把它记进 `row["parse_err"]`（`SyntaxError` / `UnicodeDecodeError` 两类）。
2. 新增纯函数：

```python
def verdict(rows, issues) -> (rc, missing, broken, strict, weak)
# rc = 2 若 missing 或 broken（拒绝执行，优先于一切）
#    = 1 若 strict（数值型复述）
#    = 0 否则
```

3. `--check` 先打印「检查器自己不可信」的两类，再打印复述表——顺序就是可信度顺序；普通（人读）模式也在行尾提示「`--check` 会判 rc=2」。

## 三、判据为什么这么排

- **2 优先于 1**：检查器读不到规格表时，「有没有复述」这个问题无从回答；此时报 1（有违规）同样是编造。
- **计数型复述（如「8 件」）仍只报不拦**：与拆前 `strict = 含小数点` 的口径一致，不为这轮改动扩大红线。
- `rc=2` 在本仓的既有语义就是「拒绝执行」（门槛脚本缺输入时的统一约定），不是「发现违规」。

## 四、验收

`TestSpecGateVerdict` 8 条：

- 干净 → 0；缺件 → 2 且 `missing` 点名；语法坏 → 2 且 `broken` 带原因；数值复述 → 1；仅计数复述 → 0；缺件 + 违规 → 2（2 压 1）；
- `_consts()` 对坏语法文件**必须抛**（不再返回 `{}`）；
- `AUTHORITY` 九个脚本当前都在盘上（这条红了 = 规格表指了不存在的文件，与今天就踩到的场景同构）。

另有一条运行时核对：`spec.AUTHORITY` 里塞一个假工具名跑 `main(["--check"])`，返回 2 并打印「判据脚本不存在」。

## 五、这一批没动的（下一批 P4 候选）

- `toollint.py` 两处 `except Exception` 兜底：`_buckets()` 里 `tools = set()`（分类会全错但不报）、bpy 声明检查 `return [], [], 0`（规则假通过）。要给 toollint 引入 rc=2 得先让 `run()` 的聚合支持 2，改动比 spec 大。
- `toollint.py` 其余 7 处多数会把错误写进 `res["error"]` 并在结论里出现，属于「有痕迹的降级」，优先级低于上面两条。
- `infrastructure/docs/docs_lint.py` 唯一一处吞异常只影响一条「体检项」info（异常类型已被打印进 info），不构成红项假绿。
