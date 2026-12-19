# 1054 · 查看器页面级竞态：慢 A 不能覆盖快 B 的 pane

> 一句话：**参考图、变体、分件、贴图与 3D 预览各自加请求代次**；慢 A 晚到不再把 A 的图/卡片铺到 B 的页面上，真机两资产探针从「资产名 B + 内容 A」变为全 B。
> 服役：证据
> 来源：用户「来吧」（接 docs/1052 的 switchData 代次线）
> 状态：2026-12-06 落地；契约 28/28、定向回归 2 条；贴图页因样本 0 条 reports 只做源码守卫

日期：2026-12-06
范围：`_rigcheck/defect_viewer/app.js`、`js/texture.js`、`js/variant_reads.js`

## 症状

`0707c5f` 只守住了 `switchData()` 的 `D/DATA`。页面自己的异步取数仍会在 `await` 后直接写 DOM：

- 在「参考图」点 A，马上切 B；最终标题/顶栏是 B，网格却是 A 的图；
- 在「变体」点 A，马上切 B；最终 B 的生成源下出现 A 的变体卡或 A 的「无变体读数」提示；
- 分件表、3D 选件 chip、S5 贴图页同理；
- 3D 预览共用一个 `#viewport`，慢 A 晚到会借走 B 的视口。

它和白屏不同：页面看起来完整，只是内容属于另一件资产。

## 改法

所有会写页面的异步函数都在入口取一个代次，在每个 `await` 之后、写 DOM 之前检查：

- `app.js`：`_refRenderSeq`、`_partRenderSeq`、`_vRenderSeq`、`_vPickSeq`
- `js/texture.js`：`_texRenderSeq`
- `js/variant_reads.js`：`renderVariantDiff` / `renderRedrawCandidates` 接收 `isCurrent`，矩阵和局部重绘 banner 在晚到时都不写
- `_previewSeq`：`openVariant3D`、`openUVDensityPreview`、`openArea3DPreview`、`openAnim3D` 共用；后一个预览会让前一个在 await 后直接退出

检查条件不只看 seq，还绑当前 `dir`（3D 预览另绑 `_vActiveObj` / `curOutfit`），避免「代次没变但资产已换」也能写进去。

## 证据

用真实两件资产（A=`千恋万花-丛雨`，B=`千恋万花-常陆茉子`）做慢 A / 快 B：

- 参考图：A 的 `/api/refimgs` 延迟 900ms，B 立即返回；改前 `gasset=B` 但 `#refimgGrid` 的 6 张图全部是 `dir=千恋万花-丛雨`；改后 6 张全部是 `dir=千恋万花-常陆茉子`。
- 变体：A 的 `/api/partmap` 延迟 900ms；改前 B 的页面显示 A 的「生成源「制服·tripo3d-p2」无变体读数（先跑 variant_scan）」；改后显示 B 的 5 个变体（`智能网格/常陆茉子-校服1..4`、`贴图生成（8Kpbr）/常陆茉子-校服4-v1`）。

回归：

- `viewer/viewer_contract_check.py --fixture`：28/28 通过。
- `viewer/viewer_contract_check.py --boot-only`：4/4 通过。
- `test_regression.TestViewerSwitchRaceGuard`：2 条通过（新增页面级源码守卫）。
- 无 WebGL：主舞台 + UV 页的既有检查仍通过。

## 边界

- 贴图页本次只做了源码守卫和静态检查；当前库两件样本的 `/api/texture` 都是 0 条 reports，没有真实贴图读数做延迟 A/B 实测。
- 预览入口的守卫已验证到源码和路径，但没有为每个 `open*` 单独造 900ms 延迟的端到端用例。
- 本轮仍没有 fetch 超时/取消；被丢弃的 A 请求会继续跑完，只是不写页面。
