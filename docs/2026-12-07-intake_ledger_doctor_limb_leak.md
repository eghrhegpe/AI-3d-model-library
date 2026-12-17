# 入库默认值、落账判据、体检提速、G4 眼睛与肢端越区合卷（1079、1095、1097–1099、1106，2026-12-07）

> 一句话：入库链三个历史病根都是「默认值停在旧世界」（`fbx_to_obj` 丢 UV、`genintake` 不传 `tool_root`、多服饰仍落资产级）→ 改默认值 + 写盘前加闸；`rigfit` 不是没落账而是 `skillxref` 按参数名认人，改按读数去向判；Δ 读数名超 ext4 255 字节致 `git pull` `ENAMETOOLONG`，改 200 字节预算截断；`doctor` 冷跑 118.5s→24.4s（4.9×）、命中 0.66s，靠四层快照 + 对拍；拆分门禁 G4 从「名字命中」改「有效眼件 / 画眼 WARN」；17 个唯一绑定件肢端骨越区普查证明 heat 绑定成败是同网格两次跑 6.18% vs 0.00% 的方差。
> 服役：证据
> 来源：1079、1095、1097、1098、1099、1106 共 6 篇；原件已入 `_archive/` 保号。
> 状态：2026-12-07 落地；`split_gate rev3`、`pair_readout_name`、`leak_preview --apply` 均入工具；`doctor` 资产级增量明确不做。

## 一、六件总览

| 编号 | 主题 | 关键结论 / 结果 |
|---|---|---|
| 1079 | 入库链历史问题与改进 | ①`fbx_to_obj.py` 写死 `export_uv=False`，甜品店服 FBX 原生 UV 转 OBJ 变 0（手工重导 28,753/29,012 vt）→ 改 True + 测试；②`genintake` 未传 `tool_root`，近 40 份读数落资产根 `_rigcheck/reports` → 显式传 `REPO_ROOT` 重落（parts=15/diffs=11/uv=16/sel=1）；③多服饰默认 `--dst` 仍资产级 → 有服装层时首段必须服装层，否则 SystemExit；④`ref_audit` 白名单漏 `选稿池`；⑤S0 卡补「先注册再收件」；⑥拆分件直贴边界复核。2026-12-08 `layout_audit` 14 条硬：A2 已归零、C2 12 处、B5 2 件。P0 剩余：`tool_root or root` 残留、`genintake` 写盘前直调 `layout_audit`；P1：桥接器默认保留全部属性、存量 FBX 回填 UV、`.work/variants` 批次隔离；P2：`new-outfit` 一条命令、S5a 贴图件认源、A2 存量 7 资产 |
| 1095 | rigfit 落账判据更正 | `skillxref.ledger_gaps` 原来查 `manifest` 有没有 `--rigfit` 参数，实际 `s3gate` ④ 段调 `rigfit.fit()` 把六码（`TRI_BUDGET/FACE_BONE_RATIO/FLIP_SHEET/MTL_MISSING/FACING/JOINT_LOOPS`）写进 `checks.s3gate` 再经 `manifest --s3gate` 进账 → 改按去向表 `_reach` 判，输出「U1 已接的」「无处落账」。测试三层：源码层（AST 抽 `_code` 六码）、真读数层（真 OBJ 跑 s3gate 六码齐全，无 OBJ 显式跳过）、落账层（`--s3gate` 在 `_REQUIRED`）。`texprobe` 真无账（仅 relink 闸，纯色件合法不能简单按 images==0 报错）。顺补 `deliver` 报告读不出也是崩溃（`split_badjson` 桩 rc=0 断言交付 rc=2）；`test_ledger_reach` 6 项、`test_deliver_rc` 9 场景、selftest 127/127 |
| 1097 | Δ 读数文件名字节预算 | `_diff_<A>__<B>.json` 两套服装前缀叠加到 304/320 字节，超 ext4 `NAME_MAX=255`，`pull` 直接 `ENAMETOOLONG`；`rigcheck_util.pair_readout_name`：预算内一字节不改，超 200 字节按 `头24B~尾40B~sha1(全串)[:8]` 截（UTF-8 字节切不切坏多字节、保留方向、幂等），`variant_scan` 改调；两件迁后 188B，`test_pair_readout_name` 4 组，回归 353 全过 |
| 1098 | 体检提速 playbook | `doctor` 118.5→24.4s、命中 0.66s；`toollint` 42→9.3s、`entrycheck` 38→1.35s、`table` 39.2→3.2s、`status` 6.6→3.6s。四层快照：判词（`gate_cache.py`：六仓 HEAD+status+顶层签名，失效=任何仓脏/HEAD 变，审计强制 scope 含 `_rigcheck`）、目录与正文（`fsmemo.py`：写/删/改名按目录失效、mtime 2s racy 窗口）、AST（`fastast.py`：内容 sha1，2292→382 次 parse）。七原则：对拍先行（抹耗时/路径、行序保留、强制 `--no-cache`）、缓存键=判定输入、失效粒度跟写者走、racy 保护、fd/int 绝不作键、子进程是缓存边界、先 profile。资产级增量不做（walk 2.58s 只省 ≤3.1s，git status 对 dist 631 个 ignored 件失明）；落地读数级增量（toollint 规则 13 结果缓存 2.11→0.42s） |
| 1099 | 拆分门禁 G4 眼睛 | 旧 G4 只查名字，丛雨整模 5 红拆 48 件后只剩 G4；两张 4 顶点无 UV/材质/权重的平面命名 `eye_L/eye_R` 就把 `SPLIT_FAIL` 翻 `SPLIT_PASS`。`eyeprobe`：脸件眼带 UV 跨度 0.996/0.987 → `EYE_PAINTED_NO_ISLAND`。rev3：眼件 L/R 均有 UV 且带材质或权重→过；有空壳→ERROR；单侧→ERROR；一件眼件都没有→WARN `EYE_PAINTED_NO_ISLAND`（交 eyeprobe + S5 观感单独判）；G1 红→G4 降 INFO。退出码：SPLIT_PASS（含画眼 WARN）0、SPLIT_FAIL 1；`stats.eye_mode` 四态；`test_split_gate` 16/16；拆件不解决形变（丛雨拆完 162/438 姿态仍坏） |
| 1106 | 肢端骨越区普查 | 口径 `misbind_audit --limb-only --tol 0.12`（主导骨为肢端骨且顶点距骨段 >120mm）。`rigcheck-dist` 25 blend → 17 唯一件：最高小春 `koharu_sym_animated` 6.18%（1,848/29,912，`DEF-shin.R.001` 199mm）、丛雨制服 5.82%（`DEF-hand.L` 306mm，腿区 1,273）、芳乃私服 4.77%、丛雨私服 3.85%、居家服 3.64%、刀服 2.66%、芳乃制服 1.25%、丛雨 tpose 1.06%、莲 0.94%、芦花 0.35%，其余 ≤0.20%（4 件 0.00%）。同一张 29,912 顶点网格两次绑定：6.18% vs 0.00% → heat 解方差；拆件不重绑读数不变（小春未拆 52 vs 拆 58 件 52；丛雨 tpose 46 件 1.06%）。越区集中在长摆/长发/袖口垂到手腿旁。建议验收线 ≤0.5%（样本 0–0.35% 全过、0.94%+ 全不过；但不充分，芦花 0.35% 仍整件挂脊柱）。`leak_preview.py` 先出红/绿对照图；`--apply` 把越区顶点肢端权重收回最近 k=3 躯干/颈骨（距离^-4 分股）：丛雨制服 1,481→0、结构不变、权重和不变；`--color island` 按连通块上色（50 块 9 片受影响、6 片整块 100% 挂 hand.L）；`head/neck` 为非变形控制骨，要跟头须显式挂 `DEF-spine.006` |

