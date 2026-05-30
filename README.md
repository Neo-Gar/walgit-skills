# walgit-skills

Agent skills for [**walgit**](https://github.com/Neo-Gar/walgit) — decentralized
Git on Sui + Walrus with a built-in **repository memory** (MemWal reasoning
traces).

These skills teach AI coding agents (Claude Code, Cursor, Windsurf, …) what
walgit is, how to create and manage decentralized repositories, and — most
importantly — how to **use the repository memory**: recall *why* past changes
were made before building, and record a concise decision when finishing.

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
| [`walgit`](skills/walgit/SKILL.md) | Use walgit and its repository memory: recall before building, record a real "why" when asked, plus everyday create/clone/push/access/PR commands. |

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
