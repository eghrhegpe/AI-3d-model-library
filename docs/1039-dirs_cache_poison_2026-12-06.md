# 资产目录表读失败：不许占住 60 秒缓存，原因要挂在状态页上（2026-12-06）

> 一句话：`_asset_dir_names()` 读 `status.json` 失败时把空表**写进 60s 缓存**——一次半截写盘就让接下来一分钟的 `/api/datasources`、`/api/intake` 把每份读数判成「无归属」（页面显示「其他资产」），且 status.json 修好也不自愈；现在失败只记错、不动缓存，原因挂到 `/api/status` 的 `dirs_error`。
> 服役：证据
> 来源：本机实测（`TestAssetDirNamesCache` 3 条）
> 状态：已落地

## 一、为什么这条比「显示成空」更坏

`_asset_dir_names()` 是 `/api/datasources` 与 `/api/intake` 判「这份读数属于哪个资产」的唯一来源。它返回空表时：

- 读数列表本身还在，`asset` 字段全 `null`；
- 前端把 `null` 归到「其他资产」，用户看到的是「我的资产读数都跑到别的资产下面了」，不是「后端读盘失败」；
- 更麻烦的是**缓存中毒**：`_DIRS_CACHE[:] = [now, names]` 把 `[]` 连同时间戳写进去，60 秒内不再重读。`run.py status` 是原子写（tmp+rename）时不该有半截文件，但只要发生一次（手工写、盘满、并发），后果被放大成一分钟。

## 二、改法

```python
except Exception as e:
    _DIRS_ERR = f"{type(e).__name__}: {e}"
    print(f"[status] 资产目录表读不出（{_DIRS_ERR}）——沿用上次缓存（若无可空表）", file=sys.stderr)
    return _DIRS_CACHE[1] if _DIRS_CACHE else []      # 不写缓存
_DIRS_ERR = ""
_DIRS_CACHE[:] = [now, names]
```

- **失败不写缓存**：下一次请求重新读，修好即刻恢复，不用等 60 秒。
- 有上次好结果时沿用旧表（fail-soft），没有则空表——但两条路径都会在 stderr 留一行。
- `/api/status` 的响应加 `dirs_error`（`None` 或原因串）。这一页本来就展示整棵树的状态，把「归属为什么全是 null」的原因放在这里，比让人去翻 `serve.log` 直接。

## 三、验收

`TestAssetDirNamesCache` 3 条（每条都先清缓存、测后恢复全局）：

1. 坏 `status.json` → 空表、**缓存仍为空**、stderr 有「资产目录表读不出」、`_DIRS_ERR` 非空；
2. 坏 → 修好 → 第二次请求立刻读到 `["甲","乙"]`（拆前要等 60s），且 `_DIRS_ERR` 清空；
3. 正常 `status.json` → 返回目录名、不往 stderr 写东西、缓存写入。

## 四、没做的与理由

- **没有改 `/api/datasources` 的响应形状**（现在是裸数组）：加 `warning` 字段要把它改成对象，前端三处消费点都得跟着改，收益低于风险。`dirs_error` 走状态页已经能让排查者看到原因。
- `_status_asset()` 坏文件 → `None` 仍然保留：它等价「该资产没状态」，影响服装 tab 的显隐，属「降级但可见」，且每次富化都会重试（不吃缓存）。
- `/api/intake` 的 `risk_lines` 正则兜底仍是 fail-open（少报风险），触发条件是 `intake_watch` 导入失败，概率低，记债。

## 五、摸排小结（viewer_serve 请求期）

| 端点/函数 | 读失败时的行为 | 分诊 |
|---|---|---|
| `/api/status` | 500 + 原因 | 正确 |
| `/api/obj-three`、`/api/area3d` | 500 + 原因 | 正确 |
| `_uvreports` / `_texreports` | 本轮改：全坏写 `error` | 已修（1038） |
| `_asset_dir_names` | 空表 + 缓存 60s | 本轮改（1039） |
| `_status_asset` | `None` | 可见降级，留 |
| `_glb_bbox` / `_uv_hot_view` | `None`（热区图不画） | 可见降级，留 |
| `do_POST` 顶层 | 500 + 原因 | 正确 |
