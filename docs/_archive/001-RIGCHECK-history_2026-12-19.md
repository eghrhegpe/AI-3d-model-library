# rigcheck 历史档（2026-11-27 基线 / 仪表校正 / PMX / 陈旧判据旧口径）

> 摘要：`001-RIGCHECK.md` 拆出的历史证据：四资产基线、丛雨复盘、8 个仪表 bug、PMX 样本与往返、`STALE_FREEZE` 旧判据、旧「下一步」清单
> 服役：证据
> 来源：2026-12-19 自 `docs/001-RIGCHECK.md` 原样拆出，读数与日期未改
> 状态：历史；现行判据以 `docs/001-RIGCHECK.md`、`docs/017-GLOSSARY.md`、`ACTIVE.md` 为准

## 2026-11-27 基线

| 资产 | status | 顶点 | joints | 身高 m | gate mm | 超线姿态 | 自带动作最差 |
|---|---|---|---|---|---|---|---|
| ch_congyu | PASS_WITH_LIMITS | 756,832 | 17 | 1.00 | 9.0 | 96/102 | Wave 941 mm（Idle 46 mm，双重形变已中和） |
| ch_unicorn | PASS_WITH_LIMITS | 762,487 | 24 | 1.00 | 9.0 | 10/126 | 无动作 |
| ch_lian | PASS_WITH_LIMITS | 109,025 | 24 | 1.43 | 12.9 | 69/126 | 无动作 |
| ch_yaoxing | PASS_WITH_LIMITS | 72,201 | 34 | 1.40 | 12.6 | 56/198 | WalkCycle 19.9 mm |

四份 `asset.json` 都在资产根目录，一份一个资产，报告在 `reports/<asset>_*.json`。
**表中形变数字产出于 2026-11-27 20:20 之前的探针**（双重形变未中和、corrective 未标注）：按上面「量哪个文件」一节，这些数字要按 P0 重算；status 与结构/绑定结论不受影响。

55 个 GLB 结构闸门：PASS 50 / FAIL 5，5 个 FAIL 全是 `RIG_NO_SKIN`（`congyu_rigged.glb` +
4 个 dbg/diag 中间件）。原先还有第 6 个，是 `congyu-viewer/public/models/` 里的重复副本，
哈希与 `模型输出/` 原件一致，已删（`scene.js` 的 rigged 槽本来就指向 `congyu_animated.glb`）。
中间件不进交付目录这条约定，因此少了一个 FAIL。

### 丛雨复盘（2026-11-27）

- **不是死绑定，是审错对象。** `congyu_rigged.blend` 权重确实全 0；但同目录
  `congyu_animated.blend` 的 715,184 个顶点全部有权重（wsum=715184），GLB 有 `skins:1`、
  17 joints、Idle/Wave 两段动作。可直接交付的版本一直是它。
- **「15 个中间 blend」不存在。** `模型输出/` 下只有 3 个 `.blend` + 1 个 `.blend1`：
  clean=无骨架无权重，rigged=有权重组但权重全 0，animated=完整，animated.blend1=完整（备份）。
- **756,832 与 715,184 不是两个版本。** 前者是 GLB 顶点数，差 41,648 是法线/UV 接缝拆分。
- **真正的问题在权重，不在关键帧：** 权重是硬分段（95.0% 顶点单骨 100%，仅 4.9% 有第二骨），
  `hand.R` 支配 19,768 顶点、其中 18,417 个离手骨轴线 >80 mm（最远 335 mm）。`Wave` 抬臂时
  手骨带着 1.8 万个不属于手的顶点一起走，一条 1.17 mm 的边被拉到 574 mm。自带动作实测：
  **Idle 46 mm（f41）、Wave 941 mm（f25）**，两段都超 9 mm 的 gate，Wave 是主犯。
  （这两个数字是修掉双重形变之后的；修之前 Idle 93 mm / Wave 973 mm，Idle 正好 2×。）

结论：不用重绑，要修的是手骨/腿骨上那批头发顶点（改判给头骨或胸骨），改完动作应同时回落。
可测：同一套 `anim/anim_probe.py` 出前后对比。

