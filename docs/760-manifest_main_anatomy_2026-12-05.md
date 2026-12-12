# manifest.main 767 行解剖 + 66 个存量脚本分层（2026-12-05，拆前分析）

> 一句话：`manifest.main` 是仓库最大单函数、也是交付账本的**唯一写入口**；它今天连一份真输入都重放不了（输入全已出库），所以正确的顺序是**先造网、再拆**——造网当天就抓到两个自己写进去的 bug（首写被自家契约锁死）。
> 服役：证据
> 来源：本机实测（AST 解剖 + 真 gate 读数 + 首写端到端）
> 状态：现役（拆函数本身尚未开工，本文件是施工图）

## 一、解剖：767 行里有什么

`ast` 顶层语句 **96 条**，其中 `add_argument` **24 条占 65 行**（490–554）——四分之一的函数体在声明 CLI。

| 段 | 行 | 长 | 干什么 | 读/写 |
|---|---|---|---|---|
| CLI 声明 + parse | 490–555 | 66 | 24 个参数 | 无状态 |
| 早退：`--check` / 缺参 / outfit 互斥 | 556–586 | 31 | 三条退出 | 只读 args |
| 读 4 个输入 JSON | 588–591 | 4 | gate/probe/anim/s3gate | 只读 |
| 必填输入审计 | 596–644 | 49 | `_REQUIRED` 表 + 路径存在性 | 只读 |
| 独立模式：`--backfill-over` | 646–692 | 47 | 整份重算 over_total | 改写 doc |
| 独立模式：`--stamp-sha` | 697–739 | 43 | 冻结指纹 | 改写 doc |
| `--primary-outfit` 守卫 | 744–762 | 19 | 互斥检查 | 只读 |
| 独立模式：`--stage` | 770–802 | 33 | 阶段回填 | 改写 doc |
| 独立模式：`--stage-gen` | 805–828 | 24 | 生成源阶段 | 改写 doc |
| 空输入早退 | 833–844 | 12 | 「什么也没给」 | — |
| gate 记录匹配 | 846–857 | 12 | 按路径找 rec | 只读 |
| 读旧账 old_doc | 861–882 | 22 | 合并基线 | 只读 |
| `--bind` / `--ref-*` 编辑 | 883–907 | 25 | 外科式改 | 改写 |
| 旧账各段取回 | 909–934 | 26 | `_kept_checks` 等 | 只读 |
| **doc 骨架组装** | 935–971 | 37 | 整份账的形 | 写 doc |
| checks：gate | 975–1009 | 35 | geometry/rig/glb_gate | 写 checks |
| checks：s3gate | 1014–1015 | 2 | 白模总判定 | 写 checks |
| **checks：probe** | 1017–1089 | 73 | 形变读数（+8 个「别低报」注释） | 写 checks |
| checks：anim | 1091–1117 | 27 | 逐帧动作 | 写 checks |
| **判定四连** | 1140–1150 | 11 | gate/bind/probe/anim 各自 bad? | 纯逻辑 |
| **reasons 生成** | 1152–1178 | 27 | bad → 人话 | 纯逻辑 |
| outfit 段重写 | 1181–1235 | 55 | 多服装子块 | 改写 |
| status 合成 | 1237–1249 | 8 | 取最坏 | 纯逻辑 |
| 落盘 | 1251–1255 | 5 | 契约关 + 原子写 | 写盘 |

**耦合的真相**：`doc` 从 935 行起被下游十几段连续改写，`old_doc` / `_kept_checks` / `_old_files` 是横切状态。所以不能按「行号切片」，只能按**数据流**切：能切成纯函数的是「从输入算出 `checks_new` 某一段」，不能切的是「往 doc 里合并」的那部分。

## 二、可切缝（按风险从低到高）

| # | 目标 | 行 | 风险 | 理由 |
|---|---|---|---|---|
| S1 | `_arg_parser()` | 490–555 | 极低 | 无状态，纯声明；65 行直接搬 |
| S2 | `_checks_from_probe(probe, path)` | 1017–1089 | 低 | 只读 probe、只写局部 `checks_new`；返回 dict 即可 |
| S3 | `_checks_from_anim(anim)` | 1091–1117 | 低 | 同上，27 行 |
| S4 | `_verdict(args, rec, probe, anim, bind)` → `(status, reasons)` | 1140–1178 | 中 | 纯逻辑，但**规则密集**（R38/R39 的判据都在这里），必须逐条注释带走 |
| S5 | `_merge_outfit(doc, old_doc, target, ...)` | 1181–1235 | 中高 | 改账语义，多服装子块与 primary 互相牵 |
| S6 | `_mode_backfill_over(...)` / `_mode_stamp_sha(...)` | 646–739 | 中高 | 两个「整份重写」模式，各自有自己的早退 |

