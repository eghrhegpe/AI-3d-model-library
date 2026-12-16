# assets-3d-model — 3D 资产全平台共享区

> **本文件只放红线与路由，不再是操作手册。** 怎么做（阶段、命令、判据、阈值）在项目 skill 里；
> 为什么（试验、决策、读数）在 `docs/` 里。冲突时以 skill 为准，与 skill 冲突即视为本文件过期。

## 三层事实源（2026-12-05 收敛）

| 层 | 位置 | 装什么 | 不装什么 |
|---|---|---|---|
| **操作（唯一）** | `.agents/skills/3d-asset-pipeline/`、`rig-binding/`、`scope-grill/` | 阶段判定、一条命令、判据阈值、闸门清单、SOP | 试验叙事、读数快照 |
| **证据** | `docs/`（索引 `docs/README.md`） | why、A/B 对照、决策 ADR、逐资产验收 | 操作步骤（只在被 reference 引用时出现） |
| **红线** | 本文件（≤70 行，`run.py entrycheck` 卡） | 违反即停的 10 条 + 入口路由 | 长表格、教程、历史 |

skill 住隐藏目录 `.agents/`（`ls` 看不见，直接 Read；`git ls-files .agents` 列全部条目——数量不写死，会漂）。

**开工第一读**：`SKILL.md` 判阶段 → 对应 `references/*.md` → 需要证据再跳 `docs/`。

## 十条红线（违反即回滚，细节全在 skill）

1. **底模先干净再往下**：生成件有缺陷 → 让用户局部重绘，修好再进绑定。
2. **已绑权重的资产拓扑冻结**：先查权重；有权重就只改骨与权重（`docs/1004`）。
3. **预算门禁**：面数与骨数按 `rigcheck_util.BUDGET_TIERS` 四档（pc / mobile / vrchat-pc / quest），过门禁才开绑。
4. **数值只认 `blender -b` + 导出件**：`.blend` 视口 ≠ 引擎；交付数字只认 `glb_probe --out`。交付腿是 `.vrm`（VRM 1.0 容器 = glTF 二进制，读数口径不变，[`ADR-010`](docs/decisions/ADR-010-交付物定为VRM.md)），`.glb` 起作中间件。
5. **白模只放行到分支**：A 整模 UV→贴图 / B 拆分→直接贴图，二选一；进绑骨前先定分支。
6. **拆分形态是出口硬条件**：绑定件与成品都要过 `run.py splitgate`（G1–G6，`docs/1018`）。
7. **选版说「基准版」不说「最优」**：读数 + 可复核命令 + 留局部重绘出口。
8. **六仓分治**：模型字节只进资源区/成品区；主仓只收 `*.md`；glb 是派生产物不入库。
9. **结论只写一处**：经验进 `docs/`，读数进 `_rigcheck/reports/`，操作进 skill；同一条不抄第二份。
12. **合成数据的族与条件必须正交、且至少三族**：用 `i%4` 定头型、`i%2` 定条件，两者完全混杂，四族各只落在一个条件里——量出的差异分不清是头型还是条件造成的（本轮差点据此得出反结论）。凡是"用自家数据刷出来的指标"，先在**两族以上**都成立才算成立；模型族与数据族同源（椭圆数据验椭圆拟合）时，赢了不算赢。
11. **先证明尺子能用，再动代码**：新判据随件附负控（`python _rigcheck/rulebench.py --strict` 认声明），基线变动进它的 `debt` 段；修缺陷先写一条会红的测试，红了再修（TDD）。
10. **提交纪律**：改动全交不犹豫；**`git commit -- <本次路径>`，不用 `git add -A`**（并行会话的文件会被一起吞，本仓已 8 次，见 `docs/decisions/ADR-011`）；message 写清、红项写进汇报；提交不是质量门。

## 路由

| 我要… | 去哪 |
|---|---|
| **现在在哪、下一步读哪几篇** | **`ACTIVE.md`**（活性层唯一入口：1 条当前指针 + 12 篇必读；`entrycheck` E21 守） |
| 这活做不做、值不值、退路在哪、口径该问谁 | `.agents/skills/scope-grill/SKILL.md`（四问 D1–D4 + 反问归属 D5） |
| 判断这活现在处于哪一步、跑哪条命令 | `.agents/skills/3d-asset-pipeline/SKILL.md` 阶段决策表 |
| 绑骨、形变、绑定侧闸门 | `.agents/skills/rig-binding/SKILL.md`（八条硬闸 + 阶段决策表） |
| 六仓落点、提交前自检 | `REPO_MAP.md` |
| 这个坑踩过没、当时怎么判的 | `docs/README.md` 索引 → `docs/001` / `docs/149` 闸门与死路总表 |
| 全树现状（不开 Blender） | `python _rigcheck/run.py status`；单件 `run.py brief . --asset X` |
| Blender 可执行文件在哪 | `run.py status` 的 `BLENDER` 行；`~/dev/_tools/blender-5.2.5-linux-x64/`（PATH 无，代码统一 `blender_path.try_find()`，勿写死） |
| 找哪件工具干这件事 / 查 clearance 真深度证据 | `python _rigcheck/agent/agent_cli.py search <关键词>`（`pairs`/`evidence`/`specs` 同入口；MCP 同实现 `_rigcheck/mcp_serve.py`，见 llms.txt） |
| 这个坑是不是已知、至今没修 | `docs/critiques/README.md`（锐评台账，机读 `_rigcheck/reports/critique/ledger.json`，`run.py critique`） |

## 写法规矩

新坑只写「一行触发器 + 指针」，超过 3 行下沉 `docs/`；新建 docs 必带四行头部（一句话/服役/来源/状态），
索引由 `run.py table --write` 生成，手改生成块由 `docslint` 判红。

新文档先问一句「它改变动作吗」：改变 → `docs/decisions/` 的 ADR 或 `ACTIVE.md` 必读；只是读数/对照 → 按
`YYYY-MM-DD-<topic>.md` 进 `docs/`，并在 `ACTIVE.md` 之外留档。递增编号段冻结在 1145（四位数段已被 `docs_lint`
判「无三位前缀」），新文档不再领号。共享文档（`ACTIVE.md`、`docs/003`、`docs/002`、`REPO_MAP.md`、本文）
同一时刻只由一路会话写入，改完立刻跑 `python _rigcheck/run.py entrycheck`。

> 收敛前的 196 行全量原文归档在 `docs/1019-AGENTS_旧版全量归档_2026-12-05.md`——任何一条被删的触发器都能在那查到出处。
