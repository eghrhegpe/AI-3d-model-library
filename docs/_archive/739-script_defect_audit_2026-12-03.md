# 739 · 脚本代码级缺陷审计（R38 轮，2026-12-03）

> 一句话：**11 组 / 171 件脚本的代码级审计查出 78 条缺陷，其中 17 条崩溃、19 条假绿、6 条读数错**——且 **52/62（首批口径）逃出全部现有机器闸门**：doctor/toollint/selftest/docslint/docgen/critique-check 同时全绿时这些缺陷照样成立；**最贵的不是崩溃，是「闸门说绿、其实没量」**
> 服役：现役
> 来源：11 个只读子代理分组审 + 主代理逐条独立复算复现（每条带可跑复现）+ `run.py critique .`（0 个问题）
> 状态：12-03 建

> 本轮主问题只有一个：**代码层面有哪些缺陷会让闸门判错、让读数算错、让脚本崩在半路。**
> 与 `738`（臃肿与判据有效性盘点）分工：`738` 查「层的重复与判据的判别力」，本轮查「单件脚本的具体错误」；
> 与 `220`（代码设计审计）分工：`220` 查「件与件的接口」，本轮查「单件内部的错误实现」。
> **本文不含任何形变数值类结论**——那类只认 `blender -b`（AGENTS 硬规矩）。
> **锐评台账是唯一存放处**：`_rigcheck/reports/critique/ledger.json`，轮次 `R38-2026-12-03-script-defect-audit`。
> 本文只做人读索引与根因归纳，**不重复抄 78 条全文**（抄一遍就漂一遍）。

## 一、总体口径

| 项 | 数 |
|---|---|
| 审计范围 | 11 组 / 171 件 `.py` + `defect_viewer` 前端 JS |
| 报出缺陷 | **78 条**（R38-F0 元结论 + R38-F1..F77） |
| 已复核 / 待复核 | 78 / 2 |
| 危害分布 | 崩溃 17 · 假绿 19 · 读数错 6 · 其它 35 · 元结论 1 |
| **逃出全部机器闸门** | **52/62**（首批 62 条口径；后 16 条同批验证） |
| **A 级 9 条 × 6 闸门覆盖度矩阵** | **9/9 逃出**（实测，非估计） |
| **A 级 9 条独立复核裁定** | **9 条全「证实」，0 条证伪**；3 条改写 + 2 条补强 |
| 状态 | 分批落地中：**74 采纳 / 6 挂起**（§4.1–4.11、§4.13–4.17；§4.12 属 R42 轮，另计；锐评只读，不改交付件与 `asset.json`） |

**闸门覆盖度的测法**：把每条缺陷的触发条件写成「现有闸门会不会红」，逐条判。
结果：doctor / toollint / selftest / docslint / docgen / critique-check **六个闸门同时全绿**时，78 条里绝大多数照样成立。
⇒ **闸门不是漏检，是根本没测到那一层**（详见 §三）。

## 二、最贵的不是崩溃，是假绿

崩溃会立刻暴露（traceback + 非零退出码），人一定会去查。
**假绿不会**——它报「通过」，人就不查了，直到某天数字不对劲。

### 2.1 selftest 的假绿（`docs/220` 记的那句「测试全绿」）

- **R38-F63**：`test_variant_scan` / `test_stage_strategies` / `test_anim_side` / `test_layout_names` 四个测试的
  `__main__` 块**只调 `run(...)` 而不接返回值、不 `sys.exit`** ⇒ 失败计数丢失、退出码恒 0。
  实测（真树，四个测试真实 rc **全是 0**）：`test_stage_strategies` 输出「S1 名字链(现行) **9/13**」、
  `test_variant_scan` 输出「S1 rglob全收=**3/12**、S2 **3/12**、S3 **4/12**、S4 **3/12**、S5 **3/12**」。
  ⇒ `run.py selftest` 只认 `rc==0` ⇒ 对「判据漂移」**零判别力**：它只证明测试跑完了，不证明测试过了。
  **失败读数与 ✓ 印在同一屏上**（selftest 取 stdout 最后一行当摘要，那行本身就是失败读数）。
- **R38-F64**：`test_anim_side` 找的 GLB 侧报告按三仓分治（`docs/219`「料不进库」）**永远不在盘**
  ⇒ 恒「0/0 覆盖率 + S1 判定 PASS + S2 判定 PASS」——**要量的东西从未被量过，而闸门显示 PASS**。
- **R38-F68**：`test_stage_strategies._name_stage` 是生产 `status_scan._stage_of` 的**未同步副本**（不 import、不断言两者一致）
  ⇒ 改生产不会让测试红，副本过期也不红。

### 2.2 判据自身的假绿

- **R38-F59 / F66 / F67（`rig/rig_families.py`）**：
  - `F66` TWIST_FED 阈值代码写 `hlp > 0`、**口径文档写 `>5%`**；且 verdict 对**所有族**发 FAIL，
    而判词表明写该 FAIL 只属 CORE 铰链（upperarm/forearm/thigh/calf）—— 实测 head 族也被发 FAIL。
  - `F67` 头颈回退规则被「名为 head/neck 的**辅助骨**」（`head_ik` 之类）误触发失效
    ⇒ Rigify 头颈整段判不出来（DEF-spine.005/.006 仍留 spine 族）。
  - `F59` 颈/头的族归属依赖**输入顺序**（`Spine01` 不匹配 `[._](\d+)$` 正则）。
- **R38-F23**：`docgen` 行内生成块的闭合记号写成块级形态（`<!-- /auto -->` 带空格）⇒ **整块不受检**，
  `table --write` 改不动、doctor 也不拦。
- **R38-F11 / F24**：`docs_lint` 死证据闸门的「点名豁免」判据恒真——同一句里有两个死指针、只自陈了其中一个时，
  另一个照样放行；第二条路径是集合词（均已/都已/全部/上述）绕过小句作用域。
- **R38-F26**：`docs_lint` 悬空引用正则不认 4 位编号 ⇒ **36 处 `docs/1000+` 裸引用从不被检查**。
- **R38-F38**：`run.py` 探针调用只看 `returncode == 0` ⇒ 探针 rc=1（业务 FAIL）时**不触发告警**。

### 2.3 读数口径的错

- **R38-F14（最贵的一条）**：`pose/pose_edge_by_obj.py` 全程把 Blender 的**米**当**毫米**读数与判超线
  ⇒ 50mm 的真实拉伸被判 0 超线边。**这是量纲错，不是阈值错**——阈值再对也没用。
- **R38-F5**：`e1_gate` 的闸门②「相对基线不恶化」用 `uv_islands`（**原始**索引口径）比，
  而铁律是排序只认**焊后**口径（`uv_islands_welded`）⇒ 基线与实测不同口径，比出来的「不恶化」无意义。
- **R38-F76**：`head_split_scan` 的面积公式对**全部顶点对**求和 ⇒ 含 n>3 顶点的面面积系统性虚高
  （quad **1.5×**、五边形 **2.17×**）⇒ 所有面积占比字段与碎壳判据一起失真。
- **R38-F66 / F67** 见 §2.2。

## 三、根因收敛：四条主根

78 条不是 78 个独立的坑。抽出来是**四条主根**，每条派生一批：

| 主根 | 机制 | 派生条数 | 代表 |
|---|---|---|---|
| **A. 异常吞噬** | 底层把「页面/文件坏了」降级成 `None` / `0` / 空集，上层拿它当业务值继续算 | ~15 | R38-F75（`cdp_harness.ev` 默认 `on_error="value"` → JS 抛错返回 `None`）→ F69 / F72 |
| **B. 口径分叉** | 同一件事在两处各算一遍，副本不 import 生产实现 | ~12 | R38-F68（测试副本）、R38-F66（代码 vs 口径文档） |
| **C. 静默降级** | 判据不成立时**不报错、不产出**，只留一条「PASS」 | ~14 | R38-F63 / F64（测试恒 0） |
| **D. 拷贝即真源** | 写侧与读侧不成对（相对化、冻结指纹、路径基准） | ~12 | R38-F1（`write_json` 固定 `.tmp` 后缀）、R38-F25（`relocate_paths --root` 改了扫描目录不改基准） |

**A 的危害被低估**：R38-F75 是 G10 组 4 个脚本崩溃的**共同根因**，且 `cdp.wait` 内部用 `ev` 做轮询谓词
⇒ JS 抛错时谓词恒 falsy ⇒ **超时被误判成业务 FAIL**（不是崩溃，是说谎）。

**D 的危害被低估**：写侧单源 `rigcheck_util.repo_rel`、读侧对偶 `resolve` 是一对；破一处就静默漂移，
而**仓内绝对路径 0 份**（toollint 规则 13）只保证「没写在盘上」，保证不了「基准算对了」。

## 四、机器闸门为什么抓不到（这才是本轮最该改的）

> 结论：**78 条里 52/62 逃出全部闸门**（首批口径）。闸门不是漏检，是**没测到那一层**——
> 它们测的是「格式对不对、路径写没写、指纹在不在」，不是「算出来的数对不对、失败时说不说话」。

可补的 toollint 规则 **10 条**（候选，能覆盖 **46/62**）：

1. 退出码契约：脚本式测试必须 `sys.exit(main())`（覆盖 F63 / F65）
2. 死兜底模式：`a[0] or b[0]` / `x or {}` / `.get(k, {})` 后直接下标
3. `write_json` 原子写后缀必须含 pid
4. 相对化写侧/读侧配对检查（`repo_rel` ↔ `resolve`）
5. 探针调用必须对 rc≥1 有处理分支
6. 数量口径配对：同一概念在两处必须同字段名（`uv_islands` vs `uv_islands_welded`）
7. 生产实现的测试副本必须 import 生产
8. `None` 传播：可空返回值必须有守卫
9. 面积/几何算式：多边形面积必须用三角扇或 shoelace
10. 生成块闭合记号：行内与块级记号都认

### 4.1 已落地：规则 18–23（2026-12-03 收尾轮）

实现体 `_rigcheck/infrastructure/lint/toollint_rules.py`，接入 `toollint.py` 的 `run()`，存量按**文件计数**冻结
（`infrastructure/lint/toollint_rules_baseline.py`，只减不增——行号会随无关编辑漂移，逐行名单一漂就误报新增）。

| 规则 | 抓什么 | 对应缺陷 | 存量 |
|---|---|---|---|
| 18 exit-code | `SystemExit(字符串)` ⇒ rc=1，而 run.py 只拦 rc≥2 | F33（deliver 假绿） | 0（manifest 29 处改走 `_die` → rc=2） |
| 19 test-exit | `test_*.py` 的 `__main__` 不传失败码 | F63/F65（selftest 假绿） | 0（4 个测试已修） |
| 20 dead-fallback | `seq[0] or cand[0]` / `.get(k, {}).get(x)` 不防 None | F71/F72 | 26（两处确认会崩的已修；其余潜伏冻结） |
| 21 polygon-fan | 多边形面积按全部顶点对求和 | F76（quad 1.5× / 五边形 2.17×） | 0（`head_split_scan` 改三角扇） |
| 22 atomic-tmp | 原子写临时名是定值 | F1（并发 397 次 PermissionError） | 0（6 处已带 pid/uuid） |
| 23 asset-ptr | `files.*` 写成资产目录相对（规范 = 仓根相对） | F79（独角兽；status 三态容错把它藏住） | 0（指针已修） |

每条规则都用**合成负例**验过区分力（合成缺陷必被抓、合法写法不误报）。仍开放：候选表第 4–7、10 条
（相对化写读配对 / 探针 rc≥1 分支 / 数量口径配对 / 测试副本 import 生产 / 生成块闭合记号）。

> 收尾期台账又补两条（不在上面 78 条的审计口径内）：**F78** = `test_variant_scan` 在服装层化后的真树上
> 12 件 × 5 策略 = 60 格全 0、而测试一直退 0（已加「全 0 ⇒ 退 1」护栏；变体计数的 per-asset/per-outfit
> 语义留人拍板）；**F79** = `碧蓝航线-独角兽` 的 `files.*` 被迁移剥掉资产前缀写成资产目录相对
> （已修，规则 23 防复发）。

### 4.2 已落地：第二批（读数正确性 + 闸门盲区，2026-12-03）

按「先修会写错数字的、再修会假绿的」顺序修了 9 条，全部带回归：