切完预期 **767 → 约 320**（S1 66 + S2 73 + S3 27 + S4 39 + S5 55 + S6 90 全搬走）。

**明确不建议**：把 `doc` 骨架组装（935–971）也抽成函数。它是 37 行**字面量**，抽出去只会让「账长什么样」分散到两个文件；这一段的可读性问题不是长度，是注释密度——已经够了。

## 三、拆之前必须先造的网（以及造网当天抓到的两个 bug）

`manifest.main` 的写路径今天**没有任何测试**：`TestLedgerContract` 9 条全是 `--check`（读侧）。想造 golden 快照，先得有一份能重放的真输入——实测三条路：

| 输入 | 能不能重放 | 证据 |
|---|---|---|
| `--gate` | **能** | `glb/glb_gate.py` 纯 Python（无 bpy），对 `rigcheck-dist/…/bind_koharu_obj8k.glb` 真跑得 PASS 1/0/0 |
| `--probe` | 不能 | 需 Blender（`bpy`） |
| `--anim` | 不能 | 需 Blender |
| 历史真输入 | 不能 | `reports/legacy/*_gate.json` 记录的是**旧布局** `千恋万花-常陆茉子/忍者服/绑定工作区（tripo-p2.0）/matsuri_ninja_v4_rigged.glb`，现盘已搬到 `忍者服/绑定工作区（tripo-p2.0）/`，且只有 `.blend`、glb 不在 |

所以网的形状和查看器契约夹具一样：**gate 用真读数，probe/anim 用合成件（键位照现码抄）**。

**造网当天就抓到我自己写进去的两个 bug**（都在 `91fa508` 那份契约里）：

1. **首写被自家契约锁死。** `doc` 组装写的是 `**({"refs": refs} if refs else {})`——空 refs 省键；而 `refs` 在 `_REQUIRED_TOP` 里。于是**任何没有旧账可继承的首写**都判「缺必需键 refs」，永远落不了盘。8 本真账 0 错是因为它们早就有 refs。修：无条件写 `"refs": {}`——空对象是「还没有参考图」这个事实，缺键是「半份账」。
2. **只交付 GLB 的件被逼编假指针。** `files.blend` 为 `null`（真的没有 blend）时契约要求 `str`。修：files 段的**指针与体积**（blend/glb/vrm/gen_*/`*_mb`）加 nullable——`null` = 该形态不存在；字符串元数据（stage/primary_outfit/sha_src…）仍不许 null，那些缺了是「还没登记」。

两条各配一条测试（`test_fresh_build_without_old_ledger_can_write`、`test_nullable_file_key_still_checks_non_null_type`），并复验 8 本真账仍 **0 错 / 0 提醒**。

这件事的意义不在两个 bug，在顺序：**如果不先造网，767 行搬完再验，这两个 bug 会被当成「重构引入的回归」**，而它们其实一直躺在契约里。

## 四、④ 66 个存量未收编脚本：按形态分层

`toollint` 的口径是「有入口」：台账 / 被别的脚本引用 / `test_*.py` / `viewer_*_check.py`。66 个存量**按定义**都是「无台账、无引用」——所以「被谁引用」这个轴对它们没有信息量。有用的轴是**形态**和**文档**：

| 桶 | 个数 | 判据 | 建议 |
|---|---|---|---|
| Blender 直跑 | 42 | `import bpy` | 收编为 `blender_script`（需 Blender 才能验，收编时只登记 entry=None，不许假装有 CLI） |
| 独立 CLI | 16 | 无 bpy + 有 `def main` | 收编为真 tool 条目（`--json` 契约要补，否则仍是「能跑但不可机读」） |
| 纯库 | 8 | 无 bpy + 无 main | 登记为 `lib`，或并入调用方的模块；**不删** |

