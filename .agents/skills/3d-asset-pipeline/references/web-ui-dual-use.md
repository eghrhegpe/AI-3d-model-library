# 网页操作卡的双用写法：人照做，模型也能代做

## 为什么改成双用

旧写法默认「用户看网页、报现象，AI 只推理」——电脑使用能力上线后，模型可以自己开页面、上传、点按钮、读页面文本、截图存证，同一张卡就该写成**两列**：人怎么点、模型怎么代做、两边共用的判据。判据必须落在**页面可读文本**或**截图**上，不能落成「只有人眼能判」的描述。

适用形态：网页版 GUI 上的操作步（上传、点按钮、选参数、导出、看读数）。不适用形态：只有人能定的目标/边界/选版主观层（那些仍走 `scope-grill` 与人工签字）。

实测底稿：`docs/2026-12-08-tripo_image_mode_webgen.md`（Tripo 国内版图片模式整链跑通，截图在 `.work/tripo_image_mode_2026-12-08/`）。

## 写法模板（每步一行三列）

| 步 | 人 | 模型（`computer_use_tool`，`plane=bu`） | 判据 |
|---|---|---|---|
| … | 点哪里、填什么 | 调什么动作、怎么取坐标 | 页面文本 / 数值读数 / 截图 |

三条硬要求：

1. **判据可机读**：优先页脚计数（`免费 N/100`）、按钮 `disabled` 属性、`data-trace-*` 参数、卡片动作行文本；其次截图。
2. **不把观察当判据**：截图只作线索，数值与文本才算过闸（沿用 `1007` 的口径）。
3. **付费步写明价格并要求人签**：任何扣积分/扣额度的动作，卡上写清单价（如 `4K 10 积分/张`、`H3.5 65 积分`），模型跑到这一步停下等人点头。

## 已验证动作库

| 需求 | 动作 | 备注 |
|---|---|---|
| 开页/换页 | `bu.navigate(url)` + `bu.snapshot()` | 快照先认页面，再动手 |
| 上传本地文件 | `bu.upload_file("input[type=file]", <绝对路径>)` | 单 `input` 页最稳；上传后核对缩略图 |
| 有 ref 的控件 | `bu.click(ref)` / `bu.fill_input(ref, text)` | ref 会随重载失效，导航后重取 |
| 无 ref 的小图标 | 先 `js` 取 `getBoundingClientRect()`，再 `bu.click_xy(w/宽*1000, h/高*1000)` | 侧栏图标、卡片动作行常用这条 |
| hover-only 浮动按钮 | `elementFromPoint` → 派发 `mouseover/mouseenter/mousemove` → 再取 rect → `click_xy` | 默认 `display:none`，rect 全 0；实例：四视图卡「多视图生成3D模型」（2026-12-09） |
| 卡片角上的 `i`（hover 才显） | 按 `a[href === location.pathname]` 锁当前卡 → 派发 hover 事件 → 取卡内 `button` 里 `class` 含 `left-1` 的那个 → `click()` | 实例：Tripo 工作台右侧资产卡「模型信息」（2026-12-09）；不锁 href 会点到列表第一张，改错件 |
| 行内改名 input（无弹窗） | 点名称行右侧铅笔（x>1500）→ `js` 找 `offsetParent` 非空且 `value` 非空的 `input` → 点它 → `ctrl+a` → 写值 → `Enter` | `snapshot` 常不标 textbox；判据「模型信息已更新」＋`h1` 换新。左侧 x≈264 那支笔是生图提示词框，别点 |
| 门户页吃 WebGL 导致 500 | 先验 `canvas.getContext('webgl2')`；false 就只能换软渲染重启（会掉登录，须人接管） | `/workspace/generate/...` 改名入口依赖它；`/assets` 列表不依赖 |
| 读状态 | `js("document.body.innerText")` + 正则 | 取额度、积分、按钮文案 |
| 存证 | `bu.screenshot()` | 落盘后再归纳，别凭记忆写结论 |
| 等待异步 | 轮询 `innerText` 直到目标文本出现，失败再截屏 | 生图约 40 秒、多视图约 1 分钟 |

