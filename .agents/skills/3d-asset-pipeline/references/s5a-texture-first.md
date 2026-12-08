# S5a · 网页贴图 / PBR（整模 UV 后，或拆分件直接贴图）

## 这张卡解决什么

在 Tripo Studio 网页版给**已验收的整模 UV**或**已封闭的拆分件**生成首版贴图 / PBR，落盘后交给 S5 本地精修。
**本卡只贴图、不重展 UV**——整模的 UV 来自上一张卡 [s4a-smart-uv](s4a-smart-uv.md)。
两类件直接进本卡：①**单文件多 part** 的拆件（贴图会给每件出 UV，莲 103 件实测 103/103 带 UV，[docs/700](../../../../docs/700-lian_triangle_pipeline_review_2026-11-28.md)）；
②**N 个独立单网格件**里已经带原生 UV（`grep -c "^vt "` >0）的那些。没有 UV 的独立件先走 S4a。
生成端已直出贴图的件（自带 UV + PBR）不需要本卡的 UV 段，直接接 [s5b-texture-patch](s5b-texture-patch.md)（此判断已上移为 [s3-white-model-check](s3-white-model-check.md) §出口硬闸第 0 条），直接按 [s5b-texture-patch](s5b-texture-patch.md) 处理。

## 入口（两条，按分支对号）

| 入口 | 前置 | 要不要 UV 读数 |
|---|---|---|
| **A 整模** | [s4a-smart-uv](s4a-smart-uv.md) 停止条件四项全满足 | **要**：UV-only 件已落盘 + 本地读数过闸 |
| **B 拆分件** | [s4b-cloud-split](s4b-cloud-split.md) 完成：部件清单/边界/封闭检查过 | **直接贴图**：网页版 Smart UV 面向单网格，多部件不进 UV（[docs/730](../../../../docs/730-split_skip_uv_2026-12-02.md)） |

- A 手里没有 UV 读数路径 → **回 UV 卡**取读数，贴图这一步只贴。
- B **不需要 UV 读数**，但需要部件清单 + 封闭检查；按页面的逐部件/整体提示贴图，**按页面的逐部件提示贴图**。
- 贴图建立在「已验收的整模 UV」或「已封闭的拆分件」上；A 换 UV 会丢弃已有贴图，顺序不可逆。

## AI × 用户分工（贴图段）

| 环节 | 谁 | 要点 |
|---|---|---|
| 打开 Texture 面板 | 用户 | 确认当前模型就是刚验收 UV 的那版 |
| 核对引导图 | 用户 | **使用生成模型时的同一张参考图**（默认可能已载入，务必确认，别串台） |
| 分辨率档位 | 用户 | 按下表；拿不准时 AI 给推荐再确认 |
| PBR 四件套 | 用户 | Base Color / Normal / Roughness / Metallic（**不是 obj/mtl/fbx/glb 那种格式套**） |
| Edit / Magic Brush | 用户 | 只作用于当前视角覆盖的表面；背面要转过去单独修 |
| Remove Lighting | 用户 | 按用途选开/关；两版都想要就出两版 |
| 导出模型 + 贴图 | 用户 | GLB 优先；素模交换用 OBJ；FBX 只在引擎点名时导 |
| 归档 / 命名 / 四同步 | AI | 见 [export-naming](export-naming.md) |
| 本地复读 | AI | `glb_uv_peek` + `glb_texture_peek`；贴图 PBR 槽位/尺寸/2 的幂/外链闭合 |

## 出发前 AI 必须确认的三件事

1. **要 PBR 四件套还是只要底色**——决定 Texture 生成几件、本卡收口标准；
2. **分辨率档位**（4K 常规 / 8K 特写 / 2K 原型，按下表）；
3. **Remove Lighting 开还是关**（游戏动态光照→开；渲染/VFX 保留风格化光照→关；两版→都出）。

## 硬前提（违反即停）

