# 零 UV 生成件的底色烘焙管线（104，2026-11-28 丛雨实测）

> 一句话：零 UV 生成件底色烘焙管线（S5，丛雨跑通，三坑）
> 服役：证据
> 来源：本机实跑
> 状态：11-28
>
> **口径范围**：本文数字是零 UV 件的本地底色/烘焙历史实测（2026-11-28）；现行**单网格**零 UV 走 S4a 网页 Smart UV（Save 后导出 UV-only GLB/OBJ，本地过闸）→ S5a 贴图，拆分件直接 S5a（skill `s4a-smart-uv`、`docs/730`）。
> 退役：文中引用的 `.work/*.py` 已随工作区清仓（2026-12-06 登记），路径仅存历史，命令不可再执行。

结论先行：**VAST/quad-remesh 零 UV 件的外观可以全程不动拓扑/权重补齐**——Smart UV → 分区顶点色 →
Emit+AO 烘焙 → pack，蒙皮读数逐项不变（丛雨 438/136、DEF-spine 129.93mm 与无贴图版一致）。
手法源自芳乃（`千恋万花-朝武芳乃/.work/uv_unwrap.py` + `bake_basecolor_v2.py`），本次丛雨跑通并踩到两条新坑。

## 管线（四步，脚本在 `千恋万花-丛雨/.work/`）

1. `measure_zones.py` — **先量再写分区**。分区规则里的 z/y/x 带全部来自实测打印，不许照抄别的资产
   （轴向教训同 `201` §一：芳乃脸 +Y、丛雨 v3 脸 -Y，照抄 = 又一批空气分区）。
2. `uv_unwrap_congyu.py` — Smart UV `angle_limit=66°, island_margin=0.02`；已绑资产只加 UV 层+材质槽。
3. `bake_basecolor_congyu.py` — 顶点色 → Emission 烘 EMIT；再烘 AO；`tint×(0.55+0.45·ao)` 合成 2048px，pack。
4. `render_tex_check.py` / Workbench TEXTURE 三视角目检 + `glb_probe --poses` 复核蒙皮读数不变 + GLB 导出。

## 坑一：Workbench TEXTURE 渲纯黑 = active 图像节点没指回最终贴图

烘完材质时 `nt.nodes.active` 还停在 **AO 中间图**（未打包）上；Workbench 的 TEXTURE 着色读 active 节点，
于是视口/渲染全黑，而 Cycles 走 Base Color 链路、图集 UV 采样（numpy 直接采）都证明数据是好的——
**三条证据互相矛盾时先怀疑读的是哪个节点**。修法一行：`nt.nodes.active = tex`（+ AO 也 pack）。
判据：`Image Texture` 节点接线对但渲黑 → 查 `nt.nodes.active`。

## 坑二：头部颜色分区必须按连通块，不能按几何盒子

丛雨头部分三层壳：刘海（发壳大岛 6557 顶点的一部分）、脸（**独立岛 1992 顶点** y −0.135..−0.043）、
眼（8 个小岛 41~142 顶点）。用 `y<-0.05 & |x|<0.115` 这类盒子判脸，刘海壳 y 区间与脸重叠，
渲出来脸上两坨粉（v2 实测）。改成 bmesh 连通块 + 岛质心/规模判身份，一次到位：
脸岛判据 `500<n<5000 & zmax>0.90 & zmin>0.80 & ȳ<-0.075`，眼岛 `n<300 & ȳ<-0.085 & 0.82<z̄<0.90`。
（39 岛的 BFS 片段就在 `bake_basecolor_congyu.py` 里，可直接抄。）

## 坑三（小）：语义盒子的 z 带要按立绘核对，别连成一片

腰封黄带先写 0.40–0.565，与胸前蝴蝶结（同色）之间隔着「白上衣下摆」，渲图成大黄块；
立绘实际腰封到肋骨下缘即止。分区盒子改 0.40–0.48 + 胸前结限 `y<-0.115 & z<0.58`（胸凸 y 也到 −0.16，
不设 z 上界会把整个胸部画黄）。**每改一轮都要重渲 front 目检，别信「应该对了」。**

## 成本与复用

- 全程 `blender -b`：UV ~5s、烘焙 ~2min（2048px 两轮）、渲染目检 ~10s。
- 适用：所有零 UV 生成件（芦花、茉子、芳乃旧版同型）。**不适用已带 PBR 贴图的件**（小春——贴图已有，直接可用）。
- 分区底色是「语义近似」档：眼白/高光/花纹/领线留给手绘精修或贴图重绘，不在本管线内。

## 读数

- `_rigcheck/reports/ch_congyu_textured_probe.json`（按 docs/219 料不进库已出库、不再在库；可重跑复核：`blender -b --python _rigcheck/glb/glb_probe.py -- --glb 千恋万花-丛雨\绑定成品\congyu_textured.glb --out <out.json> --poses`）（438 poses / 136 failed / blocked 0，与 v3 交付逐项一致）
- `_rigcheck/reports/ch_congyu_textured_anim.json`（按 docs/219 料不进库已出库、不再在库；可重跑复核：`blender -b --python _rigcheck/anim/anim_probe.py -- --glb 千恋万花-丛雨\绑定成品\congyu_textured.glb --out <out.json> --step 2`）（idle 0.89 / walk 8.33mm）
- 目检渲染 `_rigcheck/reports/congyu_tex/v5/`（已出库，按 docs/219 料不进库；原为 front/side/back 三视角）
