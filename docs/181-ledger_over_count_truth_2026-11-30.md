# 181 — 台账「超线边」是子集和：交付链同族审计与固化（2026-11-30）

> 一句话：**台账「超线边」是子集和，8 件实测低报 3.6~16 倍**：口径链三处各砍一刀（`probe_deform` 砍 15 → `manifest` 砍 5 → `status_scan` 求和）把「最坏 5 姿态之和」标成了总数（显示 51,293 / 真值 348,964，6.8×）。修法三层：`over_total` 全量真值 + 出处两键、`deform_summary` 三字段并存标口径、界面降级可见。**认探针报告只能认 `worst[:3]` 轮次指纹**（`armature`/`gate_mm`/`poses_run` 跨资产跨轮次会撞），按文件名找报告首版把 45,751 / 84,677 两个错轮次值写进了交付件；另两条：盘上旧 `*_anim.json` 重固化会把 R21-F2 幻影动作名写回交付件（故走外科 `--backfill-over`）、`files.glb.stale=copy_only` 早已有闸别再提新闸
> 服役：证据
> 来源：`manifest --backfill-over` 8/8 + `.work/probe_home_over.py` 5/5 + 回归 14/14 / 契约 13/13 / a11y 14/14
> 状态：11-30
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

> **更名注记（2026-12-01）**：本文记录的「居家服」后更名为「私服」。文中路径、文件名与命令为当时事实，未改写；磁盘目录与 `asset.json` 现统一为 `私服/`，检索请用新名（见 `docs/714` §六）。

**缘起**：`docs/166` 修了形变页把导出样本当超线总数；本轮按 AGENTS「先查已撞的墙」把同一问法
拿到**交付链**上问一遍：首页/台账那个「超线边」到底是什么数。

**结论：它是最坏 5 个姿态的超线边之和，不是全量。8 件实测低报 3.6~16 倍。**

---

## 一、口径链（三处各砍一刀，最后求和）

```
probe_deform.py:389   worst = sorted(all_poses, key=gt_edge)[:15]     ← 砍 15
manifest.py:300       "worst": probe["worst"][:5]                     ← 再砍 5
status_scan.py:578    over = Σ worst[].gt_edge                        ← 拿砍完的求和
app.js:1258/1812      「超线边 N」                                     ← 首页大数 + 台账卡
```

每条姿态自己的 `gt_edge` 是**截断前真值**（`probe_deform.py:191` 在 gate 比较后直接 `.sum()`），
坏在最后一行：把「最坏 5 个姿态之和」标成了「超线边」。AGENTS 要求「峰值 mm 与超线边数成对读」，
成对的两个数里，边数这一半是残缺的。

## 二、实测（`all_poses[].gt_edge` 全量求和 vs 台账显示）

| 资产 | 台账显示 | 真值 Σ | 低报 | 同轮源报告 |
|---|---|---|---|---|
| 常陆茉子 | 6,625 | **105,733** | **16.0×** | `matsuri_tripo_deform.json`（另有 `probe_frame_matsuri_tripo.json` 同轮同值） |
| 鞍马小春 | 20,293 | **86,552** | 4.3× | `ch_koharu_deform.json` |
| 丛雨 | 5,934 | **53,281** | 9.0× | `probe_frame_congyu_sym.json` |
| 朝武芳乃 | 4,246 | **26,496** | 6.2× | `ch_fangnai_deform.json` |
| 马庭芦花 | 4,635 | **38,103** | 8.2× | `probe_frame_luhua_sym.json` |
| 战舰少女-独角兽 | 4,367 | **19,515** | 4.5× | `unicorn_tripo_deform.json` |
| 莲 | 3,648 | **13,037** | 3.6× | `ch_lian_deform.json` |
| 碧蓝航线-独角兽 | 1,545 | **6,247** | 4.0× | `unicorn_deform.json` |
| **合计** | **51,293** | **348,964** | **6.8×** | 8/8 已固化（`over_total` + 出处两键） |

