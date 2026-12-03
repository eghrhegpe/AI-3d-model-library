# WorkBuddy 内置 3D 生成 · 接口实测记录

> 一句话：生成侧入口实测：输入互斥、ViewType 白名单、多视图限制
> 服役：现役
> 来源：本机调用 WorkBuddy 3D 接口
> 状态：11-28 迁入

日期：2026-11-27　任务：鞍马小春 T 姿势资产生成
工具：`C:\Users\zhujieling11\AppData\Local\Programs\WorkBuddy\resources\app.asar.unpacked\resources\plugins\workbuddy-builtin\skills\buddy-multimodal-generation\scripts\buddy-multimodal-generation.py`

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

## 三角面 vs 四边面（已实测，结论已被上节修正）

三版对照（同一张 T 姿势图，只有输入组织和生成类型不同）：

| 版本 | 输入 | 面数 | OBJ 面顶点数 | 外观 |
|---|---|---|---|---|
| 拼图版 `鞍马小春_T姿态.glb` | 三视图拼成一张 | 60,000 三角面 | 全 `f v1 v2 v3` | 三视角正确，脸/手臂偏白 |
| 单图版 `鞍马小春_单图正面.glb` | 裁出的正面单图 | 59,906 三角面 | 全三角 | **背面/侧面严重发白、发丝缺失**（印证茉子报告第 3 条） |
| 四边面版 `鞍马小春_四边面测试.glb` | 同拼图 + LowPoly/quadrilateral | 22,091 三角面（GLB 三角化后） | **9,236 四边 / 3,625 三角 / 5 五边** | **三视角正确、无发白，最佳** |

结论：
- 四边面路径 `--generate-type LowPoly --model 3.0 --polygon-type quadrilateral` **有效**，OBJ 产出真四边面为主
- GLB 会被三角化（glTF 只支持三角形），拿到四边面必须用 OBJ
- 面数掉到 2.2 万（LowPoly 模式固有），反而正好落在项目"手游/网页可动 1.5–3.5 万"档
- 耗时：四边面版服务端跑了 ~20 分钟（Normal 约 3 分钟），`POLL_TIMEOUT` 后任务仍在跑，查原 job_id 即可拿到结果
- **单图正面版是唯一结构正确的单模型**，之前说它"外观最差"是预览渲染观感，不代表结构错；背面/侧面发白是单图生成的固有信息缺失，需背面补图或重贴图
- 拼图版虽然预览看着干净，但实测是三个小人拼在一起，**不可用作绑骨输入**
- 四边面路径本身有效，但要配合**单图输入**才有意义（`单图+四边面` 版 job `1517908555960565760` **已出结果**，读数见下）

**单图+四边面实测补档（2026-11-28 17:20，job `1517908555960565760`，产物 `千恋万花-鞍马小春/_gen_quad_single/`）**：

| 指标 | 读数 | 对照 |
|---|---|---|
| 面数 | 8,256 面（**5,188 四边 / 3,066 三角 / 2 五边**，四边占 62.8%；等效 13,448 三角） | 拼图+四边面版 9,236 四边 / 3,625 三角，后者面数更高 |
| 连通块 | **5**（主块 97.6%，四个 <100 点小块 64/64/18/18） | 同批 T 姿 Normal 版只有 2 块（主块 99.9%） |
| 边界边 / 非流形 | **19 / 14**（焊 0.1 mm 后不变） | T 姿 Normal 版 0 / 0 |
| 造型 | 单个完整角色，T 姿、头发/身体/手/腿齐全，无发白无破碎 | 拼图+四边面版是三个小人拼一起，不可用 |

⇒ **结论（回答"能不能拿到教程那种可拆四边面"）**：拿到的是**带三角和五边混合的 62.8% 四边面**，且带 5 连通块、19 边界边、14 非流形——**不是教程 P2 那种干净、循环边贯通的一体四边面**，插循环边摘部件的前提依旧不成立。这条与 `011` §6 补档的"官方 API 当时没有 P2"咬合：**我们这个接口能出四边面，但出不了能拆的四边面**。它能用的场景是"省面 + 观感好"（单角色、面数落在手游档），不是"拆件"。要复现教程拆件，仍需先拿到 P2 原生网格，那是另一条独立实验。

项目标准（`002-ASSET_STANDARD.md` §5）：乱三角只能静帧；可动交付要走自动拓扑重构 + 重展 UV + 烘 diffuse/normal。
四边面版若要做可动交付，仍需检查关节处循环边（至少 3 圈）。

## 本次产物

- `Character_reference_sheet_with_2026-11-27T13-15-36.png`：由原三视图经 ImageGen 改成的 T 姿势三视图（脸朝前、双臂水平）
- `T姿态_正面/侧面/背面.png`：从拼图三等分裁出的单视角图
- `鞍马小春_T姿态.glb`：拼图输入 + Normal，60,000 三角面 → **3 个小人，不可用**
- `鞍马小春_单图正面.glb`：单图输入 + Normal，59,906 三角面 → **唯一单模型，但背面发白**
- `鞍马小春_四边面测试.glb` + `_OBJ.zip`：拼图输入 + LowPoly/quadrilateral，22,091 三角面 → **3 个小人，不可用**
- `blender_check.json` / `blender_灰模_front|side|back.png`：blender -b 拓扑体检证据（613 壳、三峰 x 分布）
- `鞍马小春_预览.png` / `_单图正面_预览.png` / `_四边面_预览.png`：三版服务商渲染图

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

调用形态（`_rigcheck/gen3d_drive.py` 已封装 `--ref-url` / `--multi-view`）：

```
python _rigcheck\gen3d_drive.py --ref-url "https://.../front.png?sharecode=XXXX"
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
