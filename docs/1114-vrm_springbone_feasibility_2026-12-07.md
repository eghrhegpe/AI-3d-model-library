# 1114 · T5 物理层可行性：SpringBone 最小验证（node 跑通 / Blender 打通 / Houdini 未验）

> 一句话：T5 最小验证收口——VRM SpringBone 在 node 无头 runtime 真算（解析层 + 运行时两层证据、三组对照、跨件复算），Blender 5.2.5 + addon 4.10.5 出件闭环打通；Houdini 本机无运行时，未验证。
> 服役：证据
> 来源：本机实跑 `.work/t5_springbone_node_2026-12-07/report.md`、`.work/t5_blender_2026-12-07/report.md`（2026-12-07）
> 状态：2026-12-07 收口；结论只落本文；实验件与脚本在 `.work`，未入库

## 一、结论

**分层判定：**

| 层 | 判定 | 依据 |
|---|---|---|
| 数据链路层（GLB / `VRMC_springBone` 被读回） | **能** | 三件手写 GLB + Blender 导出件，humanoid 15/15，链 / joints / 参数逐项读回一致 |
| runtime 计算层（逐帧求解产生位移） | **能** | exp 重力垂落 158.26mm、阶跃超调 11.34mm；nograv / stiff / rigid 对照分异；Blender gravity 复制件垂落 429.70mm |
| Blender 出件层（addon 导出 .vrm 并读回） | **能** | addon 注册正常，最小网格 + 4 节链导出 `.vrm`，重新导入 1 链 4 joints |
| Houdini 层 | **未验证** | 本机无运行时；本条只记本机现状，不下「Houdini 不可行」的行业结论 |

**置信度：高。** 解析 + 运行时两层证据、三组对照、跨件复算；Blender 侧由 `bl_rna` 直接取证 + 导出/读回闭环实测。高置信只覆盖上述已验层，边界见第八节。

## 二、验到了哪一层

两层分开判，不混为一谈：

| 层 | 判什么 | 本次证据 |
|---|---|---|
| 解析层 | 骨 / 链 / 参数被读回：加载不抛、humanoid 命中数、joints 数、`joint.settings` 逐项与 GLB 写死值一致 | `parse_report.json` |
| runtime | 逐帧求解产生位移：tip 世界坐标逐帧记录，重力垂落 + 阶跃滞后 / 超调 | `readout_*.json` / `series_*.csv` |

**样本与口径：**

- 样本：手写三件（exp / nograv / stiff）+ rigid 参考轨（复用 exp 文件，不跑 spring / 管线更新，只刷新世界矩阵）+ Blender 件两件（原件 + gravity 复制件）。
- 帧数：180 帧 = 静止 60 + 阶跃后 120；第 61 帧 `hips` 绕 Z 阶跃 +20°；tip = `hair_3`。
- 步长：固定 `dt = 1/60 s`。

**版本：**

| 组件 | 版本 / 路径 |
|---|---|
| Node.js | v22.23.4（`/opt/nodejs/22/bin/node`）；npm 10.9.9 |
| three | 0.187.0 |
| @pixiv/three-vrm | 3.6.1 |
| Blender | 5.2.5 LTS（`/home/user/opt/blender-5.2.5-linux-x64/blender`） |
| VRM add-on | 4.10.5（manifest min 4.2.0 / max 5.4.0，覆盖 5.2.5） |

## 三、node 侧读数表

固定 1/60 步长、180 帧；tip = `hair_3`。读数文件：`.work/t5_springbone_node_2026-12-07/summary.json`、`readout_exp.json` / `readout_nograv.json` / `readout_stiff.json` / `readout_rigid.json`、对应 `series_*.csv`。

