# walgit-skills

Agent skills for [**walgit**](https://github.com/Neo-Gar/walgit) — decentralized
Git on Sui + Walrus with an optional **repository memory** (MemWal reasoning
traces).

Two composable skills for AI coding agents (Claude Code, Cursor, Windsurf, …):

- **`walgit`** — use walgit as a drop-in replacement for git: create, clone,
  push, manage access, forks, and PRs on a decentralized backend.
- **`repo-memory`** — the upgrade on top: recall *why* past changes were made
  before building, and record a concise decision when finishing. Use it when a
  repo has walgit traces enabled.

Install one or both. `repo-memory` builds on `walgit`.

## Install

```bash
bunx skills add Neo-Gar/walgit-skills
# or: npx skills add Neo-Gar/walgit-skills
# or: pnpm dlx skills add Neo-Gar/walgit-skills
```

This installs the skills into your agent's skills directory (e.g.
`.claude/skills/`). Restart your agent session afterwards so it picks them up.

## Skills

| Skill | What it does |
|---|---|
| [`walgit`](skills/walgit/SKILL.md) | walgit as a drop-in git replacement: create / clone / push / access / forks / PRs on a decentralized backend. |
| [`repo-memory`](skills/repo-memory/SKILL.md) | The memory upgrade: `walgit trace recall` before building and `walgit trace set --decision` when finishing. Builds on `walgit`. |

Running `bunx skills add Neo-Gar/walgit-skills` lets you pick (multi-select) which
skills to install, or target one directly:

```bash
bunx skills add Neo-Gar/walgit-skills --skill '*'           # both skills
bunx skills add Neo-Gar/walgit-skills --skill walgit        # just the git replacement
bunx skills add Neo-Gar/walgit-skills@repo-memory           # just the memory layer
```

## What is the repository memory?

walgit stores short **reasoning traces** alongside commits — the task, the
decision made, and alternatives rejected — encrypted in MemWal and retrieved by
semantic search. The unit of memory is an agent **session**, not a single
commit, and read-only sessions are never stored, so the memory stays small and
signal-rich.

The two habits the `walgit` skill instills:

1. **`walgit trace recall "<problem>"`** before a non-trivial change — find how
   this codebase solved it before, and *why*.
2. **`walgit trace set --decision "<what & why>"`** when finishing — leave a
   note your future self (or the next agent) will thank you for.

## Links

- walgit CLI & contracts: <https://github.com/Neo-Gar/walgit>
- Install walgit: `curl -sSfL https://raw.githubusercontent.com/Neo-Gar/walgit/main/install.sh | sh`

## License

Apache-2.0 — see [LICENSE](LICENSE).
