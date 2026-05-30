---
name: walgit
description: >-
  Use walgit — decentralized Git on Sui + Walrus — as a drop-in replacement for
  git. TRIGGER when: the user mentions walgit; a repo has a `walgit://` remote or
  a `.git/walgit/` directory; the user wants to create, clone, push, or manage a
  decentralized repository (ownership, access control, forks, PRs) without
  GitHub; or a Sui object id is used to address code. SKIP for ordinary
  GitHub/GitLab repos with no walgit setup. For the reasoning-trace "repository
  memory" layer, see the companion `repo-memory` skill.
license: Apache-2.0
metadata:
  author: Neo-Gar
  version: "1.0.0"
  homepage: https://github.com/Neo-Gar/walgit
---

# walgit — decentralized Git

`walgit` is decentralized Git: repositories live on **Sui** (metadata, ownership,
access control, PRs) and **Walrus** (commit/blob storage), addressed by a
`walgit://<owner>/<repo>` URL. It **wraps the real `git` binary**, so `git add`,
`git commit`, `git push`, `git clone`, `git pull` all work unchanged — a
`git-remote-walgit` helper transparently handles the `walgit://` scheme.

Treat walgit as git with a decentralized backend. You keep your normal git
workflow; only repo creation, cloning, and on-chain operations (access, forks,
PRs) use the `walgit` CLI.

> **Want the agent to learn _why_ past changes were made, and to leave notes for
> future agents?** That's the separate **`repo-memory`** skill — install it on
> top of this one.

---

## 1. Is walgit set up?

```bash
walgit --version            # CLI installed?
git remote -v               # any walgit://… remote?
```

If `walgit` isn't installed, the user installs it once (don't run this yourself
unless asked — it changes their system):

```bash
curl -sSfL https://raw.githubusercontent.com/Neo-Gar/walgit/main/install.sh | sh
```

The installer fetches the `walgit`, `git-remote-walgit`, `walgit-mcp` binaries,
checks for `git`, and sets up Sui/Walrus.

---

## 2. Create, clone & push

The one thing people get wrong: **clone is plain `git clone`, not a walgit
subcommand.**

```bash
# Create a repo — registers it on Sui and wires up the `origin` remote
walgit init my-project            # or: walgit init . --here   (current dir)
walgit init secret --private      # private repos add Seal encryption automatically
cd my-project

# Work with ordinary git
echo "# my-project" > README.md
git add README.md && git commit -m "init"

# Push — git-remote-walgit packs objects to Walrus, records the commit on Sui
git push -u origin main

# Clone from anywhere (real `git clone`, NOT `walgit clone`)
git clone walgit://<owner-address>/my-project

# Pull / push thereafter: ordinary git
git pull
git push
```

---

## 3. Access control, forks & PRs

All backed by single Sui transactions:

```bash
walgit access grant read  0x<collaborator-address>       # or: grant write …
walgit access grant write 0x<addr> --memwal-pubkey <hex> # also lets them write traces
walgit access revoke read 0x<addr>
walgit access list

walgit fork walgit://<owner>/<repo>
walgit pr create                                         # interactive; auto-detects branches
walgit pr list [--mine]
walgit pr show|diff|approve|merge|close <id>
```

---

## 4. Command reference

| Goal | Command |
|---|---|
| Create a repo | `walgit init <name>` (`--here`, `--private`, `--epochs N`) |
| Clone a repo | `git clone walgit://<owner>/<repo>` |
| Push / pull | `git push` / `git pull` (ordinary git) |
| Repo status | `walgit status` |
| History | `walgit log` (add `--traces` if repo-memory is in use) |
| Show a commit | `walgit show <sha>` |
| Access control | `walgit access list\|grant\|revoke` |
| Forks & PRs | `walgit fork`, `walgit pr create\|list\|show\|diff\|approve\|merge\|close` |
| Maintenance | `walgit gc [--keep N]`, `walgit cache list\|clean`, `walgit config [--show]` |

---

## 5. Gotchas

- **Clone is `git clone walgit://…`** — there is no `walgit clone` subcommand.
- **Push/pull are ordinary git** once the `walgit://` remote exists.
- **Addresses are Sui object ids / owner addresses** (`0x…`), not usernames.
- **Pushes are scanned for secrets** (betterleaks) before upload; a flagged push
  is blocked. Don't commit credentials.
- **Private repos** are Seal-encrypted; readers need `walgit access grant read`.
