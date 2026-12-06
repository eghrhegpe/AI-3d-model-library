---
name: rig-binding
description: 本项目**绑定侧**唯一入口。出现以下任一情况就加载本 skill，不要读 3d-asset-pipeline 的绑骨卡：① 拆件/分件是否合规（splitgate 六判据）；② 摆骨架、骨在不在皮里、穿模/脱体/多肢体；③ 权重诊断（串权 LEAK、这块皮该跟谁动）；④ 走路动作（walk_cycle、插地、甩手）；⑤ 绑定交付验收（deform_probe、连拍六项）。关键词：绑骨、绑权、蒙皮、骨骼、骨架、权重、形变、穿模、脱体、抬腿、抬手、走路、walk、拆件、分件、绑定验收；口语化的「手好怪 / 腿怪 / 胳膊抬不起来 / 走路像僵尸 / 裙子被拖走」也归这里。覆盖 U1 绑定前检查（白模体检/绑前适配/拆件形态/贴图在位）→ U2 绑骨 → U2 绑权 → U3/U4 动作 → S6 交付验收，每阶段一条命令一份 reference，并集中收录「测了但不可信」的假绿清单。不处理生成、参考图、UV、贴图（那些走 3d-asset-pipeline）。
agent_created: true
---

> **入口仲裁**：「骨 / 权重 / 蒙皮 / 动作 / 绑定验收」→ 只读 `rig-binding`；「生成 / 参考图 / UV / 贴图 / 格式 / 入库」→ 只读 `3d-asset-pipeline`；同一轮两头都要（新资产从生成到绑完）→ 用生成侧定位阶段，进绑骨（U2）后切 `rig-binding`，不回读生成侧。

> **编号迁移（2026-12-06）**：`S2 拆件 → U1（扩为「绑定前检查」：白模体检+绑前适配+拆件形态+贴图在位，拆件只是其中一件）`、`S3 绑骨 / S4 权重 → U2（绑骨 / 绑权）`、`S5 动作 → U3/U4（局部→全身）`、`S6 验收不变`、`S4.5 → 外线 Tripo`。规矩同生成侧：数字＝顺序，字母＝并列，不出现小数号。

# 绑骨侧入口

> 分工范式同生成侧：**用户描述现象，AI 按手册给下一步**。本文件只做两件事：判定当前阶段、给出该阶段一条命令 + 一份 reference。证据不住在这里。

## 开工三行（每次先写）

- **本轮阶段**：S1 素材（生成侧，未进绑定线）/ U1 绑定前检查 / U2 绑骨 / U2 绑权 / U3/U4 动作 / S6 交付验收，一次只推一个。
- **停止条件**：出现什么读数或图就可以收口。
- **读取预算**：最多读 2 份 reference，超了拆下一轮。

先跑任务卡，它会直接告诉你卡在哪：

```
python3 _rigcheck/run.py task rigcheck-dist/<资产>
python3 _rigcheck/run.py task --all        # 全部资产的工序进度
```

## 阶段决策表

| 用户说 | 阶段 | 读 |
|---|---|---|
| 「这模型能不能进绑定」「白模行不行」「能不能拆」「为什么换不了皮」 | U1 绑定前检查 | [u1-pre-bind-check](references/u1-pre-bind-check.md)（s3gate→rigfit→splitgate→texprobe） |
| 「骨架怎么摆」「骨在不在皮里」「角色穿模/脱体」 | U2 绑骨 | [u2-bind-core](references/u2-bind-core.md)（摆位/长壳/换装）+ [false-green](references/false-green.md) §截面法 |
| 「权重对不对」「手/腿被别处骨头拖走」「为什么抬手带头发」 | U2 绑权 | [u2-weights](references/u2-weights.md) |
| 「走路能不能播」「抬腿插地」「手脚甩出去」 | U3/U4 动作 | [u3-u4-motion](references/u3-u4-motion.md) |
| 「Tripo 网页绑的骨架能不能用」「只取动画曲线」 | 外线（Tripo） | [route-tripo](references/route-tripo.md) |
| 「能不能交」「PASS 到底算不算过」 | S6 交付验收 | [s6-verify](references/s6-verify.md) |
| 怀疑读数不对 / 绿了但图难看 | 横切 | [false-green](references/false-green.md) |
| 数字绿了但看着不对 / 想知道哪根骨在拖 | 横切 | [troubleshoot](references/troubleshoot.md)（audit→where→forensics 选择树） |

## 五条主线命令

