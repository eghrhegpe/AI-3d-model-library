> 一句话：把共享绑定拆成可独立复测的候选骨、初始权重、静态契约与动态验收。
> 服役：证据（实验对照，默认产线不切换）
> 来源：茉子私服 2 v3、鞍马小春 obj-8K 拆件、莲 v24 单壳；Blender 5.2.5 LTS。
> 状态：工具本地提交 `aad2e73`；漏绑与肩袖最坏边直接机制已定位；三件仍未通过原有整体验收。

# 共享绑定分层：决策链、后端消融与跨试件

## 决策链与契约

旧链茉子的 `cloth_top_02/03/04/05`（4,114 / 234 / 225 / 165 点）在角色白名单里只拿到肩和上臂。该骨架的躯干能力未被编号式脊柱规则识别；几何判据又正确地把非袖件的臂骨摘掉。**4,738 点在距离求解前已无候选**，不是求解失败，也不是后处理清零。不回填最近骨。

`--weight-trace` 保持旧链，另写输入 SHA-256、骨架能力、每件原始候选/过滤前后/有效候选、分侧冲突、求解后与写入后读数。`*.weights.contract.json`、`*.skirt.contract.json`、`*.final.contract.json` 分别验覆盖、归一、非法影响和每点四骨。契约按实际写入的正权重计数；旧 A/B 的 >1e-4 有效影响计数不可直接比较。

`--semantic-rig` 是独立试验开关：编号骨架保留已有骨族表达式；其他骨架使用归一族名、父链证据、镜像骨对确定侧轴。几何侧别只在可验证的肢体链上参与选骨；候选为空不回填。微小头部不只看顶点数，须有头部命名和头骨近邻证据。裙骨后致密化只在试验路线内受统一四骨预算约束，保留已有大腿权重上限。不更改默认方向、现有阈值、旧 JSON 或产品数据。

| 试件 | 静态覆盖：旧 → 试验 | 影响 >4：旧 → 试验 | 仍需处理 |
|---|---:|---:|---|
| 茉子，19 骨，42 件 | 20,791 → 25,434 / 25,529 | 3,951 → 0 | 剩 `head_09` 50 点和 `head_14` 45 点未获可靠候选；薄肩袖 G6 p99.9 = 3.052×，闸线 3.0×；G6r 也仍失败。双侧袖只拿到一侧上臂，单侧低拉伸不能当通过。 |
| 小春，73 变形骨，58 件 | 26,611 / 26,611，不变 | 0 → 0 | 现有 G6t 4.36× 失败不变，未回退。 |
| 莲，110 变形骨，1 壳 | 77,462 / 77,462，不变 | 0 → 0 | 原 G1 单壳失败不变，G6t/G7/G8 缺有效覆盖，不证明交付。 |

裙步骤使茉子旧链 3,951 点从至多四影响变成最多六影响；第一次出现于裙体大腿跟随的空间平滑后，不是距离求解放开了上限。试验路线收回超预算影响后仍逐项复测原闸。**静态有覆盖、分配合法、动态合格分别判**，试验链静态未过时仍保留动态证据，但不得返回成功。

## 单变量后端消融

同一个输入、同一骨架、逐件相同的有效候选、同一刚体处理、同一确定性前四和归一，无最近骨回填、不应用裙骨或平滑（两边一致）。原绑权入口的距离反比四次方与原生 Blender 热权重对照：两边均仅余 95 点无有效候选，四影响内；原 G6 最差布件 p99.9 分别 **3.588× / 5.776×**，均 FAIL。该结论只针对这组选骨。再做一组诊断，只给同一上衣壳加右肩与右上臂、两后端一起使用这套候选：距离 3.588×、热权重 3.864×，仍均 FAIL。热权重由 5.776× 降到 3.864× 说明选骨与算法相互作用，不能把差异全算在求解器头上；双侧放行也不等于逐点分区。

## 肩袖 4.707× 的直接机制

旧手写鞋件纠偏件在右上臂 X/Z = -60°/-60° 下复现 4.707×，最坏边 `1493–5869` 为 6.505×。原始边 2.490 mm、有两张相邻面；离肩关节约 77 mm。两端原生热权重的上臂份额为 9.08% / 9.51%，分别排第 5 / 第 3；同一 top-4 规则把结果变成 **0% / 13.91%**。由骨矩阵与权重重算该姿态，整件末端一致至 0.001 mm 内；只在公式中令每条热边两端的该运动链份额相同，14 条 >3× 的热边全部 ≤0.990×。这定位了短边伸长的直接原因是截断跳变乘上杠杆臂，不说明肩位或袖腋拓扑已经合格。后续应在双臂候选有独立几何证据后检验能保住运动链份额的稀疏化，不靠增加平滑轮数或改闸线。

## 复跑

从主仓根目录运行。把 `IN` 指向固定输入；把 `OUT` / `AB` 指向新目录（先创建输出父目录）。实验目录 `.rigcheck-runtime/pilot-mako-private2-v3/bind-layers` 保留逐件 JSON、gate 日志、失败件与中间工程；输入/失败件不进源码仓，不改台账。两套独立数据源都是只读回归，不作本轮骨架供体。

```sh
.venv/bin/python _rigcheck/run.py bindchain "$IN" --out "$OUT/baseline.blend" --weight-trace --keep-weights off --section-matrix 0
.venv/bin/python _rigcheck/run.py bindchain "$IN" --out "$OUT/semantic.blend" --semantic-rig --keep-weights off --section-matrix 0
"$RIGCHECK_BLENDER" -b "$IN" --disable-autoexec --python-exit-code 2 --python _rigcheck/tests/native_bind_backend_ab.py -- --trace "$OUT/semantic.weights.json" --out-dir "$AB"
.venv/bin/python _rigcheck/run.py bindgate --blend "$AB/distance.blend" --json "$AB/distance.gate.json" --section-matrix 0
.venv/bin/python _rigcheck/run.py bindgate --blend "$AB/heat.blend" --json "$AB/heat.gate.json" --section-matrix 0
"$RIGCHECK_BLENDER" -b "$FOOT_RULE" --disable-autoexec --python-exit-code 2 --python _rigcheck/tests/native_bind_shoulder_readout.py -- --part cloth_top_01 --bone DEF-upper_arm.R --out "$OUT/shoulder.json"
```

| 输入 | SHA-256 |
|---|---|
| 茉子 `weight-a-b/shared-bridged/input.blend` | `fa682263909f395cbf55220fd456cc3e2a8738447590ecc731e418d2151e0809` |
| 茉子 `weight-a-b/foot-rule/foot-rule.blend` | `940095b1cefd240331ef7f7c34431e09cded2b09f0da792c941de43229b77990` |
| 小春 `bind_koharu_obj8k_split.blend` | `d9acff9f87751430556aa9deade30380e5258004613c9f7acc91897e7eec5b12` |
| 莲 `莲-常服-绑定基线v24.blend` | `c4aabfdac5d6d3d87f4b78e9d48d31bbe2a880ebcb71c571df2a47d0ae82df0c` |
