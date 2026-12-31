# BMad Method + BMad Loop setup guide (macOS) v1

Dec 16, 2026 · @Lawrence Dass

## Overview

BMad Method plans the product; BMad Loop builds it. The Method’s agents take you from idea to a sprint board of ready stories, then Loop runs each story unattended through dev, verify, review and commit.

Loop is a plain Python orchestrator, not an LLM session. Story selection, retry budgets, gates and completion checks are deterministic code; the LLMs only do the creative work inside fresh coding-agent sessions you can attach to and watch. It’s in early open beta, so expect breaking changes before 1.0 and pin a release tag for anything you care about.

The end-to-end pipeline on macOS:

1. Install the toolchain: Node, Python 3.11+, uv, git 2.34+, tmux 3.2+, and your coding CLIs.
2. Install BMad Method (6.10.0 or newer) with the Loop module into the project.
3. Plan with the Method: brief, PRD, architecture, epics and stories, then sprint planning to produce `sprint-status.yaml`.
4. Initialize Loop in the project: skills, hooks, `.bmad-loop/policy.toml`, then a preflight.
5. Configure adapters (Claude Code for dev, Codex for review, or the reverse), verify commands, gates and worktree isolation.
6. Run Loop per epic, resolve escalations, and sweep deferred work.

Steps 1, 2 and 4 are one-time per machine or per project. Steps 3, 5 and 6 repeat for every product.

## Prerequisites on macOS

Install everything once per machine; Homebrew covers most of it. Node 22 satisfies both BMad lines (v6.12 needs 20.12+, the v7 installer needs 22+), and uv will provision Python 3.11+ for Loop even if macOS’s system Python is older.

| Tool | Minimum | Why it’s needed | Check |
| --- | --- | --- | --- |
| Node.js | 22 (20.12 for v6.12 only) | Runs the `npx bmad-method` installer | `node -v` |
| uv | current | Installs the Loop tool; v7 skills run scripts with `uv run` | `uv --version` |
| Python | 3.11 | Loop’s runtime (uv can supply it) | `python3 --version` |
| git | 2.34 | Enforced: `run`, `sweep` and `resume` refuse below it | `git --version` |
| tmux | 3.2 | Loop drives each agent session in a tmux window | `tmux -V` |
| Claude Code | current | Dev (or review) harness | `claude --version` |
| Codex CLI | 0.139 | Review (or dev) harness | `codex --version` |
| OpenCode | 1.18 (1.x) or 2.0.21 (2.x) | Optional third harness, driven over HTTP, no tmux window | `opencode --version` |

```bash
# Toolchain
brew install node@22 git tmux uv

# Coding CLIs (use each vendor's docs if a route has changed)
npm install -g @anthropic-ai/claude-code
npm install -g @openai/codex
npm install -g opencode-ai        # 1.x; 2.x ships as @opencode/cli and replaces the 1.x binary

# One-time auth
claude                # log in, then exit
codex                 # log in, then exit
opencode auth login   # global, not per project
```

Two macOS-specific notes. tmux isn’t preinstalled, and Loop won’t launch, attach or drive runs without it. Apple’s Command Line Tools git is usually above 2.34, but if `git --version` reports `Apple Git` below that, put Homebrew’s git first on your `PATH`.

## Install BMad Method and Loop

Use BMad v6.12 with Loop’s sprint mode for product work today. BMad v7.0.0 shipped on Nov 29, 2026 and replaces `sprint-status.yaml` with a ticket tree, but Loop’s ticket-tree mode is still labelled experimental in its docs. Sprint mode is Loop’s default, fully supported path, and it’s the flow the maintainers demoed.

### Track A (recommended): BMad v6.12 + Loop sprint mode

```bash
# 1. New repo with a first commit (Loop works from git baselines)
mkdir my-product && cd my-product
git init && git commit --allow-empty -m "chore: initial commit"

# 2. BMad Method v6.12 (the @6 tag keeps you off v7)
npx bmad-method@6 install
#    Modules: BMad Method (plus BMad Loop if the installer lists it)
#    Tools:   Claude Code and Codex (plus OpenCode if listed)

# 3. The Loop orchestrator itself, pinned to a release tag
uv tool install "bmad-loop[tui,opencode] @ git+https://github.com/bmad-code-org/bmad-loop.git@v<version>"
bmad-loop --version
```

