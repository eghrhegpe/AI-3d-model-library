# 硬规矩（always-on 的少数，进任何阶段都先扫一眼）

来源：`AGENTS.md` §硬规矩 / §死路表 / §目录约定 / §提交纪律，证据落 `docs/`。

## 宪法级（违反即回滚）

- **六仓分治**：主仓只收方法文档 `*.md`；`_rigcheck/`（rigcheck-tools）脚本与 `_rigcheck/reports/`
  （rigcheck-data）读数各自独立 git，改工具代码必须在 `_rigcheck/` 单独提交；资源区收生成侧不变量
  字节（生成源/参考图），成品区收权威台账+Release 成品，绑定石山收试验脚本。
- **文档分工**：经验/报告/决策一律 `docs/*.md`；`_rigcheck/reports/` 只放 json/png 读数与渲染。
  同一结论只写一处，冲突时以 `docs/README.md` 索引指向的那份为准。
- **写法规矩**：新坑只写「一行触发器 + 指针」，证据叙事落 `docs/`；条目超过 3 行就下沉（`docs/149`）。
- **每轮一个主问题**：先写范围/停止条件/读取预算，按需读，一次取一片。
- **部位验收只认本段图**：说某条腿/某只脚没问题，必须有 `run.py limbprobe --bone <该段>` 的三联图；
  拿全身图代替就是没验收（`docs/1022`）。`MODE raw(...)` 表示控制层空转，不算通过。
- **对照只动一个变量**（`179` §7.3）：面数/骨数/骨架体系一起改就归不了因——先记账选型的代价，
  再补单变量对照；反向的配套条款是 **「单变量最优不可加」**（`003` / `601`）：参数互相作用，
  每组候选必须跑完整组合，单变量梯度只作线索。
- **中文文件名搜索不可靠**：优先用 `run.py brief/status` 入口，别依赖 Glob/grep 猜中文深层路径。
- **提交纪律**：全交不犹豫；但注意 `*.png` 被 `.gitignore` 排除——证据图若需公开 clone，
  必须加白名单或改指未忽略的图（历史遗留失败见 docs/714 §六）。
- **脚本收敛纪律**（`136`）：先 diff 确认差异只是配置级才合并；差异里混进逻辑的一律不合并（宁留两份）。
  收敛后**必须跑哈希对拍**——「逻辑看起来一样」不算证据，只有逐字节相同才算。
  **改公共脚本＝改所有件的产出**：改前跑一遍对拍、改完再跑一遍；原脚本归档 `_orig/`、原地留薄壳保旧调用路径。

## 命名法规（docs/148）

- 生成源目录用规范名 `生成源（tripo3d-p2）`，**不加服装后缀**；服装归属由路径层级 + 
  `status.json.generations[].outfit` 表达（docs/713 B 方案）。
- 四变体放 `{v1,v2,v3,v4}/`，**不把某版改名成「最优/最终」**——状态词会过期。
- 选版结论写进 `asset.json.files.gen_version/gen_fbx/gen_obj`（docs/714/717），可替换。
- 交付件落成品区 `rigcheck-dist/<资产>/<服装>/绑定工作区（<生成线>）/`，权威 `asset.json` 同址；
  `files` 指成品区仓内相对路径（docs/740）。

## 闸门速查（判据不在这里，只给落点）

> 本表原先重抄了每条闸的判据与处置，与 `SKILL.md` §九条硬闸重叠 7 行（`docs/826`）。现在每行只指落点：
> 判据改在那边改一次，这里跟着自动对。

| 闸 | 判据在哪 |
|---|---|
| 面数/骨预算 | `SKILL.md` §九条硬闸 3（真源 `rigcheck_util.BUDGET_TIERS`） |
| 焊接 | [s3-white-model-check](s3-white-model-check.md) §判据口径 |
| 权重保护 | `SKILL.md` §九条硬闸 2 |
| 形变 | [tutorial-deform-attribution](tutorial-deform-attribution.md) |
| 贴图 | [s5a-texture-first](s5a-texture-first.md) §硬前提 |
| 白模 → 网页 UV | `SKILL.md` §九条硬闸 7 + [s3-white-model-check](s3-white-model-check.md) §出口硬闸 |
| A 整模 UV → 贴图/PBR | `SKILL.md` §九条硬闸 8 + [s4a-smart-uv](s4a-smart-uv.md) §口径句 |
| B 拆分件 → 贴图 | [s4b-cloud-split](s4b-cloud-split.md) |
| 白模 → 分支 | `SKILL.md` §九条硬闸 6 |
| 拆分形态 | `SKILL.md` §九条硬闸 9 + `run.py splitgate`（`docs/1018`） |
| 归档命名 | [export-naming](export-naming.md) |

## 死路表（踩过，别再撞）

- **A-pose 不做**：一律 T-pose；侧视严格 90°、单眼可见、双脚对齐；袖子与躯干留缝（`docs/708`）。
- **混元已弃**：单图/多视图不做，以 Tripo P2 为准（`docs/711` 路径已失效）。
- **0 UV 不是缺陷**：P2 白模多数零 UV——零 UV 单网格件先 Smart UV 再贴图，拆分件直接贴图，源件带 `vt`+basecolor 直用（三类判据见 [s3-white-model-check](s3-white-model-check.md) 出口第 0 条）。「白模不错就去绑骨」是跳级。
- **Tripo 局部重试**：每版本 3 次、只在白模阶段、进 UV/贴图即作废；默认不用（芳乃四次全负，它不读参考图）；下载前手选「当前版本」，重试件不覆盖原始版（归档 `智能网格/` 保底）。决定在 S3 做——[s3-white-model-check](s3-white-model-check.md) §局部重试窗口，证据 `docs/729`。
- **格式分工**：Tripo 官方推荐 FBX 存骨架/动画，项目交付走 GLB；FBX 只在引擎点名时导，且要修旗标与动画名（`docs/114`）。生成端骨架只作预览/动画源，不进交付。
- **「居家服」已更名「私服」**：新放上来的正版「居家服」是第三套服装，两套并存（`docs/714` 顶部注记）。
- **查看器源码分片读**：先读 `docs/105` 契约 + `docs/146` 改前改后证据。

## 三条方法级红线（2026-12-05 从 AGENTS 迁入，原文件已归档）

- **数值只认 `blender -b` + GLB 读数**：GUI 有状态（丛雨 Idle 曾读成 689mm，真值 93.3mm）；`.blend` 视口≠引擎（修改器栈不导出），交付数字只认 `glb_probe.py --glb --out`。
- **先写三行预检再上新工具**：①工具前提假设（岛数/件数/格式/拓扑来源）②本资产差在哪 ③预期产物与验证口径。依据：OpenAGI 反投跑通全链才发现 1,294 碎岛 vs 少岛假设不匹配，全白跑（`docs/404`）。
- **量任何东西前先认「当前指针件」**：交付件是 `asset.json.files.glb`，文件名≠指针（同目录并存不同骨架的 `*_sym_animated.glb`），拿错全废。