- 贴图只贴在**已验收的整模 UV** 或**已封闭的拆分件**上；A 没有 UV 读数就开贴图 = 跳过闸门；B 不要求 UV 读数，但要求拆分/封闭检查过。
- 分辨率不是越高越好：先看 UV 利用率与目标平台，再定 2K/4K/8K。
- 分辨率救不了几何：非流形 / 翻面 / 缺件回 S3，4K 只会把缺陷放大。
- 已绑权重的资产 UV 保持冻结；换 UV 会丢弃贴图。

## 网页版逐步操作

1. 左侧面板 **Texture** → 核对引导图：**使用生成模型时的同一张参考图**（默认可能已载入，务必确认）。

   **实测坑（2026-12-08，整模 v2）**：页面自带的四个参考图是**锁定态**（缩略图右下有锁标），它们指向生成时的签名 URL，过期后点「生成贴图」会弹 **「请重新上传图片或刷新页面」**，刷新无效；而且此时任务会**落到右侧面板里另一件资产上**（本次误扣 30 积分做出一张无关角色的 8K 贴图，面数 46,272 ≠ 29,121）。
   → 判定与处置：**先看 HUD 面数是不是目标件**；参考图带锁就切到第一页「图片」把本地参考图**重新上传**（单片 `mv0_front.jpeg` 就够，2×2 网格可逐张补满），再核对按钮价签后提交。**别在带锁参考图上直接点生成**。
2. 按下方决策表选分辨率；再决定是否去光照。
3. 需要 PBR 就生成四件套：**Base Color / Normal / Roughness / Metallic**。
4. **Edit / Magic Brush** 只作用于当前视角覆盖的表面；背面要转过去单独修，不能指望一次刷完整圈。
5. 保留 **Remove Lighting 开 / 关两版**贴图：前者作平整底色，后者补回细节，供 S5 叠加手绘质感。
6. 导出模型 + 贴图，按 [export-naming](export-naming.md) 归档改名。
7. **本地复读**（落盘后立刻跑，别等用户催；读数与岛分色图落 `reports/uv/<资产>/`，控制台 UV 页直接可见）：
   （`<资产>` = 资产目录名，如 `千恋万花-丛雨`；下同——反引号围栏内照抄替换，别在 shell 里保留尖括号）
   ```cmd
   python _rigcheck\glb_uv_peek.py x.glb --json _rigcheck\reports\uv\<资产>\x_uv.json --uvmap _rigcheck\reports\uv\<资产>\x_uv.png
   python _rigcheck\glb_texture_peek.py x.glb   # PBR 槽位 / 尺寸 / 2 的幂 / 外链闭合
   ```
   读数与 UV 件不一致（岛数跳变、材质数暴涨、贴图外链未闭合）→ 先查导出是否选错版本/丢贴图，再进 S5。
   主判词：`NO_IMAGE` / `EXTERNAL_IMG` 必须处理；`PBR_INCOMPLETE` / `NON_POT` 按「是否要 PBR」决定修或记 `known_limits`。
8. 登记进 `asset.json.files`，四视图复核后进 S5。

## 分辨率决策表

| 场景 | 档位 | 理由 |
|---|---|---|
| 原型 / 拓扑验证 | 2K | 官方默认档，最省积分，足够看颜色与接缝 |
| 常规游戏角色 | 4K | 官方称「大多数正式制作的理想选择」 |
| 主角特写 / 精修源 | 8K | 只给核心展示资产；精修完回降到 4K 或 2K |
| UV 利用率低、岛很碎 | **先回 UV 卡重展** | 图集留白多，加分辨率只是浪费像素 |
| 几何有非流形 / 翻面 | **先回 S3 修几何** | 4K 只会更清楚地暴露缺陷 |

## Remove Lighting / delight 决策

| 用途 | 开关 |
|---|---|
| 游戏（Unity/Unreal/Godot 动态光照）、多场景复用 | **开**，拿干净基础色 |
| 渲染 / VFX / CG、要保留参考图风格化光照 | **关**（默认） |
| 两种风格都想要 | 两版都出，S5 叠加 |

**delight 与 PBR 是两个独立开关，不是互斥关系**（官方 API：`pbr` 默认 true、`delight` 默认 false，两条参数各管各的）。所以「没开去光就别上 PBR」这句话要拆成两层理解：

