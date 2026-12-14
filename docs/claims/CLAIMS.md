# 结论台账（自动生成，勿手改；改 claims.jsonl）

合计 21 条：ACTIVE 16 / STALE 0 / WITHDRAWN 5；check 报错 0。

## WITHDRAWN

- **C-1210-07** 「正面可见脸 37.8mm / 32‰H」——把前壳 bbox 下界当成了发际线 → `37.8 mm`
  - 口径 `front_shell_bbox_zmin`；件 `deli v4 head`；被 C-1210-08 取代
  - 注：前壳 zmin 来自侧发条（见 C-1210-06）；用它减颏高得到"可见脸"，等于把侧发长度算成脸被遮的量
  - 复跑：`blender -b /home/user/dev/AI-3d-model-library/_archive/work-2026-12-10/.work/tripo_h35_miko_2026-12-08/chain_koharu_pin3_fix_wrist_v7.blend --python _rigcheck/head/head_split.py -- --obj head --face-split 12`
- **C-1210-13** 「hc UV 可直接用于贴图验收」——从未被真实贴图验证过 → `YES -`
  - 口径 `assumed`；件 `deli v7 head`；被 C-1210-12 取代
  - 注：head 的 SEAM_CLEAN 只是 UV 几何判据（缝长/畸变/翻面），不含"图集是不是对的"这一维
  - 复跑：`python3 _rigcheck/uv/uv_verdict.py --part head=/home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/uvcheck/head_v7c.obj`
- **C-1210-14** 「head 里 2088 面（25.2%）是双份几何」 → `2088 faces`
  - 口径 `area_fraction_guess`；件 `deli v3 head`；被 C-1210-15 取代
  - 注：量化后不成立：head 只有 138 边颈洞 + 2 条 48 边细条三个边界环，是开口颈杯
  - 复跑：`blender -b /home/user/dev/AI-3d-model-library/_archive/work-2026-12-10/.work/tripo_h35_miko_2026-12-08/chain_koharu_pin3_fix_wrist_v7.blend --python _rigcheck/head/head_split.py -- --obj head --face-split 12`
- **C-1210-16** 「4.46 头身 = 4 头身 Q 版、比 6 头身大 35%」 → `4.46 头`
  - 口径 `part_bbox_with_neck_overlap`；件 `deli v4 head`；被 C-1210-17 取代
  - 注：4.46 是分件口径（head bbox 含颈圈重叠），与参照的剪影口径不可直接比
  - 复跑：`blender -b /home/user/dev/AI-3d-model-library/_archive/work-2026-12-10/.work/tripo_h35_miko_2026-12-08/chain_koharu_pin3_fix_wrist_v7.blend --python _rigcheck/head/head_split.py -- --obj head --face-split 12`
- **C-1214-02** （已撤回）4Kpbr 目录是旧「居家服」件，不能当私服 4K → `belongs_to_other_outfit —`
  - 口径 `filename_only`；件 `千恋万花-朝武芳乃/私服`；被 C-1214-01 取代
  - 注：判据只有文件名（caliber=filename_only）。2026-12-14 内容取证推翻：网格逐位 0 偏差、基色签名 0 距离、历史 A/B same_topology。
  - 复跑：`grep -n "4Kpbr" rigcheck-assets/千恋万花-朝武芳乃/S5贴图观感.json`
  - 反证条件：逐顶点比对若为 0 偏差，说明这一行只是文件名推断，应撤回

## ACTIVE

- **C-1210-01** 交付 v7 head 主壳 8292 面，z 0.9053–1.1673（含颈杯重叠段） → `0.9053–1.1673 m`
  - 口径 `head_object_bbox_v7`；件 `deli v7 head`
  - 复跑：`blender -b /home/user/dev/AI-3d-model-library/_archive/work-2026-12-10/.work/tripo_h35_miko_2026-12-08/chain_koharu_pin3_fix_wrist_v7.blend --python _rigcheck/head/head_split.py -- --obj head --face-split 12`
  - 反证条件：换 v6/v5 复导，面数与 z 范围若变，说明这一行绑在具体版本上
