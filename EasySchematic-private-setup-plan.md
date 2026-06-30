# Plan: Private dev repo for EasySchematic + public fork as publishing window

> Run these steps **locally** on your own machine (where your GitHub credentials and the
> code live). The cloud session can't do it — its GitHub access is scoped to a different
> repo and repo creation returned `403 Resource not accessible by integration`.

## Context

`Drummerms/EasySchematic` is currently a **public fork** of `duremovich/EasySchematic`
(AGPL-3.0). The goal: keep day-to-day work in a **private** repo while still being able to
(a) pull updates from upstream and (b) contribute changes back via pull requests.

A GitHub fork can't be flipped to private, and PRs to upstream can only originate from a
repo in upstream's fork network — so the solution is a **three-remote topology**:

- **Private repo** (`Drummerms/EasySchematic-private`) — daily work, full history, private.
- **Upstream** (`duremovich/EasySchematic`) — read-only source for syncing.
- **Public fork** (`Drummerms/EasySchematic`, kept) — thin "publishing window"; push only
  PR branches here when contributing back.

## Target remote topology (in your working clone)

| Remote     | URL                                                        | Purpose                        |
|------------|-----------------------------------------------------------|--------------------------------|
| `origin`   | `https://github.com/Drummerms/EasySchematic-private.git`  | Private daily work (push/pull) |
| `upstream` | `https://github.com/duremovich/EasySchematic.git`         | Pull updates (fetch only)      |
| `fork`     | `https://github.com/Drummerms/EasySchematic.git`          | Push PR branches only          |

## Steps (copy/paste)

```bash
# 1. Create the empty private repo (requires the GitHub CLI, authenticated: `gh auth login`)
gh repo create Drummerms/EasySchematic-private --private \
  --description "Private development copy of EasySchematic (fork of duremovich/EasySchematic, AGPL-3.0)"
#    (No --clone / no auto-init, so history pushes cleanly. Or create it via the GitHub web UI.)

# 2. Mirror-clone your public fork (captures ALL branches + tags + history)
git clone --mirror https://github.com/Drummerms/EasySchematic.git esp-mirror

# 3. Seed the private repo with the full history
cd esp-mirror
git push --mirror https://github.com/Drummerms/EasySchematic-private.git
cd ..

# 4. Make your real working clone with all three remotes
git clone https://github.com/Drummerms/EasySchematic-private.git EasySchematic
cd EasySchematic
git remote add upstream https://github.com/duremovich/EasySchematic.git
git remote add fork     https://github.com/Drummerms/EasySchematic.git
git remote -v   # confirm: origin (private), upstream, fork

# (optional) clean up the mirror
cd .. && rm -rf esp-mirror
```

## Day-to-day workflow

```bash
# Daily work -> private repo
git add -A && git commit -m "..." && git push origin <branch>

# Sync with upstream (upstream's default branch is `master`)
git fetch upstream
git rebase upstream/master      # or: git merge upstream/master

# Contribute back: push only the PR branch to the public fork...
git push fork my-feature
# ...then open the PR on GitHub: Drummerms/EasySchematic -> duremovich/EasySchematic
```

## Verification

```bash
git remote -v                                    # all three remotes present

# Confirm the private repo is actually private (unauthenticated -> 404)
curl -s -o /dev/null -w "%{http_code}\n" https://api.github.com/repos/Drummerms/EasySchematic-private

git fetch upstream && git log upstream/master -1 # upstream syncing works

git push fork HEAD:refs/heads/test-publish --dry-run   # publishing window works (dry run)
```

## Caveats (important)

- **AGPL-3.0 still applies.** Going private does not remove license obligations on any code
  derived from upstream — it only limits casual access. Distribution still triggers AGPL terms.
- **Already-public history stays public.** The existing public fork already exposes your
  prior commits; privacy applies to *future* work pushed only to `origin`. The public fork
  is kept intentionally as the publishing window, so its current contents remain visible.
- **Fork-network leakage.** Keep the publishing window lean — push only deliberate PR
  branches to `fork`. Anything pushed there (now or historically) is reachable via GitHub's
  fork network.
