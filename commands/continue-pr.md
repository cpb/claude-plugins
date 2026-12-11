---
description: Create a worktree + tmux window + Pi (or Claude/Gemini) session primed with a PR's description
argument-hint: <pr-number> [--claude|--gemini]
---

Set up an isolated worktree and launch a Pi (Claude if --claude, Gemini if --gemini) session primed with the full PR description for PR $ARGUMENTS.

## Steps

**1. Check prerequisites and prepare worktree**

```bash
WT=bin/worktree; [ -x "$WT" ] || WT="$(command -v worktree)"; [ -n "$WT" ] || { echo "worktree tool not found: no bin/worktree in this repo and the cpb plugin bin is not on PATH"; exit 1; }
if [ -z "$ARGUMENTS" ]; then echo "Usage: /continue-pr <pr-number> [--claude|--gemini]"; exit 1; fi

"$WT" prepare "$1" --pr > /tmp/pr.json
```

Then read the fields you need:

```bash
jq -r '.title' /tmp/pr.json
jq -r '.url' /tmp/pr.json
jq -r '.remote_control_name' /tmp/pr.json
jq -r '.hill_ready' /tmp/pr.json
```

Note the `title`, `url`, `remote_control`, and `hill_ready` from the JSON output.

**2. Check for hill-ready gate**

If `hill_ready` is `true`, this PR is a hill under review. Enter the following loop:

**a) Wait for CI and report status:**

```bash
WT=bin/worktree; [ -x "$WT" ] || WT="$(command -v worktree)"; [ -n "$WT" ] || { echo "worktree tool not found: no bin/worktree in this repo and the cpb plugin bin is not on PATH"; exit 1; }
"$WT" check-hill "$1"
```

**b) Reflect and elicit feedback with `AskUserQuestion`:**

Present a summary of what CI shows versus what was expected (use inference to explain the report).

**c) On "Looks correct — I'll remove `hill-ready` now":**

Wait for the operator to remove the label, then confirm. Once gone, proceed.

**3. Launch the harness**

```bash
WT=bin/worktree; [ -x "$WT" ] || WT="$(command -v worktree)"; [ -n "$WT" ] || { echo "worktree tool not found: no bin/worktree in this repo and the cpb plugin bin is not on PATH"; exit 1; }
"$WT" harness "$1" ${2:---}
```

**4. Print a confirmation**

Print a summary including the worktree path, PR title/URL, and remote control name.
