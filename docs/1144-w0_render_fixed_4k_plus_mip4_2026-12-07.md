# 1144 · 渲染修好了：黑块根因是 UV 层错位，A′ 4K 视觉验收通过

> 一句话：黑块不是贴图问题、也不是 margin 问题，是 **`pack_islands` 作用在 active UV 层**——我新建了 `hpack` 但没设 active，pack 改的其实是老的 `UVMap`，而材质和 bake 读的是 `hpack`（未打包的原 UV），两层错位 → 采样落到空白。加上 `me.uv_layers.active = uv_new` 后一次跑通：**4K 与 mip4 三视图无黑块、无杂色，mip4 只是正常软化。**
> 服役：现役
> 来源：用户「试试看」
> 状态：2026-12-07 建；Check1 视觉通过

## 一、根因（三条猜测只对了一条）

之前猜的三条里，真正致命的是第一条的变体：

- ~~`uv_layers.active_render`~~：设它有报错（`remove`/属性返回 None），不是主因；
- **`uv_layers.active` 没设**：`bpy.ops.uv.pack_islands` 只改 active UV 层。新建 `hpack` 后 active 仍是 `UVMap`，pack 把 `UVMap` 重排了，`hpack` 还留着原 UV；材质与 bake 的 UVMap 节点指向 `hpack` → 采样落在新图集的空白区 → 黑条。
- margin 不是主因：margin 从 16 提到 32 后黑块形状没变。

修法就一行：新建层后 `me.uv_layers.active = uv_new`。

## 二、bake 结果

`split/hair_bake_4k_v2.png`：4096²，**非空像素 65.3%**（>60% 验收线），内容只有发丝与花饰，岛间空白干净。

## 三、4K vs mip4（`split/hair_w0_4k_vs_mip4.png`）

三视图（正面/侧面/背面）各两版，Material 走 Emission + 贴图（无光照，颜色 1:1）：

- **4K 排**：发丝边缘锐利，花瓣、花饰细节清楚；
- **mip4 排**（4096→256 BOX→BICUBIC）：整体柔化，发梢边缘糊 1–2px，颜色仍是发色与花饰色，**没有出现异色块、没有黑边、没有邻块串色**。

这与 1135 的纯色 mip 预演结论一致（软化但不裂），且这次是**真实纹理**的实证。

## 四、判决

| 项 | 结果 |
|---|---|
| A′ 4K 拆集 + 重打包 | 43/48 ≥16px（2K 口径），4K 全过 |
| bake 4K | 成功，65.3% 覆盖 |
| Check1（mip4 边界可见性，视觉） | **通过**——无黑边、无杂色，仅正常软化 |
| Check2（红对断裂） | **未判**：新 UV 下 48 岛已重排，原 203 条缝的空间位置变了，需在新布局上重新定位再判 |

## 五、下一步

1. 在新 UV 布局下重算红对（原岛 → 新岛位置），定位 18 对的新 UV 段；
2. 用同样的 Emission 渲法出「缝附近局部放大」，判 Check2；
3. 全过后写 `2026-12-08-w0_final.md` + 三态结论 + 指纹（stageB 45,367 面 / 48 岛 / bake hash / 日期），parts.json `status: approved`。
