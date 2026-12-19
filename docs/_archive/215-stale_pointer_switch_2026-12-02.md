# 215 · 过时指针切换轮：文档悬空引用、死哈希、绝对路径读数，与一次「退役改保留」的自证伪（2026-12-02）

> 摘要：过时指针切换：文档悬空引用 11→0；核心是自我证伪——上轮判 tripo_move_to_sym「6 条路径全死」错在按仓库根解析，真缺陷是删了 fr 赋值
> 服役：证据
> 来源：`blender -b` 逐件 sha256 对拍 + `reports/tripo_public_scripts_recheck_2026-12-02.json`（该机读读数按 `docs/219` 已出库（料不进库）、结论按已转述读——复核即把 9 份手抄脚本在对应资产 `.work/tripo_redo/` 重跑一遍，见 `136` §补记）+ `run.py status` red 0
> 状态：12-02 建

**触发**：用户「继续分析还有啥过时数据需要切换的吧」→「动手吧」。
本轮五条（P1 文档路径 / P2 死哈希 / P3 读数绝对路径 / P4 冻结指纹复验 / P5 盘上外来件）。
**最重要的一条是本轮对自己上一轮结论的证伪**（§四），所以先说结论再上数字。

## 一、结论先行

1. **文档悬空引用 11 条 / 8 篇 → 0 条 / 0 篇**，且接缝读数归属**零回归**（`red 0`、`yellow 16` 不变）。
2. **8 篇文档的工具仓短哈希全不可解析**，统一加注（不删引用——哈希记的是当时的顺序，内容仍在 HEAD 可 grep）。
3. **4 个 writer 的 `source` 字段改存仓库相对路径**；消费侧同轮加绝对形式兼容，老读数不重写也不失去归属。
4. **`tripo/tripo_move_to_sym.py` 不用退役**：上一轮我判它「6 条路径全死」是**扫描口径错**（按仓库根解析资产相对路径）。
   实测 8 条前置件全在盘；真缺陷是 11-30 收敛引入的 `fr` NameError（脚本当天起一跑即崩）。修完 **9/9 对拍命中 `136` 指纹表**。
5. **`$dst`（46 MB / 2,017 文件，MikuMikuDance 安装包）整夹移出仓库** → `D:/GameDev/sandbox/MikuMikuDance`。
6. **新增 toollint 规则 12**（`diagnostics/probes/unbound_scan.py`）：静态抓「只读从未绑定」的名字——本轮那条 NameError 就是这个形状，
   而 `py_compile` 与前 11 条规则一个都抓不到。现网 139 个脚本 0 命中。

## 二、P1 文档悬空引用：改扫描器口径，而不是改文档去迎合扫描器

改前的 11 条分三类，逐类判「谁错了」：

| 类 | 例 | 判词 | 处理 |
|---|---|---|---|
| 真死路径 | `README.md` 的 `obj原始模型（…）/` 旧命名 | 文档错（存储 v3 已改名，`148`） | 改文档：`生成源（<端>-<版本>）/原始/` |
| 扫描器误判 | 绝对路径 `D:/GameDev/…` 指向存在的资产件 | **扫描器错**：ABS 分支只比仓库根 | 改扫描器：ABS 也按各资产目录解析一次 |
| 示例占位 | `x.obj`、`N.*`、`…` | 扫描器错：把文档里的示意路径当引用 | 改扫描器：占位形态直接跳过；确属历史留档的行加 `dangling-ok` |

**`dangling-ok` 的豁免窗是 `range(ln, ln-4, -1)`（当前行 + 上两行）**——首版写 `ln-3` 只差一行，
表格里同一行的标记就认不到（实测：芳乃/百可花的表行加完标记仍报红）。
留档类只 2 处需要豁免（`docs/137` 的百可花 Tripo 件、`说明.md` 的旧指针），其余靠改名与扫描器修正消化掉。

## 三、P2 死哈希：加注不删证据

`docs/141/142/143/146/147/150/152/169` 各引用若干 2026-11-30 之前的工具仓短哈希，
`git -C _rigcheck cat-file -t <hs>` **全部不可解析**（11-30 那次工具仓历史重写所致，同 `151` 对 `197ceac` 的处置）。
统一在每篇首个 `# ` 标题后插一段注：哈希只记当时顺序，**改动内容仍在 HEAD 可验**（按文件名/函数名 grep 现版源码）。
**没有逐条核到单个哈希**（成本与收益不成比），注的口径是「本文全部引用哈希不可解析」，实测口径见注内命令。

## 四、P4 公共脚本对拍复验：一条「退役」结论是怎么错的（本轮核心）

### 4.1 上一轮的判定与它错在哪

上一轮死路径扫描把 `tripo/tripo_move_to_sym.py` 报成「配置表 6 条路径全死 → 退役候选」。**错因**：
`ASSETS[*]["new"|"old"]` 存的是**资产目录内相对路径**（`main()` 里 `os.path.join(asset_root, cfg["new"])`），
扫描器按仓库根解析 → 必然大面积红。回盘实测：

