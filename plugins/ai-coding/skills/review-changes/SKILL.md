---
name: review-changes
description: Review a Git diff for bugs, regressions, and missing regression coverage. Use when asked to review staged or unstaged changes, a commit, or a branch comparison.
---

Review the changes and report findings. Edit files only if the user also requests fixes.

1. Use the Git range or staging scope requested by the user. If no scope is given, use `git status --short` and review staged and unstaged changes with `git diff HEAD`. Inspect relevant untracked files separately because they are absent from the diff. In a repository without a commit, inspect the staged diff and relevant working-tree files.
2. Read enough surrounding code, callers, and tests to verify each suspected issue. Focus on behavior changes, broken caller assumptions, and missing coverage for a specific regression.
3. Report actionable findings in priority order. Give the file and line, the condition that triggers the issue, and the impact. If there are no findings or no changes in scope, say so. Mention any relevant checks you could not run.
