# 朝向判据：读不出输入是「没判」（rc=2），不是「朝向往负」（rc=1）（2026-12-06）

> 一句话：`obj_facing.analyze()` 读失败时返回 `ok=False`，`main()` 一律 `0 if ok else 1`——于是「OBJ 文件坏了 / blender 没产出」和「模型朝后」在退出码上完全同形，聚合层会把前者写成一条朝向违规。现在「没形成判据」的三种情形（读失败、解析出 0 点、blender 无产出）标 `refused` 并退 2；「点太少」仍是 `rc=1`，因为那是**判据结论**。
> 服役：证据
> 来源：本机实测（`tests/test_obj_facing_rc.py` 4 条）
> 状态：已落地

## 一、分诊：哪些是「没判」，哪些是「判不合格」

| 情形 | 拆前 | 现在 | 为什么 |
|---|---|---|---|
| 文件不存在 | `rc=2`（`main` 里 `isfile` 判断） | 不变 | 已经对 |
| OBJ 解析抛异常 | `ok=False` → `rc=1` | `refused` → `rc=2` | 没读到点云，谈不上朝向 |
| 解析成功但 0 顶点 | `ok=False`（「点太少」）→ `rc=1` | `refused` → `rc=2` | 它不是一件模型，是空工件/写坏的件 |
| blender 未产出结果 | `ok=False` → `rc=1` | `refused` → `rc=2` | 工具没跑完，没形成判据 |
| 剔屑后本体 < 500 点 | `rc=1` | 不变 | 这**是**结论：文件不像一件模型 |
| 判出朝向/对称异常 | `rc=1` | 不变 | 真正的违规 |

判据用的是 P4 那条：`rc=1 = 跑过但有违规` 必须建立在「真的跑过」之上。读失败还退 1，等于在违规桶里塞了一条没有判据的记录。

## 二、改法

```python
except Exception as e:
    return {"ok": False, "refused": True, "reason": f"读取失败（{type(e).__name__}: {e}）…"}

if len(P_all) == 0:
    return {"ok": False, "refused": True, "reason": "文件里没有顶点（…）——这不是一件模型"}

# blender 分支同样标 refused

# main():
if r.get("refused"):
    return 2
return 0 if r.get("ok") else 1
```

`genintake` 侧不用改：它本来就把 `ok == False` 写成「判不出(reason)」，不看退出码。

## 三、写测试时踩到的坑（值得单独记）

第一版测试按 pytest 风格写成裸 `def test_*`。本仓的回归是 `python -m unittest discover -s _rigcheck -p "test_*.py"`，**只认 `unittest.TestCase`**——裸函数会被静默跳过，收集到 0 条也不报错。也就是说，那样写出来的测试文件在 CI 里等于不存在，而 `toollint` 的测试计数还把它算进去，制造第二个假绿。

已改成 `TestCase`，并把这条写进测试文件的 docstring 与 `docs/016` 的行内说明，免得下一个人照 pytest 习惯再写一遍。

## 四、另一条实测发现

垃圾内容写成 `.obj` 时 `load_obj_faces()` **不抛异常**，返回 `nv=0`——所以只加 `except` 分支不够，必须有「0 顶点」这一条。这是 `test_garbage_obj_refused` 第一次跑红暴露的。

## 五、验收

`tests/test_obj_facing_rc.py` 4 条：

1. 不存在的路径 → `rc=2`；
2. 垃圾 `.obj` → `analyze().refused is True` 且子进程 `rc=2`；
3. 100 点 1 面的 `.obj` → `refused` 不出现、子进程 `rc=1`（判据结论留在违规桶）；
4. 无参数 → `rc=2`。

全量回归 290 条全过（新文件独立跑 `python3 -m unittest test_obj_facing_rc` 4 条通过）。

## 六、下一步（P5）

`docs/773` 的 P5 是「只补被 `run.py` 子命令暴露的对外入口」。`pmx_peek` 已有 `tests/test_pmx_peek.py`；剩下 `docgen`（1006 行）与 `obj_facing`（本轮补了退出码，尚未补几何判据本身的数值回归）。下一批优先给 `docgen.check()` 补「生成块缺失/重复/缩水」的三态断言——它是所有 `auto:` 块的唯一出口，坏了全仓索引一起漂。
