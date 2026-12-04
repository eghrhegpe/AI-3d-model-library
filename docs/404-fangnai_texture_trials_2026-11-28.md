# 朝武芳乃 · 贴图阶段试验记录（2026-11-28）

> 一句话：芳乃贴图试验：反投不适用（碎岛）+「跑前先写前提假设」的预检教训
> 服役：证据
> 来源：本机实跑
> 状态：11-28
>
> **2026-12-04 口径注**：本文的反投失败结论针对「碎岛 × 四视图反投」成立；不要外推成「零 UV 只能回生成端重出」——单网格零 UV 现行走 S3.5a 网页 Smart UV（Save 后导出带 UV 件）再 S3.5b 贴图（skill `s3.5-uv`、`docs/730`）。

## 版本谱系（出贴图基准）

出贴图一律基于 `千恋万花-朝武芳乃/.work/fangnai_tex2_up.glb`：
= `fangnai_rigged_mobile`（32,942 tri，权重全在）+ v2 立绘校正配色 + glTF 标准朝向。
手动旋转 GLB 的做法已废弃——three.js GLTFLoader 会叠加自己的 up 转换，
手动转 +90/-90 都变 180° 翻转，正确做法是不转，交给各引擎的 up 约定。

## 已试路线

### 1. Blender 空间分区底色（v1→v2）✅ 已交付

- v1 配色按 z 高度瞎猜，对照立绘 `校服-三视图/avad.png` 全错（棕发/深蓝裙 → 应为银发/青绿水手服）。
- v2 修正：银白长发 / 青绿裙 / 白上衣 / 灰裤袜 / 棕鞋。100% 覆盖，2 分钟一轮。
- 局限：坐标表达式写不了细节（发丝、褶皱、眼睛），AO 把银发烘出金色偏差。
- 经验：**上色前先对着立绘核一遍配色**，别凭印象分区。

### 2. OpenAGI char3d-exp 反投流水线 ⛔ 实测不适用（本文核心结论）

OpenAGI（`D:\GameDev\sandbox\openagi\openagi-main`）的 `tools/char3d-exp/`
是完整五阶段管线：render（结构四视图）→ generate（ComfyUI img2img）→
parts（语义分件）→ islands（岛隔离+遮挡掩膜）→ complete（补全）→ bake（反投烘 UV）。

**跑通了什么**：
- 依赖安装：`npm install` 需 `NODE_OPTIONS=--use-system-ca`（公司代理证书）。
- ComfyUI：`D:\GameDev\ComfyUI\.venv\Scripts\python.exe main.py --port 8188`（torch 2.14.1+cu126），
  checkpoints 有 noobai-xl / illustrious 系（SDXL），ControlNet 只有 `cn_union_sdxl_promax`。
- `render.js` 吃我们的 GLB 没问题，结构四视图正确立正。
- `generate.js` 是给绿发鹿角实验角色写死的（SD1.5 ControlNet 模型名），不能直接用；
  另写了 `tools/char3d-exp/gen_fangnai.js`（noobai-xl img2img，denoise 0.55），
  四视图生成质量好（银发水手服全部正确）。
- `bake.js` 反投：**覆盖率 55%，1294 个 UV 岛丢 305 个**——头发/躯干/手臂大片死白。

**为什么失败（根因）**：char3d-exp 是为「少岛大块」的实验素模设计的；
我们的智能网格生成件 Smart UV 展出 **1,294 个碎岛**（AGENTS.md「先焊再谈别的」
预言的就是这个病），反投要求每个岛在四视图里露出，遮挡 + 碎岛双杀。
`complete.js` 的遮挡补全能救洞，救不了丢岛。

**结论：反投路线对本模型不可用。要用它得回生成端重出模型（更低面数 + 焊接干净
的拓扑），等于重走全流程。生成侧死路表新增一条：碎 UV 岛 × 反投烘贴图 = 大面积丢色。**

### 3. Tripo tripo_texture（下一步）

**输入修正（预检第 2 条抓出的坑）**：最初想传 GLB——但 GLB 嵌着 v2 底色贴图
（AI 可能被旧色带偏）且三角化丢四边面；工具链吃的干净输入是 **OBJ 素模**
（不嵌贴图、保四边面、无骨架干扰）。已导出 `千恋万花-朝武芳乃/.work/fangnai_plain.obj`
（2.9MB，纯白材质，UV 保留）作为 Tripo 输入。
GLB 的"一站式带骨架带贴图"在贴图生成场景反而是负担。

对碎岛容错高（UV 空间直接刷，不依赖四视图投影）。
风险：产出贴图接缝可能因碎岛多而明显；蒙皮不随 OBJ 走，产出的贴图需烘回
`fangnai_tex2_up.glb`（或后续版本）。

对碎岛容错最好（UV 空间直接刷，不依赖四视图投影）。输入 `fangnai_tex2_up.glb`
+ 立绘参考图。风险：产出可能丢蒙皮（丢失则把贴图烘回原 GLB），风格与立绘一致性待验。

## 教训（流程层面）

「OpenAGI 有现成工具」到「上手跑通」之间，缺了一步**先评估工具的前提假设是否
匹配我们的资产**（岛数、布局、模型来源）。本次先跑后记，结论差点丢在对话里。
后续任何工具试验：跑前先写一段「假设与适配性」进 docs，跑完立即补结果——
不管成败，都别让下一个人靠翻聊天记录。
