# 217 · 读数路径口径切换：writer 全量相对化 + 存量迁移 + 回归闸（2026-12-02）

> 一句话：读数路径口径切到 repo_rel：writer 全量改、读侧对偶 resolve() 接 manifest/variant_scan/两个 API，迁存量 259 份/519 处（仓外按语义保留绝对）；toollint 规则 13 硬拦读数含仓内绝对路径
> 服役：证据
> 来源：干跑数=独立量数 519、复扫 0；接缝归属 7→7、`assets[].status` 差异 {}、red 0/yellow 16；闸扫描 1.69s
> 状态：12-02 建

**触发**：`215` §落地把 P3 收在「writer 切了、存量没动」。本轮补完剩下的两步——
**存量读数迁移**（519 处）和**回归闸**（否则下次谁写一句 `os.path.abspath` 就回到原样）。
口径规矩本体是 AGENTS「路径只写仓库相对路径」；`docs/183` 的遗留项（51% 读数含绝对路径）到本篇清账。

## 一、改前的账（实测，不是估计）

`_rigcheck/reports/**/*.json` 共 495 份，其中 **266 份（53%）含绝对路径**，按「整串以本仓库根开头」细分：

| 类别 | 处数 | 处置 |
|---|---|---|
| **仓内**（`D:/GameDev/assets-3d-model/…`） | **519** | 迁成仓库相对（本篇主活） |
| **仓外**（`D:/GameDev/【模之屋】泳装-夏装pxm模型合集/…` 202 处、`C:/Users/…` 3 处、`D:/3d建模/` 1 处） | 206 | **保留绝对**——`repo_rel` 的语义就是「仓库外才留绝对」，相对化等于造悬空串 |

字段分布（仓内 519 处）：`file` 260 / `source` 84 / `blend` 64 / `root` 49 / `path` 26 / `glb` 23 / `probe_ref` 11 / `png` 2。

## 二、写侧：把还在漏的 writer 一次堵完

`215` 只切了 4 个 `source`。本轮把 `_rigcheck/*.py` 里所有「把件路径写进读数」的点过了一遍，改走 `repo_rel`：

| 文件 | 字段 | 改前 |
|---|---|---|
| `glb/glb_gate.py:87/425` | `records[].file`、`root` | `os.path.abspath(path)` |
| `diagnostics/probes/obj_peek.py:130`、`part/part_peek.py:182/415`、`tools/part/obj_three.py:146` | `file` | `os.path.abspath(path)` |
| `defect/defect_export.py:311/312`、`anim/anim_defect_export.py:248` | `glb`、`probe_ref` | `os.path.abspath(...)`（`source` 在 `215` 已切） |
| `probe_deform.py:361`、`nla_diag.py:23` | `blend` | `bpy.data.filepath`（Blender 侧给的就是绝对） |
| `seam/seam_slip.py:259` | `source` 的 **else 分支** | `bpy.data.filepath`（`if` 分支早已 `repo_rel`，只漏了走 blend 的那条） |
| `infrastructure/registry/status_scan.py:_resolve_ptr` | `files.blend.path`、`files.glb.path` | `str(hit)`（解析后的绝对 Path） |
| `infrastructure/registry/status_scan.py:1193` | 顶层 `root` | `str(root)` → 现在是 `.` |

**一处不能盲切**：`_resolve_ptr` 的返回串同时是 `_prehash_pointers` 的**查表键**
（该函数注释自己写着「scan_asset 与 `_prehash_pointers` 共用，避免两种字符串」）。
所以键与哈希入参一起改：`paths.add(ptr)`（不再是 `str(hit)`），新鲜度复算走 `resolve(p)`。
漏一半的后果是预哈希表永远查不中 → 回退 `_sha256(Path(相对串))` 按 CWD 解析 → 报 `stale="unreadable"` 假故障。

## 三、读侧：`resolve()` 是 `repo_rel()` 的对偶

