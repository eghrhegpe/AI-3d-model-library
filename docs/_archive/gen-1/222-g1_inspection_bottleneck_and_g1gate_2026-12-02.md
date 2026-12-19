# 222 · S3 白模检测瓶颈分析与 P0/P1/P2 落地（2026-12-02）

> 一句话：白模检测链三路证据盘点（工具/台账/实测）定六瓶颈落三条：P0 并内核（并查集/OBJ 解析/量化键收单源，两件真树位级回归）、P2 判据单源（`S3_*` 常量进 rigcheck_util，数值逐字不变）、P1 新增 `run.py g1gate` 一条链总判定（pass/fail 进退出码+JSON；未焊/碎件=提醒不上闸门，目视对照点名人工出口）。性能非瓶颈（全链 7.7s），真瓶颈在判读重复（rigfit 62%）与无总入口
> 服役：证据
> 来源：并行子代理三路（工具盘点/台账提取/真树实测）+ 位级 `cmp` 回归 ×2 件 + `tests/test_g1gate.py` 8 例 + `selftest` 15/15；工具仓提交 `402068a`（被兄弟会话 add -A 卷入，跨会话混交记账 §五）+ `23c5544`
> 状态：12-02 建 · 12-02 二轮补 §四（余项按可行域三分：对照自动化地基已齐、机械收口随时、卡样本缓做）· 12-02 三轮：①已跑，预设证伪（判别器=躯干带误差非整体 back-IoU），见 `docs/223`

> **哈希失效注（2026-12-03 实测）**：本文引用的工具仓提交 `23c5544` / `402068a` 经 `git -C _rigcheck cat-file -t` 全部不可解析（2026-12-03 那次工具仓历史重写所致，处置同 `docs/151` 对 `197ceac` 的说明）。改动**内容仍在 HEAD 可验**——按文件名/函数名 grep 现版源码即可；哈希只记当时顺序，别当可追的出处。

**范围**：白模检测链（obj_peek / part_peek / uv_peek / rigfit / genintake）的代码侧盘点 + 台账侧需求提取 + 真树实测，以及本轮已落地的 P0（并内核）/ P1（g1gate 总入口）/ P2（判据单源）。一轮一个主问题：**白模检测卡在哪**。停止条件：瓶颈清单 + 已落地件 + 余项开下一轮。证据指针一律 docs/编号 §小节。

## 一、三路证据（并行子代理交叉，主代理复核）

| 侧 | 决定性读数 |
|---|---|
| 工具 | OBJ 解析 ×3、并查集 ×3、有向体积 ×2、GLB 世界矩阵绕过 `glbchunk` 再写一份（收敛前 diagnostics/probes/obj_peek.py:20 / part/part_peek.py:226 / rigcheck_util.py:397） |
| 工具 | `FLAG_SPEC` 只管「suspect 文案→类别码」，真阈值散写：`hole_ratio>0.5`、`nm_ratio>0.02`、`verts>=30`、`1e-8`、碎块 `100`、焊接 `round(x,4)` 全在消费方文件里 |
| 台账 | 误判史三笔账：bnd≥8 全误报 39/46（`119`）、hole_ratio 碎裂 74→2（`712`）、负体积 637→2（`709`）、非流形高估 3.2–3.3×（`704` §八）——全是「绝对阈值/比例代理」型判据没单源时的债 |
| 实测 | **性能不是瓶颈**：盘上无 >50 万面件，单件全链 7.7s；真问题是 rigfit 8 项里 6 项与 peek 重复（重复占 62%），且三工具 rc 恒 0——判定只在人读文本 |

## 二、六条瓶颈 → 处置

1. 几何内核三份分裂 → **P0 已收**：`uf_find/uf_union` 单源（obj_peek/part_peek 四份逐字同构实现全改调，随机 20 轮分组等价 `tests/test_g1gate.py::TestUnionKernel`）；`weld_key` 单源（rigcheck_util 内部 weld_remap / load_obj_faces 不再各写 `round(.,4)`）；part_peek.load_obj 逐字转发 `load_obj_faces`。回归：两件真树 `--json` 位级一致。
2. 判据阈值散写 → **P2 已收**：`S3_COMPONENT_GATE=100 / S3_WELDED_OK_GATE=100 / S3_HOLE_RATIO=0.5 / S3_NM_RATIO=0.02 / S3_SPLIT_VERTS=30 / S3_ZERO_VOL_EPS=1e-8 / WELD_TOL_DIGITS=4` 进 rigcheck_util，part_peek 判据段只引用；数值逐字不变（收口不是改判据，`TOOL_REV` 不动）。
3. 已定案判据没机器化（`721`：碎壳认焊后真实 3D 壳数）→ g1gate 把 `shells/shell_merges` 写进 `readouts` 透出（part_peek 早已在算，只欠接进判定面）。**判别器阈值仍未标定**，余项。
4. 无 S3 总入口 → **P1 已收**：`run.py g1gate x.obj|x.glb [--json]`，焊接三数+逐件+UV 岛闸门+rigfit（去重后）合成 verdict，**BLOCKED→rc=1**，JSON 契约 `{file,src_sha,g1gate_rev,verdict,rc,checks,readouts}`。
5. 对照能力真空（目视完整/参考图对照/面桥嫌疑）→ **未落地**（P2 批）：`mesh_render --ref` 或白模接 overlay 都是「辅助尺子」新判据，要标定轮，不与本轮机械收口混做。g1gate 输出末尾点名人工出口，不冒充判完。
6. 选版排序黑科技 / 读数无源指纹 / objface 阈值薄 → 归 `1006` B/D 组，见 §四。

## 三、g1gate 判定语义（与已定案口径逐条对齐）

