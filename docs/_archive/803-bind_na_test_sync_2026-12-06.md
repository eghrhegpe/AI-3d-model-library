# 两红归零：`bind="na"` 契约落地后，旧测试同步了什么

> 一句话：`selftest` 的最后两红（`test_ledger_metrics` / `test_deliver_rc`）不是产品坏了，是**契约先走、测试没跟**——`bind` 从 dict 改成字符串后，两份测试还在造 dict 账。同步之后 **75/75 全绿**；顺带把「整份重建缺 `--gate` 会静默丢 geometry」从一句注释变成断言。
> 服役：证据
> 来源：用户「那两处失败等 bind 契约定稿后一次性同步测试」；`run.py selftest` 实测
> 状态：已落地

## 一、契约变了什么

`b97da8e`（静态件 `bind="na"`）把 `asset.json` 的顶层 `bind` 定为**字符串**：
`ok / no-weights / no-modifier / names-mismatch / na`。以前允许 dict（`{"status":"ok","bones":60}`）。

`validate_ledger` 于是判：`bind: 期望 str，实际 dict` → 拒写。两份测试的假账正是 dict 形态。

## 二、三处修改

| 位置 | 原来 | 现在 |
|---|---|---|
| `test_ledger_metrics._doc()` ×2 | `"bind": {"status":"ok","bones":60}` | `"bind": "ok"` |
| `test_ledger_metrics` 重建用例的假账 | 缺 `geometry/rig/checks` | 补齐必填键 |
| `test_deliver_rc` 的 `glb_gate` 假读数 | 只有 `file/verdict/findings` | 补 `geometry`（含 `up_extent` 列表）与 `rig`（含 `animations` 列表） |

后两处不是「测试写错」，是 `validate_ledger` 收紧后**假读数不够真**就会被拒——这本身是对的：
假数据太薄，测出来的固化路径就不是真路径。

## 三、一个真坑被顺手钉住

`test_manifest_rebuild_preserves_gen_keys` 原本在验「整份重建保留 `gen_*` 指针」。
但它走的正是 `tools/asset/manifest.py --blend --glb`（**不给 `--gate`**）——这条路径会让 `geometry/rig`
整段消失。代码里只有一句注释记着这个坑（`tools/asset/manifest.py` 第 1100 行附近），没有守卫。

以前它能过，是因为废账也能写出去；`validate_ledger` 上线后写不出去了，测试就红了。
**红的不是测试，是那条路径本身。**

改成 `test_manifest_rebuild_without_gate_refuses`：断言 `rc=2`、报「缺必需键」、旧账一字不动。
原来那句注释，现在有测试兜着。

## 四、结果

```
selftest   75/75 通过（117s）
guard      GUARD_OK（block 0 / warn 0）
```

`test_deliver_rc` 的判读仍保留对照：S1（旧逻辑复刻）7 个崩溃场景「asset.json 无/有」现在由
`validate_ledger` 兜住，S2（现行逻辑）7 个场景全部 `rc=2`、不固化、崩溃步读数不残留；
ok 场景正常固化。

## 五、边界

- 这次只同步了**因契约变更而红**的部分，没有扩测试范围。
- `bind="na"` 的语义（静态件不吃绑定/形变/动作判据）由 `tests/test_bind_na.py`（另一会话，10 项）覆盖，本轮不重复。
- 「整份重建缺 `--gate` 拒绝」现在是**行为**，但 `docs/003`（交付 SOP）还没写这条前置条件——
  下一轮该补，否则人会先撞一次 rc=2 才知道。
