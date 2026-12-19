# 196 · 锐评查看器架构（销账队列视图）

> 一句话：**锐评查看器架构**：台账从只读表格升级为「结论账」形态工作区（`sec=crit` 三视图 tab，本轮落地销账队列）；schema 升 2 的留痕/空壳指标设计 + 只读销账（可复制 CLI）+ 契约与 a11y 闸
> 服役：证据
> 来源：本机实跑（迁移自证、双闸、浏览器截图存证）
> 状态：12-01

**2026-12-01 定。** 锐评台账从「只读表格」升级为「结论账」形态的**锐评工作区**：
按**问题**组织（不是按资产），把「结论—证据—事实」三者对齐，让存量挂起项能被高效核销。
本轮先落地**销账队列**一个视图验证交互成立，数据层按需补齐；另两个视图下一轮。
前置：`docs/194` §七（锐评台账进控制台，只读表格）、`docs/196` 之前的台账迁移见本文 §二。

## 一、动机：表格形态兑现不了台账的真正用途

`docs/critiques/README.md` §三 明写「这一节是台账的真正用途」，但未结清清单在界面上是一张
平铺表格，看不出**哪条先做、做完会怎样**。本机实算（`infrastructure/reports/critique_log.py api_view`，2026-12-01）：

- **27 轮 / 230 条发现 / 51 条未结清**（域分布：工具 34 · 文档 10 · 流程 7——从未覆盖过的域：绑定/动作/贴图）。
- 结清时点不可追溯：存量 `status_at` 迁移前仅 2/230，状态变更就地覆盖，「当初提的 10 条实现了没有」无法回归。
- 数据层零结构化：finding 字段并集 11 键、**零数值字段**，峰值/超线边等全埋在 `claim` 散文里；
  资产维度几乎不存在。

目标不是多加一张表，而是让台账**可自证**：每条结清动作有留痕、每条挂起项有「先做哪条」的排序依据、
每个结论有可核销的证据链接。

## 二、设计决策

| 决策点 | 定案 | 依据 |
|---|---|---|
| 落点 | **台账页内三级工作区**（`sec=crit` 下三个视图 tab） | 阶段轴 rail 语义是 S0–S6，锐评是跨阶段元工作，单开顶层项破语义；`D_TAB_SPECS` 已是同形范式，复用 |
| 写出口 | **只读 + 生成可复制销账命令** | `docs/141` 红线④；AGENTS「界面与页面脚本一律不许写台账」不用改。页面因此无写接口、无鉴权、无审计 |
| 数据层 | **schema 升 2**：`status_history[]` 追加式留痕 + 可选 `metrics{}` + `assets[]` | 追加式不破坏 `claim` 原文；`metrics` 只加空壳不填数（绝不从散文正则抽数回填 = AGENTS「机器数字不手抄」） |
| 范围 | **先做销账队列** | 51 条存量是唯一有行动价值的部分；先验证交互再铺视图，返工面小 |

架构：

```
CLI 唯一写路径 ─▶ infrastructure/reports/critique_log.py（schema 2）─▶ ledger.json
                                                   │ api_view（只读）
                                                   ▼
  界面（只读）─▶ GET /api/critique ─▶ 台账页 sec=crit → 视图 tab
                    [销账队列] [结论·事实] [覆盖与轮次]
                    销账动作 = 生成 CLI 命令 + 一键复制（不写台账）
```

**核心不变量**：界面**永不写台账**。销账按钮产出填好参数的 `infrastructure/reports/critique_log.py --set-status`
命令供人复制执行。**`--landed` 不预填**——`landed` 只指已落地，预填未执行的方案正是
R7-F15 记录的「把计划写进 landed」同款错误；命令里的 `--note` 留占位符让人填落地说明。

## 三、数据层（schema 2）

