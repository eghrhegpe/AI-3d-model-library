# 交付主链补测 + 补测抓出的两处真债

> 一句话：给改 `DEF-` 链骨的 `long_shell_chain` 与交付唯一出口 `glb_export` 各补一套桩测（6 + 7 项），顺带把技能包缺的「重导/VRM」两条入口和一张排障卡补上；补测本身抓出两处真债——`archive` 把被测试钉住的件归档（`test_regression` 2 红）与三条假 `digest` 前缀，均已修。
> 服役：证据
> 来源：用户「继续努力完善」；`run.py selftest` 实测（73 件测试）
> 状态：已落地

## 一、补了什么

docs/799 的优先级表里，`long_shell_chain`（P0）、`glb_export`（P2）都属「零测试却在主链上」。
两份都补了，另外补了技能包侧缺的两条入口与一张排障卡。

| 件 | 为什么危险 | 补的测法 | 项数 |
|---|---|---|---|
| `tools/geometry/long_shell_chain.py` | 改的是 **`DEF-` 链骨**，错一次长裙/大袖/长发全绑废；技能包 `u2-bind-core` 在教 | 桩 `bpy` + `runpy.run_path` 真跑算法 | 6 |
| `glb/glb_export.py` | `.glb` 从零到一唯一入口，拒导退码错了会被当软警告 | 桩 `bpy` + 桩 `riglib`，真 `import` 打 `main()` | 7 |
| `g4-delivery` / `s6-verify` | 重导与 VRM 只在命令表里有，技能包不教 | 文档补两条入口 | — |
| `troubleshoot.md` | 排障三件（`audit`/`where`/`forensics`）没人说什么时候用 | 新建选择树 | — |

## 二、两种「Blender 直跑件」测法的分界

仓库原来的桩测法（`tests/test_regression.py` 3836 附近）用 `runpy` + 临时目录 `bpy.py` 桩，
因为那两份脚本**模块级直接执行**。这次发现分界很干脆：

- **有 `if __name__ == "__main__"` + `main()`** → 直接 `importlib.import_module`，再打 `main()`，
  只需要在 `sys.modules` 里预置 `bpy` / `riglib` 桩（`glb_export` 是这种，写起来短）。
- **模块顶层就 `open_mainfile` / 读 `sys.argv`**（`long_shell_chain`）→ 只能 `runpy.run_path`，
  桩要一直挡到「打开文件」那一步，之后全是真代码。

`long_shell_chain` 的桩额外要模拟 `me.vertices.foreach_get("co", buf)` 与 `v.co.z`
（真 bpy 里 `co` 是 `mathutils.Vector`，桩里得给 `.x/.y/.z`，否则权重段 `v.co.z` 直接 AttributeError）。

## 三、补测抓出的两处真债（这才是本轮主要收获）

**① `archive` 的判定少了第 ⑤ 条：被 `test_*.py` 提及的件不能移。**

上一轮归档 5 件时，`arp_headless_patch` 与 `crop_turnaround` 都被 `tests/test_regression.py` 钉着
（`--json` 幂等、裁图保上行）。移进 `legacy/` 之后：

- `test_regression` 直接 2 处红（`_src("tools/part/crop_turnaround.py")` 读不到、`subprocess` 跑 `workflows/binding/arp_headless_patch.py` 报 `ModuleNotFoundError: rigcheck_util`——因为 `sys.path[0]` 变成 `legacy/`，父目录模块断了）；
- 顺带暴露归档件结构性缺陷：**放进 `legacy/` 的脚本无法再跑**（同级 import 全断）。所以「归档」应该是「测试不钉 + 技能包不提 + 无入口」三者齐全，缺一条就只能留在根。

修法：`plan()` 加第 ⑤ 条（扫 `test_*.py` 全文，词边界匹配 stem），两件 `git mv` 回根，
`docs/100/168/710` 路径反向改写，016 去掉「（已归档）」标注。候选数 **28 → 14**（14 件被测试提及，本就不该退）。

**② 三条 `digest` 是假前缀。** 上一轮给 `part_peek`/`glb_texture_peek`/`long_shell_chain` 登记台账时，
`digest` 填的是臆想的 `("PART","件")` / `("TEX","贴图")` / `("CHAIN","壳")`，而脚本真实打印的是
`可疑件`/`贴图尺寸`/`[long_shell]`。`test_digest_tokens_still_present_in_probe_sources` 立刻抓到——
它的存在意义正是「摘要静默断掉」不许发生。已改为真实 token。

**③ 五处 `SystemExit(字符串)`（rc=1 假绿）。** 上一轮把这 5 件（`fbx_to_obj`/`glb_texture_peek`/`glb_uv_peek`/`part_peek`×2）
登记进 `TOOLS` 之后，`toollint/exit-code` 才第一次扫到它们：`SystemExit("...")` 的退出码是 1，
而 `run.py` 只拦 rc≥2，下游会把"读失败"当警告吞掉。已一律改成 `print(..., file=sys.stderr)` + `SystemExit(2)`，实测 rc=2。

**④ `guard` 的 tools 摘要读错行。** `_last_line()` 取 toollint 最后一行，正好是分项名
`toollint/hardcoded-asset-name：新增 0 / 冻结 45`——PASS 时也像这条检查挂了。
toollint 末尾补一行总判词 `toollint：OK|FAIL`，现在 guard 摘要是 `toollint：OK`。

## 四、计数（12-06 收尾）

- `toollint/index：278 个脚本（工具 66 / 独立 85 / 库 54 / 测试 73）/ 未挂 0 / 临时 0`
- 测试：73 件 / 覆盖 65 件工具 → 仍有 8 件无测试（均非主链）
- `archive --list`：14 个候选
- `test_regression`：253 项全绿（32.5s）
- `test_ledger_metrics` / `test_deliver_rc`：**另会话 `b97da8e`（bind="na"）改成字符串后，
  测试仍按 dict 造账 → 6 红，非本轮引入，未动**

## 五、边界（桩测测得什么、测不到什么）

- 测得到：判据筛选（z 窗口 / 连通块顶点数 / hostile 骨计数）、骨命名与层级契约、权重互补、
  0 候选不写盘、拒导退码、默认选件口径、"导出只走 riglib 一份实现"。
- 测不到：真 Blender 的 `edit_bones` 语义、真 GLB 导出后能否被 `glb_probe` 读、权重在真形变下的观感。
  这些仍要 `run.py cover/weights/limits/playback` 与连拍。
- 桩本身是债：`bpy` API 变了桩不会红，只会在真跑时红。所以桩测只守「契约」，不守「能跑」。
