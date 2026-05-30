---
name: walgit
description: >-
  Use walgit — decentralized Git on Sui + Walrus — and its repository memory
  (MemWal reasoning traces). TRIGGER when: the user mentions walgit, MemWal,
  reasoning traces, or "repository memory"; a repo has a `.git/walgit/`
  directory, a `walgit://` remote, or a Sui object id for code; the user wants
  to create/clone/manage a decentralized repo without GitHub; you are about to
  start a non-trivial change and want to know how this codebase solved
  something before; or a `walgit trace` Stop hook asks you to record a decision.
  SKIP for ordinary GitHub/GitLab repos with no walgit setup.
license: Apache-2.0
metadata:
  author: Neo-Gar
  version: "1.0.0"
  homepage: https://github.com/Neo-Gar/walgit
---

# walgit & repository memory

`walgit` is decentralized Git: repositories live on **Sui** (metadata, ownership,
access control, PRs) and **Walrus** (commit/blob storage), addressed by a
`walgit://<owner>/<repo>` URL. It wraps the real `git` binary, so `git add`,
`git commit`, `git push`, `git clone` all work unchanged — a `git-remote-walgit`
helper transparently handles the `walgit://` scheme.

On top of git, walgit keeps a **repository memory**: short reasoning traces
describing *what past agents changed and why*, stored encrypted in MemWal and
retrieved by semantic search. Lead with it — it surfaces rationale, not just diffs.

> The two habits that make you effective here: **`walgit trace recall` before you
> build**, and **write a real `--decision` when asked at the end**. Everything
> else is ordinary git.

---

## 1. Is walgit even set up?

Quick checks before using walgit commands:

```bash
walgit --version                 # CLI installed?
git remote -v                    # any walgit://… remote?
ls .git/walgit/ 2>/dev/null      # trace memory enabled in this repo?
```

If `walgit` isn't installed, the user installs it once:

```bash
curl -sSfL https://raw.githubusercontent.com/Neo-Gar/walgit/main/install.sh | sh
```

(That fetches the `walgit`, `git-remote-walgit`, `walgit-mcp` binaries, checks
for `git`, installs `betterleaks` for secret scanning, and sets up Sui/Walrus.)
Do **not** run the installer yourself unless asked — it changes the user's system.

---

## 2. Recall before you build  ⭐

Before any non-trivial change, ask the memory how this repo handled the area
you're about to touch. This is the single highest-value action in this skill.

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

## 3. How traces get recorded (mostly automatic)

If this repo has trace hooks installed (`.git/walgit/enabled` exists), you do
**not** manually start or log anything — hooks capture the session for you:

- session start opens a pending trace; the first user prompt seeds the `task`;
- each tool call is appended automatically;
- the `post-commit` hook records each commit's SHA into the session.

The unit of memory is the **session**, not the commit: one compact entry per
session, even across several commits. Read-only sessions (no edits, no commits)
are discarded — just looking around never pollutes the memory. You never run
`walgit trace snapshot` or `upload` by hand; the git hook and `git push` do that.

---

## 4. When asked to summarize — write a real "why"  ⭐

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

## 5. Create, clone & manage a repo

Creating and cloning are the two flows people get wrong because clone is **plain
git**, not a walgit subcommand.

```bash
# Create a repo — registers it on Sui and wires up the `origin` remote
walgit init my-project            # or: walgit init . --here  (in current dir)
walgit init secret --private      # private repos add Seal encryption automatically
cd my-project

# Work with ordinary git
echo "# my-project" > README.md
git add README.md && git commit -m "init"

# Push — git-remote-walgit packs objects to Walrus and records the commit on Sui
git push -u origin main

# Clone from anywhere (NOTE: real `git clone`, NOT `walgit clone`)
git clone walgit://<owner-address>/my-project
```

Access control, forks and PRs (all backed by single Sui transactions):

```bash
walgit access grant read  0x<collaborator-address>      # or: grant write …
walgit access grant write 0x<addr> --memwal-pubkey <hex># also lets them write traces
walgit access list

walgit fork walgit://<owner>/<repo>
walgit pr create                                        # interactive; auto-detects branches
walgit pr list [--mine]
walgit pr show|diff|approve|merge|close <id>
```

---

## 6. Command reference

| Goal | Command |
|---|---|
| Create a repo | `walgit init <name>` (`--here`, `--private`, `--epochs N`) |
| Clone a repo | `git clone walgit://<owner>/<repo>` |
| Push / pull | `git push` / `git pull` (ordinary git) |
| History with trace summaries | `walgit log --traces` |
| Show one commit's trace | `walgit show <sha> --trace` |
| **Search the memory** | `walgit trace recall "<query>" [--threshold 0.3] [--limit N]` |
| **Record a decision** | `walgit trace set --decision "…" [--alternative "…"]` |
| Inspect the in-progress trace | `walgit trace status` |
| Discard the in-progress trace | `walgit trace abort` |
| Diff two commits' traces | `walgit trace diff <sha_a> <sha_b>` |
| Install/remove trace hooks | `walgit trace install` / `walgit trace uninstall` |
| Repo status | `walgit status` |
| Access control | `walgit access list\|grant\|revoke` |
| Forks & PRs | `walgit fork`, `walgit pr create\|list\|show\|diff\|approve\|merge\|close` |
| MemWal account/keys | `walgit memwal init\|status\|list\|add-delegate\|remove-delegate` |
| Maintenance | `walgit gc [--keep N]`, `walgit cache list\|clean`, `walgit config [--show]` |

---

## 7. Gotchas

- **Clone is `git clone walgit://…`** — there is no `walgit clone` subcommand.
- **Secrets:** traces and pushes are scanned (betterleaks). A flagged trace is
  dropped, not stored; never put credentials in `--decision`.
- **Recall returns nothing:** the namespace may still be indexing right after a
  push, or MemWal isn't configured — recall then falls back to local keyword
  search across `.git/walgit/traces/`.
- **Hooks need a session restart:** agents read their hook settings only at
  session start, so traces begin on the next session after `walgit trace install`.
- **You don't push traces manually** — `git push` ships them. Your job is just
  `recall` at the start and `set --decision` when asked.
