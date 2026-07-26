
# Worktree Placement and Lifecycle Policy

## Default placement

Each repository receives its own sibling Worktree root:

```text
../.{repo_name}-worktrees
```

Example:

```text
Coding Plan/
├── 商汤生图Astrbot插件/
└── .商汤生图Astrbot插件-worktrees/
```

This placement is deliberate:

- Worktrees are full project directories, not Workflow metadata.
- Keeping them outside the repository prevents nested repository trees.
- Project search and indexing do not accidentally traverse other Runs.
- Different repositories do not share one ambiguous Worktree root.
- The relationship remains visible because the repository name is embedded in the directory name.

## Ownership

The Master creates and removes Worktrees.

A child Workflow Agent:

- works only in its registered Worktree;
- does not create alternative Worktree roots;
- does not move or rename its Worktree;
- does not manually delete Worktree directories;
- does not edit another Run's Worktree.

## Path resolution

The management tool replaces `{repo_name}` in `root_template` with the current repository folder name.

Characters invalid in Windows directory names are replaced with `-`.

The resolved path must remain outside the repository unless `allow_inside_repository` is explicitly enabled.

## Cleanup

After a Run reaches a terminal outcome and its state is committed:

```powershell
pwsh .workflow/tools/workflow.ps1 cleanup-run -RunId <run-id>
```

The cleanup process:

1. reads the registered Worktree path;
2. checks whether the Worktree is dirty;
3. calls `git worktree remove`;
4. calls `git worktree prune`;
5. records removal in the Registry;
6. removes the empty project-specific root when configured.

`-Force` is allowed only after explicit human authorization because it can discard uncommitted Worktree changes.

Cleanup removes the working directory, not the Run artifacts or Git branch history.