| 组 | 垂落 mm（3D） | 垂落 Y 向 mm | 阶跃最大位移 mm | 峰值帧 | 对 rigid 最终残余 mm |
|---|---|---|---|---|---|
| **exp**（实验组，软） | **158.26** | **118.22** | **115.53** | f69 | 158.26 |
| nograv（对照 A，重力关） | 0.00 | 0.00 | 104.46 | f91 | ≈0（2.0e-12） |
| stiff（对照 B，极硬） | 2.40 | 2.40 | 113.00 | f62 | 2.40 |
| rigid（对照 C，参考轨） | 0.00 | 0.00 | 104.19 | f61 | 0（基准） |

**比值表（读数文件：`summary.json` → `ratios`）：**

| 口径 | exp / nograv | exp / stiff | 说明 |
|---|---|---|---|
| 重力垂落 | ∞（分母 nograv=0） | **65.95** | 重力关组垂落恒 0，极硬组仅 2.40mm；实验组垂落由 spring 重力项产生 |
| 阶跃最大位移 | 1.106 | 1.022 | 总位移含刚性跟随；对照组刚性跟随 ≈ rigid 104.19mm |
| 阶跃超调（峰值 − rigid 峰值） | exp−rigid **11.34mm**；nograv−rigid 0.27mm；stiff−rigid 8.81mm | — | 实验组超出纯 FK 参考 11.34mm，是 spring 惯性滞后 / 过调分量 |

**为什么必须有对照组：** 总位移里含父骨刚性跟随，rigid 参考轨的 104.19mm 就是纯 FK 跟随。没有对照，父骨跟随会被算成 spring 位移；超调分量必须减去 rigid 峰值，剩下的才是惯性滞后 / 过调。nograv 验重力项开关，stiff 验刚度方向，rigid 给跟随基准轨——三组缺一，分异读数都不能归到 spring 求解上。

## 四、Blender 侧：三处误判纠正

原报症状「`rig.vrm_addon_extension` 只有 `axis_translation`、`vrm1`/`spring_bone1` 为 None」不是注册故障，是三件事叠加。

### 4.1 三处纠正

| # | 原判 | 纠正 |
|---|---|---|
| 1 | 查 Object 扩展组找 `vrm1`/`spring_bone1` | **查错层级**：`axis_translation` 在 **Object** 扩展组（按设计仅此一字段）；`vrm0/vrm1/spring_bone1/...` 在 **Armature 数据块**（`rig.data`）扩展组上 |
| 2 | 人形骨自动映射算子 CANCELLED | **算子隐藏参数未传**：`assign_vrm1_humanoid_human_bones_automatically` 读取隐藏属性 `armature_object_name`；无头直调传空串 → `objects.get("")` 返回 `None` → `CANCELLED`；传 `rig.name` → `FINISHED` |
| 3 | 用内置 glTF 导出期待 VRM 扩展 | **调错导出算子**：内置 `export_scene.gltf` 不写 VRM 扩展；VRM 导出算子是 `export_scene.vrm` |

### 4.2 file:line 证据表

add-on 源码根（只读，未修改）：`/home/user/.config/blender/5.2/extensions/user_default/vrm`。

| 事项 | 位置 | 证据 |
|---|---|---|
| Object 扩展组仅 `axis_translation` | `editor/extension.py:258-262` | `VrmAddonObjectExtensionPropertyGroup` 只挂 `axis_translation` |
| Armature 数据块扩展组 | `editor/extension.py:270-296` | `vrm1`：`:282-284`；`spring_bone1`：`:286-288` |
| 顶层 PointerProperty 挂载 | `registration.py:493-513` | `Armature:509`、`Object:513` |
| 算子 CANCELLED 分支 | `editor/vrm1/ops.py:1708-1710` | `objects.get(name)` 为 `None` → `CANCELLED`；隐藏参数 `:1703-1705` |
| VRM 导出算子 | `exporter/export_scene.py:75` | `bl_idname = "export_scene.vrm"`（不是 `export_scene.gltf`） |
| 导出前置校验门 | `exporter/export_scene.py:253-259` | `detect_errors` 为真 → `CANCELLED`，不写文件 |
| 非人形骨架放行开关 | `editor/vrm1/property_group.py:292` | `allow_non_humanoid_rig`；校验门 `editor/validation.py:347-356` |

