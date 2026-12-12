# 210 · 贴图审核：现状盘点与落地路线（2026-12-01）

> 一句话：**贴图审核现状盘点与落地路线**：判据早写全（A组S3.5人工/B组S5自动），缺的是收编——PBR槽位齐不齐、外链贴图闭合、散图尺寸全无脚本（grep零命中），全压 `S3.5检查.json` 手填。判据×脚本矩阵 + 可复用能力清单（`glbchunk`/`image_size`/`grade`）+ GUI照UV页抄的11步落点 + 最易漏的自检同步点。决策：先做 `glb/glb_texture_peek.py`+`run.py texture`
> 服役：现役
> 来源：三只读子代理并行盘点（脚本/判据/GUI架构）
> 状态：12-01 建（12-06 立为 Q6 主文档，§零 收编 195/204/1007 的分工）

> 缘起：用户要「奇思妙想一下如何解决贴图 GUI 审核任务」，随即自己点破要害——
> 「好像连 py 脚本都没准备吧，贴图要核对什么来着」。本文回答两问：
> **贴图审核到底核对什么（判据早写全了）**、**哪些有脚本哪些是空白（缺的不是能力，是收编）**。
> 证据来自三个只读子代理的并行盘点（脚本侧 / 判据侧 / GUI 架构侧），本文只做汇总与决策，不重复原文。

## 零、谁判什么：三层分工（2026-12-06 收编）

| 层 | 判什么 | 谁判 | 入口 | 判错代价 |
|---|---|---|---|---|
| **① 结构** | PBR 槽位齐不齐、外链贴图闭不闭合、尺寸/2 的幂、材质数 | **机器** | `run.py texture` | 阻断：外链断会静默填零变假读数 |
| **② 统计** | 岛数、texel 密度、覆盖率、重叠、退化、显存 | **机器** | `glb_uv_peek` | 只记录+解释，**岛数不进主判词** |
| **③ 观感** | 接缝可见性、去光照、四视图跑色、串色是不是设计还原、像不像 | **人**（AI 只渲+问+记） | `1007` 四步 → `S5贴图观感.json` | 最贵：AI 替用户说「通过」等于没审 |

**三层不能互相替代**：结构读数判「合不合规」，观感判「像不像」；数值项由探针出，观感项由人勾，
AI 的动作止于出图、逐项问、三态记录。

**判别力纪律（来自 `195` 的 16 份普查）**：

- 方法轨 `SAMPLE_FORBIDDEN` **16/16**，人人同一句 → **零信息，不进主判词**；
- 观感轨 `BLUR_MAJOR` 真树 **零命中** → 机器「糊」判据只作提示，人工清单别围着它转；
- 成本轨（材质数→draw call）是**唯一给过行动**的轨 → 结构层优先补它。

**人工清单该聚焦什么**：机器量不出的四类——接缝落在不在领口、参考图里的光有没有被烘进去、
四视图有没有跑色、串色是设计还原还是缺陷。判据原文在 skill 卡，`1007` 只管执行形态。

**三态铁律**：完整 / 有嫌疑 / 不确定；**不确定不许猜成通过**，换视角补渲或标给用户。
贴图像素不进 JSON，证据留路径与读数（`183`）。

**别做的事**：不要试图把观感层全自动化（`602` 那批「拿脚本当检查用」的翻版）；
不要把 `POT`、`overlap` 判死（对称件镜像叠放是常态），只记录+解释。

## 一、核心结论：不是从零造，是补齐 A 组的机器读数

贴图判据在本仓**早已写全**，分两层、互不覆盖：

- **B 组 · S5 三问块**（`glb/glb_uv_peek.py` 自动出码）：岛数 / texel 密度 / 材质数→draw call / 2的幂 / 显存。
  这层**早就有脚本**，门槛值单源在 `rigcheck_util.py:25-46`。判据全文见 `docs/192`§二、`docs/139`§六。
- **A 组 · S3.5 桥接**（人工核对，落 `S3.5检查.json`）：PBR 四件套 / UV 利用率 / 接缝可见性 /
  去光照开关 / 分辨率档位 / 四视图复核。判据全文见 `docs/204`§二、`web-uv-texture.md` 停止条件。

**缺的精确坐标**：A 组里「本该能机器读」的几项——**PBR 槽位齐不齐、外链贴图闭合、散图尺寸**——
判据写得清清楚楚，却**一个都没有对应的 py 脚本去出读数**，全压在 `S3.5检查.json` 手填。
手填最容易糊弄、也最不能进 GUI。所以「连 py 脚本都没准备」这句是准的，缺的是**收编**不是**能力**。

## 二、判据 × 脚本现状矩阵（哪些能机器读、哪些只能人眼）