原始读数在 `_rigcheck/reports/*.json`，每个资产的结论在同目录 `asset.json`。


## 仪表校正（统一四个资产时暴露的 bug，逐条追加）

跑到第二个资产就会撞上的坑，全部已修：前四个改判据，第五个只影响相机动作的诊断。

1. **`check_bind` 在非骨架修改器上崩了。** `CorrectiveSmoothModifier` 没有 `.object` 属性，
   `mods=...` 一行直接抛 `AttributeError`，脚本静默退出 0、一行结果都不打印。
   现在改为安全取属性，并把非骨架修改器单独标成 `+extra:`——glTF 不导出修改器栈，
   带 corrective 的资产 **.blend 视口和 GLB 不是同一个形变**（闪耀即属此类）。
2. **场景道具被当成「权重为空」。** 闪耀的 `ENV_Cyclorama`（2,016 顶点）和 `GROUND`（4 顶点）
   没有顶点组也没有骨架修改器，被判 `NO_VGROUPS` → 整个资产假 BLOCKED。
   规则改为：场景里存在骨架时，两者皆无的网格记 `SKIP_NON_RIG`，不计入失败。
3. **两个探针各算一套身高。** `probe_deform` 用所有绑定网格的联合包围盒，`anim_probe` 只挑了
   第一个网格，于是莲同时存在 1.431 m / 12.9 mm 和 1.238 m / 11.1 mm 两套 gate。
   现在两边共用 `riglib.mesh_children` + 联合包围盒，莲三网格（Body/Head/Top）一起算。
4. **换动作前没清姿态，文件里保存的姿势会漏进第一段动作。** 丛雨 `.blend` 存盘时右臂还抬着，
   Idle 第一段因此背着这 140°，报出 689 mm；清回 rest 后是 **93 mm**。
   这条改的是读数，不是资产——顺手也证明了 glTF 的运行时行为（未动画的骨用 rest）才对。
5. **Blender 4.4+ 的 action slot 不能乱绑。** 闪耀里混着相机动作，slot 名是 `OBCam_Showcase`。
   按「第一个 OBJECT slot」绑会把相机曲线绑到骨架上。现在按 `OB<骨架名>` 精确匹配，
   匹配不到就跳过并如实报告。
6. **MMD 骨名不在关键词表里，复合姿态会「空跑判过」。** `NAMED_POSES` 只认 Rigify/Mixamo 命名，
   MMD 的 `腕` / `ひじ` / `上半身` 一个都匹配不到，8 个姿态 × 3 轴 × 2 向全部摆 0 根骨，
   量出来恒等于 rest，于是报「0/48 通过」——**假通过比失败更难发现**。
   现在补 `MMD_POSES` 精确名表（短名不能用子串：`足` 会吃到 `足首/足IK`，`腕` 会吃到 `腕捩`），
   并规定一根骨都匹配不到就记 `skipped`、不计入通过。
7. **控制骨驱动的骨架（Rigify）会让旋转空转，然后是"假通过"。** Rigify 的 `DEF-*` 形变骨 29/31 带
   `COPY_TRANSFORMS`，往 `rotation_euler` 写值被约束当场覆盖：骨不动、网格不动、读数恒等于 rest。
   186 次旋转里 174 次是空转，被算成"通过"，于是 Rigify 版一度看起来（12/186、复合 0/42）比交付版好。
   现在施加旋转后比对 `pose_bone.matrix` 与 rest，没变就记 `blocked_by_constraints`，
   报告新增 `poses_blocked` / `blocked_bones` / `named_pose_blocked` 并打印 `BLOCKED_POSES`。
   **这类骨架只能量导出后的 GLB**（约束在导出时已烘焙成 FK），走 `glb/glb_probe.py`。
   修完实测：能摆的 12 次 **12/12 全部超线**，autorig 那版并不更好。评测细节见 `../100-AUTORIG_TRIALS.md`。
