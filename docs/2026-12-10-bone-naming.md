# 骨骼映射名怎么选：六族对照与交付建议（2026-12-10）

> 一句话：交付层统一用 VRM 1.0 的 camelCase 槽名（hips / leftUpperArm …），编辑层保留 DEF-xxx.L/.R，中间靠一张别名表；Tripo 交付件按别名能 15/15 填满 Unity Humanoid 必填槽，不改一根骨。
> 服役：现役
> 来源：仓内 59 个 GLB 的 joint 名盘点 + 上游 mmd_tools 翻译表（272 条）+ VRM1 fixture
> 状态：12-10 建

## 一、仓内实际都有什么

扫 `rigcheck-dist` 与各报告目录共 59 个 GLB 的 `skins.joints`：

| 命名族 | 件数 | 代表骨名 |
|---|---|---|
| `DEF-`（Tripo / Rigify 风格） | 21 | `DEF-spine`、`DEF-upper_arm.L`、`DEF-spine.006` |
| Mixamo | 3 | `mixamorig:Hips`、`mixamorig:LeftUpLeg` |
| VRM1（小写驼峰） | 1 | `hips`、`leftUpperLeg` |
| 无骨架 / 生成源 | 33 | 只有 `RootNode` 与哈希节点名 |

上游是四个 Blender 插件（`mmd_tools`、`MikuMikuRig`、`XF_Tools`、`DeepSeek_*`），不带模型；`mmd_tools/mmd_tools/translations.py` 里有 272 条日↔英骨名对照，是 MMD 族最可靠的现成字典。

## 二、六族对照

| 维度 | Tripo DEF- | Rigify | Mixamo | VRM0 (VRoid) | VRM1 | MMD 日文 |
|---|---|---|---|---|---|---|
| Hips 名 | `DEF-spine` | `DEF-spine` | `mixamorig:Hips` | `J_Bip_C_Hips` | `hips` | 下半身 |
| 侧别写法 | 后缀 `.L/.R` | 后缀 `.L/.R` | 名内 `Left/Right` | 前缀 `J_Bip_L/R_` | 前缀 `left/right` | 前缀 左/右 |
| 前缀污染 | 有 `DEF-` | 有 `DEF-/ORG-/MCH-` | 有 `mixamorig:` | 有 `J_Bip_` | 无 | 无（但是日文） |
| 层级 | 基本扁平（四肢骨无父） | 完整 + 控制层 | 完整 | 完整 | 完整 | 完整 |
| 必填槽（原始命名） | **7/9**（缺 hips/head 名） | 7/9 | 9/9 | 9/9 | 9/9 | 9/9（需翻译表） |
| Unity Humanoid | 可映射，需别名 | 可映射，需剔控制骨 | 自动映射最顺 | 走 UniVRM 自动 | 走 VRM 导出器 | 不可直用 |
| 主要坑 | `.001` 多段同义、无 head/hips 名 | 控制骨混入会污染导出 | 侧别要从 token 里切 | 与 VRM1 名不同，升级要重映 | 最低调、最规范 | 锁定日文生态，VRChat 不认 |

## 三、结论：两层命名

1. **交付层 = VRM 1.0 槽名**（`hips`、`spine`、`chest`、`neck`、`head`、`leftShoulder`、`leftUpperArm`、`leftLowerArm`、`leftHand`、`leftUpperLeg`、`leftLowerLeg`、`leftFoot`、`leftToes`）。理由：它是唯一同时定义必填槽、且被 Unity Humanoid / UniVRM / VRChat 工程直接消费的规范；全小写、无前缀、侧别在词首，跨引擎不歧义。
2. **编辑层保留 `DEF-xxx.L/.R`**。Blender 的镜像、对称、顶点组名、我们现有工具（`rig_names.py`、`shots_compare.py`）都吃后缀 `.L/.R`；改成交付名反而要每次解析前缀。

中间加一层别名（`_rigcheck/rig_name_map.py`，20 个槽位 × 六族正则），只做名到槽的映射，不改骨、不改权重。

## 四、实测：15 件交付 GLB

- 按原始 `DEF-` 名直接数 Unity 必填槽：**7/9**，缺的是 `hips` 与 `head`——不是缺骨，是 Tripo 把根写成 `DEF-spine`、头写成 `DEF-spine.006`，名字对不上槽。
- 走别名表后：**15/15 全填满，0 重名**。映射：hips←DEF-spine、spine←DEF-spine.003、chest←.004、upperChest←.005、head←.006，四肢走 `.L/.R`。
- 代价：Tripo 脊柱有 7 段，Unity 只有 Spine/Chest/UpperChest 三个槽，多余段会被忽略；`neck` 无独立骨，只能并进 head。

