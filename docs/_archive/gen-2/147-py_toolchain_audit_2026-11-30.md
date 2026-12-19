# 147 — Python 工具链多子代理质量审计（2026-11-30）

> 一句话：**Python 工具链多子代理审计**（编排/服务/探针/台账四片）：P1×5（worst_edges 绕 riglib 硬编码 9mm、anim_rot_probe 裸挂 action 不绑 slot、`gate` 无崩溃护栏、`manifest` 重跑洗 `checks` 节、目录名黑名单 4 拷贝回潮）+ 160 遗留 P8/P9/P10 现状复核；优化项 A/B/C 三档排序
> 服役：证据
> 来源：子代理审计 ×4 + 主代理复核 P1 证据
> 状态：11-30

> **哈希失效注（2026-12-02 实测）**：本文引用的工具仓提交 `8825def` / `1c5cd50` / `ec6da9f` / `f1505fa` / `ea7f8c4` 经 `git -C _rigcheck cat-file -t` 全部不可解析（2026-11-30 那次工具仓历史重写所致，处置同 `docs/151` 对 `197ceac` 的说明）。改动**内容仍在 HEAD 可验**——按文件名/函数名 grep 现版源码即可；哈希只记当时顺序，别当可追的出处。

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
| P1 | 目录名黑名单**4 份逐字拷贝**（`_partmap`/`_uvreports`/`obj-three`/`render-variant`）+ 与 `_path_component_ok` 白名单两套判据并存——160 P8 报过后回潮，行号还漂了（954→962） | `viewer/viewer_serve.py:513,572,735,962 vs 111-122` |
| P2 | `viewer/viewer_a11y_check.py` 全文不读 `contract.json`，硬编码 6 个裸 DOM id（`c`/`drawer`/`rail` 等）——契约之外第二个真源，app.js 换 testid 风格即静默测错；160 P9 报 8 处现状仍全在（a11y_check 6 + contract_check `edgePanel` + home_shot `gasset`） | `viewer/viewer_a11y_check.py:200/210/213/226/244/254/260/279`、`viewer/viewer_contract_check.py:194`、`tools/viewer/home_shot.py:98-99` |
| P2 | `status_scan` 每资产 `.obj` 整树 walk 两遍（`_has_mesh_dirs` + `_mesh_files`）+ `.glb` 第三遍——`_has_mesh_dirs` 可复用已收的 `objs`；`/api/status` 每 60s 触发一次 | `infrastructure/registry/status_scan.py:493-494,505,178-199` |
| P2 | `/api/partmap` 全 reports glob + 逐份 `json.load` 后按 adir 过滤；`_status_asset` 每次调用重读整份 status.json（无 60s 缓存对照） | `viewer/viewer_serve.py:553-566,396-401` |
| P3 | `/api/defect` 产物 JSON 损坏/缺失仍回 200+`ok:false`（HTTP 契约 200=成功，前端不查 ok 即漏）；160 P10 复核：animdefect 30 分钟 `_run(cmd,1800)` 同步阻塞仍无进度心跳，**未修** | `viewer/viewer_serve.py:1042,1077,1028,55-71` |

### 片③ 探针链

