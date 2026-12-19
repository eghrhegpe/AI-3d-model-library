# 1074 · WebGL 上下文丢失提示与“重试恢复”真能恢复

> 一句话：**`stage3d`/`uv3d` 丢失 WebGL 时显示可见提示；“重试恢复”不再调 Three 的 `forceContextRestore()`，改为在丢失前抓住 `WEBGL_lose_context` 扩展对象并直接 `restoreContext()`。CDP 实测按钮从“仍显示丢失”变为“3D 已恢复”，1.6s 后提示自动隐藏。**
> 服役：证据
> 来源：用户「继续分析其余隐患」（接 docs/1073 的 status boot 非阻塞）
> 状态：2026-12-07 落地；CDP 真实页面丢失→点按钮→恢复通过；`TestViewerWebGLContextUi` 2/2、定向 27/27、契约 28/28、无 GL 17+3、注释预算 11 通过

日期：2026-12-07
范围：`_rigcheck/defect_viewer/js/webgl_context_ui.js`（新增）、`stage3d.js`、`uv3d.js`、`_rigcheck/tests/test_regression.py`

## 症状

原来的 3D 页面只有 Three 自己的 `webglcontextlost` 监听：上下文被浏览器/驱动收回时，canvas 停住，但页面没有任何说明。用户看到的是“模型卡死”，无法区分是资产没加载、接口失败还是 GPU 上下文丢了。

第一版提示补上后：

- `loseContext()` 后提示能正常出现：“3D 上下文丢失 / 浏览器或驱动收回了 WebGL，正在等待自动恢复…”；
- 但点击“重试恢复”（调用 `renderer.forceContextRestore()`）后，1.2s 后标题仍是“3D 上下文丢失”；
- 同一个页面里直接用丢失前保存的 `WEBGL_lose_context.restoreContext()`，`isContextLost()` 变 `false`，标题变“3D 已恢复”。

说明恢复能力存在，失效的是按钮走的那条 Three 路径。

## 根因

Three 的 `forceContextRestore()` 实现是：

```js
const extension = extensions.get('WEBGL_lose_context');
if (extension) extension.restoreContext();
```

`extensions` 是渲染器内部缓存；context 丢失后再 `extensions.get()` 拿不到这个扩展，`extension` 为 `null`，函数静默无操作，不抛错。于是按钮看起来被点了，实际没有发出 `restoreContext()`。

## 改动

### 新增 `webgl_context_ui.js`

- `watchWebGLContext(canvas, renderer, host)`：
  - 给宿主补 `position:relative`（仅 static 时），挂全屏半透明 overlay；
  - `webglcontextlost`：`preventDefault()` 阻止浏览器永久丢弃，显示“3D 上下文丢失”，8s 后把副文案改为“等待恢复超时。可以点‘重试恢复’，或重新加载页面。”；
  - `webglcontextrestored`：显示“3D 已恢复”，1.6s 后隐藏；
  - “重新加载页面”始终可用；
  - 返回 `{ dispose, isLost }`。
- **关键修复**：初始化时先取：
  ```js
  const gl = renderer.getContext?.();
  loseExt = gl?.getExtension?.('WEBGL_lose_context') || null;
  ```
  重试按钮优先调用 `loseExt.restoreContext()`；只有拿不到扩展时才回退到 `renderer.forceContextRestore()`。
- 重试按钮点击后禁用 1.2s，避免连续点；恢复事件到达后 overlay 自动收起。

### 接入

- `stage3d.js`：renderer 创建成功后 `watchWebGLContext(canvas, renderer, canvas.parentElement)`。
- `uv3d.js`：同样接入，并在 `dispose()` 里调用 `contextWatch.dispose()`，切页/换数据不残留监听器和 overlay。

## 实测

CDP 真实 Chrome 页面，主舞台 canvas：

1. `loseContext()` → `note.hidden=false`，标题“3D 上下文丢失”，副文案“浏览器或驱动收回了 WebGL，正在等待自动恢复…”；
2. 点“重试恢复”按钮；
3. 1.2s 后标题“3D 已恢复”，`note.hidden=false`（还在 1.6s 展示窗口内）；
4. 2.0s 后 `note.hidden=true`，overlay 收起。

修复前同一条探针：点按钮 1.2s 后标题仍是“3D 上下文丢失”。修复后按钮恢复成功，且不依赖 Three 内部缓存。

## 回归

- `TestViewerWebGLContextUi` **2/2**
  - 静态：丢失/恢复文案、`preventDefault`、捕获扩展、`stage3d`/`uv3d` 接入、`contextWatch.dispose()`；
  - Node 行为探针：丢失事件 → overlay 显示；点重试 → 已捕获扩展的 `restoreContext()` 被调用 1 次；恢复事件 → “3D 已恢复”。
- 定向 `TestViewerPayloadPerf + TestStatusRefreshSWR + TestViewerSwitchRaceGuard + TestViewerWebGLContextUi`：**27/27**
- `viewer/viewer_contract_check.py --fixture`：**28/28**
- `tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**
- `tests/test_comment_budget.py`：PASS 11 项（注释 309 行 / 9508 字 / 编号 0）

## 边界

- `WEBGL_lose_context.restoreContext()` 主要覆盖浏览器/测试主动丢失；真实 GPU 重置/驱动崩溃后浏览器未必允许页面强制恢复。此时“重新加载页面”是可靠兜底，overlay 不会把“已恢复”谎报出来。
- `stage3d` 是常驻主舞台，没有销毁路径，因此不额外处理 `dispose`；`uv3d` 会随页面切换销毁，已显式清理。
- 无 WebGL 的降级路径不变：renderer 创建失败时不会挂这个 overlay，仍走原有“3D 视图不可用”提示。

## 提交

- 代码：`cfd2081` `fix(viewer): make WebGL retry use captured lose_context extension`
- 文档：本文件