- **C-1210-02** 原件（小春制服 h3.1，未绑定）虹膜宽 20.7 ‰H → `20.7 ‰H`
  - 口径 `render_ortho_dark_iris`；件 `src h31 原件 glb`
  - 复跑：`blender -b --factory-startup --python _rigcheck/render_ortho_views.py -- "/home/user/dev/AI-3d-model-library/rigcheck-assets/千恋万花-鞍马小春/制服/生成源（tripo3d-高精度h3.1）/参考件/鞍马小春-制服-全身-h31-原件-v1.glb" /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv 640 head && python3 _rigcheck/eye_ruler.py /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv_px.png --mode dark --thr 0.45 --open 4 --min-px 200 --units-per-px 0.063762 --total-h-units 100 --overlay /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv_px_eyeoverlay.png --json /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/eye_src_h31.json`
  - 反证条件：换 1024² 重渲复测，若偏离 >1.5 ‰H，说明取景或阈值把读数带偏
- **C-1210-03** 原件眼距（两眼中心）57.9 ‰H → `57.9 ‰H`
  - 口径 `render_ortho_dark_iris`；件 `src h31 原件 glb`
  - 复跑：`blender -b --factory-startup --python _rigcheck/render_ortho_views.py -- "/home/user/dev/AI-3d-model-library/rigcheck-assets/千恋万花-鞍马小春/制服/生成源（tripo3d-高精度h3.1）/参考件/鞍马小春-制服-全身-h31-原件-v1.glb" /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv 640 head && python3 _rigcheck/eye_ruler.py /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv_px.png --mode dark --thr 0.45 --open 4 --min-px 200 --units-per-px 0.063762 --total-h-units 100 --overlay /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv_px_eyeoverlay.png --json /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/eye_src_h31.json`
  - 反证条件：同上
- **C-1210-04** 原件 虹膜宽/眼距 = 0.358（尺度无关） → `0.358 -`
  - 口径 `render_ortho_dark_iris`；件 `src h31 原件 glb`
  - 复跑：`blender -b --factory-startup --python _rigcheck/render_ortho_views.py -- "/home/user/dev/AI-3d-model-library/rigcheck-assets/千恋万花-鞍马小春/制服/生成源（tripo3d-高精度h3.1）/参考件/鞍马小春-制服-全身-h31-原件-v1.glb" /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv 640 head && python3 _rigcheck/eye_ruler.py /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv_px.png --mode dark --thr 0.45 --open 4 --min-px 200 --units-per-px 0.063762 --total-h-units 100 --overlay /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv_px_eyeoverlay.png --json /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/eye_src_h31.json`
  - 反证条件：若另一件参照读数也在 0.30–0.40 之外，则这个比值不能当"脸的量对不对"的判据
- **C-1210-05** 原件眼线中心距发顶 128.3 ‰H → `128.3 ‰H`
  - 口径 `render_ortho_dark_iris`；件 `src h31 原件 glb`
  - 复跑：`blender -b --factory-startup --python _rigcheck/render_ortho_views.py -- "/home/user/dev/AI-3d-model-library/rigcheck-assets/千恋万花-鞍马小春/制服/生成源（tripo3d-高精度h3.1）/参考件/鞍马小春-制服-全身-h31-原件-v1.glb" /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv 640 head && python3 _rigcheck/eye_ruler.py /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv_px.png --mode dark --thr 0.45 --open 4 --min-px 200 --units-per-px 0.063762 --total-h-units 100 --overlay /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv_px_eyeoverlay.png --json /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/eye_src_h31.json`
  - 反证条件：同上
