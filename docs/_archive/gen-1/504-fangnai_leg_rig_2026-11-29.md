# 504 — 芳乃骨架：左右标注不一致的根因与腿骨重摆修复

> 一句话：芳乃骨架左右标注不一致的根因（几何非命名）与腿骨重摆（已修并提升）
> 服役：证据
> 来源：本机实跑（无头）
> 状态：11-29
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

日期：2026-11-29　模型：ZCode MiniMax-M3.1-Flash　状态：**已修并提升进交付件**（`fangnai_sym_animated.blend/.glb`）

起点是 `docs/125` §四 L3b 附带结论 3：**芳乃骨架左右标注内部不一致**
（`DEF-thigh.L` 在 +X 而 `DEF-foot.L` 在 −X）——同一条 `.L` 链自己就对不上。
本轮把它查到底、修掉，并把读数全部换成修后的。

---

## 一、现象复现（先量，不猜）

工具：`千恋万花-朝武芳乃/.work/side_audit.py`（本轮修，见 §五 的映射坑）。
读数：`_rigcheck/reports/fangnai_side_audit_old.json`（旧交付件备份，该机读读数按 `docs/219` 已出库（料不进库）、结论按已转述读——旧备份件在盘，复核可重跑 `blender -b --python 千恋万花-朝武芳乃/.work/side_audit.py -- 千恋万花-朝武芳乃/.work/backup_pre_legfix_20261129/fangnai_sym_animated.glb r.json`）与
`fangnai_side_audit_fixed.json`（修后指针件，该机读读数按 `docs/219` 已出库（料不进库）、结论按已转述读——指针件在盘，复核可重跑 `blender -b --python 千恋万花-朝武芳乃/.work/side_audit.py -- 千恋万花-朝武芳乃/制服/绑定工作区（tripo-p2.0）/fangnai_sym_animated.glb r.json`）。

| 骨 | 旧件 head_x | 旧件所在侧 | 新件 head_x | 新件所在侧 |
|---|---|---|---|---|
| `DEF-thigh.L` | +0.0362 | +X | +0.0613 | +X |
| `DEF-shin.L` | +0.0049 | −X | +0.0864 | +X |
| `DEF-foot.L` | −0.0142 | −X | +0.1040 | +X |
| `DEF-toe.L` | −0.0142 | −X | +0.0996 | +X |
| `DEF-thigh.R` | −0.0362 | −X | +0.0172 | +X（压线） |
| `DEF-shin.R` | +0.0049 | −X | +0.0140 | +X（压线） |
| `DEF-foot.R` | +0.0142 | +X | +0.0118 | −X（压线） |
| `DEF-toe.R` | +0.0142 | +X | +0.0125 | −X（压线） |

中线参考 = `DEF-pelvis` head.x = **+0.0125**。

- **旧件**：`.L` 链在大腿处拐到 +X、在小腿脚处跑回 −X；`.R` 链同样反折；
  `same_side_pairs` 命中 `DEF-shin`（左右小腿同落一侧）——**两条链互相穿过**。
- **新件**：`.L` 链四根骨整齐在 +X 一侧，不再分叉；`same_side_pairs` **为空**。
  `.R` 链剩下的 ±号翻转是**参考线问题**：中线 x=0.0125 恰好落在内侧那条腿上，
  骨的 head 在 0.0118~0.0172 之间，差 0.6~5 mm 就翻号——不是错链。

## 二、根因：网格本身是动态站姿 + ARP「镜像修补」把腿摆成交叉

三步取证：

1. **网格下半身偏置**（`_rigcheck/reports/fangnai_leg_paths.json`，该机读读数按 `docs/219` 已出库（料不进库）、结论按已转述读——指针件在盘，复核可重跑 `blender -b --python 千恋万花-朝武芳乃/.work/measure_leg_paths.py -- 千恋万花-朝武芳乃/绑定成品/fangnai_sym_animated.blend r.json`）：（dangling-ok：绑定成品已清理）
   对踝部顶点（z<0.12）做 1D 2-means，两条腿的横向中心是 **x=+0.0119 与 x=+0.1045**
   ——**两条腿都在身体中线的 +X 一侧**，彼此相距 9.2 cm。这件是**动态站姿**（重心偏一侧的站姿），
   不是对称 T-pose。
