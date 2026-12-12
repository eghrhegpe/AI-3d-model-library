# 82 个测试文件从未在 CI 里跑过：闸门只跑了一个文件（2026-12-06）

> 一句话：CI 的回归步骤一直是 `python main/_rigcheck/tests/test_regression.py`，而 `tests/test_regression.py` 只跑**它自己模块里**的 290 个用例。仓里另有 82 个 `test_*.py`（383 个用例）——它们只在有人手工 `python -m unittest discover` 时才执行。本地 discover 实测 **673 条全过、60 秒**，所以这不是「写了跑不过」，是「写了没人跑」。
> 服役：证据
> 来源：本机实测（`Ran 673 tests ... OK`，60.4s）
> 状态：已落地

## 一、怎么发现的

本轮给 `obj_facing` 补退出码测试，按仓里惯例新建了 `tests/test_obj_facing_rc.py`（4 条），单独跑通、加进 `docs/016`。但再跑 `tests/test_regression.py` 仍是 **290 条**——多出来的 4 条没被数进去。顺着看才发现：

- `tests/test_regression.py` 的 `__main__` 是 `unittest.main()`，只跑本模块；
- 文件头注释里写的 `python -m unittest discover -s _rigcheck -p "test_*.py"` 只是**备选跑法**，CI 从没用过；
- `ci.yml` 的回归步骤写死 `python main/_rigcheck/tests/test_regression.py`。

这条和 P4 的四类假绿是同一族：**闸门看着绿，但它看的范围比「全部测试」小**。

## 二、影响面（一次快照）

| 项 | 数 |
|---|---|
| `_rigcheck/tests/test_*.py` 文件 | 83（含 `tests/test_regression.py`） |
| CI 实际执行 | 1 文件 / 290 条 |
| 未被执行 | 82 文件 / 383 条 |
| 本机 discover 全量 | 673 条，OK，60.4s |

未执行的那批里包括 UV 判词、weight 探针、s3gate 冻结、glb 导出、路径可移植性等——都是「坏了会先撞用户」的入口。

## 三、改法

`ci.yml` 回归步骤改为：

```bash
(cd main/_rigcheck && python -m unittest discover -s . -t . -p "test_*.py")
```

- `tests/test_regression.py` 自身也在 discover 范围内，不会漏；
- 60 秒的耗时对 30 分钟超时可忽略；
- 失败仍沿用「末 30 行钉进 `::error::`」的注解方式，匿名看 run 页也能读到。

另加 `TestCIGateRunsAllTests`（1 条）守住这条：断言 `ci.yml` 里存在 `unittest discover`，谁把它改回单文件，回归立刻红。

## 四、顺带记下的两个坑

1. **pytest 风格的裸 `def test_*` 在本仓是隐形的**：`unittest discover` 只认 `TestCase`，裸函数被静默跳过、收集 0 条也不报错，而 `toollint` 的脚本计数照样把它算进去。本轮第一版 `tests/test_obj_facing_rc.py` 就是这么写的，已改成 `TestCase`。
2. **`tests/test_regression.py` 的注释在说谎**：文件头写「也可以 discover」，但 CI 走的是 `unittest.main()`。文档里「可以」和闸门里「实际」是两码事——这次把闸门改成与注释一致，而不是改注释迁就闸门。

## 五、验收

- `python -m unittest discover -s _rigcheck -t _rigcheck -p "test_*.py"` → 673 条 OK（本机）；
- `python _rigcheck/tests/test_regression.py` → 291 条 OK（新增守卫 1 条）；
- CI 推上去后按 discover 跑，run 页应显示约 673 条。

## 六、还没做的

- 这 82 个文件里有没有**互相重复**的用例（同一判据两套断言）没查——`toollint` 只报「疑似重复脚本」3 个（`test_archive` 等），不涉及用例级重复。真要做，得先给每个文件建「判据 → 用例」映射，成本高于本轮收益。
- 未覆盖的仍是「discover 之外」的：`viewer_contract_check.py` 与 js 单测已在 CI 里各占一步，`doctor` 仍不在 CI（设计如此，见 `docs/1034 §五`）。
