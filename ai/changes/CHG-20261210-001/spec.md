---
change_id: CHG-20261210-001
status: accepted # proposed | accepted | rejected | superseded
input_intent: intent.md
owner: "Codex"
technical_owner: "Codex"
policy_versions: []
risk_level: R2
---

# Specification：让 planned_paths 解析和通配符按路径边界工作，避免范围门禁误放行文件

## 要解决的问题与成功标准

- `matches_path_pattern("src/file.py", "src/*")` 返回 true。
- `matches_path_pattern("src/nested/file.py", "src/*")` 返回 false，避免单层计划
  误放行嵌套目录。
- `matches_path_pattern("src/nested/file.py", "src/**")` 仍返回 true，保持现有递归
  计划写法兼容。
- `planned_paths: "src/**" # 注释` 解析为 `src/**`，不把引号或注释纳入模式。
- `ain guard` 对上述路径给出确定性结果；现有精确路径、根目录文件模式和非产品路径
  过滤行为不改变。

## 用户与行为需求

| 场景 | 触发 | 系统行为 | 验收标准 |
| --- | --- | --- | --- |
| 单层计划 | 计划写 `src/*`，diff 只改 `src/main.py` | 按路径段匹配 `*` | guard 通过 |
| 嵌套越界 | 计划写 `src/*`，diff 改 `src/lib/main.py` | 不把 `*` 跨目录扩展 | guard 返回非零并列出越界路径 |
| 递归计划 | 计划写 `src/**`，diff 改 `src/lib/main.py` | `**` 可跨任意目录层级 | guard 通过 |
| 模式解析 | 计划含行末注释和引号 | 先剥离引号外的 `#`，再解析引号 | guard 使用干净模式 |

## 设计与技术边界

- 主要流程、接口/事件、数据和依赖：先在 YAML-like scalar 解析中剥离引号外行内注释，
  再在 `normalize_repo_path` 后将 pattern 与 path 按 `/` 切成段，`*`/`?` 只在当前段
  调用 `fnmatchcase`，`**` 递归消费零个或多个段。仅使用 Python 标准库。
- 失败与降级行为：非法绝对路径或越界路径继续由现有校验拒绝；模式不匹配时 guard
  返回非零，不自动扩大计划范围。
- 非功能需求：匹配结果确定、无网络调用；常见短路径维持线性复杂度，递归模式不改变
  guard 的输出格式。

## 策略与风险

| 策略/标准 | 适用方式 | 冲突或例外 | 所有者决议 |
| --- | --- | --- | --- |
| `planned_paths` 是可执行边界 | 让通配符与目录边界一致，避免误放行 | 旧计划使用 `/**` 的递归语义保持不变 | 接受 |
| 最小权限/最小范围 | 计划只覆盖明确路径段 | 不支持通过 `*` 隐式跨目录 | 接受 |

## 验收与发布策略

- 必需测试、监控指标、特性开关、发布/回滚条件：运行 `python3 -m unittest -v
  tests/test_ain.py`、`python3 -m py_compile scripts/ain.py` 和 `./bin/ain doctor`；无
  特性开关；若 guard 回归失败，回退本次提交并重新运行证据命令。
- 风险级别与所需批准人：有效风险 R2；规格需要产品负责人和技术负责人批准，审查需
  代码所有者与安全/策略负责人批准，发布需发布负责人批准。

## 未决事项

- [x] 是否兼容现有递归 `/**` 模式：是，新增测试锁定行为。

## 接受记录

- 产品负责人：Codex
- 技术负责人（R2/R3 必填）：Codex
- 策略所有者（如适用）：Codex（无额外策略冲突）