> **本表是修正版。** 首版（提交 `2750dc3`）只有 5 件有数，且芳乃写 45,751、小春写 84,677——
> 那两个数来自**别的探针轮次**，是错的（真值 26,496 / 86,552）。轮次指纹护栏加上后，
> 我自己的旧值当场被拦下，逐件重取同轮报告才修正。教训见 §四③。

## 三、修法（三层各管一段，界面不许冒充）

1. **manifest.py**：`deform_probe` 新增 `over_total`（`Σ all_poses[].gt_edge`，全量真值）+
   `over_poses_listed` + **出处两键**（`src_report`/`probe_generated`，backfill 侧叫
   `over_src_probe`/`over_src_generated`）——数是谁跑的要能反查。deliver 链以后自动带；
   存量走 `--backfill-over` 外科补写，护栏三层：`armature` + `failed_poses` + `worst[:3]` 轮次指纹。
2. **status_scan.py**：`deform_summary` 三字段并存——`over`（= `over_total`，缺则 None）、
   `over_worst5`（旧口径，仍在）、`over_src`（标明给的哪一种）+ `failed_poses`。
3. **viewer**（`js/util.js:deformOver` + 首页/台账两处）：有真值直接给数；
   没有则显示「超线边 最坏5姿态 5,934」/「（最坏5姿态合计·未固化真值）」——**降级可见，不静默冒充总数**。
4. **status_scan 黄旗 `OVER_NO_TOTAL`**：把还缺 `over_total` 的件点名出来并附补法命令，
   免得降级只反映在界面上、没人知道要跑哪条命令。

## 四、四条实测教训（比修数本身更值钱）

**① 别拿盘上存量报告重跑整份 manifest 去「补一个字段」。**
外科补写之前先在独角兽上试了常规路径，两次都改坏了交付事实：

```
只带 --probe   → geometry / rig / reasons 整段消失（manifest 自己第 205 行就写着会缺，仍然缺了）
补齐 --gate --anim → rig.animations 从 5 个真动作变成 2 个：
                     [afraid_retarget, agree_retarget, angry_01_retarget, idle, walk_cycle]
                  →  [Armature|angry_01.001, Armature|angry_01.001_retarget]   ← R21-F2 之前 blend 侧报告的幻影名
                     reasons[0] 跟着指向错动作
```

盘上的 `*_anim.json` 可能是**换链之前的旧报告**，重固化等于把历史幻影名写回交付件。
所以 `--backfill-over` 只改一个键、保留原缩进与行尾（实测 diff = 3 insertions / 1 deletion），
并且拒绝走整份生成路径。

**② 报告身份第一版护栏被绕过。** 最初只比 `gate_mm/height_m/poses_run`，结果拿丛雨报告
（`ch_congyu_deform.json`）也能给独角兽补写，14,650 就这么进了它的件——这三项**跨资产完全相同**
（9.0 / 0.9995 / 438）。改以 `armature` 为主判据后才拒绝：

```
--probe 与 asset.json 的 armature 不一致（Congyu_Rig_V1 vs Uni_Rig）——这份报告不是该件的，拒绝补写
```

但 `armature` 也只到「同一根骨架的不同轮次」为止，所以还要 §四③ 的 worst 指纹。

**③ 报告不能按文件名找，只能按轮次指纹认。**
第一遍我按 `reports/<asset>_deform.json` 猜（`deliver` 链就是这么写的），两头都错：

- **漏**：三件的报告根本不用这个名字——`unicorn_tripo_deform.json`（按件不按 asset key）、
  `probe_frame_congyu_sym.json` / `probe_frame_luhua_sym.json`（连 "deform" 都不含），
  于是被我判成「报告不在盘上 / 对不上」。盘上实有 67 份带 `worst`+`all_poses` 的报告。
