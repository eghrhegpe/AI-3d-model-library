# 191 — 性能轮③：查看器前后端热路径 + 探针 Python 循环（2026-12-01）

> 一句话：**性能轮③（查看器/探针 + CLI 链两轮）**：先毙两条——「10MB 首屏」实为零引用外部快照（真实入口 ≈1.5MB，gzip 回环无收益不做）、「reload 加 gate 短路」撞 gate 跟资产走的既定语义。落地的：后端 obj-three 字节缓存（122→15ms）、挑探针头部扫 `armature`（免 32 份全量 parse）、`_status_asset`/intake mtime 缓存；前端读数按 URL 缓存（obj-three 排除+fresh 清键）、edgeTable 预排序、`posedAttr` 专用缓冲（首版就地覆写会污染共享 rest 缓冲，浏览器复测拦下）、UV 重入短路、失败不落 partmap/uv 表。探针四件 numpy/foreach 化，全部 `git show HEAD:` 基线双跑 **JSON 深比全等**。CLI 链第二轮（`f010140`）：`backup_manifest` 并行哈希 15.6→5.2s 清单逐字节等、`obj_peek.tri_only`（tri 与 peek 全等）让 `table` 3.16→1.20s；又修正报告两大误判——「gate 17.4s 大头在垃圾件」实为冷读+旧基线（热后单件 0.30s）——范围修正照做（非资产区排除、`--all` 恢复），后拍板再把生成源件分区为「素材」（`counted=False` 不计判定、读数仍留 gate.json），交付判定只剩 1 个真 FAIL（鞍马小春指针件 EMPTY_CHAIN，修件或补登记待定）、「并行 peek」对 GIL-bound 无效；scan_tree memo/scandir 改造收益<1s 且撞「旧读数冒充」硬规矩，拒
> 服役：证据
> 来源：工具仓 `6c8e1c8`+`f010140`；contract 13 项 + a11y 14 项 + 真浏览器 A→B→A 零重拉 + Blender A/B 四连
> 状态：12-01

上一轮子代理三份锐评（viewer 前端 / Blender 探针 / viewer_serve 后端）逐条复核后落地有效项。
复核结论先记两条**不采信**的（防止后人再试）：

1. **「10MB 静态首屏」失实**：`defect_viewer/refs/js/hunyuan_index.js`（10,221 KB）是全仓零引用的外部站点快照，
   浏览器永不请求它；首屏入口资产实测 ≈1.5MB。no-store 一刀切与无 gzip 是真的，但按实测回环带宽
   压缩 CPU 反噬大于传输节省——**gzip 不做**，vendor 缓存策略属 R13 既定 dev 决策，不动。
2. **「setAsset reload 加 gate 短路省重建」无效**：gate 跟资产指针件身高走，换资产几乎必变，
   短路判据形同虚设；真要省得拆「重铺颜色」与「重建几何」，本轮不做。

## 改动与实测（工具仓 commit `6c8e1c8`）

