---
description: Wait for CI, merge a PR, and clean up its worktree and tmux window
argument-hint: [pr-number]
---

Finish a PR: block until CI completes, merge on green, tear down the worktree, and close the tmux window.

## Steps

**1. Cleanup the PR**

```bash
WT=bin/worktree; [ -x "$WT" ] || WT="$(command -v worktree)"; [ -n "$WT" ] || { echo "worktree tool not found: no bin/worktree in this repo and the cpb plugin bin is not on PATH"; exit 1; }
"$WT" cleanup $ARGUMENTS
```