登录态：浏览器 profile 里已有会话，可直接复用；**复用现有 Chrome 会话**。遇登录/验证码，走 `interaction_request_action(type="browserControl")` 请人接管，密码/验证码一律交人接管。细则见下节。

## 登录与会话：先验判据，再动手

**会话存在哪**：Chrome 以 `--user-data-dir=/runtime/aio/app-data/browser` 起，登录一次后 cookie 落在该目录；同 profile 复用，不重复登录。模型侧**不保存、不代填账号密码**，只记账号档位（Tripo 现为专业版 Pro，到期 2027-01-01）。

| 项 | 判据（机读） | 处置 |
|---|---|---|
| 是否已登录 | 页面文本**无**「注册/登录」＋右上角有头像/积分数字/「升级」＋`/assets` 能列出自己的卡 | 任一条不过＝按未登录处理，别继续点上传/提交 |
| 掉态触发 | 改启动参数重启 Chrome；平台把 `browser-supervisor.json` 回滚成 `--disable-gpu` 后重启 | 重启**可能**掉登录、但不是必然（实测回滚重启后仍在线）；先验上一条再判断 |
| 掉态后交接 | 看到登录/验证码界面 | `interaction_request_action(type="browserControl", title="请登录…")` 交给人；不代填、不猜码、不换 UA/多开绕（会话在 profile，绕不过且触发风控） |
| 重登后复核 | ①无「注册/登录」②积分读数与账一致③目标资产在 `/assets` 可见 | 要建模再加 `canvas.getContext('webgl2')` 非空；缺 WebGL 是另一回事，见下节 |
| 重启后工具侧 | 旧 `ref` 失效、目标页可能空白 | **直接 `bu.navigate(url)` 重建页**，再 `snapshot` 取新 ref；坐标重取 `getBoundingClientRect` |

**硬规矩**：未登录不提交任何花钱/占额度动作（四图填好、价格核好却提交失败＝白填一轮）；登录在、WebGL 不在时症状是「资产卡只出蓝框、底部工具条不出现」，与登录/权限无关。

## 已知坑（都在上面那份实测里踩过）

