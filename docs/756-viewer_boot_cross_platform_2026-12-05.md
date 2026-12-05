# 756 · 查看器闸门跨平台化：硬编码 Edge → 浏览器发现 + 依赖缺口显式化（12-05）

> 一句话：`cdp_harness.py` 的浏览器路径写死 Windows Edge 绝对路径——换任何非 Windows 机器，`viewer_contract_check` / `viewer_a11y_check` 及 11 份出图脚本在**启动那一刻**就 `FileNotFound`，闸门成了「只有原作者那台机器能跑」；本条改成四源发现（env > PATH > 安装位 > 可操作报错），并把 three vendor 依赖、WebGL 软渲两条隐性前提摆到台面上，CI 里真跑起来
> 服役：现役
> 来源：本机实跑（Linux + chromium 141 + three 0.187.0 + swiftshader：`--boot-only` 4/4 绿；回归 156/156 OK；`defect_viewer/js/*.test.mjs` 6 件在 node 22 全绿）
> 状态：12-05 建

日期：2026-12-05。前序：`1009` 是 harness 用法手册、`221` 是抽片记录；本篇只补「换机器」这一段。

## 一、症结：一行默认值把整条浏览器链锁死在 Windows

```python
EDGE = os.environ.get("EDGE", r"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe")
```

`EDGE` 是模块级常量，`_launch()` 直接拿它当 `--remote-debugging-port` 的宿主进程。后果：

- Linux/macOS/CI 上 env 没设 → 指向一个不存在的 `.exe` → `FileNotFoundError`，**闸门红在启动、不是页面有问题**；
- 想换浏览器只能靠 `EDGE=` 环境变量——变量名还叫 EDGE，装的是 chromium 也得写 `EDGE=...`，语义错位；
- 报错只是 `FileNotFound`，新人第一反应是「仓库坏了」而不是「装个浏览器」。

**这不属于「前端没有测试」**：`viewer_contract_check.py` / `viewer_a11y_check.py` / `run.py doctor` 六个前端闸都在，缺陷是**可移植性**。

## 二、修法：`find_browser()` 四源，返回 `None` 而不是抛异常

优先级（先命中先用）：

1. env：`RIGCHECK_BROWSER` > `EDGE` > `CHROME_PATH` > `CHROMIUM_PATH`（显式指定永远赢，测试固定这一条）；
2. `shutil.which` 常见名：`msedge` / `chrome` / `google-chrome` / `chromium` / `chromium-browser`；
3. 平台安装位：Windows Edge/Chrome 两处、macOS `.app/Contents/MacOS/*`；
4. 全落空 → `None`，由调用处打印「装哪个 / 怎么指定」再 `sys.exit`，**不再抛裸 FileNotFound**。

`EDGE = find_browser() or ""` 保持旧变量名不变——11 份调用方一行不用改。口径测试 `TestBrowserDiscovery` 两条：env 覆盖必须赢、全空必须 `None`（不 `skip`、不静默）。

## 三、连带发现 A：three 是 vendored 依赖，但仓里没说怎么装

`defect_viewer/vendor/` 被 `.gitignore:13` 整目录排除，docs 三处提到口径是 **three 0.187.0**（`733`/`737`）。新机器 clone 完缺 `three.module.js` → 页面模块级 import 失败 → boot 检查红，而**报错指向页面**，实际是依赖没装。

两条口径落地：

- `requirements-ci.txt`（仓里此前**没有任何依赖声明**，而 `cdp_harness` 在 import 阶段就 `sys.exit("需要 websockets")`）——只锁 `websockets>=12,<16`；
- `viewer_contract_check.py --boot-only` 在 vendor 缺失时打 `[SKIP] dependency-missing` + 装法，**退出 0**。理由：与「本机无 node → SKIP」同口径——环境缺件不判红，但也不假装绿。

## 四、连带发现 B：无 GPU 时 WebGL 起不来（静默失败）

容器/CI 无显卡，`THREE.WebGLRenderer` 直接 `Error creating WebGL context`，**没有任何 `window.onerror`**，boot 检查只能看到「没就绪」。修法是启动参数补软渲：

```
--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader
```

root 下再补 `--no-sandbox --disable-dev-shm-usage`。加完后本机实测四项全绿：

```
✅ 页面启动无未捕获 JS 错误 — []
✅ __viewerReady 就绪 — app.js 模块级抛错/资源 404 都会卡在这里
✅ __V 核心 API 可调用 — 8 个成员，异常 {}
✅ 页面有可见文本（不是空白壳） — innerText=826
```

## 五、CI 接线（`.github/workflows/ci.yml` 追加三步）