| 处 | 改动 | 验证 |
|---|---|---|
| `/api/obj-three` | 响应体按 mtime 缓存序列化字节（`_RAW_JSON_CACHE`），`_json` 支持 bytes 直通 | 2.8MB 件 122ms→15ms（起服务实测，同盘两次） |
| `/api/defect` 挑探针 | 顶层 `armature` 改头部 64KB 扫描（实测 32 份键位都在 163 字节内）+ mtime 缓存 | 32 份新旧取值逐份相等；免每调用全量 parse ≈59ms |
| `_status_asset` | 整表按 (mtime,size) 缓存，返回浅拷贝 | 12 资产新旧输出全等 |
| `/api/intake` | 逐份 (mtime,size) 缓存 flags/neutral/asset 现算结果 | 响应体不变；每请求全文读+正则归零 |
| 前端 `loadJson` | reports/ 读数按 URL 缓存已解析对象；`/api/obj-three` **排除**（同 URL 内容可重生成）；`fresh` 分支 `cacheDel` | 真浏览器 A→B→A 资源计时：defect json 全程 1 fetch |
| 前端 `renderEdgeTable` | `allRecords` 在 `applyData` 一次预排序（V8 稳定序），筛选/切 tab 不再全量重排 | contract「表 400 行按 mm 降序」原样过 |
| 前端 `setPosed` | `posedAttr` 专用缓冲 + 每姿态 `_posedF32` 一次摊平；**绝不写共享 posAttr**（首版就地覆写会把 mesh/wire 的 rest 缓冲改掉，浏览器复测前拦下） | 13 姿态轮巡 + posed 层开关往返后 `__V.sampleDef()` 不变 |
| 前端 `drawUV` | (DATA,贴图,uvs 长度) 三元组凭证重入短路；贴图 onerror 作废凭证 | UV 页重进 dataURL 逐字符同长 |
| 前端 partmap/uv 缓存 | 失败响应不再写回 Promise 表（cacheDel），抖动不再钉死到 ⟳；「存 Promise 为并发去重」的原设计保留 | 契约/a11y 全绿 |
| `stage3d` resize | 事件侧 rAF 去重（导出 resize 保持同步，调用方语义不变） | contract 13 项 |
| 抽屉搜索 | 150ms 防抖 | a11y 14 项 |
| `glb_gate` 权重解剖 | numpy 批量（分量序累加=位级同 `sum(row)`；布尔展平 C 序=Counter 累加序）；无 numpy/非常规容器自动退回原慢路 | unicorn(34k)+芳乃(50k) 两 GLB 新旧报告 JSON 全等 |
| `defect_export` UV | `foreach_get` + `np.unique` 首现（polygons 按索引序遍历=loop 索引序，首现语义同） | 丛雨 12 姿态读数 JSON 全等（uvs 非空） |
| `anim_defect_export` 归因 | 每边算一次 half/mid（原帧级+动作级同值双累加） | step10 动作读数 JSON 全等 |
| `asset_rig_frame` | 逐顶点 `matrix_world @ Vector` 换 `riglib.xform`（bbox 只留 4 位，f32/f64 差不可见） | 输出 JSON 全等 |

**方法学**（延续 189）：探针改动一律 `git show HEAD:` 取基线、同输入双跑、输出 JSON 深比——
「读数等价」是承诺不是直觉；Blender 串行跑（GPU 既定）。doctor 的 table/toollint 两处红是并行会话
`hy31_bind_lab.py`（未入库脚本顶了工具计数），与本提交无关。

## 不做清单
- B 类进程合并（三探针各开 Blender 导同一 GLB / 开同一 .blend）：权威测量链，按 188 口径需拍板 + deliver 全链复测。
- `dominant_bone` numpy 化：Blender 无逐顶点组批量 API，CSR 重构量大收益小，留 A2 原样。
- 线程模型（无界 ThreadingHTTPServer）与 `_META_CACHE` 无上限：当前规模无感，动它属行为变更。

## 第二轮：CLI 工具链（run.py / status_scan / backup_manifest / docgen / glb_gate）—— 工具仓 `f010140`

同一子代理方法又交了一份 CLI 链报告（7 条）。复核后落地 2 条、修正 3 条诊断、否决 2 条。

落地（实测输出不变）：
| 处 | 改动 | 实测 |
|---|---|---|
| `backup_manifest` | sha256 串行 → `ThreadPoolExecutor(4)`（`rows.sort()` 兜底收集顺序无关；hashlib 大块 update 放 GIL，同 188 预哈希口径） | 489 文件/5.34GB **15.6s→5.2s（3.0×）**，重算清单与现盘**逐字节一致** |
| `obj_peek.tri_only` + `docgen._source_tri` | f 行一遍扫 arity（tokenize 逐字同 `load_obj_faces`、折算照抄 `peek`），只服务 tri 单字段 | 4 件未出库资产 tri **与 peek 全等**；`run.py table .` **3.16s→1.20s** |

