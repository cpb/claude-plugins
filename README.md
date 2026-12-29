# cpb/claude-plugins

A Claude Code plugin marketplace. The `cpb` plugin provides general-purpose GitHub development workflow skills and worktree tooling.

## Plugins

| Plugin | Description |
|---|---|
| `cpb` | GitHub workflow skills and worktree tooling |

## cpb — Skills

All skills are namespaced as `/cpb:<name>`.

| Skill | Purpose |
|---|---|
| `/cpb:start-pr [<repo>#]<n> [--execute]` | Create worktree + Pi session for a GitHub issue; plan mode is the default |
| `/cpb:continue-pr <n>` | Create worktree + Pi session for an open PR |
| `/cpb:finish-pr [n]` | CI gate → squash-merge → worktree teardown |
| `/cpb:qa-pr [n]` | Router: detect PR mode, delegate to sub-commands, finish on pass |
| `/cpb:qa-pr-skill <n>` | Skill-contribution walkthrough via automated Claude session |
| `/cpb:qa-pr-app <n>` | App-change walkthrough via dev server + browser automation |
| `/cpb:new-issue [topic]` | Elicit intent and create a GitHub issue |
| `/cpb:hill-first <layers>` | Write failing tests per layer, open draft PR for review |
| `/cpb:research-pr <n>` | Spawn parallel research agents, gate plan agents, open draft PR |
| `/cpb:kaizen-handoff [n]` | Generate narrative handoff prompt for a fresh session |
| `/cpb:verify [item]` | Verify a code change by running the app and observing behavior |
| `/cpb:heal-ci <n>` | Poll CI, reproduce failures, classify root cause, fix and push until green |
| `/cpb:init` | Scaffold project-specific files for a new project |

## Installation

### Via skills directory (simplest — no marketplace step)

```bash
git clone https://github.com/cpb/claude-plugins ~/.claude/skills/cpb
```

Loads automatically as `cpb@skills-dir` on the next Claude Code session.

### Via marketplace

```
/plugin marketplace add cpb/claude-plugins
/plugin install cpb@cpb
```

### Local testing

```bash
claude --plugin-dir /path/to/cpb/claude-plugins
```

## Project setup

The workflow skills rely on three conventions your project must implement:

| Script | Called by | Purpose |
|---|---|---|
| `bin/setup` | `bin/worktree add` | Set up a new worktree (install deps, prepare DB, etc.) |
| `bin/dev` | `bin/worktree server` | Start the development server on `$PORT` |
| `bin/test` | `bin/worktree heal-reproduce` | Run a test by file:line — editable; plugin provides a default that calls `bin/rails test` |
| `bin/check-worktree` | Hook (PreToolUse) | Block edits on main branch — editable; plugin provides generic fallback |
| `bin/claude-code-web-setup` | Hook (PreToolUse, remote only) | Install deps in web sessions — editable; plugin provides no-op fallback |
| `bin/lint` | Hook (PostToolUse) | Auto-format edited files — editable; plugin provides no-op fallback |

Run `/cpb:init` in a new project to scaffold `bin/check-worktree`, `bin/claude-code-web-setup`, `bin/lint`, and `bin/test` as editable starters.

### bin/setup

Called as `bin/setup --skip-server` after `worktree add` creates a new worktree. Minimum example:

```bash
#!/bin/bash
set -e
bundle install
bin/rails db:prepare
```

### bin/dev

Called by `worktree server` to start the dev server in the background. Must respect `$PORT`. Minimum example:

```bash
#!/bin/bash
exec bundle exec rails server -b 0.0.0.0 -p "${PORT:-3000}"
```

### bin/test

Called by `bin/worktree heal-reproduce` to run a single test. Receives the file:line argument. Default calls `bin/rails test`. Override to use a different runner:

```bash
#!/usr/bin/env bash
exec bin/rails test "$@"
```

### bin/check-worktree

The plugin ships a generic version that blocks `Edit`/`Write` on the `main` branch. After running `/cpb:init`, edit `./bin/check-worktree` to customize the behavior (e.g., change the protected branch name or the error message).

### bin/claude-code-web-setup

The plugin ships a no-op skeleton. After running `/cpb:init`, implement project-specific web session setup (e.g., `bundle install`, `hk install`). Use `tmp/claude-web-receipts/` for receipt-file caching to avoid re-running on every tool call.

