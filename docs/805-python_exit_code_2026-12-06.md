# docs/805 — `--python-exit-code 2`：让「Blender 崩了但 exit 0」不再假绿

2026-12-06 · 关联 `docs/804`（raw 首跑的发现）

> 一句话：Blender 用 `--python` 跑脚本时，脚本抛未捕获异常、进程照样 `exit=0`——这是「脚本崩了但 rc 说没事」这类假绿的总源头。在 `run_blender` 统一加 `--python-exit-code 2` 之后，崩就报 2；脚本自己 `sys.exit(1)` 表判定失败的不受影响。三条重链实测未误伤。
> 服役：现役
> 来源：`run.py raw bone_extent` 空场景 IndexError 却 `exit=0`；控制/步态/限位三链实测
> 状态：已落地

## 问题长什么样

第一次跑 `run.py raw bone_extent`（没给 `--blend`）：

```
  [bone_extent]   4.7s  exit=0
    注意： IndexError: list index out of range
    注意： Error: script failed, file: '…/bone_extent.py', exiting.
```

打印一整套 traceback，退出码是 0。`run.py` 判绿，说明这条链路「通过」了。

同类问题的历史补丁是逐个改：把 `SystemExit("字符串")` 改成 `rc=2`（`fbx_to_obj` / `glb_texture_peek` / `glb_uv_peek` / `part_peek` 五处，`docs/801`）。
那只治「脚本主动抛 `SystemExit`」，治不了「脚本自己写崩」——`arms[0]` 越界、`KeyError`、`None` 取属性，
这些走的是解释器异常路径，Blender 吞掉之后照常退 0。

## 修法

`run_blender()` 拼命令时统一插 `--python-exit-code 2`（Blender 2.8+ 的官方参数）：

```
blender -b x.blend --python-exit-code 2 --python _rigcheck/‹脚本›.py -- args
```

- 未捕获异常 → 进程 `exit=2`，`run.py` 的「rc∉(0,1) 打 stderr 尾部」通道立刻生效。
- 脚本自己 `sys.exit(1)`（表判定失败）→ 仍是 1，语义不变。
- 脚本正常 → 0。

一个参数覆盖全部 Blender 族（`runner=blender_file` 与 `blender_script`），不用逐个脚本加守卫。

## 三个连环坑（写下来免得再撞）

1. **`-b` 后面必须紧跟场景文件**。写成 `blender -b --python-exit-code 2 x.blend --python …`
   Blender 认不出中间那个文件，**静默起空场景**——于是脚本在空场景里崩，看起来像「脚本坏了」。
2. **`argparse.REMAINDER` 会吞掉 `--blend`**。raw 初版用 REMAINDER 收透传参数，
   `raw bone_extent --blend X -- --all` 里 `--blend X` 被整段吞进 rest，`blend` 恒为 `None`，
   又是空场景。改手写切参（`cmd_raw_cli`）。
3. 上面两个的表现和 1 完全一样（IndexError + 空场景），**根因却不同**。查的时候先打印实际 cmd，
   不要凭「参数写了」推断「Blender 收到了」。

## 真链实测（不误伤）

丛雨 `congyu_walkik.blend`，`RIGCHECK_BLENDER` 指向 5.2.5：

| 链 | 耗时 | 结果 | 读数 |
| --- | --- | --- | --- |
| `run.py controls --deg 20` | 10.3s | exit=0 | 骨 73（可控 19 / 不可控 54），姿态 106 失败 66（62%） |
| `run.py walkgen` | 20.6s | exit=0 | 支撑行程 L 45.6 / R 195.9mm，速度 CV 0%，脚 z 两脚 [54,114] |
| `run.py limits` | 约 1min | exit=0 | `walk_cycle` WRONG_PHASE、`walk_cycle_v2` OK、其余 FROZEN |

三条都是平时就在跑的重链，读数与既往结论一致（62% 失败、`walk_cycle` 相位错、v2 正常），
没有因为退出码变严而翻红。

## 边界与未验证

- **只拦未捕获异常**。脚本里 `except Exception: pass` 吞掉的错，这个参数管不了——
  那是 `toollint/silent-broad-except`（存量 47）的活。
- **`deliver` 整链没跑**。它串 8 件资产、约十几分钟；`--python-exit-code` 对它同样生效，
  但「全链有没有靠崩了继续的隐式依赖」要真跑一次才知道。留作下一步。
- **VRM 导出路径没测**（`run.py vrm`），它走的是独立 Blender 入口。

## 下一步

- 挑一件资产真跑 `run.py deliver`，把「全链无隐式依赖」坐实或抓出红点。
- `status` 页脚把「有台账没 parser」与「blender 族统一 exit-code 覆盖」各报一行。
