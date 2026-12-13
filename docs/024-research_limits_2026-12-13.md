# 024 · 研究局限账：9 条，3 条已降级成闸

> 一句话：判据的真实瓶颈不在数量，在可证伪性与可移植性——负控覆盖率 17/46=36.96%、干净检出与本机差 15 处；本日把这两处做成 Gate A/B/C 并冻结基线，余 6 条记成可测的账
> 服役：现役
> 来源：本仓实测（2026-12-13，承接 022/023）
> 状态：12-13 建

> 本账不问「判据够不够多」，只问「现有判据能不能被证伪、能不能在别人机器上复现」。
> 每条局限 = 一个**可测指标** + 判定方式 + 当前读数 + 归属闸。写不出的就不是局限，是抱怨，不收。

## 0. 结论先行

本项目测定的真实瓶颈有两处，都不在判据数量上：

1. **可证伪性**：46 条 lint 规则里 17 条有负控（36.96%），其余 29 条即使判据写错、永远不再命中，读数照样是绿的。
2. **可移植性**：同一份代码，作者本机全绿、干净检出 `FAIL=2 ERROR=5`（15 处差异），全部来自环境偶然而非代码 bug。

本日已把这两处分别降级成可跑的闸：Gate A（cleanroom_audit）、Gate B（rulebench --check-coverage）、Gate C（check_thresholds --check），并冻结基线。下面 9 条里，L1–L3 已有闸，其余仍是账。

## 1. 局限清单

