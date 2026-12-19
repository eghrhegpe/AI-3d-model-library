# WorkBuddy 内置 3D 生成 · 接口实测记录

> 摘要：生成侧入口实测：输入互斥、ViewType 白名单、多视图限制
> 服役：现役
> 来源：本机调用 WorkBuddy 3D 接口
> 状态：11-28 迁入

日期：2026-11-27　任务：鞍马小春 T 姿势资产生成
工具：`C:\Users\<user>\AppData\Local\Programs\WorkBuddy\resources\app.asar.unpacked\resources\plugins\workbuddy-builtin\skills\buddy-multimodal-generation\scripts\buddy-multimodal-generation.py`

## 定位

本文只管**生成侧**（图片 → 网格）。生成之后的绑骨/形变/验收走 `AGENTS.md` + `docs/001-RIGCHECK.md`。
与 `006-AI_PIPELINE_NOTES.md` 的关系：那篇是 Tripo/forge 流水线调研，本文是**本机 WorkBuddy 自带接口**的实测约束。

## 接口硬约束（全部实测踩过）

| 约束 | 实测结果 |
|---|---|
| 输入三选一 | `--image-url` / `--image-base64` / prompt，**必须有一个**；只给 `--multi-view` 会报 `MISSING_INPUT` |
| Prompt + MultiViewImages | **互斥**，同时给报 `Prompt和MultiViewImages不能同时存在` |
| ViewType 合法值 | `[back, left, right, top, bottom, left_front, right_front]`，**没有 `front`**（正面用主图传） |
| MultiViewImages 的图片 | 必须是**公网可下载 URL**；`data:image/png;base64,...` 报 `url地址不合法，无法下载` |
| 本地图尺寸 | 128~5000px；base64 ≤6MB、URL ≤8MB。命令行有长度限制，base64 需写 Python 驱动脚本 `sys.argv` 注入 |
| 凭据 | `clientTempToken` 有效期约 15 分钟；长轮询中会 401 过期，需重新取，再**只查原 job_id** 不重提交 |
| 面数 | `--face-count 60000` 实际产出正好 60,000 三角面；默认 50 万会让存量资产的 84,148:1 面骨比重演 |
| PBR | `--enable-pbr` 出 4 张贴图（diffuse/metallic/normal/roughness），GLB 35.9 MB |
| 计时 | Normal+PBR 约 3 分钟；LowPoly+quadrilateral 超 10 分钟仍未完成（600s 轮询上限会 `POLL_TIMEOUT`，任务继续在服务端跑） |

## ⚠️ 拼图输入 = 产出三个小人（2026-11-27 blender -b 实证，用户直觉正确）

**推翻先前判断**：曾以为预览里的三视角是"服务商渲染的展示图"，实际是**三个独立几何体**塞在同一个 GLB 里。

证据（`blender -b` 读顶点 x 分布 + 灰模渲染）：

| 版本 | X 直方图 | z 高度 | 结论 |
|---|---|---|---|
| 单图正面 `鞍马小春_单图正面.glb` | **单峰**（x -0.35~0.34） | 0.29m | **1 个模型** ✅ |
| 拼图 `鞍马小春_T姿态.glb` | **三峰**（x -0.58/-0.1/+0.57） | 0.45m | 3 个小人 ❌ |
| 拼图+四边面 `鞍马小春_四边面测试.glb` | **三峰**（x -0.7/0/+0.7） | 0.48m | 3 个小人 ❌ |

拼图版 glb 的 OBJ 连通分量 613 壳、GLB 4863 壳，就是三份几何体+碎片叠加；灰模正面看是三个并排小人。
**所以三视图拼图绝对不能喂单图接口**——它不是"省事的多视图"，而是让服务把三个小人各建一遍。

**正确做法**：从拼图裁出单张（如 `T姿态_正面.png`），单独喂给 `--image-base64`；
多视图接口（ `--multi-view`）只收公网 URL，本地图进不去，所以本机只能用裁切单图。

## 三角面 vs 四边面（旧实测，已移历史档）

