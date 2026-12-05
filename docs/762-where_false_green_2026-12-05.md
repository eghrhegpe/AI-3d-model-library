# 762 · `where` 的假全绿：约束骨上 0.00% 与权重口径复现（2026-12-05）

> 一句话：Blender **在盘但不在 PATH**（`/home/user/opt/blender-5.2.5-linux-x64/blender`，`RIGCHECK_BLENDER` 指过去即可）。用它一跑就照出 `run.py where` 的假全绿：Rigify 结构的 DEF 骨挂着 `Copy Transforms` + `Stretch To`，写 `rotation_euler` 被约束当场覆盖，网格一动不动，脚本却打印 `>gate=0 (0.00%)`。已加 `BONE_BLOCKED` 判死（退出码 3）+ `--pure-weights` 权重口径；后者把 8 件台账的峰值 **6/8 逐位复现**，剩 2 件在盘**只有 asset.json + 说明.md**，无几何可量。
> 服役：现役
> 来源：本机实跑（Blender 5.2.5 LTS）+ 8 件 `asset.json` 的 `deform_probe.peak`
> 状态：12-05 建

## 一、假全绿是怎么来的

小春 obj-8K 重绑件：

```bash
$ blender -b bind_koharu_obj8k.blend --python worst_edges.py -- --bone DEF-spine --axis Z --deg 45
ASSET Rig height=1.000m gate=9.0mm meshes=['body']
EDGES total=77081  >gate(9.0mm)=0 (0.00%)  >2×gate=0  判据=|Δ|（含压缩）
  d=   +0.00mm  |d|=0.00  ... gA=DEF-breast.L gB=DEF-spine.003
```

看起来「这条骨摆了 45° 也没撕」——实际是**骨根本没摆**：

```
DEF-spine 约束 = Copy Transforms(COPY_TRANSFORMS) + Stretch To(STRETCH_TO)
骨矩阵最大变化 = 0.0e+00（旋转被约束覆盖）
```

`probe_deform.py` 早就防了这一手（`pose_moved` + `blocked` 计数，`poses_blocked` 单独记、不算通过）；`worst_edges.py` 没有，于是「摆不动」被读成「没超线」。这正是 759 里那类「裸 PASS」——只不过这次裸在工具层，不在显示层。

## 二、改了什么

| 位置 | 改前 | 改后 |
|---|---|---|
| `worst_edges.py` 摆姿后 | 直接量 | 先比骨矩阵：`|Δ| < 1e-5` → `BONE_BLOCKED <骨> <轴><度>：姿态被约束接管（列出约束）`，退出码 **3**，不打印任何 `d=` 行 |
| `worst_edges.py --out` | 只有读数 | 追加 `blocked_by_constraints` / `constraints`（约束类型列表） |
| `worst_edges.py` 新开关 | 无 | `--pure-weights`：静音整条骨架的约束，只让「骨 × 权重」生效，打印 `CONSTRAINTS_MUTED 静音 N 条约束：读数=权重口径（非交付姿态，跨文件不可直接比）` |
| `run.py where` | 静默返回 0 | 退出码 3 透传（`min(rc,1) if rc<2 else rc`） |

为什么加开关而不是只判死：今天**在盘的 8 件交付件全部**是这个结构（丛雨 25 根 DEF 骨全 blocked），只判死等于 `where` 对交付件彻底不可用；`--pure-weights` 把它变成「量权重本身」的可用通道。

## 三、权重口径复现台账（8 件全跑）

命令：`where --bone <peak_bone> --axis <peak_axis> --deg <peak_deg> --pure-weights`，读 `|d|` 最大值。

| 资产 | 台账 peak | 复现 | 超线边 | 判定 |
|---|---|---|---|---|
| 千恋万花-丛雨 | 95.35mm | **95.35** | 988 | 逐位一致 |
| 千恋万花-常陆茉子 | 269.38mm | **269.38** | 957 | 逐位一致 |
| 千恋万花-朝武芳乃 | 139.31mm | **139.31** | 479 | 逐位一致 |
| 千恋万花-鞍马小春 | 124.68mm | **124.68** | 2,618 | 逐位一致 |
| 千恋万花-马庭芦花 | 207.61mm | **207.61** | 963 | 逐位一致 |
| 永不枯萎的世界与终焉之花-莲 | 268.47mm | **268.47** | 629 | 逐位一致 |
| 战舰少女-独角兽 | 107.18mm | — | — | **目录里只有 asset.json + 说明.md** |
| 碧蓝航线-独角兽 | 83.38mm | — | — | **目录里只有 asset.json + 说明.md** |

6/8 逐位一致 ⇒ 权重没漂、台账峰值是真的、gate 也没算错。**读数是真的，只有「测量路径」今天走不通了**（约束接管），而 `where` 恰好在走不通时给了一个 0。

后两件更硬：`asset.json` 写 `stage=S4`、`deliverable_lost=2026-12-04`，`files.blend` 指向的路径**不存在**，目录下只剩台账与说明。`run.py status` 仍按台账把它们算在「8 件交付件」里——**两件的缺陷率（276/438、204/438）是从已不存在的文件里量出来的**。

## 四、别把两个口径混着比

同一根骨、同一角度：