| 症状 | 判据 | 处置 |
|---|---|---|
| 点了没反应、参数没变 | `data-trace-params` 与预期不符 | 多为**浮层遮挡**：先点空白关浮层再点一次 |
| 主按钮灰、无法提交 | `disabled=true` | 查前置条件（如图片模式要求**提示词非空**才解禁） |
| 首访 500 报 WebGL 上下文 | 页面标题仍是本站，刷新或换入口能恢复 | 与本机 WebGL 缺失同源：换入口能进页面，但查看器仍不加载；按下节处置，别只反复刷新 |
| 站点 503 `server: envoy` | curl 与浏览器同结果 | 先换域名（`.com` 可用的情形下优先用 `.com`，`.ai/.cn` 作为后备）；判据只覆盖当前出口，判据只覆盖当前出口 |
| 只有图没有文 | 提交按钮灰 | 补一句「角色 + 服饰 + 全身立绘 + 白底」这类最短提示词 |
| 以为改名成功，网页卡还是旧名 | 导出弹窗「文件名」已变，但 `i` 面板标题未变、无「模型信息已更新」 | 导出名≠资产名；网页改名只走 `i`→模型信息→铅笔→Enter，见 G1 白模生成卡改名节（g1-generation） |
| 点资产卡只出蓝框、主区不加载、底部没有「分享/导出」 | `canvas.getContext('webgl')` 为 `null` | **WebGL 缺失，不是点击坐标问题**：卡片是 2D 缩略图能选中，查看器要 WebGL 才起得来；见下节 |
| 智能 UV · 点 UV 岛核对 | 点 UV 布局里任一 UV 岛 → 3D 同步高亮（点模型也反选 UV 岛） | 点 `袖/躯干/裙/小臂` 各一次，判是否各自成 UV 岛；只给肉眼结论，不给 UV 岛数 |
| 智能 UV · 免费重试 | `button` 文案 `免费重试（N 次）`，N=3→2→1→0 | 每次约 60 秒，只变 packing；用完变「重试 10 积分/次」，展开 20/次 |
| 智能 UV · 查看原始 UV | 面板左下缩略图条（`button[aria-label^="智能 UV"]`，64×64） | **可切换的版本选择器**：点第 N 张 → 主布局与 Utilization 都切到该版；配合右上 `下载 UV 布局` 可一版出一张，**一次重展最多出四张布局图**；挑定后 Save 才落库 |
| 智能 UV · 下载布局 | `button[aria-label="下载 UV 布局"]`（40×40，面板右上） | 落 `uv-layout.png`（1024×1024、约 0.6MB）；超时重试即可，入口可用 |
| 贴图页 · 参考格自动带入 | 2×2 四张 `img[src*="/multiview_"]`，带锁标 | 自动带入=生成时的多视图，**必须验同批**：抓 URL → 本地降采样相关 ≥0.99 才用；否则点「相机」重传 4/4 |
| 贴图页 · 档位价签 | `2K / 4K / 8K` 三档按钮 | **默认停在 8K（约 30 积分）**；本项目默认 2K，提交前截图档位+价签 |
| 贴图页 · 签名到期 | `auth_key=<到期秒>-…` | 按到期秒折算 CST；过期则弹「请重新上传图片或刷新页面」，且任务会落到右侧另一资产（2026-12-08 实测 30 分做错件） |

## 桌面 VM 无 WebGL：查看器与导出整条断（2026-12-08 实测）

一行判据（在目标页里跑）：

```js
const gl = document.createElement('canvas').getContext('webgl2') ||
           document.createElement('canvas').getContext('webgl');
// gl === null 即命中
```

同一根因的三个症状，别分开归因：

- `/workspace/generate` 首访 500（Nuxt 报错），换入口（首页/侧栏）能进页面，但只是轻症；
- 工作台点资产卡只出蓝框选中，主区仍是「准备好创造新的 3D 模型了吗？」，底部「分享 / 导出 / 局部重试」整条不出现；
- `/3d-model/<slug>` 详情页只有「立即创建」，没有底部工具条；资产页 `管理` 也不出批量导出。

**常见误判（非根因）**：点击坐标漂移（`getBoundingClientRect` → 归一化算对了也一样不加载）；资产卡不可点（能选中，只是进不了 WebGL 查看器）；账号权限/订阅不够（同一账号在手机上工具条齐全）。

**处置**：VM 的 Chrome 启动参数里带 `--disable-gpu`（`ps -eo args | grep chrome` 可查），WebGL 直接不可用。要桌面端导出，只能换软渲染重启：

```
--use-angle=swiftshader --enable-unsafe-swiftshader
```

代价是登录态可能掉、要人接管重登一次（见上节「复用现有 Chrome 会话」，重启须人点头）。**不动浏览器即转手机端**，直接走手机端「导出」——移动端 WebGL 正常，底部工具条在；导出后按 G1 白模生成卡（g1-generation）的 `genintake` 落库。

### 修通步骤（2026-12-08 23:3x 实测，含导出全链）

