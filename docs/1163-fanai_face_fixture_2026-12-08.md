# 1163 私服 face 442 面夹具：独立资产、独立夹具

> 一句话：把私服 442 面按固定拼接顺序做成独立夹具（face 面 id `[10968,11410)`），face 断言从 unverified 变 pass 且不污染独角兽。
> 服役：证据
> 来源：1162 定的 442 归属；spec `fixtures/fanai_face_442_spec.json` 可重建
> 状态：12-08 建；合并体 sha16 `18a8d5b82ac1b7ed`（2.8 MB 不入库）

## 1 为什么单独做
docs/1162 已定：442 面属「千恋万花-朝武芳乃 私服」，独角兽常服没有该组。
为了让 face 断言从 `unverified` 变 `pass`，又不污染独角兽，夹具必须**按资产隔离**。

## 2 私服没有单网格，用拼接规范固化
盘上只有 9 个拆件（`_rigcheck/.work/trials/t3_shells/fanai_私服_weld_packed/`）：
body 10,968 / face 442 / hair 4,437 / acc 2,719 / belt 528 / hand 2,758 / legs 5,304 / shoe 1,687 / skirt 964
= **29,807 面 / 65 壳**（与 docs/1120 对得上）。

按固定顺序 `body,face,hair,acc,belt,hand,legs,shoe,skirt` 拼成单网格后，face 件的面 id 是连续区间
**`[10968, 11410)`**，共 442。拼接规范与每件 sha16 记在 `fixtures/fanai_face_442_spec.json`，
合并体 sha16 `18a8d5b82ac1b7ed`（2.8 MB，不入库，按 spec 可重建）。

## 3 实测
```
python _rigcheck/hair/hair_cut.py --obj <合并体> \
    --face-faceset _rigcheck/fixtures/fanai_face_442_faces.json \
    --expect-face 442 --outdir /tmp/fanacut --json m.json
```
结果：`shells=65`、`total=29,807`、`hair=6,914 / body=22,893` 账平、
`face_group = {expect:442, count:442, status:pass, not_in_hair:0, asset:fanai_private}`。
**断言从 unverified 变成真 pass，且带 asset 标签回执。**

## 4 新增两条测试（共 7 条）
- `test_obj模式face断言能pass`：清单落在 body、不落 hair → pass，且带回 asset；
- `test_face面落进hair必须报错`：清单故意塞一个 hair 面 → 必须 SystemExit。

`_rigcheck/README.md` 新增「夹具清单（互不可混用）」：hair958 属独角兽、fanai_face_442 属私服，
并写明「拿去断言独角兽会永远 fail」。

## 5 SOP 收口
至此这条线形成闭环：**面集驱动拆件（faceset + 面账）→ 权重归一化 + head reroot → 可选内衬头壳
→ 缺陷按证据记录（无头壳 / 背面贴图未绘制）→ 跨资产夹具隔离**。启发式只做体检，任何部件口径都要
有版本化面集与 sha。

## 6 视觉验收（账不平不能代替眼）
面数账只说明「拼起来总数对」，不说明「拼对了」。补渲两轮：

1. **合并体五视图**（`_rigcheck/.work/trials/fanai_face_fixture/fanai_merged_fiveviews.png`）：
   完整角色——双马尾、和服上衣、宽袖、腰带、短裙、靴，无散件、无错位、无重复件。
2. **face 442 高亮**（`fanai_face442_highlight.png`）：把区间 `[10968,11410)` 赋红色，
   正面视角红色精确落在**双眼与嘴**上，侧/背视角不出现红块。
   → 面 id 区间与「眼/眉/嘴贴片」语义一致，夹具可信。

形状证实了 1162 的判断：这是朝武芳乃私服的 BJD 风格角色，与独角兽常服（长发披肩 + 花环）形态完全不同，
两个夹具不可能混用。

### 相机踩坑（三次才对）
- 第 1、2 次用 `me.vertices` 局部坐标算 bbox，但 `obj_import` 会给对象加旋转/缩放 → 相机对准了空处；
  必须 `ob.data.transform(ob.matrix_world)` 把世界变换烘进网格再算。
- 第 3 次把高度轴当成 y（obj 原始坐标），导入后实际是 **z 为高度**（bbox z 0…1），
  改用 `mx[2]-mn[2]` 作 H，并统一用 `(center-loc).to_track_quat('-Z','Y')` 对准，才一次成型。