## Hooks

The plugin registers three hooks via `hooks/hooks.json`, each dispatching to a project-owned script:

| Hook | Trigger | Project script | Behavior when missing |
|---|---|---|---|
| PreToolUse | All tools | `bin/check-worktree` | Falls back to plugin's generic version |
| PreToolUse | Edit/Write (remote only) | `bin/claude-code-web-setup` | Falls back to plugin's no-op skeleton |
| PostToolUse | Edit/Write | `bin/lint` | Falls back to plugin's no-op skeleton |

Each hook's only guard is whether the project script exists. No other conditions are checked — put project-specific guards (tool availability, config file presence, etc.) inside the script itself.

The plugin's `bin/` is added to the **Bash tool's PATH only** — hook processes use `${CLAUDE_PLUGIN_ROOT}` and `${CLAUDE_PROJECT_DIR}` for path resolution. Run `/cpb:init` to install editable copies of all three scripts into your project's `./bin/`.

### bin/lint

`bin/lint` is the project's PostToolUse formatting hook. `$CLAUDE_FILE_PATHS` is available as an environment variable containing the space-separated paths of files modified by the tool call.

`/cpb:init` creates this boilerplate:

```bash
#!/usr/bin/env bash
# Default: hk fix — replace with your project's formatter
HK_PKL_BACKEND=pklr hk fix $CLAUDE_FILE_PATHS
```

Replace the body with whatever your project uses: `prettier --write`, `rubocop --autocorrect`, `ruff check --fix`, etc.

## Session launch path

Skills follow a two-step pattern. `start-pr` accepts a numeric issue in the current repository. It also accepts a homelab `repo#issue` reference and resolves it through the homelab roster before running `gh` or `bin/worktree`. Bare issue numbers in the homelab orchestration repository are ambiguous and fail with an instruction to use `repo#issue`.

1. **`bin/worktree prepare <id>`** — fetches GitHub info, creates or locates the worktree, writes `.worktree-session.json` and `pr_context.md`, and prints session JSON.

2. **`bin/worktree harness <id>`** — reads the session JSON, creates a tmux window in the worktree, writes a launcher script to `/tmp/harness-<rc>.sh`, and sends `bash /tmp/harness-<rc>.sh` to the window.

Skills capture the prepare output into a shell variable so no `/tmp/*.json` intermediary is needed:

```bash
session=$(bin/worktree prepare "$1" --issue)
wt_path=$(echo "$session" | jq -r '.worktree_path')
```

### Harness flags

| Flag | Default | Description |
|---|---|---|
| `--prompt-file <path>` | `<wt_path>/pr_context.md` | Prompt file to pass to the agent |
| `--window <name>` | `session["tmux_window"]` | Override the tmux window name |
| `--fresh` | false | Kill any existing window with that name before creating a new one |
| `--execute` | false | Suppress plan mode for a pre-approved issue and persist execution mode for crash recovery |
| `--pi` | (default) | Launch Pi (the default harness) |
| `--claude` | false | Launch Claude instead of Pi |
| `--gemini` | false | Launch Gemini instead of Pi |

For issues, pi launches in plan mode by default: with `--plan` when the plan-mode extension is installed (recommended — on top of disabling `edit`/`write` it restricts bash to a read-only allowlist and adds a plan approval/execution flow; copy `examples/extensions/plan-mode/` from the pi npm package into `~/.pi/agent/extensions/`, auto-discovered globally), otherwise falling back to `--exclude-tools edit,write` — pi's mutating built-in tools are exactly `edit` and `write`, so excluding them is the equivalent of Claude's `--permission-mode plan` (Gemini uses `--approval-mode plan`). Pass `--execute` only for a pre-approved issue to suppress these plan flags. The harness writes `execution_mode` to `.worktree-session.json`, and restore uses the recorded mode. PR sessions launch without plan mode.

An explicit `--window <name>` selects only the named window. The harness creates it when absent and refuses to inject a launcher when a non-shell process occupies it. Use `--fresh` to replace an existing named window deliberately.

The launcher script avoids quoting breakage: instead of inlining the prompt through `tmux send-keys` (which can break on backticks, newlines, and quotes), the full command is written to a bash script and only `bash /tmp/harness-<rc>.sh` is sent through tmux.

