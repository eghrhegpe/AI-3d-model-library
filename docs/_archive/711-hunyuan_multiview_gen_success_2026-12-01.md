# 711 — 混元系多视图 3D 生成实测成功（朝武芳乃·居家服）

> 一句话：**混元系多视图 3D 生成首次跑通**：三视图裁图发布成 sharecode 直链 → front 主图 + right/back 进 `--multi-view`；两版均单 mesh/单峰（无三小人），单图 30 credits、多视图 40 credits（+10）；复验 `docs/004` 直链法（三图 200 + image/png）；产物留 `.work/` 未登记，待用户核读背/侧
> 服役：证据
> 来源：本机实跑（两版对照 + GLB 几何体检 + 并排 viewer）
> 状态：12-01 建

> **更名注记（2026-12-01）**：本文记录的「居家服」后更名为「私服」。文中路径、文件名与命令为当时事实，未改写；磁盘目录与 `asset.json` 现统一为 `私服/`，检索请用新名（见 `docs/714` §六）。

**日期**：2026-12-01　**状态**：本机实跑（两版对照）

## 一、结论

`docs/004` 的多视图直链法在本项目**首次完整跑通**：
三视图裁图（T 姿、袖分离）→ 发布静态目录拿 sharecode 直链 →
`front` 作主图 + `right`/`back` 进 `--multi-view` → 混元生成 → 单模型、配色正确。

## 二、两版读数

| 版本 | 输入 | 面数 | GLB | 顶点 | X 峰 | credits |
|---|---|---|---|---|---|---|
| 单图基线 | `front.png` base64 | 60,000 | 17.8 MB | 45,522 | 单峰 ✅ | 30（Face 10 + Normal 20） |
| **多视图** | front 公网 URL + right/back 多视图 | 60,000 | 18.6 MB | 45,800 | 单峰 ✅ | **40**（多视图 +10） |

两版均 `meshes=1 / materials=1 / images=1`，**无「三个小人」**——印证 `docs/004` 的
「拼图喂单图接口才会出三小人，多视图接口不会」。

## 三、执行要点（可抄）

1. 发布目录只放三张图 + `index.html`（`.work/mv_publish/`），静态发布。
2. 直链**必须带 sharecode**：`https://<prefix>.app.workbuddy.host/front.png?sharecode=XXXX`。
   发布后逐张 `curl -o /dev/null -w "%{http_code} %{content_type}"` 验证 200 + `image/png`——
   本次三张全部 200，字节数与本地一致。
3. `tools/rig/gen3d_drive.py --ref-url <front 直链> --multi-view '[{"ViewType":"right",...},{"ViewType":"back",...}]'`：
   **`ViewType` 白名单没有 `front`**（正面走主图），`right`/`back` 合法。
4. Prompt 与图片互斥（`docs/004`），本次未给 prompt，全靠三视图参考图。
5. token 有效期约 15 分钟（docs/004），本次轮询 150s 内完成，未触发过期。

## 四、产物与去处

- 两版 GLB/OBJ/预览：`千恋万花-朝武芳乃/寝衣装/.work/gen3d_hunyuan/`
- `compare_viewer.html` 并排对比（本地预览）。
- **未动 `asset.json`、未动校服交付件**——本轮为试跑，产物留在 `.work/`，
  等用户确认质量后才决定是否登记为服装层生成源。

## 五、待确认

服务商预览只给正面；背/侧贴图发白与否需用户在可旋转 viewer 里目视判定（本轮未擅自下结论，
沿用上一轮侧视误判的教训）。Tripo 侧由用户自行在网页版跑，届时可与之对比。
