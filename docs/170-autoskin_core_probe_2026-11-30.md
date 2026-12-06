# 170 · autoskin_core 接口实测与体素法适用性判定（2026-11-30）

> 一句话：**autoskin_core 接口实测 + 体素法适用性判定**：44 必填参数的 dtype 契约、`set_bind_env` 的 RAM 单位是字节、`auto_iters`/`ghost_cull` 实为 bool；丛雨 v3 算法全流程跑通（3.6M 体素、7.89 GiB、Rigify DEF 自动识别）但覆盖率 173/25,574，根因是 **39 连通块 + 1,502 开放边**的伪单网格，非尺度非阈值；判据前置=壳数>20 且开放边>1,000 直接排除体素法 **〔§四归因与判据已被 171 撤回：实体化到 0 边界边仍 0.03%，壳数是相关非因果〕**
> 服役：证据
> 来源：本机实跑（`丛雨/.work/asprobe/`）+ whl 元数据与 docstring 逆向
> 状态：11-30

> ## ⚠️ 2026-11-30 修订：§四「网格拓扑是根因」已撤回
>
> 后续对照实验（见 `171`）把网格一路做到 **边界边 0 / 单一闭合实体 / 体积 0.0142 m³**，
> 覆盖率仍只有 **5 / 19,186（0.03%）**；换贴合网格的 20 骨人形骨架、换 `meshes` 入口、
> 换全部调参、整体缩放 ×0.5~×10，权重行数恒定不动。**覆盖率与壳数不相关**：
>
> | 样本 | 壳数 | 边界边 | 覆盖率 |
> |---|---|---|---|
> | 原版 obj | 852 | 16,239 | 6 / 32,132（0.02%）|
> | 丛雨 v3 | 39 | 1,502 | 173 / 25,574（0.68%）|
> | 体素重网格 | 22 | 56 | 27 / 27,546（0.10%）|
> | 补洞实体化 | **1** | **0** | 5 / 19,186（0.03%）|
>
> 真实瓶颈在**种子侧**：`bones_for` 的 `cone_mask` 只有 2~3 / 73 为真，
> 权重只落在个位数顶点上。本文 §一~§三（接口契约、dtype、单位）仍然有效，
> §四的归因与「壳数 > 20 就排除」的判据**作废**，不要引用。

**一句话（原结论，已修正）**：`autoskin_core` 能直接调用、骨架族自动识别正确，但本机直调路径
始终未能产出可用权重——**该装置不足以评判算法**，详见 171。

来源：本机实跑（`千恋万花-丛雨/.work/asprobe/`，脚本可复现；**2026-12-03 该目录已随 .work 迁移改名，现存活位置 = `rigcheck-binding/千恋万花-丛雨/绑定过程石山/asprobe/`，全仓唯一副本，勿删**）+ 插件包内 `METADATA`/README。

---

## 一、它是什么（源头链）

| 环节 | 事实 |
|---|---|
| 核心 | `autoskin_core-0.10.23`，whl 内 `METADATA` 原文：`Native voxelization + diffusion backend for the Autoskin Blender addon`，GPL-3.0-or-later |
| 母项目 | Adaptive Auto Skinning（Jessy Leite，付费 Blender 插件，Rust+wgpu，Blender 4.2–5.2） |
| 第 5 算法 | SkinTokens（VAST-AI，**MIT**，需 14 GB VRAM）/ 前作 UniRig（**MIT**，8 GB） |
| 本机 | CPU 可跑，GPU 路径不可用（见 §四） |

**许可红线**：core 是 GPLv3+。自用无碍；打进 YSM（Wails 闭源分发）即传染。可安全集成的只有 MIT 那两个。

## 二、调用契约（全部实测，非文档抄录）

```python
bind(session, verts, faces, edges, bone_names, heads, tails, parent_idx,
     full_names, full_parent_idx, full_deform, full_segments,
     coarse_res, top_k, max_depth, ... 共 44 个必填位置参数)
```

数组 dtype 是**逐参数定死**的，错一个就 `TypeError`：

| 参数 | 要求 |
|---|---|
| `verts` | f32 (N,3)，**世界坐标** |
| `faces` | **i32** (T,3)，三角面 |
| `edges` | **i64** (E,2) |
| `parent_idx` | **i64** |
| `full_segments` | **(N,2,3) f32**——每骨 head/tail 坐标对（不是段长、不是 (N,4)） |
| `spine_shapes` | **Sequence[int]**，每骨一个形状 id；传空列表 → Rust panic 越界 |

参数语义有欺骗性，别按名字猜：

- `auto_iters`、`ghost_cull` 是 **bool 开关**，不是次数
- `auto_iters_cap`、`refine_iters_ratio` 是 **int**
- `sample_kernel`、`bucket_shape` 是 **str**（后者默认 `"2,14,6,14,6"`，来自 `tuning_values()`）
- `set_bind_env(host_ram, base_res, depth)` 的 `host_ram` 单位是**字节**——传 `32` 会被当成 32 字节，
  报「0.00 GiB RAM」并拒绝求解。正确传法：`16 * 1024**3`
