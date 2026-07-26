
# Migration from V2 to V2.1

## What changed

V2 used one generic sibling directory:

```json
"worktree_root": "../.workflow-worktrees"
```

V2.1 uses a project-specific sibling directory:

```json
"worktree": {
  "placement": "project-specific-sibling",
  "root_template": "../.{repo_name}-worktrees",
  "cleanup_empty_root": true,
  "allow_inside_repository": false
}
```

For a repository named `MyProject`, the resolved path is:

```text
../.MyProject-worktrees/
```

## Existing V2 Worktrees

Do not move an active Worktree folder manually.

For existing Runs:

1. finish or checkpoint active work;
2. commit or safely preserve all changes;
3. remove the old Worktree with `git worktree remove <old-path>`;
4. run `git worktree prune`;
5. create or restore the Run under the new project-specific root if continued work is required;
6. update the Run Registry and `state.json` Worktree path.

The V2.1 script remains able to read old Registry entries because cleanup uses the path stored in the Registry.

## Why this change

- avoids mixing several repositories in one `.workflow-worktrees` directory;
- makes Worktree ownership visible;
- preserves external physical isolation;
- provides an explicit cleanup command;
- reduces accidental residual directories.