Step 3 is not optional. The BMad installer only copies Loop’s skill folders; the Python orchestrator that spawns sessions, watches hooks and commits comes from `uv tool install`. The `[tui]` extra adds the dashboard and `[opencode]` adds the HTTP client OpenCode needs. Pick `<version>` from the [releases page](https://github.com/bmad-code-org/bmad-loop/releases); without a tag you track `main`, which can break between commits.

The tool installs once per machine into uv’s managed environment. Skills, hooks and policy are per project, which is what the init step later sets up.

### Track B: BMad v7 + Loop ticket-tree mode

Choose this only if you want v7’s agents (Sofia for planning, Amelia for builds) and can absorb breaking changes.

```bash
npx bmad-method                  # Node 22+; select the method and bmad-loop modules
# then, inside Claude Code:
/bmad setup bmad-loop
/bmad-loop-setup
```

Then set `[stories] source = "tickets"` in `.bmad-loop/policy.toml`. Ticket-tree mode needs a repo-backed ticket store (tracker stores like Jira or Linear are refused) and an `active_initiative` pointing at a single child initiative. The rest of this guide follows Track A; the planning and run steps differ on v7.

## Planning phase (BMad v6.12)

Loop starts where planning ends: it needs `_bmad-output/implementation-artifacts/sprint-status.yaml` with stories in `backlog` or `ready-for-dev`. Everything before that is interactive work with BMad’s agents in Claude Code, and spec quality here decides how well the unattended runs go.

Run each skill in a fresh chat so context stays clean, and call `bmad-help` whenever you’re unsure what comes next.

| Order | Skill | Produces | Required |
| --- | --- | --- | --- |
| 1 | `bmad-product-brief` | Problem, users, MVP scope | Optional, useful for new products |
| 2 | `bmad-prd` | PRD with functional and non-functional requirements | Yes |
| 3 | `bmad-ux` | UX design spec | When there’s a UI |
| 4 | `bmad-architecture` | Architecture doc: stack, boundaries, decisions | Yes |
| 5 | `bmad-create-epics-and-stories` | Epics and stories with acceptance criteria | Yes |
| 6 | `bmad-check-implementation-readiness` | Cross-check of PRD, UX, architecture and stories | Yes |
| 7 | `bmad-sprint-planning` | `sprint-status.yaml`, the board Loop reads | Yes |

Planning documents land in `_bmad-output/planning-artifacts/`. Story keys on the board follow `<epic>-<story>-<slug>`, for example `1-2-account-mgmt`, and that’s the key you pass to `bmad-loop run --story`.

Three things make the difference for unattended runs:

- **Make Epic 1, Story 1 the scaffold.** Repo layout, package manager, test runner and linter should exist before Loop’s `[verify]` commands can mean anything. A verify command that exits 127 (command not found) pauses the run as an environment fault, so build the scaffold story first and only then add verify commands.
- **Write testable acceptance criteria.** Every story runs through your test suite before commit, and review checks intent against the spec. Vague criteria produce stories that pass tests but miss the point.
- **Keep stories session-sized.** Loop can split an oversized story and defer the remainder, but a story that fits one fresh session converges faster and burns fewer tokens.

Commit the planning artifacts before the first run. Loop checks the baseline commit after every session, and a dirty tree at the start makes rollbacks harder to reason about.

## Initialize Loop in the project

Init registers hooks for every CLI you’ll use, and each CLI then needs one interactive launch to trust those hooks. Spawned sessions can’t answer first-run dialogs, so a skipped trust prompt shows up later as a session that never reports back.

1. **Run init with every CLI you plan to use**, for dev, review or sweep triage:

   ```bash
   bmad-loop init --cli claude --cli codex --cli opencode
   # or, if the BMad installer already placed the skills:
   claude "/bmad-loop-setup cli: claude, codex, opencode"
   ```

   This installs the `bmad-loop-resolve`, `bmad-loop-sweep` and `bmad-loop-setup` skills (into `.claude/skills/` for Claude, `.agents/skills/` for Codex), merges a Stop-hook relay into `.claude/settings.json` and `.codex/hooks.json`, writes `.bmad-loop/policy.toml`, and gitignores the per-machine files. OpenCode gets skills but no hooks because it signals over HTTP. Your BMad install is never modified.
2. **Trust Claude Code:** run `claude` in the project root, accept workspace trust and the hooks approval, then exit.
3. **Trust Codex:** run `codex` in the project root and accept both prompts: workspace trust, then “Hooks need review → Trust all and continue”. Untrusted Codex hooks silently never fire.
4. **OpenCode needs no project trust**, only the global `opencode auth login` from the prerequisites.
5. **Preflight:**

   ```bash
   bmad-loop validate              # config, board, git, tmux, CLIs, hooks, skills
   bmad-loop probe-adapter codex   # must report hook_trust: trusted
   bmad-loop run --dry-run         # prints the plan, spawns nothing
   ```

`validate` exits non-zero on a project with no `sprint-status.yaml` yet. That’s expected before planning, so read its output as a readiness checklist rather than an install failure. After `bmad-sprint-planning`, it should pass cleanly.

One trap to know about: the hooks layer and the policy layer are separate. `init --cli` registers hooks; `[adapter]` in `policy.toml` picks which CLI runs each stage. Any CLI named in the policy must also have been registered with `--cli`, so adding one later means re-running `bmad-loop init --cli <name>`.

## Configure Loop

All behaviour lives in `.bmad-loop/policy.toml`, which is per-machine and gitignored; every key is optional. Edit it by hand or press `g` in the TUI. The decision that matters most for your setup is how Codex and worktree isolation interact.

### The Codex and worktree trade-off

Codex trusts hooks per directory. Under `[scm] isolation = "worktree"`, each story runs in a brand-new worktree Codex has never seen, so every Codex session pauses the run until you open Codex in that worktree and accept the hook prompt. That’s one manual pause per story, in either direction (Claude dev with Codex review, or the reverse). OpenCode has no such dialog because it runs over HTTP without hooks.

| Setup | Isolation | Unattended? | Trade-off |
| --- | --- | --- | --- |
| Claude dev + Codex review | `none`, on a dedicated branch | Yes | Failures land in your checkout; the run pauses with manual recovery steps |
| Claude dev + Codex review | `worktree` | No, one trust pause per story | Clean isolation, but you babysit every unit |
| Claude dev + OpenCode review (OpenAI model) | `worktree` | Yes | Cross-vendor review and isolation; OpenCode sessions can’t be attached to, only read from logs |
| Claude dev + Claude review (different model) | `worktree` | Yes | Fully unattended, but loses the second-vendor perspective |

For overnight runs, I’d go with row 1 or row 3. Row 1 is the simplest; row 3 keeps a second vendor in the review seat without the trust pauses.

### Starter policy (row 1: Claude dev, Codex review, in place)

```toml
[gates]
mode = "per-epic"            # none | per-epic | per-story-spec-approval
retrospective = "notify"     # auto runs a headless /bmad-retrospective at each epic boundary

[adapter]
name = "claude"              # default CLI for every stage

[adapter.review]
name = "codex"               # fresh-context review on a different vendor

[review]
enabled = true
trigger = "always"           # default "recommended" reviews only when the dev pass asks

[verify]
commands = ["npm test", "npm run lint"]   # your stack's real commands
env_fault_rc = 75            # lets a verify script signal "environment broken" instead of "code broken"

[scm]
isolation = "none"           # run on a branch: git switch -c loop/epic-1

[limits]
max_dev_attempts = 2
max_review_cycles = 3
session_budget_mode = "warn" # enforce terminates runaway sessions

[sweep]
auto = "per-epic"            # triage deferred work at each epic boundary
```

For row 3, swap two blocks:

```toml
[adapter.review]
name = "opencode-http"
model = "openai/<model>"     # OpenCode takes provider/model

[scm]
isolation = "worktree"
merge_strategy = "squash"    # one commit per story on your target branch
```

### Why these values

- **`trigger = "always"`** is what makes the second CLI earn its keep. On the default `recommended`, the review session only runs when the dev pass flags it, so Codex may rarely fire. Always-on review roughly doubles session count per story, so watch spend for the first epic.
- **`gates.mode = "per-epic"`** stops at each epic boundary so you can review the merged work before the next epic builds on it. `none` runs until the board is empty; `per-story-spec-approval` pauses for you to approve every story’s spec before code.
- **`[verify] commands`** are your safety net, not the agent’s word. The orchestrator runs them after dev and again after review, and a failure feeds a fix session the output.
- **`[environment] probes`** (not shown) are worth adding if tests depend on Docker or a database, for example `probes = ["docker info"]`. A failing probe pauses the run without charging a dev attempt.
- **`extra_args`** replaces a CLI’s permission-bypass flags rather than adding to them. Leave it unset unless you know you need it, or unattended sessions can stall on permission prompts.

Optionally, point sweep triage at a cheaper model with `[adapter.triage]`, for example OpenCode with a small model. Triage only classifies ledger entries, so it doesn’t need your strongest model.

## Running Loop

Run the first story attended, then hand Loop whole epics. Each story goes through dev, verify, an optional review, verify again, and a single squashed commit; a story that never converges is deferred and the run moves on.

### Starting runs

```bash
bmad-loop run --story 1-1-scaffold      # first time: one story, watch it end to end
bmad-loop run --epic 1                  # then a whole epic
bmad-loop run --epic 2 --max-stories 4  # or a bounded slice
bmad-loop tui                           # dashboard; r = start run, s = sweep
```

Runs are detached processes with on-disk state, so closing the TUI doesn’t stop them and `bmad-loop resume <run-id>` picks up after a crash or reboot. Stop gracefully with `bmad-loop stop` or `x` in the TUI.

### Watching a session

In the TUI, select a session and press `a` to attach to its tmux window. That’s the only tmux you need: detach with `Ctrl-b` then `d`. OpenCode sessions have no window; read them in the TUI Log tab or `logs/<task-id>.log`.

### When a run pauses

| Pause | What happened | How to clear it |
| --- | --- | --- |
| CRITICAL escalation | A session hit something it shouldn’t decide alone (frozen-spec change, missing dependency) | `bmad-loop resolve <run-id>` opens an interactive agent with the context, fixes the spec and re-drives the story |
| Environment fault | A probe failed, or verify exited 126, 127 or your `env_fault_rc` | Fix the environment, then `bmad-loop resume <run-id>`; the attempt isn’t charged |
| Awaiting operator | A story needs a human action (DNS record, API key, purchase) | Do it, then `bmad-loop confirm <story-key>` |
| Epic gate | `gates.mode = "per-epic"` reached an epic boundary | Review the epic’s commits, then resume |
| Codex trust (worktrees only) | A new worktree’s hooks aren’t trusted | `cd` into the named worktree, run `codex`, trust hooks, then `bmad-loop resolve <run-id> --no-interactive` |

You get a desktop notification and an `ATTENTION` file whenever a run needs you.

### Deferred work and sweeps

Dev and review sessions log split-off goals, pre-existing issues and open questions as `DW-<n>` entries in `deferred-work.md`. A sweep triages each open entry against the code: closed with evidence, built as a bundle through the normal pipeline, blocked, or raised to you as a decision. Run one with `bmad-loop sweep` (or `s` in the TUI), answer leftover decisions later with `bmad-loop decisions` (or `d`), or let `[sweep] auto = "per-epic"` handle it at each boundary.

### Observability

Every run writes to `.bmad-loop/runs/<run-id>/`: `journal.jsonl` (one JSON event per session start, end, retry, review result and escalation, with tokens), `logs/<task-id>.log` (raw terminal capture) and `state.json` (stories and outcomes). `bmad-loop clean` archives old runs to `.bmad-loop/archive/` instead of deleting them by default.

BMad’s retrospective can’t find these logs on its own. To let `bmad-retrospective` use them as evidence, add a `persistent_facts` entry to `_bmad/custom/bmad-retrospective.toml` pointing at `.bmad-loop/runs/<run-id>/journal.jsonl`; the setup guide has the exact block to paste. For bug reports, attach `bmad-loop diagnose` output, which is sanitized of code, prompts and paths.

## OpenCode

OpenCode is a supported, end-to-end-verified Loop profile (`opencode-http`), even though the livestream listed only four harnesses; the repo has since grown to six. It works differently from Claude Code and Codex: Loop starts a headless `opencode serve` and drives it over HTTP/SSE, so there’s no tmux window, no hooks and no trust dialog.

Setup checklist:

1. Install Loop with the extra: `uv tool install "bmad-loop[tui,opencode] @ git+https://github.com/bmad-code-org/bmad-loop.git@v<version>"`.
2. Use OpenCode 1.x at 1.18 or newer (`opencode-ai` on npm) or 2.x at 2.0.21 or newer (`@opencode/cli`). Loop detects the major from `opencode --version`; nothing to configure.
3. Authenticate once, globally: `opencode auth login`.
4. Register it: `bmad-loop init --cli opencode` (installs skills, no hooks).
5. Set the model as `provider/model` in whichever stage uses it, for example `[adapter.review] model = "openai/<model>"`. `effort` is sent as the model variant and only OpenCode honours it; on 2.x it must be one of the model’s listed variants or the session won’t start.

Things that will bite you otherwise:

- **OpenCode 2.x reads only `AGENTS.md`**, with no `CLAUDE.md` fallback. Keep project instructions in `AGENTS.md` and have `CLAUDE.md` point to it, so all three CLIs see the same rules.
- **You can’t attach to a session.** Watch it through `logs/<task-id>.log` (a curated transcript of prose, tool calls and edits) or the TUI Log tab. Server output lands in `<task-id>.server.out`, and on 2.x provider failures like rate limits go to `<task-id>.provider-errors.log`.
- **Downgrading from 2.x to 1.x breaks the shared database.** Both use `~/.local/share/opencode/opencode.db`, and a 1.x server refuses a database 2.x created, so move that file aside first.

Where it fits best: the cross-vendor review seat under worktree isolation (row 3 in Configure Loop), or sweep triage on a cheaper model. OpenCode’s multi-provider setup is also the natural route if you later experiment with local models, though Loop’s docs don’t cover that case.

## Pitfalls and verification checklist

Most first-run failures come from one of a handful of setup gaps, and nearly all of them show up in `bmad-loop validate` if you read its output carefully.

### Pitfalls

- **Unpinned versions.** Loop is pre-1.0 and changes CLI flags, policy keys and run state between releases. Pin a tag, read the changelog before upgrading, and upgrade in two steps: `uv tool upgrade bmad-loop --reinstall`, then `bmad-loop init --force-skills --cli claude --cli codex --cli opencode` in each project.
- **Accidentally installing v7.** `npx bmad-method` without `@6` now installs v7. It warns before touching a v6 project, but read that prompt rather than clicking through.
- **Skipped trust prompts.** A pending Claude or Codex dialog looks like a session timeout, not an error.
- **Policy names an unregistered CLI.** Every CLI in `[adapter*]` needs a matching `init --cli`.
- **Verify before scaffold.** Verify commands that don’t exist yet exit 127 and pause the run as an environment fault.
- **In-place failures.** With `isolation = "none"`, a failed attempt leaves its changes and the run pauses for you to roll back. `rollback_on_failure = true` automates that, but it deletes untracked files the run created. Always run in-place on a dedicated branch.
- **Hand-editing the board mid-run.** Loop is the only writer of `sprint-status.yaml` during a run; edit it only while no run is live.
- **Silent spend.** `max_tokens_per_story` is advisory and only notifies. Use `session_budget_mode = "enforce"` if you need a hard stop on runaway sessions.
- **Policy isn’t shared.** `policy.toml` is gitignored as per-machine. If your team needs a common baseline, commit a `policy.example.toml` and copy it on each machine.

### Verification checklist

- [ ] `node -v` is 22+, `git --version` is 2.34+, `tmux -V` is 3.2+, `uv --version` works
- [ ] Claude Code, Codex and OpenCode are installed and authenticated
- [ ] `bmad-loop --version` prints the tag you pinned
- [ ] BMad v6.12 is installed and `_bmad/` exists in the project
- [ ] PRD, architecture, epics and `sprint-status.yaml` are committed
- [ ] `bmad-loop init` ran with every CLI you’ll use
- [ ] Claude Code and Codex were each launched once in the project with hooks trusted
- [ ] `bmad-loop validate` passes and `bmad-loop probe-adapter codex` reports `trusted`
- [ ] Your `[verify]` commands pass locally on the current HEAD
- [ ] `bmad-loop run --dry-run` lists the stories you expect
- [ ] The first story ran attended and landed as one clean commit

## Sources

The Loop docs I could read were copies from October 2026, before BMad v7.0.0 shipped. Re-check the ticket-tree mode guide before choosing Track B, since its “experimental” label may have changed.

- [bmad-loop README](https://github.com/bmad-code-org/bmad-loop): requirements, quick start, profiles, story flow
- [bmad-loop setup guide](https://github.com/bmad-code-org/bmad-loop/blob/main/docs/setup-guide.md): install, per-CLI first-run notes, Codex hook trust under worktrees, OpenCode versions
- [bmad-loop configuration reference](https://github.com/bmad-code-org/bmad-loop/blob/main/docs/reference/configuration.md): every `policy.toml` key and default
- [bmad-loop ticket-tree mode guide](https://github.com/bmad-code-org/bmad-loop/blob/main/docs/tickets-guide.md): BMad v7 support and its experimental status
- [BMAD-METHOD README](https://github.com/bmad-code-org/BMAD-METHOD): v6.12 and v7 install routes, Node and uv requirements
- [BMad Method v7.0.0 release notes](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.0): v7 changes, `npx bmad-method@6` for v6.12, retired v6 planning skills
- BMad Code livestream transcript (Brian Madison with Paul, BMad Loop demo), attached to this conversation