- **撞**：芳乃与小春按名命中的是**别的轮次**（`千恋万花-朝武芳乃_deform.json` 的 worst 是
  `DEF-thigh 385.49mm/1308`，固化段是 `DEF-spine 64.87mm/994`），我把 45,751 与 84,677 写进了交付件。

指纹取 `worst[:3]` 的 `(bone, max_mm, gt_edge)` 逐字相等（`probe_deform` 对同一件是确定性的），
`armature` + `failed_poses` 兜底。反例说明为什么这两项不够：丛雨同族两份报告只差 **1 个 failed_poses**
（269 vs 268），`gate_mm/height_m/poses_run` 三项则完全相同——只有 worst 指纹分得开。
护栏加上后重跑，我自己前一提交的两个错值当场被拒，改取同轮报告才修正（§二表）。

**④ 指针件 mtime 晚于固化 ≠ 重导失配——而且这条机器早就在报，是我没读到。**
三件的 `*.glb` mtime 都比 `asset.generated` 晚 1~6 小时，我先判成「`status` 的 stale 不覆盖这层」，
**这是错的**：我读的是资产层的 `a["stale"]`（不存在），真字段在 `a["files"]["glb"]["stale"]`。
按对字段重读，`status_scan.py:406-442` 那套 mtime + sha256 双判据给出的正是本轮事实：

```
碧蓝航线-独角兽  files.glb.stale=copy_only   mtime 18:55  gen 09:47   sha ↔ backup_manifest 一致
千恋万花-丛雨    files.glb.stale=copy_only   mtime 18:30  gen 13:34   sha ↔ backup_manifest 一致
千恋万花-朝武芳乃 / 马庭芦花        stale=None（GLB 本来就比固化早，无陈旧可言）
```

即「被拷贝/重存过，内容没变，固化证据仍成立」（AGENTS 出库路径节那条）。
教训两条：读数失配这条链**已有闸**，别再提新闸；**读 status.json 的字段要按路径读**，
资产层没有 `stale` 键，`None` 不是「机器没报」而是「我读错了地方」。

**⑤ `--ref-view` 不是「只登记」：它原先会洗掉整份交付段。**（2026-12-01 用户实测，已回滚）
单跑：

```
python _rigcheck\manifest.py --asset X --ref-view 居家服.tpose=... --out X\asset.json
```

跑完 `bind: ok→-`、`files.blend/glb` 指针变 `null`、`geometry/rig/checks` 整段消失。
根因不是 refs 合并写错，而是**没有提前退出**：旧代码在 `old_doc` 上合并 `refs.outfits` 后，
继续往下走完整 `doc` 组装；`--ref-view` 不传 `--blend/--glb/--bind`，整份重建就用默认空值覆盖旧文件。
`docs/138` 把它写成「外科手术式写 refs」，实现却只做了**合并**、没做**跳过重建**——这正是
「看似只登记」的入口最危险的地方。`--ref-art` 同族（`docs/140` 早记过它单跑会洗 files/checks）。

修法（`manifest.py`）：`_apply_ref_edits()` 成为 refs 唯一写入点；`--ref-view/--ref-art` 走
metadata-only 分支，用 `_rewrite_preserving` 只改 `refs`（保留缩进/行尾）；要求 `--out` 已存在；
与任何重建参数（`--blend/--glb/--gate/--probe/--anim/--gen/--note/--bind ...`）同用直接拒绝；
无任何输入的裸重建也拒绝。回归实测：修复后非 refs 段逐键不变（`RefMetadataSurgical` 5/5）。
**闸**：`toollint/manifest-ref-safety` 在临时 fixture 上真跑 `--ref-view`/`--ref-art`，逐键比对
非 refs 段，并测「混重建参数拒绝 / 裸重建拒绝 / 缺 asset.json 拒绝」——此闸红即表示该入口又退化成整份重建。

