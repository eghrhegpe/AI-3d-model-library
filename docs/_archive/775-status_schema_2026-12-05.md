# `status.json` 终于有 schema 了：56 个键、68 个消费者、一条「未知键即错」

> 一句话：`status.json` 是六条可变性轴的共同出口（资产增减、服装改名、阶段推进、判据换版、跨仓指针，最后都落在它的字段上），而它此前没有 schema——消费者取一个字段，只能靠读代码或 dump 一眼猜。现在它有一份从产物反推、带「未知键即违规」的字段契约。
> 服役：证据
> 来源：本机实测（12 件资产键并集统计 + strict 首跑抓漏 + 204 条回归 + doctor `status_schema` 步骤）
> 状态：已落地（工具仓 + 主仓，接进 doctor 与 `run.py check`）

## 一、做法：三条规则从产物反推，不拍脑袋

`infrastructure/registry/status_schema.py` 的 `ASSET` 表不是手写的愿望清单，是把 12 件资产逐个统计出来的：

| 观测结果 | 规则 |
|---|---|
| 12/12 件都有、且从不为空（`dir`、`status`、`outfits`…） | 必填，`"str"` / `("list", …)` |
| 12/12 件都有、但出现过 null（`tri`、`primary_outfit`、`glb_gate_brief`…） | 必填可空，`"int|null"` / `"dict|null"` |
| 只在部分资产出现 | 可选，`("opt", spec)` —— 仅 `gate_mm`/`height_m`/`deform_summary`（8/12）、`anim_summary`（6/12）、`s35_outfit`（1/12） |

spec 语法只四种形态：标量（`"str|null"`）、列表 `("list", elem)`、开放字典 `("dict", val)`（键是服装名这类任意值）、固定键对象 `("obj", {...})`。`elem=None` 表示元素结构未观测、不约束。

## 二、strict 第一天就逮住我自己

按 `assets[0]` 数出 54 个键，写进 schema，strict 一跑就红：

```
assets[1]: 未知键 anim_summary
assets[2]: 未知键 s35_outfit
```

并集其实是 **56** 个。**按一个样本数出来的键表，从来就不是全量**——这正是「未知键即违规」比「类型对了就行」值钱的地方：它不检查我想到的，它检查我漏掉的。

## 三、接在哪儿

| 入口 | 行为 |
|---|---|
| `python _rigcheck/infrastructure/registry/status_schema.py [path]` | 校验盘上快照，rc 0 通过 / 1 违规 / **2 文件缺失**（拒绝执行，不是失败）；`--json` 落盘、`--no-strict` 只查类型 |
| `run.py doctor` | 新步骤 `status_schema`，只读、不重算 status（查的是快照；改过生成器要先 `run.py status .`） |
| `run.py check status-schema` | 进 `CHECKS` 注册表（14 项），读数默认落账仓 `checks/` 下同名文件（可重跑；料不入库，见 docs/219） |
| `run.py status` 写盘前 | **生产端自检**：违规打印 `⚠ status schema 违规 N 处`，但不改 rc（rc 归红条语义，schema 由 doctor 判红） |

刻意不做的：**不校验业务语义**。`has_art=True` 是否真有图、`outfits[].name` 是否唯一、`renders[].url` 是否可访问——那些归 `ref_audit` / `layout` / doctor 既有条目。schema 只管形状，混进语义就会变成第二个 status_scan。

## 四、顺手记两个发现

1. **恒空键**：`material` 与 `seam_slip_all` 在 12/12 件上全是 `null`。schema 里给它们的 spec 直接写 `"null"`——既表达「允许空」，也表达「别再往里写」，谁想启用得先改 schema。
2. **七种空列表**：`actions` / `versions` / `candidates` / `evidence` / `known_limits` / `reasons` / `views` 在 12 件上元素数全为 0，元素结构**没有观测样本**。元素 spec 记 `None`（不约束），并在文件头注明「等有数据再补」——空着是诚实，编一个结构就是负债。

## 五、CI 里为什么只查两个方向

CI clone 的是**账仓快照**，而本机推不动账仓（该仓没有对应 SSH key，环境里的 token 对它是只读的）。于是快照可能早于当前生产端——旧快照少几个新键是「旧」，不是「坏」。

所以 `TestStatusSchema` 对快照分两条：

- **CI 口径** `require_all=False`：未知键、类型错一律红，**「缺必填键」豁免**。防的是生产端冒出新键、或改类型这两个真漂移方向；
- **本机口径** `require_all=True`：快照若已跟生产端同代，必填键也得齐；旧了就 `skipTest`（skip 不是绿）。

「必填键齐不齐」这件事，真正的执行点是 `run.py status` 写盘前的自检 + doctor，而不是 CI。

## 六、验收

- 回归 **198 → 205**：`TestStatusSchema` 七条（当前产物通过 / 缺必填键 / 未知键 / `--no-strict` 放过未知键 / 类型错带路径 `assets[0].outfits[0].has_art` / 可选键缺失不报）。
- `doctor` 新步骤输出：`✅ status schema 通过：12 件资产 × 56 个键`；doctor 剩余红只有 `status`（两只独角兽 `DELIVERABLE_MISSING`）与 `critique`（证据路径），都是存量。
- `toollint/index` 242 个脚本 / 未挂 0；`docs_lint` 0 问题。

## 七、落地记：CI 连红三次，三次都不是 schema 的锅

| 第几次 | 红在哪 | 真因 | 修法 |
|---|---|---|---|
| 1 | docs_lint：774 撞号 / 774 未收录 / `checks/status-schema.json` 死指针 | 改号时只 `mv` 没把删除一起提交，master 上两份 774 并存 | 单独一次提交删掉残留 |
| 2 | 回归：`test_no_strict_allows_unknown_key` 缺 `gate_verdict` | 测试拿**账仓快照**当夹具，而快照早于生产端 | 夹具改成按 spec 合成（联合类型取 null），与快照解耦 |
| 3 | docs_lint：`reports/weights/` 死指针（兄弟会话件） | 读数是料、没进账仓；指针本身不假，缺的是「为什么点不开」 | 在「来源」行补 `weights/ 料不进库`，按 docs/219 的自陈口径 |

两条硬事实记在这里，免得下次再摸：

- **CI 只在工具仓 push 时触发**（`on: push` 在 `_rigcheck/.github/workflows/ci.yml`）。改完主仓要重跑，得在工具仓推一次（空提交即可）。
- **账仓在这台机器上推不动**：`rigcheck-data` 没有对应 SSH key，环境里的 `GITHUB_TOKEN` 对它只读。所以本机刷新的 `status.json` 只能留在本地提交里，CI 读到的永远是远端那份旧快照——这正是「必填性归生产端自检、CI 只查漂移方向」的由来，不是偷懒。

## 八、下一步

P1 是生成物冲突治理（`docs/README.md` 60 天 2140 行 churn，两会话并行必撞）：`table --write` 加 `--check`，索引按编号区间分片。做完这条，两个会话同时改文档才不会再互相踩。
