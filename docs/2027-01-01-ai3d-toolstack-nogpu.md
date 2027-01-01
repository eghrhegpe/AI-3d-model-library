# 2027-01-01 · AI 3D 工具栈（推特 20 仓）在无 GPU 云主机上的可用性调研

> 主张：推特那 20 个 AI 3D 仓库里，本机（无 GPU、4 核 7 GiB 内存、9.7 GiB 空闲盘、Blender 5.2.5）能直接用上的只有 Blender 本体与 Poly Haven CC0 素材下载；其余不是要 NVIDIA 显卡/显存，就是浏览器端或对本仓无需求。
> 类型：调研
> 前提：只判「本机能不能跑、对 rigcheck 生成/白模/UV/绑定四线有没有用」，不在无 GPU 的机器上评生成质量。
> 证据：2027-01-01 本机实测（`nproc`、`free -g`、`df -h /home`、`~/bin/blender --version`、curl 各站状态码与字节数、Hugging Face 文件清单 API、extensions.blender.org API）+ 仓内 1013、1060、`docs/2026-12-19-texgen-hub.md`。
> 边界：没有下载或实跑任何生成模型（TRELLIS.2 权重 16.24 GB 已大于 9.7 GiB 空闲盘）；生成质量与稠密网格在本仓 S3/G1 的表现均未测；结论只对本机 2027-01-01 的读数成立。
> 服役：证据
> 状态：2027-01-01 建；只定可用性与网络/体积读数，未改任何链路、判据或资产。

## 一、由头

推特长帖把 20 个开源仓库称作「交给 Codex 的 3D 工作室」，这里不转述它的夸张措辞，只回答两件事：

1. 这 20 个里，本机（无显卡，只有 Blender）真能跑的有哪些？
2. 能跑的里面，对 rigcheck 管线有实际用处的是哪些？

## 二、本机读数（2027-01-01 实测）

| 项 | 读数 | 怎么量的 |
|---|---|---|
| CPU | 4 核 | `nproc` |
| 内存 | 7 GiB | `free -g` |
| 空闲盘（/home） | 9.7 GiB | `df -h /home` |
| GPU | 无（没有 `nvidia-smi`） | `which nvidia-smi` 无输出 |
| Blender | 5.2.5 LTS（`~/bin/blender` → `~/blender-5.2.5-linux-x64/blender`） | `blender --version` |
| 网络可达 | api.polyhaven.com 200；dl.polyhaven.org 200（实测下一个 1k HDR 1,539,622 B）；extensions.blender.org 200（扩展 1,816 个）；huggingface.co API 200；pypi.org 200 | `curl -sS -m 12 -o /dev/null -w '%{http_code}'` |

> 1013 记的云主机是 2 核 3 GB（2026-12-05），今天实测是 4 核 7 GiB、空闲盘同为 9.7 GiB。两处各按当时读数保留，不改旧档。

## 三、20 仓逐条判词

判词记号：✓ 本机可跑 · ✗ 本机不可跑（GPU/CUDA/显存）· ◐ 浏览器端、本仓无需求 · ○ 已有替代、不引入。