文档维度：**57 个在 docs 里有专文**（除索引 016 外至少 1 篇提到），**9 个只有索引那一行**（`binding_sanity`、`bone_extent`、`expr_render`、`hilite_render`、`paint_by_bone`、`redraw_candidates`、`split_head_body`、`uv_iris_px`、`uv_layout_png`）。

结论：④ 不是「66 个都要补测试」（那是把 66 个一次性无主脚本变成 66 个维护负担），而是**按桶定规则、一次性归口**——42+16+8 = 66 个各归其桶，`toollint` 的「存量」基线就可以从「66 个数字」变成「3 条桶规则」，此后新增脚本按桶判，不再靠数字冻结。9 个只有索引行的，额外在 docs/016 里标「无专文 · 未验证」，别让索引看起来像背书。

## 五、下一步（施工顺序）

1. 造 `testdata/manifest_build/`：真 gate（`glb_gate` 现跑）+ 合成 probe/anim，跑出一条 golden `asset.json`，去掉 `generated` 后逐字节比。
2. 按 S1 → S2 → S3 → S4 → S5 → S6 逐个搬，每搬一个跑一次 8 本真账 `--check` + golden。
3. ④ 单独一轮：给 66 个各定桶，改 `toollint` 判据从「数字冻结」到「桶规则」。

## 六、落地结果（同日，已在 `main` 里做完五刀）

| 缝 | 结果 | 行数 |
|---|---|---|
| S1 `_arg_parser()` | 已搬 | main −72 |
| S2 `_checks_from_probe(probe, src_path)` | 已搬（+ 空入参早退 `return {}`，原 `if probe:` 守卫的等价物） | main −83 |
| S3 `_checks_from_anim(anim)` | 已搬 | main −37 |
| S4 `_verdict(...)` → `(status, reasons_new)` | 已搬，四条 bad 的来历写进 docstring | main −50 |
| S6 四个模式 `_mode_backfill_over / _mode_stamp_sha / _mode_stage / _mode_stage_gen` | 已搬（各自 `raise SystemExit(0)`，主流程只留守卫 + 一行调用） | main −142 |

**`main` 767 → 377 行**。S5（`--outfit` 服装子块）随后也搬了：`_mode_outfit(...)`。

搬它的时候 outfit 路径当场红了——露出**两处「只修了顶层」的对称性缺口**，此前没人走到过：

1. 子块 `blend: null`（只交付 GLB 的服装）被判类型错：nullable 只加在了顶层，`_file_block_shape` 给子块的那次 `_shape` 没传。顶层放行子块不放行，等于「只交付 GLB 的服装永远落不了盘」。
2. 子块 `reasons` 被当成契约外键刷提醒：`_BLOCK_EXTRA` 里没登记，而子块确实会写它。

doc 骨架组装（37 行字面量）按上面说的**不抽**。

验收三件套，每一刀都跑：

1. **两本 golden**（`testdata/manifest_build/golden_a|b.json`）：clean → PASS；probe 4 姿态超线 + anim 帧超 gate → `PASS_WITH_LIMITS` + 2 条 reasons + `deform_pose` 段。整份 doc 去 `generated` 逐键比。
2. **8 本真账 `--check`**：每刀之后 8/8 全 `0 错 / 0 提醒`。
3. **回归**：162 → **168**（+3 golden〔clean/flagged/outfit〕、+1 四模式冒烟、+2 首写/类型）。

过程中还发现一件此前不知道的事：**四个模式一直是零测试**。它们各自 `raise SystemExit(0)`、从不回主流程，golden 覆盖不到——而它们是「只改一格」的唯一入口，坏了没人会发现。补了一条 `TestManifestModes`：建账 → backfill-over（断言 `over_total` 6+3=9）→ stamp-sha → stage → stage-gen → `--check` 仍 0/0。

另外，搬的过程中连踩两次「缩进算错」导致 `_arg_parser` 的函数体被删掉、`_verdict` 的函数体落到 0 缩进——两次都是 golden 测试立刻报警（`NameError` / `SyntaxError`），没有一次落进「跑得通但算错」的深坑。这就是先造网的价值：**重构期的错误在秒级暴露，而不是在下次交付时**。


## 四、存量 66 个脚本：按形态分桶，再按桶收编

`toollint` 的「有入口」口径（在台账 / 被引用 / `test_*` / `viewer_*_check`）意味着那 66 个**按定义**都无引用。它们不是「忘了登记」，而是三种完全不同东西堆在一个数字里：