1. 配置在 `/var/run/gem/browser-supervisor.json`（root:user 0640，须 `sudo` 改）：从 `browser.args` 删 `--disable-gpu`，加 `--use-angle=swiftshader`、`--enable-unsafe-swiftshader`；先备份 `.bak`。
2. `sudo kill <主 chrome pid>`。supervisor 每轮重读该 JSON，约 10 秒内按新参数重启；核对 `ps`：有 swiftshader、无 disable-gpu、端口仍 9222。
3. 本机实测这次登录态掉了（页面回「注册/登录」）；重登后积分与资产都在。掉态就 `interaction_request_action(type="browserControl")` 请人扫码/手机号，别代填。
4. 重登后：工作台右侧资产列点卡片 → 主区加载、HUD 出「拓扑 / 面 / 顶点」→ 底部工具条出现「分享 / 导出 / 局部重试」。
5. 导出弹窗三条坑：**格式每次默认 FBX**（要 GLB 每次手动切）；**切换格式会把文件名清空**（先选格式、再填名字）；下载用 `bu.wait_for_download(timeout=120)` 直接拿 `path`/`bytes`，别去 Downloads 猜文件名。
6. 单件完整序列：点卡片 → 等 5–6 秒 → 读 HUD → 点「导出」→ 选格式 → 填名 → 点弹窗里的「导出」（y 更小的那个按钮）→ `wait_for_download`。

## 坐标与枚举口径：截图 ≠ DOM（2026-12-09 实测，连错三次后补）

第一轮改名一次就成，纯属运气——当时正好点在悬浮按钮上。以下四条都是**踩坑后**才立的规矩：

**1. 截图是缩放过的，肉眼量必偏。** `bu.screenshot()` 出 1800×930，实际视口 1920×993（约 1.067 倍）。在截图上量像素再换算成 `click_xy` 的 0–1000，误差能到一整行——实测两次切错卡、一次点中星标。**优先从 DOM 取 rect，截图只用来确认状态。**

**2. 资产面板是两列，过滤 x 会漏一整列。** 左列 x≈1672、右列 x≈1790（页面坐标，视口 1920）。`a[href*=...]` 枚举时若加 `x>1700`，左列全丢——本轮因此把 `22:53` 的 4 条读成 2 条，还误判「勾选 4 只下 2」。枚举一律**不加 x 过滤**，按 `y` 分行、按 `x` 分列再分组。

**3. 列表新→旧，最新在顶部。** 找「刚生成的那一批」要 `scrollTop=0`（判据：`root.scrollHeight 1338 / clientHeight 825`）。滚到底只用于「确认有没有更早的漏项」，不是找新批次——方向搞反会得出「这批只有两条」的错误结论。

**4. 卡片动作行（`i` / 星 / ⋯）是悬浮按钮，坐标易串。** 选中卡后右下角三个小图标间距约 30px，点偏的两种可见后果：加了收藏（顶部 toast「已成功添加到我的收藏」）、或直接切到相邻卡（HUD 面数跳变）。点之前先 `scrollTop=0` + 重新取 rect；**判据**：点完看 `innerText` 是否出现「模型信息」，没出现就是没点中，点中后再填名字。

**5. 两层 transform 会让 JS rect 失真。** 右侧面板实测出现过 `x=1734, y=1338`（超出视口 993）的 anchor 坐标，说明面板内部有独立滚动/缩放容器。此时别用 rect 反算，改用 `bu.snapshot()` 的 ref：

```
bu.snapshot() → @d8:e26 a "12-08 22:53" [-> /workspace/generate/...]
bu.click("d8:e26")     # 正确：带 scope、不带 @
# bu.click("@d8:e26") → BU_REF_SHAPE
# bu.click("e26")     → BU_REF_UNSCOPED
```

ref 会随重载失效；导航/切卡后必须重新 snapshot。

**6. 下载重名加后缀。** 同名文件已存在时浏览器存成 `名字 (1).glb`，`wait_for_download` 返回的 `filename` 就带后缀；落库时改名，落库时去掉 `(1)`。

**7. 导出弹窗每次 y 会变。** 按钮在 789–830 之间浮动（弹窗高度随内容变），点前先截图确认「导出」黄按钮位置，每次重新截图定位。

**8. 列表枚举可直接用 snapshot 全量文本。** `snapshot()` 会列出全部 20 条 anchor（含 slug 尾段与时间），比 `document.querySelectorAll` 靠谱，还能直接 `click(ref)`。前提是同一次快照内操作。

