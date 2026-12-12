# 1013 · 自动绑骨两套方案（UniRig / SkinTokens）能不能用、在哪跑（2026-12-05）

> 一句话：这两套都不是 p2 交付件的直接产地（产出是变形骨架+权重，没有 IK/控制器，骨名也不属 73 DEF 家族）；但它们**唯一有价值的部位是骨架预测**——可以顶掉 ARP 那一步 AI，把「关节摆在哪」从付费 exe 换成开源模型。本机（无 GPU）与匿名 Demo（ZeroGPU 配额）都跑不了，只能在你自己的 ≥14 GB 显存机器上跑一次。
> 服役：证据
> 来源：HuggingFace 文件清单与 Space 运行时 API 实测 + 两个仓库 README + 本机环境读数
> 状态：12-05 建；仅完成可行性判定，未在真实 GPU 上跑过（见 §七 置信度）

## 一、先定用途：只取骨架，不取权重

| 用途 | 可行 | 说明 |
|---|---|---|
| 直接当 p2 交付件 | ✗ | 输出无 IK、无控制器、无表情；骨名不在 73 DEF 家族，探针/动作库全部对不上 |
| 当 ARP AI 的替代（关节位置源） | ✓ | 骨架预测是它的强项，也是我们唯一缺的一步 |
| 当蒙皮权重参照 | 半 | 可用来对照 Tripo 那套「主骨零权重」到底差在哪（`113`），但不会直接进交付 |

所以后文的落点是：**跑一次，只把关节坐标拿出来喂 `smart_metarig.py`，蒙皮仍走 Rigify + 逐岛 heat。**

## 二、体积与硬件门槛（HF 清单实测）

| 项目 | 权重体积 | 依赖 | 显存 |
|---|---|---|---|
| UniRig（SIGGRAPH'25，清华 + Tripo） | skeleton 1439.6 MB + skin 4375.5 MB（另 `data/rigxl/processed.7z` 4872 MB 是数据集，推理不需要） | `spconv` / `torch_scatter` / `flash_attn`，全是 CUDA 编译包 | README 未写死，实测社区按 A10 启动 |
| **SkinTokens / TokenRig（续作，arXiv 2602.04805）** | TokenRig 1131.6 MB + FSQ-CVAE 487.3 MB | torch 2.7 + cu128 + `flash-attn` | **≥14 GB，CUDA ≥12.1** |

老 UniRig 权重总量 5.8 GB、新 SkinTokens 1.6 GB，且新作把骨架和蒙皮合成一条自回归序列（官方称蒙皮精度 +98–133%、骨骼预测 +17–22%）。**只跑一次的话直接上 SkinTokens，别折腾老 UniRig。**

本机读数（Linux 云主机）：`nvidia-smi` 不存在、2 核、内存 3 GB、空闲盘 9.7 GB。权重装得下、内存装不下，且 `spconv`/`flash_attn` 没有 CPU 路径 —— 这台机器上无解。

## 三、官方/社区 Demo 实测：匿名调不动

`VAST-AI/SkinTokens` 的 Space 状态 `RUNNING`（zero-a10g），端点 `/run_gradio` 收 obj/fbx/glb。用 `rest.obj` 直接调：

| Space | 申请 GPU 时长 | 结果 |
|---|---|---|
| `VAST-AI/SkinTokens`（官方） | 450 s | `AppError: requested GPU duration (450s) is larger than the maximum allowed` |
| `brainable/SkinTokens` | 262 s | 同上（262s） |
| `MaziyarPanahi/SkinTokens` | 300 s | 同上（300s） |

ZeroGPU 对未登录用户的单次额度远低于 262 s，所以**不登录 HF 拿不到结果**；登录后能否过 450 s 也没验证。另有若干同名 Space 处于 `PAUSED` / `RUNTIME_ERROR`，不可用。

## 四、自家机器怎么跑（Windows，Skintokens）