`repo_rel` 只保证写出去是相对的；**读回来必须有个地方把相对拼回绝对**。新增 `rigcheck_util.resolve(p)`：
绝对原样、相对先按 CWD 找、再按仓库根找，都不存在返回仓库根拼的那条（让调用方判 `exists()` 报「件丢失」，
而不是静默返回指向 CWD 的假路径）。三个真消费点接上它：

| 消费点 | 为什么必须改 |
|---|---|
| `tools/asset/manifest.py:517`（`--gate` 记录按路径匹配当前 `--glb`） | 旧写法 `os.path.abspath(r["file"])` 用 CWD 解析：在 `_rigcheck/` 下跑 deliver 就匹配不上 → 触发「gate 里没有该记录」硬拒，geometry/rig 整段进不了 asset.json |
| `variant/variant_scan.py:101`（指针 GLB 的 UV 读数重跑） | `Path(glb["path"])` 直接喂 `glb_uv_peek`，相对写法在子目录 CWD 下会说不存在 |
| `viewer/viewer_serve.py` `/api/analyze`、`/api/defect` | 前端回传的正是 status 里的 `files.glb.path`（`data-p` → `#anapath` → POST），不改则 `isfile` 直接 400 |

只取 basename / 只按路径**段**归属的地方不用动，已逐个确认：`viewer_serve._asset_of()`（按段匹配资产目录名）、
`os.path.basename(meta["probe_ref"])`、`run.py summarise_gate` 的 `Path(r['file']).name`、
`status_scan` 的接缝归属（另有 `215` 加的首段回退）、前端 `srcStem/mstem` 的 `split(/[\\/]/).pop()`。
`/api/datasources` 的 `file` 是 `/_rigcheck/reports/...` **URL**，不是件路径，不在迁移范围。

## 四、存量迁移：`tools/rig/relocate_paths.py`

`python _rigcheck\tools/rig/relocate_paths.py` 干跑、`--write` 落盘。三条纪律：

1. **只动整串以仓根开头的值**（见 §一 的 206 处仓外例外）。
2. **格式守恒先做往返测试**：逐文件比 `json.dumps(loaded, **form) == 原文`，四种形态
   （`write_json` 的紧凑式 + indent 1/2/4）都对不上的进 SKIP，**不做近似重写**——实测 503 份里 0 份需要跳。
3. **改写时保留 mtime 与行尾**——两条都是首版踩出来的：
   - mtime：首版没留，parts.json 被顶新 → `toollint/three-cache-fresh` 立刻报 **37 组**
     「白模缓存落后判据」。改路径写法 ≠ 重新生成读数；这 37 组后来是真重推（见 §五），不是碰 mtime。
   - 行尾：首版用 `open(..., "w", encoding="utf-8")` 文本模式写，Windows 把 `
` 翻成 `
`
     → **134 份缩进式读数的行尾被顺手改了**（紧凑式没有换行，逃过）。根因还叠加了读侧：
     `read_text()` 的 universal newlines 把 CRLF 读成 LF，于是「往返相等」的格式守恒检查照样通过，
     回写却换了行尾。现改成：读 `read_bytes()`、按原文判 `eol`、`json.dumps().replace("
", eol)`
     以二进制写回；干跑/落盘/复扫三段在 CRLF fixture 上过一遍（行尾保持 CRLF、mtime 保持、二次干跑 0 处）。
   工作区那 134 份已按字节还原成 LF（`git show HEAD:` 对比确认 HEAD 侧无 CRLF，改完 `仍含 CRLF: 0`）。

干跑报数 **259 份 / 519 处**，与 §一 独立量的 519 完全一致；落盘后复扫 **0 处**（幂等）。

## 五、迁移的连锁账：37 组派生缓存重推

