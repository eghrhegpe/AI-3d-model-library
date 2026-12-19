# motion_smoke 证据加「同件指纹」：U3 准入不再认旧 ran（2026-12-08）

> 一句话：账里早有 `blend`/`blend_sha`，但 `motion_smoke_ok()` 只读 `ran/g6/g8`——重刷权重后旧的 `ran=true` 照过 U3。本轮把「按证据自己记的那条 blend 路径复算 sha12」接进唯一判据：指纹不一致 / 缺指纹 / 件丢失，一律不放行。
> 服役：证据
> 来源：2026-12-08 用户「T1 烟测前置 … `rig_task` 不比对指纹，重刷权重后旧 `ran` 仍放行」
> 状态：已落地（`rigcheck_util.motion_smoke_ok(checks, root)` + `rig_task.card(root=)`；`test_bind_gate` 41 项、新增 `test_rig_task` 10 项；芳乃账内证据复算一致，无追溯降级）

## 一、问题

T1 的准入链是「`checks.bindgate.motion_smoke.ran` → 允许 U3」，但 1109 补上的 `blend_sha` 写了**没人读**——这正是本仓老坑「单一事实源定义了却没被消费」：结构绿（字段在）≠ 内容对（判据用了它）。

复现路径（任意 U2 绑权件）：

1. `run.py bindgate --blend X.blend --clip-check 1 --json … --register asset.json` → 账里 `motion_smoke.ran=true` + `blend_sha=a1b2c3…`；
2. 重刷权重，**同一路径**写出新字节的 `X.blend`；
3. `run.py task` 只看 `ran` → 仍进 U3/U4 动作。

旧函数体只读三个字段（`git -C _rigcheck diff` 可复核），所以第 2 步之后没有任何东西会失效——烟测证明的是「某个历史时刻的绑定动起来没塌」，不是「现在这份绑定」。

## 二、判据（唯一入口仍是 `motion_smoke_ok`）

判词顺序与拒绝三档：

1. `motion_smoke.ran != true` → 「动作烟测未跑」；
2. `g6/g8` 任一 `FAIL*` → 「动作烟测 FAIL」（先于指纹，保持老判词可读）；
3. 指纹：取 **`checks.bindgate.blend` + `blend_sha`**（与 `--register` 同层同源），相对路径按 `root`（生产传仓根）解析，复算 `sha256(bytes)[:12]`：
   - 缺 `blend` 或缺 `blend_sha` → 拒（旧登记证不出对应哪一版，fail closed）；
   - 原路径文件不在 → 拒（**不回退搜同名件**，防止拿错身子放行）；
   - `sha` 不一致 → 拒，判词里直接给「须重跑 `bindgate --register`」。

为什么按「证据记的路径」而不是「取第一份 blend」：1109 §二 记过茉子有 9 份 blend。证据自带路径，判据跟随证据，不做目录扫描——多 blend 口径由此绕开，不需要先定「哪份算主件」的新规则。

## 三、实测

| 项 | 读数 |
|---|---|
| `test_bind_gate` | **41 项通过**（原 32 项 + 烟测同件 9 项） |
| `test_rig_task`（新增） | **10 项通过**：同指纹放行 / 重刷后拦 / 缺 sha 拦 / 件丢失拦 / 相对路径解析 / 判词优先级 |
| `run.py stages --check` | 一致（U3 入口判词同步为「已跑 + 指纹一致」） |
| 芳乃现存证据 | 账内 `e82b9c21a0e5`，当前 `fangnai_sym_animated.blend` 复算同值 → **不追溯降级** |
| `run.py task --all` | 12 件阶段与 1109 快照一致（U1 4 / U2 绑骨 6 / U2 绑权 2 / U3 0） |

## 四、顺带修的两处「静默」

1. **测试自己不放行**：`test_bind_gate` 的收口 `if BAD: sys.exit(1)` 原本在 G7 段之后，T1 三条断言在它**下面**——旧版跑完打印「OK 32 项」就结束，T1 断言既不计数也不影响 rc。收口已移到文件末尾（41 项才真正计入）。
2. **`--register` 静默跳过**：旧逻辑在 rc∉{0,1}、缺 `--json`、读数文件没生成时什么都不做，下一轮会误以为「登记过」。现在三档各打一行 `REGISTER_REFUSE`，说明没落账的原因。

