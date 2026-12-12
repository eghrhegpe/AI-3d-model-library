# 266 是文件数，不是工具数

> 一句话：`toollint/index：266 个脚本` 的口径是 `_rigcheck/*.py` 的**文件数**（`_scripts()` 就是 `glob("*.py")`，只排掉 `anim/__init__.py` 和 `_`/`.` 前缀的临时件）；拆开是 **登记工具 50 / 独立未登记 95 / 库 56 / 测试 65**。每件资产真正调用的主链只有 10 条命令、约 12 个脚本。
> 服役：现役
> 来源：用户「生成加绑定应该用不上 260 个脚本，怎么统计的」；本机实测（`_scripts()` 读源码、按 `TOOLS`/`__main__`/import 分桶）
> 状态：已落地

## 一、266 是怎么来的

```python
def _scripts(here):  # toollint.py:97
    return sorted(p.stem for p in here.glob("*.py") if p.name != "anim/__init__.py")
```

一句 `glob`。它数的是「`_rigcheck/` 下有多少个 Python 文件」，而不是「有多少个能用的工具」。测试、纯库、一次性补丁、每个实验夜留下的 probe，全算在里面。

## 二、拆开看

| 桶 | 数量 | 判定 | 举例 |
|---|---|---|---|
| 登记工具 | **50** | 在 `rigcheck_tools.TOOLS` 有台账 | `bone_cover`、`split_gate`、`glb_gate` |
| 独立未登记 | **95** | 有 `__main__`，能单跑，没进 TOOLS | `arp_graft`、`anim_render`、`crop_turnaround` |
| 库 | **56** | 被 import、无 `__main__` | `riglib`、`rigcheck_util`、`slots` |
| 测试 | **65** | `test_*` | `test_split_gate`、`test_bone_cover` |
| 合计 | **266** | | |

### 主链只有 10 条

`run.py` 一共 53 个子命令，按阶段分：

| 阶段 | 命令 | 条数 |
|---|---|---|
| 生成准入 S0–S2 | `rigfit` `eyeprobe` `budget` `gate` `texture` `morph` `multipart` `layout` | 8 |
| 拆件 S2 | `splitgate` `split` `task` | 3 |
| 绑骨 S3 | `cover` `solid` `inside` `weights` `normals` `controls` `limbprobe` `where` `audit` | 9 |
| 动作 S5 | `playback` `limits` `walkgen` `shots` | 4 |
| 验收 S6 | `deliver` `status` `brief` `check` `flowcheck` | 5 |
| 治理/元 | `guard` `spec` `docslint` `toollint` `entrycheck` `doctor` `selftest` `table` `docdup` `dedup` `critique` `dead-evidence` `overlay` `forensics` `objdiff` `serve` `docgen`… | 24 |

一件资产从进到出，必跑的是：`task → splitgate → cover/weights → limits/playback → shots → deliver`，**6 步 10 条命令**。其余 40 多条是排障、取证、治理，不是每件都跑。

## 三、95 个「独立未登记」是什么

按「有 `__main__`、没人 import、不在 TOOLS、不被 `_script()` 调」再筛一遍，剩 **35 个纯孤立件**：

```
add_island_bones  anim_defect_export  anim_render  anim_rot_probe  arp_headless_patch
attribute_deform  bend_probe  binding_sanity  bl_bridge  bone_dump  bone_extent
component_audit  crop_turnaround  defect_export  expr_render  fix_weights
gen3d_fetch  geodesic_bind  hilite_render  island_motion_bind  nla_diag
paint_by_bone  pmx_roundtrip  pose_edge_by_obj  pose_render ...
```

特征很清楚：`arp_*`（Auto-Rig Pro 移植期）、`anim_*`（动作四轮硬化期）、`fbx_*`/`pmx_*`（格式迁移期）、`render`/`crop`（出图脚本）。都是某一轮实验的现场工具，实验完留在原地。

**每轮诊断写 2–4 个 probe，这就是 260 的来源**——不是流水线需要 260 个，是十几次实验各留了几件。

## 四、已改

`toollint` 的输出不再只报总数：

```
toollint/index：266 个脚本（工具 50 / 独立 95 / 库 56 / 测试 65）/ 未挂 0 / 临时 0
```

`missing`（未挂 016）的判定不变——仍按 stem 整词匹配全量脚本，因为「写了脚本但没人找得到」确实该红；变的只是报数方式，让人一眼看出 266 里多少是真工具。

## 五、还没解决：没有退役机制

`toollint` 罚「未挂索引」，但不罚「该退役」。于是孤立件只要在 `016` 有一行，就永久合法。这 35 个里至少一半可以进 `legacy/`。

可行的退役信号（本轮没做）：

1. 非 `TOOLS`、非 `_script`、无人 import；
2. `docs/` 里只在「当时的实验记录」出现，不在任何 `SKILL.md` / `SOP` 出现；
3. 90 天内没有新增调用点。

三条同时满足 → 列「归档候选」，只报不红，攒够一批由人拍板移动。不要自动删——`783`–`787` 的教训是产物可以丢、脚本不该丢。

## 六、边界

- 266 里含 `test_*` 65 个，是**资产**不是负担：绑定侧 30 项、split 12 项，是唯一能防止「改一个阈值悄悄漂」的东西。
- 这个数会继续涨，涨本身不是问题；问题是「涨了却分不清哪些是主链」。分桶输出解决的就是这个。
- `docgen` 的「N 个脚本 / N 入库 + N 临时」自动块仍是文件数口径（`docs/README` 顶部那行），与本文同源，不另立标准。