| 级 | 发现 | 证据 |
|---|---|---|
| P1 | `worst_edges.py` **绕开 riglib**：`next()` 自挑骨架/网格、不中和双重形变、阈值硬编码 9mm（真 gate = 身高×0.9%，1.6m 角色 ≈14.4mm，旧 9mm 连量级都不对）、只量单个 >1000 顶点网格。仍被 `run.py audit` 调用 = 活跃工具，口径偏差污染审计数字 | `worst_edges.py:25-26,68,76` vs `probe_deform.py:271-294`、`riglib.py:13-36` |
| P1 | `anim/anim_rot_probe.py` 裸挂 `animation_data.action = act` 不绑 slot（Blender 4.4+ 分 slot，`riglib.bind_action` 注释明言裸挂 = 「换了动作、画面没换」）+ 自挑骨架（Metarig 过滤）+ 模块级执行无 `main()`；它是 `attribute_deform` 的数据源，错会传导 | `anim/anim_rot_probe.py:16-17,36-39`、`riglib.py:123-130`、`attribute_deform.py:10` |
| P2 | `edge_lengths`/`clear_pose` 在 riglib 与 probe_deform 各一份（riglib docstring 自述「5 处已收敛」但 probe_deform 留逐字副本），`defect_export` 系从 probe_deform import——单一样板二次分流。**已收口（2026-12-01 B9+B10）**：顶点采样/`edge_lengths`/`clear_pose` 三者唯一实现落 riglib，两份 exporter 不再经 probe_deform 转用；`clear_pose` 的**默认值保留**（合成姿态探针要靠它），改的是存盘方一律显式 `keep_mode=True`，并由 toollint 规则 8 硬检 | `riglib.py:91-99,54`；`probe_deform.py:170-172,94-97`；`defect/defect_export.py:38`、`anim/anim_defect_export.py:37` |
| P2 | 「NLA 按 track 名静音 + 挂动作」~20 行在 anim_probe/bone_dump/anim_rot_probe 三处逐字复写（track 名不存对象的教训曾致全静音假 0.00mm，任何口径改动要三处同步） | `anim/anim_probe.py:64-86`；`legacy/bone_dump.py:84-101`；`anim/anim_rot_probe.py:28-40` |
| P3 | mm 换算 `*1000.0`（Blender 单位=米假设）散落 ≥7 处；`glb_gate.gate(edge_mm=0.0)` 是死参数（声明不生效，留「可传阈值」假象） | `glb/glb_gate.py:50`；`probe_deform.py:187`、`anim/anim_probe.py:108`、`worst_edges.py:65`、`defect/defect_export.py:219`、`anim/anim_defect_export.py:169`、`frame_worst.py:50` |

### 片④ 台账文档链

| 级 | 发现 | 证据 |
|---|---|---|
| P1 | `tools/asset/manifest.py` 重跑**只保全 refs/known_limits，不保全 checks**：`doc` 每次全新重建，checks 仅从本次传入的 flag 组装——AGENTS 推荐的事后「`--gate` 单独固化」若只传一个 flag，其余探测段**静默消失**且无必需字段护栏、`status_scan` 不红。known_limits 坑已由 `merge_limits` 修好，checks 没有同等级守卫 | `tools/asset/manifest.py:210-216,237,275,282,326` |
| P2 | UV 岛数三套实现（`uv_peek` round4 纯 Python / `flowcheck` round4 走 Blender / `glb_uv_peek` round5+世界坐标），「口径对齐」只有口头约定；`uv_coverage` 同名不同义——`flowcheck` 定义「带 vt 面占比」、`uv_peek` 定义「UV bbox 面积」，跨工具对不上 | `uv/uv_peek.py:24,116`；`tools/gate/flowcheck.py:48,57`；`glb/glb_uv_peek.py:36` |
| P2 | 锐评台账写入非原子 + 读-改-写竞态：`save()` 整体覆写无 tmp+rename 无锁，`add_round/add_finding` 全走 load→改→save；doctor 校验与并发 `--add-finding` 交叉可写坏 JSON（唯一存放处 + 机器强制的定位撑不住） | `infrastructure/reports/critique_log.py:138-141,356,408` |
| P3 | 台账写路径弱于查路径：`add_finding` 不验证据存在性（只对「已复核」强制非空），非法条目可入库、只等下次 `check` 才红——违背 R8-F4「枚举校验在写之前」 | `infrastructure/reports/critique_log.py:237-240,381-382` |
| P3 | 工具计数「`_` 开头=临时」切分在 docgen 与 toollint 各写一遍、016 计数块与 toollint 清单无交叉校验；docs↔脚本引用由 docs_lint 与 toollint 双向扫——同一契约三个扫描器，改口径要同步三处 | `infrastructure/docs/docgen.py:166-167`；`toollint.py:56,118`；`infrastructure/docs/docs_lint.py:22,97` |

## 二、优化项排序（跨片合并，下一轮按级挑）

**A 档（正确性，P1，必做；每项带回归口径）**