## 五、边界与代价

- **bytes sha 最保守**：同一工程仅重存也会换 sha（Blender 会写会话 UUID，1099 实测），代价是多跑一次烟测。选它是因为 `run.py task` 要秒级；几何摘要得开 bpy，等不起。口径：宁可重跑，不认旧读数。
- 反过来，bytes sha 也抓不到「文件没变但语义已变」的操作（比如从外部覆盖权重后重存成完全相同的字节）——概率极低，且那时 `bindgate` 本身就该重跑。
- 资产搬家导致证据路径失效 → 拒，而不是按 basename 全仓找；错误方向必须偏保守。
- 现存 12 件里只有芳乃有 `checks.bindgate` 块且带指纹；其余件没有旧 `ran`，因此这条规则不改变它们的阶段。

## 六、下一步

- T1 至此收口（1108 剩 T3 待积分、T5 已调研、T6 未开工）。
- 若烟测时长成为常态成本，再评估「同件几何摘要」替代 bytes sha（需 bpy，不进秒级 task card）。
- `postbind_suite` 的自动 `--register` 已覆盖主路径；手工跑 `bindgate` 的会话仍需自己带 `--register`，判词会明说缺证据。

## 七、第二轮补缝（2026-12-08，用户复核「rig_task 不比对指纹」）

`motion_smoke_ok` 本身没坏，坏在**调用点覆盖**和**路径口径**：

1. **调用点只服务「还没动作」的资产**：`card()` 把烟测检查挂在 `elif not rig.animations` 下。12 件里 8 件已有 `animations`（丛雨/茉子/芳乃/小春/芦花/两件独角兽/莲），重刷权重后卡片直接跳 S6，旧 `ran` 从未被读。最小复现：有动作 + 旧 ran + blend 改字节 → `stage=S6`，blocker 只有「glb 缺失」，而同一份 `checks` 单独调 `motion_smoke_ok` 返回 False。**文档上一轮「已闭环」的说法只对无动作件成立，此处更正。**
2. **指纹钉在记录路径上**：重绑输出到**新文件**时旧件字节没变、sha 依旧相等，照过。`motion_smoke_ok` 新增 `primary`（账主件 `files.blend`），先比「证据记的件 == 主件」再复算 sha。

三个落地细节（用户指定）：

- **归一化再比**：新增 `same_asset_file(a, b, root)`，相对路径同时按仓根与 `rigcheck-dist` 展开（`files.blend` 相对 `rigcheck-dist` 写、`register` 的 `blend` 相对仓根写），再 `Path.resolve()` 取交集；不直接 `!=`，否则绝对/相对写法会把一致的账误判陈旧。
- **降级即短路**：烟测移到 U2 通过后的公共位置，陈旧时走 `elif smoke_ran and not smoke_ok` 直接落 U2，后面的 U3/S6 分支不再执行——不会出现「U2 + glb 缺失」混合态。
- **空主件放行**：`primary` 为空（老账没写 `files.blend`）→ `same_asset_file` 返回 None，跳过这条比对，保持现状，不把无证据老账一锅端。

判词顺序（在原有三档之后）：

1. `ran` 假 → 「动作烟测未跑」；
2. `g6/g8` FAIL → 原判词不变（先于指纹）；
3. 记录 `blend`/`blend_sha` 缺失 → 拒；
4. `primary` 非空且归一化后不是同一份 → 拒（「记录的是 X，账主件是 Y（归一化后仍不是同一份）」）；
5. 件丢失 / sha 不一致 → 拒（原判词）。

### 实测

| 项 | 读数 |
|---|---|
| `test_bind_gate` | 41 项通过（未改动） |
| `test_rig_task` | **16 项通过**（原 10 + 新增 6）：有动作+重刷 → U2；降级不叠 glb 混合态；绝对 vs 相对同一份不降级；记录≠主件 → U2 且判词点明；`rigcheck-dist` 相对 vs 仓根相对归一化相等 |
| 12 件回归 | 与 HEAD 版 `card()` 逐件 diff：**NO_DIFF**（U1 4 / U2 绑骨 6 / U2 绑权 2 / U3 0） |
| 芳乃 | 唯一有证据件，`same_asset_file` 归一化后 `True`，sha `e82b9c21a0e5` 一致 → 不降级 |
| `toollint` | 仍 FAIL，均为存量/他文件（`baseline_store`、`shot_turnaround`、`split_head_body`、`build_head_crop*`、`tools/asset/manifest.py`）；本轮三文件无新增项 |
| `docs_lint` | 仍 1 条（`docs/README.md` 缺失），存量 |

