# `_do_POST_inner` 375 → 15：先织网，再按端点切

> 摘要：`_do_POST_inner` 375 行不是「一个函数太大」，是**八个端点住在一起**（只共用一个 `self._json`）——所以先织「拒绝路径 + 未知端点必须有 body」的网，再用 AST 机械切成 8 块，拆前拆后 12 条探针逐字节一致。
> 服役：证据
> 来源：本机实测（AST 解剖 + 假请求对象驱动 + 探针前后对比 + 全量回归）
> 状态：现役（成功路径仍零测试，见 §五）

**状态**：已落地（工具仓 `f0d08ec` 之后的拆分序列第 3 件；前两件是 `scan_asset` 896→182、`manifest.main` 767→377）。

## 一、解剖：它不是「一个函数太大」，是**八个端点住在一起**

AST 数完：375 行里 8 个 `if p == '/api/...'`，每个都是「读 req → 做事 → `self._json(...)` → return」，**彼此不共享状态**。所以它不是需要设计的坏结构，只是没被分过文件。

| 端点 | 原行数 | 拆出后 |
|---|---|---|
| `/api/ref-art` | 72 | `_post_ref_art` 72 |
| `/api/verdict` | 5 | `_post_verdict` 6 |
| `/api/analyze` | 18 | `_post_analyze` 19 |
| `/api/new-asset` | 43 | `_post_new_asset` 44 |
| `/api/render-variant` | 49 | `_post_render_variant` 49 |
| `/api/compare-shots` | 48 | `_post_compare_shots` 47 |
| `/api/compare-grid` | 40 | `_post_compare_grid` 37 |
| `/api/defect` | 83 | `_post_defect` 84 |
| （尾部 404） | 2 | 留在 `_do_POST_inner` |
| **合计** | **375** | **`_do_POST_inner` 15 + 8 个函数** |

整段只用了 `self` 的一个成员：`self._json`（50 处）。`self.path` / `self.rfile` / `self.headers` 都只在函数开头出现。这一条决定了后面的做法——**分支可以被一个假对象驱动**，不需要真 socket、不需要浏览器。

## 二、先织网：3 条用例、0.17 秒

`TestViewerPostEndpoints`：

1. **拒绝路径表**：10 行 `(path, payload, 期望码, 期望理由片段)`。每个端点至少一条。这不是形式主义——`/api/ref-art` 的 `../evil`、`/api/new-asset` 的空名、`/api/compare-grid` 的不存在资产，都是「路由接错就会静默走到别的分支」的位置。
2. **坏 JSON → 400**：`Content-Length: 5` + `{oops`。
3. **未知端点 → 404 且必须有 body**：这条测的是真事——此前只写一行 oplog 就 `return`，前端拿到空响应会一直 busy（155 号那类「按钮永久转圈」）。

为什么先织网：这是**写侧**（落盘、起子进程、改 asset.json）。拆坏了不是抛异常，而是「按钮点下去静默成功」。读侧重构错了我看得见，写侧看不见。

## 三、切法：一次机械变换，不手抄

用 AST 取每个分支的精确行区间 → `textwrap.dedent` 去掉方法体缩进、再补 4 空格 → `self._json` → `h._json` → 拼成 `def _post_xxx(h, req)` → 原位置换成 `_POST_ROUTES` 派发。

不手抄的理由很实际：这 8 块里有 50 个 `self._json` 调用、几十个 `return`，手抄必然漏；机械变换可以验证「残留 self 属性引用 = 0」。

**一次踩坑**：第一次变换我把缩进减了 4 格（8→4），但方法体实际是 12 格（函数 4 + if 4 + 体 4），结果 `IndentationError: unexpected indent`。改用 `textwrap.dedent` 让缩进自己算，不再手数。

## 四、验收

1. `TestViewerPostEndpoints` 3/3（拆前拆后都跑，作为对照）。
2. 探针脚本 12 条（8 端点 × 拒绝路径 + 未知路径）逐字节对比：**拆前拆后完全一致**。
3. 全量回归 176 → 179（含上面 3 条）全过。
4. 残留 `self.` 引用检查：8 个新函数里 **0 处**。

## 五、成功路径：先补能补的三个

拆完之后又补了两轮（`TestViewerPostEndpoints` 3 → 14 条），原则是**只测纯本地能验的**，不造假桩：

- **`/api/verdict`（写回 G2贴图观感.json）**：把 `_status_asset` / `_asset_file` 指到临时树，真读真写。验四件：状态与 label 一致、备注两端空白去掉、**备注传空要清掉旧备注**（否则上一次的裁定理由会跟到下一次）、每次写回留一条流水。
- **`verdict_log` 只留 100 条**：连打 105 次，长度必须停在 100。表无限长会拖慢首屏，而没人会翻第 101 条。
- **服装不一致 → 409**：不能把 A 服装的裁定写进 B 服装的表。这条是分离两套表的关键边界。
- **`/api/ref-art`（参考图登记）**：`_asset_root` 指到临时资产根，真拷一张 PNG、真改 `asset.json`。验：字节一致、`refs.character_art` 与 `refs.outfits.<服装>.views.<role>` 写对键、返回体带 `rel`；**没有 asset.json 时必须 `registered: false` 并在 note 里写明「refs 未落盘」**——图拷进去了但账没记，这是最容易假装成功的地方。
- **非图片后缀直接 400**：否则任意本机文件都会被拷进资产目录。
- **`/api/analyze` 的两条出口**：成功只回尾部 80 行 + 最近 3 份报告；失败时 `error` 带 rc、`report` 带原文——156 号那件事就是 traceback 被当成「正经报告」展示，两者必须分开。