1. `worst_edges` 改走 `riglib.pick_armature`/`mesh_children` + `rigcheck_util.gate_mm`（片③F1）——回归：任一资产 `run.py audit` 前后对比 gate_mm 与超线边数
2. `anim_rot_probe` 换 `riglib.pick_armature` + `bind_action`、补 `main()` 入口（片③F2）——回归：任一资产四元数峰值读数改前改后对照
3. `cmd_gate` 接 R21-F4 护栏（删旧报告 + rc≥2/缺失 → return 2）（片①F1）——回归：删 gate.json 后跑 `gate` 应退出码 2 而非 traceback
4. `tools/asset/manifest.py` checks 节保全：old_doc 合并 `checks`（或至少 `--gate` 单传不洗 probe/anim 段），与 known_limits 同等级守卫（片④F1）——回归：`tools/asset/manifest.py --gate` 单跑一次，checks.deform_probe/anim_probe 须留存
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
| A5 目录名校验单源 | （viewer/viewer_serve.py，与 A3 同批工作区） | 4 处黑名单拷贝清零；`_asset_dir_ok` 7 边界单测全绿（空/分隔符/`..`/保留前缀/通配符）；py_compile 过 |

**doctor 红项（均为既有，非本轮引入）**：toollint 未收编 5 工具（dimension_check/parts_tab_check/uv_hot_check/vmode_check/vtabs_config_check——兄弟会话 viewer 线产物）；本轮 5 文件全部已挂 016。

**A2 接口变更备注**：anim_rot_probe 的命令行口径从「`-b x.blend --python … -- out.json`」改为自传 blend 路径
（与 glb_probe 同款）；全仓 grep 无编排调用方，破坏面为零。

## 五、B 档实施记录

- **B1 公共执行器（工具仓 `a35b899`，2026-12-01）**：`run.py` 抽 `run_py`/`run_blender`/`_crash` 三执行器，
  9 处子进程拼装样板 + deliver 4 段逐字护栏收敛；`in_blender` 薄委托签名不变；
  audit/where 不再吞子探针崩溃（rc 0→如实传播；Blender 打不开坏文件自身只退 1，rc=2 判据靠
  `_crash` 报告缺失补——既有口径边界）。回归：gate rc=1 语义不变、where 链路读数与 A1 一致。
- **B 档余项待排**：NLA 编排提 riglib（片③F4）> a11y_check 读 contract.json（片②F2）>
  status_scan 复用 objs（片②F3）> UV 岛数收敛（片④F2）> doctor 捕 Exception（片①F3）> 其余 P2/P3。
- **B2 NLA 编排提 riglib（工具仓 `6d1ac41`，2026-12-01）**：`nla_action_map`/`solo_action` 公共化，
  anim_probe/anim_rot_probe/bone_dump 三处逐字复写收敛；bone_dump 旧版漏「非 NLA 全静音」自动补上。
  回归：anim_rot_probe 丛雨 24.9°/33.0° 与改前逐字一致、anim_probe idle 0.89mm/walk 8.33mm。
- **B3/B4/B5/B6 批量落地（工具仓 `a67e865`/`e833d96`，2026-12-01）**：
  B3 contract.json 新增 `dom_ids` 段（id→testid 唯一清单），a11y_check 14 处裸 id、contract_check/home_shot 各 1 处收拢——a11y 运行时 14/14 绿；第二真源消除。
  B4 status_scan `_has_mesh_dirs(files=)` 复用件清单，每资产 .obj 整树 walk 3→2 遍；12/12 资产 model_dirs 值与旧口径逐字一致。
  B5 flowcheck 数岛改吃 `uv_peek.parse_uv`+`uv_island_count`（免 Blender、30 行内联 bpy 删除）；8256 面测试件岛数 903 vs 旧 Blender 算法 902（±1，round 边界精度内）；uv_peek 的 bbox 面积键改名 `uv_bbox_area`（与 flowcheck「带 vt 面占比」不再同名不同义），旧键留一版兼容。
  B6 doctor 单体检抛非 SystemExit 异常不断整条（except Exception 兜底进 failed）；全量回归正常汇总。
- **B7 viewer 前端三处去重（工具仓 `8dc202b`，2026-12-01）**：`app.js` 的局部 `stemOfPath` → `js/util.js:stemOf`
  （本文件已 16 处在用、739 行就是同一写法）、`BAND_NAME` → `js/configs.js:BAND5`、
  `bandLabel` 与变体页 `BAND` 两份逐字阈值函数合并，且改由 `BAND_EDGES` 派生（阈值不再手抄）。
  实测：分带标签 0→1 逐千分位 4001 点 + 16 边界例与旧式全等；契约 13/13、a11y 14/14、`node --check` 过、doctor 三项 viewer 全绿。