## 五、局限

- VRM0 一列按规范写，仓内没有 VRM0 样本可实测；VRM1 只用 `fixtures/spring/min_hair_4j.vrm.glb` 验过 9/9。
- MMD 一列来自上游 `mmd_tools` 翻译表，未经 MikuMikuRig 实跑。
- `hips←DEF-spine` 是“根即髋”的近似；若以后 Tripo 给根加了位移骨，这一条要重判。

## 六、复现

```
python _rigcheck/rig_name_map.py --glb <交付.glb>          # 打 15 槽覆盖与逐槽来源
python _rigcheck/rig_name_map.py --glb x.glb --json out.json
```

## 七、实战驱动验证（12-10 补）

只对名字做映射不算数，必须转一根骨看皮动不动。新增 `_rigcheck/pose_probe.py`：按槽位解析骨 → 硬复位（`matrix_basis` 单位阵）→ 只转该槽 → 量骨尾位移、下游骨位移、评估后顶点的平均/最大位移。

同一件资产（茉子制服）在四种命名下各抬一次左腿（`leftUpperLeg` 绕 X 60°）：

| 命名 | 解析到的骨 | 大腿尾 | 膝 | 脚 | 顶点平均 / 最大 / 动过的比例 | 判定 |
|---|---|---|---|---|---|---|
| Tripo `DEF-` | `DEF-thigh.L` | 121.7 | 358.3 | 544.5 | 38.3 / 532.5 / 12.8% | PASS |
| Mixamo 34 骨 | `mixamorig:LeftUpLeg` | 205.7 | 433.6 | 478.4 | 17.6 / 480.4 / 6.0% | PASS |
| VRM1 改名 | `leftUpperLeg` | 121.7 | 358.3 | 544.5 | 38.7 / 532.5 / 12.8% | PASS |
| MMD 日文名 | `左足` | 121.7 | 358.3 | 544.5 | 38.7 / 532.5 / 12.8% | PASS |

（单位 mm；VRM1 / MMD 两列是把 Tripo 原件只改名、不改骨不改权重后导出再测，读数与原件逐位一致——说明改名本身不损形变。）

### 但"能抬腿"不等于"能动"

转 **根**（hips）60°，同一操作两种骨架给出完全不同的结果：

| 骨架 | 转 hips 后 膝位移 | 脚位移 | 判定 |
|---|---|---|---|
| Tripo `DEF-` | 0.0 | 0.0 | **ROOT_NO_LEG** |
| Mixamo | 234.2 | 506.1 | PASS |

根因在层级，不在名字：Tripo 交付骨架里 `DEF-thigh.L` 的 `parent=None`（腿链 `thigh → thigh.001 → shin → shin.001 → foot` 内部连通，但整条链不挂在 `DEF-spine` 下）。所以单腿抬起正常，**整身位移、转身、下蹲这类"根动腿随"的动作会让腿留在原地**；Mixamo 的 `LeftUpLeg` 挂在 `Hips` 下，正常。

`pose_probe` 因此把这一条单列成 `ROOT_NO_LEG` 判词，退出时和 `NO_WEIGHT`/`NO_FOLLOW` 一起报。

### 顺带修掉的一个映射 bug

改名半途的资产会同时存在 `spine` 与 `DEF-spine.002`。旧 `map_names` 按正则顺序走，`spine` 槽会被 `DEF-spine.002` 抢走（实测：改名为 VRM1 后 `spine` 仍解析到 `DEF-spine.002`）。已改为**标准名优先**（`hips/spine/…` 与 `下半身/上半身/左足…` 先命中），正则只作兜底。MMD 的 hips 有 `下半身` 与 `センター` 两种约定，都收进标准名。

### 复现

```
blender -b -P _rigcheck/pose_probe.py -- --glb <x.glb> --slots leftUpperLeg,hips --render out/
blender -b -P _rigcheck/rename_apply.py -- --glb <x.glb> --family vrm1|mmd --out y.glb
```

图：`交付现状样张/抬腿实战/抬腿实战_四格式.png`（四格式抬腿前后）、`转根实测_层级差异.png`（Tripo vs Mixamo 转根）。

