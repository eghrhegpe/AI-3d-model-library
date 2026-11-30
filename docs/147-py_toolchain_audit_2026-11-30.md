# 147 — Python 工具链多子代理质量审计（2026-11-30）

**范围**：`_rigcheck/` 全部 Python 工具（131 文件 / 2.4 万行），四个只读子代理分片：
① 编排层 `run.py` ② 服务链 `viewer_serve`/`status_scan`/校验器 ③ Blender 探针链 `riglib` 系 ④ 台账文档链 `manifest`/`docgen`/`critique_log` 系。
**方法**：与 `160`（前端审计）同规格——子代理各回传 ≤5 条 + `文件:行` 证据，主代理复核全部 P1 决定性段；
数值类结论不直接采信，实施前实跑复核。
**总评**：工具链**分发性无回潮**（143 六类缺陷未复发，`run.py` 全程 `Path` + `ensure_utf8_stdio`）、
**gate 口径主链一致**（`rigcheck_util.gate_mm` 唯一实现，`probe_deform`/`anim_probe` 同源）；
风险集中在**三条口径漏网探针**、**deliver 式护栏没铺满**、**160 遗留项回潮**。

## 一、发现台账（按片）

### 片① 编排层 `run.py`

| 级 | 发现 | 证据 |
|---|---|---|
| P1 | `cmd_gate` 无 R21-F4 护栏：不删旧报告、不查 rc≥2——本轮崩溃时旧 `gate.json` 顶替本轮，文件缺失则裸 `FileNotFoundError`（违背「2=子步骤崩溃」约定）。`cmd_deliver` 同场景四段护栏俱全，唯独独立 `gate` 没铺到 | `run.py:396-403` vs `424-437/473-476/497-500/513-516` |
| P2 | `audit`/`where` 子探针崩溃（rc≥2）只打一行「注意」仍 `return 0`——静默吞错样本 | `run.py:323-325,539-551` |
| P2 | `doctor` 只捕 `SystemExit`，`cmd_status` 的 `os.replace`/docgen/toollint 抛 `ValueError/OSError` 即整条崩、汇总丢失——提交前门禁在最需要时消失 | `run.py:1202-1207,293` |
| P2 | 子进程拼装 ~13 处绕过 `run()` 执行器：py 族 5 处 + blender 族 4 处 + 逐字护栏 4 段 → 可抽 `run_py`/`run_blender`/`_crash` 三执行器 | `run.py:399,432,520-524,687-690,1245 / 330,494,511,645 / 434,473,497,513` |
| P3 | 退出码语义重载：`brief` 用 2 表「无匹配」、`overlay --all` 出错仍 0（与 `--check` 过期 1 不一口径） | `run.py:587,594,796 vs 750` |

### 片② 服务链

| 级 | 发现 | 证据 |
|---|---|---|
| P1 | 目录名黑名单**4 份逐字拷贝**（`_partmap`/`_uvreports`/`obj-three`/`render-variant`）+ 与 `_path_component_ok` 白名单两套判据并存——160 P8 报过后回潮，行号还漂了（954→962） | `viewer_serve.py:513,572,735,962 vs 111-122` |
| P2 | `viewer_a11y_check.py` 全文不读 `contract.json`，硬编码 6 个裸 DOM id（`c`/`drawer`/`rail` 等）——契约之外第二个真源，app.js 换 testid 风格即静默测错；160 P9 报 8 处现状仍全在（a11y_check 6 + contract_check `edgePanel` + home_shot `gasset`） | `viewer_a11y_check.py:200/210/213/226/244/254/260/279`、`viewer_contract_check.py:194`、`home_shot.py:98-99` |
| P2 | `status_scan` 每资产 `.obj` 整树 walk 两遍（`_has_mesh_dirs` + `_mesh_files`）+ `.glb` 第三遍——`_has_mesh_dirs` 可复用已收的 `objs`；`/api/status` 每 60s 触发一次 | `status_scan.py:493-494,505,178-199` |
| P2 | `/api/partmap` 全 reports glob + 逐份 `json.load` 后按 adir 过滤；`_status_asset` 每次调用重读整份 status.json（无 60s 缓存对照） | `viewer_serve.py:553-566,396-401` |
| P3 | `/api/defect` 产物 JSON 损坏/缺失仍回 200+`ok:false`（HTTP 契约 200=成功，前端不查 ok 即漏）；160 P10 复核：animdefect 30 分钟 `_run(cmd,1800)` 同步阻塞仍无进度心跳，**未修** | `viewer_serve.py:1042,1077,1028,55-71` |

### 片③ 探针链