**能验的三个都验了，剩下的验不了不是懒**：

`/api/new-asset` 原来列在这里，理由是「它起真子进程、落真 ROOT，没有换根的旋钮」。旋钮加上了：

`rigcheck_util.default_asset_root()` 认 `RIGCHECK_ASSET_ROOT`。加这一个 env 有两处用处——测试（子进程不认调用方 cwd，只认这个函数）、以及资产放在别的仓/盘时不必给每条命令手传 `--root`。加了之后 `new-asset` 的成功路径能真跑：临时目录 → `git init` + 一个叫 `rigcheck-assets` 的 remote（`check_asset_root` 认这个）→ 建出 `参考图/`、`说明.md`，而 status 刷新那 12 秒用桩顶掉，同时钉住「刷新失败也必须把目录留下、并在返回体里如实报 `status_refresh: false`」。另有一条反向断言：落点不像资源区时 400，且**不留下半截目录**。

### `/api/defect`：成功路径不行，但**失败契约**全部可测

它要 Blender 跑 `defect/defect_export.py`，而 CI 里没有 Blender——这在线上是**常态**，不是异常。所以这批测的不是「导出对不对」，是「坏了怎么说话」：

- **没配 Blender → 500 + 可执行提示**（`RIGCHECK_BLENDER`）。只说「失败」用户只能猜。
- **Blender 跑挂 → 500 + rc + 末 12 行日志**。同时断言**跑之前必须清掉旧件**：`_clear_stale_out` 是防「上一轮读数冒充这一轮成功」的唯一一道闸，它一旦失效，崩了也会显示成功。
- **rc=0 但没出文件 → 200 + `ok:false`**。Blender 说自己成功时不能信 rc，只能信文件能不能整份解析——这是「半截输出」与「成功」的分界。
- **动作模式的失败文案必须说「动作导出」**，不能和形变模式串台（两套 mode 共用一段收尾逻辑，最容易复制粘贴错）。

| 端点 | 为什么还测不了 |
|---|---|
| `/api/render-variant` / `/api/compare-shots` / `/api/compare-grid` | 都要 Blender 或 GLB 探针；CI 里没有 Blender，本地跑也只能靠真资产，不是「一条夹具能钉住」的形状 |
| `/api/defect` 的**成功**路径 | 同上：要一份带骨架与权重的合成 GLB 当真的探针输入；失败契约已全覆盖，成功契约等这份夹具 |

也就是说：**8 个端点里 4 个有成功路径、5 个有失败契约（含 `/api/defect`），剩下 3 个的阻塞点是同一个——需要 Blender 或 GLB 探针**，不是「还没轮到」。

## 六、接线：`run.py check` 给 13 个脚本一个调用方

前面几步做的是「让读数写得出来」（`--json` 覆盖率 3 → 13 / 15）。但**写出来没人调**等于白做：读数落在哪、用的哪一版，全凭当时那个人记得什么。所以补一层名字表：

```bash
python _rigcheck/run.py check --list
python _rigcheck/run.py check parts-tab            # 落 reports/checks/parts-tab.json
python _rigcheck/run.py check normalize-paths --allow-write
```

三件事被固定下来：

1. **谁在跑**：名字 ↔ 脚本一一对应（`CHECKS` 表），测试断言每个脚本存在且真收了 `--json`——否则「统一入口」是假的。
2. **落到哪**：默认 `reports/checks/<名字>.json`，是**固定路径**而不是带时间戳的。代价是「只能看最近一次」，收益是下游可以按名字引用；要留档就 `--json-out` 指到别处。
3. **会不会改盘**：`arp-patch` / `normalize-paths` 会改文件，默认拒绝执行，必须显式 `--allow-write`。这两条一跑就动 `asset.json`，混在「检查」里最危险。

两条刻意的设计：

- **不替你起 serve**。7 个浏览器检查需要控制台在跑，但起 serve 是长驻进程——混进一条检查命令里，人以为命令退出了、其实端口还占着。`--print-cmd` 会把「先另开一个终端」这句话打出来。
- **rc 原样透传**。检查失败不能被 `run.py` 吃成 0；测试里用一个故意 `sys.exit(3)` 的假脚本钉住这条。

## 七、后果自负：契约闸在拆分当天就瞎了

拆完之后 `doctor` 变红，报的不是别的，是 `doctor/viewer`：

```
前端 fetch 19 个 /api/*，后端实现 11 个
× 前端调用但后端无此端点：analyze, compare-grid, compare-shots, defect,
  new-asset, ref-art, render-variant, verdict
```

这 8 个正是刚搬进 `_POST_ROUTES` 的那 8 个。`run.py` 的盘点正则写的是 `p == ["']/api/x["']`——**只认 if 链，不认字典键**。于是「端点还在、只是换了派发方式」被读成「后端压根没实现」。

这是拆分里最典型的一种自伤：被测物的**形状**变了，而测它的工具还在按旧形状取数。闸门失效比端点缺失更麻烦，因为它报的是假红——假红多了，真红就没人看了。

修法与验收：

- `run.py` 加 `_RE_PY_ROUTE_DICT = /api/<name>["']\s*:\s*_post_`，`impl` 取两种取法的并集 → 19/19 对齐。
- 回归补 `TestViewerEndpointInventory`：直接调 `_run_viewer_contract()`，断言 rc=0 且输出里 8 个 POST 名字一个都不在「后端没有」名单里。这条测试的价值在于**它测的是闸门本身**，不是端点——以后谁再改派发形状，先撞这里。