**`status_history[]`（追加式结清留痕）**：每条 finding 增 `[{status, at, by, note?}]`，按变更顺序追加。
首次迁移：存量只有当前状态，初始化为**单元素** `[{"status": <当前>, "at": <轮次日期>, "by": "migrate"}]`
——不伪造历史时点。`status_at` 保留为兼容字段，由 `status_history[-1].at` 回填。
`by` 取值：`cli`（`--set-status`）/ `migrate`（本次迁移）。实测 230/230 全覆盖。

**`metrics{}`（结构化数值）**：只加空壳。存量条目缺省 → 界面显示「未结构化，不能自动对账」。
回填器本轮不做（等探针侧结构化，不手抄散文数字）。实测存量 0 条有值。

**`assets[]`（资产归属）**：由 `evidence`/`landed`/`plan` 路径反解资产目录名，标为**推断值**。
实测存量 0 条反解出（迁移未强制生成，留待写路径确认）。

**写路径补全**（R23-F3/F4）：`--edit-finding <id>`（改 claim/category/tier/evidence）、
`--add-finding` 写时逐条校验证据路径存在性（剥 `:行号`）、`--id` 缺省自动分配 `R{轮次}-F{next}`。
`_rigcheck/tests/test_ledger_metrics.py` 写路径测试 0 → 5 类（39 项全绿）。

**迁移自证**（`--migrate-history`，幂等）：连跑两遍 `ledger.json` deep-equal；
迁移前后 `claim`/`landed`/`plan`/`evidence` 四字段逐字节相等（临时脚本验完删）。
**不碰**原文，只加派生字段。

## 四、API

`GET /api/critique`：**无参数 = 现状返回**（不破坏既有契约与前端缓存键）。
加 `?view=detail&id=…` 单条详情分支（`?view=index` 显式等价无参）。
`api_view` 新增：`open_by_age[]`（销账队列数据源，按挂起天数排序）、`assets[]`、
`status_history[]`、`metrics`、`has_history`（区分「有留痕」与「迁移补的」）。
`is_open` 判定口径不改；`age_days` 由 `status_history` 推导，不新增状态语义。
`viewer/viewer_serve.py` 顶部 API 清单同步（AGENTS 要求）。

## 五、界面：销账队列视图

`sec=crit` 从「5 筛选 + 3 表」改为**视图 tab + 主视图**。三个 tab 配置驱动
（`C_TAB_SPECS`，与 `D_TAB_SPECS`/`V_TAB_SPECS` 同形）：

- **销账队列**（本轮唯一 live）：按「先做哪条」排，不按时间排——
  ① 挂起时长（`age_days`，拖越久越前；None 排最后）② 有 plan 优先
  （51 条里 44 条有 plan、7 条连 plan 都没有，显式标「无计划·需先补方案」红色）
  ③ 同域聚类（工具/文档/流程三簇）。排序源 `critQueueSort` 与服务端 `open_by_age`
  口径逐条对齐，防筛选后顺序漂移。
- **结论·事实** / **覆盖与轮次**：置灰 + 灰条写明理由（不做半成品）——
  前者：存量 230 条 `metrics` 全空、数值全埋散文，只能做「可靠判定」（证据/资产目录还在不在），
  做不了数值对账；后者：`status_at` 覆盖率迁移前仅 2/230，历史缺失不是界面能补的。

每行 11 列：发现 / 域 / 档位 / 状态 / 挂多久 / 计划 / 资产(推断ⓘ) / 结论 / 落地·证伪 / 证据 / 销账。
轮次索引与分类覆盖两张旧表**收进销账队列面板的 `<details>`**（不丢进置灰 tab）。
销账按钮 `data-cmd` 携带完整命令，点击走既有 `btnCopy` 同款机制复制 + toast 提示
「销账命令已复制（界面不写台账，请在终端执行）」。

## 六、闸门

- `contract.json`：新增 `vw-crit-*` testid（静态+动态两处）、`url_params` 加 `cview`、
  `js_api.snapshot_fields` 的 `crit` 加 `view`/`shown`；a11y 段加 tablist/tab 属性。
