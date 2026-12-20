# AGENTS.md · 3D 资产与 Rigcheck

## 按任务取上下文
- 一层总览看 `llms.txt`（一文件一行地图）；跨仓落点看 `REPO_MAP.md`；当前阶段与现役指针看 `ACTIVE.md`。
- 阶段、命令与阈值以 `.agents/skills/3d-asset-pipeline/SKILL.md` 为准；绑定与形变读 `.agents/skills/rig-binding/SKILL.md`；范围或归属不清时读 `.agents/skills/scope-grill/SKILL.md`。证据索引见 `docs/README.md`。只读本任务用到的条目。

## 主动执行与授权
- 在已授权范围内，自主完成可回滚的改动，用本地夹具验证，修复本次引起的回归并复测。达到任务验收条件再收工；已有失败与本次回归分开。
- 改变验收口径、破坏性操作、写共享权威台账、推送/开 PR/合并，以及创建或委派 ChatGPT Work 或 Codex 任务，均需明确授权；用户要求「每轮推 master」时即按该授权执行。
- 有可验证的新结果、回归或需要人决定的阻塞时更新；常规过程按需沟通。

## 六仓与资产红线
- 主仓以 Markdown 为主；模型字节只进资源区或成品区。生成源与参考图归 `rigcheck-assets`；绑定工程 `.blend`、权威 `asset.json` 与绑定侧日记（U1–U5 + S6；旧件 S4–S6）归 `rigcheck-dist`；交付派生 GLB 从工程重建，留在版本库之外。
- 代码归 `_rigcheck`，机读产物归独立的 `_rigcheck/reports`，绑定实验归 `rigcheck-binding`。操作以 skill 为准，经验与决策进 `docs/`，每类信息只维护一个真源。
- `_rigcheck/` 应是工具仓的正常 Git 工作树（`.git` 可为 worktree 指针；bare 对象库放在 `_rigcheck` 外，本机 `/home/user/dev/rigcheck-tools.git`，`_rigcheck/` 用 worktree/clone 注册）；更新只在 `_rigcheck/` 内 `git pull --ff-only` 或提交；主仓 hook 会自检并拒绝非工作树形态。
- 底模缺陷走局部重绘，修复后再绑定。已绑权重则冻结拓扑，只改骨与权重。开绑前按 `rigcheck_util.BUDGET_TIERS` 验预算；白模过闸后先选整模 UV 或拆分贴图。
- 绑定件和成品均过 `run.py splitgate`。交付数值以 `blender -b` 的导出件和 `glb_probe --out` 为准；GLB 是中间件，VRM 是交付格式（[ADR-010](docs/decisions/ADR-010-交付物定为VRM.md)）。
- 选版称「基准版」，附读数、复跑命令与局部重绘出口。

## 机器契约与回归
- 保持现有退出码、报告 schema、CLI 参数和机器可读输出兼容。判决遵循 `_rigcheck/core/verdict.py`；已采用统一出口的工具保留末行 `RESULT {json}` 及 `verdict`、`rc`，迁移时保留旧消费者依赖的标记。
- 收工前跑 `python3 _rigcheck/toollint.py --tier fast`（带缓存约 5 秒）；被拦时按输出末尾 `[tier-hint]` 的修法处理，`SKIP_PRECOMMIT` / `SKIP_PREPUSH` 只作最后兜底。改判据先写负控，新判据用 `python _rigcheck/rulebench.py --strict` 校验。
- 本机 `/home/user` 是 FUSE（每目录打开约 13ms）：全树枚举只用 `git ls-files`、`rg --files` 或显式剪枝（跳过 `.git`、`reports`、`.work`、`.gate_cache`）；在 `_rigcheck` 上裸跑 `find` / `os.walk` / `rglob` 一次是 10 秒级。热路径读盘按文件缓存，不每轮全量重读。
- 修缺陷先复现并留一条会失败的回归测试；基线变动记入 `debt`。
- 合成实验的模型族与条件正交，至少三族；自制指标至少跨两族验证，并避免用与受测模型同源的数据自证。
- 查看器沿用 `_rigcheck/defect_viewer/viewer.css` 的 `:root` design tokens，保留键盘焦点与减少动效支持。改组件使用既有 tokens；改 token 属于设计变更。

## Git 交付
- 唯一真源 `origin/master`：每轮开工/推送前 `git fetch` + `rebase`；不藏本地未推提交，发现先停下报告。
- 每轮通过 `toollint --tier fast/full` 后必须推送到 `origin/master`，让主分支和其他电脑立即可见；不留任务分支或本地分支作为最终交付。
- 推送前若 `origin/master` 已前进，先 rebase 并在自己的提交上解冲突、复测；保留他人提交原样，只改写自己的提交。
- 收工统一报告：HEAD、是否已进 `origin/master`、未推提交清单、门禁结果。

## 落盘与文档
- **归属迁移按批次批量做**：开工确认工作树基于最新 `origin/master`（先 `git fetch` 排除上游已迁目录），再选定本批多个可迁族一次性改完引用/台账/基线，统一过门禁后按路径暂存为一个提交推送；推送前再 `git fetch`，遇上游已迁本批个别族则采纳远端结果、其余族随本批推送，减少按族轮询与碎片提交。
- 只暂存和提交本次认领路径：`git add -- <本次路径>`、`git commit -- <本次路径>`。保留并行改动和校验闸门。
- 新文档保留「一句话 / 服役 / 来源 / 状态」四行头部；现行决策走 ADR 或 `ACTIVE.md`，证据按 `YYYY-MM-DD-<topic>.md` 入 `docs/`，历史编号段保持冻结。索引由 `run.py table --write` 生成。
- `ACTIVE.md`、`docs/003`、`docs/002`、`REPO_MAP.md` 与本文同一时刻由一路会话写入。改共享入口后跑 `python _rigcheck/run.py entrycheck`。

历史规则见 [旧版归档](docs/_archive/1019-AGENTS_旧版全量归档_2026-12-05.md)。