| 件 | `stageB_sym.blend` | 旧动作 blend | 在盘 |
|---|---|---|---|
| 丛雨 / 芦花 / 小春 / 芳乃 | `.work/tripo_redo/` | `.work/tripo_redo/`（芳乃在 `绑定成品/`） | **8/8 全在** |

**教训（`AGENTS`「行号是写作快照」的同族）：路径判词要先认它的基准目录。** 判据本身没错，
错在拿仓库根的尺子量资产相对路径；如果照上一轮的结论退役，会删掉一个仍在用的公共脚本。

### 4.2 真缺陷：11-30 收敛留下的 NameError

`160f1a9`（R16 重复收敛，2026-11-30）把挂轨循环换成 `riglib.nla_add()`，**赋值 `fr = act.frame_range` 随循环一起删了**，
而下一行 `print(..., int(fr[0]), "->", int(fr[1]))` 还在读它 → 第一个动作即 `NameError`。
`nla_add` 返回 `(track, strip)`，调用方当时把返回值丢了，所以没有任何路径能让 `fr` 有定义。

- **窗口**：11-30 提交 → 12-02 修复，两天无人发现（`py_compile` 通过，无头运行没人再跑它）。
- **后果有限**：崩溃点在 `save_as_mainfile` / `export_glb` **之前**，所以没产出半成品 .blend/.glb，
  各资产 `.work/tripo_redo/` 里的旧产物仍是 11-29 那批有效件。
- 讽刺的是 `136` §五 早写了纪律「改公共脚本 = 改所有件的产出：动之前先跑一遍 9 件对拍」——
  纪律在，闸不在，收敛时没人重跑。本轮把这条纪律变成 §五 的静态闸。

### 4.3 修复后 9/9 对拍（`blender -b --factory-startup`，逐件 sha256 前 12 位）

复现命令（输出全部指到 `legacy/tmp/`，不覆盖 `.work/` 与交付件）：

```powershell
blender -b --factory-startup --python _rigcheck\tripo/tripo_move_to_sym.py -- --asset 千恋万花-丛雨 `
    --out-glb _rigcheck/legacy/tmp/t.glb --out-blend _rigcheck/legacy/tmp/t.blend