## 五、顺手修的 P1：动作侧真值没固化 + 采样帧冒充全帧

- `anim_probe.py:118-124` 早就算了**逐边跨帧最坏** `edges_over_gate`（docs/123 的动作侧主判据），
  `manifest.py` 的 `by_action` 只留 `max_mm/frames/worst_frame`，真值算完就丢。现已固化。
- `by_action[k].frames` 是**采样到的帧数**（`deliver --step` 默认 4，即 25% 采样），原先界面直接标
  「N 帧」。新增同值键 `frames_sampled`，界面（spark title + 检查器动作段）改标「N 采样帧」。
  旧键 `frames` 保留，存量 asset.json 与旧读法不断。

## 六、验证

- `manifest --backfill-over`：**8/8 件**写入真值与出处（逐件语义 diff 只多四个键）。
  过程中被护栏拒掉的错误源有三次：错资产一次（丛雨报告→独角兽件）、错轮次两次（芳乃/小春，见 §四③）。
- `--ref-view`/`--ref-art` 回归：`python _rigcheck/test_ledger_metrics.py RefMetadataSurgical -v` **5/5**；
  `toollint/manifest-ref-safety` 实跑通过（只改 refs、裸重建与混参均拒）。另取
  `千恋万花-朝武芳乃/asset.json` 的临时副本实跑 `--ref-view`：`bind=ok`、`files.blend/glb` 原指针保留、
  `geometry/rig/checks` 均在，非 refs 段 deep-equal。
- 活页面（`.work/probe_home_over.py`，台账卡按 `data-dir` 锁卡）：**5/5**——
  首页两件给全量真值（`6,247` / `53,281`）、台账卡两件均无「未固化」标注、动作 spark 标 `22采样帧`；
  降级分支改为直接对 `deformOver({over:null,over_worst5:5934})` 做单测（8 件都有真值后，页面上已无降级件）。
- 回归：`.work/probe_defect_func.py` 14/14、`viewer_contract_check.py` 13/13、`viewer_a11y_check.py` 14/14、`node --check` 过。
- `run.py status` 重跑，`reports/status.json` 已带三字段。
- `run.py doctor` 剩两项红，都与并行会话共享：`table`（工具计数 122→123，本探针 + 并行线的新脚本）、
  `toollint`（6 个 `.work` 检查脚本未挂 `docs/016`）。生成块已 `table --write` 刷过，未随本提交入库。

## 七、遗留

1. 8 件真值齐了，但**存量件的源报告是靠人肉指纹匹配出来的**（`probe_frame_*` / `*_tripo_*` / `ch_*`
   三种历史命名并存）。新件由 deliver 链自动写 `src_report`，不再有这个问题。
2. **已补的黄旗 `OVER_NO_TOTAL`**（`status_scan`）：`checks.deform_probe` 没 `over_total` 的件会被点名，
   并把 `--backfill-over` 整条命令打出来——否则这些件在 `status.json` 里只是 `over: None`、界面安静降级，
   没人知道该补哪一件、用哪份报告补。实测：临时摘掉碧蓝独角兽的 `over_total` → 黄旗出；还原 → 全树 0 条（8/8 带真值）。
   （§四④：「读数 vs 指针件」这条链 `files.glb.stale` 早已覆盖，不必再加新闸。）
3. `--backfill-over` 只补形变侧；动作侧 `edges_over_gate` 需带 `--anim` 重固化，而旧 anim 报告不可信（§四①）。
4. 台账「动作最坏」仍只给峰值 mm，没配「跨帧超线边」成对读——数据已固化（`edges_over_gate`），呈现没跟上。
5. 建议往 AGENTS.md 加一行触发器：「`超线边`/`over` 必须写明口径（全量真值 or 最坏 N 姿态合计）；
   认探针报告**认 worst 指纹**（bone+max_mm+gt_edge），认文件名或 `asset` key 都会认错轮次」。