- 官方默认 Base Res **64** / Depth **4**（错误信息自述，与手上参数一致）

辅助接口值得记：`tuning_values()`（13 个真实默认值，唯一默认值出处）、`rig_family_keys()`
（17 族，**含 `mmd` / `rigify` / `biped` / `vrm`**）、`bind_grid()`（给出工作帧 scale 与 padded bbox，
默认 `bind_norm_size=1.8`）、`deform_subset()`、`rest_space_keep()`。

## 三、丛雨实测：算法跑完了，覆盖率 0.68%

对象：`congyu_rigged_v3.blend` / `congyu_body`（25,574 verts / 49,692 tris）+ `Congyu_Rig_V1`（410 骨，73 deform）。

跑通的：

- **骨架族自动识别成功**：`rig family: Rigify (DEF) - pelvis "DEF-spine", spine [...], neck [...], head "DEF-spine.005"`；
  手指 `detect_fingers_by_name: rigify` → 10 链 30 骨
- **体素云正常**：3,624,589 点，5 层自适应（677 → 3,005 → 21,517 → 1,068,749 → 2,530,641）
- **求解完成**：`iterations: coarse 16/16, fine 4/4`，峰值内存 7.89 GiB
- 种子命中：`cloud_hit: True`，**73 骨里 39 根有种子**

卡住的：

- 覆盖率 **173 / 25,574 = 0.68%**，报 `[invalid_armature] The armature does not deform this mesh`
- 调参全无效：`winding_threshold` ∈ {0.5, 0.1, 0.0, −0.5, 2.0} → 173 / 180 / 173 / 163 / 130；
  `sample_kernel` nearest|linear × `sample_volume` True|False → 恒 173

## 四、【已撤回】原判：网格拓扑 —— 见 171 的反证

> 下面这段归因已被 `171` 推翻（实体化到 0 边界边仍 0.03%）。保留原文是为了留下「39 壳 ↔ 39 种子」
> 这个**相关性**记录，但**不是因果**。

逐项排除了常见猜测：

| 猜测 | 实测 | 结论 |
|---|---|---|
| 骨架与网格尺度错位 | mesh/armature 的 `matrix_world` 都是单位阵；顶点零重合；顶点到最近骨距离 p50 = 5.1 cm | 排除 |
| 顶点坐标空间错 | 骨骼 bbox z 0.02–0.85、网格 z 0–1.0，同空间 | 排除 |
| 内外判定阈值 | winding 五档全试，读数不动 | 排除 |
| 采样参数 | 四种组合恒 173 | 排除 |
| **网格不是闭合实体** | **连通块 39 / 边界边 1,502 / 非流形边 84** | **命中** |

**39 个连通块 ↔ 39 根骨有种子**——数字对上不是巧合：每个薄壳部件只被相邻那一两根骨触及，
其余壳体（发片、裙片、袖片、开放边缘）没有内部体素可填，表面顶点采样不到，权重扩散也进不去。

这条与既有结论咬合：`AGENTS.md` 的「未绑生成件先焊（929–1,073 块 → 41–56 块）」和
「已绑好权重的资产禁止焊」是一对约束——**丛雨 v3 正是"已绑 + 39 壳"的交集**，
所以它既不能焊、体素法又吃不下。

## 五、GPU 路径在本机不可用

```
WARN wgpu_hal::vulkan::adapter: Adapter is not Vulkan compliant,
     hiding adapter: Microsoft Direct3D12 (NVIDIA GeForce RTX 4050 Laptop GPU)
PanicException: In Device::create_bind_group, label='vbdk_bg'
     Buffer with 'vbdk_col_idx' label binding size is zero
```

同一个参数集在 CPU 上能跑完迭代，`use_gpu=True` 直接崩在 bind group 创建。benchmark 上 GPU 0.53 s，
本机只能走 CPU，单次 1–2 分钟——批量不可行。

## 六、下一步入口（按代价排序）

1. ~~**判据前置**：壳数 > 20 且开放边 > 1,000 → 体素法直接排除~~
   —— **已作废**：实体化到 0 边界边仍不通，壳数不是判据（见 171）。
2. ~~**体素法的正确用法**：只在未绑阶段或逐部件单件绑定~~ —— **未证实**，先解决种子侧再谈用法。
3. **想修 GPU**：wgpu 走 Vulkan 需要驱动合规；否则认命 CPU。
4. **AI 路线**：SkinTokens / UniRig 都是 MIT，但 14 GB / 8 GB，本机 6 GB 不够，只能 CPU 或 HF Space。

## 附：产物与复现

- 脚本：`千恋万花-丛雨/.work/asprobe/`（`export_congyu.py` 导出、`run_bind.py` 求解、`run_seeds.py` 种子可视化）
- 数据：`congyu_mesh_bones.npz`（网格+骨架）、`seeds.log`（种子读数）
- 临时件：`%TEMP%\asprobe\x\` 是 whl 解包，可随时删