- **B8 样板收敛（工具仓 `513eb0b`）**：`argv_after_ddash` 8 份 + 紧凑 JSON 落盘 4 处（defect_export /
  anim_defect_export / obj_three / viewer_serve）→ `rigcheck_util.argv_after_ddash` 与 `write_json`
  （默认 `.tmp`+`os.replace`，obj-three 缓存写入顺带拿到原子性）；两处失去用途的 `import json` 删。
  `add_island_bones.components` 与 `rigcheck_util.components` 返回口径不同（inv+counts vs 稠密 id），不算逐字重复，
  当时留到后轮——**已由 B13 并入唯一实现**。
- **B9 采样与拼接跨文件合并（工具仓 `97de73c`）**：`riglib.sample_world(objs, dg, want_edges)` 立为
  唯一「evaluated mesh → 世界坐标」实现，`depsgraph_bbox` / `probe_deform.evaluate_positions` /
  `seam_slip.world_verts` 三处同款循环收敛到它；拼接 + Z-up→Y-up 从两份 exporter 各 20 行降为
  `rigcheck_util.stitch` + `to_gltf` 一条。顺带删掉 `evaluate_positions` 返回值里的 mesh 死载荷
  （`to_mesh_clear()` 之后就是空壳，8 处解包全写成 `_m`）。
  回归（基线 = 本轮改动前的 HEAD 快照，`blender -b` 新旧对照）：seam_slip 11 键（PAIRS 22,818 /
  SLIP_POSES 368-438）、defect_export 27 键、anim_defect_export 23 键（poses=208）、probe_deform 23 键、
  glb_probe 23 键、obj_three 26 键（6,732 顶点 / 40,344 面 / 5 件）**全部 0 差异**；
  `depsgraph_bbox` 与 `world_verts` 逐位对照 delta = 0.0，dtype 与顶点数（27,957）一致。
- **B7–B9 的「性能」断言要降级**：两条提速实测**量不出收益**——`dominant_bone` 双扫描消除后
  33,218 顶点件 5.06/5.17s vs 改后 4.90/5.79s；骨轴快照提到循环外后 108MB 件 57.66→57.63s。
  当前规模的真大头是 KD 逐点插入与 Blender 冷启，不是这几处 Python 循环；这批改动的价值是消冗余、不是提速。
- **B10 clear_pose 分叉收口 + 存盘件防呆（工具仓 `8521415`，2026-12-01）**：先摆实测口径——
  **8 件交付 .blend 里 7 件全骨架 pose 骨是 QUATERNION**（501/501、410/410，丛雨 500 XYZ+1），
  四元数动画通道 **136~320 条**、`rotation_euler` 通道 **0 条**（`blender -b` 逐件数出来的）。
  所以「把默认改成 keep_mode=True」是**错的方向**：形变探针正是靠强设 XYZ 才写得进合成姿态，默认一改全表归 0。
  病灶在**存盘方**——`add_island_bones`/`fix_weights` 从不写 euler/quaternion（grep 各 0 处），
  却带默认值清姿态再 `save_as_mainfile`，等于把活键改成死的（正是 `fix_anim_modes.py` 记的案发路径）。
  落地三件：① 这两个调用点显式 `keep_mode=True`；② `probe_deform` 自带的 `clear_pose` 副本删除、
  与 `edge_lengths` 一并改从 riglib import，两份 exporter 不再经 probe_deform 转用（§一 片③ P2 就此收口）；
  ③ **toollint 规则 8（硬失败）**：同文件既有 `save_as_mainfile` 又有未显式 `keep_mode=True` 的
  `clear_pose` 调用即报——用 ast 判调用，docstring 里提一句不算（`fix_anim_modes.py:13` 便是这种假阳性）。
  防呆自检：注入「默认值 + 显式 False」→ 报 2 处、合规那处不报；清干净后全仓 0。
  回归：probe_deform 23 键 / defect_export 27 键 / anim_defect_export 23 键 / seam_slip 11 键
  与改前 HEAD 读数 0 差异；keep_mode 语义单测（True 留 QUATERNION 且 `matrix_basis`=identity、默认设 XYZ）过；
  `run.py doctor` ✅ 全绿。