### 4.3 0 字节 / 不落盘的两个触发器

1. **validation 门**：缺必需人形骨被记为 error（`validation.py:347-356`），导出门拦截（`export_scene.py:253-259`），不落盘——与「0 字节 / 文件不存在」现象吻合。
2. **非人形骨架未放行**：最小件需置 `arm.data.vrm_addon_extension.vrm1.humanoid.human_bones.allow_non_humanoid_rig = True`。

另注：用错导出算子 `export_scene.gltf` 同样不写 VRM 扩展（探针件 `builtin_gltf_probe.glb`，2,968 B，仅作对照）。

### 4.4 复现命令

诊断脚本（注册现状 + 算子对照 + 类注册取证）：

```bash
BL=/home/user/opt/blender-5.2.5-linux-x64/blender
WD=/home/user/dev/AI-3d-model-library/.work/t5_blender_2026-12-07
$BL -b --python $WD/scripts/diag1_inspect.py        > $WD/logs/diag1.log 2>&1
$BL -b --python $WD/scripts/diag2_operator_repro.py > $WD/logs/diag2.log 2>&1
```

导出 / 读回闭环脚本：

```bash
$BL -b --python $WD/scripts/roundtrip_minimal.py > $WD/logs/roundtrip.log 2>&1
```

闭环 verdict：`vrm1_present=true, spring_bone1_present=true, spring_count=1, joint_count=4`（`logs/roundtrip_report.txt`）。

## 五、跨件交叉验证与新坑

**交叉验证件**：`.work/t5_blender_2026-12-07/output/t5_minimal.vrm`，8,532 B、23 节点、humanoid 15/15、1 链 4 joints（`spring_01..04`，引擎 3 pair）。引擎读回参数（addon 默认值序列化实测）：stiffness 1.0 / dragForce 0.50 / gravityPower 0.00 / gravityDir `[0,-1,0]` / hitRadius 0.00；无 collider / colliderGroup。

| # | 坑 | 读数与判读 |
|---|---|---|
| ① | **双 hips 并行层级** | 导出件里链挂在非人形骨 `hips`（父链 `head → hips → T5Rig`），humanoid 映射的 hips 是 `hips001`（子树为双腿 + spine）。主协议按规范转**映射 hips**，不经过链祖先子树，原件阶跃下 tip 几乎不动（**0.07mm**）——这是导出件的层级双骨问题，**不是 spring 故障**；改转链祖先 `hips` 后链正常跟随滞后（**208.39mm**，f180 仍在收敛） |
| ② | **4 joints → 引擎 3 骨对** | schema 4 个 joint 按连续相邻配成 3 条引擎骨对（joint0→1、1→2、2→3），末节 joint 参数不出骨对；这是引擎配对规则，不是丢骨 |
| ③ | **addon 默认 gravityPower=0** | 该件重力功率本就是 0，重力垂落预期 ≈0；弱响应是参数默认值，不能误判为 spring 坏了。补 gravity 复制件（0.8）垂落 **429.70mm**（Y 向 369.44），证明 runtime 求解在该跨件上同样生效 |
| ④ | **链建向与重力共线** | 手写件链水平 +Z（重力 −Y 垂直于骨轴），避开共线；Blender 件链垂直 +Y（与重力反平行），垂落被方向归一化吃掉（恒等式，docs/755 §7.6.8） |

## 六、rigcheck 验收