对报告的修正（**别照单执行**）：
- **#2「gate 越界是 17.4s 大头」不成立**：热缓存 + 上轮 numpy 后，80MB 垃圾件单件实测 **0.30s**（报告的 2.678s 是冷读 + numpy 前基线）。`gate` 的秒级耗时主要花在**真实大件与冷缓存**，排除垃圾件几乎不提速。#2 的真实价值是**判定污染修正**（8 条非交付记录、5 个 FAIL 混进整树闸门 PASS/FAIL），不是性能——且改 `gate.json` records 属测量链，**需拍板**，未擅动。
- **#3 机制说反**：「4 未出库资产各重扫整树」——`_mesh_files` 的 walk 实测 ≈0.00s（189 轮 `_LISTING` 缓存已吃掉）；真成本是 4× 全量 `obj_peek.peek`（2.8s）。建议的「ThreadPool 并行 peek」对 **GIL-bound 纯 Python 无效**——正解是轻量化（`tri_only`）而非并行。
- **#4/#5 否决**：scan_tree 进程内 memo（单命令独立进程本就无跨命令复用，doctor 内多扫一次省 <1s，且 memo 有「旧读数冒充」硬伤，撞 AGENTS + 189 教训）、classify 换 scandir（0.19s、已按路径 memo 到 698 唯一）——收益不抵风险。

**复用一条方法学**：报告给的单件/命令耗时，**必须区分冷/热缓存 + 是否含上一轮加速基线**——否则会把「已修完的旧瓶颈」当「待优化大头」。本轮 #2、#3 两条都栽在这上面。

## 第三轮：gate 扫描范围拍板落地（同日，用户「试试看能不能排除」）

`glb_gate.py` 目录模式新增默认过滤：扫描根 == 仓库根时，只进 `status_scan._is_asset_dir` 认得的资产目录
（判据单源复用，未抄第二份）；`--all` 恢复真实全树；子目录/单文件调用行为不变。
复测（同盘新旧双跑）：**移除 9 条非交付记录**（`_animlib`、`_rigcheck/legacy`、`_rigcheck/reports/_arp/_graft`、
`reports/gen`、`upstream/`×4——比复核时多找出 `reports/gen/fangnai_fbx44.glb` 一条），
**保留的 57 条记录逐字段 0 diff**；`--all` 与旧版 66 条/counts 完全一致。
`run.py gate .` 正式重测：**PASS 54 / FAIL 3**，3 个 FAIL 全是真资产发现
（鞍马小春-带贴图 与 莲-水手服三角面_带动作 各 5×TWIST_FED、koharu_sym_animated EMPTY_CHAIN）——
旧口径里这 3 条真 FAIL 被 5 个垃圾 FAIL 稀释在 66 条中。AGENTS 闸门行已加一行触发器。
耗时侧收益小（1.6→1.2s 热缓存），本轮价值在判定纯度。

## 第四轮：生成源件 = 素材分区（同日，用户「这两是 tripo 带动作的…看是否需要修改原件」→「试试看」）

归属复核：3 个 FAIL 并不同质——两个 TWIST_FED 在 `生成源（…）/` 目录（鞍马小春-带贴图、
莲-水手服三角面_带动作），**非交付指针**，Tripo 原始件权重挂 twist 族是生成侧已知事实（100-AUTORIG 线）；
EMPTY_CHAIN 在**真指针** `千恋万花-鞍马小春/绑定成品/koharu_sym_animated.glb`（neck/hand/hip/forearm/toe 整族 0 权重，（dangling-ok：绑定成品已清理）
known_limits 只登记过「指骨未落在手心」没有这条）。

**决定：不挪文件、不改原件。** 生成源目录是 v3 `model_dirs` 登记与反查生成侧的锚点，
移动=断变体页/overlay 契约。改为 gate 分区（工具仓 `77c4316`）：
- `zone` 判据 = 路径任一目录段命中 `status_scan.is_model_dir_name`（与 layout/指针正则同词表，单源）；
  目录模式（非 --all）素材记录 `counted=False`，`counts` 只数交付区，新增 `counts_source`；
  单文件与 --all 判定不变（deliver 链回归过：生成源单件仍计 FAIL）。
- `summarise_gate` 同步尊重 counted。整树复测：**交付 38 条 PASS 21/WARN 16/FAIL 1；素材 19 条（FAIL 2）**，
  57 条 records 与分区前逐字段 0 diff（仅新增 zone/counted 两键）。
- gate.json 里素材读数保留可查——「查看器新增文件夹」的需求由 records 的 zone 字段承接，UI 侧待真有消费者再做。

**遗留活口**（待用户开轮）：指针件 EMPTY_CHAIN 二选一——补权重修原件，或按此口径写进鞍马小春 known_limits 后放行。