2. **ARP 检测到的关节是交叉的**（`.work/tripo_redo/joints.json`）：
   `left_thigh x=+0.036` / `left_knee x=+0.0049` / `left_ankle x=−0.0142`
   ——同一条腿的三个关节横向跨了 5 cm 且**穿过中线**。
3. **当时的"修复"把错的摆成了更错的**：`.work/tripo_redo/fix_joints_mirror.py`
   在「mesh 已证左右对称」的假设下把 `left_thigh/right_thigh`、`left_knee/right_knee`、
   `left_ankle/right_ankle` 做了镜像替换。**前提不成立**（网格并不对称），
   于是两条腿链被摆成互相跨中线的样子，骨落在身上别处，
   heat 重绑后权重也错配：`thigh.R` 绑到裙摆（x=−0.077）、`foot.R` 绑到另一条腿的鞋，
   两根小腿各分一条腿。

> **教训（可推广）**：修复脚本里「镜像左边得到右边」这类省事写法，
> 前提是**网格左右对称**。这一前提在本资产上为假，且**镜像操作本身把症状做成了「链内不一致」**，
> 看起来像标注 bug、实为几何 bug。碰到"标注对不上"先量网格，不要先怀疑命名。

## 三、修法（数字变好才提升）

链路全部在 `千恋万花-朝武芳乃/.work/`：

| 步 | 脚本 | 作用 |
|---|---|---|
| 1 | `measure_leg_paths.py` | 只测不改：网格两条腿分簇 + 逐高度带质心 → `_rigcheck/reports/fangnai_leg_paths.json`（该机读读数按 `docs/219` 已出库（料不进库）、结论按已转述读——指针件在盘，复核可重跑 `blender -b --python 千恋万花-朝武芳乃/.work/measure_leg_paths.py -- 千恋万花-朝武芳乃/绑定成品/fangnai_sym_animated.blend r.json`） |（dangling-ok：绑定成品已清理）
| 2 | `fix_fangnai_legs.py` | **改 metarig**（不是改 DEF 骨——DEF 带 COPY_TRANSFORMS，改了会被覆盖）：把 thigh/shin/foot/toe/heel.02 按量到的路径重摆，保持链条首尾相连 → `stageA_sym_legs.blend`；默认 dry-run，`--apply` 才落盘 |
| 3 | `_rigcheck/tripo/tripo_stageb.py` | 公共 stageB：清场 → `rigify_generate()` → 逐岛 heat → 合并 → ≤4 影响 → 只导形变骨 |
| 4 | `_rigcheck/fix_anim_modes.py` | 新骨的旋转模式是 Euler，而搬过来的动作是四元数键 → **Euler 骨上的四元数键被静默吞掉**，动作整段变恒定。统一成 QUATERNION |
| 5 | `port_anim_legs.py` | 从旧交付 blend append 5 段动作（`idle/walk_cycle/afraid/agree/angry_retarget`）→ 挂 NLA track → 导 GLB |
| 6 | `promote_legfix.py` | 备份旧件到 `.work/backup_pre_legfix_20261129/` → 改名回交付口径（`RIG-Fangnai_Sym_Rig` / `Fangnai_Sym_Body`）→ 存 blend + 导 GLB |

**只动腿**——手/臂/躯干/手指骨与网格本来就对得上（2 mm 级），没碰。

## 四、前后对照（全部只认 `blender -b` + 导出的 GLB）

| 指标 | 旧件 | 新件 | 变化 |
|---|---|---|---|
| 单骨最坏形变（±45°，438 姿态） | **421.9 mm**（`DEF-thigh.R`） | **139.3 mm**（`DEF-upper_arm.L`） | −67% |
| 最坏榜前列 | thigh.R 421.9 / thigh.L 421.1 / thigh.R.001 313 / thigh.L.001 313 / shin.L 199 / shin.R 199 | upper_arm.L 139 / upper_arm.L.001 130 / forearm.L 122 / upper_arm.R 93 / forearm.R 82 / spine 80 | **腿骨全部退出最坏榜** |
| 超 gate 姿态数（gate 9.01 mm） | 230 / 438 | 205 / 438 | −25 |
| >2× gate 姿态数 | 159 | 116 | −43 |
| 命名姿态最坏 | 340.5 mm | 369.3 mm | 略升（offender 转到手臂，非腿） |
| 接缝错位最坏（`seam_slip`） | **353.7 mm**（`DEF-thigh.R`，超线边 4671） | **178.3 mm**（`DEF-upper_arm.R`，超线边 1047） | −50% |
| idle 逐帧最坏 | 1.41 mm | 1.40 mm | 持平 |
| walk 逐帧最坏 | 5.49 mm | 3.49 mm | −36% |
| afraid / agree / angry 逐帧最坏 | **0.00 mm（退化）** | 19.4 / 19.8 / 20.7 mm | 见下 |
| `glb_gate` | PASS | PASS | — |