| 判据项 | 数据源 | 现状 | 能否自动化 |
|---|---|---|---|
| PBR 四件套齐不齐（baseColor/normal/emissive/occlusion） | GLB `materials[].xxxTexture` 字节 | **全仓 grep 零命中**，`glb_uv_peek` 只认 `baseColorTexture` 当代表 | ✅ 新探针能做 |
| 外链贴图闭合（未 pack 的 `uri` 静默填零→假 0 texel 密度） | `images[].bufferView` 有无 | 现状静默填 `(0,0)`，无报错分支 | ✅ 新探针能做 |
| 尺寸 / 2的幂 / 材质数 / 显存 | 已有 `image_size()`+`grade()` | ✅ 已自动化 | 复用 |
| UV 岛数 / texel 密度 / draw call | `glb_uv_peek` | ✅ 已自动化 | 已有 |
| 散图孤儿清点 | 资产区 919 PNG+426 WEBP+148 JPG+11 BMP | `image_size()` **只解 PNG+JPEG**，WEBP/BMP 连尺寸都解不了 | ⚠️ 要扩格式 |
| UV 利用率 / 接缝可见性 / 去光照 / 四视图 | 目检 | 零脚本 | ❌ 只能人眼 |

**关键判断**：别试图把 A 组全自动化。接缝落在不在领口、四视图有没有跑色，机器判不了；
硬做就是 `602` 那批「当检查脚本用」的翻版。GUI 正确定位 = **机器读的出读数条，人眼核对给
一张带标注的渲染图 + 勾选清单**（复用 `S3.5检查.json` 的 `detail`+`how` 结构，不编造数值）。

## 三、可复用能力（别重写）

GLB 侧贴图读数已有成体系的纯 Python 工具，新脚本该调这些：

- `glbchunk.load/parse_strict` — GLB 容器唯一解析实现（R9-F5 定）
- `glb_uv_peek.image_size(blob)` — 贴图字节→(宽,高)，PNG IHDR + JPEG 全 SOF 段（含 2026-12-01a 偏移修正）
- `glb_uv_peek.grade(m)` — 三问判词，出 `verdict_code`（PASS/PASS_WITH_LIMITS/BLOCKED）
- `glbchunk.node_world_matrices / mesh_primitives_world` — 逐 primitive 世界空间取点
- `rigcheck_util` 全部阈值常量 — `UV_DRAWCALL_WARN/BAD`、`UV_ISLAND_GATE` 等单源 + `write_json()` 原子落盘

**防坑**：`glb/glb_probe.py` 名字像 peek 但是 **Blender 形变探针**，不是贴图工具，别误接。

## 四、真正缺的（按投入产出排序）

1. **PBR 槽位检查全仓空白** — normal/emissive/occlusion/sampler/flipY/KTX2 压缩零判据。**收益最确定**。
2. **`run.py` 零贴图子命令** — 26 个子命令无 texture/texgate 入口，无统一入口/目录聚合/退出码闸门。
3. **外链贴图静默填零** — 会算出假密度失真，无报错分支。
4. **散图审计空白** — 资产区 1500+ 散图无清点脚本，WEBP/BMP 解不了尺寸。
5. **POT 判定内联在 `glb_uv_peek.main()`**（462-465 行）没抽函数，复用得抄。

## 五、GUI 落地路线（照 UV 页抄，最省路径）

UV 页是唯一「纯读数表格 + 无 3D 依赖」的面板，整页照抄。变体页/形变页额外牵涉 3D 视口借用，不走那条。

| # | 文件 | 改什么 | 照抄 |
|---|---|---|---|
| 1 | `js/configs.js` | `PANESET` 插键、`PAGE_META.texture`、`STAGE_MIN/STAGE_CMD` | UV 同名四条 |
| 2 | `index.html` | rail 按钮 + `<section id="pane-texture">`（stamp+body 两块） | `pane-uv` |
| 3 | `app.js` | `TABFN.texture = () => renderTexturePane()`；写 `renderTexturePane()` | `renderUVPane()` |
| 4 | `app.js` | `applyGating` 加 `texture_reports===0` 置灰分支 | `uv_reports` 那条 |
| 5 | `viewer.css` | `.tex-*` 区块 | `.uv-q/.uv-verdict/.uv-tbl` |
| 6 | `viewer_serve.py` | `_texreports(adir)` + `do_GET` 加 `if p == "/api/texture":` | `_uvreports` + `/api/uv` |
| 7 | 取数脚本 | `glb/glb_texture_peek.py`；阈值进 `rigcheck_util` 后 `toollint --write-viewer-contract` | `glb_uv_peek` 的 REV+三问 |
| 8 | `status_scan.py` | `rec["texture_reports"]` 计数 | `:734` uv_reports |
| 9 | **`contract.json`**（最易漏） | static/dynamic testid、url_params（双向闸）、a11y.required_attrs | UV 的 12 条 + `vw-uvcv` |
| 10 | `viewer_contract_check.py` | 生成式 DOM 加进 `deferred`，加 `?tab=texture` 导航校验 | UV 第 6 条 |
| 11 | `docs/210` 本篇 + `docs/README.md` | 必须收录，否则 `docslint` 红 | — |