- `viewer/viewer_contract_check.py` +3 项：① 每行 11 格（防 `<td>` 嵌套错位静默坏法，`docs/194` §七 截图抓过）
  ② 行数 == 快照 `shown`（排序源一致）③ 销账命令含 `--set-status <id>`（可复制 CLI、界面不写台账）。
- `viewer/viewer_a11y_check.py`：锐评页覆盖从 0 → 一类（销账队列就绪 / tablist 方向键漫游 /
  筛选控件可达名 / 销账按钮可达名 / 置灰面板理由条）。
- `doctor` 的 viewer 四闸（js_syntax / ai_contract / a11y_contract + 运行时）全绿。

## 七、实测（2026-12-01）

- `run.py critique .`：0 问题（迁移后全量复核）。
- `tests/test_ledger_metrics.py`：39/39 全绿。
- `viewer/viewer_contract_check.py`：3 项新断言全过；唯一红项「UV 表行切换」为存量
  （commit `70e69b8`，`docs/192`），与本轮无关。
- `viewer/viewer_a11y_check.py`：全绿（exit 0）。
- 浏览器实测：`tools/viewer/home_shot.py --tab ledger --q "tab=ledger&sec=crit"` 截图存证
  `_rigcheck/reports/critique_queue_2026-12-01.png`（已出库，按 docs/219 料不进库）——队列、筛选、11 列、销账按钮渲染确认。

## 八、边界与下一轮

- **不改四条闸门口径、不改 `asset.json` 语义、不引入新指标**——`metrics` 空壳是刻意留口。
- 「结论·事实」对账视图的前置是探针侧结构化 `metrics`（回填器不做）；
  「覆盖与轮次」的前置是留痕补全（`status_at` 覆盖率）。两者的灰条理由即各自的开工条件。
- 台账写路径仍只有 `infrastructure/reports/critique_log.py` 一条，界面只读不变。

## 九、2026-12-02 补：R23-F7 / R23-F8 收口（F1/F2）

**F1（资产归属可检索）**：

- 写侧：`add_finding` 收 `--assets` 并落盘（此前 CLI 广告了参数、函数却静默丢弃，只有
  `--edit-finding` 消费）；显式值优先于读时反解。
- 读侧：`api_view` 每条 finding 带 `assets` + `assets_source`（`explicit|inferred`），
  另出 `with_explicit_assets` 覆盖率；界面只给推断值标 ⓘ，显式值不再误标「推断」。
- 界面：锐评筛选条新增**资产下拉**（`vw-crit-asset`，含「（无资产归属）」哨兵值 `__none__`），
  销账队列按 `assets[]` 过滤；轮次索引行改为按钮（`vw-crit-round-link`），点击把搜索框设成该轮
  id（复用搜索通道，不新增筛选维度）。
- **连带修一个老 bug**：`renderCritQueue` 原先 `$('cViewQueue').innerHTML = …` 把同级的
  轮次索引 / 分类覆盖两个 `<details>` 一并覆盖掉 → `critRounds` 恒为 null，两张表自 196 起
  从未真正显示。改为只重渲 `#critQueueTable` 子容器，details 保留。

**F2（轮次 id 唯一性）**：

- `check()` 对 `R<n>` 前缀冲突与裸发现 id（如 R16 的 `F1…F11`）出 **info** 告警，不判红——
  存量裸 id 是历史事实，改名会断 docs 里大量 finding 引用。
- `api_view` 轮次按 `(date, id)` 排序（裸 `R14` 11-30 与 `R14-2026-12-01-…` 不再按字符串错序），
  并暴露机读 `round_id_collisions[]`：按前缀取轮前先精确命中、再按 date 消歧。
- `add_round` 拒绝复用既有 `R<n>` 前缀的新轮（新轮必须带日期后缀），从写侧止住冲突增长。
- 回归：`tests/test_ledger_metrics.py` 补 7 条（显式/推断、date 排序、冲突清单、check 告警、
  `add_finding` 写侧、`add_round` 护栏、`--note` 留痕）+ `viewer/viewer_contract_check.py` 补
  资产筛选与轮次点筛两条**活路径**断言。