### 改名实操：从卡片 `i` 到提交（2026-12-09 打通，两件 v3/v4 实测）

**定位公式**（页面坐标，`getBoundingClientRect` 取到卡 rect 后直接算）：

```
i 图标中心 = (card.x + 15, card.y + card.h - 25)
```

实测卡 `106×106` 时，三个悬浮按钮是 `button` 元素、`20×20`、`y = card.y + h - 21`，横向中心 `card.x+15 / +57 / +81`（i / 星 / ⋯）。**坐标一律取元素 rect**：截图上 `i` 在 1625、实点在 1677 附近，差 50px 就会点成星标（后果：顶部 toast「已成功添加到我的收藏」，资产被收藏）。

**面板与铅笔**：`i` 命中判据是 `innerText` 出现「模型信息」。铅笔在面板标题行最右，页面坐标约 `(1629, 152)`（截图 1527,142）；**偏 13px 就点到面板外**，点了没反应时先截图确认铅笔像素位置，别连点。

**React 受控输入框**（面板里名称一旦进入编辑态才会出现 `input`）：

```js
const i = [...document.querySelectorAll('input')]
            .find(x => x.type !== 'file' && x.value === '动漫女孩3d模型');  // 旧名做锚
const set = Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set;
i.focus(); set.call(i, '鞍马小春-制服-全身-v3');
i.dispatchEvent(new Event('input',{bubbles:true}));
i.dispatchEvent(new KeyboardEvent('keydown',{key:'Enter',keyCode:13,which:13,bubbles:true}));
```

`i.dispatchEvent` 的 Enter 与真键盘等价，能触发提交；判据是 `innerText` 含「模型信息已更新」，并再点一次 `i` 看标题是否换成新名（双证）。

**native 键盘不可用**：`bu.hotkey("ctrl+a")` 报 `BU_RUNTIME unsupported key: ctrl+a`；要全选就靠上面的 setter 覆盖，`press_key` 对组合键返回 unsupported。

**面板可能不换对象**：同一批里两条卡的 `22:53:31` 时间戳完全相同，光看时间戳判不出是哪张；**必须看标题名/参考图**。若标题还是旧名说明面板没切，重新点 `i`。

## 何时不交给模型

- 目标、边界、先做哪个：只能由人定（`scope-grill`）。
- 选版主观层（哪几件该在 UV 上分开、这版接不接）：人看图回答，模型只负责把主观层翻译成可回答的问题。
- 花钱步：卡上标价，模型停在确认前，人点头再跑。

## 截图坐标 vs 页面坐标（2026-09 01:31 破案，改掉旧口径）

`bu.screenshot()` 出的是 **1800×930**，页面视口是 **1920×993** → 截图是页面的 **0.9375 缩放**。换算只有一条方向：

```
页面 px = 截图 px / 0.9375          # 例如截图 (900,193) → 页面 (960,206)
归一   = 页面 px / (1920,993) * 1000 # → (500,207)
```

旧卡里「页面 = 截图 * 1.067」是同一公式乘反，会把点偏出 60px；`click_xy/drag` 传归一值，**只传归一值**。判据：点偏了不该重试十次，先量一次手柄/按钮的截图像素，换算后重打。

## 3D 编辑器的坑（局部重试页）

- **两块 WebGL 画布 + swiftshader 会把渲染进程打崩**：页面变 `500 Internal Server Error / Error creating WebGL context`，`canvas.getContext('webgl2')` 返回 null。此时不是网页坏了，是软渲染掉了。
- 平台会把 `/var/run/gem/browser-supervisor.json` 回滚回带 `--disable-gpu` 的配置；修法 = `sudo` 删 `--disable-gpu`、加 `--use-angle=swiftshader --enable-unsafe-swiftshader`，`sudo kill <主 chrome pid>` 后 ~10s 自动重启，WebGL 复测 true，**登录态会掉，需 `interaction_request_action(browserControl)` 请用户重登**。
- 该页 `bu.screenshot()` 常 30s 超时（CDP 抓不到帧），改用 `document.body.innerText` 读面数/按钮；等生成结束时再抓一张。
- 手柄拖拽本身能成，前提是坐标按上面换算（见 g1-white-model-check「重试编辑器」节）。