### 仍未覆盖

- `files.blend` 指向的主件**本身**被就地重存（同路径换字节）仍靠 sha 拦；若重绑输出新件而账主件字段没跟着改，判词会拒——但它只能拒绝，不能替你决定「哪份算主件」，主件更新是 `deliver`/`manifest` 的活。
- 无 `checks.bindgate` 的老账（12 件里 11 件）保持原阶段，不做追溯降级；这些件要进 U3 仍必须先跑 `bindgate --register`（无动作件已如此，有动作件在 S6 前不强制）。

## 八、第三轮：把「读数归属」从烟测推广到全部准入证据（2026-12-08）

继续排查同一类洞（字段写了、消费端没读），又抓到三条，都跟「结构绿 ≠ 内容对」同源：

1. **整闸 verdict 没人读**：`motion_smoke_ok` 只看 `motion_smoke.g6/g8`。芳乃账上 `verdict=FAIL`、`g6/g8=OK` → 判据返回 `True`，等于把「U2b 绑权通过」偷换成「动作两项没红」。实测该件确实返回「G6 OK / G8 OK / sha e82b…」。
2. **GATE_REV 没人读**：`checks.bindgate.rev` 只在登记时写入，判据从 2→3→4 升过三次，旧 rev 的 PASS 仍被当现行结论；`RULE_SOURCES` 里也漏了 `bind_gate`，纯 Python 侧连「当前是第几版」都读不到。
3. **读数没有被测件归属**：`reports/split/*.json` 没有 `file`，`probe_deform` 报告其实一直写 `blend`，但 `manifest` 固化 `checks.deform_probe` 时把它丢了。于是读数按**资产名**索引——一件资产 9 份 blend、多套服装时，旧读数会被当成现在这份的判词。实测 4 件已交付资产被 REV 1 的整模读数钉在 U1，5 件被无归属的「坏姿态 37–72%」打回 U2。

### 口径与修法

- `motion_smoke_ok` 判词顺序：`ran` → `G6/G8` → **整闸 verdict** → **GATE_REV** → 件指纹（sha / 主件路径）。`RULE_SOURCES` 增 `bind_gate`、`split_gate`。
- 新增 `_reading_applies(rep, primary, root, rev_key, cur_rev)`：判据版本不同 / 没记被测件 / 被测件与账主件不同 → 读数不作数。`same_asset_file()` 归一化四种写法复用。
- 生产侧补归属：`split_gate.probe_blend`、`split_audit` 增 `file`（仓相对）与 `src_sha`（16 位）；`probe_deform` 增 `src_sha`；`manifest` 固化时把 `blend/src_sha` 带进 `checks.deform_probe`。
- **阶段口径校正**：U1 是**绑定前**准入。`rig_task` 只在 `rig.joints` 为空时用拆件读数卡 U1；已绑件把拆件读数降为「注意：仅追溯」，无归属的探针坏姿态数也降为「注意：不可归属，不作 U2 准入门槛」。
- `card()` 扫盘合并成一次遍历（原两次 `rglob`）：`task --all` 实测 **5.7s → 1.08s**。

### 实测

| 项 | 读数 |
|---|---|
| `test_bind_gate` | 41 项通过 |
| `test_rig_task` | **32 项通过**（原 21 + verdict/rev/拆件归属/探针归属/已绑件 11 项） |
| `test_split_audit` / `test_split_gate` / `test_manifest_selfcheck` / `test_ledger_metrics` | 12 / 16 / 34 / OK |
| 芳乃实跑 `split_audit`（bpy 5.3，headless 2.1s） | `file`、`src_sha=e82b9c21a0e5a279`、`gate_rev=3`、`verdict=SPLIT_FAIL_REGEN` |

12 件新快照（旧版是 U1 4 / U2 绑骨 6 / U2 绑权 2）：

| 阶段 | 件 |
|---|---|
| S6 交付 | 丛雨、茉子、小春、芦花、莲（5） |
| U2 绑权 | 芳乃（1，整闸 FAIL） |
| U2 绑骨 | 蕾娜、两件独角兽、所长、百可花、静羽（6） |

