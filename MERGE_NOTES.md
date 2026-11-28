# 合并说明（cc004/autopcr + SonderXiaoming/autopcr）

本仓库是把两个上游的**全部功能**收敛到一个基线后的结果，供个人 fork 推送使用。

## 基线选择

| 仓库 | 角色 | 结论 |
| --- | --- | --- |
| `cc004/autopcr` (main) | 上游主干 | **合并基线**。功能超集。 |
| `SonderXiaoming/autopcr` (main + 5 个分支) | 贡献分支 / 历史快照 | 提交层面 **0 条独有提交**，是主干的真子集，无需反向合并。 |

校验方式：`git rev-list --left-right --count sonder/main...origin/main` → `0  72`。

## 合入内容

1. `b258e1e` cc004/main（含 `fea: jjc suggestion` 等 72 个提交）。
2. `aa1db02` 合入 `sonder/codex-2zh443`（唯一带独有提交的分支，1 条：`Address EX equipment state review comments`）。
3. `8e16be4` 合入 `cc004/dev`（2 条修复：`fix: jjc image` 把 JJC 图片目录从 `CACHE_DIR` 改到 `DATA_DIR` 并补齐 21 张资源；`fix: type hint` 用 `Optional/Union` 替换 PEP 604 写法，兼容 Python 3.8–3.9）。

## 冲突与重复实现处理

### 1. `exequip`：EX 状态保存/恢复（重复实现，保留主干）

| | sonder/codex-2zh443 | 主干 |
| --- | --- | --- |
| 形态 | 两个模块 `save_ex_equip_state` + `restore_ex_equip_state` | 单个模块 `ex_equip_state` + `singlechoice` 行为选择 |
| 差异 | 模块名即缓存目录名 | 缓存路径 `cache/modules/ex_equip_state/<账号>.json` |
| 业务逻辑 | 一致性检查 / 占用槽位抢占 / 缺失装备跳过 / 相同则 SkipError | **逐行一致** |

处理：两处冲突（`modules/__init__.py`、`modules/exequip.py`）均取主干的单模块版本。
理由：功能等价、少一个 UI 条目、少一份缓存命名空间，避免仓库里同时存在两套同义实现。

### 2. `tools.py` / `modules/__init__.py` 其余冲突

无。两仓库在 `tools.py` 的差异全部来自主干新增（职阶计算、探险商店、职能券任务等），不构成冲突。

### 3. 已确认不构成"重复实现"的部分

`autopcr/jjc_server/`、`autopcr/mzq/`、`data/jjc/*.onnx` 仅存在于主干，sonder 侧完全没有对应实现，属净新增。

## 未被合入的分支

| 分支 | 独有提交 | 处理 |
| --- | --- | --- |
| `sonder/main` | 0 | 已是祖先，`git merge` 报 Already up to date |
| `sonder/codex` | 0 | 已包含（EX 状态保存/恢复的最初版本，主干已重构） |
| `sonder/codex-3d0rqr` | 0 | 已包含 |
| `sonder/codex-pv7o87` | 0 | 已包含 |
| `sonder/patch-1` | 0 | 已包含（`9915eda Fix gacha level check`，主干经 PR #329 合入） |

## 附加分支（默认不并入 merged）

`feature/pjjc-random-defense`（`6b02b66`）：复原被 `fb65dee` 删除的 `pjjc换防` / `pjjc换攻`
（PJJC 三队随机错排 = 随机防守），并修掉上游原实现里内层 `for i` 遮蔽外层 `i`
导致 `deck_num(ids[4])` 越界的 bug。默认 `@default(False)`，需手动触发。

如需启用：`git merge feature/pjjc-random-defense`。
