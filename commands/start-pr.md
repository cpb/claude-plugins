---
description: Open a worktree + tmux window with Pi (or Claude/Gemini) to tackle a GitHub issue
argument-hint: <issue-number> [--claude|--gemini] [--execute]
---

Set up an isolated worktree and launch Pi (Claude if --claude, Gemini if --gemini), primed with the full issue description, for issue $ARGUMENTS. Issue sessions use plan mode by default. Use `--execute` only when the issue is the approved implementation plan; it suppresses plan mode and persists the execution mode for crash recovery.

## Steps

**1. Prepare the worktree**

```bash
WT=bin/worktree; [ -x "$WT" ] || WT="$(command -v worktree)"; [ -n "$WT" ] || { echo "worktree tool not found: no bin/worktree in this repo and the cpb plugin bin is not on PATH"; exit 1; }
if [ -z "$ARGUMENTS" ]; then echo "Usage: /start-pr <issue-number> [--claude|--gemini] [--execute]"; exit 1; fi

"$WT" prepare "$1" --issue > /tmp/issue.json
```

Then read the fields you need:

```bash
jq -r '.title' /tmp/issue.json
jq -r '.url' /tmp/issue.json
jq -r '.remote_control_name' /tmp/issue.json
```

Note the `worktree_path`, `title`, `url`, and `remote_control` from the JSON output.

**2. Launch the harness**

```bash
WT=bin/worktree; [ -x "$WT" ] || WT="$(command -v worktree)"; [ -n "$WT" ] || { echo "worktree tool not found: no bin/worktree in this repo and the cpb plugin bin is not on PATH"; exit 1; }
"$WT" harness "$@"
```

**3. Print a confirmation**

Print a summary including the worktree path, issue title/URL, and the remote control name from the JSON.
State that the agent is in plan mode, or execution mode when `--execute` is present.
