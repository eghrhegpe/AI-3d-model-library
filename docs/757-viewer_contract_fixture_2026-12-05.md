# 757 · 查看器契约夹具：完整 contract 从 4 项到 24 项进 CI（12-05）

> 一句话：`viewer_contract_check.py` 里那些「深链真的选中姿态」「`?off=` 真的还原图层」「点表行真的换读数」「台账筛选真的生效」的断言，此前因为 `reports/defect/` 没有 `poses>0` 的读数而**一次都没跑过**（CI 只有 `--boot-only` 的 4 项）；补两份合成读数（2.9KB defect + 0.8KB UV）后，同一套断言在 CI 上 24/24 全绿，零真数据依赖
> 服役：证据
> 来源：本机实跑（Linux + chromium：`--boot-only` 4/4、`--fixture` 24/24、回归 160/160；CI run #7 绿）
> 状态：12-05 建

日期：2026-12-05。前序：`756` 把闸门从「作者本机」挪到 CI；本篇补的是「挪过去之后，CI 到底验了几项」。

## 一、缺口：闸门进 CI 了，但只验了启动

`--boot-only` 四项：无未捕获 JS 错、`__viewerReady`、`__V` 可调、页面有可见文本。

而 `viewer_contract_check.py` 的正文（`--boot-only` 之外）验的是这些：

| 页 | 断言 |
|---|---|
| 形变 | 199 个静态 testid 在活 DOM；`__dTabAudit` 空；`?pose=2` 真选中第 2 姿态；`?off=tWire` 真把线框关掉；快照 34 字段齐；边表有纯文本（`innerText`）+ 折叠态 `textContent` 都读得到；9 行可寻址；`setPose()` 改姿态并写回 URL |
| UV | 三问块 + 五 tab + 五个 tabpanel 在活 DOM；点第二行真的换选中读数 |
| 贴图 | 两问块 + 逐件表；点行换读数（无读数时 SKIP） |
| 锐评台账 | 412 行真取到；每行 11 格不错位；行数 == 快照 `shown`；`--set-status` 命令可复制；「只看未结清」真生效；资产筛选真生效；轮次索引可点筛 |

**这些一条都没跑过**，原因只有一个：完整模式要 `/api/datasources` 里有 `poses>0` 的读数，而 `reports/defect/` 在新 clone / CI 上是空的（本机也只有一份无姿态的 `lian_vrm_engine.json`，已出库）。写了半年的断言，等于没通电。

## 二、做法：夹具只「追加」，不碰真数据

```
_rigcheck/testdata/viewer_fixture/
├── defect/千恋万花-丛雨/defect_congyu_sym_animated.json   # 2.9 KB：8 顶点 / 12 边 / 3 姿态 / 9 条超线边
└── uv/千恋万花-丛雨/uv_threeq_fixture.json                # 0.8 KB：一份三问读数（岛级密度 + 判词）
```

三处挂钩，全部是「env 不存在时零影响」：

1. `viewer_serve.py`：`RIGCHECK_FIXTURE_DATASOURCES=<夹具根>` → `/api/datasources` 与 `/api/uv` 在真实条目**之后**追加夹具条目（`fixture: true` 标记）。真读数在盘时两条路并存，夹具排在最后。
2. `viewer_contract_check.py --fixture`：设上述 env、按夹具目录名选资产、跑完整四页。
3. CI：`--boot-only`（快，4 项）+ `--fixture`（全，24 项）两步都跑。

夹具读数刻意**不引用真 GLB**（`glb` 字段写指针件路径只为让前端认成「精确匹配」），所以夹具不随资产仓变化漂移。

## 三、顺手抓出的四个真问题

做夹具的过程本身在验收「换机器还能跑」：

1. **UV / 贴图页在跟渲染赛跑**：`cdp.go` → 等 `__viewerReady` → 立刻查 DOM。三问块要等 `/api/uv` 回来才进 DOM，慢盘上读到空态 → 报「缺 6 个 testid」。同一页面手工等 3 秒就全在。改成轮询到 `vw-uv-table` 出现。
2. **端口被占时静默连上旧服务**：上一次的 `viewer_serve` 没退干净，新进程 bind 失败，检查连上的却是**旧进程**——它的 env、根目录是另一套，于是「绿」得莫名其妙（夹具首跑就撞上：连的是没注入夹具的旧服务，报「没有可用读数」）。现在起服务前先探测端口，占用则直接退出并说明。
3. **同 stem 两行时点行切换永远停在 0**：夹具最初让合成读数与真实读数共用 `congyu_sym_animated.glb` 这个 stem，页面按 stem 回选第一行——这是**正确的去重逻辑，不是 bug**。夹具换成独立 stem（`congyu_fixture_threeq.glb`）后切换正常。记在这里，免得后来人当 bug 去改页面。
4. **三个 testid 是条件渲染**：`vw-defect-warn`（读数非精确匹配才挂）、`vw-refimg-tab-new/refs`（要有参考图在盘）。夹具走 happy path，伪造告警去点亮它们违背夹具的意义 → 夹具模式下显式 `deferred`，真读数运行时照旧检查。

## 四、读数

- `--boot-only`：4/4 绿（不变）
- `--fixture`：**24/24 绿**（形变 12 项 + UV 3 项 + 贴图 1 项 SKIP + 台账 8 项）→ `/tmp/contract_fixture.json`
- 回归：160/160（新增 `TestViewerContractFixture` 3 条，守夹具自身的字段完备性）
- CI：12 步，新增「查看器完整契约（夹具）」一步；失败时把 `^  ×` 行钉进注解
- CI run #9：**Success 52s**（多了四页导航，比 #6 的 37s 长 15s）；此前 run #8 红在 `texture_transfer.py` 未收编（R46 已提交、`docs/016` 也有行，只差 `TOOLS` 登记），登记后又露出它自己的两个 `raise SystemExit(字符串)`（退出码 1 → run.py 当崩溃 → deliver 假绿），一并改 2

**为什么给夹具也写测试**：夹具少一个字段 → 页面渲染空态 → 部分检查项照样为 True（比如「缺失时给处置文案」），CI 会绿。那是最难查的假绿。所以 `TestViewerContractFixture` 直接断言「3 条姿态、每条都有超线边、边记录 5 元组、索引不越界、UV 有 threeq 标记」。

## 五、留白

- **贴图页在夹具下 SKIP**：工具仓 reports 下的贴图读数目录全树为空（只登记过小春，料不进库）。有读数在盘时这一步自动跑，不需要改。
- 完整模式仍依赖 `reports/` 里的真实 UV / 锐评台账（它们在账仓里，CI 拉得到）；夹具只补「缺陷读数」这一块空白。
- 夹具不验「真 GLB 的几何正确性」——那是 `glb_gate` / `defect_export` 的活，不是页面契约。
