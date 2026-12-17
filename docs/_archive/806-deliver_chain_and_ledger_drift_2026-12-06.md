# docs/806 — deliver 整链首跑：链没崩，但「交付账」和「盘上文件」几乎全脱节

2026-12-06 · 关联 `docs/805`（`--python-exit-code`）、`docs/801`（rc=2 收口）

> 一句话：`run.py deliver` 四步（gate / 形变 / 动作 / manifest）在丛雨上跑通并写出 `PASS_WITH_LIMITS`，`--python-exit-code 2` 没有误伤；但顺带查出更硬的事——**14 个资产里 12 个的 `asset.json` 指向的 GLB 在本机根本不存在**（全仓 35 个 GLB 无一与账匹配）。
> 服役：证据
> 状态：已落地（含 rc=2 收口）；账盘脱节待决策
> 来源：`run.py deliver` 真跑 + 全资产指针体检
> 状态：已落地（含 rc=2 收口）；账盘脱节待决策

## 一、deliver 整链（真跑）

```
run.py deliver --asset ch_congyu \
  --blend …/animfix/congyu_walkik.blend \
  --glb   …/animfix/congyu_walk.glb \
  --out   /tmp/deliver_test/asset.json
```

四步全走到：

| 步 | 脚本 | 结果 |
| --- | --- | --- |
| 形变闸 | 内置 | 逐骨 over/2x 计数（`DEF-upper_arm.L X-45° max=95.35mm >gate=1073`） |
| 自带动作 | `glb/glb_probe.py` 4.1s | 6 个 action 逐帧，`afraid_retarget` worst 97.99mm / over_gate 700 |
| 报告 | — | `reports/legacy/ch_congyu_anim.json` |
| 固化 | `manifest` 0.2s | `PASS_WITH_LIMITS ch_congyu → /tmp/deliver_test/asset.json` |

两点确认：

- **`--python-exit-code 2` 不误伤整链**——没有哪个步骤靠「崩了继续」。
- 读数异常（97mm）不是链的问题：`.glb` 是旧的 `congyu_walk`，`.blend` 是改过骨架的 `walkik`，两者本来就不同步。这正是下一节要说的病。

## 二、交付账 vs 盘：22 处指针不存在

扫全部 `rigcheck-dist/*/asset.json` 的 `files.blend` / `files.glb` / `files.outfits.*`：

| 资产 | bind | 账上缺失 |
| --- | --- | --- |
| 千恋万花-丛雨 | ok | 3（主 glb + 制服 glb + 刀服 glb） |
| 千恋万花-常陆茉子 | ok | 3 |
| 千恋万花-朝武芳乃 | ok | 3 |
| 千恋万花-鞍马小春 | ok | 1 |
| 千恋万花-马庭芦花 | ok | 1 |
| 战舰少女-独角兽 | ok | 2（blend + glb） |
| 碧蓝航线-独角兽 | ok | 2（blend + glb） |
| 蕾娜 / 所长 / 莲 / 百可花 / 静羽 | - | 各 1（生成源 glb） |

**没有一件是全的。** 全仓 `find -name "*.glb"` 只有 35 个，且 `congyu_sym_animated.glb`、`luhua_sym_animated.glb`、`unicorn_tripo_animated.glb` 全仓搜索均为 0 命中。

`rigcheck-dist` 的 git 里 `git ls-files | grep '\.glb$'` = **0**，`git status` 无 `D` 删除项——说明 **GLB 从来没进过版本库**，账上的 `glb_sha` / `glb_mb` 是当时本地文件还在时记下的，文件后来没同步回来（或只在别的机器/网盘上）。

## 三、这意味着什么

1. **本机无法复核任何一件「已交付 GLB」**。`deliver` 第一步就 `× 找不到 …glb`，`glb_probe` 那些"交付数字只认 GLB"的判据全部无从跑起。
2. **账看起来是绿的，但那是历史绿**。`PASS_WITH_LIMITS` 与 `glb_sha` 都在账里，读账的人不会知道文件已经不在了。
3. 这不是「仓库坏了」，是**账与盘没有一致性检查**。`validate_ledger` 只校验字段形状，不校验 `files.*` 是否存在。

## 四、顺带收口：`SystemExit(字符串)` → rc=1

`deliver` 缺 glb 原来报 `rc=1`（`raise SystemExit(f"找不到 {f}")`，字符串构造的退出码是 1），与「跑了但没过」同码。`run.py` 内同类写法共 **23 处**（全是「找不到 / 用法错 / 缺参」），统一改走 `_die(msg)`：

```python
def _die(msg: str):
    print(f"× {msg}")
    raise SystemExit(2)
```

实测同一命令：改前 `rc=1`、改后 `rc=2`。`tests/test_die.py` 三项钉住（`_die` 报 2、源码里不许再出现 `raise SystemExit("…")`、deliver 端到端）。

**没动的**：其余脚本里的 `SystemExit(字符串)` 仍有 128 处（`anim_*` / `critique_*` 等），它们同样退 1。批量改会横跨另一会话正在编辑的文件，留作下一轮按「用法类 / 输入类」分桶处理。

## 五、下一步（需要决策）

- **A. 回填**：从网盘或其他机器把 22 个 GLB 拷回原路径，账即刻恢复可复核。成本取决于文件还在不在。
- **B. 降级记账**：给 `asset.json` 加 `files.glb_missing: true`（或 `delivered: "historical"`），并在 `status` / `task` 页把这类资产标成「账存盘缺」，禁止再当交付绿读。
- **C. 加一致性检查**：`validate_ledger` 增加 `files.*` 存在性校验（缺就给 rc=2 拒写，和 `--gate` 那条同款）。这条不管 A/B 选哪个都该做。

我倾向 **C 先做**（成本最低、立刻止住继续写假绿账），A/B 看用户手上还有没有那些文件。