| ID | 修法 | 回归 |
|---|---|---|
| F14 | `pose_edge_by_obj` 的米→mm 换算补齐（`d` 与 `jump` 都 ×1000） | 原先把 50mm 撕裂显示成 0.05mm |
| F9 | `manifest` 顶层 `files` 保全 `stage/archived/vrm/vrm_mb/vrm_sha/sha_stamped`；不重算 `vrm_sha`（保留旧值才能抓到 stamp 后漂移） | — |
| F12 | `glb_gate` 逐 primitive 判 JOINTS_0/WEIGHTS_0，不再文件级 OR | `test_regression` 3 用例（多 primitive 缺 J/缺 W/齐备） |
| F11 | `docs_lint` 点名豁免改小句作用域 + 指针跨度屏蔽，删恒真的 `_strip_other_pointer_paths` | `test_docs_lint_evidence` +1；收紧后当场抓出 `docs/200` 四条真实未自陈死指针 |
| F24 | 集合词先剥括号再认，括号内「均已出库」不再豁免括号外名字 | +2 用例 |
| F26 | 悬空引用收 `1\d{3}` 编号（排除 8123/日期） | +4 用例 |
| F23 | `docgen.INLINE_RE` 收带空格形态；护栏只屏蔽行内代码、不屏蔽围栏 | `test_adr_table` +2 用例 |
| F63 | 四个对照测试补真实退出码（全 0 退 1、0 件报告退 1） | selftest 现在如实报 32/34 |
| F65 | 两个脚本式测试收 `main()` + `sys.exit(main())` | 导入不再执行断言 |

### 4.3 已落地：第三批（判据口径 + 单 GLB 通道，2026-12-03）

| ID | 修法 | 回归 |
|---|---|---|
| F5 | `e1_gate._comparable_islands` 基线优先 `uv_islands_welded`（无 welded 键的 GLB 读数才用 raw——其岛键按世界坐标建，重复坐标已合并）；`docgen` UV 表改「焊后优先」同口径 | 单元三态（welded 优先 / GLB 回落 / None） |
| F34 | `flowcheck.check_stage` 允许 `obj_st=None`：单 GLB 模式跳过 OBJ 行、**GLB 侧照判**；显式路径不存在退 1；中间件改系统临时文件（不再往 `reports/` 根写散件） | 真跑 `lian_tri_atlas_animated.glb`：4 行真判（joints=73…） |
| F38 | `run()` 的 keep 0 命中告警去掉 `rc==0` 条件 | — |
| F59 | `_suffix` 收无分隔符编号（`Spine01`）；头颈回退不再依赖传入顺序 | `test_regression` 正序/倒序同指派 |
| F66 | TWIST_FED 阈值对齐口径 `>5%`；FAIL 只发 CORE；verdict 按 findings 级别算硬伤 | 0.9% 不判 / head 只 WARN 两钉 |
| F67 | 头颈回退只被**非辅助** head/neck 命名骨抑制（`head_ik`/`neck_ik` 不再挡路） | `head_ik` 在场时 `.005=neck/.006=head` |

`RIG_FAMILIES_REV` 因 F59/F66/F67 改为 `2026-12-03b`：旧冻结读数会报 `RULE_REV_UNKNOWN/OLD` 黄旗，属预期（数值仍有效，重跑探针即换判据版本）。

### 4.4 已落地：第四批（读数口径 + 崩溃点，2026-12-03）

| ID | 修法 | 回归 |
|---|---|---|
| F57 | `rigfit` 数岛传 `weld_remap`，闸门按焊后口径判 | 合成未焊条带：`焊后 1（原始 250）`，不再与 `uv_peek` 结论相反 |
| F58 | `NeckTwist01/02`（整族唯一颈骨）提升为非辅助；有真 `neck` 时仍按 twist 辅助 | `test_regression` 两态（只有 NeckTwist / 混合） |
| F35 | `flowcheck` 目录模式优先**非 `.work`** OBJ | 丛雨实测选 `和服/生成源…/丛雨-和服1.obj` |
| F36 | `glb_gate` 调用直接取 rc：`rc>=2` 单独 FAIL 行；临时文件 `mkstemp` 唯一名 + 读完即删 | 删掉吞非零的 `sh()` |
| F3 | `frame_worst` 超线判据改 `gate_mm(身高×0.9%)`，打印 `over_gate/gate/height` | 与 `worst_edges` 同口径 |
| F16 | `component_audit` 直方图先掩 `dom>=0`，附「无权重顶点 N」 | 无权重件不再 `ValueError` 中断 |
| F77 | `gen3d_fetch` GLB-only 不再 `join(None)`，按实际件打印体检命令 | 假 `requests` 喂 GLB-only JSON：落件 + 退出 0 |

### 4.5 已落地：第五批（OBJ/UV/动作边界，2026-12-03）

| ID | 修法 | 回归 |
|---|---|---|
| F13 | `glb_anim_peek` 认 `sampler.interpolation`：CUBICSPLINE 先取 `quats[1::3]`（入切/值/出切取中位值）再算角度 | 合成 2 键 90° GLB：`frames=2 / max=90.0 / first=0.0` |
| F17 | `uv_conncomp_probe` 明细键改名 `component_details`，`components` 保留为总组件数 | 全仓 AST 扫「dict 字面量重复键」进 `test_regression` |
| F41 | `uv_area_budget.face_meta` 改以**面索引**为键的 dict，三角化按 `k` 取 meta；无 vt 面整面跳过 | 合成「无 vt 面夹中间」不再 TypeError/错位 |
| F47 | 岛标签在所有 union 后一次性解析并存回，删除三角化里的 `isl_lab.get(isl, isl)` 二次解析 | 逐壳 `uv_islands` 之和 == `totals.uv_islands` 守恒 |
| F43 | `uv_island_stats` 岛口径收编 `uv_peek.uv_island_labels`（坐标键 + welded 双口径），输出 `islands/islands_welded/islands_raw` | 同坐标异 vt 索引缝件：两脚本同报 1 岛（旧版 2） |
| F45 | `load_obj_faces` 读取时把负索引归一成 1-based（相对当时的 nv）；`weld_shell_count` / `uv_area_budget.parse_obj` 同步 | 负索引合成件：壳数 1（旧版 0）、obj_peek/part_peek 不崩 |
| F46 | `uv_island_stats` 收进 `main()`（导入不执行）+ 无参 usage + `ensure_utf8_stdio` | 无参 rc=2；`import` 不再执行断言 |
| F50 | `part_peek` 非流形/绕向冲突边改按**件内唯一边集合**逐边统计，去掉逐面累加 | flip/nm 合成件：part_peek 与 obj_peek 同数（旧版 2~3×） |

`UV_TOOL_REV` 因 F43/F45 改为 4（岛口径收编 + 负索引归一）：旧 UV 读数会按 revision 重算，属预期。

### 4.6 已落地：第六批（崩溃兜底 + 假绿守卫 + stale 读数，2026-12-03）

