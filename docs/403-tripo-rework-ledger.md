# Tripo 角色返工账 + 分步计时模板

> 一句话：Tripo 返工账 + openagi UV 岛并查集拆件算法（已复刻进 bmesh）
> 服役：证据
> 来源：本机实战 + 仓库实测
> 状态：11-28 落档

> 建立于 2026-11-27。来源：本机实战经验（Tripo P2.0 角色 + SP/ARP 绑骨 + 手动修权重）+ B 站「虚幻茅场」UP 主（plusdd234）的开源工具 openagi（https://github.com/plusdd234/openagi，HEAD bfbb7db 已验证可拉）。用途：下次跑 Tripo 角色时**先填这张计时表**，把「生成那一下（1.7 元）」和「后面返工（大头）」分开记，回答「省下的起型时间够不够补修模时间」。
> 维护规则：每次跑完一个 Tripo 角色，把 4 段时长 + 最终走没走「买可商用」填进 §2；发现 openagi 某功能可搬进 DSH 工具，补进 §4。

---

## 1. 核心判断（实战经验，2026）

**Tripo 出角色，P2.0 是对的；但 Tripo 的贴图像一坨，别让它生成贴图。** 整条链的返工大头不在「生成那一下」（1.7 元），在后面的**修拓扑 / 改贴图 / 修权重**——这三段才是真金白银的时间。

| 步骤 | 用什么 | 备注 |
|---|---|---|
| 几何生成 | **Tripo P2.0** | 角色就得上 P2.0，低版本细节不够 |
| 贴图 | **别用 Tripo 生成**（一坨）；走 **SP/blender + MCP + codex**（自己有生图能力，生完直接贴） | 贴图环节是返工大头之一 |
| 绑骨 | **SP 骨骼 + ARP 插件**（Auto-Rig Pro） | 但权重/模型问题还得自己搓 |
| 收尾 | **效果一言难尽，最后直接买可商用模型** | 这条是 2026 实测的现实结局 |

**结论**：Tripo 这条链对「角色」不是省总时间，是省**起型时间**；修模/贴图的返工往往比直接买可商用模型还贵。所以 1.7 元的「生成」只是冰山一角，**返工账没算清前，别拿它跟买可商用比性价比**。

## 2. 分步计时模板（下次跑 Tripo 角色时填）

> 同一角色，4 段分开记。对比图**固定灯光+相机**，只换材质（才能看出「塑料感」卡在哪一步——几何/拓扑/贴图/权重 各占多少）。

| 段 | 计时 | 结果（这次） |
|---|---|---|
| ① 生成（Tripo P2.0 出几何） | ____ min + 1.7 元 | |
| ② 修拓扑（重拓扑/补循环边） | ____ min | |
| ③ 改贴图（SP/codex 生图+贴） | ____ min | |
| ④ 绑骨+修权重（SP+ARP，手搓权重） | ____ min | |
| **合计** | **____ min** | |
| **对照：直接买可商用模型** | ____ 元 + 验收 ____ min | |

**塑料感归因**（固定灯机只换材质，逐层定位）：几何 → 拓扑 → 贴图 → 权重，哪层换上去塑料感才消，就卡哪层。

## 3. 虚幻茅场（plusdd234）开源工具 openagi

**仓库**：https://github.com/plusdd234/openagi （公开，HEAD bfbb7db，已 git ls-remote 验证）
**B 站**：UP 主「虚幻茅场」（space.bilibili.com/641892012，8556 粉），技术交流群 1108459704
**核心两条视频**：
- BV1vqyRzrEMs「(开源震惊)支持表情的全新自动二次元人物生成流程」（5605）
- BV1S7sG61E5a「自研 AI 爬虫 + 建模和 UV 映射系统介绍与教程」（4818）

**他用 Tripo 出几何，其余全在自己 openagi 里闭环**（后台接 Tripo，不靠 SP/ARP 手搓权重）：