- **B11 分带刻度归一（工具仓 `5829be8`，2026-12-01）**：viewer 里并存两套身高带刻度，先量影响面再决定——
  盘上 37 份 parts 读数共 2,780 件，`floor(y*5)` 均分与 `.20/.45/.70/.85` 非均分对 **726 件（26.1%）**给出不同带名，
  其中 49 件还是「跨带长壳」预警件。哪把尺是正解看数据产出方：`part_peek.band_label`（非均分）、
  `tools/part/obj_three.py:90` 逐件带索引（决定分色着色，同口径）、`BAND_EDGES`/`bandSpan` 判据（同口径）、
  分件表 `bandLabel`（同口径）——五处对一处，只有 app.js 拾取提示与 UV 热点两处用均分。
  故归一方向是**改两处异类**（含 `MX_BANDS` 由 `BAND_EDGES+BAND5` 派生，消掉第四份手抄表），
  不是重定义口径：`y_band` 数值与 167-2 判据计数一字未动。
  等价性机器证明：`bandLabel`(BAND_EDGES 派生) vs `part_peek.band_label` 逐件比对 2,780 件 **0 处不同**；
  `MX_BANDS` 派生值与原手抄字面量 JSON 全等；带阈值式 0→1 逐千分位 4001 点全等。
- **B12 viewer 取数收敛 + ESM 语法闸（工具仓 `f1b8406`/`a1b08f1`，2026-12-01）**：
  `js/cache.js` 新增 `cachedJson(表,键,url)` 作为值缓存唯一取法，收掉 app.js 六处内联
  （refimgs / partjson×4 / objthree）；`partmap`、`uv` 两张表**故意保持存 Promise**（并发渲染要去重同一请求，
  且页头 `hdrAge` 读它们），已在 helper 注释写明别顺手统一。objthree 一路从「fetch 失败让 Promise.all 整体 reject」
  变成给 null——`makeQuadScene` 本就有空场景分支（app.js:2851），一个坏 JSON 不再拖垮整块四视图。
  **本轮真踩的坑值得单独记**：helper 最初命名 `loadJson`，与 `app.js:55` 顶层 `async function loadJson(url)`
  撞成 ES module 顶层重复绑定 → 模块实例化中断、五页全空、界面无报错，`tab_insights_check` 从 5/5 掉到 0/5；
  而当时跑的 `node --check app.js` **是通过的**（CommonJS 目标不报此错）。
  落地：① 改名 `cachedJson`；② `doctor` 新增 `viewer_js_syntax` 步骤，把 JS 源复制成 `.mjs` 再 check（不碰工作区），
  无 node 则 [SKIP]；③ AGENTS 那条「顶层声明顺序」硬规矩补上这第二种坏法与闸门名。
  闸门自检：临时塞一个顶层重名的 js 文件 → 报 7 源/失败 1 rc=1；删掉 → 6/0 rc=0。
  运行时全绿（临时起 `run.py serve --port 9000`，跑完即停）：`tab_insights` 5/5、契约全通过、a11y 14/14、
  `parts_tab_check`/`vtabs_config_check`/`vmode_check`/`uv_hot_check` 四条 PASS。
  **顺带查明这四条此前为何报「未就绪」**：它们只假定 9000 端口已有人监听、自己不起 serve
  （`tab_insights_check` 会 `Popen run.py serve --port`），起服务后四条全绿——属工具自身的使用前提没写清，非页面坏。