| ID | 修法 | 回归 |
|---|---|---|
| F18 | `frame_worst`/`pose_check` 裸 `next()` 找骨架/大网格改 `next(gen, None)` + 缺件 `SystemExit` | `test_frame_worst_and_pose_check_guard_next`（断源码含守卫，两探针同族口径） |
| F54 | `bl_bridge.main` 的 except 元组补 `RuntimeError`（`call()` deadline 超时抛的不被接住=裸 traceback / 退出码错） | `test_bl_bridge_catches_runtime_error` |
| F53 | `crop_turnaround` `--height-px` 裁剪写反（px 第 0 行是**底**行，旧 `px[0:y_end]` 保留底部切掉头顶），改 `px[y_begin:h]` 保留上部 | `test_crop_turnaround_keeps_upper_rows` |
| F37 | `docdup` SKIP_DIRS 从整条路径**子串**匹配改按路径段 `split('/')` 比（`docs/735`「上游清单」这类文件名含 upstream/vendor 字样的文档被整篇误排除、漏扫近重复） | `test_docdup_skips_by_path_segment` |
| F60 | `blender_path` 版本目录按字典序取最大（`Blender 4.10 < 4.9` 字典序，跨 10 版本压不赢旧版），加 `_ver_key` 数字段降序 | `test_blender_path_version_sort`（喂 Path 对象测排序键，不在测试里拼 `Blender…blender.exe` 字面量——否则踩 `toollint/blender-path` 规则自红） |
| F29 | `docs_meta` 三处 `write_text` 改 `_write_preserve_eol` 按原主导行尾还原（Windows 上 LF 文件被整体改写 CRLF = 全文假 diff，同 `docgen._dominant_eol`；就地实现不 import docgen 避免循环） | `test_docs_meta_write_preserves_eol` + `test_docs_meta_preserves_crlf_on_roundtrip` |
| F28 | `critique_log.edit_finding` 证据守卫改判**本调用即将写入的** new_tier 而非旧档位（原线索→已复核无证据静默落库非法组合），并补「线索不能配采纳」组合守卫 | `test_edit_finding_promotion_requires_evidence` + `test_edit_finding_cannot_demote_adopted_to_clue` |
| F42 | `uv_area_budget` 碎壳判据硬编码 Z 轴当高度（Y-up 件第 3 轴是前后向→「上部碎壳」误标/漏标），改 part_peek 同款动态 up 规则（另一轴 >1.15× 才切换），`centroid_z`→`centroid_up` | `test_uv_area_budget_uses_dynamic_up_axis` |
| F20 | `variant_select.uv_islands_of` 原只比 `tool_rev` 就判 fresh、漏 `src_sha`（源件被替换后岛数仍标 fresh，违反 `docs/720`），补 `src_sha`+`tool_rev` 同 `readout_freshness` 五态判据；`build()` 传入盘上源件路径 | `test_uv_islands_of_checks_src_sha_not_only_tool_rev`（stale/fresh/unpinned 三态各自断言） |
| F51 | `shot_turnaround --front-axis` 与 `ref_overlay_render facing_front` 两个**手动**入口加水平轴白名单 `{+X/-X/+Y/-Y}` 拒 ±Z（原用含 ±Z 的 `_AXIS_VEC` 收口表放行了 Z → side/right 退化成零向量、相机落包围盒中心、静默渲废图；报错文案一直自称「只认水平轴」但检查没拦） | `test_front_axis_manual_entrypoints_reject_z` |
| F55 | `smart_render` 缺必需参数改 `_req()` 收口 + 用法提示 + `sys.exit(2)`（原 `argv.index()` 漏参抛裸 `ValueError` traceback、退出码也不是约定的 2） | `test_smart_render_missing_arg_exits_cleanly` |
| F61 | `duplicate_variant_scope` 重名改按 `(stem, 扩展名)` 计数（原只按 stem，同变体 `v1.obj` 与 `v1.glb` 被互判重名→加错前缀）；`variant_scan._iter_source_variants` 同 stem 双格式的读数名加 `.obj/.glb` 格式标记（原 obj+glb 落同一个 `<stem>_parts.json`、后扫覆盖先扫）；`variant_select` 与 `viewer_serve`（两处）读侧对称加格式标记，否则找不到文件 | `test_same_stem_obj_and_glb_get_distinct_readout_stems`（obj+glb 出两个不同 stem，带扩展名标记） |
| F73 | `home_shot` 默认名原 `home_shot_<资产>.png` 不含 `--tab`（同资产切 `tab=ledger` 与 `overview` 互相覆盖），且落 `reports/` 根级触发 toollint 规则 14；改 `reports/home_shot/<资产>_<tab>.png`（文件名区分 tab + 落专用子目录） | `test_home_shot_default_name_includes_tab` |
| F27 | `file_dedup.collect_refs` 正则**前向断言**原把 `/` `\` 也列入「文件名前不能出现的字符」→路径限定引用 `refs/x.png`（`x` 前是 `/`）判不命中，副本被误判「无引用/可删」（误删风险）；前向字符类移除路径分隔符，后向断言保留（`x.png/` 是目录名、`x.png.bak` 是别的文件前缀都不算文件引用，数字前缀仍拦） | `test_file_dedup_collects_path_qualified_refs` |
| F70 | `viewer_contract_check` 贴图页 `tex_assets` 扫描原外层 `listdir` 不分目录/文件就当候选，内层 `os.listdir(tex_root, d)` 遇贴图读数根目录下的**松散文件**（非目录）抛 `NotADirectoryError` → 整段贴图页检查崩、跑不到；加 `isdir` 过滤非目录项 | `test_viewer_contract_tex_scan_skips_loose_files` |

本轮累计 17 项回归进 `test_regression`（`TestBatch6CrashAndStaleness`）；selftest 35/36（唯一红仍是 `test_anim_side` 的既有 F64 故意红，待拍板）。F20 会让「源件已换」的旧 UV 岛数从 fresh 转标 stale/unpinned，属预期修正。F61 改了 `variant_readout_stem` 的共享判据，`test_ledger_metrics` 的存量命名用例仍全过（单格式件名不变）。

### 4.7 已落地：第十批（CDP 族：异常语义 + 就绪判据 + 根级落点，2026-12-03）

| ID | 修法 | 回归 |
|---|---|---|
| F75 | `cdp_harness.Cdp.ev` 默认 `on_error="value"` 原把 JS 抛错**静默**降级成 `None`——与「求值成功但值为空」同一个返回值，上层只能靠崩在哪一行反推（F69/F72 全是这条派生）。返回值不动（改它会连环改判据），改为吞异常时 ①落 `cdp.last_error` + `error_count` ②往 stderr 打一行 `[cdp] JS 异常已吞（on_error="value" → None）`；`wait()` 超时若谓词抛过异常再补一行「超时≠业务失败」（原把「页面坏了」读成「业务没达成」） | `test_cdp_ev_swallowed_error_is_loud_and_recorded` + `test_cdp_ev_dict_and_raise_modes_still_work` + `test_cdp_wait_timeout_flags_predicate_crash` |
| F69 | `uv_hot_check` F 段原 `empty = await ev(...)` 后直接 `empty["ready"]` 下标——JS 抛错时 ev 返回 None ⇒ `TypeError: NoneType is not subscriptable`，`asyncio.run` 抛异常、无 JSON 无 VERDICT。判据抽 `judge_empty_state(env_ready, sample)` 三态（未就绪 / 取值异常 / 业务隐藏），取值改 `on_error="dict"` 判 `__error__` | `test_uv_hot_empty_state_judge` |
| F74 | 同段原裸 `sleep(2.5)` 不等就绪（同文件 A 段却用 `cdp.wait` 带 `__viewerReady`）⇒ 慢机/冷首载读到 `ready=false`，被当成「面板该隐藏却没隐藏」的**业务假红**。改等 `__viewerReady`（30s），并把「环境未就绪」单列为 `verdict=UNKNOWN` + 退出码 2（PASS 0 / FAIL 1），不混进业务 FAIL | `test_uv_hot_empty_state_judge`（`env_blocked` 三态） |
| F2 | 五支 CDP 脚本把读数写进 `reports/` 根级，其中 4 个产物名不在 `reports_root_baseline.FROZEN`（`uv_hot.png`、`variant_redesign_quad.png`、`variant_selection_fail.png`、`vtabs_config_check.json`）⇒ 跑一次脚本 toollint 规则 14 就转红退出 1。按「加条目需写明理由」并入冻结名单（`uv_hot.png`/`variant_redesign_quad.png` 本就在账仓 `.gitignore` 用 `!` 点名放行、`165`/`192`/`155` 按根级路径引用，改落点要连带动 docs 与 viewer），并加**防复发扫描**：根级脚本里写死的 `reports/` 产物名必须在名单里，名单外即红 | `test_reports_root_baseline_covers_cdp_outputs` |

本轮累计 **22 项**回归（`TestBatch6CrashAndStaleness` 17 → 22）；selftest **36/36**，doctor 除既有的两支 `DELIVERABLE_MISSING`（战舰少女/碧蓝航线独角兽，字节真丢等 Release 挂回）外无新增红，toollint 规则 14 新增 0 / 名单缺项 4（= 4 件产物当前不在盘，跑一次脚本即补齐）、critique-check 0 问题。
`F2` 的 4 个名字当下的效果是「名单已备、盘上未生」——**不算绿，算待跑**：这几支脚本要真浏览器 + 在跑的 serve，本批不代跑（`739` §八 纪律位：脚本读数不代填）。

### 4.8 已落地：第十一批（读数口径：绝对增量 + 形态快照真写入，2026-12-04）

| ID | 修法 | 回归 |
|---|---|---|
| F15 | 四支动作/逐边探针（`anim_probe` / `frame_worst` / `worst_edges` / `anim_defect_export`）原用**带符号**增量 `(ln-rest)*1000`：压缩型撕裂 `delta<0` 恒不 `> gate` ⇒ 裙摆夹腿、握拳、发丝压缩**整类漏报**（实测 rest 100mm→posed 85mm、gate 8.91mm：`probe_deform` 报 over=1/max=15.00，四支报 over=0/max=-15.00）。口径收成 `rigcheck_util.edge_delta_mm`（`np.abs`，numpy **延迟 import** 以保住 `run.py` 这类纯 python 侧可 import），四支全改调用；`frame_worst`/`worst_edges` 只保留符号用于**显示方向**，排序与 `over` 走 `|Δ|` | `test_edge_delta_mm_counts_compression` + `test_probes_share_absolute_delta_helper` |
| F52 | `anim_defect_export` 的 `--posed-frames` 是**死参数**：全文件只有 `r.pop("posed_positions")`、从无赋值（对照 `defect_export`:237 有写入）⇒ viewer 判 `D.poses.some(p => p.posed_positions)` 恒假，动作读数的「变形形态」层**永久置灰且无告警**。抽 `rigcheck_util.keep_posed_positions`（前 N 条挂快照、其余剥掉；`build` 拿不到就返回 `None`，不挂空壳——半张快照会让 viewer 顶点序错位）+ 主流程按最终排序**二次摆帧采样**（`to_gltf` 同 Y-up，只采 N 帧，不把每帧坐标留内存）；NLA 静音/绑定抽 `bind_for_action` 供主循环与二次采样共用 | `test_posed_positions_attached_and_pruned` + `test_anim_defect_export_wires_posed_positions` |
| F15 连带 | 包装器 `glb_probe` 原无条件 `d["tool_rev"] = GLB_PROBE_REV` **覆盖内层探针的判据版本** ⇒ 改 anim 判据时旧 anim 读数仍「看起来新鲜」，而连 deform 一起 bump 又让没变的形变读数集体标旧。改 `setdefault`（版本跟着「谁判的」走） | `test_glb_probe_keeps_inner_tool_rev` |

**三个版本号一次 bump**（同一批改动，不各 bump 一次）：`ANIM_PROBE_REV` 2026-12-03→**2026-12-04**、`anim_defect_export.DEFECT_TOOL_REV` 1→**2**、`GLB_PROBE_REV` 1→**2**。
影响面实测：冻结台账里 `checks.anim_probe.tool_rev` 全为 `None`（存量普遍缺），所以这次 bump **不新增红**、也不新增 `RULE_REV_OLD` 黄——旧读数的「数值」不变，「判词」在下次重跑时按新口径给。**要不要重跑动作读数由下一轮定**：口径改了，压缩侧读数会变差（只会更严），重跑是必要的，但要排 Blender 档期。

本轮累计 **27 项**回归（§4.7 的 22 → 27）；selftest 36/36，`run.py critique` 0 问题，docslint 0 问题。toollint 红项**只来自并行会话未提交的 `tests/test_g1gate_freeze.py`**（2 处死兜底 + 未挂 `016` 台账），本批文件 0 新增红。

### 4.9 已落地：第十二批（规则 16 的 `rev` 归属，2026-12-04）

| ID | 修法 | 回归 |
|---|---|---|
| F8 | 规则 16 的 rev 兜底 `"rev" in d` 把「键在」当「判据版本有效」：**任意值放行**。而裸 `rev` 的值本身多源（`"2026-12-01b"`=`glb_uv_peek.REV`、整数 `1`/`2`=各一次性脚本自己的 rev），46 份靠它过闸的读数**没有一处能答「这份读数是哪版判据算的」**。判据抽到 `rigcheck_util.judge_readout_fingerprint`（单源，返 `ok`/`no_sha`/`no_rev`/`rev_unattributed`），`toollint` 规则 16 改调它：裸 `rev` 必须与 `tool`（自报生产者）或 `glb_sha256`（`glb_uv_peek` 键对）**成对**才归属；只剩 `src_sha`+裸 `rev` 的判 `rev_unattributed`，单列一桶并给改名指引（不混进「缺指纹」，否则看不出该补什么） | `test_readout_fp_rejects_bare_rev_without_owner` + `test_readout_fp_accepts_attributed_forms` + `test_readout_fp_reports_missing_half` + `test_toollint_rule16_uses_single_source` + `test_rule16_flags_unattributed_end_to_end` |
| F8 写侧 | `glb_uv_peek` 补写具名 `tool_rev`（`rev` 保留——viewer 贴图UV页照旧读它），新读数不再依赖「键对」归属 | `test_glb_uv_peek_writes_named_tool_rev` |

**盘上实测（改判据前后各跑一次规则 16）**：46 份靠裸 `rev` 过闸的读数里 **44 份可归属**——31 份 `glb_sha256`+`rev`（`glb_uv_peek` 键对）、13 份带 `tool`（一次性脚本自报 `tool: "eye_px.py"` 这类）；剩 2 份 `island_stats_{A,B}_20261202.json` 是 `{file,…,src_sha,rev}` 无 `tool` 无 `note`，生产者已归档进 `绑定过程石山/`，**值不代填**，按存量进 `readout_fp_baseline` 冻结（名单只减不增；重跑 uv 读数后删条目）。改后：`新增缺指纹 0 / 裸 rev 无归属 0 / 名单缺项 0`。

**两条边界，写清楚免得下一轮误读**：

1. claim 里「对 `samecheck` 这类顶层无指纹键的真读数误红」**半条不成立**：`samecheck` 的 `obj`/`glb` 只记 `path` 不记 sha，顶层确实**没有任何指纹**——红是对的（它该补指纹，不是闸该放宽）；且它的读数全落在 `legacy/samecheck_20261202/`，本就在 scope 之外，从未被拦过。
2. **值比对仍不在规则 16 能力内**：`eye_px_4k.json` 记 `rev=1`、而 `eye_px.py` 已 `rev=2`，规则 16 只看「rev 有没有归属」，比不出前后版本——那要读生产者**内联字面量**（`{"tool": "eye_px.py", "rev": 2}` 里的字面量，不是模块级常量），超出本闸。旧读数的**判词过期**仍由 `status_scan` 的 `RULE_REV_OLD`（黄旗）与「重跑」两条路兜，别把规则 16 当版本闸用。

本轮累计 **33 项**回归（§4.8 的 27 → 33）；selftest **38/38**，`run.py critique` 0 问题，docslint 0 问题，toollint 全绿（含规则 16 三桶归零）。

### 4.10 已落地：第十三批（viewer 参考图两个端点的路径边界，2026-12-04）

| ID | 修法 | 回归 |
|---|---|---|
| F4 | `POST /api/ref-art` 的 `rel`（推测图晋升）原来 `join(ROOT, rel)` 后只判 `isfile` + 扩展名——同端点的 `adir`/`outfit` 都过了 `_path_component_ok`，只有 `rel` 漏了 ⇒ `rel=../仓外/x.png` 能把仓外图登记成该资产参考图。修法：新增 `_repo_path_ok`（解析成**绝对路径**后判「在 ROOT 内」，Windows 走 `normcase`；比字符串前缀检查可靠——`assetsX/../outside` 也挡得住）+ `_ref_art_src`（源图解析单源，两条入口边界分开：`path` 是用户粘贴的**本机绝对路径**，设计允许；`rel` 必须落在该资产**物理根**内） | `test_repo_path_ok_rejects_escape` + `test_ref_art_src_requires_inside_asset` + `test_viewer_ref_endpoints_use_single_guard` |
| F19 | `GET /api/refimgs?dir=` 把 query 直接交给 `_refimgs`（只判 `isdir`）——`partmap`/`uv`/`obj-three`/`render-variant`/`compare-shots` 全都先过 `_asset_dir_ok`，refimgs 是唯一漏网，`dir=../仓外` 能越根扫图并泄露目录存在性。修法两层：`do_GET` 分支先过 `_asset_dir_ok` 并回 **400**（不再静默回 `{}`，否则前端把「被拒」读成「这资产没参考图」）；`_refimgs` 自己做第二层兜底 | `test_refimgs_rejects_traversal_dir` + 同上 |

**顺带抽 `_asset_bases()`**：主仓根 → `rigcheck-assets` → `rigcheck-dist` 三物理根原来是 `_asset_file` 里写死的字面量，`_ref_art_src` 也要用同一套顺序，抽成一处（否则「账本搬家后 ref 晋升又被判越界」）。

实机复核（起 serve 后 curl）：`dir=../_audit_outside_tmp` 改前返回仓外目录内容、改后 **400**；本机绝对 `path` 入口照旧可用。

#### 同函数另有一条**真断链**，已单列 `R42-F1` 待拍板（不在本批改）

查证 `_refimgs` 时实测到：`curl /api/refimgs?dir=千恋万花-丛雨` 返回 `{}` —— **全部 12 个资产**的参考图页都是空的，三个成因同源（路径规范改了、消费方没跟）：

1. `_refimgs` 仍按 `ROOT/<资产>/` 单根解析，资产已搬进 `rigcheck-assets/` ⇒ `isdir` 为假直接 `return None`；
2. 它认的槽位目录名是 `参考图/{原始立绘,手办图,views}`，盘上已改成 `{权威源立绘,三视图输入源,整件三视图}`（`e34d2aa` 对齐实测）⇒ 即使根改对，槽位判定仍全落空；
3. `POST /api/ref-art` 的 `dest_dir` 同病：会在**主仓根新建同名目录**把图拷进去，图与 `refs` 指针分家。

修它要先定一件架构级的事：**资产相对 URL 带不带 `rigcheck-assets/` 前缀**（静态路由实测 `/千恋万花-丛雨/…`=404、`/rigcheck-assets/千恋万花-丛雨/…`=200）。这牵动 `refimgs`/`ref-art`/前端 refs 渲染/`asset.json` 里的 `rels` 语义四处，且参考图目录正在被并行会话改名 ⇒ 本轮只把边界修好，不动规范。

本轮累计 **37 项**回归（§4.9 的 33 → 37）；selftest 全绿，`run.py critique` 0 问题，docslint 0 问题。

### 4.11 已落地：第十四批（`frame_worst` 归队 + Blender 5.2 实测，2026-12-04）

| ID | 修法 | 回归 |
|---|---|---|
| F22 | `frame_worst` 是四支边探针里**唯一漏网**的：动作编排只有 `bind_action + frame_set`，既不静音其它 NLA track、也不 `clear_pose` ⇒ 交付资产把动作挂在 NLA 轨（glTF 导出的常规形态）时读到的是**叠加姿态**，最坏边指错位置。按同族口径整篇归队：`riglib.solo_action` + `nla_action_map` 编排、`clear_pose(keep_mode=True)` 后再取 rest 边长、`pick_armature` + `mesh_children` 挑骨架/网格、`neutralize_double_deform` 中和双重形变、坐标一律世界系 | `test_frame_worst_reuses_family_pose_orchestration` + `test_frame_worst_handles_missing_action` |
| F22 连带 | Blender **5.2 上这脚本原本完全不可用**：`Action` 已无 `.fcurves` 属性（不是返回空），打印通道那一行直接 `AttributeError`。新增 `riglib.iter_fcurves`（4.x `act.fcurves` / 5.x `layers→strips→channelbags`；同族散在 `fbx_rig_dump._iter_fcurves`、`fix_anim_modes.all_fcurves`、`action_probe` 内联三处，此处先收一个公共口） | `test_iter_fcurves_handles_both_blender_apis` |

**实证方法（合成件，旧 vs 新同 fixture 对照）**：`blender -b --factory-startup --python <fixture> --python frame_worst.py -- --action Idle --frame 10`。fixture = 2 骨（root/upper）+ 1490 顶点球（>1000 才进 `body`）+ `parent_type=ARMATURE`（双重形变）+ `Idle` 只给 upper 打 25°、`Walk` 给 **root** 打 60° 并推进**未静音** NLA 轨 + 打开时 upper 预转 20°（rest 不是 rest）。

| 读数 | 旧实现 | 新实现 |
|---|---|---|
| 姿态 | root **60°**（被 Walk 顶起）+ upper 25° | 只有 upper 25°（通道=action） |
| 最坏边 | **1153.55mm**，mid z≈**0.975**（下半身） | **393.17mm**，mid z≈**1.971**（Upper/root 交界） |
| 双重形变 | 未中和（同 fixture 单看这一项：801.74 vs 393.17 ≈ 2.04×，与 `docs` 1.85× 同源） | 已中和（打印 `DOUBLE_DEFORM 已中和: Body`） |

读数差 2.9 倍、最坏边的**位置**都换了半身——这就是「定位指错位置」的量化形态。fixture 是临时件（跑完即删），重建要点即上段括注，五分钟能复现。

本轮累计 **40 项**回归（§4.10 的 37 → 40）；selftest 全绿，`run.py critique` 0 问题，docslint 0 问题，toollint 全绿（含临时件归零）。

### 4.12 已落地：第十五批（参考图链路五处同根因，R42 轮，2026-12-04）

> 本条属**新开的 R42 轮**（`/api/refimgs` 全空），不计入上表 R38 的 63 / 17。

起因是查 `R38-F19` 时顺手 `curl /api/refimgs?dir=千恋万花-丛雨` 得到 `{}`——**12 个资产全部**参考图页为空，无报错、无黄旗，UI 只当「这资产没参考图」。根因不是一处：URL 规范改成「**资产相对**」+ 槽位目录改名，五个消费方都没跟。

| 位置 | 旧行为（实测） | 修法 |
|---|---|---|
| `_refimgs` | `ROOT/<资产>/` 单根解析 → `isdir` 假直接 `return None`；槽位只认 `原始立绘/手办图/views` | `_asset_root` 三根解析；`_dir_role` 认新名（`权威源立绘/三视图输入源/整件三视图`）并保留旧名别名；guess 层 rel 改「资产相对」（与权威层 `_to_root` 同口径，原来两套前缀） |
| `_art_for`（卡片立绘） | 同样拼 `ROOT`；启发式只 glob 资产根下 `*三视图*`（新布局在 `<服装>/参考图/整件三视图`） | 走 `_asset_root` + 定向 walk（只进参考图/立绘/三视图层）+ 评分加「权威源立绘」 |
| `POST /api/ref-art` | 资产存在性判据拼 `ROOT`（必假）；`dest_dir` 拼 `ROOT+资产+槽位` → 在**主仓根新建同名目录**把图拷进去，`refs` 记资产相对路径 ⇒ 图与指针分家；写侧槽位名还是旧名 | 抽纯函数 `ref_art_dest`（落点必在资产物理根内 + 新槽位名）；`_ref_art_src` 认「带/不带资产名前缀」两种历史写法，且必须落在该资产物理根内 |
| `compare-shots` 的 views 清单 | 写死 `参考图/views` | 依次找 `三视图输入源 → views → 整件三视图`，URL 走 `_asset_rel_url` |
| `compare-grid` | `base = ROOT/<资产>` → walk 空树，总拼图永远列不出 | 走 `_asset_root`，URL 资产相对 |
| `Handler.translate_path` | `directory=ROOT` 只服务主仓根 ⇒ `/千恋万花-丛雨/…` **404**，而页面本身正常打开（用户只看到「图全没了」，日志连一条 `/api/` 错误都没有） | 主仓根找不到时按三根回退解析**资产相对 URL**；`..` 段丢弃，越界不命中 |

**URL 口径定为「资产相对」**（`/<资产>/<资产内相对路径>`，与 `asset.json.refs` 的写法一致），物理根只是实现细节——这是最小改动方案：全量迁移成 `rigcheck-assets/…` 前缀要连带动 `refs` 语义、前端渲染与四处消费方，且下次搬家会再断一次。

**实机复核**（起 serve 后逐个打）：

| 指标 | 修前 | 修后 |
|---|---|---|
| 12 资产参考图 url | 0 条（接口返回 `{}`） | **132 条，129 条 200** |
| `/api/status` 的 12 张卡片立绘 | 0 张可用 | **12/12 全部 200** |
| `/rigcheck-assets/…` 物理路径 URL | 200 | 200（不回归） |
| `/资产/../../etc/passwd` | 404（`..` 被丢） | 404 |

余下 3 条 404 不是链路问题：`碧蓝航线-独角兽` 的 `refs` 本身指向不存在的文件（`独角兽_换装8.jpg`、`front.jpg`、`back.jpg`，盘上是 `正视图/后视图/left`），已单列 **`R42-F2` 挂起**——守卫能报出来正是修通后的收益，值不代填。

本轮 +5 项回归（`TestBatch6CrashAndStaleness` 40 → 45）；selftest **39/39**，toollint 0 红，docslint 0 问题，`run.py critique` 0 问题。

### 4.13 已落地：第十六批（交付形变读数的「出处」，2026-12-04）

`R38-F6` 的 claim 是「deliver 固化的是 .blend 侧读数，而硬规矩只认 GLB」。查下去发现**两只脚**，缺哪一只都照旧能出乐观读数：

1. **触发条件太窄**：`run.py` 原逻辑是 `if a.poses:` 里判 `skipped or blocked`——只有「复合姿态空跑」才改量 GLB。带 `CORRECTIVE_SMOOTH` / `SUBSURF` 的工程，复合姿态跑得挺好，于是 .blend 侧读数直接成为交付数字。更窄的是外层 `if a.poses`：**不带 `--poses` 的单骨扫描路径连补跑的机会都没有**。
2. **固化时把证据丢了**：`probe_deform` 采集了 `non_exported_modifiers`，stdout 也明写「引擎里没有，读数偏乐观，交付看 glb_probe」，但 `tools/asset/manifest.py` 的 `checks_new["deform_probe"]` 整段不抄这个字段。全链路 grep：改前 `non_exported_modifiers` 只有探针自己两处（print + 写报告），**零消费者**。asset.json 固化后，读者无从知道这份 `over_total` / `peak_mm` 量的是工程还是交付件。

| 位置 | 改法 |
|---|---|
| `run.py` | 抽纯函数 `deform_needs_glb(pd)`：空跑 **或** 有非骨架修改器 → `(True, 原因)`；补跑块从 `if a.poses:` 里提出来（`--poses` 只决定透传参数，不决定要不要补跑）；日志把原因打全（`skipped=… blocked=…` 或 `N 个非骨架修改器不随 GLB 走（类型）`） |
| `probe_deform.py` | 报告加 `measured_from: "blend"`；**不 bump `PROBE_DEFORM_REV`**——这只记出处、不改变任何数字，bump 会让 8 件读数集体标「判据漂移」 |
| `glb/glb_probe.py` | 包装器把 `measured_from` 改写为 `"glb"`（它就是「量交付件」那条路） |
| `tools/asset/manifest.py` | `checks.deform_probe` 增加 `measured_from`、`non_exported_modifiers`（截 8 条）、`double_deform_fixed`、`readout_caveat: "blend_side_optimistic"`（仅当 .blend 侧 + 有非导出修改器）；存量报告没有 `measured_from` 时按 `blend` 路径判（`.glb` 结尾 = GLB 侧），判不出就留 `None` 不猜 |
| `infrastructure/registry/status_scan.py` | `deform_summary` 带出三项；新增 **红** `DEFORM_BLEND_SIDE_OPTIMISTIC`（偏乐观读数不能用）与 **黄** `DEFORM_SOURCE_UNRECORDED`（看不出出处，重跑 deliver 即补） |

**实测（改前盘面）**：

| 指标 | 值 |
|---|---|
| 8 件已交付 `asset.json` 有 `measured_from` | **0/8**（出处全部不可证） |
| 盘上 31 份 `*_deform.json` 里有非骨架修改器 | **0/31**（当前没有「修改器型偏乐观」的活体，但这是运气不是机制） |
| `non_exported_modifiers` 消费者（改前 grep） | **0 处** |

所以修后盘面是 **+8 黄、0 新增红**：没有资产因为修改器被判红（本来就没有），但 8 件的「交付数字到底量的是谁」被显式挂出来了——这正是 F6 要的「揭穿通道」。

**回归**：`TestBatch16DeformProvenance` +5（触发两条腿 / 不再依赖 `--poses` / 探针自报出处 / 红黄两档与 `deform_summary`）；`test_deliver_rc` 新增 `deform_nonexport` 场景（旧逻辑固化 111 + 标偏乐观、现行逻辑改量 GLB 得 260 且无 caveat，SCENARIOS 7→8）；`test_gate_refreeze` +1（manifest 真跑：blend 报告落 `measured_from=blend` + caveat + 修改器清单，glb 报告落 `glb` 且无 caveat）。`test_regression` 95 → 100，selftest **40/40**，toollint 0 红，docslint 0 问题。

**落库说明**：本批工具改动（`run.py`/`tools/asset/manifest.py`/`probe_deform.py`/`glb/glb_probe.py`/`infrastructure/registry/status_scan.py`/三个测试）被并行会话的 `f6f1b1c`（R41-F6 flowcheck 提交）一并带走，该提交已推送；按纪律不 amend，本批另补空提交留说明。同批还修了与之相邻的一处账：工具索引自动块因新增 `tests/test_flowcheck_target.py` 停在 205（实为 206），`table --write` 已刷新。

### 4.14 已落地：第十七批（三个测试的「假覆盖」出口，2026-12-04）

三条同族：不是探针算错，是**测试与生产/资产树脱钩**，而 `selftest` 一律打 ✓。

| 条目 | 原状（实测） | 现在 |
|---|---|---|
| `R38-F64` `test_anim_side` | 找 `reports/r21f2_*_glb_anim.json` → **0 份在盘**（被「料不进库」清走）→ 8 件全 `[SKIP]` → `覆盖率 0/0`、「S1 判定: PASS」、`rc=0`（`run()` 返回值被 `__main__` 丢弃） | 报告复位 `reports/legacy/`（8 份、git 跟踪）；`tot_glb==0` 打印「零覆盖」**退 1**；`DELIVER_CHAIN` anim 环 `probe != glb_probe` **退 1**（R21-F2 被回退即红） |
| `R38-F68` `test_stage_strategies` | `_name_stage` 是 `status_scan._stage_of` 的**逐字副本**，注释称「修生产这里必须同步改才绿」——无任何断言比对，改生产照旧绿 | `from status_scan import _stage_of as _name_stage`，副本删除；`assertIs` 钉「同一函数对象」，副本回来即红 |
| `R38-F78` `test_variant_scan` | `_src_dirs` 只 `iterdir` 资产根找 `生成源*`，资产已服装层化 → 60 格全 0，`run()` 返回值被丢 → **退 0** | 缺件 `rc=2`（R19-F4 原有）、5 策略全收 0 件 `rc=1` 并打印「树形与策略不匹配」；真值表语义另立 `R42-F3` |

**实测（F64 复位后第一次真量）**：8/8 件全读到 GLB 侧报告，覆盖率 **16/40**、幻影 **4**、数值不一致 **1**——这才是 R21-F2 当初想量而没量到的数。

**F78 的口径对账（为什么不能顺手改 `_src_dirs`）**：真值「整模变体数」与生产 `obj_count`（输入侧 obj 总数）从来不是一个口径，服装层化 + 多生成线后更分叉：

| 资产 | GROUND_TRUTH | 生产 obj_count | 真树构成（逐服装层，按 `生成源/子目录` 归组） |
|---|---|---|---|
| 千恋万花-丛雨 | 4 | 19 | 和服 4+贴图1+混元1 / 居家服 4 / 校服 4+智能UV1 / 神刀服 4 |
| 千恋万花-常陆茉子 | 4 | 22 | 休闲服 4+贴图3 / 忍者服 4+贴图1 / 校服 4+贴图1+混元1 / 私服 4 |
| 千恋万花-朝武芳乃 | 4 | 24 | 居家服 4+贴图1+智能UV1+混元1 / 校服 4+贴图1+混元1 / 私服 **4 个还扁在 `私服/智能网格/vN`（不在生成源下）**+贴图4+智能UV1+局部重试2 |
| 千恋万花-马庭芦花 | 4 | 7 | 智能网格 4 + 动作生成 1 + 贴图生成 1 + 混元 1 |
| 战舰少女-独角兽 | 4 | 6 | 智能网格 4 + 贴图生成 1 + 混元 1 |
| 碧蓝航线-独角兽 | 4 | 5 | 智能网格 4 + 贴图生成 1 |
| 永不枯萎…-莲 | 1 | 2 | 整模 1 + 混元 1 |
| 闪耀星骑士-静羽-心愿 | 1 | 7 | 智能网格 4 + 局部重绘 2 + 混元 1 |

三种候选口径互斥（按服装层各算 / 按资产求和 / 只认三类选项目录），**不裁定就只能常红**——常红没人看，等于又回到零覆盖。故 `R42-F3` 挂起，本批只钉出口。顺带量到一处结构债：芳乃私服的 4 个整模 variant 扁在服装层根（`私服/智能网格/vN`）而非 `私服/生成源（…）/智能网格/vN`，**任何「只认生成源」的判据都数不到它们**——这条已在 `R42-F3` 的对账里点名。

**回归**：`TestBatch17TestFalseGreen` +5（零覆盖退 1 / 真树 8 件报告在盘且无 SKIP / 全 0 退 1 / 缺件退 2 / S1 与生产同一函数对象）。`test_regression` 100 → **105**，selftest **40/40**，toollint 0 红，docslint 0 问题。

### 4.15 已落地：第十八批（几何读数：数出来但数不可信，2026-12-04）

三条都不在交付闸门上跑（`selfint_peek` / `glb_uv_overlap_peek` 是人工探针），但都被引作「有效性四条件」与「UV 铺满度」的证据 —— **读错的探针比没有探针更坏**，因为它给的是一个数。

| 条目 | 病根（实测，比 claim 更具体） | 改法 |
|---|---|---|
| `R38-F44` `selfint_peek.sweep_pairs` | 每三角形候选对上限 4000，撞限直接 `break`，无任何标记。合成夹具（1 个大三角 + 20 个小三角，上限压到 5）复现：大三角的 20 个候选只进 5 个，其余**静默丢弃**。密集穿插区的大三角 AABB 天然罩住全场，恰好是第一个被截的 | `sweep_pairs` 返回 `(pairs, truncated_tris)`；报告带 `candidate_pairs_cap` / `truncated_tris` / `readout_truncated`；控制台打印「⚠ 候选对截断…以上穿透计数是**低估**」；新增 `--max-pairs` 可放大重测 |
| `R38-F48` `glb_uv_overlap_peek.overlap_area` | claim 说「余量 1e-7 太大」——**不是**。真病根是 `s1` 用循环变量 `A/B` 投影：遍历 t1 的边时 A/B=t1（3 条轴有效），**遍历 t2 的边时 A/B 已变成 t2**，`s1` 与 `s2` 都投影 t2 自身、两条区间逐字相同 → 后 3 条轴恒重叠、零区分力。SAT 退化成「只用 t1 的 3 条轴」，对凸形不完备。随机 20 万对：**11,603 个假阳（5.8%），全部 `clip_area == 0`** | `s1` 固定投影 t1、`s2` 固定投影 t2，6 轴都有效；随机族复测 **0 假阳**；真实件 `overlap_pairs`（莲 53 / 丛雨 26）前后一致 —— 修的是假阳，没引入假阴 |
| `R38-F49` `glb_uv_overlap_peek.utilization` | `total_area / 1.0`：分母恒为 1.0，`uv_bbox` 就在旁边却不联动。UV 只铺 [0,0.5]² 且铺满的合法件报 **0.25**（真值 1.0）；三材质各自铺满 [0,1]² 报 **3.0**（单个数无法表达） | 拆成 `area_in_unit_square`（分母 1.0，绝对量，多材质可 >1）+ `utilization`（分母 `uv_bbox` 面积，真铺满度）+ `uv_bbox_area` / `utilization_basis`；**多材质时 `utilization = None`**（面积可跨 UV 空间叠加、bbox 是并集，比值无意义），逐材质另给 `fill_ratio` |

**旧 selftest 为什么没抓到 F48（值得记）**：那 9 个用例里 `vertex_touch` / `edge_opp` 恰好都是「t1 的 3 条轴就能分开」的样本，`edge_same` / `mirror` 是真重叠 —— **没有一个用例需要 t2 的那 3 条轴**。所以 9 例全绿与「SAT 缺一半轴」并存了整轮。新测试反过来钉：固定反例（共顶点 `(0.4, 0.2)`）+ 3000 对共顶点族 + 3000 对全随机，判据 `overlap_area=True ⇒ clip_area>0`，双向都要成立。

**真实件实测**：

| 件 | 旧 `utilization` | 新 `utilization` | `uv_bbox` | 材质数 |
|---|---|---|---|---|
| 永不枯萎…-莲（`lian_tri_atlas_animated.glb`） | 0.3108 | **0.3929** | `[0, 0.999] × [0.2083, 1.0]`（面积 0.7917） | 1 |
| 千恋万花-丛雨（`congyu_sym_animated.glb`） | 0.7331 | **0.7375** | `[0.0012, 0.9988] × [0.0026, 0.9988]` | 1 |

莲那件差 26%：它的 v 只用到 0.208 以上（下半张图空着），旧口径把这空白算进分母，报「铺满 31%」；按实际 bbox 是 39%。—— 这正是 F49 说的「零判别力」：`0.3108` 既不告诉你「浪费了多少」，也不告诉你「还能塞多少」。

**F44 在盘上无活体（如实记）**：8 件交付 GLB 全扫一遍（`triangulate → tri_aabb → sweep_pairs`，不动 GPU 也不跑严格穿透），候选对 43.7 万–88.4 万，**`truncated` 全 0**。`selfint_peek` 真跑一件（莲 48 273 三角、61.5 s）得 172 674 候选对 / 4 245 对严格穿透 / 最大穿出 38.9 mm，同样未撞上限。也就是说：**F44 是机制缺陷已修、但当前盘面没有现成触发的资产** —— 与 `R38-F6` 那次「31 份 deform 报告 0 份带非导出修改器」同性质。标记位就位后，撞限会显式喊，而不是继续静默。

**回归**：新文件 `tests/test_geo_readout.py` **14 项**（F44 六项 / F48 四项 / F49 四项），**手写 GLB** 不依赖真树、不开 Blender。`test_regression` 105 项不动，selftest **40 → 41/41**，toollint 0 红（工具索引 207 → 208，`test_geo_readout` 已挂 `016`），docslint 0 问题，`glb_uv_overlap_peek --selftest` 9 例仍全绿。

### 4.16 已落地：第十九批（退出码语义 + 进程内缓存泄漏，2026-12-04）

两条都在「读数通道」上：一条让**调用方分不清哪类失败**，一条让**同进程第二轮读到上一轮的世界**。第三条是本批顺带撞出来的。

| 条目 | 病根（实测） | 改法 |
|---|---|---|
| `R38-F39` `run.py texture` | 「用法错误」与「结构硬伤」同为 rc=1。实测三种用法错误全部 rc=1：默认路径 `.` → `不是 GLB: .（Permission denied）`；`texture nope.glb`；`texture README.md`（探针 `SystemExit`）—— 与 `NON_POT` 的 rc=1 在 CI 里不可区分 | 三档：**0** 通过（含纯提示档）/ **1** 结构硬伤（`NO_IMAGE`/`EXTERNAL_IMG`/`NON_POT`）/ **2** 用法错误。用法错误走 stderr，前缀统一「用法错误：」并给一条正确用法样例；探针的 `SystemExit` 被捕获后转 2（不是件坏了） |
| `R38-F40` `_load_sha_manifest` | 缓存判据只有 `if _SHA_MANIFEST is not None: return`，**永不失效**；`scan_tree` 只清 `_LISTING`。同进程第二次 status（`run.py status` 接 `brief`、循环里反复扫）会拿第一次的清单判 `stale_baseline=manifest` 分支 | 缓存键改为 `(清单绝对路径, mtime_ns, size)` —— **跟数据源走**；读不到时不写缓存（旧实现把「读不到 ⇒ `{}`」也永久缓存了，清单后出现永远读不到）；`scan_tree` 开头一并置 `None` |
| `R42-F4` `PBR_SLOTS` normal 槽（顺带发现） | 路径写的是 `normalMap`（自家早期写法），glTF 2.0 规范键是 `normalTexture` → 带法线贴图的件被报「假缺失」。实测百可花 / 静羽各 3 张图（baseColor+metalRough+normal），材质顶层确有 `normalTexture`，probe 仍报 `slot_missing.normal = 1`；8 件交付里 **2 件**带此键 | `slot_path` 支持候选路径列表，normal 用 `[["normalTexture"], ["normalMap"]]`（规范名优先、旧名兼容）；`_slot_at` 两种形式都吃 |

**F40 的影响面（如实记，比 claim 初判窄）**：`_check_file_staleness` 优先比 `asset.json` 的冻结指纹，sha 清单只在**无冻结指纹**的槽参与判据；doctor 又是 status 在前、`backup_manifest` 在 subprocess 在后，单趟不触发。真正的触发路径是**同进程多次 status/brief**。但这仍是缺陷：修完之后「缓存一律按数据源失效」，就不再需要靠调用顺序躲它。

**F40 的反证（旧代码下三条断言全红）**：清单改写后仍返回旧 sha / 清单稍后创建读不到 / `scan_tree` 后哨兵缓存还在。真实树同进程跑两趟 `scan_tree`：12 资产结果一致，缓存按需重建 **310 条**。

**F39 的三档实测**：`texture <目录>` / `<不存在>` / `<非 .glb>` → **2**（stderr 打用法错误）；合成 `64×48` PNG（非 2 幂）→ **1** 且判词 `NON_POT`；合成 `128×128` + 五槽齐全 → **0** 且判词 `OK`。三种结局的取值集合必须等于 `{0, 1, 2}` —— 这就是 F39 的全部要求，由 `test_cli_json` 直接断言。

**R42-F4 是怎么被撞出来的**：改 F39 必须真跑 `texture`，第一次拿真实件跑就看到「3 张图却报 2 个槽缺失」。修后百可花/静羽 `slot_missing.normal` **1 → 0**，`emissive`/`occlusion` 仍如实报缺（这两件确实没有）。主判词不受影响（`PBR_INCOMPLETE` 只看 baseColor/metalRough），所以这条从没被闸门抓到 —— 又是一次「读数字段说错了但判词对，所以没人发现」。

**回归**：`test_regression` 105 → **109**（`TestBatch19StatusCache` +4），`test_cli_json` 14 → **28**（texture 三档 11 项 + normal 槽键名 3 项），selftest **41/41**，toollint 0 红，docslint 0 问题，doctor 仍只卡 status 的 4 条既有 `DELIVERABLE_MISSING` 红（两个独角兽交付字节不在盘）。

### 4.17 已落地：第二十批（动画两条通道的「默认值 / 盲取」，2026-12-04）

两条同族：**参数默认写死、失败被吞**，于是错得没有声音——一条把侧视图当正面交出去，一条把空动作写进动画库。

| 条目 | 病根（实测） | 改法 |
|---|---|---|
| `R38-F56` `anim_render.setup_camera` | 正面轴默认硬编码 `+Y`（`axis = o.get('axis', 'Y')`），脸朝 ±X 的资产不带 `--axis` 直接跑 → 相机在 +Y 侧，**从侧方拍「正面」且不报错**。对照 `pose_render` / `shot_turnaround` 早已走 `detect_facing` | 抽 `facing.resolve_front`（`--axis` 覆盖 → 脚趾骨判据 → 交付基准 +Y 回退，回退带原因）与 `front_cam_offset` / `front_ortho_width` 纯函数；布光从「跟着 front」走（原先 key/fill 写死在 ±Y，±X 件等于侧光）；打印 `CAM front=… source=… loc=…` |
| `R38-F62` `animlib_extract` | 盲取 `act.slots[0]` 且 `except Exception: pass` → 多 slot 源（骨架 + 相机 / 别的骨架）可能抢到别人的 slot | 改走 `riglib.bind_action`（`OB`+骨架名精确匹配）；匹配不到 `SKIP_SLOT` 跳过；全骨恒等 `CLIP_EMPTY` **不写盘**；clip 记 `slot` 出处；退出码统一「0=至少抽出一条 / 2=没产出」 |

**F56 实机实测（Blender 5.2，合成夹具：脚踝→脚趾指向 +X、肩宽在 Y=2.0）**

| 跑法 | 相机位置 | `ortho_scale` | 后果 |
|---|---|---|---|
| 旧版默认 | `(0, 6)` | 1.800 | 从 +Y 侧拍 +X 朝向的件 = **侧视图当正面**；1.8 还会裁掉 2.0 的肩宽 |
| 旧版 `--axis X` | `(6, 0)` | 1.800 | 只有人记得加参数才对 |
| 新版默认 | `(6, 0)` | **2.400** | 自动判到 `rig(+X via DEF-toe.L)` |
| 新版 `--axis Y` | `(0, 6)` | 1.800 | 显式覆盖仍优先（判据是默认值，不是最终裁决） |
| 新版 `--face back` | `(-6, 0)` | 2.400 | 背视同理 |

端到端另跑一次真渲（`--action Idle --frames 1 --size 64`）：打印 `CAM front=(1.0, 0.0) source=rig(+X via DEF-toe.L)`，PNG 正常落盘。

**F62 端到端实测（多动作源：相机动画 + 骨架动画，导出 GLB 再抽）**

| 版本 | 输出 |
|---|---|
| 旧版 | `CLIP CamSwing 10 帧 0/3 骨有动 → CamSwing.json`（`bones={}`、`bones_moved=0`），**rc=0，无任何报错**；这份空 clip 装到骨架上会「装成功但一动不动」 |
| 新版 | `CLIP_EMPTY CamSwing：3 骨全恒等（slot=OBCam），未写盘` + `WARN 部分 clip 未产出`；只写 `Idle.json`（`slot=OBRig`） |

**顺带撞出的第三个病根（同批修）**：Blender 5.2 里 **slot 绑错时 `frame_set` 不重算骨架** —— 骨停在上一条动作最后一帧的姿势上。实测：盲取相机 slot 后读 `Spine` 得 `(0.924,0,0,0.383)`（上一动作第 10 帧的值），而不是 rest。也就是说「绑错 slot」的最坏后果不是空 clip（一眼能看出），而是**冻结的旧姿态**——逐帧都有数、全是假的。修法：每换一条动作先 `clear_pose(arm, keep_mode=True)`，绑错就读成恒等，交给 `CLIP_EMPTY` 拦。

**F62 非回归（旧 clip 逐值对比）**：用新版重抽三个真实源（丛雨 FBX / 芳乃 FBX / 莲 GLB），与库里的 `angry_01` / `afraid` / `agree` 逐值比：骨数 23/23 全同，**最大分量差 0.0**；新记 `slot` 出处 = `OBSlot`（FBX）/ `OBArmature`（GLB）。7 个动画源实测全是 1 slot（FBX 的 slot 名是 `OBSlot`、`target_id=None` —— 正是 `bind_action` 单 slot 兜底要保住的历史路径）。

**回归**：新增 `tests/test_anim_readout.py` **18 项**（F56 十 / F62 八，含结构钉「不许再出现 `o.get("axis","Y")` / `act.slots[0]`」）；selftest **41 → 42/42**；toollint 0 红（索引 208 → 209）；docslint 0 问题。`test_regression` 109 项不动。

### 4.18 已落地：第二十一批（同一行两套阈值 + 对照缓存漏维度，2026-12-04）

这批两条都在查看器上，共同点是**两套真值并存、界面自己不会喊**：一条把不同来源的阈值混在同一行里上色，
一条把不同服装的参考图混进同一个缓存键。两条都能让页面「看着正常」。

| 条目 | 病根（实测） | 改法 |
|---|---|---|
| `R38-F32` | `sevCss(mm)` 闭包读**模块级** `gate`（`= D.gate_mm \|\| a.gate_mm \|\| 9`，即当前加载的那份 json），而动作页的 `anim` 来自指针 `asset.json`、倍数列早已按 `agate = a.gate_mm \|\| gate` 算（R13-F4 只切了倍数）。同一行于是出现「2.3× 按指针件、颜色按 json」。更宽的一面在数据源页：那里列的是**跨资产/旧线**读数，却统一用**当前资产**的 gate 上色 | 档位本体外提 `util.sevHex(mm, g)`（**gate 显式入参**），`app.js` 的 `sevCss(mm, g = gate)` 只留「默认取本页 gate」；动作页传 `agate`、动作页读数卡与数据源卡传 `m.gate_mm \|\| …`。后端 `defect_meta` 补出 `gate_mm`（老件缺省 `None`，不编 9 冒充真值） |
| `R38-F31` | 对照闸缓存键 `dir + '\|' + obj` 漏 outfit，而 `/api/compare-shots` 的 `views` 是**按 outfit 解析**的（`<资产>/<服装>/参考图/views/`）。先看「和服」再切「校服」→ 命中旧缓存、连请求都不发，白模是新的、参考图是上一套衣服的 | 键补 `\|outfit`；后端把三档回退（显式 outfit → 路径首段 → 资产根）从 HTTP 处理器抽成 `_compare_views()`，让这段不必真跑 blender 就能测 |

**F32 实测（真数据，不只是"看着对"）**

- 27 份 defect 读数**全部**带 `gate_mm`；跨资产上色实测 **2 例档位翻转**（同一份读数，两套阈值给出两种色）：
  当前「鞍马小春」(gate 10.51) 看「朝武芳乃/`animdefect_fangnai*.json`」`sev_max=20.74mm`
  —— 按读数自身 `9.01` = **1 档**（20.74 ≥ 18.02），按当前资产 `10.51` = **0 档**（20.74 < 21.02）。
  这一格原本画成「安全色」，而它其实已经 2.3× 自身阈值。
- CDP 实测（headless Edge，`?asset=…` 真页面）：

| 位置 | 修前 | 修后 |
|---|---|---|
| 数据源卡 · 芳乃 animdefect 20.74mm | `rgb(255,210,63)` = 0 档 | **`rgb(255,140,66)` = 1 档** ✓ |
| 动作页 · 芳乃 `angry_01_retarget`（先把 D 换成小春读数，`gate=10.51`） | 2.3× 配 0 档色 | **2.3× 配 1 档色**（`gate` 仍是 10.51，错的是那个「谁当阈值」的决定） |

**F31 实测（后端解析，假目录单测）**：五条路径全钉住 —— 显式 outfit 优先 / 显式与路径首段冲突时认显式 /
未传 outfit 退路径首段 / outfit 目录不存在退首段 / 顶层源目录（智能网格）退资产根；且「服装层命中即停」，
不会把主立绘混进同服装对照。

**顺带堵掉的一个"假覆盖"**：`js/match.test.mjs` 自 2026-12-02 就在仓里（锁 `matchAssetDefect` 的四条复现路径），
但**没有任何命令会跑它**——只靠人记得敲的测试等于没有测试。本轮新增 `doctor/viewer_js_tests`（node 直跑
`defect_viewer/js/*.test.mjs`，本机无 node 时 SKIP），已有 2 个测试件 / **31 项断言**进闸。

**回归**：新增 `js/sev.test.mjs` **21 项**（档位半开区间 / 非数值降级 / 换 gate 必换档 / 色值来自 `STOPS`）；
`tests/test_regression.py` 新增两个类 **13 项**（色阶调用点与缓存键的结构钉 6 + `_compare_views` 五条路径 + `defect_meta.gate_mm` 两条）；
selftest **42/42**；`doctor` 新增 `viewer_js_tests` 项；toollint 0 红、docslint 0 问题、`table` 0 过期。
负向验证：把 HEAD 版 `app.js` 拿来跑这 5 条结构钉，**5/5 全部为假**（说明测试不是空转）；往 `js/` 塞一个必失败的
`.test.mjs`，`viewer_js_tests` 立刻 rc=1，删掉即 0。

### 4.19 已落地：第二十二批（搬迁账与盘面分家：账预填了，文件没搬，2026-12-04）

`R42-F2` 挂起时记的是「`碧蓝航线-独角兽` 的 refs 有 3 处指向不存在文件，不代填值」。查下去发现
**不是「该填什么值」的问题，是三种状态（账 / refs / 盘）各说各话**：

| 层 | 状态 |
|---|---|
| `files.archived`（搬迁账） | 旧路径 → 新路径，记的是「已搬」 |
| `refs` | 已按**新**位置写好 |
| 盘 | 文件还在**旧**位置 |

账共 126 条，**106 条真执行了**（其余 6 个资产 100% 完成），只有 20 条没执行、且全集中在两个「独角兽」。
所以不是「账是纯计划、没人执行」，是**搬迁在这两个资产上中断**。

**中断原因（逐条查目标父目录）**

| 原因 | 条数 | 明细 |
|---|---|---|
| 目标父目录 `选稿池/独角兽-官方立绘/` 从未创建 | **15** | 换装1-10 + 改造 + 誓约 + 默认立绘 |
| 父目录存在，第二批未启动 | 5 | 换装8 归位、正/后视图改名、碧蓝 2 个生成源 |

反证：战舰少女-独角兽的 4 个生成源里，账只记了 3 个——`生成源（tripo3d-h3.1）` **漏记**。
工具是「先 move 后记账」，绝不会产生这种账；这批账是**手工预填的目标态**，搬到一半停了，账留在原地。

**为什么这么久没被发现**：75 条 refs 里只有 3 条指向失效文件，且全都落在同一个资产；
另外 17 条账的旧位置没有任何 refs 引用，静默分家。页面顶部只报「失效 3 处」。

**改法（refs 一个字没改）**

- 补搬 **21 项**（账内 20 + 账外漏记的 `tripo3d-h3.1` 1 项）：新建 `选稿池/独角兽-官方立绘/` 收 13 张换装，
  换装8 → `幸福乐章/参考图/权威源立绘/`，正/后视图 → `三视图输入源/front.jpg|back.jpg`，
  5 个生成源目录归到服装层（碧蓝 → `幸福乐章/`，战舰 → `常服/`）。
- 搬空的 `碧蓝航线-独角兽/参考图/` 整棵删除（0 文件，`rmdir` 而非递归删）。
- 给战舰独角兽补一条账，账从 17 → 18 条，与盘面一致。

**搬迁本身暴露的第二个 bug**：`_compare_views` 写死 `{role}.png`，而独角兽的三视图是 **`.jpg`**
（全仓 83 张里只有这 3 张是 jpg）——搬到位也解析不出来，对照视图**静默返回空**。
「搬完了但看不见」比「没搬」更难发现。改为扩展名列表 `(.png, .jpg, .jpeg, .webp)`，
png 优先以保持存量结果不变；`refimgs` 侧本来就是「按角色词识别 + 任意扩展名」，这次与之对齐。

**实测（不是看代码猜）**

| 检查 | 修前 | 修后 |
|---|---|---|
| `/api/refimgs` 的 `stale` | 碧蓝 3 / 战舰 0 | **0 / 0** |
| `refs` 失效条数（75 条全量） | 3 | **0** |
| `_compare_views`（碧蓝/幸福乐章） | `[]`（一张都解析不出） | **front.jpg / left.jpg / back.jpg** |
| 静态文件可达（新位置 4 条） | — | 全部 **200**（含 `选稿池/` 与 `.jpg` 三视图） |
| `ref_audit` | 跑错根时 9 硬 / 2 软（假红，见下） | 正确根 **硬 0 / 软 15**（「13 张换装图未登记」随搬迁消失） |

`ref_audit` 那个 9 要说明：跑 `tools/asset/ref_audit.py .` 会把 `rigcheck-assets` 本身当资产、
把 12 个资产目录当「服装层」，于是每个都报「服装层没有 参考图/」。**换正确根后一条硬问题都没有**，
这是调用方式造成的假红，不是搬迁修掉的——别把假红记成搬迁的功劳。

**加闸门防复发**：新增 `doctor/archived_plan`——逐条判账，只报「旧在 · 新缺」一种
（都在 = 复制未清可容忍；都缺 = 件真丢，另有 `DELIVERABLE_MISSING` 管）。当前 **136 条账 / 未执行 0**。
负向验证：往战舰独角兽植入一条假账，立即 rc=1 并打印资产名 + 两个路径，还原即 rc=0。

**回归**：`test_regression` 新增 2 项（jpg 三视图能解析 / 同槽位 png 优先）；
selftest **43/43**；doctor 新增 `archived_plan` 项；toollint 0 红、docslint 0 问题、`table` 0 过期。
doctor 仍剩 `status` 一个红 = 那 4 条 `DELIVERABLE_MISSING`（两个独角兽的交付字节丢失，本轮未动）。

### 4.20 已落地：第二十三批（真值表退役：尺子量错了东西，2026-12-04）

`R42-F3` 的症结不是「测试红了要修代码」，是**测试拿错了尺子**。实测两件事，都指向退役：

**一、真树段 60 格大半崩，文件却退 0。** 服装层化后 5 个策略只 `iterdir` 资产根找 `生成源*`：

| 策略 | 真树 12 件得分 | 典型崩 |
|---|---|---|
| S1 rglob 全收 | 4/12 | 丛雨/茉子/芳乃/独角兽 ×2 = 0（服装层内），芦花/静羽 = 7 |
| S2 限深≤2 | 5/12 | 同上 5 件 0 |
| S3 只认选项目录 | 5/12 | 芦花 5≠4、静羽 5≠1 |
| **S4 排除 _split（生产现役）** | **4/12** | 莲 ✓、其余同上 |
| S5 排除分件名 | 4/12 | 与 S1 同 |

R38-F78 加的护栏只认「**全 0** ⇒ 退 1」，而实际是「4/12 崩」——护栏不触发，`rc=0`，
selftest 照打 ✓。**护栏挡住了一种假绿形态，挡住了「全 0」，挡不住「大部分崩」。**

**二、真值表与生产是两个口径。** `GROUND_TRUTH` 数「整模变体数」（丛雨 4），生产
`obj_count` 数「输入侧 obj 总数」（丛雨 19）。服装层化 + 多生成线并存后没有一条通用判据
能同时成立（八件对不上，明细见台账）。留着只会长期常红 —— 红了没人看 = 又回到零覆盖。

**三、退役前先验「替代品够不够硬」。** 合成 fixture 里的 S4 是**副本实现**。把它和生产
`status_scan._mesh_files` 在同样的树上对跑：

| case | S4 副本 | 生产 `_mesh_files` | |
|---|---|---|---|
| A 规范 v1..v4 / B 扁平 / C 莲式 / D 高精度 / E 中文分件 / F 撞 token | 4/4/1/3/1/1 | 4/4/1/3/1/1 | 一致 |
| **G 服装层各带生成源** | **0** | **2** | 分叉 |
| **H 服装层内 _split** | **0** | **1** | 分叉 |

副本在 docs/713 B 方案进生产后**没跟进**——即真树段之外，连合成段也测不到服装层这段生产逻辑。
（边界补测：`.work` / `绑定成品` / `参考图` / 多层嵌套 / 大写扩展名 5 项均一致，分叉只在服装层。）

**改法**

- 删 `GROUND_TRUTH`（12 件真值表）、`_src_dirs`、`run()` 真树段、S1/S2/S3/S5 四个策略副本。
- 判据绑生产：直接调 `status_scan._mesh_files(a, ".obj")`（R38-F68 同手法，副本必漂）。
- 合成 case 6 → **8**（新增 G 服装层各带生成源、H 服装层内 `_split`）。
- 断言从「个数相等」升级为「**命中文件集合**相等」：个数对但收错文件（`_split/arms` 换成
  `_split/face`）也能抓到。
- 新增 `--selfcheck`：首个 case 真值故意 +1，期望 `rc=1` —— 判定恒真就会被它抓住。

**负向验证（把生产换成三种历史退步实现，看是否必红）**

| 注入的实现 | rc | 崩 case |
|---|---|---|
| 旧·只扫一层（R18 前，8 件 obj_count=0 的成因） | **1** | 8/8 |
| 旧·rglob 不排 `_split`（莲 7≠1 的成因） | **1** | 4/8 |
| 旧·不认服装层（docs/713 前） | **1** | 2/8（正是 G/H） |
| 生产·现役 | 0 | 0/8 |

对比退役前：同样的「不认服装层」退步，旧真树段给 4/12 但 `rc=0`、selftest ✓。
**退役后这份测试第一次具备「生产退步必红」的判别力。**

`test_regression` 的两条元测试随之换掉：`all_zero_is_red`（依赖删掉的 `GROUND_TRUTH`，
已 AttributeError）与 `missing_assets_exit_2`（退役后靠 argparse 拒绝未知 `--root` 侥幸退 2，
测的东西已不存在）→ 换成 `binds_production_mesh_files`（源码里必须是生产函数、不许有副本；
判据用**代码形态** `GROUND_TRUTH = {` 而非裸词，因为 docstring 交代退役理由必然提到它）与
`selfcheck_is_red`。

**口径本身仍未裁**：逐服装层 / 逐资产求和 / 只认标准选项目录三种互斥，台账 R42-F3 仍挂起。
本文件退役后不再声称「整模变体数」这一语义，只声称「生产的输入侧 obj 发现口径符合 8 种结构事实」。

**回归**：selftest **43/43**（test_variant_scan 摘要改为 `8/8 case 全过（口径 = status_scan._mesh_files，无副本）`）；
`test_regression` **124 项 OK**；toollint 0 红、docslint 0 问题 / 12 提醒、`table` 0 过期、
doctor 仅剩 `status` 的 4 条既有 `DELIVERABLE_MISSING`（两个独角兽，本轮未动）。

### 4.21 已落地：第二十四批（obj_count 口径拍板：逐服装层各算，2026-12-04）

`R42-F5` 定了：**计数单位是服装层，不是资产**。`R42-F3` 退役真值表时把这笔账留下了，理由是
「`obj_count` 全仓 0 处业务消费方」——但正因为没人消费，才需要先定语义，否则谁哪天拿去展示
都会拿错一个数。

**改法（发现层单源）**

`_mesh_files` 原来自己遍历；现在抽出 `_mesh_files_by_outfit(d, ext) -> {服装名 or None: [路径]}`，
`_mesh_files` 变成它的 flatten。**不能写第二份发现逻辑**——§4.20 刚验过副本的结局：策略副本
在服装层 case 上给 0、生产给 2，真树段还照打 ✓。同一个遍历出两个数，迟早在服装层上分家。

status 里新增 `obj_by_outfit: [{name, obj_count}]`（`name=None` = 无服装归属的顶层件），
`obj_count` 保留为**合计（诊断量）**。`test_regression` 加两条断言：分组逐项相等 + 分组之和 == 合计。

**实测（12 资产，不是抽样）**

| 检查 | 结果 |
|---|---|
| 分组之和 == `obj_count` | **12/12 自洽** |
| 多组（服装层化完成） | **3 件**：丛雨 6/4/5/4=19、茉子 7/5/6/4=22、芳乃 7/6/11=24 |
| 单组（未服装层化，全落顶层） | 9 件：芦花 7、静羽 7、莲 2、战舰独角兽 6、碧蓝独角兽 5、蕾娜/小春/所长 1/1/1、百可花 2 |

对账：丛雨那组 `6/4/5/4` 与 §4.2 里 `R38-F78` 的构成分析（和服 `4+贴图1+混元1` / 居家服 4 /
校服 `4+智能UV1` / 神刀服 4）**逐格吻合**——说明当年那张「为什么对不上」的表现在可以直接
当新口径的验收表用，只是结论从「尺子坏了」变成「尺子该这么读」。

**口径暴露出来的结构债（诚实读数，不是 bug）**：芦花有 `和服/参考图/` 但两个生成源在**资产根**，
于是 7 件全落 `name=None`。静羽（`魔法少女/参考图/`）、莲（`常服/参考图/`）同形。
「逐服装层各算」的价值就在这里——合计 7 看不出「这资产其实还没做服装层化」，
分组一眼就看出来了。要不要给这些资产补服装层化是另一件事（先例：docs/713 B 方案），本轮不动。

**可读性**：`run.py status` 在分组 >1 时展开成 `obj×19（和服6/居家服4/校服5/神刀服4）`，
单组时仍只印合计（单组时合计已说明一切，展开是噪音）。

**回归**：selftest **43/43**；`test_regression` **124 项 OK**（其中服装层用例 +2 断言：
分组逐项 + 自洽）；toollint 0 红、docslint 0 问题、`table` 0 过期；doctor 仍只剩那 4 条既有红。

### 4.22 已落地：第二十五批（R38 剩余三条：外部骨架、补号撞车、备份清单范围，2026-12-04）

R38 挂起的最后三条工具项。三条都是「不崩、不报，只是把错的当成对的」形态。

**R38-F7 · 骨名映射只认自家命名**

Mixamo / 3ds Max Biped 是外部骨架的主流规范，`family_of` 却只认本项目与 Rigify/Tripo 的写法：

| 骨 | Mixamo 名 | 旧判 | 现在 |
|---|---|---|---|
| 上臂 | `LeftArm` | None | upperarm |
| 大腿 | `LeftUpLeg` | None | thigh |
| 小腿 | `LeftLeg` | None | calf |
| 上臂 | `Bip01 L Arm` | None | upperarm |

三族全空 ⇒ CORE 硬判 FAIL。实测整副 Mixamo 骨架（承重正常）：**HEAD 判据 3 条 `EMPTY_CHAIN` ⇒ SUSPECT；
现役 0 条 ⇒ OK**。这不是普通假红——`LeftUpLeg` 恰是承重最大的那根腿骨，却被断言「这条链不会动」。

修法有个坑必须写下来：**不能把裸 `"arm"` 加进 `FAMILIES` 的 upperarm keys**。FAMILIES 是「先命中
先归」且 upperarm 排在 forearm 之前，裸子串会把 `forearm`/`lowerarm` 整族吃进上臂族——那是比原缺陷
更坏的错分。故按**结尾**认，并显式排除 `fore`/`lower`/`upper`；`upleg` 必须先于 `leg` 判（否则被
`leg` 结尾吃掉）。`test_bare_arm_alias_does_not_swallow_forearm` 专门钉这条。

claim 里第二处（`_suffix` 只认带分隔符后缀 → Spine1/Spine2 归属偏移）**已不成立**：R38-F59 已改为
`re.search(r"(\d+)$")`。实测 `mixamorig:Spine1/2` 正常进 spine，头颈无偏移。原条目按旧代码写的，
这一半算已被 F59 提前修掉。

**存量零行为差（逐件验，不是抽样）**：18 个 GLB 用 HEAD/现役两版判据各跑一遍，`records` 逐条
JSON 完全相同，只有 `rule_deps.rig_families` 版本号从 `2026-12-03b` → `2026-12-04`（改判据必须 bump）。

**R38-F21 · 补号撞显式 -vN / zip 同名成员覆盖**

| 形态 | 旧行为 | 现在 |
|---|---|---|
| `甲.zip`（无号）+ `乙-v1.zip` 同批 | 两个都拿 **v1** → 写同一个 `v1_part.json`，后者覆盖前者 | 甲拿 **v2**（最小未占用号） |
| zip 里 `a/x.obj` + `b/x.obj` | 映射键都叫 `x.obj`，后者覆盖 → 只落 `重名-v1_2.obj` 一件 | **报错**并列出两个成员路径 |
| zip 里 `a/t.png` + `b/t.png` | 一份覆盖一份 | 加 `_2` 后缀，两份内容各自保住 |

第二条为什么报错而不是改名：一个包里两条同名主网格，静默改名会**凭空多算一个变体**（变体数直接
进下游体检与选稿）。AUX 撞名是打包噪音，丢了才是丢数据——所以两条处置不同。

负向验证：HEAD 版跑这 4 条测试 **3 红**（日志里同时打出 `甲-v1`/`乙-v1` 与只有一个 `重名-v1_2.obj`）。

**R38-F30 · 备份清单范围与目的相反**

清单的用途是给**要备份的字节**留底，旧实现却把第三方依赖与账仓产物一起哈希：
**310 → 304 行**（`upstream/` 5 行 + `reports/gen/fangnai_fbx44.glb` 1 行）。

- `upstream/` 是第三方随仓库带的依赖（docs/735 许可要点），多数无再分发授权，重下即可；
- `reports/` 有两处：`_rigcheck/reports/`（现行账仓，REPO_MAP:29）与主仓根 `reports/`（六仓分治前
  的历史残留，盘上还有 4.9MB 读数）。两处的 glb 都是派生物。

**差集自检**（原先完全没有）：旧清单有、本轮没有的件逐条报出。分两档——按本轮规则被排除的
（`[规则排除]`）不算丢件，否则首次按新口径跑就一片红；真丢件（`[丢件]`）才 `rc=1`。
没有这一步，件静默消失与「清单本来就没它」长得一模一样。

实测首跑：`delta = +0 -6（规则排除 -6）`，rc=0；再跑 `-0`（幂等）。

**回归**：`test_regression` **134 项 OK**（+3 F7 用例、+4 F21 用例、+3 F30 用例）；selftest 43/43；
toollint 0 红；doctor 的 `backup_manifest` 项照常（count 304 / 1.76 GB）。

### 4.23 已收口：R38-F0 元结论（闸门覆盖度，2026-12-04）

F0 不是代码缺陷，是「52/78 条逃出六闸门」的统计结论。它挂了一整天，因为「元结论」没有可落地
的修法——但它的**可执行部分**是那张 10 条候选规则表，那张表可以逐条对账：

| 候选 | 现状 | 落在哪 |
|---|---|---|
| R3 闸门值来源守卫 | ✅ 已落地 | 规则 10/11（`flag_spec_mirror`、`uv_code_tables`）+ `uv_threshold_mirror` |
| R4 退出码契约 | ✅ 已落地 | 规则 18（`exit_code_contract`）+ 规则 19（`test_exit_code`） |
| R5 裸异常守卫 | ✅ 已落地 | 规则 20（`dead_fallback`，AST：`a[0] or b[0]` / `.get(k,{})` 后直接下标） |
| R6 口径单源对拍 | ✅ 已落地 | 规则 15（`render_common_mirror`）+ `three_cache_freshness` + `outfit_source_alignment` |
| R7 路径守卫 | ✅ 已落地 | 规则 13（`readout_abs_paths`）+ 规则 23（`asset_ptr_canonical`） |
| R8 读数新鲜度 | ✅ 已落地 | 规则 16（`readout_fingerprints`：src_sha + rev 双键） |
| R9 并发原子写 | ✅ 已落地 | 规则 22（`atomic_tmp_unique`） |
| R10 排序稳定性 | ⚠️ 用测试钉，不做 lint | R38-F59 实现 + `test_suffix_without_separator_is_order_independent` 等 3 条 |
| R1 单位量纲守卫 | ❌ 判定不做 | 见下 |
| R2 量纲×阈值一致性 | ❌ 判定不做 | 见下 |

**R1/R2 为什么不做**：全仓米→mm 换算点只有 2 处（`pose_edge_by_obj` 的 `d` 与 `jump`），已修且有
golden。写 lint 只能查「这里有没有 ×1000」，而错的恰恰是「该不该 ×1000」——那是业务语义，
AST 判不出来。硬写会产出一条只在特定写法上生效、看着像闸门其实零判别力的规则（R23 那类
「形式对、判据空」的规则正是这么来的）。

**R10 为什么用测试而不是 lint**：排序稳定性是行为属性（打乱输入顺序结果要一致），
lint 只能查「后缀正则长什么样」；测试直接跑两种输入顺序比结果，比 lint 强。

**关于「52 条」这个数**：它是 2026-12-03 的快照，此后新增 8 条检查（规则 18-23 + 三条镜像/新鲜度），
实际覆盖已高于当时。不重算的理由是：逐条重判 78 条在当前闸门下的状态，主观成分大于信息量，
而**每条新规则都配了合成负例**（规则本身有没有判别力已经被单独验证过）——这比一个会过期的
百分比更结实。

## 五、A 级 9 条的独立复核结果（2026-12-03 二轮）

把危害最高的 9 条（A 级假绿档）交给独立复核者重判，**9 条全部裁定「证实」，无一条证伪**。
其中 3 条的数字要订正、2 条要补强——**这本身就是「不能采信 agent 数字」的证据**：

| ID | 裁定 | 订正 / 补强 |
|---|---|---|
| F33 | 证实 | 行号 608 → **623**（按符号名 `if p.returncode >= 2` 重定位） |
| F34 | 证实 | 触发面只有「直接给 `.glb` 路径」；给目录会走 `check_stage`，不受影响 |
| F63 | 证实 | 「20/20」是快照，当前 HEAD 报 **24/24**；结论只依赖「失败读数与 ✓ 同屏」 |
| F64 | 证实 | 三层假绿链：报告不在盘 + 0 覆盖判 PASS + rc=0 |
| F23 | 证实（**潜伏**） | 全仓 **0 处**带空格行内块 ⇒ 机制成立但**未活跃**；触发条件 = 有人写成带空格形 |
| F11 | 证实（**更强**） | 不是「只自陈其一」，而是**任何**自陈措辞豁免**同行全部**指针（不点名/点名别的/点名另一个，三种都豁免） |
| F24 | 证实 | 根因在 `infrastructure/docs/docs_lint.py:496` 整行兜底，不看集合词挂在哪个名字的括号里 |
| F9 | 证实 | 键数按**真实调用形态** = **6 键**（复核报 7 键是复现形态不对，详见下） |
| F12 | 证实 | 只在「≥2 primitive 且其一缺 JOINTS_0/WEIGHTS_0」时触发；真件是单 primitive 故不红 |

### 5.1 F9 这条值得单说：**两个 agent 都算错了，而且错的方向相反**

- **保全名单依赖 `--out` 已存在**：`tools/asset/manifest.py:595-599` 的 `old_doc` 是从 `args.out` 读旧文件的。
  ⇒ `--out` 指向**新**文件名时 `old_doc={}` ⇒ 保全名单整个失效（那是「新建 asset.json」，不是「重导」）。
- **deliver 的真实形态是 `--out` 覆盖已存在的 asset.json**。按该形态复验（真件拷到临时目录，不碰仓库 `asset.json`）：
  丢 **6 键** = `archived` / `sha_stamped` / `stage` / `vrm` / `vrm_mb` / `vrm_sha`，`sha_src` `stamped`→`freeze`，
  **`primary_outfit` 保住**（走 `tools/asset/manifest.py:659` 三段回退的第二段）。
- ⇒ **主代理的「6 键」是对的，复核的「7 键」是复现形态不对**；但复核的**行号定位与根因分析全部有效**。
  **教训：复现形态不对时，结论数出来的键数也不对——先验形态再验数字。**

## 六、待复核 2 条（不标已复核的原因写在台账里）

| ID | 为什么待复核 |
|---|---|
| R38-F62 | `animlib_extract` 的 `action_slot` 赋值在 `try/except: pass` 里 ⇒ 静默跳过，需 Blender 复现 |
| R38-F68 | 当前无漂移故不标已复核（要等夹具漂移才显形） |

**复核方法逐条写在台账 claim 的「【复核方法】」段**，可直接复制粘贴跑。

## 七、给下一轮的挑法

`run.py critique .` 提示：**分类表里从未被锐评覆盖过的域 = `绑定` / `动作` / `贴图`**。
本轮 78 条几乎全在「工具 / 流程」域 ⇒ **下一轮优先挑这三个空域**，别在工具域里继续加条数。

## 八、本文的纪律位

- **锐评只读**：本轮**未改任何交付件、未改 `asset.json`**（AGENTS 明文）。
- **每条都自己复算过**：子代理报的数字**一律不采信**，逐条重跑复现后才入账。
- **数值类结论不直接采信**：涉及形变的部分回 `blender -b` 复核（本轮因此排除了几条无法回验的条目）。
- **子代理快照不是事实**：报告里的「文件:行号」是写作时快照，动手前按符号名 grep 重定位
  （本轮实测：F33 行号 608→623、F63 「20/20」→「24/24」——**快照漂了但结论没漂**，这才是正常情况）。
- **复现形态要先验，再验数字**：F9 复核报「7 键」、我初稿写「6 键」，两边都对了一半——
  差异全在「`--out` 指向新文件（新建）还是已存在的 asset.json（重导）」。
  **形态错了，键数必然错**；先确认形态，再比数字。
- **独立复核的价值不在于「推翻」，在于「标出哪条需要改写」**：9 条全证实，但 3 条要改数字、2 条要补根因——
  没有这一轮，台账里就留着「20/20」「6 键」这种**当时对、现在错**的表述。
- **并发写盘**：本轮遵守 AGENTS 的「每轮最多同时排 3 个写入 agent」；台账写入一律走
  `infrastructure/reports/critique_log.py --add-finding`（唯一入口），不手改 JSON。
