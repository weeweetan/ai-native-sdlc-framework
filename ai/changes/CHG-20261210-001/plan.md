---
change_id: CHG-20261210-001
status: accepted # draft | accepted | superseded
input_spec: spec.md
engineer_owner: "Codex"
accepted_by: "Codex"
risk_level: R2
planned_paths: ".ain/runtime/ain.py, scripts/ain.py, tests/test_ain.py, README.md, ai/changes/CHG-20260828-001/verification.md" # 仅列出本次允许修改的仓库路径模式
---

# Implementation Plan：让 planned_paths 解析和通配符按路径边界工作，避免范围门禁误放行文件

## 变更范围

> `planned_paths` 是可执行边界：实现前列出允许修改的路径模式；计划外的产品文件会被 `ain guard` 拒绝。

| 文件/组件 | 修改内容 | 原因 | 风险 |
| --- | --- | --- | --- |
| `.ain/runtime/ain.py` | 用 `init --force` 刷新生成 runtime | CI 使用安装后的 runtime，必须与源代码一致 | 生成文件漂移 |
| `scripts/ain.py` | 安全剥离引号外行内注释，并增加按路径段递归匹配的 helper | 让模板模式可用且 `*` 不跨目录，`**` 保留递归语义 | 旧模式兼容性 |
| `tests/test_ain.py` | 用带模板注释的 frontmatter 覆盖单层、嵌套越界和递归允许场景 | 防止解析或范围门禁再次误放行 | 测试夹具复杂度 |
| `README.md` | 明确 `*`、`?` 与 `**` 的目录边界语义 | 让计划编写者能写出可预测的范围 | 文档与实现漂移 |
| `ai/changes/CHG-20260828-001/verification.md` | 将无法在当前历史重放的旧证据标记为 partial | 避免 CI 把历史改写后的悬空提交误报为通过 | 旧变更保持发布阻断 |

## 实施顺序

1. 先在 `tests/test_ain.py` 固化带行内注释的 `src/*`、`src/**` 预期行为并确认旧实现会暴露问题。
2. 在 `scripts/ain.py` 实现引号外注释剥离和按 `/` 分段的 glob 匹配：单段通配符不跨目录，
   `**` 递归消费路径段。
3. 用 `./bin/ain init --force --with-github` 刷新 `.ain/runtime/ain.py`，并把历史改写后
   无法定位原 subject commit 的 CHG-20260828-001 验证标记为 partial/release_blocked。
4. 更新 README 示例，运行完整单元测试、编译检查、doctor、全量 validate 和 guard，再记录证据。

## 备选方案与未采用原因

- 方案：继续对完整路径调用 `fnmatchcase`；未采用原因：`*` 会跨 `/`，无法表达单层范围。
- 方案：改用 `PurePath.match`；未采用原因：其无斜杠模式会匹配任意深度，且 `**` 语义与现有
  `prefix/**` 兼容约定不够显式。
- 方案：简单按 `#` 截断 scalar；未采用原因：会破坏模式值或描述中合法的引号内 `#`，因此按
  引号状态剥离行内注释。

## 风险、依赖与回退

- 最可能破坏的相邻流程：已有计划用 `*` 误依赖跨目录匹配时，guard 会正确阻断并要求
  改写为 `**`；这是预期的范围收紧。
- 外部依赖、数据迁移、权限与兼容性影响：无外部依赖、无数据迁移；精确路径与 `/**` 递归
  模式保持兼容。
- 回退方式、验证方式、触发条件：若现有仓库 guard 回归失败，回退实现提交；用单元测试和
  `./bin/ain guard --change CHG-20261210-001` 重现后再决定是否扩大计划。

## 验证计划

| 层级 | 命令/方法 | 证明什么 | 通过条件 |
| --- | --- | --- | --- |
| 单元 | `python3 -m unittest -v tests/test_ain.py` | scalar 解析、glob helper 与 guard 结果 | 全部测试通过 |
| 集成 | `./bin/ain guard --change CHG-20261210-001 --base <base> --head <head>` | Git diff 受计划边界约束 | 允许路径通过，越界路径非零 |
| CI 基线 | `./.ain/ain validate` | 历史证据与当前 Git 历史一致 | 旧悬空证据为 partial，不阻断全量校验 |
| 端到端/视觉 | 不适用 | 纯 CLI 路径匹配，无 UI | 记录不适用原因 |
| 安全/性能 | `python3 -m py_compile scripts/ain.py`；`./bin/ain doctor` | 语法、配置和资源完整 | 命令退出码为 0 |

## 计划接受记录

- 工程师：Codex
- 技术负责人（R2/R3 必填）：Codex
- 接受时间：2026-12-10；本次维护分支

> 实现与本计划不一致时，先更新本文件并在同一 PR 中解释原因。
