# 759 · 首屏判定不再出现裸 PASS（2026-12-05）

> 一句话：`run.py status` / `brief` 的第一行改成 `判定 ｜ 结构 ｜ 形变超线` 三段；8 件交付件全部从 `PASS_WITH_LIMITS` 的读法改为 `DEFORM_FAIL_KNOWN`，S1 件的 S3 闸 PASS 不再冒充交付判词。只派生显示层，冻结的 `asset.json` 一字未动。
> 服役：现役
> 来源：本机实跑（status / brief / table / selftest）+ 45 轮锐评与 docs/1005 的读数
> 状态：12-05 建

## 一、为什么改

交付 `status` 只有 PASS / PASS_WITH_LIMITS 两档，8/8 交付件都是后者；而形变闸门实测 3,276 个单骨姿态里 1,839 个超线（56.1%），单件 32%~76%，峰值 9.3~30.2×（docs/1005 §一）。`PASS` 前缀把「缺陷已登记」读成了「通过」——这是措辞问题，不是数值问题。

同一词还跨阶段复用：蕾娜/所长/百可花/静羽四件停在 S1，台账里 `status=PASS` 其实是 S3 白模闸的 PASS，`run.py status` 却和交付件印在同一列。

## 二、改了什么（只动派生层）

| 场景 | 改前 | 改后 |
|---|---|---|
| `run.py status` 列 | `PASS_WITH_LIMITS` / `PASS` | `DEFORM_FAIL_KNOWN` / `S3_PASS` / `NOT_DELIVERED` / `PASS` |
| `run.py status` 列 | 无 | 新增「形变超线」`268/438 61%`，未测写「未测」 |
| `run.py brief` 首行 | 第三行才见 `asset.json PASS_WITH_LIMITS` | 第一行 `判定: DEFORM_FAIL_KNOWN ｜ 结构 PASS ｜ 形变 268/438 超线（61%）｜ 峰值 95.3mm / gate 9.11mm` |
| S1 件 brief | `asset.json PASS` | `asset.json PASS（S3 白模闸，非交付判词）` |
| 说明.md 新 fact | 无 | `verdict` / `deform` 两个占位符（丛雨试点） |

判据（`status_scan._verdict`，六分支，`tests/test_verdict.py` 12 项钉住）：

- 没台账 → `NOT_DELIVERED`（不再拿 S3 的 PASS 冒充）
- `BLOCKED` → `BLOCKED`
- 指针 <S4 → `S3_PASS` / `S3_PASS_WITH_LIMITS`（只过白模闸）
- 已交付 + 形变超线 → `DEFORM_FAIL_KNOWN`
- 已交付 + 形变全绿 → `PASS`
- 已交付 + 形变没测 → `PASS_NO_DEFORM`（「没测」≠「全绿」）

`_deform_summary` 只读 `checks.deform_probe`，不改 `asset.json`：它仍是冻结交付事实，`status` 字段的 PASS_WITH_LIMITS 原样保留，供审计追溯。

## 三、顺手抓到的两个真 bug

1. **嵌套仓的 fact 永远没人查。** `docgen._targets` 用绝对路径 parts 判跳过，root 本身在 `rigcheck-dist/` 里时整棵树被当「嵌套仓」跳过——`table rigcheck-dist` 一直报 0，实测 127 个 fact 里 25 个已漂（小春 joints 73/35、两只独角兽 known_limits 1/2、四件 S1 的 status 写成 PASS）。改成相对 root 判跳过，同一命令现在报 6 红（dist）/15 红（assets）。
2. **`status` fact 把 S3 闸 PASS 写进「状态」。** 未出库件生成器会写 `PASS`（蕾娜/所长/百可花/静羽）；改为指针 <S4 一律「未出库」、素材标记优先「素材」。

## 四、验证

```bash
python _rigcheck/tests/test_verdict.py          # 12/12
python _rigcheck/run.py status            # 8 件 DEFORM_FAIL_KNOWN，4 件 S3_PASS
python _rigcheck/run.py brief . --asset 千恋万花-丛雨
python _rigcheck/run.py table rigcheck-dist   # 6 红：之前是 0（不是干净，是没查）
python _rigcheck/run.py toollint .        # 新增 0
python _rigcheck/run.py docslint .        # 0 问题
python _rigcheck/run.py selftest          # 48/51；3 红是 manifest 字段契约存量（deliver_rc/gate_refreeze/ledger_metrics），与本轮无关
```

`_rigcheck/testdata/scan_asset_golden.json` 按新字段重生成（整段快照，162 项回归全绿）。

## 五、边界：这轮没做的

- **不改 `asset.json`**：`status` 仍是冻结交付事实；要改它得重跑 `deliver --poses`，会洗 known_limits，不属显示层。
- **不批量写 25 处 fact 漂移**：`table --write` 能修，但小春 `joints` 73 与 35 是两种口径（总骨 vs DEF 骨），先拍板再写，别用生成器把语义问题抹平。
- **不碰 8 件资产本身**：它们仍是 `DEFORM_FAIL_KNOWN`，标签只负责把话说准，不负责把姿态修绿。
