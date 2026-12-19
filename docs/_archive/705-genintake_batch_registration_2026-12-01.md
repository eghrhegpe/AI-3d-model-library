# 705 · 生成批登记一条命令：`run.py genintake`（2026-12-01）

> 一句话：**生成批登记一条命令 `run.py genintake`**：14 分入库轮的耗时拆解（~15 条散命令 / 同批文件解析 4~5 遍 / 119 §五 有规范无入口）→ 解包改名（121 防骗名）+ 逐件体检 + 两两 Δ + 刷 status/变体页 + 可贴表收进单进程，零新判据；静羽 p2.0 实测 39.5s、与手敲读数逐项吻合
> 服役：证据
> 来源：本机实测（同批 zip 端到端 + 上轮值对照）
> 状态：12-01 建

> 缘起：静羽-心愿 p2.0 四变体入库轮，用户实测**放个文件跑了 14 分 20 秒**，点名优化流程。
> 本文记录时间去向的诚实拆解、浪费点的结构性原因、以及 `tools/asset/genintake.py` 的设计与实测。
> 新入口在工具仓（`_rigcheck/tools/asset/genintake.py`，commit 见尾部）。

## 一、14 分 20 秒去哪了（时间线拆解）

| 段 | 耗时 | 性质 |
|---|---|---|
| 侦察（目录惯例 / `119` §五 / GUI 登记链路 / `说明.md` 现状） | ~3 min | **该花**——AGENTS「先读死路表」的要求 |
| 执行链：`obj_peek`×4 → `part_peek`×4 → `--compare`×6 → `rigfit`×4 → `status` → `table` → `doctor` → `critique` → `toollint`，**~15 条命令** | ~7 min | **浪费** |
| 两次工具调用之间的「想下一条敲什么」+ 参数试错（`--help` 打崩 `part_peek`、compare 参数序、反斜杠被 Git Bash 吞） | ~3 min | **浪费** |
| 写 `说明.md` + 提交推送 | ~1.5 min | 该花 |

结构性原因两条：
1. **同一批 4MB 文件被解析 4~5 遍**——`obj_peek` 解一遍、`part_peek` 再解、`rigfit` 又解（内部还叠一次 `obj_peek.peek`）、`obj_facing` 再解，且**每步重启解释器**（import + ensure_utf8 + glob 中文路径，每次冷启动 0.2–0.5s ×15）。
2. **`119` §五 的规范只有「要求」没有「入口」**——`variant/variant_scan.py`（142 E2）能批量落 `reports/part/` 契约，但它服务 viewer：不落 `.work/variants/`、不 zip 解包、不 obj_peek/rigfit 聚合、不出人读表；`tools/asset/intake_watch.py` 管散件进门、不管多变体登记与 diff。当轮 AI 只能现推流程，每步都从零想。
   旁证：资产脚手架其实早有 `tools/asset/new_asset.py`（142 E6），当轮也不知道、手搓了 `mkdir -p`——
   **工具在库里躺着 ≠ 流程可发现**，所以本轮除了写入口，还把触发器写进 AGENTS（见 §五）。

## 二、新入口：`run.py genintake <资产目录> --zip <包/文件/通配> [...]`

一条链：**解包/重命名 → 逐件现势体检 → 两两 Δ → 刷 status.json + 变体页契约 → 打可贴 `说明.md` 的 markdown 表**。

设计边界（与红线对齐）：
- **零新判据**：读数全调既有函数（`obj_peek.peek` / `part_peek.analyze` / `obj_facing.analyze` / `uv_peek` / `rigfit.fit` / `obj_diff.diff_json`），表里的数与散命令逐位一致（见 §三对照）。
- **写侧只有两笔**：网格/附属文件规范名入库 + `.work/variants/` 读数落盘。**不写 `说明.md`**（叙述归代理/人，避免与手写体打架）、**不挑版**（119 §五「全部保留」）。
- **解包纪律**（`121` 教训：包名会骗人）：zip 成员一律按扩展名重命名为 `<stem>-vN.obj/.mtl`，GBK 成员名先 cp437→gbk 复原；`mtllib`/`map_*` 行同步重写防断引用；同名异内容默认拒绝、`--force` 才覆盖。
- 机读落点：`.work/variants/intake.json`（汇总表同源）+ `vN_part.json` + `diff__A__B.json`（>6 版只比相邻对，同 `variant_scan` 防爆）。
- `--zip` 吃 zip、裸 `.obj/.glb`、目录或通配（可混），tag 认 `-vN` 尾缀，认不出按自然序补号。
- 顺带刷新 GUI：进程内 `status_scan.scan_tree` 原子替换 `status.json` + `variant_scan.scan_asset(force)` 落变体页 `reports/part/` 契约——网页变体页即时可见。

## 三、实测（静羽-心愿，本机）

