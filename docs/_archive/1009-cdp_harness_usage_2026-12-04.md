# 1009 · CDP harness 用法：无头 Edge 验证与出图的唯一入口

> 摘要：`_rigcheck/tools/viewer/cdp_harness.py` 是 13 份浏览器验证/出图脚本共用的无头 Edge 样板——本篇是**用法手册**（最小模板、API 五方法、五轴参数差异、视口锁定、ev 三族错误语义、两条会话规则），抽片过程与行数账见 `221`。
> 服役：证据
> 来源：读码（`tools/viewer/cdp_harness.py` 235 行 + 13 份调用方逐份核对）+ 2026-12-04 在 1024×768 视口的实跑（截图超限/DOM 空的排查中验证显式锁视口有效）
> 状态：12-04 建

日期：2026-12-04。前序：`221` 是抽片记录（怎么从 13 份脚本抽出来的），本篇是日常用法（怎么调用、踩什么坑）。

## 一、什么时候用它，什么时候不用

| 场景 | 用谁 | 理由 |
|---|---|---|
| 可复现的浏览器验证、出图、a11y/contract 检查 | **本 harness** | 显式锁视口、退出必收摊、错误语义可选，断言与截图同口径 |
| 临时肉眼看一眼页面、手动点几下 | 浏览器 GUI 工具 | 但注意：GUI 会话可能出现截图 10MiB 超限、DOM 快照空、`--window-size` 被忽略退化 500×320——**遇到这些不要归因页面，换 harness** |

2026-12-04 的实测判断：GUI 工具会话异常与 1024 分辨率、a11y 手写清单都无因果关系；同一页面用 `viewport=(1024,768)` 的 harness 跑，布局无横向溢出、5 个 tab 全可见、点击跳转 3/3 成功。

## 二、最小可用模板

```python
import asyncio, os, sys
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from cdp_harness import cdp_session, HERE

async def run():
    async with cdp_session(8199, 9222, prefix="demo", viewport=(1024, 768)) as cdp:
        await cdp.go("http://127.0.0.1:8199/?asset=千恋万花-丛雨&tab=uv")
        if not await cdp.wait("!!window.__viewerReady", 30):
            return {"ready": False}
        snap = await cdp.ev("JSON.stringify(window.__V.snapshot())")
        await cdp.shot(os.path.join(HERE, "reports", "demo.png"))
        return {"snap": snap, "error": cdp.last_error}

result = asyncio.run(run())
```

四步固定节奏：**`go`（导航）→ `wait`（等就绪）→ `ev`（取数/操作）→ `shot`（出图，可选）**。`viewport=` 显式锁视口是推荐做法（见 §四）。

## 三、API 参考

`cdp_session(serve_port, cdp_port, *, with_serve=True, serve_cmd=None, serve_cwd=None, window="1500,1150", prefix="cdp", viewport=None)`

异步上下文管理器，进入时起临时 serve + headless Edge、轮询 `/json` 拿 page target、连 websocket、`Page.enable` + `Runtime.enable`；退出时 `finally` 里 terminate/kill Edge 与 serve、`rmtree` 临时 user-data-dir。参数：

| 参数 | 作用 | 默认值 / 注意 |
|---|---|---|
| `serve_port` / `cdp_port` | HTTP serve 与 CDP 调试端口 | 每份脚本占固定端口，并行跑要错开 |
| `with_serve` | `False` = 指到已在跑的端口，不起临时 serve | 4 份脚本用（parts/uv_hot/vmode/vtabs） |
| `serve_cmd` / `serve_cwd` | 换 serve 启动命令与工作目录 | `tab_insights` 走 `run.py serve`（cwd=HERE），其余 `viewer/viewer_serve.py`（cwd=REPO） |
| `window` | `--window-size` 字符串 | a11y 用 `1500,1000`，其余 `1500,1150`；**会被 Edge 偶发忽略，别拿它当视口依据** |
| `prefix` | 临时 user-data-dir 前缀 | 便于并行时区分进程 |
| `viewport` | `(w,h)`，进入时调 `emulate` 显式锁视口 | 给了就锁；不给则脚本自己调 `emulate()`（见 §四） |

`Cdp` 实例五方法：

| 方法 | 作用 | 关键语义 |
|---|---|---|
| `cmd(method, **params)` | 裸 CDP 命令 | 按 id 匹配响应，error 抛 `RuntimeError` |
| `ev(expr, await_promise=True, on_error="value", err_max=1200)` | 在页面里执行 JS | 三族错误语义见 §五；返回 `result.value` |
| `go(url)` | `Page.navigate` | **整页重载**，注入过的 JS 状态每次导航后要重注入 |
| `wait(expr, limit=30, interval=0.4)` | 轮询表达式直到真值 | 超时返回 `False` 不抛；谓词抛过异常会补一行 stderr |
| `shot(path)` | PNG 落盘 | stderr 打印实际视口（未锁则打警告），杜绝"图大图小"无据可查 |
| `emulate(w=None, h=None)` | 显式锁 CSS 视口 | 不传参取 `CDP_VIEWPORT` 环境变量或默认 1500×1150 |

