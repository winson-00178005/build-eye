---
report_id: 73b17ab6
pr_number: null
group_key: run-52291643657
generated_at: 2026-12-28T12:52:00.203741+00:00
overall_classification: code
total_failed_workflows: 1
category_counts:
  code: 1
  infrastructure: 0
  interference: 0
---

# 构建失败报告: run-52291643657

## 概要

run-52291643657 触发了 1 个 workflow，均失败。

- **代码问题**: 1 次

| # | Workflow | 根因分类 | 置信度 | 具体问题 |
|---|---|---|---|---|
| 1 | Docs link check (#52291643657) | PR代码问题 | 高 | 编译错误 |


## Workflow 详细分析
### 1. Docs link check (Run #52291643657)

- **根因分类**: PR代码问题
- **置信度**: 高
- **具体问题**: 编译错误

**分析推理**: 检测到代码问题模式: compilation。 建议检查 PR 的代码修改和测试用例。

**匹配模式**:
- compilation: `error:\s+`

[查看 Workflow Run](https://github.com/vllm-project/vllm-ascend/actions/runs/52291643657)
[查看 Job: Markdown link check](https://github.com/vllm-project/vllm-ascend/actions/runs/52291643657/job/161716390272)

**日志片段**:
```
2026-12-28T12:08:51.7056988Z   token: ***
...
2026-12-28T12:08:51.7057974Z   fail_on_initial_diff_error: false
2026-12-28T12:08:51.7058532Z   fail_on_submodule_diff_error: false
2026-12-28T12:08:51.7059127Z   negation_patterns_first: false
2026-12-28T12:08:51.7059660Z   matrix: false
2026-12-28T12:08:51.7060090Z   exclude_submodules: false
...
2026-12-28T12:08:52.6047624Z Using GitHub's REST API to get changed files
2026-12-28T12:08:52.6057762Z Getting changed files from GitHub API...
2026-12-28
```

**建议**:
- 优先: 检查编译错误位置 (低成本)
- 检查编译错误位置 (低成本)
- 修复编译问题 (中等成本)

## 修复建议

**整体根因**: PR代码问题

### 优先建议

- **Docs link check (#52291643657)**: 检查编译错误位置 (低成本) - 查看 CMake 或 clang 报错的具体文件和行

---
报告生成时间: 2026-12-28T12:52:00.203755+00:00
