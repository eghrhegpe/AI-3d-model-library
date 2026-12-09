# docs/815 — 「成品丢了」不等于「没素材」：独角兽两件的源还在

2026-12-06 · 关联 `docs/814`（relink 分桶）、`docs/1012`（独角兽重绑 runbook）

> 一句话：两只独角兽账里写着 `deliverable_lost=2026-12-04`，`relink` 于是把它们当"来源也缺"。实际 `rigcheck-assets/<资产>/<服装>/生成源（tripo3d-p2）/贴图生成（4Kpbr）/` 里 obj + 4 张 4K PBR + mtl 全在（各约 20MB）。已给两件补 `files.gen_obj`，`relink` 改成能区分「源在可重做 / 源也无」。
> 服役：现役
> 来源：用户「仓库里应该有可供绑定的素材呢」
> 状态：已落地

## 一、盘点：两份生成源都在

**战舰少女-独角兽 / 常服**

| 文件 | 大小 |
| --- | --- |
| 战舰少女-独角兽-v1.obj | 9.7MB |
| …_basecolor.jpg | 3.2MB |
| …_normal.jpg | 1.5MB |
| …_roughness.jpg | 1.3MB |
| …_metallic.jpg | 1.3MB |
| 战舰少女-独角兽-v1.mtl | 846B |

**碧蓝航线-独角兽 / 幸福乐章**

| 文件 | 大小 |
| --- | --- |
| 独角兽-幸福乐章3-v1.obj | 10.8MB |
| …_basecolor.jpg | 2.7MB |
| …_metallic.jpg | 1.7MB |
| …_roughness.jpg | 1.7MB |
| …_normal.jpg | 1.1MB |
| 独角兽-幸福乐章3-v1.mtl | 860B |

两套都是标准的 tripo-p2 四通道 4K PBR + OBJ。也就是说：**丢的是绑定成品（blend + glb），不是素材**。

## 二、账里补了什么

两件新增 `files.gen_obj`（这个字段 `validate_ledger` 里早就有，朝武芳乃在用）：

```json
"gen_obj": "rigcheck-assets/战舰少女-独角兽/常服/生成源（tripo3d-p2）/贴图生成（4Kpbr）/战舰少女-独角兽-v1.obj"
```

路径基准是 `rigcheck-assets/<资产>/`。写入前跑 `validate_ledger(require_full=False)`，只校在场键的类型，不重建整账。文件在盘已核对。

## 三、`relink` 的判断改了

原来：

```
战舰少女-独角兽  主  成品已丢失（已登记）  2026-12-04
```

现在：

```
战舰少女-独角兽  主  成品丢·源在（可重做 战舰少女-独角兽-v1.obj 9.7MB）  2026-12-04
碧蓝航线-独角兽  主  成品丢·源在（可重做 独角兽-幸福乐章3-v1.obj 10.8MB）  2026-12-04

共 6 处 glb 不在盘：可重导 0 / 素材台账 4 / 已丢失 2（源在可重做 2 · 源也无 0） / 无源 0
```

`gen_source_of()` 从 `rigcheck-assets/<资产>/` 递归找 `.obj/.fbx/.glb`，排除 `绑定工作区` 和 `参考图`，多个就取最大的。找不到才说「源也无」。

这条对未来的意义：`deliverable_lost` 从此不是一个终止状态——它只是「这一格空了」，旁边还有一格 `gen_obj` 说明能不能补。

## 四、要重做的话，起点在哪

不是 `relink`（那只管 blend→glb 重导），而是绑骨链的 S3：

1. OBJ 导入 → 检查朝向、尺度、UV 岛数（`s3gate` 会查 UV 岛 > 200 禁采样取色）
2. 按 `docs/1003` 判拆分（`split_gate` G1–G6）
3. `docs/1012` 的 runbook 里已有这两件的前次经验（73 骨 Rigify、heat 逐岛、torso_twist 峰值 189mm 等），可以照着复用
4. 绑完 `deliver` 出账，那时才删 `deliverable_lost`、写新的 `blend_sha/glb_sha`

## 五、还没做的

- 这两件的 `glb_tex` 没有（没有 glb）。等重做完由 `texstamp` 补。
- `docs/1012` 的 runbook 里写的还是旧路径（`常服/绑定工作区`），要重做时得先跟现在这份生成源对一遍。
