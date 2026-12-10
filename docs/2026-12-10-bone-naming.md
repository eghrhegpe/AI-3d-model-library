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
