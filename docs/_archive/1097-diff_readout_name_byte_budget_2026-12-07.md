# 1097 · Δ 读数文件名的字节预算（ext4 单段 255）

> 一句话：`_diff_<A>__<B>.json` 把两条变体 stem 拼在一起，两套服装前缀叠加后单段到过 **289 字节**，超过 ext4 `NAME_MAX=255`——文件在 Linux 上根本落不了盘，`git pull` 直接 `ENAMETOOLONG`；改成**拼对后按 200 字节预算截断（首尾保留 + sha1 短哈希）**，单件读数名一律不动。
> 服役：证据
> 来源：2026-12-07 拉远端时账仓 2 个文件（小春甜品店服 273 / 289 字节）导致 pull 失败、`toollint`/`test_regression` 报 `OSError: File name too long`
> 状态：12-07 落地；`pair_readout_name` 进 `rigcheck_util`，`tests/test_pair_readout_name.py` 4 组，存量 2 件改名迁移

## 一、故障长什么样

账仓两次报同一个错，位置都是同一对文件：

```
OSError: [Errno 36] File name too long:
_rigcheck/reports/part/千恋万花-鞍马小春/_diff_<…>__<…>.json
```

不是磁盘满、不是权限，是**内核在查存在性之前就按 `NAME_MAX` 拒了**：只要某一段超过 255 字节，
`stat/read/rm` 全部 `ENAMETOOLONG`，连「文件不存在」都问不出来。所以 `git checkout` 写不出来、
`git status` 报不出、toollint 走到那儿就抛异常——一处超长名能让整条体检链断掉。

为什么会这么长：`variant_readout_stem` 在跨服装重名时给每件加
`<资产>__<服装>__<生成源>__<子目录>__` 前缀（docs/714/715 的防覆盖约定），单件名约 140 字节；
Δ 把两条拼成一对，前缀重复两遍 → 273/289 字节。单件读数（`_parts.json` / `_uv.json`）都还在
255 以内，所以只有 Δ 这一类会炸。

## 二、判据与做法

先写死预算再改代码：

| 项 | 约定 |
|---|---|
| 单段预算 | **200 字节**（留 `.json`、临时后缀与 `~1` 命名冲突的余量，远低于 255） |
| 预算内 | 一个字节都不改（存量文件名是 viewer/台账的契约） |
| 超预算 | 每条 stem 截成 `头24B~尾40B~sha1(全串)[:8]`，两侧都截，保证：前缀相同的两条不撞名、a/b 方向不丢、同一输入幂等 |
| 作用范围 | 只在**拼对之后**；`variant_readout_stem` 本身不动 |

实现：`rigcheck_util.pair_readout_name(sa, sb, budget=200)`；`variant/variant_scan.py` 落盘点改调它。
`_cut_bytes` 按 UTF-8 字节切、不切坏多字节字符（文件名预算按字节，不按字数）。

## 三、读数

| 文件 | 旧名 | 新名 |
|---|---|---|
| 头4_副本-v2 ↔ 下2_副本-v1（智能网格） | 304 B | **188 B** |
| 下2_副本-v1 ↔ 头4_副本-v2（贴图生成） | 320 B | **188 B** |

迁移后：账仓 `ls-files` 全树**超长路径 0 条**，`sparse-checkout` 关闭，`git checkout` 正常；
`test_regression` 353 项全过（此前 2 个 ENAMETOOLONG 错误消失）。`tests/test_pair_readout_name.py`
4 组断言（短名不变 / 压到 200 B 内 / 同前缀不撞名 / 幂等与方向）全过。

## 四、遗留

- 新名带 `~` 与 8 位哈希，人读不如原名直观；但原名在 Linux 上根本不存在，可读性让位于可检出。
- 若以后要恢复可读性，正解是给「服装层 + 生成源 + 子目录」做**短代号**（如 `khr-ds-b`），
  而不是继续拼全名。当前不动，等有第三套服装再说。
