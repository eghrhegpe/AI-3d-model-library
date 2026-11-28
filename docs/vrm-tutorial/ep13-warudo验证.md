# 第13集 Warudo 验证以及皮套使用演示 · 论文级整理

> BV16mx46LEst · UP「中二少年柳下书」· 7:39 · 播放 225 · 第 13 集
> 本集主题：**导出 VRM 后在 Warudo / VSeeFace 里验证皮套能不能用 + 面部捕捉 + OBS 接入虚拟主播**。这是「交付验收」环节。

## 1. Warudo 验证

- 打开 Warudo → 创建新场景 → 「基本配置」→「选择角色」→ 把导出的 VRM 移进 Warudo 角色文件夹 → 导入。
- 「推荐一套吗？推荐吧」（皮肤/背景配置走推荐）。
- **表情测试**：Alt1 笑 / Alt2 生气 / Alt3 伤心 / Alt4 惊讶 / **Alt+退格 清除表情**——**逐表情验证 ShapeKey 跟没跟上**。
- 手能动：「来试一下这手能动吗？这手也是能动的」——**手部 IK/跟手验证**。

**能搬什么**：「Warudo 导入 VRM 后逐表情（Alt1–4）+ 手部跟手验证」→ 写进 blender-anim-render 的 VRM 验收（导出后必须在 Warudo/VSeeFace 里跑一遍表情+手部，不是只看 glb 结构）。对应本 skill「验收回读」判据。

## 2. VSeeFace（UP 更常用的皮套软件）

- 「我比较喜欢用的是这个 **VSeeFace**，这个软件我感觉比那个 Warudo 方便一些，不过它渲染效果也没那么好」。
- 把 VRM 拖进 VSeeFace 角色文件夹 → 导入 → 选高品质 → 「面补 OK，现在它就有面补了」——**面补（face tracking）验证**。
- 「它有手部捕捉吗？没有手部捕捉，也够用了」。

**能搬什么**：「Warudo vs VSeeFace 取舍（Warudo 渲染好、VSeeFace 方便但无手部捕捉）」→ 写进 assets-3d-model 的皮套软件选型备注（按用途选：要渲染质量用 Warudo、要省事用 VSeeFace）。

## 3. OBS 接入（虚拟主播最后一公里）

- 「把这里关掉，它后面就变成透明的，我们可以直接用 OBS 来捕捉」。
- OBS 添加「游戏采集 → 特定窗口 → 选 VSeeFace/Warudo 窗口」→ 「允许窗口透明」→ 皮套进 OBS，可录可播。

**能搬什么**：「VRM 皮套 → 窗口透明 → OBS 特定窗口采集」这条接入链 → 写进 assets-3d-model 的「皮套交付到直播/录制」流程（最后一环，验证皮套真能上 OBS）。

## 4. 本集可搬进本工程的清单（汇总）

- Warudo/VSeeFace 逐表情+手部验收 → blender-anim-render VRM 验收回读
- Warudo vs VSeeFace 选型（渲染 vs 省事）→ assets-3d-model 皮套软件选型
- VRM→窗口透明→OBS 特定窗口采集 → assets-3d-model 皮套交付流程

> 本集 7:39 是「交付验收」集。核心可搬点是「导出 VRM 后必须在 Warudo/VSeeFace 跑表情+手部+面补，再进 OBS」这条验收链（对应本 skill「验收回读」不是只看文件，是真跑一遍）。