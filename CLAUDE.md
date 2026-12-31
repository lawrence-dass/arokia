# CLAUDE.md

Guidance for Claude Code in this repository. The binding rules live in `AGENTS.md`, which is shared
by every agent (Claude Code, Codex, OpenCode, BMad Loop sessions). Read it first:

@AGENTS.md

## Claude-specific notes

- **Source of truth for v2:** `docs/v2/arokia-v2-brief_v1.md`. It overrides v1 docs, including
  `_bmad-output/`, the v1 PRD and v1 rules such as "No accounts" and Story 5-3.
- **Git:** never add `Co-Authored-By`, "Generated with Claude Code" or any AI attribution to
  commits or PR bodies. Never commit to `main`.

## Working style and context hygiene

Keep the working context lean — it fills fast and forces lossy summarization.

- **Targeted reads.** Read only the section you need (offset/limit, or `grep` for it). Never dump
  whole large files. Don't re-read files already in context.
- **Subagents for fan-out.** Use subagents for multi-file investigation so their reads stay out of
  the main thread; only the conclusion returns.
- **Pipe command output** through `tail`/`grep`/`head`; never print full logs or large query dumps.
- **Compact at milestones.** When an epic PR merges and context is heavy, start a fresh session
  rather than pushing one session huge.

When proposing options, end with a recommendation grounded in production best practice
(maintainability, security, standard patterns): a slight honest steer, not a survey.
