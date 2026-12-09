# 221 — 13 份 CDP 样板抽 `cdp_harness.py`（docs/213 §六 欠片的落地）

> 一句话：**213 §六 欠片落地：13 份 CDP 样板抽 `_rigcheck/cdp_harness.py`**（2,861→1,924 行，净 −765）。**「同构度已实测：差异只有 timeout/window」被证伪——实为五轴**（timeout / 窗口 / 起不起临时 serve / serve 命令与 cwd / `ev` 错误语义 value·dict·raise 三族），第⑤轴合并时逐脚本保原语义不越权统一。13/13 实跑全绿，顺带挖出**四处非回归的数据侧漂移**（home_shot 认 testid、dimension 的 hero-basis `.get` + gen 按服装过滤、render_registry 深链 `&outfit=和服`、tab_insights 按表头名定位列）——每处都拿 `15f7ff8` 旧件对今日数据复跑崩在同一行才定案；stdio 兜底回退成每份自带（toollint 规则 6 按单文件文本认，且该文件正被并行改）
> 服役：证据
> 来源：13 份逐份实跑 + 四处漂移旧件对照 + `wc -l` 现测
> 状态：12-02 建

日期：2026-12-02。台账指针：`docs/213` §六「本轮未做、已确认要做的下一片」。

## 一、动因与那条被证伪的前提

`docs/213` 留话：13 份浏览器验证脚本各带一份 http/Edge/CDP/teardown 样板，
「同构度已实测：**差异只有 timeout 2/3 与 a11y 的 window-size**」。
本轮逐份对源码量下来，差异实际是**五个轴**，原说法只覆盖了前两个：

| 轴 | 分布 | 参数化 |
|---|---|---|
| ① `http_json` timeout | 2s（home_shot 旧件）vs 3s（其余） | `http_json(url, timeout=3)` |
| ② 窗口 | a11y 实测 `1500,1000`，其余 `1500,1150` | `cdp_session(window=...)` + `cdp.emulate(w,h)` |
| ③ 起不起临时 serve | 9 份自起 `viewer_serve.py`，4 份（parts/uvhot/vmode/vtabs）指现成端口 | `with_serve=False` |
| ④ serve 命令与 cwd | `tab_insights` 走 `run.py serve`（cwd=HERE），其余 `viewer_serve.py`（cwd=REPO） | `serve_cmd=` / `serve_cwd=` |
| ⑤ `ev` 错误语义 | `value`（多数，awaitPromise=True）/ `dict` `{"__error__":[:300]}`（a11y、contract，awaitPromise=False）/ `raise`（vtabs `err_max=300`、variant_selection `err_max=1200`） | `cdp.ev(expr, await_promise=, on_error=, err_max=)` |

第⑤轴是抽片时新暴露的：三族语义各自的判据写法不同（raise 族靠异常即失败），
合并时**逐脚本保持原语义**、用参数表达差异，不做「统一口径」的越权改动。

## 二、harness 本体

`_rigcheck/cdp_harness.py`（172 行）：`http_json` / `wait_http` / `Cdp(cmd/ev/go/wait/shot/emulate)` /
`cdp_session(serve_port, cdp_port, *, with_serve, serve_cmd, serve_cwd, window, prefix)` 上下文管理器
（起 serve → 起 headless Edge（临时 user-data-dir）→ 轮询 `/json` 拿 page target → connect →
`Page.enable`+`Runtime.enable` → yield → finally 里 terminate/kill/rmtree）。
两条会话规则（写进脚本注释）：

- **临时 serve 的 `/api/*` 取数必须在 `cdp_session` 块内**——serve 是会话起的，进块前端口还没起
  （contract_check 初版踩过，当场改）。
- **`cdp.go` 是整页重载**：注入过的 JS 状态（`__ID`、`ACC_NAME_JS`）每次导航后要重注入。

行数账（`wc -l` 现测，基线 = 工具仓 `2c515ea`，即被 8235cd5 扫入前的最后一版）：

| 脚本 | 前 | 后 | 脚本 | 前 | 后 |
|---|---|---|---|---|---|
| home_shot | 124 | 66 | vmode_check | 194 | 125 |
| dimension_check | 247 | 179 | vtabs_config_check | 241 | 178 |
| tab_insights_check | 159 | 102 | variant_selection_check | 166 | 89 |
| render_registry_check | 157 | 89 | viewer_a11y_check | 438 | 353 |
| v3d_check | 172 | 98 | viewer_contract_check | 396 | 300 |
| variant_redesign_check | 199 | 117 | parts_tab_check | 197 | 121 |
| uv_hot_check | 171 | 107 | **13 份合计** | **2,861** | **1,924** |