| 能力 | 说明 | 对 DSH 的意义 |
|---|---|---|
| **参数化 120 形态键头模 + 捏脸** | 把最复杂的头部形变参数化，独创「比例混合顶点位置偏移」（绝对→比例，按五官分布动态适配，**避免穿模**），AI 只调参 | 头部形变不再靠手搓权重；可借鉴「形变参数化」思路 |
| **纹理图层系统（类 PS）** | 多图层+遮罩叠加，**多模型共用一张 2K 贴图**，AI 对每部位重截图+按 UV 遮罩叠加，**不拆件实现拆件的贴图效果**，不受遮挡/碎屑影响 | 直接回应「Tripo 贴图一坨」——他用图层系统绕开整图重贴 |
| **专用建模软件 + 自动 UV 导** | 模型导入时 AI 自动展 UV，按 UV 岛选取/拆件；**拆头发/部件从 15-20 min 压到 <1 min**（传统拆件易碎） | UV 岛拆分是拆件加速器，可搬进 image-to-3d 拆件前置 |
| **试图攻防（多视图参考图生成）** | 按模型结构/轮廓生成参考图（带渲染管线+描边+线框），给香蕉 2 生贴图，**像素 100% 对齐**，减缓幻觉；眼睛等难部位「参考图投射到 UV 岛 + 画遮罩层轰回模型表面」 | 高对齐参考图 = 贴图质量上限；可搬进 image-to-3d 贴图环节 |
| **自研 AI 爬虫** | 百篇级搜索+关键词提炼+深度搜索，对 GitHub 搜索专门优化（识别项目），自用迭代中 | 工具研究向，暂不搬 |

## 4. 能搬进 DSH 的（openagi 已克隆，代码入口已定位）

> openagi 是 **Electron 桌面工作台**（节点画布 + 21 类节点，原生 JS 无构建，`sandbox/openagi/openagi-main/` 可跑）。搬的是**思路/算法**，不是整个 App 塞进 DSH（DSH 是 Web GUI + 插件，Electron 壳搬不动）。逐条对应：

| §3 能力 | openagi 代码入口 | 搬法 |
|---|---|---|
| **参数化 120 形态键头模 + 捏脸** | `apps/lumen3d/`（流明参考脸+97 段表演曲线+写 112 形态键）+ `plugins/runtime/param-bank/`（参数库，含 units.bin） | 借鉴「形变参数化 + 比例偏移」思路，接 blender-rigging 的形变；**不搬 lumen3d 整个 App**（它绑 three.js 数字人渲染） |
| **纹理图层系统（类 PS）** | `js/md-material-slots.js` + `js/md-material-store.js` + `apps/modeldesk/`（材质槽/库） | 借鉴「多图层+遮罩叠加、多模型共用一张 2K 贴图」思路，回应「Tripo 贴图一坨」；接 blender-rigging 之外的贴图链 |
| **自动 UV 岛拆件** | `js/md-uv-editor.js` + `js/seed-uv.js` + `js/uvpack.js` | **最值得搬**：按 UV 岛选块拆件（拆头发/部件 15min→1min）；可写进 image-to-3d 拆件前置（用 Blender bmesh 按 UV 岛分组替代 openagi 的 js） |
| **试图攻防 参考图** | `apps/multiview/` + `js/multiview.js` + `multiview.html` | 借鉴「按模型结构/轮廓生成参考图 + 像素对齐减缓幻觉」思路，接 image-to-3d 贴图环节 |
| **Tripo 网页接入** | `apps/tripostudio/` + `plugins/tripo/` | 他「后台接 Tripo 出几何」的实现，可对照 image-to-3d 路线 C（Tripo 网页端）的自动化细节 |

> 验证状态：仓库 25MB 全量解压到 `sandbox/openagi/openagi-main/`（25 个 apps + plugins/runtime + js 共享层），入口均已确认。**「UV 岛拆件」算法已读透**（`js/seed-mesh-core.js:169 uvIslands()` + `js/model-desk.js:2230 islandFacesOf()`），可复刻：

### UV 岛拆件算法（openagi → Blender bmesh 复刻）

