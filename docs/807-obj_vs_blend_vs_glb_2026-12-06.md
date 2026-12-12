# docs/807 — "用 OBJ 不就行了？"：三层文件各能验什么

2026-12-06 · 关联 `docs/806`（账盘脱节）

> 一句话：OBJ 只覆盖几何那一段，而那段本来就不看 GLB（`s3gate`/`obj_peek`/`part_peek` 全是 OBJ 入口）。OBJ 格式里没有 `joints` / `weights` / `animations`——绑定验收的核心恰好在这三样里。真正省事的解法不是换 OBJ，是**从 `.blend` 现场重导 GLB**：实测 17.3s，出 3.3MB，结构闸 PASS，骨架 73 根、动画 5 条、`JOINTS_0`/`WEIGHTS_0` 全在。
> 服役：现役
> 来源：用户「那用 obj 不就行了？」；`glb_export` 重导 + GLB JSON chunk 直读
> 状态：已落地（`run.py relink`）

## 一、三层文件，各验一段

| 文件 | 盘上有多少 | 能验什么 | 验不了什么 |
| --- | --- | --- | --- |
| `.obj`（`rigcheck-assets/**/智能网格`） | 99 个 | 焊接三数、非流形、绕向、χ、UV 岛/面积、逐件对比 | 骨、权重、动画、材质贴图完整性 |
| `.blend`（`rigcheck-dist/**`） | 40 个 | 骨在不在皮里、权重纯度、cover/solid、限位、步态、逐帧形变 | 「导出后还剩多少」（那要看产物） |
| `.glb`（`rigcheck-dist/**`） | 4 个（账上要 22 个） | skin/joints/weights、animations、材质与贴图、导出后蒙皮是否完好 | — |

`OBJ` 是纯静态网格（`v` / `vt` / `vn` / `f` + 材质库引用），**格式层面就不存在** `JOINTS_0` / `WEIGHTS_0` / `skins` / `animations` 这些字段。所以：

- 「模型本身坏没坏」→ OBJ 够用，且这是现在的标准入口。
- 「绑得对不对、动得动不动」→ OBJ 给不了，必须 `.blend` 或 `.glb`。
- 「导出的成品有没有丢蒙皮/丢动画」→ 只有 GLB 能答，因为验证对象就是导出产物。

## 二、实测：从 .blend 重导 GLB 完全可行

```
run.py glb_export "…/congyu_sym_animated.blend" --out /tmp/congyu_rebuilt.glb
  [glb/glb_export.py]  17.3s  exit=0
  [glb-export] 完成：/tmp/congyu_rebuilt.glb（台账未动）

run.py gate /tmp/congyu_rebuilt.glb
  结构闸门 PASS：PASS 1 / FAIL 0
```

直读新 GLB 的 JSON chunk：

| 项 | 重导件 | 旧 `congyu_walk.glb` |
| --- | --- | --- |
| nodes | 75 | 75 |
| skins / joints | 1 / 73 | 1 / 73 |
| animations | 5 | 6 |
| materials / images | 1 / 1 | 1 / 1 |
| 蒙皮属性 | `JOINTS_0` `WEIGHTS_0` | 同 |

结论：**GLB 不需要回填，`.blend` 在就能重建**，且骨架、权重、动画全随行（动画 5 对 6 的差是 `walkik` 的 action 就少一条，不是导出丢的）。

## 三、`run.py relink`：报和动分开

```
run.py relink            # 只报（恒 0）
run.py relink --strict   # 有「无源」项时 rc=1
run.py relink --write    # 真重导（仍不改 asset.json）
```

本机现状：

```
共 18 处 glb 缺失：可重导 12 / 无源 6
```

可重导 12 处（丛雨、茉子、芳乃、小春、芦花、莲等，`.blend` 都在）。无源 6 处全是「生成源（混元 3.0）」的 v1 件 + 两个独角兽——它们的 `.blend` 也缺，只能从生成端重取。

**为什么 `--write` 不自动改账**：重导出来的 GLB 是「现在的 `.blend` 导出的」，与账上记的 `glb_sha` 不是同一个文件。要不要把账改成新 sha，等于承认「以当前 blend 为准」，这是人的决定，脚本只给数据。

## 四、所以回答那句问

用 OBJ 能验的部分，本来就在用 OBJ；OBJ 验不了的部分，正是这次缺 GLB 丢掉的（蒙皮与动画）。省事的正确做法是 `.blend` 重导，不是格式降级。

## 下一步

- `--write` 跑一轮 12 处重导，把新 sha 汇总成一张表交人确认，再决定是否写账。
- `validate_ledger` 增加「`files.glb` 不存在但 `files.blend` 存在」→ 提示 `run.py relink`（而不是笼统 rc=2）。
- 6 处「无源」需要生成端补件，属于 `rigcheck-assets` 那边的事。