8. **NLA track 用 `is` 比较，会把所有动作静音成「假干净」。** `anim/anim_probe.py` 想「只留当前动作那条 track、其余静音」，
   写成 `t is nla_map[act.name]`。但 bpy 集合每次遍历都新建 Python wrapper，同一个底层 track 两次取出的对象 `is` 不相等 →
   这个判断对**每条 track 都成立**，于是全部静音、动作根本不驱动，逐帧读回 rest，整表报 `0.00mm over_gate=0`——
   **「全线通过」的动画读数比失败更难发现**（同第 6/7 类）。修复：按 track **名字**比较（`t.name != nla_map[act.name]`），
   `nla_map` 存 `t.name` 而不是对象。另两处同源修复：`clear_pose` 加 `keep_mode=True`（四元数动画不能强设 `rotation_mode='XYZ'`，
   否则 `rotation_quaternion` 通道当场失效）；`frame_set` 后补 `view_layer.update()`（5.2 后台模式不自动刷 depsgraph）。
   小春 idle/walk 实测：修前三动作恒 0.00mm，修后 **idle 0.63mm（真干净）/ walk 11.78mm（2 条边超 gate，量级=门限边缘非撕裂）**。
   判别口诀：动画读数「整表精确 0.00」是仪表坏了，「小而不等零」才是动得干净。
   **回归实证**（同日）：修后拿芳乃 `.work/fangnai_walk.glb`（旧实验件，非交付版）一试，立刻炸出 47km——
   `DEF-lid.*` 眼皮骨带 -49m 平移的坏通道。旧探针会把它报成 0.00mm「全线通过」；动作闸门存在的意义就是抓这种件。

### 2026-11-27 第三类坑：跨骨架对比必须锁「语义关节」（`--bones`）

`probe_deform` 默认量全部**形变骨**，这条对单一骨架没问题，跨骨架就失效：

- **Auto-Rig Pro 的形变骨是辅助骨。** `arm.l` / `thigh.l` 这些驱动骨 `use_deform=False`，
  真正吃权重的是 `arm_stretch` / `forearm_twist` / `thigh_twist`。默认口径量的是"转辅助骨"，
  不是"抬上臂"——名字对不上，动作语义也不对。
- **Rigify 的 DEF 骨带约束**，在 `.blend` 里转不动（第二类坑），只能量 GLB。

所以加了 `--bones`：显式点名（支持 fnmatch 通配），且允许点名**非形变骨**。
ARP 的语义骨表固化成 `ARP_POSES`（`arm.l` / `forearm.l` / `leg.l` …，必须精确匹配：
`arm` 是 `forearm` 的子串，关键词匹配会串味）。

同一份莲的网格，三套骨架锁 16 根对应关节（shoulder / upper_arm / forearm / hand / thigh / shin / foot / toe ×2）：

| 骨架 | 导出关节 | 单骨失败 | 单骨最坏 | 超线边 |
|---|---|---|---|---|
| 自建 24 骨 | 24 | 56/96 | 93 mm | 1,674 |
| Rigify 31 DEF | 31 | 70/96 | 223 mm | 2,900 |
| ARP 67 DEF | 339 | 34/96 | 128 mm | 586 |

**跨骨架只比单关节，复合姿态只做本骨架纵向对比**：脊柱段数 2 / 7 / 8，每个都转 45° 会沿链累加
（90° / 315° / 360°），`torso_twist` 的 108 / 199 / 466 mm 不是同一件事。
细节与导出代价见 `../100-AUTORIG_TRIALS.md` 第六节。

顺带修掉探针自己的两个 bug（都会让数字错，而且都不报错）：

- `probe_deform.py` 顶部 `sys.path.insert` 多剥了一层目录，插进去的是**仓库根**而不是 `_rigcheck`。
  cwd 恰好是 `_rigcheck` 时能跑，`glb/glb_probe.py` 从别处调用就直接 `ModuleNotFoundError: riglib`。
  改成 `os.path.dirname(os.path.abspath(__file__))`。