| # | 仓库 | 干什么 | 门槛 / 许可 | 本机判词 | 对 rigcheck 的用处 |
|---|---|---|---|---|---|
| 1 | `microsoft/TRELLIS.2` | 单图 → 带 PBR 材质的 GLB | ≥24 GB 显存 NVIDIA GPU（README）；HF 权重 22 个文件共 16.24 GB（HF API 实测），MIT、未 gated | ✗ 显存、内存、盘三条都过不去 | 换到 GPU 机器后的第一候选；产出是稠密网格（第三方论文读数：Auto 档 650 万三角 / 319 万顶点），进仓仍要先过 S3/G1 口径 |
| 2 | `Tencent-Hunyuan/Hunyuan3D-2` | 先生成形状、再加贴图 | GPU；HF 许可标 `other`（腾讯混元社区许可）；已迭代到 2.1/2.5/Omni | ✗ | `docs/2026-12-19-texgen-hub.md` 的本地路线 A_LOCAL_PAINT（Hunyuan3D-Paint 2.1）本来就注了「显存与许可先确认」，同结论 |
| 3 | `VAST-AI-Research/TripoSR` | 单图快速草稿 | GPU；HF 许可 MIT | ✗ | 2024 基线，已被后出的模型甩开；不装 |
| 4 | `Stability-AI/stable-fast-3d` | 单图快出带材质网格 | GPU；HF 许可 `other`（Stability 社区许可）、需登录同意 | ✗ | 无 |
| 5 | `VAST-AI-Research/UniRig` | 自动骨架 + 蒙皮 | CUDA 编译包（spconv/flash_attn）；HF 许可 MIT；续作 SkinTokens/TokenRig 要 ≥14 GB 显存（1013 实测） | ✗ | 1013 已评：只取骨架可顶 ARP 关节步，需 GPU 实跑；别回头装老 UniRig |
| 6 | `princeton-vl/infinigen` | 纯代码程序化室内/自然场景 | 要 Cycles 长渲染 | ✗（不试） | 本仓没有程序化场景需求；不装 |
| 7 | `Tencent-Hunyuan/HunyuanWorld`（今 HY-World 2.0） | 提示词/图片 → 可探索 3D 世界 | GPU；输出 3DGS + Mesh | ✗ | 无（世界/场景不在 rigcheck 范围） |
| 8 | `facebookresearch/vggt` | 多图重建 | GPU | ✗ | 无 |
| 9 | `nerfstudio-project/nerfstudio` | 3DGS 拍摄重建 | CUDA | ✗ | 无 |
| 10 | `playcanvas/supersplat` | 浏览器清 3DGS 扫描 | 浏览器 WebGL；本机 Chromium 可软件渲染但仓内无 3DGS 资产 | ◐ | 不引入 |
| 11 | `blender/blender` | 3D 套件本体 | 本机已装 5.2.5 LTS | ✓ | 本仓所有闸门/渲染本来就跑 `blender -b`：20 个里唯一能跑重活的 |
| 12 | `ahujasid/blender-mcp`（现 `ahujasid/mcp-for-blender`） | LLM 通过 MCP 控 Blender（GUI 插件 + socket） | 要 GUI 版 Blender 装插件；2026-09 改名、转 GPL-3.0、工具 36→14（2026-12 检索） | ○ | 本仓已有 `_rigcheck/tools/rig/mcp_serve.py`（自研 MCP，8 工具 + 3 资源）与 `_rigcheck/agent/agent_cli.py`；重复，不引入 |
| 13 | `domlysz/BlenderGIS` | Blender 里用真实地形/城市地图 | GPL；要在线 OSM/SRTM 数据 | ◐ | 无地形/GIS 需求，不装 |
| 14 | `Poly-Haven/polyhavenassets`（Poly Haven 素材库） | CC0 模型/贴图/HDRI | CC0；实测 API 可达：HDRI 1,088 / 纹理 880 / 模型 522；单个 1k HDR 实测 200 可下 | ✓ | 唯一「本机现在就能用」的外部素材；**扩展 `poly_haven` 1.0.0 要 Blender ≥5.3.0（extensions API 实测），5.2.5 装不了插件**，走 curl API 直接下 |
| 15 | `alicevision/Meshroom` | 照片 → 3D 模型 | CUDA（dense 重建） | ✗ | 无 |
| 16 | `mrdoob/three.js` | 网页 3D | 浏览器端 | ◐ | 本仓渲染是 Blender 离屏 + 静态查看器，无 WebGL 需求；不引入 |
| 17 | `gkjohnson/three-gpu-pathtracer` | 浏览器光追 | 要 GPU 级 WebGL2 | ◐ | llvmpipe 软件渲染无意义；不引入 |
| 18 | `pmndrs/postprocessing` | 浏览器后期 | 浏览器端 | ◐ | 同 16 |
| 19 | `theatre-js/theatre` | 浏览器时间轴相机 | 浏览器端 | ◐ | 同 16 |
| 20 | `BabylonJS/Babylon.js` | 浏览器 3D 引擎 | 浏览器端 | ◐ | 同 16 |

