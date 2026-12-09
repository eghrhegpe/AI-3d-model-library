# 朝武芳乃 walk 动态观感验证（2026-11-28）

> 一句话：芳乃 walk 动画引擎侧观感验证（Godot headless，两坑）
> 服役：证据
> 来源：本机实跑（Godot headless）
> 状态：11-28

目的：确认「mm 数字之外，walk 动画在引擎里播起来到底像不像走路」。渲染帧在
`千恋万花-朝武芳乃/.work/walk2_0..5.png`（Godot 4.7.2 headless + opengl3）。

## 结论

1. **动画真实生效**：6 帧腿部姿势逐帧不同——大腿前后摆、膝盖摆动相弯曲、手臂反向摆，
   与 Godot 侧生成的 keyframe 数据一致（Blender glTF 导出失效，动画在 Godot 里按帧写，见 3ea9791）。
2. **蒙皮质量观感与数字吻合**：温和包线（大腿±30°/膝 0..25°/臂±20°）下无可见撕裂、
   无黑边、裙摆随髋部转动自然。known_limits 里的 DEF-spine 274mm（±45° 全幅）在 walk 包线内不触发。
3. **贴图分区在动态下成立**：白衬衣/深蓝裙/肤色/灰袜在运动中无 UV 接缝闪现。

## headless 渲帧的两个坑（下次直接抄）

- **不 force_draw 就全是同一帧**：`ap.seek()` + `await process_frame` 后视口不重绘，
  `get_texture().get_image()` 拿到的是启动时那一帧。必须 `RenderingServer.force_draw(true)` 后再取。
- **GLB 实例旋转被重置**：`inst.rotation_degrees = ...` 在 `add_child` 后 global basis 仍是单位阵
  （原因未深究）。绕行：不动模型，给相机加 roll（本例 112°）让身高轴在画面里竖直。
  引擎正式使用时应直接用 Godot 导入器的 `-Z up` 修正或旋转父节点，不要靠相机找补。

## 后续

- 正式用途的朝向修正在导入层做（一次性），本目录脚本保持相机-roll 绕行即可。
- 眼部方案 B、正式贴图绘制不受本实验影响，继续按 `说明.md` 推进。