- 解除网格父子关系时把 `matrix_world` 清成单位矩阵：莲的 `Lotus_Head` 是 0.46×、`Lotus_Top` 是 0.8×，
  清掉后头被放大 2.17 倍，height 从 1.431 m 变 1.238 m、gate 从 12.9 变 11.1 mm——**闸门线跟着网格漂**。
  正确做法是只解父子、保留世界矩阵。

8. **`parent_type='ARMATURE'` + Armature 修改器 = 双重形变。** 丛雨 `.blend` 里两者并存，
   同一根骨转 45° 顶点被搬两次，最坏值 460.9 mm；把 `parent_type` 改成 `OBJECT` 后立刻变 249.4 mm，
   与 GLB 一致。**这不是资产坏，是量法错**：引擎只有一份形变。现在 `probe_deform` 进门就中和
   （`riglib.neutralize_double_deform`）并打印 `DOUBLE_DEFORM`。
   同一类还有非骨架修改器（`CORRECTIVE_SMOOTH` 等）：glTF 不导出，`.blend` 读数偏乐观，
   进门打印 `NON_EXPORTED_MODIFIERS`。两者都写进报告，交付仍以 `glb/glb_probe.py` 为准。

顺带加的 `diagnostics/probes/action_probe.py`：把每个动作的 slot 名、曲线数、改哪些骨打出来，
用于区分「以为换了动作其实没换」和「动作本身是空的」。


### 陈旧判据：`STALE_FREEZE` 看 sha256，不只看 mtime（2026-11-29 实测后改）

> ⚠️ **本节判据已被 `docs/194` §二 推翻（2026-12-01）**。现行唯一基准是 `asset.json` 的
> `files.glb_sha/blend_sha` 冻结指纹（`deliver`/`manifest` 随读数一起冻结，`sha_src=freeze`）；
> `backup_manifest.sha256` 因被 `doctor` 全树重算而只能自证，**退为兜底、不作清白依据**。
> 下面「判据（现行）」一行作废，仅留作历史；`copy_only` 判据以 `docs/017-GLOSSARY.md` §五 为准。

`run.py status` 的「重导过没重固化」黄标**一度全是假警**：2026-11-29 18:29–18:30 有一次批量拷贝
把 8 件交付件的 mtime 顶到了固化时间之后，`status` 立刻报 10 条 `STALE_FREEZE`；
但把 `绑定成品/` 的文件逐个 `sha256` 与本清单比对，**8/8 全部一致**——内容一个字节没变，
只是被拷贝过，固化证据仍然成立。

**判据（现行）**：成品 mtime 新于 `asset.json` 的 `generated` **且** sha256 与
`backup_manifest.sha256` 不一致 → 才判 `STALE_FREEZE`（真重导）。
sha256 一致 → 记 `files.<key>.stale = "copy_only"`，**不报警**；
清单里没有这一条（或读不到清单）→ 退回 mtime 判据并标 `stale = "unverified"`。

**为什么这么判**：只看 mtime = 把「被动过」当「被改过」，黄警一多就疲劳，真陈旧反而被淹没；
只看 sha256 = 需要一份可信基线清单，`backup_manifest.sha256` 正好是这个角色（备份与校验两用）。
读数在 `status.json` 的 `files.<key>.stale` 里留痕：`copy_only` / `content_changed` / `unverified`。


## 第三方样本：PMX 合集（184 个，2026-11-27）

`D:\GameDev\【模之屋】泳装-夏装pxm模型合集`（197 个 `.pmx` / 3.8 GB，在资产树外，不进本仓库）。

```powershell
python _rigcheck\pmx/pmx_peek.py --scan "D:\GameDev\【模之屋】泳装-夏装pxm模型合集" --json _rigcheck\reports\pmx_survey.json
```

裸 Python 读 PMX 二进制，不开 Blender，14 s 扫完；184/197 读通（13 个失败里含 3 顶点道具与控制器，
不是人形资产）。分布：