### 代价与边界

- 已绑件不再被历史拆件读数拦住：成品 blend 是**合并后的绑定件**，对成品再跑 `splitgate` 必然 `SPLIT_FAIL_REGEN`（芳乃实测如此）——拆件读数本来就该测**拆件源**（obj/glb），不该测成品。以后读数带 `src_sha`，这类错位能在消费侧直接识别。
- 旧读数（无 `blend/src_sha`）一律降为「注意」而不是硬拦，避免把无证据老账一锅端；要恢复硬门槛，先重跑对应探针。
- 尚未做：`probe_deform` 的 `tool_rev` 还没进 stale 判断（只做了归属）；`split` 读数缺 `gate_rev` 的按旧判据处理，已强制重跑。

## 九、第四轮：脚本层收口（2026-12-08）

同一轮排查里顺手处理四处脚本问题，都不改判词口径：

1. **大文件 sha 不再整块进内存**：`run.py` 登记与 `glb` 指纹对比、`motion_smoke_ok` 复算都还是 `read_bytes()`。`.blend/.glb` 上到 GB 级别就是一次内存尖峰；统一改 `rigcheck_util.sha256_of()`（分块 1MB，值不变）。
2. **`--register` 证据卫生**：读数落在 `/tmp` 时账里只剩 verdict，报告没了就查不回「哪条 G 红」（芳乃旧账就是 `/tmp/s3_fn/bindgate.json`）。现在仓外读数直接 `REGISTER_REFUSE`；同时把 `failed`（G1–G8 里红的代号）固化进 `checks.bindgate`，报告被清理也能读出未过项，判词从「绑权门禁 FAIL」变成「绑权门禁 FAIL（未过项 G1/G7）」。
3. **`rule_rev` 加缓存**：AST 读判据常量约 5ms/次，`task --all` 一件问两次；判据文件在一个进程里不会变，`lru_cache` 后 `task --all` 1.08s → **0.97s**。
4. **S6 也看最后一道**：有 `.glb` 不等于能出库。`glb_gate` FAIL 的件现在在「S6 交付」态亮红并给 `glbgate` 命令；原先只判「glb 缺失」。

实测：`test_bind_gate` **43 项**、`test_rig_task` **34 项**、`test_manifest_selfcheck` 34/34；12 件阶段不变（S6 5 / U2 绑权 1 / U2 绑骨 6）。toollint 各项计数与上一轮一致，无新增。边界：旧的 `/tmp` 登记不追溯，只对新登记生效。

## 十、复核五条边角（2026-12-08）

1. **缓存与测试**：`rule_rev` 不再按 key 裸缓存，改按 `(path, mtime_ns, size)` 缓存——判据文件被改，键就变，缓存自动失效；`test_rule_rev` 新增「写 fake 判据 → 再断言」用例，不依赖调用方记得 `cache_clear()`。
2. **旧账 `failed` 容错**：列表 / 字符串 / 缺失三态都处理；缺 `failed` 时判词退回「绑权门禁 FAIL」，不会渲染出「（未过项 ）」；字符串 `"G6"` 也不按字符拆成 `G/6`。两条断言在 `test_rig_task`。
3. **落点口径收紧**：新增 `is_reports_under(rel, sub)`，`--register` 只认 `reports/bindgate/` 与 `_rigcheck/reports/bindgate/`；`docs/`、`assets/`、`/tmp` 一律拒。6 条纯函数用例在 `test_bind_gate`（含 `bindgate2` 不算 `bindgate/` 的边界）。
4. **分块 sha 边界**：`sha256_of` 增加 `chunk_size` 参数；新增 `test_sha256_of` 8 项——空文件、恰好 1MB、1MB+1、块大小 1/7/4096/1MB 四种结果一致、`full=True` 等价、`short=12`、缺件返回 None。
5. **上轮三条回归用例在案**：`test_rig_task` 的 5b「有动作 + 重刷权重 → 仍降 U2」、5c「绝对 vs 相对同一份 → 不降级」、5d「记录路径 ≠ 账主件 → 降 U2」、5e「rigcheck-dist 相对 → 仓根相对 归一化相等」，均在 34+2 项内。