**旧件的「afraid 0.00 mm 全 0 超线」不是优绩，是假读数**：那段动作是四元数键、
挂在 Euler 骨上被静默吞掉 → 动作整段恒定 → 没有形变就没有超线。
本轮修了动作模式（步 4）才第一次拿到真实读数。**这条与腿修复无关，是被腿修复顺带揭开的既有缺陷**，
三段重定向动作现在**确实超 gate**（超线边 61/90/93），已写进 `known_limits`。

## 五、本轮踩的坑（都留下了证据）

1. **顶点组索引 ≠ `arm.data.bones` 枚举序号**。Rigify 生成骨架里第一根是 `root`（还有 501 根里的
   各种 VIS 辅助骨），而顶点组只有 **73 个 DEF 骨**——两者顺序**差一位**。
   早期 `tools/gate/side_audit.py` 用 `bone_index = {b.name: i for i, b in enumerate(arm.data.bones)}`
   去索引顶点组，**把每根骨的权重重心算到了相邻骨头上**。
   现改成**按名字映射**（顶点组 name ↔ 骨 name），与顺序无关。
   → **通用规则：凡读「某根骨的权重重心」，一律按名字映射**，不要用序号。
   已复查：共享工具都不受影响——`ref/ref_overlay_render.py` 的手性读数用
   `{g.index: g.name}` 反查名字；`glb/glb_probe.py` / `glb/glb_gate.py` 根本不读顶点组。
   `docs/125` 的手性读数与 `docs/503` 的 347→112 mm 距离读数因此**不受影响**。
2. **`.blend` 里有两个骨架**：`Metarig`（158 骨）+ `RIG-Fangnai_Sym_Rig`（501 骨，含 73 形变骨）。
   取骨架时用 `any(b.name.startswith("DEF-") for b in o.data.bones)` 挑，别拿 `[0]`。
   （GLB 只导 rig+mesh，Metarig 不进 GLB；但 `.blend` 里留着。）
3. **参考线选错会造出"假镜像"**：本件中线取 `DEF-pelvis` head.x=+0.0125，
   而内侧腿就在 x=+0.012——**参考线压在一条腿上**，任何该腿的 ± 号判读都不可信。
   判"链是否自相矛盾"要看**同一条链内部**是否跨中线，不是看它落在中线哪侧。
4. **dry-run 优先**：重摆 metarig 的脚本默认只打印方案，`--apply` 才落盘。

## 六、没修的（写进 `known_limits`）

1. **三段重定向动作超 gate**：afraid/agree/angry 逐帧最坏 19.4/19.8/20.7 mm（gate 9.01 mm），
   超线边 61/90/93。属既有缺陷，本轮未处理。
2. **骨心离其权重重心偏远**（按名字映射实测）：`forearm.R` 130 mm、`pelvis.R` 121 mm、
   `forearm.L` 102 mm、`thigh.R` 98 mm，躯干 spine 族 ≤65 mm——上肢与髋骨仍偏网格外。
3. **网格下半身偏置是生成侧事实**：两条腿都在中线 +X 一侧、间距 9.2 cm。
   本轮腿链是**顺着网格**摆的，不是顺着人体解剖摆的；要正过来得回生成端重出对称站姿。
4. **`.L` 标签仍非canonical**（`.L` 落在解剖右手侧，与全库 7/8 件同例）。
   本轮只保证 `.L`/`.R` **链内自洽、不跨中线**；要 canonical 需在绑定阶段对调骨名并镜像权重。
5. **命名姿态最坏值略升**（340.5 → 369.3 mm）：offender 从腿转到手臂，属预期——腿修好了，
   手臂/髋的既有问题（见第 2 条）浮上来。
