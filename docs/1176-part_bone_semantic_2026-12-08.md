# 1176 部件-骨语义白名单：五层判据之外的那一层

> 一句话：权重和=1、绑定正常、覆盖完整、契约一致，仍然可以是**合法但错**的——长发挂在手臂上，所有判据都通过。这一层只能靠白名单。

## 1. 判据

按对象 + 区域给「允许骨族」，逐顶点权重检查，不在此列即违规。

| 对象 | 区域 | 允许 |
|---|---|---|
| `Body_hair` | 袖口外 | `DEF-spine.006`、`hair_01`、`hair_02`、`DEF-spine.005` |
| `Body_hair` | 袖口内（z 0.53–0.66 且 \|x\|>0.07） | `upper_arm/forearm/hand/palm/shoulder/thumb/f_*` + `DEF-spine.*` |
| `HeadShell` | 全部 | `DEF-spine.006` |

## 2. a2 / a3 对照

| 文件 | 判词 | 违规骨类 | 最大项 |
|---|---|---|---|
| `stageB_a2` | `FAIL_SEMANTIC` | 12 | `DEF-upper_arm.L` 1,689；`head` 1,551；`DEF-upper_arm.R` 1,273；`DEF-shoulder.R` 709；`HeadShell head` 482；`DEF-breast.R` 352 |
| `stageB_a3` | `FAIL_SEMANTIC` | 12 | `DEF-thigh.R` 43；`DEF-spine.001` 31；arm 族 ~150 |

a2 是真错：头发大范围挂上臂、肩、胸，且 `head` 是死组。a3 的 arm 族残留可归因为**袖口选取口径**——按面选（719 面 → 顶点并集）比按盒选（420 顶点）大，面内盒外那圈顶点保留了原 arm 权。真正语义可疑的只剩 `DEF-thigh.R 43` / `DEF-thigh.L 8`（长发下摆挂大腿，heat 遗留）。

## 3. 两个必须记下的坑

**坑一：第一版在 a2 上假通过。** `run_semantic` 起初只扫「带 Armature modifier 的网格」，而 a2 的 `Body_hair` 正是没 modifier 的那件 → 不在扫描集合 → 判 `OK`。这与整个任务的主题同源：**不可判 ≠ 已验证正确**。修法：语义扫描不看 modifier，只按对象名取；并且规则表里的对象若不存在，报 `missing_objects`，不许空集通过。

**坑二：白名单会漏项。** 第一版 cuff 只列 `upper_arm/forearm/hand`，a3 立刻报 `DEF-thumb.*` 111/109/98…；补了指骨后又漏 `DEF-palm.*`、`DEF-shoulder.*`。白名单是人工知识，漏一项就误报一项，必须靠失败样例回灌。

## 4. 这一层为什么必须单独存在

前五层都在问「是否一致」：权重和一致、矩阵一致、覆盖一致、预测与实测一致。这一层问的是「是否该如此」。a2 的所有数值都能自洽，只是语义荒谬——没有任何通用检查器能推出「头发不该跟手臂」，只能由人写成规则。

## 5. 用法

    blender -b x.blend -P _rigcheck/bind_audit.py -- --semantic

## 6. 待办

- a3 `Body_hair` 上 `DEF-thigh.*` 51 顶点、`DEF-spine.001` 31 顶点需清洗（归到最近 hair 骨并归一）。
- 白名单目前硬编码在脚本里，应外置为 `bind_rules.json`，按资产可配。
