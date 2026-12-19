# 1075 · 3D 预览只在 switchData 真正提交后进视口

> 一句话：**`switchData()` 现在返回 `true` 仅当数据已提交（或本来就是同一份）；abort、旧代次、加载失败、`opts.fresh` 期间被抢都回 `false`。四个 3D 预览入口（UV 密度 / 面积壳 / 动作帧 / 白模直显）先检查返回值，再借 `#viewport`，避免把上一份 `D` 画进新预览。**
> 服役：证据
> 来源：用户「继续分析其余隐患」（接 docs/1074 的 WebGL 恢复）
> 状态：2026-12-07 落地；CDP 白模 3D 冒烟 0 条 `__vlog` 失败、viewport 2 canvas；定向 27/27、契约 28/28、无 GL 17+3、注释预算 11 通过

日期：2026-12-07
范围：`_rigcheck/defect_viewer/app.js`、`_rigcheck/tests/test_regression.py`

## 症状

`switchData()` 原来是「成功不返回值、失败也只 `return;`」：

```js
if (seq !== _switchSeq || !ok) return;
...
} catch (e) {
  if (seq !== _switchSeq) return;
  ...
}
```

四个 3D 预览入口只守自己的 `_previewSeq`：

```js
await switchData(`/api/obj-three?...`);
if (!isCurrent()) return;
```

`isCurrent()` 只看预览意图代次 + 当前资产/服装，**看不到 switchData 的加载结果**。如果这次 `switchData` 被另一个数据切换 abort、请求 500、或 `opts.fresh` 的 `metasFresh()` 期间被抢，`D` 仍是上一份；预览入口却会继续 `borrowViewport()`，把旧 `D` 的几何/材质铺到新预览的标题下。

它不会白屏，而是更难发现的「标题是 B、画面是 A」。

## 改动

### `switchData()` 返回提交结果

- 同一 URL 且不 force：`showPane` 后 `return true`（数据本来就是对的）。
- `opts.fresh` 等待 `metasFresh()` 期间被新切换抢走：`return false`。
- `loadJson` 返回 false（abort/超时/旧代次）或 `seq !== _switchSeq`：`return false`。
- 正常提交 `DATA = next` 并完成 `applyData/renderStats/syncUrl` 后：`return true`。
- `catch` 内：旧代次 `return false`；当前请求失败同样 `return false`，不再静默吞掉。

### 四个入口检查

```js
const ok = await switchData(...);
if (!ok || !isCurrent()) return;
```

覆盖：

- `openUVDensityPreview()`：`/api/obj-three` 智能 UV 件；
- `openArea3DPreview()`：`/api/area3d` 面积壳；
- `openAnim3D()`：动作逐帧读数；
- `openVariant3D()`：白模直显 `/api/obj-three`。

这些入口本来就检查 `D.load_error` 或 `borrowViewport()`，但只有 `switchData` 明确告诉它们「这次没提交」，才不会在失败/被抢时拿旧 `D` 继续。

## 实测

CDP 真实 Chrome，打开：

```
/?asset=千恋万花-丛雨&tab=variant&vtab=3d
```

3s 后：

```json
{"ready":true,"vlog_failures":[],"variantAsset":"读数 @ 00:12:07",
 "viewport":{"hidden":false,"canvases":2}}
```

即正常路径仍能进 3D、没有因新增返回值守卫误挡；`__vlog` 0 条失败。失败路径的防线由 `test_regression.TestViewerSwitchRaceGuard` 的四个入口静态断言守住（`const ok = await switchData(` ≥4、`if (!ok || !isCurrent()) return;` ≥4）。

## 回归

- `TestViewerSwitchRaceGuard` **4/4**（新增 `switchData` 返回 true/false 与四入口检查）
- 定向 `TestViewerPayloadPerf + TestStatusRefreshSWR + TestViewerSwitchRaceGuard + TestViewerWebGLContextUi`：**27/27**
- `viewer/viewer_contract_check.py --fixture`：**28/28**
- `tests/test_viewer_nogl.py`：静态 **17** + 端到端 **3**
- `tests/test_comment_budget.py`：PASS 11 项（注释 309 行 / 9508 字 / 编号 0）

## 边界

- 其它 `switchData(...)` 调用方仍可忽略返回值，行为与原来一致；只有四个 3D 预览入口依赖它。
- 同一 URL 的重复打开返回 `true`，不重新拉数；若调用方需要强制重取，仍传 `{force:true}`。
- `D.load_error` 的业务错误（HTTP 200 但 payload 是错误信封）仍由各入口原有的 `D.load_error` 检查处理，`switchData` 只负责「这份 D 是否属于本次提交」。

## 提交

- 代码：`f959b36` `fix(viewer): only enter 3D preview after data committed`
- 文档：本文件