- `glb_probe.spring_joint_names` 对本次全部件返回非空：手写三件 → `hair_0..hair_3`；Blender 两件 → `spring_01..spring_04`（证据：`.work/t5_springbone_node_2026-12-07/rigcheck_spring_skip.json`）。这些骨名经 `--skip-bones` 排除出 LBS 形变池（接线 `_rigcheck/glb_probe.py:93-96`）。
- `test_spring_skip` **4/4 OK**（cwd=`_rigcheck`）：`test_reads_joint_names` / `test_no_extension_returns_empty` / `test_bad_index_is_skipped` / `test_missing_file_is_empty`。
- Blender 件带网格直跑 `glb_probe.py`，打印 `SPRING_BONES 4 根不参与形变闸门（spring_01 …）`；手写件无 mesh，glTF 导入不生成 armature 对象，内层 deform 探针无骨架可摆（`NO_ARMATURE_IN_GLB`），spring 跳过判据本身由纯函数 + 单测覆盖。
- 对应 docs/1108 T5 验收线：**一条最小链在 GLB 里可播 + `glb_probe` 跳过物理骨**。
- 口径差异（诚实记）：本次最小链挂在 `head`（发链位）、4 节，**不是裙摆位**；1108 原文写「裙摆链」，裙摆位（根挂 hips/spine、朝下建链）需另测，不能拿本文读数直接外推。

## 七、Houdini 结论

命令级证据（本机实跑）：

```bash
which houdini hython   # 无输出
ls /home/user/opt     # 仅 blender-5.2.5-linux-x64、blender.tar.xz
```

**结论：本机无 Houdini 运行时（`houdini` / `hython` 均不在 PATH），未验证。** 本条只记本机现状；不由此下「Houdini 不可行」的行业结论。

## 八、局限与置信度

| # | 局限 | 这条不代表什么 |
|---|---|---|
| 1 | 单链 4 节、无碰撞体；只验重力垂落 + 单次 20° 阶跃响应 | 不代表裙摆 / 长发多链耦合、碰撞防穿、inside collider、坐姿穿模等场景 |
| 2 | 无 mesh / 无蒙皮；读数基于骨节点世界坐标 | 不代表顶点级形变；materials / expressions / 动画通道不在本次范围 |
| 3 | 固定步长 1/60s，未做 deltaTime 钳制压力测试 | 不代表长帧次 / 掉帧稳定性；生产侧应钳 ~0.05s（docs/755 §7.6.5） |
| 4 | 共线归一化：垂直于重力的链才能量到垂落 | 不代表骨轴与重力平行 / 反平行链的重力响应可由本次读数外推 |
| 5 | 跨件残余不可比：`residual_vs_rigid` 只在同一文件几何内有意义 | Blender 两组的残余列不与手写件跨件比较 |
| 6 | 配对语义：4 个 schema joint → 3 条引擎骨对，末节 joint 参数不出骨对 | 不代表末节参数被丢弃（引擎实现规则） |
| 7 | 参数风格未调优：本次只证 spring 在 runtime 真算 | stiffness / drag / gravity 配比、碰撞体尺寸需按目标发型 / 裙摆另测 |

**置信度：高**（两层证据 + 三组对照 + 跨件复算；Blender 侧 `bl_rna` 取证 + 闭环实测）。高置信只覆盖第一、二、三节已验的解析层与最小件 runtime 层。

## 九、复现命令清单

### node 侧（试验目录 `.work/t5_springbone_node_2026-12-07/`）

```bash
cd /home/user/dev/AI-3d-model-library/.work/t5_springbone_node_2026-12-07

# 1. 安装依赖（npm 源 npmmirror，可达）
/opt/nodejs/22/bin/npm install --no-audit --no-fund three@0.187.0 @pixiv/three-vrm@3.6.1

# 2. 手写组装三个最小 VRM 1.0 GLB（exp / nograv / stiff）
python3 build_glb.py

# 3. 复制 Blender 导出件，仅把 gravityPower 0→0.8 另存（原件不动）
python3 patch_blend_grav.py

# 4. 解析层证据 + 180 帧 runtime 扫描 + 对照组读数
/opt/nodejs/22/bin/node measure.mjs

# 5. 补充诊断：直接驱动 Blender 件链祖先骨，验证跟随 / 滞后
/opt/nodejs/22/bin/node blend_follow_check.mjs

# 6. rigcheck 复核：spring 骨名识别 + 跳过接线证据
python3 rigcheck_check.py
```

