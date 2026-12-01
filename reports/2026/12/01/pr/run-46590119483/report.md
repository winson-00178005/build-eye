---
report_id: e3852557
pr_number: null
group_key: run-46590119483
generated_at: 2026-12-01T06:30:06.400365+00:00
overall_classification: code
total_failed_workflows: 1
category_counts:
  code: 1
  infrastructure: 0
  interference: 0
---

# 构建失败报告: run-46590119483

## 概要

run-46590119483 触发了 1 个 workflow，均失败。

- **代码问题**: 1 次

| # | Workflow | 根因分类 | 置信度 | 具体问题 |
|---|---|---|---|---|
| 1 | Docs link check (#46590119483) | PR代码问题 | 高 | 编译错误 |


## Workflow 详细分析
### 1. Docs link check (Run #46590119483)

- **根因分类**: PR代码问题
- **置信度**: 高
- **具体问题**: 编译错误

**分析推理**: 检测到代码问题模式: compilation。 建议检查 PR 的代码修改和测试用例。

**匹配模式**:
- compilation: `error:\s+`

[查看 Workflow Run](https://github.com/vllm-project/vllm-ascend/actions/runs/46590119483)
[查看 Job: Markdown link check](https://github.com/vllm-project/vllm-ascend/actions/runs/46590119483/job/142445684199)

**日志片段**:
```
2026-12-01T06:25:01.5127795Z   token: ***
...
2026-12-01T06:25:01.5128354Z   fail_on_initial_diff_error: false
2026-12-01T06:25:01.5128676Z   fail_on_submodule_diff_error: false
2026-12-01T06:25:01.5129054Z   negation_patterns_first: false
2026-12-01T06:25:01.5129321Z   matrix: false
2026-12-01T06:25:01.5129577Z   exclude_submodules: false
...
2026-12-01T06:25:13.0977702Z     Result: broken - HTTP 404
2026-12-01T06:25:13.0978072Z     Sources: docs/source/user_guide/configuration/additional_confi
```

**建议**:
- 优先: 检查编译错误位置 (低成本)
- 检查编译错误位置 (低成本)
- 修复编译问题 (中等成本)

## 修复建议

**整体根因**: PR代码问题

### 优先建议

- **Docs link check (#46590119483)**: 检查编译错误位置 (低成本) - 查看 CMake 或 clang 报错的具体文件和行

---
报告生成时间: 2026-12-01T06:30:06.400414+00:00