## Worktree commands

`bin/worktree` is added to `PATH` when the plugin is active (callable as `worktree`). Skills call it as `bin/worktree` (relative path), so install it into your project's `bin/` via `/cpb:init`.

### Session launch path

All session-launching skills (`start-pr`, `continue-pr`, `research-pr`, `qa-pr-skill`) share one launch path:

1. **`bin/worktree prepare <id>`** — fetches GitHub info, creates the worktree, writes `pr_context.md` and `.worktree-session.json`, and prints a JSON object on stdout. Skills capture this with `session=$(bin/worktree prepare …)` and read fields with `jq -r '.<field>'`.

2. **`bin/worktree harness <id> [flags]`** — finds or creates the tmux window, writes a `/tmp/harness-<rc>.sh` launcher script, and sends the script path via `tmux send-keys`. All flags:

   | Flag | Default | Description |
   |---|---|---|
   | `--prompt-file <path>` | `<worktree>/pr_context.md` | Prompt file to feed to the agent |
   | `--window <name>` | Session's `tmux_window` | Override the tmux window name |
   | `--fresh` | (reuse existing) | Kill any existing window with the target name, then create a clean one |
   | `--execute` | (use plan mode for issues) | Suppress plan mode for a pre-approved issue and persist execution mode for crash recovery |
   | `--pi` | (default) | Launch Pi (the default harness) |
   | `--claude` | (use Pi) | Launch Claude instead of Pi |
   | `--gemini` | (use Pi) | Launch Gemini instead of Pi |

   The launcher-script mechanism (`/tmp/harness-<rc>.sh`) avoids the shell re-parsing that occurs when long prompts are inlined through `tmux send-keys`. Prompts containing backticks, newlines, or quotes are handled correctly.

### Worktree directory naming

New worktrees are created inside the main checkout as `<app-name>_<branch>` under `.worktrees/`, where `<app-name>` is derived from the main checkout's directory name and `/` in the branch is replaced with `_`. For a repo at `~/projects/my-app`, a branch `feature-x` gets a worktree at `~/projects/my-app/.worktrees/my-app_feature-x`. Keeping worktrees under the repo root means path-based tooling (project attribution, git identity) treats them as the same project — no per-worktree mappings.

`.worktrees/` is added to the repo's shared `.git/info/exclude` (not committed), so `git status` stays clean in the main checkout and every worktree. Existing sibling worktrees (`~/projects/my-app_feature-x`) keep working — git tracks them via `git worktree list`, so no migration is needed.

**Caution:** because worktrees live inside the repo and are ignored only through `.git/info/exclude`, `git clean -xdf` in the main checkout deletes every worktree (`git clean -fd` without `-x` is safe). Tools that don't honour git's exclude file (some Ruby globs, linters, language servers) may also traverse `.worktrees/`; if your project's tooling globs `**/*`, add `.worktrees/` to the committed `.gitignore` as well.

### Port management

Each worktree gets an auto-assigned port ≥ 3001, written to `.env.local`. Skills read the port from `.env.local` using:

```bash
grep "^PORT=" .env.local | cut -d= -f2
```

The health check endpoint is `GET /up` → 200.

## Migrating from standalone .claude/commands/

If you're migrating a project that already has these skills as standalone `.claude/commands/` files:

1. Install the plugin (see above)
2. Update cross-skill references in your local skill files to use the namespaced form, e.g.:
   - `invoke the \`qa-pr-skill\` skill` → `invoke the \`cpb:qa-pr-skill\` skill`
3. Delete the local copies from `.claude/commands/` once confirmed working
4. Invocation syntax changes from `/start-pr` to `/cpb:start-pr`

The standalone and plugin versions can coexist temporarily — the local `.claude/commands/` files take precedence over the plugin versions for same-named skills.

## Migrating from cpb-dev-workflow

If you previously installed as `cpb-dev-workflow`:

- Update your clone: `git clone https://github.com/cpb/claude-plugins ~/.claude/skills/cpb`
- Or via marketplace: `/plugin install cpb@cpb` (replacing `cpb-dev-workflow@cpb`)
- Invocation syntax changes from `/cpb-dev-workflow:<skill>` to `/cpb:<skill>`