前提：NVIDIA 卡 ≥14 GB 显存、驱动支持 CUDA 12.1+。

```powershell
git clone https://github.com/VAST-AI-Research/SkinTokens
cd SkinTokens
uv venv --python 3.11
.venv\Scripts\activate
uv pip install torch==2.7.0 torchvision==0.22.0 torchaudio==2.7.0 --index-url https://download.pytorch.org/whl/cu128
uv pip install -r requirements.txt
uv pip install flash-attn --no-build-isolation
python download.py --model          # 落到 experiments/ 与 models/，首跑还会拉 Qwen3-0.6B 配置

python demo.py --input  "<...>\rest.obj" ^
               --output "<...>\out\unicorn_skintokens.glb" ^
               --use_postprocess
```

几个必须知道的开关（读 `demo.py` 的 argparse 得的，不是猜的）：

- `--input` 给文件或目录，支持 obj/fbx/glb 批量；不带 `--input` 或加 `--gradio` 会起 1024 端口的网页，不是命令行。
- `--num_beams` 默认 **10**，最吃显存；OOM 就先降到 1，再考虑把 `rest.obj` 抽面。
- `--use_transfer` 保贴图（我们这次只要骨架，可不加）；`--use_skeleton` 是「输入已有骨架、只生成蒙皮」，别误开。
- 脚本会自己拉 `bpy_server.py` 子进程做 mesh 读写，端口不通会报 `bpy_server failed to start`，等 30 s 就好。

## 五、拿到 glb 之后判什么（顺序别乱）

1. **骨数与层级**：`python _rigcheck\glb/glb_probe.py <glb>`（参数见脚本头），确认是人形主干而不是一堆碎骨。
2. **关节落点**：把 glb 导回 Blender 对 `views/{front,side,top}.jpg` 叠图，逐点看肩、肘、腕、髋、膝、踝。判据用我们已验证过的比例：身高归一 1.0 时约 肩 0.78 / 肘 0.67 / 腕 0.60 / 髋 0.58 / 膝 0.32 / 踝 0.05（Tripo 骨架实测值，见 §六）。
3. **变形试验**：rest → 抬臂 45°、屈膝 30°，看腋下、肘内、膝后有没有塌陷和穿插。
4. **对 `121` 判据**：只有走到交付那一步才需要，torso_twist / angry_01 的位移量级按 `121` 的 PASS_WITH_LIMITS 基线比。
5. **合格之后的接法**：抽 17 个关节（head_tip / neck / pelvis / 左右肩肘腕手尖 / 左右髋膝踝）写 `joints.json` → `smart_metarig.py` 摆 Rigify metarig → 回 73 DEF 家族 + 逐岛 heat。**到这一步才和现有交付线接上。**

## 六、兜底：不需要 GPU 的那条（Tripo 骨架当关节标尺）

p2 那份 FBX 自带的 41 骨骨架，关节位置本身是干净的（坏的是权重，`113` 已证）。本机 dump 的关节头（Blender Z-up，身高 0.9995 m）：

| 关节 | 坐标 (x, y, z) | 关节 | 坐标 (x, y, z) |
|---|---|---|---|
| Head | +0.027, +0.011, 0.815 | Hip/Pelvis | +0.047, +0.006, 0.581 |
| NeckTwist01 | +0.031, +0.010, 0.770 | L_Thigh | +0.052, +0.048, 0.587 |
| L_Upperarm | +0.027, +0.075, 0.780 | L_Calf | +0.027, +0.052, 0.322 |
| L_Forearm | +0.027, +0.141, 0.669 | L_Foot | +0.023, +0.043, 0.053 |
| L_Hand | +0.039, +0.206, 0.605 | R_Calf | +0.021, −0.030, 0.322 |

和 `rest.obj` 网格的最近点距离，9 个探针平均 1 cm 量级 —— 关节确实落在肢体里。骨架与网格差一层 Z 轴旋转（导出是 Y-up），提取器里做一次变换即可。

