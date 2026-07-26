
# Changelog

## 2.1.0

- Replaced shared `../.workflow-worktrees` with project-specific `../.{repo_name}-worktrees`.
- Added `.workflow/core/WORKTREE-POLICY.md`.
- Added `worktree-path` command to preview the resolved directory.
- Added `cleanup-run` command for safe Git-aware Worktree removal.
- Added safeguards against placing Worktrees inside the repository by default.
- Added automatic cleanup of an empty project-specific Worktree root.
- Added migration guidance from V2.
- Updated documentation and experiment checklist.