## 八、骨架缝合：把扁平根骨挂回 spine（12-10 下午）

上一节证明抬腿没问题、转根腿不跟。修法不是改骨、不是改权重，只补父子边：`skeleton_link.py` 按语义表把 11 个散根挂回去，保持每根骨 armature-space 矩阵不变（实测 `max_abs_diff=0.000004`）。

10 条边（15 件交付 GLB 全是同一套 Tripo 模板，无跳过）：

```
DEF-thigh.L/.R    → DEF-spine
DEF-pelvis.L/.R   → DEF-spine
DEF-shoulder.L/.R → DEF-spine.005 (upperChest)
DEF-upper_arm.L/.R→ DEF-shoulder.L/.R
DEF-breast.L/.R   → DEF-spine.004 (chest)
```

### 8.1 效果：三项读数前后对比（15 件全过）

| 项 | 缝合前 | 缝合后 |
|---|---|---|
| 转根 60° 脚位移 | 15/15 为 0.0mm | 390.9–587.7mm，15/15 跟随 |
| 转腿 60° 脚位移 | — | 15/15 与缝合前**逐位相同**（单腿动作零回归） |
| 转脊柱 60° 手位移 | 15/15 为 0.0mm | 16.6–297.5mm，15/15 跟随 |

图：`交付现状样张/抬腿实战/缝合前后_转根.png`、`缝合前后_弯腰.png`。

### 8.2 归因：45° 读数变化来自哪一段

以茉子制服 45° 为例，分批连线做归因：

| 缝法 | 红线 | max |
|---|---|---|
| 原件 | 792 | 146.6mm |
| 只缝腿（4 条） | 792 | 146.6mm（逐位相同） |
| 只缝臂（6 条） | 1314 | 191.0mm |
| 全缝（10 条） | 1314 | 191.0mm |

结论：**腿链缝合零副作用；45° 读数的全部增量来自臂链**。原件"转腰时肩臂不动"把肩背过渡区的形变藏起来了，缝上之后才暴露。

### 8.3 15 件重测：旧基线有一半是假绿

口径同 P4（`--glb` 直导、`--baseline zero`、三节各转 1/3、红线 >2×gate），只多了一步"先缝合"。

| 资产 | 原 15° / max | 新 15° / max | 原 45° / max | 新 45° / max |
|---|---|---|---|---|
| 茉子 制服 | 452 / 48 | **696 / 64.7** | 792 / 147 | **1314 / 191.0** |
| 莲 常服 | 129 / 57 | **0 / 3.9** | 131 / 172 | **0 / 11.9** |
| 小春 私服(整) | 682 / 59 | **63 / 27.1** | 1722 / 177 | **286 / 85.3** |
| 小春 私服(分件) | 682 / 59 | **63 / 27.1** | 1722 / 177 | **286 / 85.3** |
| 丛雨 刀服 | 0 / 10 | 0 / 7.7 | 58 / 30 | 5 / 28.0 |
| 丛雨 制服 | 0 / 9 | 0 / 11.7 | 8 / 29 | **55 / 35.8** |
| 丛雨 私服 | 0 / 16 | 0 / 17.8 | 70 / 41 | **195 / 48.3** |
| 茉子 忍者服 | 0 / 10 | 0 / 5.9 | 16 / 32 | 0 / 14.6 |
| 茉子 私服2 | 0 / 7 | 0 / 5.5 | 9 / 23 | 3 / 18.2 |
| 芳乃 制服 | 0 / 9 | 0 / 13.1 | 77 / 34 | **133 / 45.8** |
| 芳乃 寝衣装 | 0 / 13 | 0 / 6.2 | 18 / 38 | 4 / 20.9 |
| 芳乃 私服 | 0 / 8 | 0 / 8.6 | 9 / 26 | 5 / 25.4 |
| 小春 甜品店服 | 0 / 15 | 0 / 5.0 | 63 / 49 | 5 / 22.0 |
| 小春 私服(tripo) | 0 / 13 | 0 / 3.3 | 876 / 60 | **0 / 10.7** |
| 芦花 私服 | 0 / 12 | **21 / 38.7** | 30 / 34 | **508 / 135.3** |

两类变化，方向相反：

- **下降（骨链断裂制造的伪撕裂）**：莲 129→0、obj8k 682→63、小春私服 876→0、甜品 63→5。原件里腿不跟，裙/腿留在原地而躯干转，接缝处被拉出假红线。
- **上升（臂链跟随暴露的真形变）**：芦花 0→21 / 30→508、丛雨私服 70→195、茉子制服 452→696、芳乃制服 77→133。这几件的肩背过渡区确实没有足够的权重/过渡骨。

