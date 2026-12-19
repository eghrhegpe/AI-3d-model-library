# serve 的启动期失败不再装成「服务起来了」（2026-12-06）

> 一句话：`viewer_serve` 拆前有三处能把启动失败演成正常启动——页面壳没拷全照常监听（全 404）、端口被占返 1 却被 `__main__` 吞成退出码 0、vendor 缺一声不响；现在前者 `rc=2` 拒启、端口占用改 2、vendor 转成显式警告，退出码不再被吞。
> 服役：证据
> 来源：本机实测（`TestViewerServePreflight` 4 条，含子进程端到端）
> 状态：已落地

## 一、三处「装了也能跑」

| 位置 | 拆前 | 后果 |
|---|---|---|
| `defect_viewer/` 未拷全（缺 `index.html`/`app.js`） | 无任何前置检查，正常 bind、正常打印 URL | 每个请求 404，肉眼只有浏览器控制台能看出；`run.py serve` 的 rc 也是 0 |
| 端口已被另一进程占 | `main` 返 1 | `__main__` 调 `main(a.port, a.log)` 不 `sys.exit` → 退出码恒 0；启动器判成功，请求随机落到旧进程 |
| `vendor/three.module.js` 缺 | 无提示 | 页面能开、3D 空；CI 里是 SKIP（依赖未安装不是页面缺陷） |

第三种是 P4 里的「降级但方向正确」——不能判红，否则 CI 无依赖时必红。所以它只警告。

## 二、改法

```python
def preflight(here=None) -> (missing, warn)
# missing: index.html / app.js 缺 → 拒绝启动 rc=2
# warn   ：vendor/three.module.js 缺 → 只打印安装提示（docs/756 §三）
```

- `main()` 开头先体检；`missing` 直接 `return 2`，不 bind。
- 端口占用从 `return 1` 改 `return 2`：这是「拒绝启动」（起了也不能保证请求落到新代码），与仓库「2 = 拒绝执行」一致；消息末尾补一句 `rc=2`。
- `__main__` 改 `sys.exit(main(a.port, a.log))`——**直接跑脚本**时返回值必须变成退出码。`run.py serve` 那条路本来就 `return main(...) or 0`，不受影响。

## 三、验收

`TestViewerServePreflight` 4 条：

1. 只有 `app.js` → `missing == ["index.html"]`，vendor 缺进 `warn` 不混进 `missing`；
2. 壳齐 + vendor 齐 → `([], [])`；
3. vendor 缺 → `missing == []` 且 `warn` 提到 `three.module.js`；
4. 端到端：测试里占一个端口，`subprocess` 跑 `python viewer/viewer_serve.py --port <占用的>`，断言 **退出码 2** 且 stdout 含 `rc=2`（拆前这条是 0）。

## 四、没动的

- 请求期 40 余处 `except Exception`（单请求降级 500 可接受）：要单独一轮，按「响应体是否把『读失败』写成空数据」分诊，同 docs/1035 §五 的判据。
- `_warm_meta_cache` 的后台线程兜底：预热失败只影响首屏速度，不影响判词。
- `_port_busy` 本身：`connect_ex` 的异常没接，但 socket 建不出来是环境问题，会当场抛。

## 五、下一批候选

- `viewer_serve` 请求期分诊（同上）。
- `toollint` 剩余 `res["error"]` 分支（`scripts-increment` 的 import 失败仍静默返回空）。
- `run.py` 里 8 处 `except Exception`：多为子命令分派的兜底，要看是否会把「脚本没跑」变成 rc=0。