- Blender 权重口径（`where --pure-weights`，DEF-spine Z-45，小春）：**60.6mm**
- GLB 直读口径（`forensics`，DEF-spine Z-45，同一件）：**298.0mm**

差 5 倍不是谁算错，是**轴不同源**：Blender 骨的 X/Y/Z 是骨局部轴（Y 沿骨长），glTF 的是节点局部轴（导出时做过 Y-up 与骨轴转换）。所以：

- 同一文件内逐骨逐轴比较 —— 可以；
- 跨 .blend / .glb 比「DEF-spine Z 45」—— **不行**，除非先做轴映射；
- 两个口径的**共性是「哪两端、什么权重、是不是同壳」**，这也是 `forensics` 只报身份不报闸门的原因。

## 五、控制骨口径：把「摆不动」变成「按设计摆」

`--via-controls` 做三件事：

1. **命名映射**：`DEF-upper_arm.L` → `upper_arm_fk.L`（去 `DEF-/ORG-/MCH-` 前缀加 `_fk`），带序号的 `DEF-spine.001` → `spine_fk.001`；命中不了就沿 `Copy Transforms` 的 `subtarget` 上溯，最后一档才回退到本骨。
2. **切模式**：Rigify 的 `IK_FK` 属性今天在盘的件是 `0.0`（IK 模式）——FK 控制骨被断开，摆它整套不动。该模式会自动切到 `1.0` 并打印 `IK_FK→1.0（N 个开关）`，`doc["ik_fk_switched"]` 留痕。
3. **验位移**：摆完必须看到目标 DEF 骨真的动了（`>1e-5`）才量；一个都不动就 `NO_CONTROL_MOVES` 退出 3，不给数。

三口径对照（同一件、同一骨、同一角度）：

| 件 | 骨 | 直接摆 DEF | 纯权重 | 控制骨 |
|---|---|---|---|---|
| 丛雨 | DEF-upper_arm.L X-45 | BLOCKED | 95.35mm / 988 边 | **95.35mm / 989 边** |
| 丛雨 | DEF-thigh.L X-45 | BLOCKED | 35.67mm / 151 边 | **35.67mm / 151 边** |
| 丛雨 | DEF-spine X-45 | BLOCKED | 59.77mm / 1,034 边 | **51.62mm / 578 边** |
| 小春 | DEF-upper_arm.L X-45 | BLOCKED | 90.62mm / 109 边 | **90.62mm / 109 边** |
| 小春 | DEF-spine Z45 | BLOCKED | 290.96mm / 3,455 边 | **50.60mm / 1,330 边** |

四肢段两个口径**逐位一致**——说明姿态路径没被粗暴放大，权重读数可信。脊柱段纯权重明显更大（丛雨 1.2×、小春 **5.7×**），原因是**轴不同源**：纯权重是绕 DEF 骨自身轴硬拧 45°，控制骨是绕 FK 控制骨的轴转，脊柱这种「大角度扭转 + 拉伸」的骨两者差得最远。

所以「56.1% 超线」里有一块是**轴比真实动作狠**，不全是权重坏。交付口径读数应该用 `--via-controls`；`--pure-weights` 只在控制骨缺失/命名不符时兜底，且报告里必须写明口径。

## 六、复现

```bash
export RIGCHECK_BLENDER=/home/user/opt/blender-5.2.5-linux-x64/blender
cd _rigcheck

# 会判死（退出码 3）
python3 run.py where --blend "../rigcheck-dist/千恋万花-丛雨/和服/绑定工作区（tripo-p2.0）/congyu_sym_animated.blend" \
  --bone DEF-upper_arm.L --axis X --deg -45

# 交付口径（摆控制骨，必要时自动切 IK_FK=1）
python3 run.py where --blend "../rigcheck-dist/千恋万花-丛雨/和服/绑定工作区（tripo-p2.0）/congyu_sym_animated.blend" \
  --bone DEF-upper_arm.L --axis X --deg -45 --via-controls

# 权重口径（复现台账 95.35mm）
python3 run.py where --blend "../rigcheck-dist/千恋万花-丛雨/和服/绑定工作区（tripo-p2.0）/congyu_sym_animated.blend" \
  --bone DEF-upper_arm.L --axis X --deg -45 --pure-weights
```

`run.py where` 已透传 `--pure-weights`（`cmd_where` 与子命令同步加），上面两条命令都能直接用。

## 七、边界与下一步

- `--pure-weights` 改的是**进程内**状态（静音约束），不写回 .blend；但同一进程内多次调用不会恢复，脚本一次性使用没问题。
- 没做「摆控制骨」路径：真正的交付姿态应该摆 `upper_arm_fk.L` 这类控制骨，让 Copy Transforms 把动作传下去。那需要 DEF→控制骨的映射表，比静音约束更接近真实，但工作量大，且 8 件的控制骨命名不统一。
- `probe_deform` 的 `poses_blocked` 已经在记，但 `asset.json` 只固化 `poses_run=438 / blocked=0` 的旧态；今天重跑会得到 `run=0 / blocked=150`。**台账与在盘文件不同源**这件事，需要一次全量重测才能销账——重测前先决定用哪个口径（控制骨 / 纯权重）。
- 两件零载荷资产（战舰独角兽 / 碧蓝独角兽）应从「8 件交付件」口径里摘出来单列，否则 56.1% 的分母里永远有 480 个姿态是量不到实物的。
