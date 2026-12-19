# docs/818 — 技能卡写的流程，执行层兑现了几成

2026-12-06 · 关联 `docs/817`（阶段单源）、`docs/792`（SOP）、`docs/1022`（工具对账）

> 一句话：把 `rig-binding` 的 9 份卡逐条对上代码，**命令全都在、判词缺 3 个、U1 四件事只有 1 件能落账、deliver 根本不看拆件**。所以"照着卡做"会在三个地方静默断掉。
> 服役：证据
> 来源：用户「继续阅读技能预期流程与当前项目的实际落差」
> 状态：12-12 接线（落差 2/3 已接入 `glb_gate`）

## 一、先立一把尺

新加 `python3 _rigcheck/run.py skillxref`，只报不改判，四查：

| # | 查什么 | 依据 |
| --- | --- | --- |
| ① | 卡里 `run.py <子命令>` 在 parser 里存不存在 | `run.py` 源码 `sub.add_parser(...)` |
| ② | `status_scan._verdict` 的每个 return，`s6-verify.md` 是否收录 | 函数体正则 |
| ③ | 卡里出现 `checks.<名>`，`tools/asset/manifest.py` 有没有 `--<名>` 生产者 | `manifest` 的 add_argument |
| ④ | `deliver` 链（`DELIVER_CHAIN`）含不含拆件闸 | `rigcheck_tools.DELIVER_CHAIN` |

配套 `tests/test_skillxref.py` 5 项，把**当前缺口**写成快照：缺口少一条就红，逼着回来改文档。

## 二、实测结果（跑完的原始输出）

```
① 卡里引用但 parser 没有的子命令：无
② status 会产但 s6-verify 未收录的判词：NOT_DELIVERED / S3_PASS_WITH_LIMITS / SPLIT_PARTIAL（已补）
③ checks 无写入者：split；U1 跑完无处落账：splitgate / rigfit / texprobe
④ deliver 链 = gate/deform/anim，不含拆件闸
```

### 落差 1：U1 是四件事，只有一件能落账

卡里说 `splitgate` 要 `--json` 落报告再 `manifest` 登记。实际：

- `splitgate` 没有 `--json`，也不写 `reports/split/`
- `manifest` 的 24 个参数里没有 `--splitgate` / `--rigfit` / `--texprobe`
- `rigfit`、`texprobe` 同理，跑完只在终端留一行

结果：U1 第 2/3/4 步**在账本上不存在**。下一轮谁来看，只能看到 `checks.g1gate`。

### 落差 2：拆件 FAIL 也照交，账本却写 PASS

`deliver` 链 = `gate → deform → anim`（加一个 `check_bind`），**没有 split**。
`grep split` 在 `cmd_deliver` 里只命中 2 次，且不参与判定。

而首屏的 `SPLIT_BLOCKED` 读的是 `_rigcheck/reports/split/<资产>.json`，那是 12-05 23:55 的四份旧读数（`tool_rev=2`），**没有任何命令会刷新它们**。

现场对照（今天 12-06）：

| 资产 | 账上 verdict | 首屏判定 | 今天复跑 splitgate |
| --- | --- | --- | --- |
| 莲 | `PASS_WITH_LIMITS` | `SPLIT_BLOCKED` | `SPLIT_FAIL`（105 件 / 材质 2 / G3 G4 G5） |

所以"拆件 FAIL 已交付"不是误判，是**闸门没接在交付链上**。首屏那 4 个 `SPLIT_BLOCKED` 是旧文件刚好蒙对的。

### 落差 3：素材件被算成"已交付未测形变"

`bind="-"` 的 5 件（蕾娜/所长/百可花/静羽/…）`_verdict` 走不到 `NOT_DELIVERED`——它们有 `asset.json` 也有 `status`，于是落到 `PASS_NO_DEFORM`。
按 s6 表，`PASS_NO_DEFORM` 的意思是"已交付但形变没测"，读起来像缺陷，实际是**分类问题**：这些件压根没进绑定线。

### 落差 4：判词表缺三个

`NOT_DELIVERED`、`S3_PASS_WITH_LIMITS`、`SPLIT_PARTIAL`（旧 `split_audit` 口径）都不在 s6 表里。已补，并注明 `SPLIT_PARTIAL` 只来自旧读数。

### 落差 5：卡里点名的脚本有两个不在工具仓

| 卡里写 | 实际 |
| --- | --- |
| `stageA_place.py`（u2-bind-core 手写摆位） | 资产工作目录里的一次性脚本，`_rigcheck/` 没有；照抄路径找不到（docs/1022 已豁免检查） |
| `../../../../docs/791` | SKILL.md 原来写 `../../../`，少一级，链接是死链 |

