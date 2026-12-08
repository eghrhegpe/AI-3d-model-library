# motion_smoke 证据加「同件指纹」：U3 准入不再认旧 ran（2026-12-08）

> 一句话：账里早有 `blend`/`blend_sha`，但 `motion_smoke_ok()` 只读 `ran/g6/g8`——重刷权重后旧的 `ran=true` 照过 U3。本轮把「按证据自己记的那条 blend 路径复算 sha12」接进唯一判据：指纹不一致 / 缺指纹 / 件丢失，一律不放行。
> 服役：现役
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