- **B13 `components` 第二份实现并入唯一实现（工具仓 `6e0f767`，2026-12-01）**：
  `add_island_bones` 自带的那份并查集返回 `(inv, counts)`、`rigcheck_util.components` 返回 `(ids, n_blocks)`，
  调用方只按「标签→计数」消费，故补一行 `np.bincount` 即可复用唯一实现。等价性两层实测：
  纯 Python 侧对 3 份真实网格（32,132 / 32,070 / 34,950 顶点，852 / 775 / 929 孤岛）
  按首次出现规范化重编号后 **old==new 全等**；`blender -b` 里对 unicorn 件（27,957 顶点 / 73,450 边）跑 `--dry-run`，
  `COMPONENTS` 与 `ISLANDS(>=200)` 两行输出与自带实现**逐字相同**（连标签编号都一致）。
  顺带一条既有事实：`reports/part/*_three.json` 里存的 `components` 是**焊后**口径（`component_count` 42），
  用同文件 `edges` 自算得 **焊前** 852 块——两者不同基，不是实现漂移（AGENTS「未绑件先焊」那条的另一面）。
- **B14 性能两轮的台账位（证据不抄在这里，见 `docs/188`/`docs/189`）**：工具仓
  `35219f1`/`6082025`/`aa09a3b`（第一轮：成品 sha256 整树并发预哈希、`/api/status` 立绘双扫合一、viewer 空转渲染环）
  + `45b63bf`/`0702c0a`/`cf83765`（第二轮：目录清单缓存、`_META_CACHE` 启动预热、`bone_dump` 世界坐标口径）。
  与本节相关的三条口径事实：**`scan_tree` 的第一名是 `Path.is_dir()`（2,663 次=134ms）而不是哈希或正则**——
  `_is_asset_dir` 问 9 个标记名要把同一目录 iterdir 18 遍；**`/api/datasources` 的冷读 749ms 恰好落在首屏第一次请求**；
  **`_META_CACHE`/`_DS_PATTERNS` 现在由接口与预热线程共用一份常量**（patterns 抄两处 = 漏的那条永远不热）。
  一次**已回滚的失败实验**（哈希池与文档正则重叠，真实入口慢 110–150ms）与它给出的方法学更正记在 `docs/189` §四，
  并已升格成 AGENTS 硬规矩「性能/口径改动先取基线，基线从 HEAD 来」。
- **本轮验证方法学的一条更正（值得抄进习惯）**：做「新旧实现读数对照」用 `git archive HEAD | tar -x -C 临时目录`
  是干净的（不碰工作区）；**中途试过一次就地替换 `defect_viewer/app.js` 再还原**（存副本 + sha256 核对，还原成功），
  但同工作区有并行会话在写，替换窗口内若有人改同一文件就会被静默吃掉——不该做。
  前端 A/B 其实零落盘就能判：`git show HEAD:path` 直接喂给 `.mjs` 目标的 `node --check`（见 B12 的 `viewer_js_syntax`）。
  **同族第二种错法（2026-12-01 实测，`docs/189` §四）**：在同一个进程里只调换几个内部调用的先后做 A/B——
  它漏掉入口的其余环节、又偷偷换了别的环节顺序，给出的结论可以是**反号**的
  （重叠哈希池与正则「省 135ms」，真实 `scan_tree` 实测「慢 110–150ms」）。
  性能类对照的最低标准定为：**整入口 + 每次新进程 + 双向排程交替 + HEAD 源码 exec 当基线**（全程不动工作区）。
- **不修清单（2026-12-01 复核补，归 §三）**：`anim_probe_glb` 只剩 `glb/glb_probe.py:8-11` 与 `toollint.py` 的
  溯源注释（能力已并入 `glb_probe --probe anim`），不是悬挂引用；`status_consistency.py` 在
  `infrastructure/reports/critique_log.py:267` 是**防伪守卫**（专门拦「把计划当完成」），删了等于拆自己的防线；
  `clear_pose` 的**默认值不改**（合成姿态探针靠它，改默认 = 全表读数归 0），
  但 probe_deform 那份副本已由 B10 删除、存盘方改显式 `keep_mode=True` 并上 toollint 规则 8 硬检；
  另两条曾被误判：`defect_export`/`anim_defect_export` **不是孤儿**（`viewer/viewer_serve.py:1006/1041` 就是
  `/api/defect` 的起进程处）；`bandLabel`(.20/.45/.70/.85) 与旧 `floor(y*5)` 两种刻度并存**已由 B11 归一**
  （改的是两处异类，`y_band` 数值与判据未动）；`paintStamp` 的 `slice(5,19)` 吃 ISO 串而 `when()` 吃 epoch 秒，不是同语义重复。