| 步骤 | 内容 | 判红条件 |
|---|---|---|
| 前端依赖 | `npm pack three@0.187.0` → 拷 `three.module.js` + `three.core.js` + `OrbitControls.js` 到 vendor/ | 解包缺件 |
| 真浏览器冒烟 | `pip install -r requirements-ci.txt` + `viewer_contract_check.py --boot-only` | 四项任一红（runner 自带 chrome，候选表命中） |
| JS 单测 | `for f in defect_viewer/js/*.test.mjs; do node "$f"; done` | 任一测试件非 0 |

r187 的 `three.module.js` 依赖同目录 `three.core.js`（拆包后新增），漏拷的表现是**静默无 window error**——这是本机踩过的第一个坑，写进 CI 注释。

### 5.1 四轮实跑：每一轮都只暴露一个问题（12-05）

| 轮 | 结果 | 暴露的事实 | 处置 |
|---|---|---|---|
| #1 | 红在 boot，注解只有 `exit code 1` | stderr 走 `DEVNULL`，日志要登录才看得到——**报错不指路**，正是本仓一直在骂的那种 | stderr 落盘 + 报错带路径/版本/末 20 行；CI 步骤失败时把末 30 行 `::error::` 钉进注解 |
| #2 | 同上，但注解说清了 | runner 上 `find_browser` 命中 `/usr/bin/microsoft-edge 158.0.4370.45`：dbus 刷屏、CDP 20s 不就绪。**Edge 不该排第一** | 候选表改为「全部候选逐个尝试」，Chrome 系优先、Edge 垫底；全失败时聚合归因 |
| #3 | boot **过**，toollint 红 | `docs/756` 悬空 + `docs/016` 未挂 `pack_textures` —— 因为**只推了工具仓**，CI 的 `main/` 拉的是旧主仓 | 主仓一并推到 `c2d2f36`；`pack_textures` 补登 `rigcheck_tools.TOOLS` |
| #4 | boot/toollint 过，**回归**红 | `TestScanAssetSnapshot` 在 UTC runner 上漂：`2026-12-06T00:00:00+08:00` vs `2026-12-05T16:00:00+00:00`。根因不是测试而是 `status_scan._mt()` 取**机器本地时区** | `_mt()` 固定 `+08:00`（与 `asset.json` 的 `generated` 同口径）；快照测试再把带时区的 ISO 串统一折算 UTC |
| #6 | **Success，37s**（`actions/runs/47489238552`） | 六步全绿：四仓检出 + 稀疏资产 + three 装配 + boot 4/4 + 6 个 JS 件 + toollint + 157 回归 | 收口 |
| #5 | boot/toollint 过，**回归**红 | `uv_area_budget` 在 import 期就要 `numpy`（随之 `from PIL import ...`）——本机全都有，干净 runner 一跑就露；「纯 stdlib」是错觉 | 依赖清单补 `numpy`/`pillow`；回归步骤自己 `pip install`（跨步骤不共享 shell）；此后先用「只装 requirements-ci.txt 的 venv」本地跑绿再推 |

**#4 的收获比「修一个测试」大**：它证明 `status.json` 之前**换台机器就不可复算**——`_mt()` 用 `astimezone()` 取本地时区，同一棵树的 `mtime` 串与「晚于固化时间」的 msg 会随机器变。拆分当轮验的「逐字节相等」只在同一时区的机器上成立。改成固定 `+08:00` 后，四个时区（`Asia/Shanghai` / `UTC` / `America/New_York` / `Pacific/Kiritimati`）快照全绿。

**#3 的教训值得单列**：CI 验的是「四仓组成的那棵树」，不是「工具仓这一个仓」。任何跨仓指针（`docs/NNN` 引用、`TOOLS` 台账 ↔ `docs/016`）只要主仓没推，CI 就会红在看似无关的地方。这也解释了为什么 #3 之前本地 `toollint` 一直是绿的——本地那棵树的 `docs/` 早就有了。

## 六、留白（明确没做）

- **完整 contract / a11y 模式仍跑不了**：需要 `reports/defect/**` 里有 `poses>0` 的读数，本机只有莲一件 `lrm`、无 pose 读数 → 只能 `--boot-only`。这是数据缺件，不是代码缺陷。
- **`pack_textures.py`** 是当前 toollint 唯一红项（根级新增未收编），非本条范围，未动。
- 浏览器发现只覆盖「找一个能用的」，**不校验版本能力**（`--enable-unsafe-swiftshader` 需要 Chrome 128+）。runner 镜像满足；老浏览器会在 boot 项红，届时按报错升级或显式指定 `RIGCHECK_BROWSER`。
