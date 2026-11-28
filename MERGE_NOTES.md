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

## 附加分支（已并入 merged）

`feature/pjjc-random-defense`：复原被 `fb65dee` 删除的 `pjjc换防` / `pjjc换攻`
（PJJC 三队随机错排 = 随机防守），并修掉上游原实现里内层 `for i` 遮蔽外层 `i`
导致 `deck_num(ids[4])` 越界的 bug。默认 `@default(False)`，需手动触发。

## 从 `fb65dee` 恢复的功能（提交 `9a8e953`）

`fb65dee`（2025-05-29，`fix: speed down`）一次删掉 881 行，其中 6 个功能模块 + 2 个 util 文件被整体移除，
本次按 `fb65dee^` 原样恢复，**除下列 5 处必要修复外代码逐行一致**：

| 恢复项 | 位置 | 分组 |
| --- | --- | --- |
| `jjc_daily`（完成每日jjc任务） | `module/modules/daily.py` | 日常（默认关） |
| `pjjc_daily`（完成每日pjjc任务） | `module/modules/daily.py` | 日常（默认关） |
| `Arena` 基类 + `jjc_back`（jjc回刺查询） | `module/modules/tools.py` | 工具 |
| `pjjc_back`（pjjc回刺查询） | `module/modules/tools.py` | 工具 |
| `ArenaInfo` 基类 + `jjc_info`（jjc透视） | `module/modules/tools.py` | 工具 |
| `pjjc_info`（pjjc透视） | `module/modules/tools.py` | 工具 |
| `ShuffleTeam` + `pjjc_def_shuffle_team` / `pjjc_atk_shuffle_team` | `module/modules/tools.py` | 工具 |
| `autopcr/util/arena.py`（pcrdfans 作业查询/缓存/跨服降级/凑解） | 新增文件 | — |
| `autopcr/util/pcrdapi.py`（切噜签名） | 新增文件 | — |
| 6 个 bot 工具注册 | `server.py` | — |

### 恢复时修复的问题

| # | 问题 | 位置 | 说明 |
| --- | --- | --- | --- |
| 1 | 凑解队伍出现同一角色上场两次 | `util/arena.py` `replace_placeholder` | 原本从 `available_unit` 全集采样，改为从"未被其它两队占用"的 `candidate_unit` 采样；池子不足 5 人时退回全集 |
| 2 | `buffer.json` 损坏即整个模块 import 失败 | `util/arena.py` `__init__` | 解析失败时告警并重建缓存（否则 tools.py / server 连带起不来） |
| 3 | `datetime.fromtimestamp` 不存在 | `tools.py` `Arena.get_defend` | 该文件是 `import datetime`（模块），必须用 `datetime.datetime.fromtimestamp`；原路径必然 AttributeError |
| 4 | 录像里三队为空时 `first[0]` 越界 | `tools.py` `pjjc_back.get_defend_from_histroy_detail` | 逐队判空（与相邻的 `get_defend_from_info` 写法对齐）；全空时报明确错误 |
| 5 | 缓存为空列表仍被当成有效防守 | `tools.py` `pjjc_back.get_defend_from_info` | `ret is None` → `not ret` |
| 6 | 换防错排变量遮蔽 | `tools.py` `ShuffleTeam.do_task` | 内层 `for i in range(5)` 覆盖外层队伍下标，导致 `deck_num(ids[4])` 越界 |

### 刻意**未**恢复的部分

`fb65dee` 里与"加速"相关的数值改动（`datamgr.get_campaign_times` 的 `// 2`、`database` 里
n3/h3 的 `6000` 阈值）是该提交的正常业务变更，不是被删功能，保持现状不动。
另 `fb65dee` 顺带删除了 `jjc_info` 之外的一些帮助文本改动，不影响功能。

### 验证方式

三套脚本（均在库外，`E:\PCR\_autopcr_merge\`）：

| 脚本 | 覆盖 | 结果 |
| --- | --- | --- |
| `verify_restore.py` | pcrdapi 签名、缓存键往返、近似解判定、Wilson 评分、占位符、三队组合合法性 | 22/22 |
| `verify_modules.py` | 8 个模块的注册分组/名称/默认值、配置项默认值、错排候选、ArenaQuery 接线 | 47/47 |
| `verify_flow.py` | fake client 跑通 回刺/透视/换防/每日任务 共 8 条主流程 | 31/31 |

运行环境为 Python 3.13（项目目标 3.8–3.11），脚本内已对 `re.T`、`UnityPy`、缺 masterdata 的 `db` 做测试侧打桩，
不改仓库代码。