rigcheck 单测（cwd=`_rigcheck`）：

```bash
cd /home/user/dev/AI-3d-model-library/_rigcheck && python3 -m unittest test_spring_skip -v
```

### Blender 侧（试验目录 `.work/t5_blender_2026-12-07/`）

```bash
BL=/home/user/opt/blender-5.2.5-linux-x64/blender
WD=/home/user/dev/AI-3d-model-library/.work/t5_blender_2026-12-07

# 1. 注册现状取证
$BL -b --python $WD/scripts/diag1_inspect.py        > $WD/logs/diag1.log 2>&1

# 2. 算子对照 + 类注册取证
$BL -b --python $WD/scripts/diag2_operator_repro.py > $WD/logs/diag2.log 2>&1

# 3. 导出 / 读回闭环
$BL -b --python $WD/scripts/roundtrip_minimal.py    > $WD/logs/roundtrip.log 2>&1
```

## 十、下一步

- 多链耦合（马尾 / 裙摆辐条）。
- 碰撞体 capsule / sphere 反馈、inside collider。
- 真实绑定件（含权重 + MToon）过 `validate_vertex_weights` / `validate_materials` 校验，跑同一 `roundtrip` 脚本。
- 长帧次稳定性与 deltaTime 钳制压力测试。
- 是否把本次 harness 固化进 `_rigcheck`（含 016 工具索引登记）——本次未固化，待拍板。

## 附：产物与读数路径表

> 实验件在 `.work`，已 gitignore，**不入库**；以下均为绝对路径。

### node 侧 `/home/user/dev/AI-3d-model-library/.work/t5_springbone_node_2026-12-07/`

| 类别 | 路径 |
|---|---|
| 汇总读数（版本 / 配置 / 各组指标 / 比值 / 超调） | `summary.json` |
| 解析层证据（骨命中 / 链 / pair / 参数读回） | `parse_report.json` |
| 逐组逐帧读数 JSON | `readout_exp.json` / `readout_nograv.json` / `readout_stiff.json` / `readout_rigid.json` / `readout_blend.json` / `readout_blend_grav.json` / `readout_blend_follow.json` |
| 逐帧轨迹 CSV（frame,x,y,z,disp_from_step_mm,residual_vs_rigid_mm） | `series_exp.csv` / `series_nograv.csv` / `series_stiff.csv` / `series_rigid.csv` / `series_blend.csv` / `series_blend_grav.csv` / `series_blend_follow.csv` |
| rigcheck spring 跳过证据（骨名表 + 单测结果） | `rigcheck_spring_skip.json` |
| 样本件 | `min_hair_4j.vrm.glb` / `min_hair_4j_nograv.vrm.glb` / `min_hair_4j_stiff.vrm.glb` / `t5_minimal_grav.vrm`（旁挂同名 `.written.json`） |
| 脚本 | `build_glb.py` / `measure.mjs` / `patch_blend_grav.py` / `blend_follow_check.mjs` / `rigcheck_check.py` |

### Blender 侧 `/home/user/dev/AI-3d-model-library/.work/t5_blender_2026-12-07/`

| 类别 | 路径 |
|---|---|
| 交付模型 | `output/t5_minimal.vrm`（8,532 B，magic `glTF`） |
| 抽出的 glTF JSON | `output/t5_minimal.gltf.json` |
| 内置 gltf 对照探针件（非交付） | `output/builtin_gltf_probe.glb` |
| 脚本 | `scripts/diag1_inspect.py` / `scripts/diag2_operator_repro.py` / `scripts/roundtrip_minimal.py` |
| 日志与结构化报告 | `logs/diag1.log` / `logs/diag1_inspect_report.txt` / `logs/diag2.log` / `logs/diag2_operator_report.txt` / `logs/roundtrip.log` / `logs/roundtrip_report.txt` |

**016 无需新增行：本次脚本未进 `_rigcheck`。**