### 最容易漏的自检同步点（按踩坑频率）

1. **testid 双向漂移** — `contract.json` 登记了 html 没有→红；写了新 testid 没登记→也红。两边一次改齐。
2. **static「恰好一次」** — 静态 testid 在 `index.html` 只能出现一次；`configs.js` spec 生成的字面量在 js 里恰好 1 次。
3. **URL 参数双向闸** — `_RE_URLPARAM` 只认小写 `q.get('xxx')`，新参数漏登记=红。
4. **`snapshot()`/`window.__V` 三向对账** — 进快照的字段必须同时登记 `js_api.snapshot_fields`。
5. **`deferred`** — 进页才渲染的 testid 不摘出来会误判「DOM 缺」。
6. **顶层重复导出** — `js/*.js` 跨文件同名顶层函数→整页假死（`cache.js` 的 `loadJson` 撞名踩过）。
7. **REV 不翻=读数被判旧** — 改判据必须 `glb_*_peek.py` 的 `REV`+1，否则前端把新读数标成旧判据。

## 六、决策：先动哪一刀

**第一步只做 `glb/glb_texture_peek.py` + `run.py texture`**——把 PBR 槽位/外链闭合/尺寸/2的幂/材质数
从「纯手填」变成「机器出读数」。理由：投入最小、收益最确定（这几项 GLB 里就有字节，纯 Python 能解），
且不碰 GUI 契约那堆易漏的自检同步点。GUI 面板等读数稳定了再照第五节抄。

纯目检项（接缝/四视图/去光照）本轮不做自动化，留给 GUI 阶段的「渲染图 + 勾选清单」承载。

## 七、交付口径：默认 2K（2026-12-06 定）

**规则**：生成端默认出 **2K**；4K / 8K 只给「立绘级特写、贴图迁移、参考对照」这几条线，不进常规绑定交付。
`run.py texture` 从这天起带 `--tex-max`（默认 **2048**），超限只告警、不改退出码——口径是提醒，不是闸门。

**为什么（实测，不是感觉）**

1 m 高的角色把全身摊在一张 UV 上，2K 的 texel 密度约 **0.5 mm/texel**（2048 px / 1.016 m），
中景、游戏机位、绑定预览都够；4K 只在 0.5 m 以内特写才看得出来。

| | 2K | 4K | 倍数 |
|---|---|---|---|
| basecolor 文件 | 891 KB | 2.56 MB | 2.9× |
| 单张解码（RGBA8） | **16 MB** | **64 MB** | 4× |
| PBR 四张一套 | 64 MB | **256 MB** | 4× |

库里当前超出 2K 的件（`rigcheck-dist` 全扫，解码上限口径）：

| 资产 | 张数 | 最大边 | 解码 |
|---|---|---|---|
| 朝武芳乃-私服 v4-4k | 4 | 4096 | 256 MB |
| 朝武芳乃-寝衣装 v4-4k | — | 命名 4k（图未载入） | — |
| 丛雨-制服 v4 | 4 | 4096 | 256 MB |
| 茉子-制服 tripo | 1 | **8192** | 256 MB |
| 茉子-忍者服 v4 | 4 | 4096 | 256 MB |
| 小春-私服 obj8k 重绑 | 5 | **8192** | 256 MB |
| 莲-常服 atlas | 105 | 4096 | 98.5 MB |
| 其余 17 个 blend | 1 | 2048 | 16 MB |

**别把 2K 当成 OOM 的解**：本机跑的是 bpy 模块，贴图解码与 heat 是两件事。而且
**heat 本来就不吃内存**（2026-12-06 实测：25,901 v / 507 骨整模 heat 3.1 s、峰值 379 MB，
见 `1012` §内存实测）——拿「我怕 heat OOM」当理由压贴图，是把两笔账算混了。
2K 解决的是：glb 体积、贴图迁移/重烘的时间、批量渲图的显存、以及 4K→绑定→再交付这条链的返工成本。

**落地位置**

- `run.py texture <glb> [--tex-max 2048]`：超限打印「贴图超 2048px 上限：4096px（N 种尺寸）」，JSON 里带 `tex_oversize`；
- 生成端（Tripo/混元侧）选 2K，仓里不控制；`贴图生成（4K）`/`（4Kpbr）` 目录保留作对照，不接进绑定线；
- 已有 4K 资产不回溯重做，**新进件默认 2K**；要 4K 时按 `-4k` 后缀单独标，别改默认。
