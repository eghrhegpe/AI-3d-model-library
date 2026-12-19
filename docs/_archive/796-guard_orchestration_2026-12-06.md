# 仓库守卫要一条编排流，不是往 status 里再塞一列

> 一句话：`status` 是按资产一行的（红/黄也是资产属性），而文档 lint、入口收敛、口径复述是**全仓属性**；硬接进红黄列会变成「每行都一样的列」，第二次就得为它写特判。所以单开 `guard`：注册表 → 逐个跑 → 一张总表 → 聚合退出码，`status` 页脚只读它的缓存。
> 服役：证据
> 来源：用户「接入的指令有点恐怖、缺编排流思路」；本机实跑（`guard` 全量 30s，`status` 页脚读缓存）
> 状态：已落地

## 一、为什么原方案是错的

我上一轮说「把 `spec --check` 接进 `status` 红黄列」，这句话有三个毛病：

1. **粒度不对**。红黄列是 `(资产, flag)` 的列表——「丛雨的 glb 丢了」是资产属性。「README 里抄了 0.45」不属于任何一件资产，强行挂上去，每行都会带同一条黄旗。
2. **成本不对**。`status` 现在是纯 stdlib 读盘、亚秒级；`toollint` 22s、`docslint` 6s。接进去就等于让首屏命令变半分钟。
3. **演进不对**。每加一个仓库级检查，就要在 `status_scan` 里加一个 `_collect_xxx()` + 一段特判 + 一个 flag code。加到第三个，`status_scan` 就从「盘点」变成「什么都管」。

真正的病是**缺一层编排**：检查项散在各处，谁都不负责「什么时候跑、失败算不算阻断、结果汇总到哪」。

## 二、编排流长什么样

```
CHECKS（注册表，一条 dict 一个检查）
    ↓ 调度：串行 / --fast 跳慢 / --only 选子集
subprocess: python3 run.py <check>
    ↓ 归一：rc + 耗时 + 末行摘要
render：一张总表 + 判词 + reports/guard.json（料不进库，读数不在仓内，重跑 `run.py guard` 即得）
    ↓ 两个消费者
退出码（CI / 人）        status 页脚（只读缓存，不现跑）
```

注册表现在只有四条：

| key | 级别 | 慢 | 检查 |
|---|---|---|---|
| `entry` | block | | AGENTS ≤70 行、skill 单一事实源（`entrycheck`） |
| `spec` | warn | | 非权威文档复述阈值（`spec --check`） |
| `docs` | block | ✓ | 文档编号/字段/索引收录（`docslint`） |
| `tools` | block | ✓ | 硬编码资产名/工具规约（`toollint`） |

三条契约：

- **block** 失败 → `GUARD_BLOCKED`，退出码 1，整条交付停；
- **warn** 失败 → `GUARD_WARN`，退出码 0，只记账；
- **slow** → `--fast` 时跳过并显式标「跳过」，不伪装成 PASS。

## 三、加一个新守卫要做什么

一条 dict：

```python
{"key": "shots", "argv": ["shots", "--check"], "level": "warn", "slow": True,
 "what": "连拍/识图规范抽检"}
```

不改调度、不改渲染、不改退出码逻辑。这是这层存在的全部理由。

## 四、为什么 `status` 只读缓存

`status` 页脚现在显示：

```
守卫：GUARD_BLOCKED（4 项，12-06 00:04 缓存）
```

读 `reports/guard.json`（料不进库，本地重跑 `run.py guard` 生成），不现跑。缓存过期（>1 天）也照样显示时间戳，让人自己判断新不新——比悄悄跑 30s 好。没跑过就写「未跑（python3 _rigcheck/run.py guard）」。

## 五、自举：新守卫也要过元守卫

`toollint` 有一条「未挂进 `016` 的工具」检查。`infrastructure/registry/spec.py` 和 `infrastructure/lint/guard.py` 刚写完就被它抓了——这恰好证明编排层是自洽的：新守卫不进索引，自己就先红。两行已补进 `016`，现在剩的未挂项是 `limb_probe`、`skill_cmd_check`（另一会话的件，不属本轮）。

## 六、当前读数

```
entry  block PASS   0.2s  判词: ENTRY_OK
spec   warn  FAIL   2.2s  8 处数值复述（全在 README/016/788/779 的历史摘要里）
docs   block FAIL   5.7s  docs-lint：1 问题 / 26 提醒（`1021` 撞号，两篇均另一会话）
tools  block FAIL  22.5s  toollint/hardcoded-asset-name：新增 0 / 冻结 45
判词: GUARD_BLOCKED（block 1 / warn 1）
```

`docs` 的红与 `tools` 同性质：`1021` 被两篇文档同时占用（`1021-pose_list_pure_core` 与 `1021-技能工具对账`），都在另一会话，本轮不动它的文件，等其改号。

`tools` 的红要分清：本轮新增的两条（spec/guard 未挂索引）已清；剩下的 `limb_probe`/`skill_cmd_check` 未挂、`reports/` 根级散件 23 个、`except Exception: pass` 新增 2 处，都来自另一会话正在改的 `toollint_rules_baseline` / `docs/1019`，不是本轮引入。

## 七、边界

- `guard` 不跑资产级检查（`status`/`task` 的地盘），也不跑 Blender——它只编排「纯 stdlib 能判的仓库级事实」。
- 不做并行。四个检查里最慢 22s，串行总耗时仍在一次人等待内；并行会把日志交错，得不偿失。
- `flowcheck` 是单资产命令，不进注册表；要进得先有「全仓遍历」语义。
- **编号分配没有锁**：两个会话同时在 `docs/` 里取「下一个号」，就会撞（`1021` 就是这么来的）。`docslint` 只能事后抓，抓到时引用已经写出去。要根治得有一个 `run.py newdoc` 原子取号，本轮没做。
