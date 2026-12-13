# VRMify 实弹对照（2026-11-27）

> 一句话：VRMify 转存量资产为什么不行
> 服役：现役
> 来源：本机实跑 + 读码
> 状态：11-27

> 回答一句质疑：「连 autorig 之类的外部项目都没看就闷头干？」——
> 实际情况比这句话复杂：autorig 那条线（Rigify / 骨热权重）在本项目**早就实弹过并用闸门打回过**，
> 见根目录 `100-AUTORIG_TRIALS.md`（并行会话 2026-11-27 20:05 整理的决策记录，含 Rigify 工程与量测数据）。
> 本文补的是另一条空白：**VRMify 此前只盘点、零实弹**，这次真跑了一遍。两份记录结论一致，见文末。

## 先纠两个错

1. **丛雨没有 PMX。** 项目里只有 `.blend` / `.glb`；全盘 197 个 PMX 全在
   `D:\GameDev\【模之屋】泳装-夏装pxm模型合集`，无千恋万花系。
   `006-AI_PIPELINE_NOTES.md` 待办里「拿丛雨或独角兽的 PMX」是抄来的错误前提，本次改用合集内真实 PMX。
2. **VRMify 仓库找到了**：https://github.com/JiGuang283/VRMify · GPL-3.0 · 纯 Python（标准库即可转换，
   GUI 依赖 pywebview/Pillow 可选）· 120 commits · ~79 stars。已克隆到隔离目录
   `D:\GameDev\_external_repos\VRMify`（不进项目 git）。`005-VRM_TUTORIAL_PIPELINE.md` §4.8 的「仓库地址未知」可勾掉。

## 实验设置

用同一个 PMX 分两组，两边跑**同一套 rigcheck 探针**，排除样本差异：

| 组 | 路径 | 命令 |
|---|---|---|
| A 现成件 | PMX → VRMify CLI → `.vrm` | `python convert/pmx2vrm.py model.pmx -o model.vrm` |
| B 基线 | 同一 PMX → Blender mmd_tools 导入 → glTF 导出 → `.glb` | `pmx/pmx_roundtrip.py` |

样本：**米雪儿-踏雪飞猫**（从 `pmx_survey.json` 184 个已读 PMX 里挑的规格适中件）
= 28,885 顶点 / 38,738 三角面 / 195 骨 / 47 表情 / 91 刚体；面骨比约 199，属正常区间。

产物（均在隔离目录 `D:\GameDev\_external_repos\VRMify\_trial_out\`，不污染资产目录）：
`michelle.vrm`、`michelle_pmx_roundtrip.glb`、`rigcheck_gate.json`、
`rigcheck_deform.json`、`rigcheck_deform_pmx_baseline.json`。

## 结果

### 结构闸门（`glb/glb_gate.py`）：VRMify **PASS**

| 项 | VRMify 输出 |
|---|---|
| joints | 145（PMX 195 → 合并 6 根付与骨、删 50 根无效控制骨） |
| triangles | 38,738（**只转格式、不降面**，与输入相同） |
| 权重和 / 未加权顶点 | 全部 1.0 / 0 |
| max_influences | 2 |
| 面/骨比 | 267（对照：丛雨 84,000；VRoid 参考 173） |
| 扩展 | `VRMC_vrm` / `VRMC_materials_mtoon` / `VRMC_springBone`（11 链 / 40 碰撞体） |
| VRMify 自带 QA | 0 错误（含官方 JSON Schema 校验，补装 jsonschema 后通过） |

### 形变闸门（`glb/glb_probe.py --poses`）：两边**都挂**

| 指标 | A · VRMify | B · PMX 往返基线 |
|---|---|---|
| 身高 / gate | 1.600 m / 14.4 mm | 1.652 m / 14.9 mm |
| 单骨姿态 | 870 | 1,482 |
| 超线姿态 | **325 / 870（37.4%）** | **363 / 1,482（24.5%）** |
| 单骨最坏 | 71.28 mm（上半身 Y-45°） | 78.99 mm（下半身 X-45°） |
| 复合姿态超线 | 28 / 48 | 23 / 48 |
| 复合最坏 | 71.28 mm（torso_twist Y-45°） | 72.86 mm（torso_twist Y-45°） |

## 结论（不粉饰）

1. **现成工具的结构产出确实健康。** VRMify 出件在自研结构闸门下 PASS，面骨比 267 远好于手上那批
   143 万面老资产。这条得认——「不用现成的」不能再拿结构质量当借口。
2. **形变超线不是 VRMify 引入的。** 源 PMX 经 Blender 往返同样挂 24.5%，且峰值更高（79 mm）。
   MMD 模型的裙摆/头发本来靠刚体物理，转成纯 FK 骨架后单骨 ±45° 必然拉爆——这是格式固有代价。
3. **VRMify 相对基线还略差一档**（37.4% vs 24.5%，复合 28 vs 23）。它合并付与骨、删除控制骨后，
   权重并入主骨，单骨转动会带走更多顶点。这是「清理骨架」换来的副作用。
4. **VRMify 自带 QA 只验结构和 schema，完全不验形变。** 0 错误的输出在自研闸门下照样 325 条超线——
   这就是 rigcheck 的生态位：不是替代现成工具，是补它不测的那一段。
5. **和 `100-AUTORIG_TRIALS.md` 对上了**：那份记录里 Rigify 31 骨在交付口径下 146/186 超线、复合 42/42、
   最坏 333.9 mm，全面差于自建 24 骨；本次 VRMify 也是结构 PASS、形变挂。
   两条独立实验指向同一结论——**现成绑定工具解决的是「没有骨架」，不是「骨架里没有发丝/裙摆/大袖骨链」**，
   而这正是这批老资产的病根。该用现成的场景见那份文档的第七节决策表。

## 下一步

- 把这条对照结论回填 `006-AI_PIPELINE_NOTES.md`：VRMify 已实跑、丛雨 PMX 前提纠正、方案 1 的文档桥仍未做。
- 真要用 VRMify 出 VRM，形变得靠 `deliver` 的 `known_limits` 如实标注，别拿「官方 QA 0 错误」当合格证。
- 未验证项：丛雨/独角兽无 PMX，无法回答「这四个老资产走 VRMify 会怎样」；只能拿 FBX/GLB 走别的入口，属另一条实验。