模块级：`HERE`（`_rigcheck` 目录）、`REPO`（仓库根）、`EDGE`（Edge 路径，环境变量可覆盖）、`parse_viewport("1280x720")` → `(1280,720)`、`http_json(url, timeout=3)`、`wait_http(url, pred, limit)`。

## 四、视口锁定（2026-12-04 新增，最易踩）

headless Edge 的 `--window-size` **偶发被忽略，退化成 500×320**；而旧脚本 `emulate` 默认 1500×1150 又比用户真实浏览器宽（系统缩放下约 1280 CSS px），截图与肉眼观感对不上。为此统一了视口单一源：

1. **脚本级**：`cdp_session(..., viewport=(1024, 768))` —— 进入时锁，最推荐，断言与截图必然同口径。
2. **进程级**：设环境变量 `CDP_VIEWPORT=1024x768`，脚本里调无参 `await cdp.emulate()` 即取它。
3. **缺省**：两者都不给 → `DEFAULT_VIEWPORT = (1500, 1150)`，不破坏既有基线。

`parse_viewport` 接受 `1280x720` / `1280,720`，范围 320–7680 × 240–4320，非法值**直接报错不静默**。出对照图请显式传视口；`tools/viewer/home_shot.py` 提供了 `--viewport WxH` 参数走这条路。

## 五、`ev` 的三族错误语义与不静默原则

JS 抛异常时，`on_error` 决定返回什么——13 份脚本实测分三族，抽片时逐脚本保原语义，不统一：

| 族 | 写法 | 调用方 | 判据 |
|---|---|---|---|
| `value`（默认） | 返回 `None`，但记 `cdp.last_error` + 打一行 stderr | 多数脚本 | 靠 `last_error` 把"页面坏了"与"值本身为空"分开 |
| `dict` | 返回 `{"__error__": str(...)[:300]}`，`await_promise=False` | `viewer_a11y_check`、`viewer_contract_check` | 判 `__error__` 键 |
| `raise` | 直接抛 `RuntimeError` | `vtabs_config_check`（`err_max=300`）、`variant_selection_check`（`err_max=1200`） | 异常即失败 |

**默认 `value` 不再静默**（R38-F75）：过去"页面坏了"和"页面正常但值为空"在返回值上都是 `None`，上层拿它当业务值继续算，崩溃或假红都无从归因。现在异常会落 `cdp.last_error` 并往 stderr 打一行 `[cdp] JS 异常已吞…`；成功返回时清空 `last_error`，另有 `error_count` 累计。`wait()` 超时若谓词曾抛过异常，也会补一行说明"超时 ≠ 业务没达成"。

## 六、两条会话规则

1. **临时 serve 的 `/api/*` 取数必须在 `cdp_session` 块内**——serve 是会话起的，进块前端口还没起（`viewer_contract_check` 初版踩过）。
2. **`go` 是整页重载**——注入过的 JS（如 `ACC_NAME_JS`、页面里的 `__ID`）每次导航后要重新注入；`viewer_a11y_check` 在两处 `go` 后都做了重注入。

## 七、13 份调用方速查

| 脚本 | prefix | 视口 | serve | ev 语义 |
|---|---|---|---|---|
| `home_shot` | home | `viewport=(vw,vh)`（`--viewport`/env） | 临时 | value |
| `dimension_check` | dim | `emulate()` | 临时 | value |
| `render_registry_check` | rr | `emulate()` | 临时 | value |
| `tab_insights_check` | insights | `emulate()` | `run.py serve`, cwd=HERE | value |
| `v3d_check` | v3d | — | 临时 | value |
| `variant_redesign_check` | vr | `emulate()`（注释"锁视口"） | 临时 | value |
| `variant_selection_check` | sel | — | 临时 | raise (1200) |
| `viewer_a11y_check` | a11y | `window="1500,1000"` | 临时 | dict (False) |
| `viewer_contract_check` | contract | — | 临时 | dict (False) |
| `parts_tab_check` | parts | `emulate()` | 现成端口 | value |
| `uv_hot_check` | uvhot | `emulate()` | 现成端口 | value |
| `vmode_check` | vmode | — | 现成端口 | value |
| `vtabs_config_check` | vtabs | — | 现成端口 | raise (300) |

（2026-12-04 逐份 grep 现测。新增脚本请照此表选参数，别抄错族。）

## 八、排错清单

| 症状 | 先看 | 处置 |
|---|---|---|
| 截图是 500×320 小图 | `shot` 的 stderr 视口行 | 传 `viewport=` 或设 `CDP_VIEWPORT`，别信 `--window-size` |
| 返回 `None` 但业务明明有值 | `cdp.last_error` / stderr 的 `[cdp] JS 异常已吞` | 改 `on_error="dict"/"raise"` 或修页面 JS |
| `/api/*` 取不到数 | 是否在 session 块外取 | 移进块内（serve 还没起） |
| 注入的 JS 变量丢失 | 刚 `go` 过 | 导航后重注入 |
| `wait` 超时但页面其实好了 | 谓词是否抛异常 | 看 stderr 的"超时且谓词抛过 JS 异常"行 |
| 找不到 Edge | `EDGE` 环境变量 | 设成 msedge.exe 绝对路径 |
| 端口冲突 | 各脚本固定端口 | 并行跑时错开 serve/cdp 端口与 prefix |