| 级 | 发现 | 证据 |
|---|---|---|
| P1 | `worst_edges.py` **绕开 riglib**：`next()` 自挑骨架/网格、不中和双重形变、阈值硬编码 9mm（真 gate = 身高×0.9%，1.6m 角色 ≈14.4mm，旧 9mm 连量级都不对）、只量单个 >1000 顶点网格。仍被 `run.py audit` 调用 = 活跃工具，口径偏差污染审计数字 | `worst_edges.py:25-26,68,76` vs `probe_deform.py:271-294`、`riglib.py:13-36` |
| P1 | `anim_rot_probe.py` 裸挂 `animation_data.action = act` 不绑 slot（Blender 4.4+ 分 slot，`riglib.bind_action` 注释明言裸挂 = 「换了动作、画面没换」）+ 自挑骨架（Metarig 过滤）+ 模块级执行无 `main()`；它是 `attribute_deform` 的数据源，错会传导 | `anim_rot_probe.py:16-17,36-39`、`riglib.py:123-130`、`attribute_deform.py:10` |
| P2 | `edge_lengths`/`clear_pose` 在 riglib 与 probe_deform 各一份（riglib docstring 自述「5 处已收敛」但 probe_deform 留逐字副本），`defect_export` 系从 probe_deform import——单一样板二次分流 | `riglib.py:91-99,54`；`probe_deform.py:170-172,94-97`；`defect_export.py:38`、`anim_defect_export.py:37` |
| P2 | 「NLA 按 track 名静音 + 挂动作」~20 行在 anim_probe/bone_dump/anim_rot_probe 三处逐字复写（track 名不存对象的教训曾致全静音假 0.00mm，任何口径改动要三处同步） | `anim_probe.py:64-86`；`bone_dump.py:84-101`；`anim_rot_probe.py:28-40` |
| P3 | mm 换算 `*1000.0`（Blender 单位=米假设）散落 ≥7 处；`glb_gate.gate(edge_mm=0.0)` 是死参数（声明不生效，留「可传阈值」假象） | `glb_gate.py:50`；`probe_deform.py:187`、`anim_probe.py:108`、`worst_edges.py:65`、`defect_export.py:219`、`anim_defect_export.py:169`、`frame_worst.py:50` |

### 片④ 台账文档链

| 级 | 发现 | 证据 |
|---|---|---|
| P1 | `manifest.py` 重跑**只保全 refs/known_limits，不保全 checks**：`doc` 每次全新重建，checks 仅从本次传入的 flag 组装——AGENTS 推荐的事后「`--gate` 单独固化」若只传一个 flag，其余探测段**静默消失**且无必需字段护栏、`status_scan` 不红。known_limits 坑已由 `merge_limits` 修好，checks 没有同等级守卫 | `manifest.py:210-216,237,275,282,326` |
| P2 | UV 岛数三套实现（`uv_peek` round4 纯 Python / `flowcheck` round4 走 Blender / `glb_uv_peek` round5+世界坐标），「口径对齐」只有口头约定；`uv_coverage` 同名不同义——`flowcheck` 定义「带 vt 面占比」、`uv_peek` 定义「UV bbox 面积」，跨工具对不上 | `uv_peek.py:24,116`；`flowcheck.py:48,57`；`glb_uv_peek.py:36` |
| P2 | 锐评台账写入非原子 + 读-改-写竞态：`save()` 整体覆写无 tmp+rename 无锁，`add_round/add_finding` 全走 load→改→save；doctor 校验与并发 `--add-finding` 交叉可写坏 JSON（唯一存放处 + 机器强制的定位撑不住） | `critique_log.py:138-141,356,408` |
| P3 | 台账写路径弱于查路径：`add_finding` 不验证据存在性（只对「已复核」强制非空），非法条目可入库、只等下次 `check` 才红——违背 R8-F4「枚举校验在写之前」 | `critique_log.py:237-240,381-382` |
| P3 | 工具计数「`_` 开头=临时」切分在 docgen 与 toollint 各写一遍、016 计数块与 toollint 清单无交叉校验；docs↔脚本引用由 docs_lint 与 toollint 双向扫——同一契约三个扫描器，改口径要同步三处 | `docgen.py:166-167`；`toollint.py:56,118`；`docs_lint.py:22,97` |

## 二、优化项排序（跨片合并，下一轮按级挑）

**A 档（正确性，P1，必做；每项带回归口径）**