- **能上**：delight 关着也能出 PBR 四件套，技术上不冲突。
- **该不该上**：delight=false 时 base color 里带着参考图的烘焙明暗；再叠法线/粗糙/金属进实时引擎，等于「贴图自带打光 + 引擎再打一遍光」，容易脏、发灰、失去平面感。**要进引擎才补 PBR，且应重跑一次 delight=true 的 base color**；走手搓/风格化渲染路线（本仓本条线）就保持 base color 单张，手绘质感更可控。
- 判定口径：**先问下游是引擎还是渲染/手搓**，再决定 delight 与 PBR；不要因为「想更专业」就硬加四件套。

## 贴图参考图失效（缓存/时效假设，置信度中）

症状（2026-12-08 实测两次）：贴图页自带四张参考图带**锁标**，缩略图点开**还能看**（1024×1024 正常出图），但点「生成贴图」弹 **「请重新上传图片或刷新页面」**，刷新、重进 URL、从侧栏进都无效；此时若强行提交还会**落到另一件资产上**。

- 观察：参考图的签名 URL 是 16:25 生成、22:xx 失效；中途经历过 Chrome 重启（swiftshader 恢复）、多次 navigate、长时间停在别的页面。
- 假设：`?auth_key=` 这类签名有有效期（参照 F9「下载的 CDN 图打不开」同源机制），过期后**服务端取不到图**，而客户端缩略图仍命中浏览器缓存 → 表现成「图看得见、生成不认」。
- 判别（30 秒）：缩略图能放大预览但提交报该 toast → 判缓存/时效失效，不是模型或 UV 问题；若缩略图都 404 则判资产本身坏。
- 处置：切回第一页重新上传本地参考图（一张正面即可），再提交；**别在带锁参考图上反复点**。
- 待验证：换一台机器/换账号在同一时间点复现，可区分「URL 时效」与「浏览器缓存」；结论未定前不写成定论。

## 成本提醒（贴图段）

- 纹理 API 四档 fast / standard / HD / 8K 价格不同，8K 最贵；网页版生成前会显示消耗。
- **网页价签实录（2026-12-08）**：`生成贴图` 按钮价随分辨率走——**2K 10 积分 / 8K 30 积分**，生成约 60 秒，结果是**新建一张资产卡**（不覆盖白模）。
- **2K 直出只有一张 baseColor**：`run.py texture` 读数 `materials=1 textures=1 images=1`、2048×2048 POT✓，但 `PBR 槽位缺失 {metalRough,normal,emissive,occlusion}` → 主判词 `PBR_INCOMPLETE`。要 PBR 得再走 PBR 生成/贴图放大，别在导出件上假定有四件套。
- **UV 件/贴图件的名字会被 `genintake` 再补一个 `-v1`**（`x-v2-uv` → `x-v2-uv-v1`、`x-v2-2k` → `x-v2-2k-v1`）；落盘后按 [export-naming](export-naming.md) 手工改回，并把 `_provenance.json` 里 `fbx`/`obj`/`glb`/`member`/`origin` 同步替换。
- 先用低档跑通 UV 与接缝，再决定是否升档，避免把积分烧在废布局上。

## 四视图观感复核（S5a 落盘后、进 S5b 精修前）

> 归属：本表属 **S5（贴图）**。落盘文件名 `S5贴图观感.json`（2026-12-06 由 `S3.5检查.json` 改名，读侧兼容旧名）。

贴图落盘后**必做**：渲带材质四视图，与参考图同框，逐项问用户。**AI 不出观感结论**，
回答三态（完整 / 有嫌疑 / 不确定）写回 `S5贴图观感.json` 的对应 `fv_*` 项——**单勾拆逐项**（旧 `fourview` 汇总项已废，写回端点会拒），
每项一个 `id`，别用一个「四视图」笼统过。

```cmd
python _rigcheck\run.py shots --glb x.glb --outdir <资产>\.work\shots        # 带材质标准三视图（docs/110 只渲不判）
```