## 导出弹窗补记（v2 重试件实测）

- 工具栏「导出」标签在页面 `(1254,949)`，点它的中心才开弹窗；弹窗内改用弹窗自己的坐标（y≈949）去当弹窗里的「导出」（弹窗内约 y≈829 截图系）。
- 格式下拉展开后选项顺序：USD / FBX / OBJ / STL / GLB / 3MF，GLB 在页面约 `(1126,596)`。
- 文件名用 React setter 写，**切格式不会清名**；下载 `wait_for_download` 返回 `path/bytes`，本次 1,236,064 B。
- **「保存修改」= 原地覆盖原资产**（ID 不变、HUD 变新面数），不是出新卡；重试名额 ×3→×2，积分不变。

## 拖拽三坑（2026-09 02:4x 二次实测）

1. 手柄的 x、y 都必须从截图换算到页面再归一；只换 y 不换 x（469 vs 500）会偏 56px，直接翻视角。
2. 手柄与面边线有 10–20px 的视觉偏移，且长拖拽极易把相机转成俯视；俯视状态下「恢复初始选区」不管相机，需刷新页面重进。
3. 选区是轴对齐板：面部这类窄带（眼/颊高度）一旦包进碎片就必然包进眼睛，别做；这类碎片走 known_limits。

## 拖拽复测补遗（2026-12-19 蛋糕店员 v3 实跑）

1. **命中容差比想象的小**：拖柄是直径 ≈20px 的黄圆环，按压点要取**圆环像素圆心**（±5px 就可能落空）。稳妥做法：先 hover 让该面高亮成黄色半透明，从截图里量圆心再按。
2. **hover/press/move/release 要同一批发出**：CDP 单次往返在本机 ≈42 s（WebGL 页面忙）。先 hover、隔几十秒再 press，网页按"在背景上按下"处理 → **相机被拽成俯视、框没动**。一次调用内连发 hover → press → 3~4 move → release 才稳（实测 5 次调用 ≈3.5 min）。
3. **标定用本地 OBJ，不靠肉眼**：页面 HUD 面/顶点数与 `genintake` 落的 OBJ 对得上，先量模型脚底/头顶两行像素得到 px/m（本次 403 px/m @1270×697），再把目标世界 y 换算成屏幕 py 去拖，别靠"看着差不多"。
4. **俯视后只能刷新**：老坑（"恢复初始选区"不复位镜头）本次再验；重进「局部重试」后包围盒回到初始全身框，前面拖的进度作废。
5. **回退走右侧「历史记录」**：tab 无可访问名，按 DOM id `reka-tabs-v-0-0-9-trigger-history` 或 `getByRole('tabpanel', {name:'历史记录'})` 定位；条目「局部编辑 / 模型生成」各带 `⋯` → 「恢复此版本 / 另存为新模型」。恢复可来回切、几何级还原（IoU 1.0 实测），**但不退还局部重试配额**。

## 拖拽复测补遗（2026-12-19 雪菜常服 v3，computer-use 直连 Edge）

1. **坐标口径换通道了**：computer-use 直连桌面 Edge 时截图坐标=窗口像素，`drag` 直接传像素坐标即成；旧 0.9375 缩放 + 归一化换算仅适用于 CDP+swiftshader 环境，按控制通道区分。
2. 四个面柄（顶/底/左/右）各拖一次全中，相机保持正视；hover 高亮、单发 press 翻视角等老坑在直连通道均未复现。
3. 计费按钮直接带价签「重试选中区域 💰50」，无 ×3 免费名额显示；入口在 3D 工作台右侧资产列（能读到完整资产名），`/assets` 页缩略图无名称（详见 g1-white-model-check 2026-12-19 复测条目）。