```
# U1 绑定前检查（四件事，顺序不能反）
python3 _rigcheck/run.py s3gate <obj|glb> --bind-intent bind --json reports/s3gate/<件名>.json  # 白模能不能用（BLOCKED 即止）
python3 _rigcheck/run.py rigfit <obj|glb> --bones 150 --tier pc                                 # 绑了会撞哪堵墙（只报）
python3 _rigcheck/run.py splitgate <blend|glb>                                                  # 拆件形态 G1–G6
python3 _rigcheck/run.py texprobe <blend>                                                       # 贴图在不在（MISSING 即止）

# 部件级目视：说「这条腿没问题」之前必须先出部位图
1. **一条命令**：`python _rigcheck\run.py limbprobe <绑定件>.blend --bone foot.L --deg 35 --tag footL`（`docs/1022`）。
   出「静息 | 摆后 | 差异」三联图，左右腿同框同标尺，差异图按顶点位移上色。
2. **取景必须是这一段**：`foot/toe` 只框脚，`shin/calf` 框小腿到脚，`thigh` 才整条腿。拿全身缩略图当验收图＝没验收。
3. **空转要认**：输出 `MODE ctrl(...)` 是控制骨真带动；`RAW ... 空转(xx mm) → 改在 DEF-...` 说明控制层没通
   （Rigify IK 时 FK 空转、DEF 被 COPY_TRANSFORMS 覆盖），这段的控制骨现在还不可用，别当成「形变没问题」。
4. **控制层真空转就修它**：`blender -b 件.blend -P _rigcheck/ikfk_wire.py -- --out 新件.blend --bone foot.L`，
   把成对 FK/IK 拷贝归一（FK=1、IK=0）并双模验证；修完再跑 limbprobe，`MODE ctrl` 才算通过。
5. **`CONTAM` = 本腿之外的骨被带动**（`LIMB_CONTAM` 退 1）：先查是不是对侧/裙骨/约束串了，再继续。
6. **`probe_deform` 对 Rigify 骨架常常整段 `blocked_by_constraints` 跳过**——只报毫米数不算通过，
   它给的是数字读数，部位图给的是「到底长什么样」，两者都要。

# U2 骨与皮的包含关系：必须隔离，只量一个区间
python3 _rigcheck/run.py cover --blend <blend> --radius 40 --isolate leg.L

# U2 绑权动态闸：转控制骨 20°，逐顶点比形变差
python3 _rigcheck/run.py weights --blend <blend> --deg 20 --thr 2

# U3/U4 动作
python3 _rigcheck/run.py walkgen --blend <blend> && python3 _rigcheck/run.py limits --blend <blend>

# S6 交付验收
python3 _rigcheck/run.py deliver --poses <asset> && python3 _rigcheck/run.py shots --blend <blend>
```

Windows 把 `python3` 换成 `python`、`/` 换成 `\`。

## 八条硬闸（违反即停）

1. **不许跳阶段**。拆件 `SPLIT_FAIL` 就绑，权重只能跨骨分食；骨长错了就做动作，脚必然插地。
2. **已绑权重的资产禁止焊拓扑**。共位顶点分属不同壳、权重差 p99 可达 1.0，焊了就是逼不同骨同步变形。
3. **判缺件必须隔离**：`--isolate` + 隐藏件不参与统计。全网格读数里裙子/发丝/对侧腿全在圈里，`n=0` 才算缺。
4. **细肢体不能按骨长×0.6 取半径**：355mm 的骨会顶到 110mm 上限，把裙子圈进来；固定 40mm。
5. **骨长/骨位改过，动作必须重做**。旋转量不变但骨长变了，落地点全错。
6. **数字绿不算过**，必须过识图六项（多肢体/脱体/穿模/手形/落地/长壳），见 [docs/791](../../../../docs/791-shot_spec_2026-12-05.md)。
7. **镜像只补整段缺失，且必须「替换」不能「叠加」**。叠加会在运动时浮出（实测第三条腿）；`parent_type='ARMATURE'` 再挂 Armature 修改器会双重变形。
8. **骨在不在皮里用截面/隔离判**，不用有符号距离。开口布 + 局部翻面会让 `sd` 符号失效，实测报 `-231mm → OK` 而 50mm 内 0 顶点。

## 判词速查

| 判词 | 含义 | 下一步 |
|---|---|---|
| `SPLIT_FAIL` | 拆件六条判据有 ERROR | 按 1003 两条理由重拆 |
| `SPLIT_BLOCKED` | status 层拆件未过（已接线，不必再挂） | 跑 `splitgate` 拿 G 码，按码补结构 |
| `EXPOSED` | 该骨方位覆盖 < 0.60 | 先隔离复测，再判骨偏/真缺 |
| `THIN_BONE` | 骨长 < 40mm，桶撑不满 | 不判，别当缺陷 |
| `LEAK` | 该骨形变区里别人的权重大 | 查主导骨，做靶向清扫 |
| `DEFORM_FAIL_KNOWN` | 单骨姿态超线 | 先查是否骨长/骨位错 |
| `PASS_NO_DEFORM` | 没测 | 不许当全绿 |

## 与生成侧的分界

`3d-asset-pipeline` 管到 S4b（拆分/补全/贴图）；本 skill 从「分件已就绪、要摆骨绑权」接管。同一件事两边都有描述时，绑定侧以本 skill 为准，生成侧卡只作背景。
