# 1163 私服 face 442 面夹具：独立资产、独立夹具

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
python _rigcheck/hair_cut.py --obj <合并体> \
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
