
# Prompt-Driven Parallel Workflow v2.1

A local, file-driven workflow for **Claude Code Desktop and Codex**.

Both agents use the same nine-State protocol. Either agent may run an entire Workflow or take over from the other at a safe checkpoint. A project may contain several Workflow Runs in parallel, with each Run isolated by:

- one immutable Run ID;
- one `workflow/<run-id>` Git branch;
- one dedicated Git Worktree;
- one Run-specific artifact directory;
- one local single-writer agent lock.

A Master Integrator operates above individual Runs and is responsible for dependency ordering, synchronization with `main`, semantic conflict analysis, integration validation, and final merge approval.

## V2.1 Worktree placement

Worktrees remain outside the repository to prevent nested repositories, duplicate search results, IDE re-indexing, and accidental cross-Run edits.

The default path is now **project-specific**:

```text
Parent folder/
├── MyProject/
└── .MyProject-worktrees/
    ├── WF-20260726-001-feature-a/
    └── WF-20260726-002-feature-b/
```

The configuration uses:

```json
{
  "worktree": {
    "placement": "project-specific-sibling",
    "root_template": "../.{repo_name}-worktrees",
    "cleanup_empty_root": true,
    "allow_inside_repository": false
  }
}
```

This replaces the old shared `../.workflow-worktrees` path. Different projects no longer mix their Worktrees in one ambiguous folder.

The path is deterministic and can be previewed before creating a Run:

```powershell
pwsh .workflow/tools/workflow.ps1 worktree-path
```

## Core model

```text
Project main
  ├── Workflow A branch + project-specific sibling Worktree
  ├── Workflow B branch + project-specific sibling Worktree
  └── Workflow C branch + project-specific sibling Worktree
                    ↓
              Merge Queue
                    ↓
          Master Integration Worktree
                    ↓
             validated main
```

## Agent symmetry

Claude Code and Codex are **compatible runtimes**, not fixed roles.

Supported modes:

```text
Claude-only
Codex-only
Claude → checkpoint → Codex
Codex → checkpoint → Claude
```

A takeover transfers externalized state, not private conversation history or model reasoning.

## First use

1. Copy this package into the root of an existing Git repository.
2. Fill in the files under `.workflow/project/`.
3. Commit the workflow framework to `main`.
4. Run:

```powershell
pwsh .workflow/tools/workflow.ps1 doctor
```

5. Preview the external project-specific Worktree directory:

```powershell
pwsh .workflow/tools/workflow.ps1 worktree-path
```

6. Create a Workflow Run:

```powershell
pwsh .workflow/tools/workflow.ps1 new-run `
  -Title "Implement refresh-token rotation" `
  -Slug "refresh-token-rotation"
```

The command registers the Run, creates its branch and project-specific sibling Worktree, and prints the folder to open in Claude Code Desktop or Codex.

## Start a Run

Open the generated Worktree in either Coding Agent and send:

```text
Start or continue the current Workflow.
Read the repository entry file, derive the Run ID from the current branch,
validate state and lock ownership, then continue from the recorded next_action.
Do not modify code before the current State permits it.
```

## Safe takeover

In the current agent:

```powershell
pwsh .workflow/tools/workflow.ps1 checkpoint `
  -Agent claude `
  -NextAction "Implement AC-04 and run the focused authentication tests."

pwsh .workflow/tools/workflow.ps1 release -Agent claude
```

Open the same Worktree in the other agent:

```powershell
pwsh .workflow/tools/workflow.ps1 acquire -Agent codex
```

Then instruct it to continue from the recorded checkpoint.

## Clean up an archived Worktree

After a Run has reached a terminal outcome and its history is safely committed, run this command from `main`:

```powershell
pwsh .workflow/tools/workflow.ps1 cleanup-run `
  -RunId "WF-20260726-001-feature-a"
```

The command:

- uses `git worktree remove`;
- refuses to remove a dirty Worktree unless `-Force` is explicitly supplied;
- runs `git worktree prune`;
- preserves the Run artifacts and branch history;
- removes the project-specific Worktree root only when it becomes empty and the configuration permits it.

Do not delete a Worktree folder manually.

## Human approval tokens

```text
APPROVE GOAL <run-id> vN
APPROVE PLAN <run-id> vN
APPROVE CANDIDATE <run-id> <candidate-sha>
APPROVE INTEGRATION <integration-id> <integration-sha>
ACCEPT RISK <run-id> <risk-id>
AUTHORIZE ACTION <run-id> <action-id>
```

Approvals are valid only when written into Run artifacts and bound to the exact Run, version, or Commit SHA.

## Important boundary

This is a lightweight Prompt/File Harness. It improves workflow discipline but does not replace:

- OS permissions;
- sandboxing;
- secret isolation;
- production access controls;
- protected Git branches;
- CI branch protection;
- database safeguards.

Use real technical controls for high-risk actions.
