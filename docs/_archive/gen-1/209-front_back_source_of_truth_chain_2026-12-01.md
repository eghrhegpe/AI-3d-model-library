# 209 · 前后端职责边界与事实源传递链审计（2026-12-01）

> 一句话：**前后端事实源传递链审计**：主服装被推导三次，`_refimgs` 不看 `files.primary_outfit` + 前端二次退档 → 实测 5 个资产顶栏「校服/和服/常服」而参考图页显示「默认」。接回声明名 + 删二次选主服装 + `toollint/outfit-source` 静态闸；对拍 8/8 对齐
> 服役：证据
> 来源：toollint 静态闸 + 后端函数对拍
> 状态：12-01 建

> 缘起：用户「说起来前后端职责清晰吗，担心事实源分裂在传递过程」。
> 承接 `docs/198`（多服饰单一事实源接管）与 `docs/208`（刷新不统一审计）。
> 本轮不猜，直接用磁盘数据调用后端函数逐跳比对——**确实裂了，而且是用户可见的裂**。

## 一、结论

**职责边界总体清晰**（后端判归属、前端只显示），但同一个概念「主服装」在传递链上
被推导了**三次**，其中两次不看 `asset.json` 的显式声明。实测 7 个已声明
`files.primary_outfit` 的资产里，**5 个在参考图接口退化成「默认」**，
前端再做一次退档 → 顶栏显示「校服/和服/常服」，参考图页显示的却是「默认」那套的图。

## 二、传递链（修复前）

```
asset.json.files.primary_outfit          ← 唯一事实源（12-01 已给 7 个资产补写）
   │
   ├─→ infrastructure/registry/status_scan.py:585  rec["primary_outfit"] = primary > gen_outfit > implicit(refs)
   │      └─→ status.json → /api/status → 前端 curAsset.outfits[0] → 顶栏选择器
   │
   └─→ viewer_serve._refimgs()  primary = implicit_main_outfit(refs, base)   ← 第 1 次分裂
          └─→ /api/refimgs { auth, primary }
                 └─→ app.js:675-676  active = curOutfit∈auth ? curOutfit : (primary||auth[0])  ← 第 2 次分裂

实测（status.json × _refimgs 直接对拍）：
  千恋万花-常陆茉子    顶栏=校服   refimgs.auth=['默认']      → 页面=默认
  千恋万花-鞍马小春    顶栏=和服   refimgs.auth=['默认']      → 页面=默认
  千恋万花-马庭芦花    顶栏=和服   refimgs.auth=['默认']      → 页面=默认
  战舰少女-独角兽      顶栏=常服   refimgs.auth=['默认']      → 页面=默认
  永不枯萎的世界与终焉之花-莲 顶栏=常服  refimgs.auth=['默认'] → 页面=默认
```

根因不是 `docs/198` 修漏——198 接的是 `status_scan` 那一支；`_refimgs` 是另一支
独立读 `refs` 的存量代码，198 时没一起接。前端那次二次退档本意是「兼容 auth 里
没有当前服装的情况」，结果把分裂放大成静默错图。

## 三、修复（三处 + 一道闸）

1. **`viewer_serve._refimgs()` 接回显式声明**：函数开头读
   `declared_outfit = (aj.get("files") or {}).get("primary_outfit")`。
   - 多服装分支：`main_name = declared_outfit or implicit_main_outfit(...)`；
   - 存量单服装分支：顶层 refs 折进的槽名由硬编码「默认」改为 `declared_outfit or "默认"`。
   两分支都与 `status_scan` 同口径；未声明的存量资产仍是「默认」，行为不变。
2. **`app.js` 删掉参考图页的二次选主服装**：`active = curOutfit || null`，
   不再看 `g.primary` / `outfits[0]`。顶栏选什么就看什么；若该服装在
   `asset.json.refs` 确实没有权威登记，页面显式提示「不会自动切到别套」，
   而不是静默拿另一套的图冒充。
3. **`toollint` 新增 `outfit-source` 静态闸**：锁住三处证据
   （`status_scan` 读 `files.primary_outfit`、`_refimgs` 的 `declared_outfit` 赋值、
   `app.js` 的 `const active = curOutfit || null` 且无 `g.primary` 退档）。
   任一处回退，`run.py toollint` 直接报「主服装事实源传递链断裂」。

修复后对拍：**8/8 资产的顶栏服装 ∈ refimgs.auth**，mismatch = 0。

## 四、职责边界（修复后）

| 层 | 判什么 | 不判什么 |
|---|---|---|
| `asset.json` | 主服装、参考图权威登记、交付指针、生成源归属 | 不存派生读数 |
| `infrastructure/registry/status_scan.py` | 阶段证据、outfits 列表、gate、flags、从 asset.json 派生归属 | 不改 asset.json |
| `viewer/viewer_serve.py` | 读盘取数、按 mtime 自失效缓存、`_art_for`/`_refimgs` 派生展示用图 | 不覆盖事实源字段 |
| `app.js` | 显示、当前上下文（curOutfit/curGen）、手动选择态 | 不二次推导归属，不重算判据阈值 |
| skill 决策表 | 阶段 S0–S6/S3.5 权威 | 不是 `docs/018`，也不由前端常量定义 |

## 五、已知边界（未改，记录以免误判为漏修）

- **`STAGE_MIN` 是 UI 显示判据，不是阶段权威**。前端 `configs.js` 里的
  `{variant:2, defect:4, anim:4, uv:3.5}` 只用来给置灰 tooltip 写原因，
  阶段权威始终是 skill 决策表（见 `docs/202`/`204`）。两者靠人工同步，
  没有自动闸门——因为 skill 是自然语言流程文档，强行机器化会违反「阶段权威是 skill」。
  本轮不改它，但列在此处，避免下次审计误判成「判据双源漏修」。
- **基准立绘派生有两份实现**：`status_scan` 内联版本只产出 S0 证据阶段号，
  `viewer_serve._art_for()` 产出卡片用的 URL——输出物不同，不会同屏打架；
  启发式口径是复制的，有长期漂移风险，但当前实测选图一致。
- **gate 来源标注由前端计算**（`D.gate_mm` vs `a.gate_mm`），属纯展示标注，
  两侧数值真源都在读数/资产指针，不构成事实源分裂。

## 六、验证

- `python -m py_compile viewer/viewer_serve.py toollint.py` → 通过；`node --check app.js` → 通过。
- `python toollint.py` → `toollint/outfit-source：primary_outfit 三处同口径`，rc=0。
- 直接调用 `_refimgs()` 与 `status.json` 对拍 8 个资产 → mismatch 0（修复前 5）。
- 未改任何读数、判据数值或阶段编号；存量未声明 `primary_outfit` 的资产行为不变。
