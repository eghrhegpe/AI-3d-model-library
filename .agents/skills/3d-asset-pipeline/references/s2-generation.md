# S2 · 生成 3D / Tripo / 变体登记 / 多服饰目录

## 入口

两条路，按用户意志选：

| 路 | 做法 | 详读 |
|---|---|---|
| WorkBuddy 3D 接口 | `--face-count 60000`（默认 50 万是灾难源）；obj 格式 + 四边面；输入互斥、ViewType 白名单 | `docs/004` |
| 指导用户去 Tripo P2 网页版 | 用户自己跑，下载 zip/fbx 交回；本仓只做归档与体检 | 本文件下节 |
| Tripo 网页图片模式（人跑或模型代做） | 上传立绘 → 生图 → 生成多视图四张 → 带四视图进模型页 | 本文件 §图片模式；双用写法见 [web-ui-dual-use](web-ui-dual-use.md) |

## Tripo P2 四变体入库（docs/705 + 713 + 714）

一条命令登记：

```
python _rigcheck\run.py genintake <资产目录> --zip <包/文件/通配> --dst <服装>/生成源（tripo3d-p2）/智能网格
```

- `--zip` 认 `.zip/.obj/.glb/.fbx`，单文件/目录/通配均可；包名会骗人，按扩展名改名（docs/121）。
- **FBX 原样归档为权威几何源**；genintake 当场调 `fbx_to_obj.py` 产焊后 OBJ 进体检链
  （12-07 起转换保留生成端原生 UV，`uv_peek` 能直接读到 vt；之前丢 UV 的存量件需重转），
  同 stem 的生成端原始 OBJ 不入库（docs/714 防呆规范）。
- 转换命令（手动补救时）：
  ```
  "C:/Program Files/Blender Foundation/Blender 5.2/blender.exe" -b --factory-startup -P _rigcheck/fbx_to_obj.py -- "<in.fbx>" "<out.obj>"
  ```
- 同内容跳过、异内容无 `--force` 拒绝；Blender 缺失/转换失败显式报错，不留半个 OBJ。

## 目录形状（docs/148 + 713 B 方案）

```
<服装>/生成源（tripo3d-p2）/智能网格/
├── v1/  X-服装-v1.{fbx,obj,mtl}    ← FBX 权威 + OBJ 派生
├── v2/  ...
├── v3/  ...
└── v4/  ...
```

- 目录名**不加服装后缀**；服装归属由路径层级 + `status.json.generations[].outfit` 表达。
- 服装层内生成源与顶层校服源**同名共存**（docs/713 B 方案，`visibleGens()` 按当前服装过滤）。
- 四变体归属：同 prompt 异 seed = 设计级；同底模异 remesh = 拓扑级（docs/119 §五，判据不同，分开记）。

## 多服饰提醒

第二套服装进门会撞五个单服装假设（参考图/叠加、变体读数、状态闸门、交付、绑定）——
断点矩阵见 docs/715；参考图串台修法见 docs/716。**第二套放候选目录**，顶层生成源只留一套。

## 图片模式：立绘 → 生图 → 四视图 → 模型页（2026-12-08 实测）

定位：**快速拿「可建模的四视图草稿」，不是无人值守产线**——提示词、子模式、槽序、侧视质量四处都可能翻车，翻车属常态。失败台账 F1–F9、价格表与页面结构见底稿 `docs/2026-12-08-tripo_image_mode_webgen.md`；动作库与坐标口径见 [web-ui-dual-use](web-ui-dual-use.md)。

| 步 | 人 | 模型（`plane=bu`） | 判据 |
|---|---|---|---|
| 上传 | 点上传框选立绘/三视图 | `bu.upload_file("input[type=file]", <绝对路径>)` | 输入框出现缩略图 |
| 生图 | 提示词**只写最小词**（如「高清」）→ 选比例/数量 → 4K 开关按需 → 点「生成图片」 | `fill_input` + `click`；等 40–60 秒 | 图在图且提示词非空才解禁；页脚 `免费 N/100` 增 1 |
| 多视图 | 结果卡悬停 → 点「生成多视图」，约 1 分钟 | 浮层小图标无 ref，按 `getBoundingClientRect` 换 `click_xy`（0–1000 归一化） | 新卡出现四格并带前/左侧/右侧/后 |
| 转 3D | 四视图卡点「多视图生成3D模型」 | 同上 | 跳 `/workspace/generate`，四图已在 2×2 输入格 |