所以 P4 那版"日常可用"至少 4 件是假绿（芦花、丛雨私服、芳乃制服、丛雨制服），真实结论要按缝合后的表。

### 8.4 建议

1. 腿链 4 条边无条件缝：零副作用、修掉"根动腿不跟"。
2. 臂链 6 条边也必须缝，但缝上后 5 件需要补肩背过渡权重或过渡骨（茉子制服、obj8k、芦花、芳乃制服、丛雨私服）。
3. 交付件是否换成缝合版待拍板；缝合版已导出到 `.work/linkfix_2026-12-10/*__linked.glb`，未覆盖 `rigcheck-dist` 原件。

### 8.5 复现

```
blender -b -P _rigcheck/skeleton_link.py -- --glb x.glb --out y.glb [--groups legs|arms]
blender -b -P _rigcheck/batch_link_probe.py -- --outdir /tmp/linked --json /tmp/blp.json
blender -b -P _rigcheck/shots_compare.py -- --glb y.glb --no-shot --baseline zero --pose "DEF-spine.001:x:15;DEF-spine.002:x:15;DEF-spine.003:x:15"
```

### 8.6 夹具说明（这到底在测什么）

**不是控制器。** 摆姿是 `pose_util.set_world(DEF-spine.001/.002/.003, "x", 15°)` 三节 FK 各 1/3，整套骨架 73 根里 0 条 IK、0 条约束；`.blend` 与 `.glb` 同源。之前出现过的 `COPY_TRANSFORMS` 是甜品店服那套 blend 的遗留，不是这一套。

**为什么看着怪。** 夹具是纯腰椎折弯：没有髋屈、没有膝关节、没有地面反力，三节同向叠加等于把上背当一根杆子掰到底。45° 是应力上限（找断点用），不是日常动作档位。真正的日常前屈是髋屈 30–50° + 腰椎分担，视觉上会自然得多。

**读数怎么读。** 红线 = 相邻顶点边长变化超过 2×gate 的边数（茉子 gate 8.92mm，即 17.8mm），橙线 = 门限到 2 倍门限之间。它数的是"这块布被拉开了多少处"，不是面积。

三档实拍（缝合版，茉子制服）：

| 档位 | 红线 | 橙 | max |
|---|---|---|---|
| 静息（zero 基线） | — | — | 5.4mm |
| 三节各 5°（共 15°，日常档） | 696 | 272 | 64.7mm |
| 三节各 15°（共 45°，极限档） | 1314 | 132 | 191.0mm |

图：`交付现状样张/形变夹具/夹具三档_静息15度45度.png`、`夹具说明_45度.png`（含上背特写与参数面板）。

## 九、出图工具：从"截图"到"能看懂的报告"

旧的出图只有一张 frame：人物占画面一角、没有门限/读数/档位、看不出在测什么。新增 `_rigcheck/shot_report.py` 把渲染帧变成报告图：

- **自动裁主体**：`shots_compare --alpha 1` 出透明底（配合 `--floor 0` 去掉地面），按 alpha 裁框；没有 alpha 的旧帧用四角中位色估背景。
- **角标自动读 metrics**：`--metrics` 传 `shots_compare` 的 `*_metrics.json`（与 `--frames` 等长，用 `-` 占位），每格自动排"红线 / 橙 / max / gate"。
- **缺陷热区**：`shots_compare` 现在把超阈边中点用 `world_to_camera_view` 投到像素坐标，写进 metrics 的 `hl_px`；报告图据此在裁剪后的图上点红点，不再依赖渲染管。
- **版式**：`--title/--sub/--foot` 三栏文字（标题、口令、图例），`--cols` 控列数，`--annot "idx:x0,y0,x1,y1|文本"` 画部位框。
- 顺带把高亮管半径做成参数 `--tube-mm`（默认 5mm）：2.2mm 在 960px 下只有 0.7px，图上等于没有。

产物：`交付现状样张/形变夹具/报告_三档_自动标注.png`（三档 + 红点热区 + 读数角标）。

### 9.1 密度图与聚焦（12-10 晚补）

散点会看得人眼花，换成密度图，并且只给一块区域：

