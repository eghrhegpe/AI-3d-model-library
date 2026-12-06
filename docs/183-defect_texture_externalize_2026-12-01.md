# 183 · defect 读数的贴图外置：像素不进 JSON，证据留 JSON

> 一句话：**defect 读数的贴图外置**：工具仓 pack 22.6 MB 里 `reports/` 占 86%，最贵两件是**同一张 4096² JPEG 被 base64 内联两次**（9 MB）→ 改像素写到读数同目录、JSON 只留 `name/w/h/img`，`tex_dims` 改读 w/h，viewer 按 JSON 自身 URL 解兄弟路径。顺带纠正两条直觉：几何数组不是死重（查看器唯一渲染输入）、gzip/LFS 无收益（已压 3.4×）。存量两件 unicorn 读数 10.69→6.22 / 8.31→3.84 MB，除 `textures` 外逐键 deep-equal。遗留：**51% 读数含本机绝对路径**才是分发误会正主
> 服役：证据
> 来源：本机实跑（契约 13/13 + a11y 退回 HEAD 基线对照证明 2 红与本次无关 + CDP 真浏览器贴图 200/3.35MB）
> 状态：12-01

日期：2026-12-01 ｜ 域：工具链 / 资产仓库结构 ｜ 相关：`105`（UV+贴图面板）、`140`（查看器体检）、`149`（闸门分类）

## 一 · 为什么动

起因是「仓库为了留证据是不是设计过头了」。实测下来结论分三层，只有一层成立：

| 层 | 实测 | 判定 |
|---|---|---|
| 主仓库（本仓） | 170 个追踪件，只有 `.md` + `asset.json`；pack 1.57 MiB；6.4 GB / 484 件模型二进制全被白名单 `.gitignore` 挡住 | 不动 |
| 工具仓 `reports/` 件数 | 395 件，其中 >500KB 的只有 14 件（占 pack 17.81 MB / 19.38 MB），其余 381 件合计 1.57 MB | 「400 份文件」是体感，字节集中在 14 件 |
| 内联贴图 | 最贵两件（4.81 + 4.28 MB pack）里是**同一张 4096×4096 JPEG 被 base64 内联两次**（各 4.47 MB，md5 相同），而盘上原件一直在 `战舰少女-独角兽/.work/route_c/*.fbm/` | 这才是该削的 |

工具仓 pack 22.6 MB 里 `reports/` 占 19.38 MB（86%），即「数据」几乎全在读数；代码侧（127 个 `.py`）只占零头。

## 二 · 两条被推翻的直觉（记下来免得再撞）

1. **「文档只引用聚合数，明细是死重」——错。** 几何数组（`positions/triangles/edges/uvs`，原文 41.4 MB）是查看器唯一的渲染输入：`js/util.js` 的字段白名单 + `app.js` 读 `D.poses` 39 处。删它等于删掉「不必重跑 Blender 就能复核」这个卖点。
2. **「上 gzip / LFS」——收益太小。** 这批 JSON 已经被 git zlib 压到 3.4×（66.5 MB → 19.38 MB）。要压的只有 base64 JPEG（本身近熵，压不动），而它正是要外置的那块。

## 三 · 改了什么（工具仓三处 + 一条 ignore）

- `defect_export.py`：贴图不再内联，改成把像素写到**读数同目录**的边文件，JSON 只留 `name/w/h/img`（`img` = 兄弟文件名）。原来的 ≤8MB 上限作废——外置后像素对 JSON 体积无贡献。
- `viewer_serve.py`：`tex_dims` 原先从 base64 头解 PNG IHDR / JPEG SOF，现直接取 JSON 里的 `w/h` 判 2 的幂；`_tex_dims()` 随之删除。顺带治了一个老毛病：`碧蓝航线-独角兽` 两份读数 `b64` 本就是空串（`140` §记录为「正确跳过」），因此从来拿不到 `tex_dims`，现在能拿到了。
- `defect_viewer/app.js` `drawUV()`：按 `DATA` 自身 URL 解兄弟路径取图（`DATA.replace(/[^/]*$/,'') + encodeURIComponent(tex.img)`），不再拼 data URL。键名用 `img` 而非 `file`，避免和 `/api/datasources` 里那个 URL 字段的 `file` 撞语义。
- 工具仓 `.gitignore`：新增 `reports/**/*.jpg`（放行 `reports/unicompare/*.jpg` 两件门面图），与 2026-11-30 踢掉 346 张 PNG 同一条规矩——**证据进库，像素本地留**。

存量两份 unicorn 读数就地迁移：解出 3.35 MB 的 `tripo_rgb_99898d26-….jpg` 到同目录，两件 JSON 10.69 → 6.22 MB、8.31 → 3.84 MB。迁移前后逐键 deep-equal 校验，**除 `textures` 外其余 20+ 键一字未动**（`poses[].max_mm/over/worst` 指纹原样，不影响 `166` §八 与 `181` 的认指纹规矩）。

## 四 · 验证

- 静态：`py_compile` 两脚本 + `node --check app.js` 过；`git check-ignore` 确认边文件被挡；JPEG magic 校验解出来的像素是真图。
- 运行时契约闸 `viewer_contract_check.py --asset 战舰少女-独角兽`：**13 项全绿**（含 `?pose=` 深链、超线边表 400 行可寻址、`__V.setPose()` 写回 URL）。
- 无障碍闸 `viewer_a11y_check.py` 指同一份读数：12 绿 **2 红**（「姿态列表 listbox opts=0」「接缝形状冗余 0 条」）。**用备份还原法把 `app.js`/`viewer_serve.py`/两份读数退回 HEAD 再跑，同样 2 红** → 该读数在这两项上是既有状态，与本次无关（同资产换默认丛雨跑：14/14 全绿）。
- 真实浏览器（CDP，无头 Edge）开 `?tab=uv&data=…/defect_unicorn_tripo.json`：`performance` 资源表里 `tripo_rgb_99898d26-….jpg` **HTTP 200 / 3,352,768 B**，`#uvtex` 文案出「贴图 4096×4096（2 的幂 ✓）」。
- 服务侧 `/api/datasources`：两件 unicorn 读数 `textures=1`、`tex_dims={4096,4096,pow2:true}`。

## 五 · 遗留（下一轮再谈）

**读数里的绝对路径才是分发误会的正主**：工具仓 395 件读数里 **201 件（51%）含本机绝对路径**（`reports/pmx_survey.json` 197 处、`reports/gate.json` 62 处，每件 defect 读数的 `source/glb/probe_ref` 三字段写死 `D:\GameDev\...`）。别人 clone 工具仓，一半读数在指一台不存在的机器。治法有两条（导出侧改仓库相对 / serve 读时归一），改动面比本次大，单独一轮。
**→ 该轮已于 2026-12-02 落地**（走第一条：writer 全量 `repo_rel` + 读侧 `resolve` + 存量迁移 + toollint 规则 13 硬拦复发）：本篇量的 395 件/201 件（51%）到当日已涨成 **495 件/266 件含绝对路径**，其中 **仓内 519 处全迁、仓外 206 处按语义保留绝对**；账与验证清单见 `217-readout_path_relative_2026-12-02.md`。本篇数字保留作当时的历史读数，别再当现值引用。