| 指标 | p25 | 中位 | p75 | p90 | max |
|---|---|---|---|---|---|
| 三角面 | 32,575 | 52,137 | 89,550 | 184,419 | 444,412 |
| 骨数 | 217 | 300 | 424 | 526 | 1,059 |
| **面/骨** | 107 | **201** | 330 | 522 | **2,088** |
| 单骨（BDEF1）占比 | 33.1% | 41.5% | 50.5% | 67.6% | 96.1% |
| 表情数 | 35 | 51 | 87 | 114 | 253 |

- 体重类型：BDEF1 42.0% / BDEF2 35.6% / BDEF4 20.6% / SDEF 1.8%；152/184 带刚体物理，181/184 带 IK。
- **只能当预算样本，不能当闸门对照。** 它证明的是入口规格（面/骨 2,088 封顶），不是"这样绑就能动"：
  PMX 的 IK / 付与 / SDEF / 刚体在 glTF 里都不存在，导进来再导出去已经是另一次绑定。
- 归属与授权：模之屋是二次分发，多数禁商用/禁改造发布，只在本机做分布校准，不随交付物走。

踩过的三个坑（写在这里省下一次重推）：全局设置是「1 字节计数 + 定序 byte」而非 type/size/value 三元组；
骨 flag 的 IK 是 **0x0020**（写成 0x0080 后每个 IK 骨少读 20+ 字节，骨名整段乱码）；
表情偏移要按字节算——UV 是 vec4（16 B）、材质是索引 + 113 B、骨是 vec3+vec4（28 B），按 float 个数写会各差一截。

## PMX → GLB 往返实测（2026-11-27，历史做法·路线已停用）

> PMX 路线已停（现行走 Tripo → GLB）。本节是历史实测，命令保留仅为可复现当时的读数，不要当现行操作链。

把「已知良好的商用模型」按我们要交付的路径走一遍，看闸门会怎么说：

```powershell
blender -b --python _rigcheck\pmx/pmx_roundtrip.py -- --pmx x.pmx --blend x.blend --out x.glb
python _rigcheck\run.py deliver --asset rt_x --blend x.blend --glb x.glb --out rt_x.asset.json --poses
```

环境：Blender 5.2.3 + mmd_tools 4.5.13（扩展）。**别加 `--factory-startup`**，它会把扩展一起卸掉，
`bpy.ops.mmd_tools` 整个命名空间消失，报出来只是 "operator not found"。

### 账：一趟往返丢什么（以波塞冬 26k 面 / 301 骨为例）

| 项 | PMX | Blender 里 | GLB 里 | 说明 |
|---|---|---|---|---|
| 三角面 | 26,060 | 26,060 | 26,060 | 无损 |
| 骨 | 301 | 349 | 349 | +48 是 IK 骨/控制器；IK 与「付与」在 glTF 里不存在，退化成静态骨 |
| 表情 | 48 | 47 | 47 | 少 1 个（材质形变） |
| 每顶点骨数 | ≤6 | ≤6（1,296 顶点是 5–6 骨） | **≤4** | glTF 硬限；导出截断后重归一化，权重和仍是 1 但分配已改 |
| 贴图 | 9 张 | 12 张已加载 | **0** | 材质只剩 Principled，贴图节点没建起来（材质环不可信） |

### 对照：商用良好模型在本探针下的样子

数字在 `reports/pmx_roundtrip_vs_ours.json`（按 docs/219 料不进库已出库、不再在库；可重跑复核：`blender -b --python _rigcheck/pmx/pmx_roundtrip.py -- --pmx <样本.pmx> --blend x.blend --out x.glb`，再 `glb/glb_probe.py --poses` 出同口径读数）：

| 样本 | 面/骨 | 单骨失败 | 单骨最坏 | 复合失败/48 | 复合最坏 | 超线边 |
|---|---|---|---|---|---|---|
| 波塞冬 26k/301 | 75 | 510/1806 (28%) | 190 mm | 17 | 411 mm | 355 |
| Violet 8.9k/186 | 39 | 381/1116 (34%) | 45 mm | 27 | 73 mm | 222 |
| 咩栗 52k/330 | 137 | 978/1980 (49%) | 271 mm | 26 | 31 mm | 178 |
| 爱丽丝 303k/204 | 1,223 | 275/1224 (22%) | 23 mm | 15 | 37 mm | 141 |
| *丛雨 1.43M/17* | *84,148* | *96/102 (94%)* | *627 mm* | *48* | *459 mm* | *20,475* |

