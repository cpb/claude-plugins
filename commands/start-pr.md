---
description: Open a worktree + tmux window with Pi (or Claude/Gemini) to tackle a GitHub issue
argument-hint: [<repo>#]<issue-number> [--claude|--gemini] [--execute]
---

Set up an isolated worktree and launch Pi (Claude if --claude, Gemini if --gemini), primed with the full issue description, for issue $ARGUMENTS. Issue sessions use plan mode by default. Use `--execute` only when the issue is the approved implementation plan; it suppresses plan mode and persists the execution mode for crash recovery. A homelab `repo#issue` reference uses the homelab roster to select the repository before running any `gh` or `bin/worktree` command.

## Steps

**1. Prepare the worktree**

```bash
if [ -z "$ARGUMENTS" ]; then echo "Usage: /start-pr [<repo>#]<issue-number> [--claude|--gemini] [--execute]"; exit 1; fi
ARGS=($ARGUMENTS)
ISSUE_REF="${ARGS[0]}"
TARGET_DIR="$(pwd)"
if [[ "$ISSUE_REF" == *#* ]]; then
  RESOLVED="$(/Users/cpb/projects/homelab/bin/repo resolve "$ISSUE_REF")" || { echo "Could not resolve $ISSUE_REF; use a full homelab repo#issue reference"; exit 2; }
  TARGET_DIR="$(jq -r '.dir' <<<"$RESOLVED")"
  ISSUE_NUMBER="$(jq -r '.num' <<<"$RESOLVED")"
elif [ -x "$TARGET_DIR/bin/repo" ] && [ -f "$TARGET_DIR/repos.json" ]; then
  echo "Bare issue numbers are ambiguous in the homelab orchestration repo; use <repo>#<issue-number>"; exit 2
else
  ISSUE_NUMBER="$ISSUE_REF"
fi
cd "$TARGET_DIR"
WT=bin/worktree; [ -x "$WT" ] || WT="$(command -v worktree)"; [ -n "$WT" ] || { echo "worktree tool not found: no bin/worktree in this repo and the cpb plugin bin is not on PATH"; exit 1; }

"$WT" prepare "$ISSUE_NUMBER" --issue > /tmp/issue.json
```

Then read the fields you need:

```bash
jq -r '.title' /tmp/issue.json
jq -r '.url' /tmp/issue.json
jq -r '.remote_control' /tmp/issue.json
```

Note the `worktree_path`, `title`, `url`, and `remote_control` from the JSON output.

**2. Launch the harness**

```bash
ARGS=($ARGUMENTS)
cd "$(jq -r '.worktree_path' /tmp/issue.json)"
ISSUE_NUMBER="$(jq -r '.number' /tmp/issue.json)"
WT=bin/worktree; [ -x "$WT" ] || WT="$(command -v worktree)"; [ -n "$WT" ] || { echo "worktree tool not found: no bin/worktree in this repo and the cpb plugin bin is not on PATH"; exit 1; }
"$WT" harness "$ISSUE_NUMBER" "${ARGS[@]:1}"
```

**3. Print a confirmation**

Print a summary including the worktree path, issue title/URL, and the remote control name from the JSON.
State that the agent is in plan mode, or execution mode when `--execute` is present.
