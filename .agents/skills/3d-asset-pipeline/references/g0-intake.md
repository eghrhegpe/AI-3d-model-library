# G0·接手 · 接手现状 / 建骨架 / 查重

## 入口

接手任何资产第一步都是**查这活干过没**，别重跑。三条命令覆盖三种入口：

| 意图 | 命令 | 出口 |
|---|---|---|
| 单资产现状（阶段/版本链/known_limits/该读什么） | `python _rigcheck\run.py brief . --asset X` | 已登记 / 未登记判断 |
| 全树现状（秒级，不开 Blender） | `python _rigcheck\run.py status` | `reports/status.json` 刷新 |
| 建全新角色目录骨架（别手搓 mkdir） | `python _rigcheck\run.py new-asset X [--source tripo3d-p2] [--dry]` | 标准目录树 |

散件/zip 待认领（归属未定先扫一眼）：`python _rigcheck\run.py intake [--file x.zip]`（docs/122）。

## 目录形状（docs/138 v2 / 002 / 740）

资产拆两个根：**资源区**（`rigcheck-assets`，生成侧不变量）+ **成品区**（`rigcheck-dist`，S4 起日记与权威台账）。

```
资源区 rigcheck-assets/X-角色名/
├─ 说明.md                 ← G0–G4 生成侧日记（旧别名 S0–S5）+ 指向 docs 的报告
├─ 主服装/ (如 校服/)       ← character_art 顶层主服装
├─ 旁套服装/ (如 私服/)     ← refs.outfits.<服装> 登记
│   ├─ 参考图/{权威源立绘,三视图输入源,整件三视图,分件图,补充参考,选稿池}
│   └─ 生成源（tripo3d-p2）/智能网格/v1..v4/
└─ .work/                  ← 脚本/废版/报告，不进 git

成品区 rigcheck-dist/X-角色名/
├─ asset.json              ← 唯一权威台账：交付指针 + 阶段指针 + refs.outfits
├─ 说明.md                 ← S4–S6 日记
└─ <服装>/绑定工作区（<生成线>）/ ← .blend/.glb（字节挂 Release）
```

## 多服饰特别提醒

主服装在顶层、`refs.outfits` 只登记旁套时，参考图页会把主服装图漏进旁套 tab——
已修（docs/716 `implicit_main_outfit`），但接手时仍要确认 `refs.outfits` 含所有服装键，
否则视图归属会错。第二套立绘登记用 `manifest.py --ref-view 服装.character_art=REL`（docs/715）。

**第二套新服装进门先注册再收件**：建服装层 → `manifest.py --ref-view <服装>.character_art=REL`
把 `refs.outfits` 建上 → 再收参考图/生成件。`genintake` 的 `--dst` 必须带 `<服装>/` 前缀
（`--dst "<服装>/生成源（tripo3d-p2）/智能网格"`）；多服装资产把生成源落资产级会被
`layout_audit` 判 A2 硬红，且变体读数与服装归属分不开（docs/713/715）。

**一条命令收流程**：`python _rigcheck/outfit_new.py <资产> <服装> --art <权威源立绘> [--extra <补充参考> ...] --write`
（默认干跑；建 `<服装>/参考图/{权威源立绘,三视图输入源}` + `.gitkeep`，把混放立绘迁入并登记 `refs.outfits.<服装>.character_art`；
也可走 `run.py outfit-new ...`）。旧账 `checks.*_note` 为 str 导致登记被契约拦住时，先 `manifest.py --asset <id> --out <asset.json> --repair-notes`。

## 停止条件

- `brief` 显示「已登记」→ 跳过生成批，直接读 known_limits 与阶段指针。
- `status` 出现 `GEN_SRC_MISSING` / `DELIVERABLE_MISSING` 红旗 → 先修指针，再往下走。
- 目录形状不符合上述（生成源塞进主根、服装层没建）→ 先 `new-asset --dry` 看标准树。

## 详读指针

`docs/003` 状态机（G0–G4 / S4–S6；历史 S0–S6）· `docs/138` 存储 v2 · `docs/142` E6（new-asset）·
`docs/705` §四（brief 查重）· `docs/715/716` 多服饰断点 · `docs/002` 资产标准。

## 对用户怎么说（口径句）

- 开口先答三件事：这活以前做过没有、现在到哪一步、下一步建议做什么。
- 做过就直说「之前已经做过，现状是……，卡在……」；没做过就说「这是新资产，接下来先建目录、做参考图」。
- 记录里写的生成源或交付件找不到时照实说：「记录里写的文件不在，要先修记录再往下走。」

措辞按 [voice](voice.md)。