- `--heat density`：投影点落进 `1/48` 网格累计，高斯平滑后按密度上红黄渐变，低密度透明；`--heat dots` 退回散点。
- `--focus auto`：按缺陷点包围盒裁一块再按目标高度重采样，边距取包围盒尺寸的 1 倍，保证肩/腰/头留得住；`--zoom` 再叠缩放。
- 画面宽度按标题/脚注折行算，脚注支持 `\n` 换行，避免文字被裁。

产物：`交付现状样张/形变夹具/聚焦_上背撕裂_密度.png`。

两个坑（已修）：① 密度图的点必须先乘网格尺寸再取整，否则全部落在 (0,0) 格，只剩左上角一团；② `world_to_camera_view` 之前必须 `view_layer.update()`，否则相机矩阵还是上一次位姿，热区整体偏移。

```
blender -b -P _rigcheck/shots_compare.py -- --glb x.glb --alpha 1 --floor 0 --outdir /tmp/r \
  --view side --gate 8.92 --pose "DEF-spine.001:x:15;DEF-spine.002:x:15;DEF-spine.003:x:15"
python _rigcheck/shot_report.py --frames a.png b.png c.png \
  --labels "静息|15°|45°" --metrics "- a_metrics.json b_metrics.json" \
  --title "…" --foot "…" --cols 3 --out report.png
```

## 十、自动裙骨插件实测（ColeHu/skirt_bone_generator，2026-12-10）

起因是抬腿 60° 时裙摆只挪 1.6mm、腿直接从裙里穿出（z 0.49–0.58 带，腿 535mm）。拿现成插件试了一遍，结论是**骨架能自动生成，但纯自动产物不能直接进交付**。

### 10.1 无头跑通路径

插件是三步 Operator（`auto_skirt.workflow_next` ×2 → `auto_skirt.build`），`finish_control_edit` 在无头环境返回 CANCELLED 也不影响 build。脚本化为 `_rigcheck/skirt_autobone.py`：

- 载入交付 GLB → 按网格连通岛筛裙片 → 进编辑模式选点 → 建 8 链 × 4 节骨 → 导出。
- 选点必须按岛，不能按 z 矩形框：矩形框会把大腿和上衣捞进来，链长从 0.322m 掉到 0.15m，8 条链覆盖高度参差。
- 岛条件：最低点 ≤ 0.52、最高点 ≤ 0.80、高度 ≥ 0.10m、最大水平半径 ≥ 0.115m。

### 10.2 测出来什么

| 项 | 读数 |
|---|---|
| 新增骨 | 32 根 `AutoSkirt_C00_R00 … C07_R03`，总骨 73 → 105 |
| 权重 | 105 组，归一化写入，`Armature` 修改器就位 |
| 抬腿 60°（不驱动裙骨） | 裙摆 mean 1.6mm，红线 809 / max 157.7mm —— 穿裙照旧 |
| 单链 `C03_R01` 局部 X 30° | 红线 271 / max 105.4mm —— 该片被掀起并在片内撕成百叶 |
| 8 链同转 30° | 红线 1570 —— 各链 Z 轴朝向不同，同角度互相对撞 |

### 10.3 三个坑

1. **链首节在躯干里**：8 条 `R00` 的 head 全在 z 0.991（头顶高度），只有 `R01` 落在裙段（0.74→0.50）。也就是说纯自动的骨链是从头顶穿到裙摆，动画师转整链会把上半身一起拖走。插件第二步（控制点编辑）本来就是给人调这个的，无头直跑等于跳过了最关键的一步。
2. **参数没生效**：`smooth_bone_chains=True` + `top_blend_height=0.25` 重新生成后，两次导出的 md5 完全相同（`d9f9e4a9…`），读数逐位一致。这两个参数在当前调用路径里没有进产物。
3. **插件不负责跟随**：抬腿时裙骨是静息的，要动画侧驱动（约束/关键帧）。glTF 不导约束，所以"裙随腿"只能在 DCC 里做，交付静态件救不了。

### 10.4 结论与用法

- 插件适合做**初版骨链**：省掉手工摆控制点的机械劳动，之后必须做第二步微调，把 `R00` 压回裙上缘（z≈0.75）。
- 纯自动权重在这件多片裙上梯度太陡（单链 30° 就 271 条红线），交付层要么二次平滑，要么按片重刷权重。
- 抬腿穿裙仍要靠"裙片扇区骨 + 动画跟随"解决，插件只是把骨给你了，不解决驱动。

产物：`交付现状样张/形变夹具/自动裙骨_插件实测.png`。