## 二、验证与遗留

- 遗留：`tool_root or root` 残留、`genintake` 未直调 `layout_audit`、`.work/variants` 快照跨批覆盖、S5a 贴图件缺 outfit 级 `gen_obj`、A2 存量 7 资产（小春多服装待拍板）；`texprobe` 无账位（缺「应不应该有贴图」声明）；`doctor` 资产级增量不做，`_repo_prefixes` 相对 root 前缀分叉留待统一；G4 画眼仍不保证眨眼/表情；1106 只读越区不看「该跟没跟」、跨骨混合只归主导骨、蹲/坐姿不适用、`--reclaim` 按距离近似不识别独立发片，生产仍应走「分链+块内平滑」；体检缓存 fd/racy 规则与性能地板属长期维护约束。

## 三、原件索引（`_archive/`，保号留档）

- [1079-入库链历史问题与改进_2026-12-07.md](_archive/1079-入库链历史问题与改进_2026-12-07.md)
- [1095-rigfit有账是判据在按名字认人_2026-12-07.md](_archive/1095-rigfit有账是判据在按名字认人_2026-12-07.md)
- [1097-diff_readout_name_byte_budget_2026-12-07.md](_archive/1097-diff_readout_name_byte_budget_2026-12-07.md)
- [1098-体检提速playbook_2026-12-07.md](_archive/1098-体检提速playbook_2026-12-07.md)
- [1099-split_gate_g4_eyes_2026-12-07.md](_archive/1099-split_gate_g4_eyes_2026-12-07.md)
- [1106-limb_leak_survey_2026-12-07.md](_archive/1106-limb_leak_survey_2026-12-07.md)