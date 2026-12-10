---
change_id: CHG-20260828-001
commit_sha: "29f630b2d30f927aaa6553b2a1cea7b9173bc343"
agent_identity: "Codex-framework-verifier"
policy_versions: ["framework-governance-v2"]
completed_at: 2026-08-28T08:19:37Z
result: partial
evidence_manifest: ""
ready_for_review: true
release_blocked: true
---

# Verification Evidence：强化 AIN-Loop 的不可绕过门禁与可验证证据链

## 计划符合性

- 原始验证曾对照 `plan.md` 的 `planned_paths`，使用 `ain guard --base 219bcd5 --head 185ca1c --change CHG-20260828-001` 检查 26 个产品路径。
- 仓库历史随后被改写，`185ca1c22f87f056a391e7ed5065f91b52d40336` 不再属于当前默认分支；当前 checkout 无法重新建立该 subject commit 的绑定。
- 实现包含绑定审批、Git diff guard、真实命令证据、partial 发布阻断、默认模板和 GitHub Actions 更新；未加入任何平台或语言专用规则。
- guard 首次发现生成的 `.github/workflows/ain-gate.yml` 未列入计划；已先更新计划、提交并重新批准，随后复跑 guard 通过。

## 实际执行证据

| 检查 | 命令或方法 | 结果 | 日志/报告链接 |
| --- | --- | --- | --- |
| Python 语法与 CLI 回归 | `python3 -m unittest -v tests/test_ain.py` | 8 个测试通过，退出码 0，耗时 19.255 秒 | `evidence/evidence.jsonl`，record `a1b765c3ce52b7fd1820ddff4b51bfa57e83e23d8f8391c4ce922181bcaf4f17` |
| 证据完整性 | `./.ain/ain verify CHG-20260828-001 --check` | 1 条记录的哈希链、日志 SHA-256 与 subject commit 均有效 | `evidence/evidence.jsonl` |
| 计划范围 | `./.ain/ain guard --change CHG-20260828-001 --base 219bcd5 --head HEAD` | 26 个产品路径受已批准计划约束 | 命令输出已在本次验证记录中说明 |

## 独立验证（建议 R1 及以上）

- 验证者：Codex-framework-verifier；该执行者参与了实现，因此这不是独立的人类代码审查。
- 检查的相邻流程：v1 兼容读取、审批失效、角色白名单、源代码 diff 范围、证据日志篡改、partial 到 review/release 的不同门禁。
- 发现：生成后的 GitHub workflow 是产品路径，需要在计划中显式列出；该发现已触发计划修订和重新批准。

## 未通过项与风险接受

- 未通过项：原 subject commit 已从当前历史消失，旧证据不能在当前 checkout 中证明可重放。
- 风险接受：保持 `result: partial` 与 `release_blocked: true`，直到未来以当前历史重新运行验证；不把悬空证据宣称为通过。
- 残余风险：本地 `--by` 仍是可校验的声明而非远端身份认证；GitHub/OIDC/受保护分支的真实身份集成保留为后续变更。

## 完成声明

- `result: partial` 仅用于保留历史记录，发布继续阻断。
- 当前变更不自动修复旧 subject commit；需后续新 change 在当前历史重跑证据。