迁移让 parts.json 看起来比 three.json 新（首版未保 mtime），按 R28-F9 的判据必须重推派生件。
重推走的是读数自己的 `source` 字段 → `resolve()` → `obj_three.build()`，**37/37 成功、0 跳过**，
复检 `toollint/three-cache-fresh：落后 0`。
这一跑顺带把 §三 的 `resolve()` 放到真实数据上过了一遍——37 份的 `source` 全是迁移后的相对串，
且是在 CWD = `_rigcheck/` 下解析成功的。

## 六、回归闸：toollint 规则 13

`check_readout_abs_paths(root)`：扫 `_rigcheck/reports/**/*.json` + `*/asset.json`，
文本层把 `\\` 归一为 `/` 再找仓根前缀（避免为判个路径把 495 份 JSON 全 parse 一遍）；
命中即**硬失败**并打印文件 + 行号 + 路径尾巴。实测全扫 **1.69 s**，现网 **0 份**。
仓外绝对路径不报——判据是「整串以本仓库根开头」，不是「含盘符」。

**反证（规则 12 抓 NameError，规则 13 抓这条）**：往 `reports/part/千恋万花-丛雨/_diff_丛雨-和服1__丛雨-和服2.json`
塞一个 `"__abs_probe__":"D:\\GameDev\\assets-3d-model\\…\\x.glb"` 再跑 `toollint.py` →
`× 读数里含「仓内绝对路径」1 份`、退出码 1；删掉注入串逐字节还原后回到 `0 份 / rc 0`。

## 七、验证清单（本轮跑过的）

| 检查 | 结果 |
|---|---|
| `python _rigcheck\glb/glb_gate.py <指针 glb> --out …`（单件模式） | `file`/`root` 相对；`resolve()` 在 CWD=`_rigcheck/` 下解析成功 |
| `glb/glb_gate.py <资产目录>`（目录模式，走 zone 分区） | `zone=source 1 / delivery 6`，与改前同口径 |
| `run.py status .` | `red 0`、`yellow 16`、`md_dangling 0`；接缝归属 **7 条 = 迁移前 7 条**（逐资产映射不变，只有串形变了） |
| 迁移前后 `assets[].status` | 完全一致（`{}` 差异） |
| `tools/rig/relocate_paths.py` 复扫 | 0 处（幂等） |
| `toollint` | index 140 / 未挂 0、readout-abs-path 0、unbound-name 0、three-cache-fresh 0 |
| `run.py docslint` / `doctor` | 0 问题 / ✅ 全部通过 |
| 规则 13 反证（注入仓内绝对路径） | `× 读数里含「仓内绝对路径」1 份` + rc 1；还原后 `0 份` + rc 0 |
| `tools/rig/relocate_paths.py` CRLF fixture | 行尾保持 CRLF、mtime 保持、二次干跑 0 处（幂等） |

## 八、没做与边界

- **Blender 侧探针的历史读数没重跑**（`probe_deform`/`defect_export` 那批 `blend`/`glb`/`probe_ref` 已随迁移变相对，
  但要刷成「新 writer 产出」得重开 Blender 跑深检）——按 `AGENTS`，交付判词认 `asset.json` 的冻结读数，
  这批留档件的路径写法已可用，不重跑不影响判定。
- **`tools/viewer/smart_render.py` 仍直写绝对**（不 import `rigcheck_util`，为一条路径加依赖不值，同 `215` §七）。
- **仓外的 206 处永久保留绝对**，规则 13 也故意不拦——这是设计，不是漏网。
- 本篇只动路径口径，**没动任何数值**：所有 mm/面数/岛数读数逐字段未变（迁移只重写以仓根开头的字符串）。

## 相关

`215-stale_pointer_switch_2026-12-02.md`（上一轮：writer 起手 + 消费侧兼容 + 悬空引用/死哈希）、
`183`（绝对路径遗留项的原始账）、`docs/002` §11.1.1（存储 v3 路径规范）、
`AGENTS`「路径只写仓库相对路径」。