多档/多版同框用 `viewcompare`，命令与参数见 [viewcompare](viewcompare.md)（`--mode tex --views front,back,side,q34`）。

**期望产物（两条命令各出一张，并排给用户看）**：
- `shots` → `<资产>\.work\shots\<glb文件名>_grid.png`（带材质三联拼图）；不带 `--outdir` 落 `_rigcheck\reports\shots_<glb文件名>\`；
- `view_compare` → `<资产>\.work\viewcompare\view_compare_grid.png`。
出图后 `dir` 两个 outdir 确认 grid 落盘，缺图 = 没跑成功。

### 可勾选清单（判据收口自 head-part-texture / tutorial-texture-routes / s4a-uv-area-budget）

**这张表是五项观感的唯一清单**（`s5b-texture-patch` 只引用不复制；改判据只改这里，R41-F1）。

| # | 检查项 | id（写回 S5贴图观感.json） | 判据口径 |
|---|---|---|---|
| 1 | 接缝错位 | `fv_seam_slip` | 四视图上领口/袖口/裙摆接缝处有无可见错位开口（`seam_slip.py` 数值佐证） |
| 2 | 颜色跑位 | `fv_color_shift` | 同一部件在正/侧/背/q34 各视图颜色是否一致，别单视角过就放行 |
| 3 | 串色（非对称互叠） | `fv_crosstalk` | 发→脸/脖子、肩部白羽片这类跨壳串白/串色；**非对称**互叠才算嫌疑，左右对称的不算（docs/721/727） |
| 4 | 糊（低密度岛合计面积） | `fv_blur_area` | 「会糊」必须带**合计占表面面积**口径，不数「几个糊岛」（docs/119 末节口径修正）；超面积再谈扩 UV 或写 `known_limits` |

| 5 | 四视图一致性 | `fv_fourview_consist` | 整圈四视图拼起来部件、花纹、分色是否同一版，防单视图碰巧过得去 |

> 糊/串色的分流判别：**布局性**（岛碎、利用率低）→ 回 [s4a-smart-uv](s4a-smart-uv.md) 重展；**几何性**（碎壳脸，docs/721）→ [head-part-texture](head-part-texture.md) 或回生成端局部重绘。先跑 3D 连通壳计数再选路，重出整件是抽卡。

「有嫌疑」项写回对应 id 的 `status=partial` + `detail` + `how`；「不确定」标 `partial` 留用户再定。
数值侧（岛数、材质数、外链闭合）仍只认 `glb_uv_peek` / `glb_texture_peek` 读数——目视清单是观感层，不替代读数闸门。

**UV 重排后的重烘**：除本清单外，再按 [visual-regression-probe](visual-regression-probe.md) 做改前 / 改后同帧对比；
它只报变化，不判改善 / 回归，也不替代本清单。当前为候选流程，不是闸门。

## 停止条件（全满足才进 S5）

- 贴图落盘，分辨率档位与去光照开关写明；
- PBR 四件套（或明确的「只要底色」）与引导图已核对；
- 本地复读：`glb_uv_peek` 岛数与 UV 件一致；`glb_texture_peek` 无 `NO_IMAGE` / `EXTERNAL_IMG`，其余判词已记录并处置；
- **四视图观感清单五项逐项问过用户**，有嫌疑/不确定项已写回 `S5贴图观感.json` 各 `id`；
- 归档命名四同步完成。

不过 → 回 UV 卡或 S3 补齐，再进 S4。

## 官方来源（贴图段）

- [纹理与 PBR 产品文档](https://www.tripo3d.ai/zh/product-doc/module-post-processing/texture-pbr) — 2K/4K/8K 口径、去光照、PBR 四图
- [Texture v3.5 API 文档](https://developers.tripo3d.ai/zh/models/texture) — 质量档、delight 默认行为、按部件重贴
- [P2.0 游戏角色流程](https://www.tripo3d.ai/zh/tutorials/mesh-game-character-p-2) — 阶段 C：UV → 纹理 → PBR → 绑骨