- 结论：该接口能出四边面，但拿到的是混合面（约 62.8% 四边 + 三角/五边）且带多连通块与边界边，**不是能直接拆件的干净四边面**；拼图输入产三个小人不可用，必须单图输入。
- 三版对照读数与产物清单见 `_archive/004-GEN_SIDE_NOTES-history_2026-12-19.md`。

## 补档 2026-11-29：Prompt 与图片也互斥 · 多视图本地图走公网直链

### 1. 互斥关系比原记录更严

原文只记了「Prompt + MultiViewImages 互斥」。实测还多一条：

```
Prompt和ImageBase64、ImageUrl不能同时存在。   （job a59fec45，提交即拒，不扣额度）
```

即 **Prompt 与任何图片输入都互斥**，不是只跟多视图互斥。后果：**单图模式下没有任何文字补偿手段**——
想靠 prompt 说「帽子是扁的别做成桶」这类深度歧义纠正，走不通。

> 好消息：这类互斥在**提交阶段**就被拒（`GENERATION_FAILED` + 明文原因），不消耗信用点，可以直接试。
> 真扣点数的是「提交成功但结果不合格」。

### 2. 多视图的本地图解法：发布成公网直链

`--multi-view` 的 `ViewImageUrl` 必须是**公网可下载 URL**（`data:` base64 报「url地址不合法，无法下载」）。
本机没有公网 IP、匿名图床基本不可用（实测 0x0.st 500 / catbox 000 / tmpfiles 000；国内站点可达但都关了匿名上传）。

**可用解法**：把三张单视角图放进一个最小静态目录，用 `workbuddy_sites_deploy` 发出去，拿带 sharecode 的直链。

1. 目录只放三张图 + 一个 `index.html`（静态站点要求），例 `.work/mv_publish/{front,side,back}.png + index.html`
2. 发布（`language=static`，`domainPrefix` 取英文短 slug）
3. 直链**必须带 sharecode**，否则 403：`https://<prefix>.app.workbuddy.host/front.png?sharecode=XXXX`

实测（2026-11-29 百可花）：

| 请求 | 结果 |
|---|---|
| `/front.png`（不带 sharecode） | **403** `text/html` |
| `/front.png?sharecode=XXXX` | **200** `image/png` 673,653 B（字节数对得上） |

**发布后必须验一张图**：`curl -o /dev/null -w "%{http_code} %{content_type}"`，确认 200 + `image/png`。
只看「发布成功」的提示不算数——服务端抓不到图，多视图会退化成单图或直接失败。

调用形态（`_rigcheck/tools/rig/gen3d_drive.py` 已封装 `--ref-url` / `--multi-view`）：

```
python _rigcheck\tools/rig/gen3d_drive.py --ref-url "https://.../front.png?sharecode=XXXX"
    --multi-view '[{"ViewType":"right","ViewImageUrl":"https://.../side.png?sharecode=XXXX"},
                   {"ViewType":"back","ViewImageUrl":"https://.../back.png?sharecode=XXXX"}]'
    --model 3.0 --face-count 60000 --pbr --out-json reports/gen/x_v2_mv.json
```

`ViewType` 白名单仍是 `[back, left, right, top, bottom, left_front, right_front]`，**没有 front**，正面走主图。
侧视角别号搞反：参考图里角色面朝画面左的侧面 = 相机在角色右侧 → 填 `right`。

### 3. 多视图的实际收益（百可花对照，同角色同参数）

单图版把**扁贝雷帽做成了白色高桶**——单视图无法判厚度，生成端按平均厚度鼓起来了。补侧面 + 背面重跑后：

| 指标 | v1 单图 | v2 多视图 | 变化 |
|---|---|---|---|
| 深度 span z | 0.511 m | **0.367 m** | 厚度收敛（帽子不再鼓） |
| 帽子形状 | 白色高桶 | **深蓝扁贝雷帽**（原设） | 修好 |
| UV 岛 | 1,795 | **1,560** | 更少 |
| texel median | 13,116 | **14,742** | 更高 |
| 连通块 / 边界边 / 非流形 | 1 / 0 / 0 | 1 / 0 / 0 | 持平 |

结论：**单视图的「配件厚度歧义」用多视图能救**（帽子、帽檐、飘带这类薄片配件最典型）。
代价是多一道发布直链的工序，但发布只需一次，同角色的多视图链接可复用。