净账：脚本侧 −937 行，harness +172 行，**净 −765 行**；样板 grep
（`websockets|subprocess|tempfile|urllib.request|base64|Page.captureScreenshot|Runtime.evaluate|
Page.navigate|--remote-debugging-port|terminate|rmtree`）在 13 份里只剩注释命中，活样板 0。

## 三、验证：13/13 全绿 + 顺手挖出四处「数据侧漂移」

逐份实跑（4 份 no-serve 指现成控制台 8123；9 份临时 serve 各自端口，串行避免 Blender/GPU 争抢）：
home_shot、variant_selection、dimension、render_registry、tab_insights、v3d、variant_redesign、
parts_tab、uv_hot、vmode、vtabs、a11y（✅ 全通过）、contract（✅ 全通过）。

其中四份首跑不绿，**全部不是 B1 回归**——判据是把 `15f7ff8`（重构前）版本拉出来对今日数据重跑，
崩在同一行才定案（AGENTS「子代理/报告行号是快照」的同款自证）：

1. **home_shot 恒 `选中生效=False`**：`5648e52` 把 `contract.json` 的 `dom_ids` 值从 DOM id 换成
   **testid**（`gasset → vw-asset-select`），a11y/contract 靠 `{k:k}` 反查不受影响，
   home_shot 却仍 `getElementById(_gid)` → 恒 null。修法：按 `querySelector('[data-testid=…]')`
   查——这份清单的正确用法。修后 True，截图 71,964B（旧「False」件 289KB 是整页空态）。
2. **dimension_check `KeyError: 'tag'`**：默认服装常服 `has_art=False`（12-02 数据侧后移），
   app.js 对无 art 的服装**整段不渲染** `.hero-basis` 角标，`returnByValue` 又丢 undefined 键。
   修法：`before.get('tag')`（判据不变：切到和服后角标须出现且含「和服」）。
3. **dimension_check `single_gen_hidden` 红**：丛雨 gen 全部挂上服装名（和服·tripo3d-p2 等），
   默认服装常服无 gen → 选择器隐藏是对的；脚本却拿全资产 gen 数判「≥2 应显示」。
   修法：`gen_names` 按当前服装过滤，与 app.js `genOptions()`（`g.outfit 空或 == curOutfit`）同口径；
   「多源显示」分支由 ⑥ 鞍马小春继续覆盖。
4. **render_registry_check `basis_is_art` 红**：同 2——默认服装无 art，角标必空。
   修法：深链固定 `?outfit=和服`（有登记基准立绘），在数据完整的服装下测「角标是立绘而非 _parts」。
5. **tab_insights_check C/D 红**：`b0b6856` 给分件表在「顶点」前插了「处置」列，
   写死的 `children[7]`（跨度）/`children[3]`（边界）错位。修法：**按表头名定位列**（`th` 文本
   indexOf），开壳预警文案改读边界格的 `title` 属性——列序再变也不假红。

## 四、stdio 兜底回归与 toollint 规则 6

重构时把 `ensure_utf8_stdio()` 收进 harness import，`toollint` 规则 6 却按**单文件文本**认兜底
→ 10 份直跑件报红（含并行会话的 `selfint_peek.py`，它本就该自带）。
取舍：兜底是「本进程 print ✓⚠→」的入口侧关注点，不是 CDP 样板——**回退成每份脚本自带**
（一行 import + 一行调用，9 份机械补回），不改 `toollint.py`（该文件正被并行会话改规则 14/15，
避免同文件抢写）。`selfint_peek.py` 的红留给它的作者补，不代劳。

## 五、编号与指针

本文档原计划占 `docs/218`，写作期间被并行会话「reports 根级冻结」占用（219/220 同日亦被占），
改占 221；13 份脚本注释与 `docs/016` 索引行里的「样板单源见 docs/218」已批量改成 221。
提交归属：13 份脚本的重构主体由并行会话的 `6c90e5d` 扫入其提交（"check 脚本与 cdp_harness 增量随交"），
本文档记录的是**其后的修复与验证轮**（home_shot testid、四处漂移、stdio 回归、指针改号）。

**留档一句**：docs/213 那句「差异只有 timeout/window」是两轴说，实测五轴——
抽样板前先把差异轴数全，不然 harness 契约会缺两个参数、第⑤轴还会把三族判据语义合并错。
