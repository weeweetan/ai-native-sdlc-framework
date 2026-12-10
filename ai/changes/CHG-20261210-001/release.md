---
change_id: CHG-20261210-001
commit_sha: "fc2cd0731c9ec6eee0458f4af451051fdd3094b5"
environment: "repository main merge (no production deploy)"
decision: approved # pending | approved | released | rejected | rolled_back
release_identity: "Codex"
released_at: 2026-12-10T04:12:50Z
---

# Release：planned_paths 解析和路径边界

## 发布条件

验证证据、绑定审批、代码审查和本地 guard 均已通过；本记录只授权将已审查提交合并到
默认分支，不执行网站或生产部署。合并必须匹配已验证 subject commit 的 SHA。

## 回滚

如合并后发现范围匹配回归，回退本次合并提交并重新运行 `python3 -m unittest -v
tests/test_ain.py`、`./bin/ain doctor` 与 guard；负责人为仓库维护者 Codex。

## 发布后观测

合并后观察 GitHub Actions 的 AIN gate 与后续 PR 的 guard 结果一个工作日；重点关注
`planned_paths` 模式解析、`*`/`**` 目录边界和验证失败是否按预期阻断。异常回写为新的
change intent，不扩大本次范围。

## 实际结果

实际结果：待远端 PR 通过 CI 后按已验证 head SHA 合并；本变更不修改运行中的服务。