**这条路的代价是零硬件**：不装 torch、不下 1.6 GB 权重，本机就能出 stageA。坏处是骨架语义来自 Tripo，手部/裙摆等细枝末节仍然是我们的老问题。

## 七、置信度与失败预案

- **高置信**：权重体积、依赖、显存门槛、Demo 配额报错原文 —— 都是本次实测/官方 README。
- **低置信**：SkinTokens 在**这件**资产上的实际质量（未跑过）。它的训练集是 Articulation-XL 2.0 + VRoid + ModelsResource，ACG 风格人形在域内，但裙摆、长袖这类悬空结构谁都不敢保证。
- **失败预案**：
  - 骨架出来但裙摆/手指乱 → 只取躯干+四肢主干，裙摆仍按网格岛分骨（现有 `island_motion_bind` 那条路）。
  - 显存 14 GB 边缘 OOM → `--num_beams 1` 先试；再不行抽面到 ~10k 跑骨架，关节回投全模（未验证，属方向）。
  - 跑通但变形还不如 ARP → 结论就写「不采用」，把读数记进 `121` 的对照，别为它改交付线。

## 八、和 p2 重出的关系

`docs/1012` 那条线不因本文改变：交付件字节已丢，`doctor` 那 4 条红要等 stageA/stageB 真跑出来、重新冻 sha 才消。本文只是把「stageA 的关节从哪来」多开了一个入口——ARP 有就继续用 ARP，没有就用 SkinTokens 或 Tripo 骨架顶上。

## 九、6 GB 显存档（RTX 4050 笔记本）：能挤，但别指望直出

显存峰值不是权重决定的，是三块相加：

| 组成 | 量级 | 随什么变 |
|---|---|---|
| 权重 | ≈1.2 GB（bf16） | 固定 |
| KV cache | 每 token 每层 ~4 KB × 层数 × **序列长** × **beam 数** | 序列长≈顶点数；beam 默认 10 |
| logits | 3.3 万词表 × 序列长 | 同上 |

28k verts × beams=10 是十几 GB 的来源。压到 6 GB 只能两头砍：

```powershell
python demo.py --input "<...>\rest_8k.obj" --output "<...>\out\u6g.glb" --num_beams 1
```

- 抽面到 8k 左右（`fast-simplification` 或 Blender decimate），序列长度约 ÷3；
- `--num_beams 1`，KV cache ÷10。

**预期**：估算峰值 2–3 GB，6 GB 卡有概率跑过；但 beam=1 + 抽面会掉骨（手指、裙摆、发片最先没），出来的骨架只能当**关节草稿**，还得人工补。**结论：能试，别把它排进交付计划。**

## 十、认知校准：不是所有绑骨都得上神经网络

ARP 那套根本不是神经网络：模板 metarig + 几何启发式算关节位置 + 逐岛 heat 传权重，在**单件人形**上又快又稳，我们仓里 5 件资产都是这么出来的。Rigify 自带 heat 同理。

神经网络方案（UniRig / SkinTokens / RigAnything）要解决的是另一件事：**没有模板也能绑**——四足、昆虫、龙、无机物，一天几十万个模型，人工和模板都覆盖不了。Tripo 给用户直出的「41 骨通用骨架」就是这套的产物，它的定位是"能摆姿势的草稿"，不是动画师用的控制绑定。

所以顺序不该反过来：

1. **单件人形要交付** → ARP（正解，已验证）；
2. **手上没有 ARP 的机器** → Rigify + 我们自己摆 metarig（Tripo 骨架喂关节，无需 GPU）；
3. **要批量、要非人形、要零模板** → 才轮到 UniRig / SkinTokens，而且得配 ≥14 GB 显存的机器。

4050 跑不动不是你的问题，是这套工具的定位本来就不在笔记本上。
