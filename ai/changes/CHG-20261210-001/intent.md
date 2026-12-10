---
change_id: CHG-20261210-001
status: proposed # draft | proposed | accepted | rejected | superseded
risk_level: R1 # R0 | R1 | R2 | R3
source: customer_feedback # idea | ticket | incident | metric | security_scan
author: "Codex"
owner: "Codex"
created_at: 2026-12-10T04:01:16Z
related_records: []
policy_versions: []
---

# Intent：让 planned_paths 解析和通配符按路径边界工作，避免范围门禁误放行文件

## 问题与证据

`ain guard` 当前直接把仓库相对路径交给 `fnmatch.fnmatchcase`。该函数会让
`src/*` 匹配 `src/nested/file.py`，而模板中 `planned_paths: "src/**" # 注释` 的
行内注释又会让首尾引号进入模式值。计划只声明单层文件时，嵌套目录中的产品变更仍可能
通过范围门禁，真实模板的递归模式也可能无法匹配。范围模式是治理边界，误放行会让审查者
看到的计划与实际 diff 不一致。

## 期望结果

行内注释会在引号外安全剥离；`*` 和 `?` 只匹配单个路径段，`**` 才能跨目录递归匹配。
补充回归测试覆盖模板注释、单层允许、嵌套拒绝和递归允许四种场景，并保留现有精确路径
与非产品路径行为。

## 受影响的用户与系统

- 用户/角色：维护者、代码审查者、CI 门禁维护者。
- 服务、数据、接口、依赖：`scripts/ain.py` 的路径匹配逻辑与其标准库单元测试；无外部依赖。

## 约束与不可做项

- 安全、隐私、法规、性能、成本或兼容性约束：不能放宽已批准计划的范围；仅改变通配符
  的目录边界语义，不改变现有 `/**` 递归写法。
- 明确不在本次范围内的内容：不修改 GitHub Actions 权限、审批矩阵或仓库外部工具。

## 风险初判

- 建议风险等级：R1；理由：这是直接影响产品 diff 门禁的逻辑修复，需要回归测试验证兼容性。
- 需要咨询的策略所有者：无；本变更不涉及身份、生产、数据或发布策略。

## 开放问题

- [x] `src/*` 是否应拒绝 `src/nested/file.py`？是，只有 `src/**` 允许递归。

## 接受记录

- 产品负责人：Codex（维护任务授权）
- 决定：接受
- 决定时间与链接：2026-12-10；本次维护分支
