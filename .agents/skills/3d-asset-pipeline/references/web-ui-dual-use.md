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
| 读状态 | `js("document.body.innerText")` + 正则 | 取额度、积分、按钮文案 |
| 存证 | `bu.screenshot()` | 落盘后再归纳，别凭记忆写结论 |
| 等待异步 | 轮询 `innerText` 直到目标文本出现，失败再截屏 | 生图约 40 秒、多视图约 1 分钟 |

登录态：浏览器 profile 里已有会话，可直接复用；**不要重启或另起 Chrome**。遇登录/验证码，走 `interaction_request_action(type="browserControl")` 请人接管，别猜密码、别绕。细则见下节。

## 登录与会话：先验判据，再动手

**会话存在哪**：Chrome 以 `--user-data-dir=/runtime/aio/app-data/browser` 起，登录一次后 cookie 落在该目录；同 profile 复用，不重复登录。模型侧**不保存、不代填账号密码**，只记账号档位（Tripo 现为专业版 Pro，到期 2027-01-01）。

| 项 | 判据（机读） | 处置 |
|---|---|---|
| 是否已登录 | 页面文本**无**「注册/登录」＋右上角有头像/积分数字/「升级」＋`/assets` 能列出自己的卡 | 任一条不过＝按未登录处理，别继续点上传/提交 |
| 掉态触发 | 改启动参数重启 Chrome；平台把 `browser-supervisor.json` 回滚成 `--disable-gpu` 后重启 | 重启**可能**掉登录、但不是必然（实测回滚重启后仍在线）；先验上一条再判断 |
| 掉态后交接 | 看到登录/验证码界面 | `interaction_request_action(type="browserControl", title="请登录…")` 交给人；不代填、不猜码、不换 UA/多开绕（会话在 profile，绕不过且触发风控） |
| 重登后复核 | ①无「注册/登录」②积分读数与账一致③目标资产在 `/assets` 可见 | 要建模再加 `canvas.getContext('webgl2')` 非空；缺 WebGL 是另一回事，见下节 |
| 重启后工具侧 | 旧 `ref` 失效、目标页可能空白 | **直接 `bu.navigate(url)` 重建页**，再 `snapshot` 取新 ref；坐标重取 `getBoundingClientRect` |

**硬规矩**：未登录不提交任何花钱/占额度动作（四图填好、价格核好却提交失败＝白填一轮）；登录在、WebGL 不在时症状是「资产卡只出蓝框、底部工具条不出现」，别当登录或权限问题。

## 已知坑（都在上面那份实测里踩过）

| 症状 | 判据 | 处置 |
|---|---|---|
| 点了没反应、参数没变 | `data-trace-params` 与预期不符 | 多为**浮层遮挡**：先点空白关浮层再点一次 |
| 主按钮灰、无法提交 | `disabled=true` | 查前置条件（如图片模式要求**提示词非空**才解禁） |
| 首访 500 报 WebGL 上下文 | 页面标题仍是本站，刷新或换入口能恢复 | 与本机 WebGL 缺失同源：换入口能进页面，但查看器仍不加载；按下节处置，别只反复刷新 |
| 站点 503 `server: envoy` | curl 与浏览器同结果 | 先换域名（`.com` 可用的情形下不要死磕 `.ai/.cn`）；判据只覆盖当前出口，别断言站点下线 |
| 只有图没有文 | 提交按钮灰 | 补一句「角色 + 服饰 + 全身立绘 + 白底」这类最短提示词 |
| 点资产卡只出蓝框、主区不加载、底部没有「分享/导出」 | `canvas.getContext('webgl')` 为 `null` | **WebGL 缺失，不是点击坐标问题**：卡片是 2D 缩略图能选中，查看器要 WebGL 才起得来；见下节 |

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

**不要误判成**：点击坐标漂移（`getBoundingClientRect` → 归一化算对了也一样不加载）；资产卡不可点（能选中，只是进不了 WebGL 查看器）；账号权限/订阅不够（同一账号在手机上工具条齐全）。

**处置**：VM 的 Chrome 启动参数里带 `--disable-gpu`（`ps -eo args | grep chrome` 可查），WebGL 直接不可用。要桌面端导出，只能换软渲染重启：

```
--use-angle=swiftshader --enable-unsafe-swiftshader
```

代价是登录态可能掉、要人接管重登一次（见上节「不要重启或另起 Chrome」，重启须人点头）。**不动浏览器就别在桌面端继续找出入口**，直接走手机端「导出」——移动端 WebGL 正常，底部工具条在；导出后按 S2 的 `genintake` 落库。

### 修通步骤（2026-12-08 23:3x 实测，含导出全链）

1. 配置在 `/var/run/gem/browser-supervisor.json`（root:user 0640，须 `sudo` 改）：从 `browser.args` 删 `--disable-gpu`，加 `--use-angle=swiftshader`、`--enable-unsafe-swiftshader`；先备份 `.bak`。
2. `sudo kill <主 chrome pid>`。supervisor 每轮重读该 JSON，约 10 秒内按新参数重启；核对 `ps`：有 swiftshader、无 disable-gpu、端口仍 9222。
3. 本机实测这次登录态掉了（页面回「注册/登录」）；重登后积分与资产都在。掉态就 `interaction_request_action(type="browserControl")` 请人扫码/手机号，别代填。
4. 重登后：工作台右侧资产列点卡片 → 主区加载、HUD 出「拓扑 / 面 / 顶点」→ 底部工具条出现「分享 / 导出 / 局部重试」。
5. 导出弹窗三条坑：**格式每次默认 FBX**（要 GLB 每次手动切）；**切换格式会把文件名清空**（先选格式、再填名字）；下载用 `bu.wait_for_download(timeout=120)` 直接拿 `path`/`bytes`，别去 Downloads 猜文件名。
6. 单件完整序列：点卡片 → 等 5–6 秒 → 读 HUD → 点「导出」→ 选格式 → 填名 → 点弹窗里的「导出」（y 更小的那个按钮）→ `wait_for_download`。

## 何时不交给模型

- 目标、边界、先做哪个：只能由人定（`scope-grill`）。
- 选版主观层（哪几件该在 UV 上分开、这版接不接）：人看图回答，模型只负责把主观层翻译成可回答的问题。
- 花钱步：卡上标价，模型停在确认前，人点头再跑。