```

| 资产 | `tripo_move_to_sym` 重跑 | `136` 表 | `tripo_anim_apply` 重跑 | `136` 表 |
|---|---|---|---|---|
| 丛雨 | `567508f2728d` | ✅ | `6c464844a49b` | ✅ |
| 芳乃 | `78660348f5ca` | ✅ | `2047a6b5fc50` | ✅ |
| 小春 | `132d28062079` | ✅ | `1db025c3640d` | ✅ |
| 芦花 | `c4ef0ca722ee` | ✅ | `65c9a7093925` | ✅ |
| 茉子 | —（不在该脚本配置表） | — | `c2b50cd4fe49` | ✅ |

**9/9 命中 `136` 登记的指纹**，且逐件等于各 `.work/tripo_redo/` 的旧产物 → 补回 `fr` 这行**没有改变任何输出**，
只是让脚本重新能跑完。机读件：`_rigcheck/reports/tripo_public_scripts_recheck_2026-12-02.json`（该机读读数已按 docs/219 出库、文件已删；上述 9/9 指纹即已转述快照，复核见 `136` §补记）。

### 4.4 顺带查出的口径分叉：脚本产物 ≠ 现交付件（属预期，但 `136` 的措辞会骗人）

同一轮把交付指针也一起比了，**4 件全部不相等**：

| 件 | 脚本产物 | 现交付指针 | 交付件动画数 | 脚本配置动作数 |
|---|---|---|---|---|
| 丛雨 | `567508f2728d` | `ed005377a8b0` | 5 | 3 |
| 芳乃 | `78660348f5ca` | `b9d896a9a681` | 5 | 3 |
| 小春 | `132d28062079` | `0e2720c27012` | 5 | 3 |
| 芦花 | `c4ef0ca722ee` | `af87868acf73` | 5 | 3 |

原因不是脚本坏了，是**交付件后来被追加过动画**：解 GLB 的 `animations[]` 名单，
四件都是 `afraid_retarget / agree_retarget / angry_01_retarget / idle / walk_cycle`，
而旧 blend 里只有 3 个 action（`bpy.data.actions` 实测：丛雨 `angry_01+idle+walk_cycle`，余三件 `afraid+idle+walk_cycle`）。
多出的两段来自 `134`/`135` 那两轮补齐（各资产 `.work/animfill_20261129/`、`fixdead_20261129/` 的一次性脚本），
**没回头更新 `tripo/tripo_move_to_sym.py` 的配置表**——所以「逐字节一致」只对 11-29 的 3 段版成立。

**改后的读法**：`136` §三 那张表是**公共脚本等价性**证据（认 `.work/tripo_redo/` 产物），
**不是**「重跑就能复现交付件」的尺子；要复现现交付件得再走 `134`/`135` 的追加动画步。已在 `136` 补记。

## 五、新闸：toollint 规则 12（`diagnostics/probes/unbound_scan.py`）

**判据**：AST 收集全文件所有绑定名（模块级 + 任意函数体 Store/参数/`def`/`import`/`except as`/`global`/推导目标/`with as`/match 绑定 + **lambda 形参**），
再扫 `Load` 用法；命中即硬失败。

- **首跑 57 处全是 lambda 形参假阳性**（`key=lambda kv: -kv[1]` 这种）——把 lambda 参数计入绑定后 **57 → 1**。
- 剩下 1 处是真死码：`smart_fingers.py:167` 的
  `_cnt[...] = sum(1 for _d in kp_files_placeholder if ...) if False else 0`——
  占位名从未定义，靠 `if False` 短路没崩，`_cnt` 也从头到尾无人读；整块删掉（死码，不是待实现）。
- **含 star import 的文件整份跳过**（名字空间静态不可判）。
- 现网 `_rigcheck/*.py` 139 个文件 **0 命中**；`toollint/unbound-name：未绑定 0` 已进退出码。
- **反证必红**：把 `fr = act.frame_range` 那行从 `tripo/tripo_move_to_sym.py` 删回去再跑扫描器 → 命中 `113: fr`（已加同行同名去重）。

工具计数 138 → 139（新增 `diagnostics/probes/unbound_scan.py`），`docs/016` 头部生成块由 `run.py table --write` 回填。

## 六、P5 `$dst`：46 MB 第三方安装包移出仓库

仓库根 `./$dst` 是一次下载脚本没展开变量留下的 **MikuMikuDance 安装包**（`MikuMikuDance.exe` + `d3d9.dll` +
`Lib/` 内嵌 CPython 标准库树 + `mmdbridge_alembic_for_*.py`，2,017 文件 / 46 MB，mtime 全是 2020–2022）。

- **git 侧无损失**：`git ls-files '$dst'` 空——根 `.gitignore` 白名单（只收 `*.md`/`asset.json`）本来就没收它；占的是盘不是库。
- **为什么现在动它**：`file_dedup` 早把它列进 `SKIP_DIRS`，注释却写成「Blender 便携版 python 树」——**归属判错过**
  （实际是 MMD 自带 Python），全树扫描/查重/备份清单都要为它让路。移出后这类绕行不再需要。
- **处置**：`mv` 到 `D:/GameDev/sandbox/MikuMikuDance`（同盘 rename，可逆；`SKIP_DIRS` 里的 `$dst` 保留作防回归）。
  来由是 `005` §第 10 集「改骨骼名套 MMD 动作」那条教程线，而 `101` 已把 VRMify 转存量判为死路——**没删，是因为它可能是人还要用的软件**。
- `infrastructure/inventory/file_dedup.py` 两处注释已按实测更正。

## 七、本轮没做与边界

- **`$dst` 之外没删任何件**：四个缺 `asset.json` 的目录（`千恋万花-蕾娜` / `樱花云-所长` /
  `闪耀星骑士-百可花` / `闪耀星骑士-静羽-心愿`）**维持原状**，判词与实测如下——
  它们在 `status.json` 里是 `status=None` + 黄条 `NOT_DELIVERED`，而 `asset.json` 的唯一合法生成者是
  `run.py deliver`（AGENTS「`status` 由事实推导，不手填」）；试 `run.py new-asset 千恋万花-蕾娜 --dry`
  直接拒绝（「已存在，脚本不覆盖、不合并」）。所以这不是「过时数据」，是**尚未出库的真实状态**——
  手搓一份骨架反而会把黄条伪装成绿。要消掉它只能走完 S2–S4 再 `deliver`。
- **P3 只切了 writer，没回写存量读数**：`reports/` 里历史绝对路径按「消费侧兼容」处理
  （`status_scan` 的 seam 归属加了「首段是资产目录名就用它」的回退），重刷要全树重跑探针，属另一轮。
- **`docs/136` §三 的表没重排**，只加读法补记；`tools/viewer/smart_render.py` 仍直写绝对路径（它不 import `rigcheck_util`，硬加依赖不值）。
- **没删 `tripo/tripo_move_to_sym.py`**（见 §四）；它的配置表停在 3 段动作，**要不要补 `afraid/agree` 是产品决定**，
  补了才能一键复现现交付件，但会让「与 11-29 手抄脚本逐字节相同」这条等价性证据失效——所以只记不改。
- 本轮所有 Blender 试验输出都在 `legacy/tmp/`（gitignore），验完删除。

## 相关

`213-contract_export_blindspot_2026-12-01.md`（镜像闸盲区，同一轮的判据单源）、
`214-reports_disk_cleanup_2026-12-02.md`（盘上清理账）、`136-tripo_anim_public_scripts_2026-11-29.md`（被本轮复验的表）、
`134`/`135`（交付件 5 段动画的来由）、`148`（存储 v3 命名）、`151`（死哈希处置先例）。