- `WELD_STUCK`（焊后仍 >100 块）与 pc 面数超档、面骨比绑不动档 = **BLOCKED**；
- `NEEDS_WELD`（未焊但焊有效）**不是**阻断——进门先焊是处理步骤（`400`；genintake 链已含）；
- `PART_SUSPECT/PART_WARN` = PASS_WITH_LIMITS 处置候选，**不上闸门**——碎/开壳先目检定夺、非流形高不是重生成理由（`704` §八、`712`）；
- 与 rigfit 分工：rigfit 答「开绑前撞哪堵墙」（S4 预检），g1gate 答「S3 基准版出口成不成立」——焊接/UV/逐件三行以 g1gate 口径为准，不再重复计入。实测芳乃混元 v1：10 行 → 7 行，`PASS_WITH_LIMITS / rc=0`（岛数 1,147>200 + 朝向 MEDIUM 两条提醒），4.8s。
- GLB 路线：`glb_gate` 的 `RIG_NO_SKIN` 对**未绑生成件是预期状态**，不搬进 S3 闸门；已绑件只出 `RIGGED_NOTE`（拓扑冻结提醒），交付判定仍走 deliver/glb_probe。

## 四、余项可行域（12-02 第二轮分析，按「地基齐不齐」分三类）

### ① 地基已齐，可直接设计——对照自动化（P2 批头项）
- **判读半边不用新写**：`ref/ref_overlay.py` 已有抠像（真 alpha/边框 flood fill 两路 + 最大连通域防渐变底）、整体 IoU、10 段高度带 IoU、躯干带宽误差、**镜像/压缩反自欺对照**、三联图——685 行全在，只欠输入面。
- **输入面比 g1-inspection §73 说的「白模接入待建」更近**：`glb` 字样在 ref_overlay 仅 9 处、ref_overlay_render 5 处；`riglib.import_model` 今日已收口成按扩展名分发（`402068a`），OBJ 直接可喂。
- **真正的绑定点是正面轴判定**：ref/ref_overlay_render.py:71 走 `facing.detect_facing(armature)`——**脚趾骨指向，骨架侧**，白模无骨必挂。换法现成：mesh_render 已示范 `obj_facing.facing_from_scene()`（几何镜像拟合+平侧投票）+ `view_rot_for_facing()` 转视角字典，白模路线照搬即可。
- **关键视角是背面不是正面**：面桥=内部镂空被桥死，**外轮廓 IoU 正面基本看不见它**（桥带藏在两臂之间/袖与躯干交界）；g1-inspection §对照闸本就说「重点比背面与侧面」。`view_rot_for_facing` 的 views 字典含 back/left，扩 back-view 对照 = 视角参数位，不是新判据。
- **卡在标定，不卡在地基**：IoU 差多大算桥？需要对照试验——**茉子私服 v1–v4 是现成标定样本**（v4 背板桥是已定案误判案例，g1-inspection §59；v1–v3 为对照），跑「back-view IoU 跨变体差」验证判别力，再谈进不进辅助列。样本在盘，下一轮可跑。
- **已跑（同日第三轮，`docs/223`）：预设证伪**——白模接入已落地（`--view back` + 几何正面轴 + `--front` 登记位），八连跑读数：整体 back-IoU 对 v4 桥**无判别力**（0.757 vs 对照 0.768–0.790），真正分离的是**躯干带宽度误差**（v4 0.187/峰 0.972 vs 对照 0.065–0.080/0.149–0.220），且正面列同样拉得开。判别器候选已换人，但 n=1 案例，进 g1gate 辅助列前还欠第二、三个桥样本。**同日第四轮跨资产复现（223 §七）**：对照带本身很窄（极差 ≤0.016）且浮出=0 与历史目检相符；**绝对地板被姿势差证伪**（丛雨校服 front 全带 0.15 = 立绘斜臂 vs 正交 T-pose）→ 辅助列形态必须是**同批横向比值**；带正标签的第二桥样本仍未遇到（新料进门顺带跑）。

### ② 机械收口，随时可做
- obj_peek / uv_peek 顶层补 `src_sha`/判据版本（part_peek 已有，`720`）——纯搬运。
- `0.1mm` 焊阈值随缩放（`1006` B7）：改法明确（dup_verts 占比 + bbox 对角归一），但**存量全是 1.5m 级真尺寸件，盘上无错缩放样本**，判据好坏要等新料验证。
- g1gate 的 FACING 行：AMBIGUOUS 现在只 WARN 不拦（rc=0）；D5/D6「转错 90° 实为镜像、流程层无硬闸」要不要在 S3 出口升 BLOCKED——**先查 184 的 6 件标定面够不够支撑硬闸**，不够则维持提醒（闸门只量不坏，`149` §三.1）。

### ③ 卡样本，设计无从谈起
- 岛数中间档（200 成 / 1,294 败之间无样本，`1005` §四）——等新资产进门顺带记数，别造样本。
- 缺件结构性检测（`1006` B6）：多变体件清单 diff 的**算法可做**（part_peek parts 清单按高度带/尺寸匹配比对），但「缺指头」这类缺陷在 v1–v4 全灭或多版互补的实锤案例盘上暂无——先做 diff 读数、不写判定词。

## 五、证据与复现

- `tests/test_g1gate.py`（8 例：内核等价 ×2、判定语义 ×4、契约 ×1、FBX/blend 拒收 ×1）；`selftest` 15/15。
- 位级回归：芳乃校服混元 v1、独角兽智能网格 3 两件，obj_peek/part_peek `--json` 改动前后 `cmp` 全同。
- 工具仓提交：P0/P1/P2 主体被兄弟会话 13:39 的 `git add -A`（`402068a`）卷入提交（跨会话工作区混交，`git show 402068a --stat` 可查）；补丁件（stdio 兜底、material 子命令等）落 `23c5544`。