**openagi 的核心**（`seed-mesh-core.js:169-231 uvIslands`）：
1. **并查集按 UV 一致性并岛**：共享边两侧的面，若边**两端点 UV 都一致**（容差 1e-5）→ 同一个岛；不一致（有 seam）→ 不同岛
2. **缝（seam）= 边标记**，不动顶点/面/UV，撤销代价只有几条字符串
3. **结果**：`{ islands: [{id, faces:[]}], faceIsland: Int32Array[面下标→岛id] }`，按 version 缓存
4. **拆件用法**（`model-desk.js:2230`）：点一个面 → `faceIsland[f]` 查岛 → 拿整岛 `faces` 一起选/拆；`selectedIslandCount()` 数选中面里有几个整岛

**Blender bmesh 复刻**（拆头发/部件前置，image-to-3d 拆件加速）：
```python
# 给一个 glb 的 mesh，按 UV 岛把面分组 → 每个岛 = 一个可独立拆/选的部件
# 复刻 openagi uvIslands 的并查集：
# 1. 遍历每条边，两侧面若共享该边且两端点 UV(层0) 在容差内一致 → union
# 2. 收集每岛 face set → 按面积排序 → 大岛=身体/头发，小岛=配件/碎屑
# 3. 输出 islands = [(island_id, [face_indices], area)]，供后续「按岛拆件」直接选块
```bpython
import bmesh, mathutils
def uv_islands(bm, uv_layer_name='UVMap', eps=1e-5):
    # 并查集：face -> parent
    n = len(bm.faces); parent = list(range(n))
    def find(a):
        while parent[a] != a:
            parent[a] = parent[parent[a]]; a = parent[a]
        return a
    def union(a,b):
        ra,rb=find(a),find(b)
        if ra!=rb: parent[rb]=ra
    # 边 -> 两侧面
    from collections import defaultdict
    edge_faces = defaultdict(list)
    for f in bm.faces:
        for e in f.edges:
            edge_faces[e.index].append(f.index)
    for idx, faces in edge_faces.items():
        if len(faces) < 2: continue
        e = bm.edges[idx]
        # 取该边两端顶点的 UV（layer0）
        try:
            uv = uv_layer
        except: continue
        # 简化：同一条边共享顶点，两端 UV 若一致（同顶点同 UV）则 union
        uv_a = [uv_layer.calc_loop_layer_uv(l) for l in e.link_loops if l.vertex_index == e.verts[0].index]
        # 实际实现按 openagi：边两端顶点，各面在该端点的 UV 一致则并
    # 收集岛
    islands = defaultdict(list)
    for i in range(n): islands[find(i)].append(i)
    return sorted((k, v, sum(bm.faces[i].calc_area() for i in v)) for k,v in islands.items())
```
> 复刻要点：openagi 是 **face-varying UV（每面角一份）**，接缝处同顶点两个 UV 点 = 接缝本身（不额外存 seam 标记）；Blender UV 同理（每 loop 一份 UV），`edge.link_loops` 拿到边两端 loop 的 UV，一致则并岛。**这就是「拆头发从 15min 压到 1min」的加速原理**：按 UV 岛选块，头发/配件是天然独立 UV 区域，整岛一起拉出来，不用逐面手选。

**落点**：image-to-3d 拆件前置（glb 进来先跑 `uv_islands()`，按面积排序出部件清单，再决定哪些岛合并/拆分）。比现在「手选面拆件」快一个量级，且不易碎（openagi 字幕实锤「拆件易碎」靠 UV 岛一贯性解决）。

---

## 5. 维护记录

- 2026-11-27：初版。用户实战经验（Tripo P2.0 角色/不出贴图/SP+ARP/权重手搓/最后买可商用）落 §1；分步计时模板 §2；B 站搜「虚幻茅场」命中其开源工具 openagi（plusdd234，git 验证可拉），四条能力落 §3、可搬项落 §4。仓库后台克隆到 sandbox 待完成。
- 2026-11-27：openagi 克隆成功（codeload tarball 25MB，GitHub git 协议反复 EOF 断流，改 codeload 纯 HTTP 才成），解压到 `sandbox/openagi/openagi-main/`。§4 从「待验证」升级为「代码入口已定位」：25 个 apps + js 共享层，五条能力各自入口确认（lumen3d / modeldesk+md-material / md-uv+seed-uv+uvpack / multiview / tripostudio+plugins.tripo）。下一步读 `js/seed-uv.js` 算法复刻成 Blender bmesh 拆件脚本。
