---
name: repo-memory
description: >-
  Use walgit's repository memory — MemWal reasoning traces that record what past
  agents changed and WHY, retrievable by semantic search. TRIGGER when: a repo
  has a `.git/walgit/` directory (especially `.git/walgit/enabled`); the user
  mentions MemWal, reasoning traces, or "repository memory"; you are about to
  start a non-trivial change and want to know how this codebase solved something
  before; or a `walgit trace` Stop hook asks you to record a decision. Builds on
  the `walgit` skill (decentralized git). SKIP for repos with no walgit/trace
  setup.
license: Apache-2.0
metadata:
  author: Neo-Gar
  version: "1.0.0"
  homepage: https://github.com/Neo-Gar/walgit
  requires: walgit
---

# repository memory (walgit traces)

This skill is the **memory upgrade** on top of the `walgit` skill. walgit keeps a
**repository memory**: short reasoning traces describing *what past agents changed
and why*, stored encrypted in MemWal and retrieved by semantic search. Use it to
avoid relearning decisions the hard way — and to leave a trail the next agent can
follow.

Two habits make you effective here:

1. **`walgit trace recall "<problem>"`** before a non-trivial change.
2. **`walgit trace set --decision "<what & why>"`** when finishing (you'll be
   prompted automatically if hooks are installed).

Everything else about walgit (create/clone/push/access/PRs) is in the `walgit`
skill — this one is only the memory layer.

---

## 0. Is the memory active here?

```bash
ls .git/walgit/enabled 2>/dev/null   # trace hooks installed & opted in?
walgit trace status                  # what's in the in-progress trace, if any
```

If `.git/walgit/` doesn't exist, traces aren't set up. The user can enable them:

```bash
walgit trace install                 # wires up git + agent hooks for this repo
```

(After install, hooks take effect on the **next** agent session — agents read
hook settings only at session start.)

---

## 1. Recall before you build  ⭐

Before any non-trivial change, ask the memory how this repo handled the area
you're about to touch. Highest-value action in this skill.

```bash
walgit trace recall "how is auth / rate-limiting / caching handled here"
```

- Phrase the query as the **problem**, in natural language — recall is semantic,
  not keyword. "why was the retry logic removed" works.
- Each hit shows the commit SHA, task, files, and the prior agent's `decision`
  (plus rejected `alternatives`). Read these before choosing an approach. If a
  past decision conflicts with your plan, reconcile it or state why you diverge.
- `--threshold 0.3` broadens results when you get nothing; `--limit N` caps count.
- No hits ≠ nothing happened — memory only covers sessions recorded after trace
  hooks were installed. Fall back to `walgit log --traces` and `git log`.

---

## 2. How traces get recorded (automatic)

When hooks are installed you do **not** manually start or log anything:

- session start opens a pending trace; the first user prompt seeds the `task`;
- each tool call is appended automatically;
- the `post-commit` hook records each commit's SHA into the session.

The unit of memory is the **session**, not the commit: one compact entry per
session, even across several commits. Read-only sessions (no edits, no commits)
are discarded — just looking around never pollutes the memory. You never run
`walgit trace snapshot` or `upload` by hand; the git hook and `git push` do that.

---

## 3. When asked to summarize — write a real "why"  ⭐

When your turn ends after you made commits, the Stop hook blocks **once** and
asks you to record a decision. Respond by running:

```bash
walgit trace set \
  --decision "<what changed and WHY, 2-3 sentences — intent, not steps>" \
  --alternative "<an option you rejected and why>"   # optional, repeatable
```

Then finish. This `decision` is what a future agent reads first.

- Explain **why**, not a replay of your steps — the tools are already recorded.
- Keep it under ~300 characters; it is capped server-side. Be concise.
- Add `--alternative` only for real forks ("considered X, rejected because Y").
- Never paste secrets — traces are scanned and a flagged one is dropped, not stored.

| ❌ Weak (just outcome) | ✅ Strong (intent + why) |
|---|---|
| "Edited client.rs and added a test." | "Added a token-bucket limiter in `Client::try_acquire` so callers get backpressure instead of unbounded requests; chose an in-struct counter over a refill thread to keep the client dependency-free." |
| "Fixed the bug." | "Expired tokens were accepted at the boundary (off-by-one in the expiry check); tightened to `<` and added a regression test." |

If you genuinely made no decision worth keeping (pure mechanical edit), one
honest sentence still beats an empty memory.

---

## 4. Memory command reference

| Goal | Command |
|---|---|
| **Search the memory** | `walgit trace recall "<query>" [--threshold 0.3] [--limit N]` |
| **Record a decision** | `walgit trace set --decision "…" [--alternative "…"]` |
| History with trace summaries | `walgit log --traces` |
| Show one commit's trace | `walgit show <sha> --trace` |
| Inspect the in-progress trace | `walgit trace status` |
| Discard the in-progress trace | `walgit trace abort` |
| Diff two commits' traces | `walgit trace diff <sha_a> <sha_b>` |
| Install / remove trace hooks | `walgit trace install` / `walgit trace uninstall` |
| MemWal account & delegate keys | `walgit memwal init\|status\|list\|add-delegate\|remove-delegate` |

---

## 5. Gotchas

- **Recall returns nothing:** the namespace may still be indexing right after a
  push, or MemWal isn't configured — recall then falls back to local keyword
  search across `.git/walgit/traces/`.
- **Hooks need a session restart:** traces begin on the next session after
  `walgit trace install`.
- **You don't push traces manually** — `git push` ships them. Your job is just
  `recall` at the start and `set --decision` when asked.
- **Secrets:** a trace containing a detected secret is dropped, not stored.
  Never put credentials in `--decision`.
