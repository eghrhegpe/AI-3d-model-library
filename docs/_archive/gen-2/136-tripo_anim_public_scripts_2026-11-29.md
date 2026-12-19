# 136 · Tripo 线动画公共脚本：9 份手抄收敛成 2 份（哈希逐字节验过）

> 一句话：Tripo 线动画公共脚本：9 份手抄收敛成 2 份（sha256 逐字节验等价）
> 服役：证据
> 来源：本机实跑（无头 ×9）
> 状态：11-29

> **起因**：`120` 说「5 份 `anim_*_tripo.py` 只差 6 行常量、stageB 三抄、weld_clean 多抄」——
> 本文把其中**两组能量化收敛的**做掉，并给出**可复制的验收方法**（不是"看着一样"，是 sha256 逐字节相同）。

## 一、收敛前：9 份手抄脚本的差异量

| 组 | 份数 | 行数 | 逐行 diff 后的差异 |
|---|---|---|---|
| `anim_*_tripo.py` | 5（丛雨/茉子/芳乃/小春/芦花） | 134–143 | **只差 8 行**：`ROOT`、`SRC` 文件名、`OUT_GLB`、`OUT_BLEND`、`arm.name`、`arm.data.name`、`mesh.name`、`mesh.data.name` |
| `move_anim_to_sym.py` | 4（丛雨/芳乃/小春/芦花） | 56–68 | 只差配置：源/输出路径、**旧 blend 存放位置**（芳乃的在 `绑定成品/`、不在 `.work/`）、动作名清单、新骨架名匹配子串、帧尾计算 |

小春的 `anim_*_tripo.py` 多 9 行：打包贴图前先从 `refit/` 重链接（`texture_pbr_20250901*`）——
因为 502 refit 的贴图路径指向别处。收敛后这变成一个**开关**（`relink` 字段）。

## 二、收敛后：两个公共脚本

| 脚本 | 干什么 | 配置维度 |
|---|---|---|
| `_rigcheck/tripo/tripo_anim_apply.py` | idle(120f) + walk(60f) 打键 → NLA → 导 GLB | 每件：源 blend、输出名、改名常量、是否重链接贴图 |
| `_rigcheck/tripo/tripo_move_to_sym.py` | 把 Tripo 线动作搬到对称骨架 `stageB_sym` 再导 GLB | 每件：源/输出路径、旧 blend 位置、动作名清单、骨架名匹配子串 |

用法（Blender 5.2，无头，**必须带 `--factory-startup`**）：

```powershell
blender -b --factory-startup --python _rigcheck\tripo/tripo_anim_apply.py -- --asset 千恋万花-丛雨
blender -b --factory-startup --python _rigcheck\tripo/tripo_move_to_sym.py -- --asset 千恋万花-丛雨
# 对拍（输出到别处，不覆盖已交付件）
blender -b --factory-startup --python _rigcheck\tripo/tripo_anim_apply.py -- --asset 千恋万花-丛雨 `
    --out-glb D:/tmp/trial.glb --out-blend D:/tmp/trial.blend
