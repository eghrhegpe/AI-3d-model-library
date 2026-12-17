# UV / 贴图读数全坏时报红，而不是「本资产没有读数」（2026-12-06）

> 一句话：`_uvreports` / `_texreports` 逐份 `except: pass`，全坏时返回 `reports: []`——前端只在 `error` 非空时才画红条，于是「读数全坏」与「没有读数」在页面上完全同形；现在全坏时把 `error` 写上，部分坏时保留好读数、只落 stderr。
> 服役：证据
> 来源：本机实测（`TestViewerReportsAllBad` 3 条）
> 状态：已落地

## 一、形态

```python
# 拆前
for fp in ...:
    try: out["reports"].append(...)
    except Exception: pass          # ← 全坏时 reports=[]，error=None
return out                          #   前端：空页 + 「没有读数」
```

`_uvreports` 稍好一点（还会 `print` 到 stderr），但 `_texreports` 连日志都没有。两者都遵循「单份坏读数不该带走整页」的合理原则——问题在于**全坏**这个边界没人管。

## 二、改法

- 逐份失败收进 `skipped`（文件名），stderr 保留原因；
- `if skipped and not out["reports"]`：写 `error = "N 份读数全部解析失败（如 a.json）——不是「本资产没有读数」，修好或删掉重导"`；
- 只要还有一份好读数，`error` 保持 `None`——不把有数据的页面判红。

这条选择是刻意的：`error` 的语义是「这页没有可信内容」，不是「这页有部分是坏的」。

## 三、验收

`TestViewerReportsAllBad` 3 条：

1. UV 目录只有坏 json → `reports == []` 且 `error` 含「全部解析失败」「a.json」；
2. UV 一好一坏 → 好读数保留、`error is None`；
3. texture 目录只有坏 json → `error` 同样说出口。

## 四、一次自己踩的坑（值得记）

第一版补丁用 `except Exception:\n  pass\n  return out` 当锚点，结果匹配到了 `_partmap()` 里同样形状的 except——把「贴图读数全坏」的判断插进了部件页函数（那里既没有 `skipped` 也没有 `reports`，只会在坏 meta 出现时抛 `NameError`）。测试当场抓到（`out["error"]` 是 None），已回退并用 `_texreports` 独有的 `_stamp_outfit(… "texture/")` 行重新锚定。

**教训：这个文件里同形状的 `except: pass` 有十几处，别拿它当锚点。** 改用函数内独有的字符串（URL 前缀、字段名）定位。

## 五、摸排还剩的（下一批）

- `_asset_dir_names()`：`status.json` 坏 → `names=[]`，`/api/datasources` 与 `/api/intake` 的 `asset` 字段全变 `null`（界面显示为「其他资产」）——想收得给 API 加 `warning` 字段，牵动前端两处。
- `_status_asset()`：坏文件 → `None`（等价「该资产没状态」）；影响服装索引与 tab，属「降级但可见」。
- `/api/intake` 的 `risk_lines` 兜底：正则近似（只认 `⚠` 开头），比 `risk_lines` 少判——会少报风险，属 fail-open，但只在 `intake_watch` 导入失败时触发。
- `_post_defect` 两处 `pass`：写盘后的通知失败，主流程已有响应，可接受。