1. `worst_edges` 改走 `riglib.pick_armature`/`mesh_children` + `rigcheck_util.gate_mm`（片③F1）——回归：任一资产 `run.py audit` 前后对比 gate_mm 与超线边数
2. `anim_rot_probe` 换 `riglib.pick_armature` + `bind_action`、补 `main()` 入口（片③F2）——回归：任一资产四元数峰值读数改前改后对照
3. `cmd_gate` 接 R21-F4 护栏（删旧报告 + rc≥2/缺失 → return 2）（片①F1）——回归：删 gate.json 后跑 `gate` 应退出码 2 而非 traceback
4. `manifest.py` checks 节保全：old_doc 合并 `checks`（或至少 `--gate` 单传不洗 probe/anim 段），与 known_limits 同等级守卫（片④F1）——回归：`manifest.py --gate` 单跑一次，checks.deform_probe/anim_probe 须留存
5. 目录名黑名单 4 拷贝收敛到 `_path_component_ok` 单源，非法目录改回 400（片②F1）——回归：serve 冒烟 + 非法 adir 实测 400

**B 档（P2 去重/性能，一轮一项）**：抽公共执行器 `run_py`/`run_blender`/`_crash`（片①F4，连带消片①F2）> NLA 编排提进 riglib（片③F4）> a11y_check 读 contract.json a11y 段消第二真源（片②F2）> `status_scan._has_mesh_dirs` 复用 objs（片②F3）> UV 岛数收敛 `uv_peek` + 统一 `uv_coverage` 语义（片④F2）> doctor 捕 `Exception` + audit/where rc 传播（片①F3/F2）> critique 台账原子写（片④F3）> `edge_lengths`/`clear_pose` 收敛 riglib、defect_export 改 import 源（片③F3）> partmap 收窄 + status.json 缓存（片②F4）。

**C 档（P3 顺手）**：退出码语义收敛（brief「无匹配」改专用码、overlay --all 传 rc）；defect 失败回 500、animdefect 加进度心跳；删 `glb_gate.edge_mm` 死参；mm 换算封装 `rigcheck_util.to_mm`；critique 写端验证据存在性；计数/引用扫描器口径收敛。

## 三、现状复核与不修清单

- **160 遗留**：P8（黑名单 4 处）**回潮**（行号漂了）；P9（8 处裸 DOM id）**仍在**（a11y_check 6 + contract_check 1 + home_shot 1）；P10（animdefect 心跳）**未修**。
- **156 假绿灯**：B 类残余 = `/api/defect` 200+`ok:false`（非静默但契约不一）；其余高危项无回潮。
- **不修**：`worst_edges` 的 9mm 旧阈值不是「修数字」能救的——整脚本口径都不对（单网格、不中和双重形变），直接按 A1 重写口径，不做局部补丁；`anim_rot_probe` 模块级执行是 blender `--python` 惯例，只补 `main()` 不改执行模型。

## 四、R147 实施记录（A 档 5 项全落地，2026-11-30 当天）

工具仓 5 提交（已 push `8825def..1c5cd50`）：

| 项 | commit | 回归实测 |
|---|---|---|
| A1 worst_edges 口径对齐 | `ec6da9f` | 丛雨 ARP 成品 c_traj X+15°：60,272 边 >gate 42 条（0.07%），pick_armature 自动选中、gate 按实际身高（1.0m→9.0mm）、BONE_NOT_FOUND 守卫生效 |
| A2 anim_rot_probe 换 riglib | `1c5cd50` | 丛雨 animated：idle 峰值 24.9° / walk 33.0°（非零），slot 归属生效；调用口径改自传 `<blend> <out.json>`（run.py 无编排调用方，attribute_deform 只吃 JSON schema 未变） |
| A3 cmd_gate 护栏 | `f1505fa` | 正常路径 8 FAIL rc=1 不变；不可写 `--out` 实测 rc=2 不 traceback、旧 gate.json 先删 |
| A4 manifest checks 保全 | `ea7f8c4` | 旧 asset.json 只传 `--gate` 固化：deform_probe/anim_probe 段留存、glb_gate 段刷新 |
| A5 目录名校验单源 | （viewer_serve.py，与 A3 同批工作区） | 4 处黑名单拷贝清零；`_asset_dir_ok` 7 边界单测全绿（空/分隔符/`..`/保留前缀/通配符）；py_compile 过 |

**doctor 红项（均为既有，非本轮引入）**：toollint 未收编 5 工具（dimension_check/parts_tab_check/uv_hot_check/vmode_check/vtabs_config_check——兄弟会话 viewer 线产物）；本轮 5 文件全部已挂 016。

**A2 接口变更备注**：anim_rot_probe 的命令行口径从「`-b x.blend --python … -- out.json`」改为自传 blend 路径
（与 glb_probe 同款）；全仓 grep 无编排调用方，破坏面为零。
