# 133 · 试装两条片段，捞出 4 件「死动画」：常量动作闸门（2026-11-29）

**触发**：用户「试试看」。计划是拿芳乃试点，把 `_animlib` 里缺的 `agree` + `angry_01` 装进去，
验完再决定是否批量补 10 条。**试点本身成功了，但它顺手捅出一个更大的问题**：
芳乃现在交付的那个 `afraid` 动画，在 GLB 里是**死的**。

## 一、试点读数（一切正常）

`fangnai_sym_animated.blend` → 装 `agree`(97f) → 装 `angry_01`(85f) → 导出 GLB。
新增 `_rigcheck/animlib_export.py`（导出参数与 `redo_idlewalk` 逐字一致 + 强制 pack 贴图 +
只选网格/骨架）。逐帧形变（`anim_probe`，gate 9.0mm，身高 1.001m）：

| 动作 | 最坏 | 超线边 | 说明 |
|---|---|---|---|
| `afraid_retarget` | 19.44 mm | 61/74510 | 与 `131` 逐字相同（19.44） |
| `agree_retarget` | **19.79 mm** | 90 | 新装 |
| `angry_01_retarget` | **20.72 mm** | 93 | 新装 |
| `idle` | 1.41 mm | 0 | 不变 |
| `walk_cycle` | 5.49 mm | 0 | 不变 |

闸门：`PASS`（1 mesh / 73 joints / 5 动作 / anatomy OK）。19–20mm 是芳乃家族的已知极限
（`131` 的 afraid 同样是 19.44），**新增片段没有恶化任何既有读数**。

## 二、对账时发现的裂缝

拿同一份探针去量**原始交付 blend**（`s0.blend`，没装任何东西）：

```
ACTION afraid_retarget   worst=frame1 max=0.00mm   ← 一动不动
```

同一份文件、同一个动作，装片段前后一个 0.00mm 一个 19.44mm。差别只有
`animlib_apply` 顺手做的一件事：把全部 pose bone 的 `rotation_mode` 设成 `QUATERNION`。

再直接读**交付的 GLB**：

| 件 | 动作 | 通道 | 通道最大帧数 |
|---|---|---|---|
| `fangnai_sym_animated.glb` | `afraid_retarget` | 219 | **2** |
| 同上 | `idle` | 219 | 121 |
| 同上 | `walk_cycle` | 219 | 61 |

**219 个通道全部 ≤2 帧 = 常量 = 定格。** 形状完全合法（有 animation、有 sampler、有时长
0.033–2.100s），引擎里播起来就是一动不动。

## 三、根因：四元数键落在欧拉骨上

501 根 pose bone 的 `rotation_mode` 分布：

```
QUATERNION 413 / ZXY 42 / YXZ 26 / YZX 20
```

`retarget` 动作键的是 `rotation_quaternion`；那 88 根欧拉骨**收不到**自己的键，
姿态恒为 rest。导出器把「没变化的通道」压成首末两帧——这就是 2 帧的来历。

验证（只改模式、不碰任何动作）：

```
s0.blend  → rotation_mode 全设 QUATERNION → s0q.blend → 导出
  afraid_retarget 2 帧 → 63 帧；afraid 形变 0.00mm → 19.44mm
  idle 121 / walk 5.49mm 不变
```

一行修改，动作复活，且不伤既有的 `idle`/`walk`（它们靠 FK 控件经约束驱动 DEF 骨，不走这条键）。

## 四、影响面：8 件里 4 件交付了死动画

| 资产 | 交付件里的动作 | 帧数 | 判 |
|---|---|---|---|
| 朝武芳乃 | `afraid_retarget` | 2 | **死** |
| 千恋万花-丛雨 | `angry_01_retarget` | 2 | **死** |
| 千恋万花-鞍马小春 | `afraid_retarget` | 2 | **死** |
| 千恋万花-马庭芦花 | `afraid_retarget` | 2 | **死** |
| 常陆茉子 | `afraid_retarget` | 63 | 活 |
| 永不枯萎…-莲 | afraid / agree / angry_01 | 63/97/85 | 活 |
| 战舰少女-独角兽 | `angry_01.001_retarget` | 85 | 活 |
| 碧蓝航线-独角兽 | `angry_01.001_retarget` | 85 | 活 |

活着的 4 件有个共同点：都是**另一条链**产的（茉子/莲走 `rtt_tripo` 直转，战舰/碧蓝走早期流程）。
死掉的 4 件全部走 `animlib_apply` 这一路——它建动作时把模式改对了，**但交付 blend 是在那之前保存的**。

## 五、为什么一直没被发现

`anim_probe` 量的是 **`.blend`**，交付的是 **`.glb`**。探针读数漂亮（19.44mm 一直是真的），
交付件却是死的。AGENTS 里「`.blend` ≠ GLB」这条规矩早就写着，但**只被用在绑定/权重上，
没人把它套到动画上**。而四条闸门里也没有一条数过「关键帧数」。

这是本轮最值钱的一条：**闸门之间有空隙，空隙里躺着 4 件已交付的资产。**

## 六、新增闸门：`ANIM_CONSTANT`

`glb_gate` 增加一段：逐段统计每条通道的关键帧数，整段没有任何通道 >2 帧 → `FAIL`。
纯读 accessor 的 `count`，不解析数据、无额外遍历。报告里落 `anim_keys`：

```json
"anim_keys": [{"name":"afraid_retarget","channels":219,"max_keys":2}, …]
```

`flowcheck` 对应新增一行 S4「动作非常量（每段至少一条通道 >2 帧）」。
自检：基线 4 件 FAIL、试装件与改模式件 PASS、茉子/莲/战舰 PASS——**一枪一个，无误报**。

## 七、判词

1. **试点成立**：两条片段装得上、装完 5 段动作全活、读数落家族区间、闸门 PASS。
2. **交付缺陷成立**：4 件已交付资产的 retarget 动画是常量，修法一行（导出前模式归一）。
3. **闸门成立**：`ANIM_CONSTANT` 覆盖了原先「形状合法但内容是死的」这块盲区。

产物留在 `.work/anim_pilot_20261129/`：

```
s0.blend            原始交付 blend（对照，afraid 0.00mm）
s1.blend            + agree
s2.blend            + agree + angry_01
s0q.blend           仅模式归一（afraid 复活，其余不变）
fangnai_pilot.glb   5 段动作的候选交付件（未改指针）
s0q.glb             3 段动作 + 死动画已修（未改指针）
```

## 八、未做

1. **指针一个都没改**——`asset.json` 仍是原来那 3 段的件。要不要切、切哪个（补动作版还是只修死动画版），
   等拍板。
2. 丛雨 / 小春 / 芦花三件的死动画没重导。丛雨与芦花是纯重导出（一行模式 + 一次导出），
   小春那份正在兄弟会话手里（`129`/`503`），不碰。
3. 战舰 / 碧蓝仍只有 angry_01 一条，缺 `idle`/`walk`——那要另生成基础动作，不是装库。

## 复现

```powershell
& $BLENDER -b "<asset>.blend" --python _rigcheck\animlib_apply.py -- `
    --clip _animlib\clips\agree.json --out step1.blend
& $BLENDER -b step1.blend --python _rigcheck\animlib_apply.py -- `
    --clip _animlib\clips\angry_01.json --out step2.blend
& $BLENDER -b --factory-startup --python _rigcheck\animlib_export.py -- step2.blend out.glb
& $BLENDER -b step2.blend --python _rigcheck\anim_probe.py -- --out anim.json --step 2
python _rigcheck\glb_gate.py out.glb          # 看 anim_keys / ANIM_CONSTANT
```