- **C-1210-06** 折角 12° 前壳的 bbox 下界 976.8mm 是侧发条尖端，不是刘海下沿 → `976.8 mm`
  - 口径 `front_shell_bbox_extremum`；件 `deli v7 head`
  - 复跑：`blender -b /home/user/dev/AI-3d-model-library/_archive/work-2026-12-10/.work/tripo_h35_miko_2026-12-08/chain_koharu_pin3_fix_wrist_v7.blend --python _rigcheck/head/head_split.py -- --obj head --face-split 12`
  - 空间分布：该批面 |x|>0.04 占 100%、|x| 中位 0.057–0.086；中心带 |x|<0.02（242 面）最低 z=1.0271；侧带最低 0.9796
  - 反证条件：若把侧发条从 head 里切走，前壳 zmin 应当直接跳到 1.027 附近
- **C-1210-08** 交付正面可见脸 88mm = 75.5 ‰H（中心带发际 1.0271 → 颏 0.939） → `75.5 ‰H`
  - 口径 `center_band_bangs_to_chin`；件 `deli v7 head`；依赖 C-1210-06
  - 复跑：`blender -b /home/user/dev/AI-3d-model-library/_archive/work-2026-12-10/.work/tripo_h35_miko_2026-12-08/chain_koharu_pin3_fix_wrist_v7.blend --python _rigcheck/head/head_split.py -- --obj head --face-split 12`
  - 反证条件：中心带改用 |x|<0.04 重算，若落到 70‰H 以下，说明发际线位置本身随带宽漂
- **C-1210-09** 发际（刘海下沿）自顶：交付 117.6 ‰H vs 原件 117.8 ‰H，差 0.2 ‰H → `117.6 ‰H`
  - 口径 `bangs_bottom_from_top`；件 `deli v7 head + src h31`；依赖 C-1210-06
  - 复跑：`blender -b /home/user/dev/AI-3d-model-library/_archive/work-2026-12-10/.work/tripo_h35_miko_2026-12-08/chain_koharu_pin3_fix_wrist_v7.blend --python _rigcheck/head/head_split.py -- --obj head --face-split 12`
  - 反证条件：原件那侧的 117.8 是像素眼估（y≈300），若用几何法重算偏差 >2‰H，这条要重写
- **C-1210-10** 判定：交付头型分配与原件一致，不存在"脸被前发吞掉一半" → `MATCH -`
  - 口径 `face_and_bangs_vs_src`；件 `deli v7 vs src h31`；依赖 C-1210-02,C-1210-08,C-1210-09
  - 复跑：`blender -b /home/user/dev/AI-3d-model-library/_archive/work-2026-12-10/.work/tripo_h35_miko_2026-12-08/chain_koharu_pin3_fix_wrist_v7.blend --python _rigcheck/head/head_split.py -- --obj head --face-split 12`
  - 反证条件：若贴图侧补上后实测面部比例与原件差 >10%，此判定作废（当前只有剪影与比例，没有五官观感）
- **C-1210-11** head_hc_tex 图集与 hc UV 的轮廓吻合：cover 0.966（eroded）/ fill 0.942 → `0.966 cover`
  - 口径 `uv_atlas_cover_fill`；件 `deli v7 head + head_hc_tex`
  - 复跑：`python3 _rigcheck/uv/uv_atlas_match.py --obj /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/uvcheck/head_v7c.obj --atlas /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/uvswap/head_hc_tex_texture_pbr_20250901.png --res 1024`
  - 反证条件：控制线（原件自身 UV+自身图集）必须 cover≈1.0；若控制线掉下来，是这个尺子坏了
- **C-1210-12** 但内容不对应：hc UV 采到的色与几何位置无关（镜像 ΔR 0.225 vs 随机 0.272，相关 0.25） → `0.225 ΔR`
  - 口径 `mirror_consistency_dR`；件 `deli v7 head + head_hc_tex`；依赖 C-1210-11
  - 复跑：`python3 _rigcheck/uv/uv_atlas_match.py --obj /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/uvcheck/head_v7c.obj --atlas /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/uvswap/head_hc_tex_texture_pbr_20250901.png`
  - 反证条件：8 种全局变换（flip/rot/swap）里若有任一 cover 超过 id 的 0.966，说明是整体翻转而非逐面错位