合计：✓ 2 个（Blender、Poly Haven）；○ 1 个（blender-mcp）；◐ 6 个（浏览器端/无需求）；✗ 11 个（GPU 门槛，不试）。

## 四、能用的只有两件，而且都不是新东西

1. **Blender 5.2.5（本仓已有）**。20 个里唯一能跑重活的是 Blender 本体：无头 `blender -b` 是仓里 gate、渲染与导出的执行层（`_rigcheck/bind/bind_gate.py`、`_rigcheck/anim/anim_shots.py` 用的都是 `BLENDER_WORKBENCH`），不需要再装任何东西。
2. **Poly Haven CC0（按需）**。用法：`curl https://api.polyhaven.com/files/<id>` 拿直链 → 从 dl.polyhaven.org 下载。限制：Blender 5.2.5 装不了官方扩展 `poly_haven` 1.0.0（要求 ≥5.3.0）；而且仓内闸门相机用 Workbench/自带灯，目前没有 HDRI 需求——「能用」不等于「现在就要用」。端到端实测（2027-01-01）：下载 `Barrel_01` 的 1k glTF（gltf + bin + 贴图共 692,947 B），`DISPLAY=:99 ~/bin/blender -b --factory-startup` 导入成功：4 对象 / 2 mesh / 2,060 顶点 / 3 材质。
3. **真正承接「AI 生成」的入口不变**：Tripo 网页链路（`docs/2026-12-08-tripo_image_mode_webgen.md`）与 WorkBuddy 内置接口（`docs/004-GEN_SIDE_NOTES.md`）。外部生成的 GLB 进仓靠 Blender 的 glTF 导入落盘，不依赖上面那 11 个 GPU 仓库。

## 五、换机或有 GPU 后的重查顺序

- **有 ≥24 GB 显存 NVIDIA GPU**：先 TRELLIS.2（MIT，16.24 GB 权重，HF 未 gated）。README 读数（H100）：512³ 约 3 s、1024³ 约 17 s、1536³ 约 60 s。产出进仓前照 S3/G1 口径过焊/拓扑/预算闸，别拿几百万面的稠密网格直接绑。
- **有 ≥14 GB 显存**：SkinTokens/TokenRig 只取骨架，跑法与验收顺序照 1013 §四、§五。
- **起步别碰**：TripoSR、Stable Fast 3D（2024 基线）；HunyuanWorld 旧仓（认 HY-World 2.0）；老 UniRig（已被 SkinTokens 取代）。
- 完整硬件门槛与匿名 Demo 不可调用的实测见 `docs/_archive/1013-autorig_unirig_skintokens_eval_2026-12-05.md`；论文侧的可行性判词见 `1060`。

## 六、复现命令（本机，2027-01-01）

```sh
nproc; free -g; df -h /home; which nvidia-smi || echo "no nvidia-smi"; ~/bin/blender --version | head -1
for u in https://api.polyhaven.com/types https://extensions.blender.org/api/v1/extensions/ \
         https://huggingface.co/api/models/microsoft/TRELLIS.2-4B https://pypi.org/pypi/trimesh/json; do
  curl -sS -m 12 -o /dev/null -w "%{http_code} $u\n" "$u"
done
curl -sS -m 15 "https://huggingface.co/api/models/microsoft/TRELLIS.2-4B?blobs=true" \
  | python3 -c "import json,sys;d=json.load(sys.stdin);print(round(sum(s.get('size') or 0 for s in d['siblings'])/1e9,2),'GB')"
curl -sS -m 15 "https://api.polyhaven.com/assets?t=hdris" | python3 -c "import json,sys;print(len(json.load(sys.stdin)))"
```