- **Blender 直跑 43**：`import bpy`，靠 `blender -b -P` 起，没有 CLI 语义，收编成本最高（要先定 bpy 外的最小入口）。
- **独立 CLI 0**：有 `def main`，人点得开、机器读不了。
- **纯库 8**：没有 `main`，是别人 import 的零件，本来就**不该**进台账。

先只做一件事：把「66」变成「43 / 15 / 8」。判红口径不变，数字变结构（`0b948b7`）。

### 第二层：15 个 CLI 先「有主」

登记成 `py` / `entry=None`：进台账、有 purpose、但还没有能调的子命令。存量 **66 → 51**，独立 CLI 桶 **15 → 0**。目的不是让数字好看，是把「孤儿文件」变成「待接线的点」——第二步才是逐个补 `--json`（15 个里只有 3 个有：`e1_gate`、`head_split_scan`、`redraw_candidates`），第三步接 `run.py` 子命令。

登记这个动作本身**立刻炸出三处存量病**，都不是新代码引入的，是「一进台账就被规则照到」：

1. **`sys.exit(字符串)` 8 处**（`gen3d_drive` 3、`smart_joints` 5）。退出码是 **1**，而 `run.py` 只拦 rc≥2 → deliver 会**假绿**。全改成先 `print(..., file=sys.stderr)` 再 `sys.exit(2)`。这条规则此前一直是「存量 0 处已冻结」，因为没登记就没人扫。
2. **`gen3d_drive` 归错桶**：它有 `def main`，但 `import bpy` 是**条件 import、不在行首**，`script_kind()` 的行首正则漏了它 → 归成 CLI。而 toollint 自己的 `blender-dep` 规则按词判，判它是 blender——两条规则对同一文件给了相反答案。修：`script_kind` 改词级匹配，`gen3d_drive` 登记成 `blender_script`。
3. 我改 8 处退出码时用正则批量替换，固定了 8 格缩进，**两处嵌套在 `if` 里的直接被推到同级**，`unbound-name` 规则报 `SyntaxError line 74`。这条规则（"读到从未绑定的名字"，`215` §五）就是为这种「语法检查看不见、跑到才炸」的情况建的——它抓到的其实是缩进错位。

三处修完：`台账 37 / 缺文件 0 / 坏entry 0 / 存量未收编 51（43 / 0 / 8）/ 新增未收编 0 / exit-code 新增 0 / blender-dep 分叉 0 / unbound 0`，回归 170 通过。

### 教训：同一文件两个会话在写

第一次登记（16 条，含 `gen3d_drive`）写进 `rigcheck_tools.py` 后**整段消失**——`git diff` 显示文件当前内容是另一会话的改动（新增 `deform_controls_sweep`）。两边都是「整文件读-改-写」，后写的赢。所以这类**共享数据文件**的写入要短窗口：读 → 追加 → 立刻 import 验 → 立刻 commit，别让中间态暴露在别人的编辑器里。

### 第三步（第一批）：`--json` 落盘，先接 5 个

登记只是「有主」，真正的收编是**机器能拿到读数**。这批脚本此前只往 stdout 打 JSON——人点得开、机器读不了，想拿它当证据就得 parse 终端输出。

口径定成一句话：**`--json <path>` 是同一份读数落一份盘，不是换格式**。所以 stdout 必须照旧、落盘内容必须能解析回同一个 dict。实现收在 `rigcheck_util.emit_json(obj, path=None, echo=True)`（`echo=False` 给 `tab_insights_check` 那种 stdout 是人读清单的脚本用，不把两套格式混在一路）。

这一批接 5 个：`parts_tab_check`、`dimension_check`、`vtabs_config_check`、`render_registry_check`（都是「已经打 JSON」的，改动只有两行：加参数 + 换出口），`tab_insights_check`（stdout 是人读行，落盘时 `echo=False`）。

覆盖率 **3 → 8 / 15**。剩下的 7 个里，`variant_*_check`、`arp_headless_patch`、`hy31_bind_lab`、`e1_synthetic_test`、`normalize_asset_paths`、`smart_joints` 还在队列上——它们不是「打不打 JSON」的问题，是**结果还没有稳定的机器形状**（有的只 print 人读行，有的要外部 exe）。

