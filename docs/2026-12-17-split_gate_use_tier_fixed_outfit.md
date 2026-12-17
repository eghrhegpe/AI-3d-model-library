> 一句话：**拆件形态闸按用途分档**——`use_tier=fixed_outfit`（固定服装档）下 G1/G2/G3/G4/G6 只记录不拦（判词 `SPLIT_NA_TIER`），G5 逐件带绑定与 G9–G11 拓扑缺陷仍硬；默认档 `full_swap` 判据一字不变
> 服役：现役
> 来源：用户 2026-12-17 拍板；莲 v24 `deliver` 实测在 1/5 拆件闸被 `SPLIT_FAIL_REGEN` 拒（G1 件数 1<8，单图集 UV 跨件）；`_rigcheck/tests/test_split_tier.py` 负控
> 状态：2026-12-17 落地（`split_gate` rev3→rev4）

# 拆件闸用途分档：`use_tier=fixed_outfit`

## 为什么

莲 v24 的绑定侧已全部通过：110 骨、权重和 1.0、未加权 0、660 姿态按现行判据 0 FAIL、六条 clip `ik_fail=0`、VRM 已注入（humanoid 21 骨 / spring 37 链）。但 `run.py deliver` 在 1/5 拆件闸被拒：`SPLIT_FAIL_REGEN`（G1 件数 1<8；拆件卡在单图集 UV 跨件 62,883 格与头发归 head 51%）。

拆件闸防的是「交付后改不动」（局部换皮 / 单侧表情 / 重绑），不是「绑不上」。把「可换装」的形态要求硬挂在「固定服装展示件」上，等于用一种用途的验收口径否掉另一种用途的交付。

## 口径

| `files.use_tier` | 含义 | G1 件数 / G2 大头 / G3 UV 重叠 / G4 眼件 / G6 单件面数 | G5 逐件带绑定 / G9–G11 拓扑缺陷 |
|---|---|---|---|
| `full_swap`（缺省） | 可换装 / 生产档 | **硬判**（与 rev3 完全一致） | 硬判 |
| `fixed_outfit` | 固定服装角色档 | 只记录（`INFO` + `tier_waived: true`） | **仍硬判** |

- `fixed_outfit` 档：确有拆件形态类判据被档位豁免时判词是 `SPLIT_NA_TIER`（rc=0）；真拆好了（无豁免项）仍是 `SPLIT_PASS`；G5/拓扑红仍是 `SPLIT_FAIL`（拓扑缺陷归因不变：`SPLIT_FAIL_REGEN`）。
- 档位只认 `split_gate.USE_TIERS = ("full_swap", "fixed_outfit")`。未知档位：`judge()` 抛 `ValueError`，CLI 返回 2——不许静默退回默认档或静默放行。
- 这是**资产级声明**（写进台账 `files.use_tier`，可审可查），不是单件豁免开关，也没有 `--split-waiver` 之类的逃生口。
- 绑定侧门槛（权重覆盖 / 每点 ≤4 影响 / 归一 / 形变 / 动作 / VRM）不再由拆件闸代言，照旧各自硬判。

## 落点

| 位置 | 改动 |
|---|---|
| `_rigcheck/split/split_gate.py` | `SPLIT_GATE_REV` 3→4；`judge(..., use_tier=)`；`probe_blend/probe_glb(..., use_tier=)`；`--use-tier` CLI；`stats.use_tier / stats.tier_waived` |
| `_rigcheck/manifest.py` | `files.use_tier`（`_FILE_STR` 契约）；`--use-tier` 单键写；随重建写入并保全（`_kept_files`、`_file_block`） |
| `_rigcheck/run.py` | `splitgate --use-tier`；`deliver --use-tier`（缺省沿用台账 `files.use_tier`，再缺省 `full_swap`），透传给 `split_gate` |
| `_rigcheck/status_scan.py` | `_verdict`：`SPLIT_NA_TIER` → `PASS_TIER_NA`（绑定/形变绿但拆件形态本档不适用），不再落 `SPLIT_BLOCKED`；形变红仍优先报 `DEFORM_FAIL_KNOWN` |
| `.agents/skills/*` | 硬闸条目加「档位」一句，指向本文 |

## 负控（`tests/test_split_tier.py`）

1. 默认档 / 显式 `full_swap` 单模仍是 `SPLIT_FAIL_REGEN` + G1 ERROR（口径没被顺手放宽）；
2. 未知档位抛 `ValueError` / CLI rc=2，不静默接受；
3. `fixed_outfit` 单模：`SPLIT_NA_TIER`，G1/G2/G6 为 INFO + `tier_waived`，无 ERROR；
4. `fixed_outfit` 下 G5 掉绑定仍 `SPLIT_FAIL`；成规模破洞仍 `SPLIT_FAIL_REGEN`（G9 ERROR）；
5. `fixed_outfit` 下 UV 重叠 / 眼件错误只记录，`eye_mode` 照旧如实上报；
6. `fixed_outfit` 下真拆好的件仍判 `SPLIT_PASS`（不会把真拆件读丢）；
7. `status_scan._verdict`：`SPLIT_NA_TIER` → `PASS_TIER_NA`，`SPLIT_FAIL` 仍 `SPLIT_BLOCKED`，形变红仍优先；
8. 台账契约接受 `files.use_tier: str`、拒非字符串；`--use-tier` 单键写保 `stage/known_limits` 不动、非法值 rc=2 不落盘。