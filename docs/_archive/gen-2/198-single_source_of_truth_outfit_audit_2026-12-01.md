# 198 · 多服饰「单一事实源」审计与接管

> 一句话：渲染器不判服装，断链在派生层；补写 primary_outfit + source 标记
> 服役：证据
> 来源：本机实跑
> 状态：—

**2026-12-01 定。** 用户问「单一事实源是否稳固，哪些预览器做了服饰判断，接一下」。
本文记录审计结论、断链证据、接管动作与复核命令。

## 一、审计结论：渲染器不判服装，断链在派生层

只读扫描 10 处判断点后确认：

| 层 | 是否判服装 | 说明 |
|---|---|---|
| 渲染器 `mesh/mesh_render.py` / `part/part_color.py` / `tools/part/obj_three.py` | **否** | 只接显式 obj/tag，无 outfit 字面量；`obj_three` 仅从路径取资产目录名，不判服装 |
| 后端 `viewer/viewer_serve.py` | 是 | 权威层读 `refs.outfits`；推测层用目录名 + 文件名关键词猜归属 |
| `rigcheck_util.implicit_main_outfit` | 是 | **主服装靠 `refs.character_art` 路径首段猜** |
| `status_scan._dimensions_for` | 是 | 从 refs 派生 outfits；单服装硬造「默认」；调用 implicit 猜主服装 |
| 前端 `app.js` | 是 | status 的 `a.outfits` + URL 参数；封面图在 role=cover 缺失时靠 token 模糊匹配 |

**根因不是接错，是权威字段全空**：对拍 8 个有 asset.json 的资产，
`files.primary_outfit` **全部缺失**。于是 implicit 路径推导成为事实上的主源，
`status.json` 再把它传给查看器——单一事实源名存实亡。

顺带挖出一个真错位：芳乃 `refs.character_art=校服`，但 `files.gen_outfit=私服`，
`status_scan` 把私服当 primary，导致**校服那项的 `delivered` 标记取了私服的交付指针**。

## 二、接管动作

1. **补写权威字段**（7 个资产，官方命令，只加字段不重跑交付链）：

   ```
   python _rigcheck/tools/asset/manifest.py --asset X --primary-outfit 名 --out X/asset.json
   ```

   值取 `refs.character_art` 指向的真实服装层目录（已对拍目录存在）：
   丛雨=常服、常陆茉子=校服、朝武芳乃=校服、鞍马小春=和服、马庭芦花=和服、
   战舰少女-独角兽=常服、永不枯萎…莲=常服。
   碧蓝航线-独角兽的 `refs.character_art` 不在服装层目录，保持存量「默认」，未硬写。

2. **`status_scan._dimensions_for` 接回权威源**：`main = _primary or implicit_main_outfit(...)`，
   每个 outfits 项加 `source`：`asset.json` / `derived:refs` / `derived:path` / `derived:default`。
   **单服装不再硬造「默认」**——常陆茉子现在显示「校服」、小春显示「和服」，
   这正是「看资产不知道是哪个服饰」的一大半来源。

3. **前端可见性**：顶栏服装徽标悬停提示显示来源——
   `✓ 服装归属来自 asset.json（单一事实源）` 或 `⚠ …由路径/注册表推导，asset.json 未声明`。

## 三、复核证据

- 重跑 `python _rigcheck/run.py status .` 后：
  丛雨 `[('常服','asset.json'),('和服','derived:refs')]`；
  朝武芳乃 `[('校服','asset.json'),('私服','derived:refs'),('居家服','derived:refs')]`；
  常陆茉子 `[('校服','asset.json')]`；鞍马小春 `[('和服','asset.json')]`。
- `python _rigcheck/tests/test_ledger_metrics.py`：**58 tests OK**。
- 浏览器实测：常陆茉子顶栏服装从「默认」变为「校服」；切换联动与 URL 同步保持上一轮行为。

## 四、剩余边界（没接，故意留着）

- `viewer/viewer_serve.py:386-393` 的**未登记图**仍用目录名猜归属——这是推测层兜底，
  界面已明示「权威/推测」分层，接死反而会丢图（docs/138/716）。
- `app.js` 封面图在 `role=cover` 缺失时仍用 token 模糊匹配 `shots_dirs`；
  主链已走 `renderOf(a, RENDER_ROLE.cover)` 单一源，属降级分支，优先级低。
- `tools/gate/dimension_check.py` / `run.py` 的测试夹具与提示里仍有硬编码服装名（`和服`/`常服-分件图`），
  是断言样本不是归属判据，不影响事实源。
- 两仓改动均未提交：主仓 7 份 asset.json + 本文；`_rigcheck` 的 infrastructure/registry/status_scan.py / app.js 需单独提交。