`TestCliJsonContract`（+3 用例，170 → 173）钉住两件事：白名单里的脚本必须还带 `--json`（掉一个就红，不许悄悄回退成只能人读）；`emit_json` 落盘与 stdout 必须同值、父目录不存在也要能落。

顺带说明一个反复出现的坑：这批脚本的 `--json` 参数加在 `--cdp-port` 之后，是**同一种写法重复 5 次**，但没有抽公共 parser——它们的其余参数语义不同（资产、端口、外部 exe），抽出来的东西只会是一层薄壳。

### 第三步（第二批）：再接 3 个，11 / 15

`variant_selection_check`、`variant_redesign_check`（这两个本来就把 JSON 打 stdout，改的是「出口」）和 `normalize_asset_paths`（此前只有人读行，得先有结构）。

三处值得一提：

1. **落盘件必须有结论**。`variant_redesign_check` 的 PASS/FAIL 原本是另起一行 `print("VERDICT:", ...)`，JSON 里没有——`--json` 直接落盘的话，机器读到的是一堆读数但没有判定，读的人还得自己把判据重算一遍。现在先算 `good`、写进 `result["verdict"]`、再落盘，`VERDICT` 那行也改成读同一个字段（一份结论，两处输出）。
2. **`normalize_asset_paths` 的位置参数解析是坏的**，不是新引入的：它用「过滤掉 `--` 开头的词」来取 root，而 `--json /tmp/x.json` 的值不以 `--` 开头 → 被当成 root。实测 `--dry-run --json /tmp/x.json` 把 `ROOT` 设成 `/tmp/x.json`，然后安静地报「改了 0 个账」。**这比报错更坏**：报错会有人说，改 0 个没人看。改成先摘掉 `--json` 与其值，再取位置参数，并补了一条用临时资产树跑的测试（断言 `root` 正确、`changed=1`、`files.blend` 真被归一）。
3. **`hy31_bind_lab` 不加 `--json`**：它本来就写 `summary.json` + `summary.csv`，机器读得动。给它再套一层 `--json` 只是换个名字。测试里单列 `ALREADY_WRITES`，让「谁还没接」有个明确答案，而不是靠人记。

覆盖率 **8 → 11 / 15**，用例 173 → 174。剩 4 个：`arp_headless_patch`（返回的是「已打 2 处」这种人话串，得先把它拆成结构化事件）、`e1_synthetic_test`（多案例批跑，结论在 stdout 的行里）、`smart_joints`（依赖外部 exe 与 `bbox.json`）、`gen3d_drive`（Blender 桶，不属于这批）。

### 第三步（第三批）：13 / 15，只剩两个「跑不动」的

`arp_headless_patch`、`e1_synthetic_test` 接上 `--json`，覆盖率 **11 → 13 / 15**，用例 175 → 176。

**`arp_headless_patch`** 的问题不是「打不打 JSON」，是它返回的是**人话串**：`"auto_rig: 已打 2 处"`、`res et_all_controllers: 已打过"`。这种人话没法判。改成每步一个同形状的 `{target, status, detail}`，`status ∈ {applied, already, not_found}`，人读 `detail`、机器读 `status`。幂等性顺带被测试钉住：第一次 `applied/applied`，第二次必须 `already/already`——补丁脚本最容易出的错就是「以为打了、其实第二次又打了一遍」。

**`e1_synthetic_test`** 是**诊断批跑，不是闸门**：它没有 PASS/FAIL，结论散在 stdout 的「件数 / 可疑件 / ⚠」行里。所以 JSON 里**不编 verdict**，只记 `{stem, case, expect, rc, lines, parts_listed}` 一条案例一条记录，外加 `case_count`（它必须等于 `cases` 长度——少一条就是批跑漏跑）。测试里还断言 `welded_shells` 在场：那是焊并合成样本，缺了它这批就等于没有正样本。

**剩 2 个，都不是加参数能解决的**：

- `smart_joints`：要外部 `inference_*.exe` 和 `bbox.json`，本机跑不动。落盘契约只能靠桩验证——先得把「读 exe 出 kp 文件」那层抽出来，才谈得上测试。
- `gen3d_drive`：Blender 桶（`import bpy`），不属于 CLI 这批；它的「机器可读」是 `blender -b -P` 的 stdout，得单独定口径。

也就是说：**15 个 CLI 里 13 个已经有 `--json`，剩下 2 个的阻塞点分别是「外部依赖」和「桶错了」**，不是「还没轮上」。