| 口径 | 手敲散命令 | `genintake` |
|---|---|---|
| 墙钟 | ~14 min 20 s（含现推与试错） | **39.5 s**（zip 端到端）/ 37.1 s（在库件重查） |
| 读数一致性 | — | 4 版三角面/件数/最大块/边界/非流形/绕向/面朝/rigfit **逐项吻合**上轮手敲值 |

表样（尾部自动打印，此处即上轮四变体的对照行）：面朝列带候选与置信（v3 `-X→-X/+X(LOW)` 与另三版反号这条，表里直接可见），
零 UV 时尾注带「贴图走 S4a/S5a + 绑骨前 objface --render 复核」两条触发器，不需要当轮再想。

**测试插曲（也值得记）**：首跑 `--zip` 空匹配——用户 Downloads 被 Windows 按类型归档进 `Compressed\`，
四包随后被清理进回收站；用户捞回后复跑通过。**教训**：报「文件不存在」前先 `os.walk` 整棵 Downloads 再下结论；
`genintake` 的空匹配报错文案应引导这一步（已写成「--zip 没匹配到任何 zip/模型文件」+ 本文备忘）。

## 四、剩余可压项（本轮不做，留账）

- 解析合一：`obj_peek.peek` 与 `part_peek.analyze` 仍各读一遍文件（后者内部又叠 `load_obj`）。合并成单次 parse 可再省 ~10s/件；
  动的是两个探针的公共路径，按「性能改动先取基线」另开一轮。
- `doctor`/`table` 不在链内（提交前仍手动跑一次，秒级）；若要全自动，挂进 `genintake` 尾步前需先确认与并行会话的写侧冲突面。

## 五、落点

- 工具：`_rigcheck/tools/asset/genintake.py`（新）+ `run.py` 命令表加 `genintake` 子命令；索引 `docs/016`。
- 触发器：根 `AGENTS.md` 生成侧入口加一行。
- 资产侧：`闪耀星骑士-静羽-心愿/.work/variants/` 为本命令首个产物，旧手搓读数（`compare_vX_vY.txt`、`vN.json`）已删、以工具版为准；`说明.md` 文件表同步。

## 六、收编轮（同日，三子代理审计「为什么新 AI 还得折腾半天」）

用户点的问题不在 genintake 本身，而在**整个仓库按「有记忆的老手」写，缺冷启动导航层**。三代理只读分片（冷启动干跑 / 任务→入口寻路 / 工具面重叠），主代理按 file:line 复核决定性证据后落地：

| 实锤（复核属实） | 修法 |
|---|---|
| `tools/asset/new_asset.py` 脚手架模板 ③ 仍指旧散链 `rigfit + variant/variant_scan.py`（tools/asset/new_asset.py:50），绕过新入口 | 模板改口 `run.py genintake`（含 S0→S1 指针行） |
| `intake_watch`/`new_asset`/`variant_scan`/`obj_peek` 等**都不在 run.py 命令表**，违反 AGENTS「命令表=唯一入口清单」 | run.py 补 `intake`、`new-asset` 子命令（cmd_* 委派各模块 main(argv)，行为不变） |
| zip 解包双口径：`intake_watch.analyze_zip` 裸 `extractall` 不做 GBK 名复原，121 只在 genintake 落实 → 会漂移 | 两侧共用 `genintake.decode_name`；顺手补 zip-slip 防呆 |
| `intake_watch` 报告尾部给 `shots/rigfit {zip原路径}`——两者都不吃 zip，命令必错 | zip 分支改推 `genintake`（路径有效） |
| `run_probe` 用 `text=True` 不带 encoding，子进程 UTF-8 输出在 GBK locale 下读线程崩、stdout=None（直跑没暴露，run.py intake 串起来才踩中；viewer_serve:58 同款坑） | 显式 `encoding="utf-8", errors="replace"` |
| 冷启动最高危卡点：**任务可能已干过**（p2 四件/intake.json/说明.md 全在），但 `brief` 只列 .work 顶层 `.py/.md`，看不见 `.work/variants/intake.json` | brief 增「已登记」行（认 intake.json mtime + 重跑=no-op 提示）；AGENTS 表首行加「接手任何资产第一步先 brief 查这活干过没」 |
| 寻路断链：AGENTS 快速上手表（故事 1/2/3 通）**零「建新角色骨架」「贴图数岛」行**，new_asset 仅存 016/142（非入口文件） | 表补 4 行（查已登记/散件认领/建骨架/数岛），docs/README 的 S5 分支与进门分支同步补命令 |

**一句话根因**（采纳寻路代理②）：正向「做 X 用 Y 命令」的映射没铺满全流程、只给出库配了双保险——表外任务退回 grep，可发现性靠词面巧合。修法不是重构，是**把每个用户故事在入口表里补成一行 + 把散工具挂上 run.py 唯一清单**。

