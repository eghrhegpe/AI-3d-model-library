# 选版读数坏 / 版间 Δ 坏：都不许画成「没有读数」（2026-12-06）

> 一句话：分件页的 `_selection.json` 解析失败时，前端只看到 `selection: null`，画的是「无选版读数——先跑 `variant/variant_scan.py`」，等于**让人重跑一遍覆盖掉坏件**；`_diff_*.json` 失败则整组 Δ 直接从列表消失，「这一版更差」的证据无声无息地没了。现在前者带 `selection_error` 画红条，后者留一行 `broken: true` 由前端画「⚠ Δ JSON 打不开」。
> 服役：证据
> 来源：本机实测（`TestPartmapBrokenReads` 4 条）
> 状态：已落地

## 一、分诊

| 处 | 拆前 | 页面变成 | 判 |
|---|---|---|---|
| `_selection.json` | `except: pass` → `selection=None` | 「无选版读数，先跑 variant_scan」——**给了错建议** | 修 |
| `_diff_*.json` | `except: pass` → 该项不进 `diffs` | 少一组对比，与「本来就没几组」同形 | 修 |
| `<stem>_parts.json` | `e["broken"]=True` | 前端画「读数打不开」 | 已对，不动 |
| `*_meta.json`（part_color） | `except: pass` | 少一张图，不误导 | 留 |

判据仍是 `docs/1035` 那条：兜底之后界面会不会变成「没事」。选版坏件不仅变「没事」，还主动引导用户去做一件**会毁证据**的事（重跑覆盖），这是本轮最坏的一种。

## 二、改法

`viewer_serve._partmap()`：

```python
except Exception as e:
    out["selection_error"] = f"_selection.json 解析失败（{type(e).__name__}: {e}）"

# diffs 循环里
except Exception as e:
    out["diffs"].append({"file": ".../part/<资产>/<名>", "broken": True,
                         "why": f"{type(e).__name__}: {e}"})
```

`defect_viewer/js/variant_reads.js`：`renderVariantSelection` 在「无 variants」分支前先判 `pm.selection_error`，画

> ⚠ `_selection.json` 解析失败（…）——不是「没跑选版」，修好或删掉重跑，别当成无读数

Δ 一行不用改前端：`variant_reads` 本来就对 `cachedJson` 失败画「⚠ Δ JSON 打不开：<file>」，缺的只是后端把这一行送进 `diffs`。

## 三、验收

`TestPartmapBrokenReads` 4 条（临时 `REPORTS` + 桩 `_asset_dir_ok`/`_status_asset`）：

1. 坏 `_selection.json` → `selection is None` 且 `selection_error` 含文件名；
2. 好 `_selection.json` → 有 selection、不出现 `selection_error`（别把正常路径也标红）；
3. 坏 `_diff_*.json` → `diffs` 仍有一项、`broken=True`、`file` 指回该件；
4. 好 `_diff_*.json` → 正常解析出 `worse_keys`，不带 `broken`。

全量回归 286 条全过；js 12 件全过；`docs_lint` 0 问题。

## 四、剩下的（记债，不修）

- `_partmap` 的 `*_meta.json` 坏件仍然静默跳过：归属键坏了就归不到这张图，页面上「没有这张图」与「有图但 meta 坏」同形，但后者不改变任何判词，且修法是重渲，不动。
- `/api/refimgs` 的 `dir` 已过白名单；`_refimgs` 内部读目录失败回空表，前端画「本资产无参考图」——同样是「读失败 ≡ 没有」，但参考图缺失不影响任何判词，记债。
- `/api/intake` 的 `risk_lines` 正则近似兜底仍 fail-open（`intake_watch` 导入失败才触发）。
