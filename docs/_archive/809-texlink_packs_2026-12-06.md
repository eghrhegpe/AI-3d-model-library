# docs/809 — `texlink`：贴图包在「贴图生成*」里，不在智能网格

2026-12-06 · 关联 `docs/808`（贴图权威源）、`docs/807`（重导 GLB）

> 一句话：11 个服装/资产里 15 个「贴图生成*」包，**13 包四通道齐全**（basecolor/normal/roughness/metallic），只有芳乃私服的 `（2K）`/`（4K）` 两包是单图。`texlink` 按「通道齐优先、其次 2K」选包，把四张接回材质并打包，重导 GLB 即可带完整 PBR——芳乃从 `images 1 / 无 normal` 变成 `base+mr+normal 全 True`。
> 服役：证据
> 来源：用户「不少角色会专门放在校服/tripo生成/贴图生成，这个地方，而不是全塞智能网格」
> 状态：已落地（`run.py texlink`，默认只报）

## 一、目录现状（清点）

```
千恋万花-丛雨 / 私服         贴图生成（2Kpbr）        4 图  全
千恋万花-常陆茉子 / 制服      贴图生成（8Kpbr）        4 图  全
千恋万花-常陆茉子 / 忍者服    贴图生成（4Kpbr）        4 图  全
千恋万花-常陆茉子 / 私服2     贴图生成（4Kpbr-v1su）   4 图  全
                            贴图生成（4Kpbr）        4 图  全
千恋万花-朝武芳乃 / 制服      贴图生成（2Kpbr）        4 图  全
千恋万花-朝武芳乃 / 寝衣装    贴图生成                 4 图  全（含 .png normal）
千恋万花-朝武芳乃 / 私服      贴图生成（2Kpbr）        4 图  全
                            贴图生成（2K）           1 图  只有 basecolor
                            贴图生成（4Kpbr）        4 图  全
                            贴图生成（4K）           1 图  只有 basecolor
千恋万花-马庭芦花 / —        贴图生成（8Kpbr）        4 图  全
战舰少女-独角兽 / 常服        贴图生成（4Kpbr）        4 图  全
永不枯萎…-莲 / —             贴图生成（2Kpbr）        4 图  全
碧蓝航线-独角兽 / 幸福乐章    贴图生成（4Kpbr）        4 图  全
```

**目录名带分辨率标注**（`2Kpbr` / `4Kpbr` / `8Kpbr` / `2K` / 无后缀），文件名**不带**。所以分辨率只能从目录名读。

**文件名有四种变体**，不能按固定模板匹配：

```
X-v1_<name>_basecolor.jpg
X-v1_tripo_rgb_<uuid>.jpg          X-v1_tripo_normal_<uuid>.jpg
<name>_副本_basecolor.jpg          <name>_副本_normal.png
```

**位置也不统一**：多数在 `<资产>/<服装>/生成源（tripo3d-p2）/贴图生成*`；芦花/莲直接是 `<资产>/生成源（tripo3d-p2）/贴图生成*`（没有服装层）。所以查找是「先试服装目录，找不到回退资产层」。

## 二、选包规则（顺序不能反）

1. **通道齐的优先**。芳乃私服同时有 `（2Kpbr）4图` 和 `（2K）1图`——若先按分辨率挑，会选到只有 basecolor 的那包，PBR 永远补不全。
2. 同通道数下按 `2K → 无标注 → 4K → 8K`（用户口径：2K 默认）。
3. 选到 rank≥2（4K/8K）时打警告——那件**没有 2K 版**（芦花、茉子制服、两个独角兽），交付时需注明分辨率。

## 三、`texlink` 做了什么

```
run.py texlink --blend <blend>                      # 只报：选哪包、四通道各指向谁
run.py texlink --blend <blend> --apply --out /tmp/x.blend   # 真接，另存，不动原 blend
```

接法（`_rigcheck/tex/tex_link.py`）：

- `basecolor` → Principled 的 `Base Color`（已有 TEX_IMAGE 就换图，不新建）
- `normal` → `Normal Map` 节点 → `Normal`（colorspace `Non-Color`）
- `roughness` / `metallic` → 对应输入（`Non-Color`）
- **全部 `pack()` 进 blend** —— 这是关键。外部 jpg 一丢就是 0×0 白模，打包后 blend 自包含。
- 清掉「没人引用 + 图已失联」的残留（典型是被替换下来的 `tripo_rgb_*.jpg`）。

## 四、端到端验证（芳乃制服）

```
改前：images 1（tripo_rgb_22749613….jpg，0×0，未打包）
run.py texlink --apply --out /tmp/fangnai_tex.blend   → exit=0
run.py texprobe /tmp/fangnai_tex.blend                → exit=0，4 张 2048×2048 packed=True
run.py glb_export /tmp/fangnai_tex.blend --out /tmp/fangnai_tex.glb → exit=0
```

重导 GLB 的 JSON：

| 项 | 改前 | 改后 |
| --- | --- | --- |
| images | 1 | **3** |
| baseColorTexture | ✓ | ✓ |
| metallicRoughnessTexture | ✗ | **✓** |
| normalTexture | ✗ | **✓** |
| skins / animations | 1 / 5 | 1 / 5（不受影响） |

**images 是 3 不是 4**：glTF 把 metallic 和 roughness 合并进一张 `metallicRoughnessTexture`，这是规范里的最优形态，不是丢图。

## 五、一个意外的好消息

芦花 blend 里失联的那张是 `tripo_rgb_92b15838-1d32-4bc4-90a3-867e35c94419.jpg`，而 `贴图生成（8Kpbr）` 里的包恰好是 `马庭芦花v3-v1_tripo_rgb_92b15838-1d32-4bc4-90a3-867e35c94419.jpg`——**同一个 uuid**。说明这不是"换一张新图顶上"，而是**原位恢复**（blend 当初就是从这包导入的，只是外链断了）。这提高了 `texlink` 的可信度：它接回的是原配，不是替代品。

## 六、下一步

- 对 12 件「可重导」逐个跑 `texlink --apply` → `glb_export`，形成"重导前必过贴图门"的标准动作（`relink --write` 里应串成 texlink → texprobe → glb_export）。
- 芦花/茉子制服只有 8K：按 2K 默认口径，要么请生成端补 2K，要么在账里注明"交付用 8K"。**不要**自行降采样——那会改像素，属于贴图生产，不是绑定链路该做的事。
- `texlink` 目前对多材质（一件里多个 material）是"每个材质都接同一套图"，只在单材质件上验证过；多材质件要先做小样。
