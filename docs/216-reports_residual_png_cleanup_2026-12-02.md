# 216 · reports/ 残余零引用图清理（214 的续片，2026-12-02）

> 一句话：**214 的续片：残余散图清理（604→599 MB）**。删根级 11-29 试验日调试 PNG ×24（15.2 MB，逐张查未跟踪+manifest 零命中+全仓零引用）；**「零引用≠可删」两条实证**——`shots_*` 按命令引用、md5 重复的 uvmap 各有独立 JSON 路径引用。子代理报的 385 MB 回现场砍到 15.2 MB
> 服役：现役
> 来源：逐条引用方回查 + `git status` 删除零改动
> 状态：12-02 建

## 一、结论先给：删 24 张根级调试图 / 15.2 MB，reports 604 MB → 599 MB

`docs/214` 收掉三大件（blend1 / 已合成帧序列 / ARP-graft 迁移）后，分片 D 批准清单里
还剩「零引用散图 ~30 MB」一项。本轮实测下来**能安全删的只有 15.2 MB**，其余三分要么已被
并行会话做掉、要么删了会打坏链——逐条见下。

| 动作 | 量 | 判据 |
|---|---|---|
| 删 `reports/` 根级 11-29 试验日调试 PNG ×24 | 15.2 MB | 逐张 `git ls-files` 未跟踪 + `backup_manifest` 零命中 + docs/脚本全仓 grep 零引用 |
| **不删** uvmap v3–v6 四张「重复」图 | （省 59 KB，放弃） | 每张被同名 `luhua_textured_vN_uv.json` 的 `uvmap` 字段引用，删了 UV 页变体面板坏链 |
| **不删** `e1_koharu/` 内 md5 重复 json、`viewer_a11y_tabpanel.json` | （放弃） | 属并行会话当日在制区（`docs/214` §三同款教训），不碰别人 WIP |

## 二、删的 24 张是什么

11-29「四方向试验日」留下的**一次性调试渲染**，文件名即用途、无一处文档引用：

- `bones_{front,back,left,right}.png` / `v2s_bones_*` / `v2s_check_*` / `hilite_*` / `isl2_*`
  —— 骨框/高亮/孤岛叠加的肉眼对照图（当时用来验 `facing` 与 `probe`，判据早已改脚本，图作废）
- `base_idle49_front` / `base_wave09_front` / `v4_idle49_front` / `v4_wave09_front`
  —— 摆姿前后对照（同族死路已由 `anim_probe mm` + GLB 轨道 span 接管，`docs/102`）
- `congyu_gui` / `congyu_gui_closeup` / `bridge_probe` / `_fangnai_legs_zoom` —— 视口截图，非交付证据

**保留的根级图**（68 张剩）：11-30～12-02 的 UI 验证截图（`dimension_*` / `render_registry_*` /
`verify_*` / `v3d_check_*` / `variant_*`）——是并行会话改 viewer 的对照证据，未过期，不动。

## 三、为什么「零引用」不等于「可删」——本轮两次收口

分片 D 子代理报「~385 MB 可删」，回现场对，**能删的缩水到 15.2 MB**，三条证伪：

1. **blend1 / anim_video 已合成帧 / ARP-graft 迁移**——`docs/214` 本日内已做，盘上不复存在，不重删。
2. **layout_now.json == layout_final.json（md5 重复）**——两文件已不在盘（`docs/214` §三复述），该项作废。
3. **「零引用」判据本身有盲区**：
   - `shots_*` 目录里的 PNG 按**文件名** grep 是零命中，但它们由 `run.py shots --glb x.glb`
     **按命令**产出、被 `docs/110` 引用为观感裁定证据——删了只能重跑 GPU 才回得来，不是垃圾。
   - uvmap 四张按 md5 是「重复」，但每张有**独立 JSON 引用路径**（§一表第二行）——字节相同 ≠ 可去重。

> 教训（`AGENTS`「行号/数字是写作快照」的同族）：**「按名字/路径 grep 零引用」是删除的
> 必要条件、不是充分条件**。真判据是「谁引用它、按什么引用、删了那条引用会不会断」。
> 本轮把子代理的 385 MB 砍到 15.2 MB，全靠逐条回查引用方，而不是信「零引用」三个字。

## 四、体积账与 git 侧

```
_rigcheck/reports/    604 MB  →  599 MB   （214 收三大件后，本轮再削根级散图）
  ├─ 文件数           1,165   →  1,141
  └─ 根级 *.png          92   →     68
```

git 侧无变化：24 张全被 `reports/*.png` 相关 ignore 规则排除、且不在 `backup_manifest.sha256` 内
（删前 `grep -c` = 0），**删除不产生任何跟踪改动**，两仓库 `git status` 对本轮删除均为空。
`git ls-files reports` 仍 540（较 `docs/214` 记的 509 增，是并行会话当日新增 json 读数，与本轮无关）。