代价（2026-12-08 本账号）：生图每次扣 1 次免费额度（11→12→13/100），**开 4K 开关也是 1 次、直出 4096×4096、积分不动**；**生成多视图 0 扣费**；历史卡「4K 10」是事后放大 10 积分/张；模型页 高精度 H3.5 65 积分（划线 135，能吃四视图）、智能网格 P2.0 100 积分；「分部件生成」「8K 贴图」标订阅专属。「会员 4K 免费 100 次」是用户口径，未核，别按它排预算。**4K 不等于原生细节**：产物文件名是 `upscaled_*`，官方 `size` 边长上限 3840（4096 已超出），所以 4K 是放大后处理，不补原图没有的细节，别拿它当「更精确的参考图」。（依据 [image-to-image](https://developers.tripo3d.com/en/docs/generation-image-to-image) `size` 节 · 底稿 §七）

**提示词纪律（硬要求，有官方依据）**：图片模式里「图＋文」走的是 **image-to-image** 语义，官方把 `prompt` 定义为 *Editing instruction*（示例是「把银色衣服改成透明玻璃」），而 `text-to-image` 明确不收参考图 → **文字是改图指令，不是画面描述**。所以输入图已带的姿势、服饰、背景一个字都不要再写：写「T-pose / 全身立绘 / 白底 / 高清细节」＝命令模型重画成那样，原图被覆盖（F2）。**保真优先级：先选模板（T-Pose / 3D增强 / 手办），其次只写一处最小改动，最后才考虑自由长句**（官方 `template` 设了就可不给 prompt）。拿不准就只写「高清」，出图先核「是否仍忠于输入」，跑偏继续删词。依据：[image-to-image](https://developers.tripo3d.com/en/docs/generation-image-to-image) · 底稿 §七。

**模型页子图标**：① 单图 ② 多视图 ③ 批量多图 ④ 编辑。切模式（高精度⇄智能网格）会回到①并**清空已带入的四图**（F5）；点③会把 4 张当 4 个独立任务、报价翻四倍（F6）。要四视图就点②重传，或回图片页重带一次。

**取图按页面标签核方向，别拿编号当方向**：官方多视图输出/位置序**固定为 `[front, left, back, right]`**（`image-to-multiview` 的输出 key 与 `multiview-to-model` 的 legacy 序都是这个；view-key 形式由服务端归一到该序），所以文件名 `multiview_0/1/2/3` ＝ 前/左/后/右；而 Studio 卡片按「前/左/右/后」**展示**，两者只是展示顺序不同。曾按编号断言「槽位错位」，已撤回——判据是页面标签，编号只用来对回官方 key。CDN 的 `multiview_*.jpeg?auth_key=…` 有时效，当场下载落盘。依据：[image-to-multiview](https://developers.tripo3d.com/en/docs/generation-image-to-multiview) · [multiview-to-model](https://developers.tripo3d.com/en/docs/generation-multiview-to-model/standard)。

### 出图三闸（全过才配进模型页）

1. **构图闸**：仍是一个符合目标的人，没被拼成多格、没丢配件、姿势没被改写（F2/F3）。
2. **槽序闸**：逐格核方向（脸朝画面右＝right、朝左＝left）。
3. **侧视闸**：手臂外展、手不挡脸、袖口不是糊团（F4）；过不了就别拿去建模。

三闸只判「能不能用」，不判观感；观感归人工评审。

### 模型页两档怎么选（官方口径，别按「清晰度高低」理解）

两档是**两条后端**，不是同一模型的低/高配：

| 目的 | 选 | 官方理由 |
|---|---|---|
| 绑定 / 游戏 / 实时 | 智能网格 P2.0 | 原生四边面，48–50,000 三角 / 48–25,000 四边，可直接进绑定；官方明确 **不支持** `smart_low_poly`、`generate_parts`、`geometry_quality` |
| 打印 / 高保真视觉 | 高精度 H3.5 | 三角面，面数上限约 5,000,000；出件后必须重拓扑才适合绑定 |
| 要分件 | 分部件生成（订阅）或本仓 S4b 拆分 | `generate_parts` 与 `texture`/`pbr` **互斥**：带贴图会被拒 `1004`，要分件就得关贴图——与本仓「先分件再贴图」的顺序相反，别混用 |

多视图建模的硬约束：**front 不可缺、至少 2 张、同一物体同一光照、建议 ≥256×256**；源图要主体清晰、干净背景。价格以 Studio 面板为准（API 文档价只作量级参考）。依据：[models/p2](https://developers.tripo3d.com/en/models/p2) · [multiview-to-model](https://developers.tripo3d.com/en/docs/generation-multiview-to-model/standard)。

### 翻车阶梯（按序退，别一次跳到底）

删词重生成（1 额度）→ 裁干净输入重喂 → 换生图模型重跑 → 放弃网页链路走 API（`gen3d_drive.py`，多视图需公网 URL，见 `docs/004`）。

产物去向：四视图当参考图落 `<资产>/参考图/补充参考/`（名带「四视图-前/左/右/后」+ 生成日期）；模型包走 `genintake`。花钱步一律停在确认前：卡片 4K 放大、提交建模都要人点头，模型只把价格与已填参数报清楚。

## 停止条件

- 四版全部归档 + genintake 体检读数落 `.work/variants/` 和 `reports/part/` → 进 S3。
- 选版结论写 `asset.json.files.gen_*`（基准版，不说最优，docs/717）。
- 生成件有拓扑/轮廓缺陷 → 告知用户局部重绘，不带病进 S4。
- 图片模式路由单独停：**三闸（构图/槽序/侧视）全过 + 四图落盘**才允许进模型页；任一闸不过 → 走翻车阶梯，不进 S3。

## 详读指针

`docs/004` 生成侧约束 · `docs/119` §五变体判据 · `docs/121` 防骗名 · `docs/705` genintake ·
`docs/713` 服装层内生成源 · `docs/714` FBX 防呆 · `docs/148` 命名法规 ·
`docs/2026-12-08-tripo_image_mode_webgen` 图片模式与翻车台账（证据）。