## 三、还验证过的一件：不是所有"旧读数"都错

莲那 4 份 12-05 的 `SPLIT_FAIL`，今天复跑仍是 `SPLIT_FAIL`。所以它们是**过期的文件、正确的结论**。
不要因为"文件旧"就把它们当噪声删掉——删了首屏就从 `SPLIT_BLOCKED` 变成 `SPLIT_UNKNOWN`，同样不是过。

## 四、为什么不顺手把闸接上

接上 `splitgate → checks → deliver` 会让 4 件已交付资产当场变红，属于**改变交付口径**，不是修文档。
而且真正要先定的是：`splitgate` 的 `SPLIT_FAIL` 到底该拦交付，还是只该拦"标记为可交付"？
这需要账本里 `verdict` 与 `checks.split` 的优先级规则，是一次设计决定，留给人拍板。

现在的状态是：**落差可机检、卡上有如实说明、缺口锁在快照测试里**。

## 五、下一步（按代价排）

1. 给 `splitgate` 加 `--json`（默认 `reports/split/<资产>.json`）+ `manifest --splitgate`，让第 3 步能落账。**只写不拦**，先看四件会不会自己翻绿。
2. `texprobe` 同理（它的判词 `OK/MISSING` 只有两态，接起来最便宜）。
3. `rigfit` 只报不拦，可以先接成 `checks.rigfit` 信息位。
4. 等 1–3 稳定后再决定 deliver 是否拦 split——那时候有数据支撑。
5. `_verdict` 加一条：`bind in ("-", "na")` → `NOT_DELIVERED`，别让素材件占着 `PASS_NO_DEFORM`。

## 六、接线完成（2026-12-12）

按建议 A 接进 `glb_gate`：

- **落差 2（拆件 FAIL 照交）**：`glb_gate.gate()` 新增 `_split_verdict_for()`——按 `rigcheck-dist/<资产>/...`
  反推资产名，读 `reports/split/<资产>.json`；判 `SPLIT_FAIL / SPLIT_FAIL_REGEN / MONOLITH`
  则直接 `FAIL`（code=`SPLIT_NOT_ACCEPTED`）。**没有读数不判**（未知不编红）。
- **落差 3（素材件误判已交付未测形变）**：无 skin 的件现在写 `rec["skinned"]=False` +
  `INFO ASSET_NOT_DELIVERED`，与 status 层的 `STAGE_UNKNOWN`/`NOT_DELIVERED` 对得上。

测试：`tests/test_glb_gate_split_gap.py` 7 项锁住（FAIL 拦 / PASS 不拦 / 无报告不拦 / 素材件可辨）。

上线即测出的一个副作用（12-12）：莲的交付目录里 v22–v24 共 7 个历史 glb，
逐件判 split 会把同一条 `SPLIT_FAIL_REGEN` 报 8 次，真信号被淹。已加规则：
**split 是资产级结论，只在最高版本（无更高 -vN）的件上计 FAIL，历史版本记 `INFO SPLIT_HISTORICAL`**。
版本号识别覆盖 `莲-v22.glb` 与 `绑定基线v22.glb`（中文直连）两种写法，`serv/rev` 不误抓。
实测：19 个 GLB 从 19 FAIL 收敛到 3 FAIL（只剩 v24 的三个变体）。

尚未做（留作后续）：把 `splitgate --json` 落盘到 `reports/split/` 让 12-05 那 4 份旧读数能刷新
（818 §五 第 1 步，属写盘动作、需单独跑）。

## 七、性能与作用域实测（2026-12-12）

**性能：不是瓶颈。** 19 个 glb 的 split 检查合计 0.024s（读 json + 版本判定），完整 gate 1.08s，
大头是解析 glb 二进制。`rigcheck-dist` 目录扫描 2.55s（三次 2.54/2.56/2.62），全树 `--all` 43s
来自非交付区的大文件，与 split 无关。

**作用域：正确。** 三档实测：

| 扫描 | 结果 |
|---|---|
| `rigcheck-dist`（目录模式） | 19 件全 delivery / counted；16 WARN + 3 FAIL，split 只在最高版 |
| `rigcheck-assets`（素材区） | 30 件全 source / counted=False；**0 条 SPLIT_NOT_ACCEPTED**（路径不含 rigcheck-dist，split 自动跳过） |
| `. --all`（全树） | 60 件 5 FAIL：3 条 split（交付件）+ 1 条 PARSE（测试桩）+ 1 条 TWIST_FED（素材区既有） |

即：split 判定天然只作用于交付区，素材件不会被它误伤；`--all` 的真实全树判定也不受影响。