```

**为什么能直接搬动作不用 retarget**：两版 DEF 骨名完全一致（73 个，0 差异）——
这是 `116`/`117` 线的前提，公共脚本把它写进了文档字符串。

## 三、等价性证据（这是本文的重点）

**方法**：公共脚本逐件重跑 → 输出 GLB 与已交付件比 sha256。**9/9 全部逐字节相同**。

| 资产 | 脚本 | sha256（前 12 位） | 结果 |
|---|---|---|---|
| 丛雨 | `tripo_anim_apply` | `6c464844a49b` | ✅ 一致 |
| 茉子 | `tripo_anim_apply` | `c2b50cd4fe49` | ✅ 一致 |
| 芳乃 | `tripo_anim_apply` | `2047a6b5fc50` | ✅ 一致 |
| 小春 | `tripo_anim_apply` | `1db025c3640d` | ✅ 一致 |
| 芦花 | `tripo_anim_apply` | `65c9a7093925` | ✅ 一致 |
| 丛雨 | `tripo_move_to_sym` | `567508f2728d` | ✅ 一致 |
| 芳乃 | `tripo_move_to_sym` | `78660348f5ca` | ✅ 一致 |
| 小春 | `tripo_move_to_sym` | `132d28062079` | ✅ 一致 |
| 芦花 | `tripo_move_to_sym` | `c4ef0ca722ee` | ✅ 一致 |

**这一步不能省**。收敛脚本改的是**已交付二进制的产出路径**——「逻辑看起来一样」不构成证据，
只有字节相同才算。顺带证明了 **glTF 导出在同版本 Blender 上是确定性的**（同输入两次导出同哈希），
这条以后做对拍可以省一次跑。

**原脚本留档**：9 份手抄脚本改前归档到各资产 `.work/tripo_redo/_orig/`，
原地文件换成指向公共脚本的薄壳（旧调用路径不变）。

### 补记（2026-12-02）：这张表当天有效，两天后被收敛改坏，现已复验 9/9

**别把上面这张表当「重跑就能复现交付件」的尺子**，两个原因，都是实测：

1. **`tripo/tripo_move_to_sym.py` 在 11-30 的 R16 收敛里被改坏过**：`160f1a9` 把挂轨循环换成 `riglib.nla_add()` 时，
   把循环内的 `fr = act.frame_range` 一起删了，而紧跟的 `print` 还在读 `fr` → **此后该脚本一跑即 NameError**，
   而 `py_compile` 与当时全部 toollint 规则都是绿的（语法没错，只是名字没绑）。
   崩溃点在 `save_as_mainfile`/`export_glb` **之前**，所以没产出半成品件。修复后逐件重跑，
   **9/9 与本文登记的指纹逐字节相同**（机读件 `reports/tripo_public_scripts_recheck_2026-12-02.json`，该机读读数按 `docs/219` 已出库、料不进库——探针可重跑 `blender -b --factory-startup --python _rigcheck\tripo/tripo_anim_apply.py -- --asset <资产>` 复核）——
   即补回那行没有改变任何输出，只是让它重新跑得完。**§五 那条纪律这次是自己没被执行**：纪律写了「改公共脚本先跑对拍」，
   但没有闸；现已补成 toollint 规则 12（`diagnostics/probes/unbound_scan.py`，见 `215` §五）。
2. **现交付件比脚本产物多两段动画**：四件的 `绑定成品/*_sym_animated.glb` 解 `animations[]` 都是 5 段
   （`afraid/agree/angry_01/idle/walk`），而旧 blend 里只有 3 个 action（`bpy.data.actions` 实测）——
   多出的 `afraid_retarget`/`agree_retarget` 来自 `134`/`135` 的补齐轮，那两轮**没回头更新本脚本的配置表**。
   所以本表指纹认的是 `.work/tripo_redo/` 的 3 段产物，**与现交付指针必然不等**（丛雨 `567508f2728d` vs `ed005377a8b0`，
   芳乃/小春/芦花同形）。要一键复现现交付件得再走追加动画那两步。

## 四、还剩哪些手抄（下一批候选，同一套方法）

| 脚本 | 份数 | 备注 |
|---|---|---|
| `verify_anim_drive.py` | 3 | 动作驱动验真，差异可能只在资产名 |
| `fix_joints_mirror.py` | 3 | 反射修正，差异可能只在骨架名 |
| `render_rest.py` | 2 | 渲染 |
| `check_src.py` | 2 | 源件体检 |

**判据**：先 diff，差异确实只是配置级再收敛；收敛后**必须**跑哈希对拍。
差异里混进逻辑的一律不合并（宁留两份）。

## 五、纪律

- **公共脚本只进 `_rigcheck/`**，资产 `.work/` 只放调用与资产私有件（AGENTS「公共设施不复制」）。
- 收敛**不删历史**：原脚本归档 `_orig/`，薄壳保留旧调用路径。
- **改公共脚本 = 改所有件的产出**：动之前先跑一遍 9 件对拍，改完再跑一遍——
  这条脚本的等价性是**可复现的**（上面那张表就是命令）。

## 相关

`120-isomorphic_redo_sop_2026-11-29.md`（同构链八步）、`116-tripo_mesh_redo_line_2026-11-29.md`、
`131-animlib_tripo_stock_2026-11-29.md`（Tripo 库存动画抽成资产无关库）、
`102-matsuri_anim_ikfk_2026-11-28.md`（打键前 IK_FK=1.0 的由来）。