- **C-1210-15** head 与 body 是「头套颈、故意不焊」：颈杯面到 body 表面 p50 14.0mm（p90 36） → `14.0 mm`
  - 口径 `head_to_body_surface_p50`；件 `deli v7 head+body`
  - 注：本会话未复跑，读数取自 §二十.150；重跑若 p50 明显偏离，C-1210-14 的替代解释也要跟着改
  - 复跑：`blender -b /home/user/dev/AI-3d-model-library/_archive/work-2026-12-10/.work/tripo_h35_miko_2026-12-08/chain_koharu_pin3_fix_wrist_v7.blend --python _rigcheck/head/head_split.py -- --obj head --probe`
  - 反证条件：若 p50 < 3mm，那就是焊接/双份几何而非套颈
- **C-1210-17** 头身比只在剪影口径下可判；本件剪影 0.86→0.98H 一路变宽无颈缩，判不了 → `— 头`
  - 口径 `silhouette_neck_pinch`；件 `deli v7 + ref10`
  - 复跑：`python3 _rigcheck/head/head_ratio.py /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/body_meter.json --json /tmp/hr.json`
  - 反证条件：若引入特征点（眼线/耳位）能把颈点定下来，本件就能判，这条降级为历史
- **C-1210-18** 交付头"大"应改口为"发顶堆得高"：峰值宽 202‰@0.955H，峰位全组最晚 → `202 ‰H`
  - 口径 `silhouette_profile_peak`；件 `deli v7 + ref10`；依赖 C-1210-17
  - 复跑：`python3 _rigcheck/head/head_ratio.py /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/body_meter.json --png /tmp/hr.png`
  - 反证条件：若参照件本身也是 0.95H 之后才见峰，则"最晚"不成立
- **C-1210-19** 眼尺读数只有一件参照（小春制服 h3.1），只能当「本件 vs 该件」的对照，不能当跨件判据 → `LIMITED -`
  - 口径 `single_reference`；件 `src h31 原件 glb 单件`；依赖 C-1210-02,C-1210-03,C-1210-04
  - 复跑：`blender -b --factory-startup --python _rigcheck/render_ortho_views.py -- "/home/user/dev/AI-3d-model-library/rigcheck-assets/千恋万花-鞍马小春/制服/生成源（tripo3d-高精度h3.1）/参考件/鞍马小春-制服-全身-h31-原件-v1.glb" /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv 640 head && python3 _rigcheck/eye_ruler.py /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/srcv_px.png --mode dark --units-per-px 0.063762 --total-h-units 100 --json /home/user/dev/AI-3d-model-library/.work/tripo_h35_miko_2026-12-08/shots_verify/heads/eye_src_h31.json`
  - 反证条件：补齐 ≥3 件同角色族参照后，若 iris_over_dist 全落在 0.30–0.40，这条限制可解除
- **C-1214-01** 芳乃私服 4Kpbr 包的「居家服-v4_4K」件，内容属于朝武芳乃-私服-v4（4096 四通道 PBR） → `private_outfit —`
  - 口径 `obj_vertex_bbox_0.0001m + basecolor_16x16_rgb_signature + historical_ab_diff`；件 `千恋万花-朝武芳乃/私服`
  - 复跑：`python3 _rigcheck/run.py texaudit --verify-pair "rigcheck-assets/千恋万花-朝武芳乃/私服/生成源（tripo3d-p2）/贴图生成（4Kpbr）/朝武芳乃-私服-v4-4k.obj" "rigcheck-assets/千恋万花-朝武芳乃/私服/生成源（tripo3d-p2）/贴图生成（4K）/朝武芳乃-私服-v4-4k.obj"`
  - 反证条件：若 4Kpbr 那件 obj 与 私服-v4-4k.obj 出现非零顶点偏差、或基色签名距离 >3，本行失效，须回 寝衣装 认领