| # | 局限 | 可测指标 | 判定方式 | 当前读数 | 归属 |
|---|------|---------|---------|---------|------|
| L1 | 判据无负控 = 绿得没有证据 | 负控覆盖率 = 有负控规则 / 规则总数 | 覆盖率不得低于基线；新增无尺规则即红 | **17/46 = 36.96%**；29 条无尺（其中 12 条理由写「待补」） | Gate B ✓ |
| L2 | 阈值散落只在 9 个登记口径内可见 | 字面量散落处数（逐阈值 + 合计） | 判据失败即红；字面量总数只减不增 | 9 条阈值，字面量 **0** 处（4 CLEAN / 5 CONST_ONLY） | Gate C ✓ |
| L3 | 绿依赖作者本机 | 三类静态差异：未声明第三方 / 测试裸名 import / 依赖未入库文件 | 任一非空即红；裸名与豁免条数棘轮 | 三项均为 **0**；CI run `49069801823` 实跑 433 文件 **FAIL=0 ERROR=0**（6m08s） | Gate A ✓ |
| L4 | 干净检出仍有 ENV 漂移 | testrun 的 ENV/SKIP 数，CI 与本机对比 | 两侧 ENV 集合差异逐件归因 | CI `ENV=13` vs 本机 `ENV=7`（差 6 件未归因） | 未建闸 |
| L5 | 判据输入是夹具，不是真资产 | 覆盖真资产的判据条数 / 判据总数 | 逐条标注「夹具 / 真树 / 需要资产字节」 | viewer 契约 24 项全夹具；golden 120 张**无一张带发饰**（已由 test_head_hair_shape 补一维） | 部分 |
| L6 | 柔性部件绑定仍靠人写 spring spec | 自动生成 spec 的部件类型数 / 需要手写的部件类型数 | 逐部件类型盘点 | 裙 / 发 / 挂件全部手写 JSON（hello-3dneko 同样边界） | 未测 |
| L7 | 权重判据「搬了但没标定」 | 已外置条数 / 需按角色标定的条数 | criteria/*.json 每条是否有 why + 标定 profile | **已搬**：`criteria/skirt_gt.json` 4 条（吃腿率≤0.05 / 覆盖率≥0.9 / 腿吃裙≤0.2 / IoU≥0.75）；`claim_skirts.json` 2 套 profile（默认/标定）；只标定过 1 个角色 | 部分 |
| L8 | 跨轮 delta 有字段但无验收线 | `dojo grade --baseline` 的 Δ 是否进判词 | scorecard 必须含 delta 且超阈值即红 | **已实现**：`dojo.py --baseline` 输出 Δ 读数（第 341 行）；但 Δ 只打印，不参与 pass/fail | 部分 |
| L9 | skip 已分四类但没进闸 | obsolete / unclassified / 无期限 temporary 的件数；伪 skip（`print skip` + `return`）件数 | 上述三类计数只减不增 | **已实现** `skip_audit.py`（environmental / temporary / obsolete / unclassified + `# skip-until:` 期限 + 伪 skip 检出）；但**未接 CI、无棘轮**，跑不跑靠人 | 部分 |

## 2. 三条闸的口径（已落地）

### Gate A：干净检出三判据（`cleanroom_audit.py`）

- A1 依赖声明：第三方 import 必须在 `requirements*.txt` 里，或有理由地进 `ALLOW_EXTERNAL`（6 条，棘轮只减不增）。
- A2 测试自举：`tests/*.py` 用**裸顶层名** import 族件（`import baseline_store`）必须自己改 `sys.path`；包路径（`from core.eval import`）不算——testrun 的 `PYTHONPATH=ROOT:tests` 本就覆盖。
- A3 入库完整性：被 import 的仓内模块必须在 `git ls-files` 名单里。
- 读数：1475 个 py 文件，全树 **4.8s**（`git ls-files -co` 取清单 + 16 路并发读 + AST；rglob 单遍要 22s，沙盒盘每 stat 约 15ms）。

### Gate B：负控覆盖率棘轮（`rulebench.py --check-coverage`）

- 冻结 `NO_CONTROL` 29 条（每条必须写理由，空理由即红）；新增无尺规则即红；`CONTROLS` 里登记了已不存在的规则按陈账报红（本次抓出 `cli-fuzz`：toollint 里查无此规则名）。
- 覆盖率基线 36.96%，只许升；`--write` 才允许下调并记账。

### Gate C：阈值单源（`check_thresholds.py --check`）

- 7 种判读：CLEAN / LITERAL_SPREAD / DUP_DEF / MISSING_CONST / UNDEFINED_SPREAD / CONST_ONLY / SINGLE。
- 字面量总数冻结（当前 0）。**注意 0 是这 9 条登记口径的下限，不是全仓的下限**——见 L2 残余。

## 3. 残余风险（明确不假装解决）

- A2 只认「裸顶层名」。用 `importlib` 动态加载、或把族路径写进 `conftest`/sitecustomize 的写法，静态判据看不见。
- Gate B 的 29 条无尺里，「待补」占 12 条——棘轮只能防它变多，不能催它变少；真正的收敛要靠逐条造负控。
- Gate C 的 0 字面量说明的是「9 个已知口径已单源」，**未登记阈值的散落完全在视野外**（例如新写的 `0.42` 只要没进 THRESHOLDS 就永远不报）。
- Gate A 不执行被测代码，所以「import 得到但运行时炸」（缺数据文件、缺 bpy）不在范围内。

## 4. 采样纪律（沿用）

- 判据先写会红的测试（TDD），再改实现；负控 = 造一个最小违规，判据必须报红。
- 基线只减不增；放宽必须 `--write` 并在此账留一行理由。
- 读数必须带单位与量级（s / 处 / 条 / %），不接受「基本干净」。

## 4.5 12-13 收口：CI 从 7 红到 0

首个把三闸接进 CI 的 run 报了 7 个 ModuleNotFound（`mesh_tint` / `mesh_topo` / `rig_health` / `shell_bbox_match` / `rtree` / …）。逐条定位后全是**同一个病**：族迁移的修复被旧快照回退，而本机因 cwd/PYTHONPATH 侥幸能过。

- 4 件测试退回裸 import（`from mesh_tint import`）→ 恢复包路径，本机 4/4 rc=0
- 8 件根脚本同样退回裸 import（`batch_link_probe` / `hilite_render` / `paint_by_bone` / `preview_parts` / `sleeve_isolate` / `show_island` / `rename_apply` / `multipart_audit`）
- `hits_audit._ALLOW_HIT_FILE` 丢了 `shot_root.py`（12-13 改名：根 `shot.py` 与包同名互遮）
- `requirements-ci.txt` 丢了 `rtree`（`test_proximity` 唯一 FAIL）

**判据升级**：A2 原来只看「有没有 `sys.path.insert`」，把「插了仓库根、却 import 族件」判成已自举——这正是 CI 假绿的形态。现在解析 insert/append/切片赋值里的路径片段，要求**族目录名或同族某件的 `<件>.py`** 出现；`registry.find_script(...,"x.py").parent` 这类动态写法同族放行。升级后对旧 HEAD 复跑：5 个裸名（与 CI 红项一一对应），对新 HEAD 0。

最终 run `49069801823`：gate 6m08s / bpy-bind 43s / **0 error**（2 warning 是 Node 20 弃用）。

## 5. 下一步排序（按性价比）

1. **L4 ENV 归因**：把 CI 与本机的 6 件 ENV 差异逐件写进 testrun 报告，判「环境缺件」还是「测试写死了本机路径」——这是当前最贵的一条：ENV 差异会让「干净检出绿」继续打折。
2. **L9 skip_audit 进闸**：把四分类接到 CI，冻结 obsolete / unclassified / 伪 skip 件数（工具已写好，缺的是调用点）。
3. **L1 补负控**：29 条里挑「理由=待补」的 12 条，每周补 3 条。
4. **L8 让 Δ 进判词**：`dojo --baseline` 的 Δ 目前只打印；加每指标 Δ 上限，超限即红。
5. **L7 逐角色标定**：`claim_skirts.json` 只有 2 套 profile、只标定 1 个角色；按资产扩 profile 并用 `skirt_gt` 的 score 回归。

> 12-13 复核记录：L7「权重判据散在函数字面量」与 L8「dojo 无 --baseline」在写本账时已不成立（前者已外置到 `criteria/skirt_gt.json`，后者 `dojo.py:341` 已输出 Δ）；L9「无 skip 审计」同样已不成立（`skip_audit.py` 已把 skip 分四类并抓伪 skip）。本账据此改为「搬了但没标定 / 有 Δ 但没进判词 / 分了类但没进闸」——三处都是**工具存在、调用点缺失**，这正是 L1 那条「闸不跑等于没有」的第三次复现。