三条结论：

1. **±45° 这套角度对商用模型同样超线**（单骨 22–49%、复合 15–27%）。9 mm gate 在这个口径下不是
   质量分，是定位器——失败率不能用来判"绑得好不好"，否则所有资产都是 PASS_WITH_LIMITS。
2. **有判别力的是量级**：最坏 mm（商用在几十到四百，丛雨 627）和超线边数（商用 141–355，丛雨 20,475）。
   修复目标可以量化成"超线边回到几百、最坏 mm 回到三位数以内"，而不是"超线数归零"——后者商用模型也做不到。
3. **根因侧的对照在权重类型分布**，不在探针读数：商用 BDEF1（单骨硬占）中位 41.6%，丛雨 95.0%。


## 下一步（按优先级）

- P1（**2026-11-27 新通**）：ARP 权重 `arp_graft.py` 接回自建 24 骨，24 joint / 单骨最坏 46.79 mm / 超线边 390 /
  >2× 线 34（交付版 92.70 / 1,674 / 479）。**没落地**：产物在 `legacy/lian_graft/_graft_lian.{blend,glb}`（2026-12-01 从 `reports/` 迁出，省盘 419MB），
  要不要替换莲的交付版等拍板。同一思路可套到丛雨（`workflows/binding/arp_trial.py` 摆参考骨那步按它的 24 骨即可）。
- P1（**权重层已收口，2026-11-27**）：`add_island_bones.py` 补孤岛骨链（17→25 骨）+ `fix_weights.py --pairs` 建三对过渡带，
  Idle 46→35.6→21→**14.2 mm**、Wave 941→784→386→**354 mm**（−62%），Idle 超线边 3623→**322**。
  但撕裂四次挪位（hand.R↔thigh.R→spine↔forearm.R→neck↔upper_arm.R），**证明是骨数/面数问题，不是补哪一对的问题**。
  峰值已进商用区间，超线边数仍差一个数量级。**这条路不再往下试**，读数与复现见 `docs/200-ch_congyu_refit_trials.md` 末两节。
- P0（新）：`deliver` 的形变步改量 GLB（`glb/glb_probe.py` 已通，150k 顶点 8 s），四份 `asset.json` 的形变数字重算
- P2：✅ 已完成（2026-11-27）。`probe_deform.py --poses` 跑命名复合姿态（抬臂/屈肘/握拳/抬腿/屈膝/
  扭腰/转头/步行），多骨同时摆，单独计数（`named_pose_runs`/`named_pose_failed`），不混进 `failed_poses`。
  丛雨实测：步行 253–271 mm/4 骨、扭腰 461 mm/2 骨，均比单骨扫描更爆，印证解读注意 #3。
  （2026-11-27 修掉双重形变后的读数；修前是 475/820，旧数字别再引用。）
  关键词已适配 Rigify（`upper_arm`）、Mixamo（`upperarm`）、MMD（`腕`/`ひじ`/`上半身`，走精确名）三套命名。
- P0（新，2026-11-27 ARP 实测顺带查出）：**每顶点影响数 >4 的顶点占比没有被任何闸门记录**。
  交付版莲 `.blend` 里 50.4%（37,704/74,862 顶点是 5–6 骨），导出时被 glTF 静默截到 4 并重归一化，
  `glb_gate` 看 GLB 只能 PASS。建议在 `deliver` 里读 `.blend` 的直方图，把 `gt4_pct` 写进 `asset.json`。
- P3：接入 Godot 无头导入，断言「GLB → 节点树里有 Skeleton3D 且带动画」
- P4：✅ 已完成（2026-11-27）。`asset.json` 与文档已进根目录 git 仓库（白名单只收 `*.md` + `asset.json`）；
  二进制不进库，靠备份清单哈希，权重改动仍靠同一探针出 diff。
