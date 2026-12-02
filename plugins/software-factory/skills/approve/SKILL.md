---
name: approve
description: Software Factory step 3 (human gate) — after a build is ready, ask which branch to merge into, sync with it, push the feature branch and open one PR per repo with the factory's PR description, cross-linked. Works with GitHub, GitLab, Gitea/Forgejo, Azure DevOps, Bitbucket and others. Run as /software-factory:approve <slug>.
argument-hint: "<slug>"
disable-model-invocation: true
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/**)
---

# /software-factory:approve — human approval, push, open PRs

The human typing this command is the approval. Still, pushing is outward-facing: confirm the target and the final action with them before anything leaves this machine.

Feature: `$ARGUMENTS`

Read first: `${CLAUDE_PLUGIN_ROOT}/reference/conventions.md`. Then `factory/config.yml` and `factory/<slug>/{state.json,summary.md}`.

## 0. Preconditions
- No slug → list features with status `ready` (and `needs_human`) and ask which one.
- Lock check (conventions §6); take the lock.
- `status` must be `ready`. If it's `needs_human`, show why and ask whether they want to ship anyway (**Ship anyway** / Cancel) — but **refuse** if `state.review.security_blockers_open > 0` and `review.security_blocker_blocks_ship` is true: say a security blocker must be fixed via `/software-factory:revise` first. Any other status → explain the right command and stop.
- Each repo worktree must be clean (`git status --porcelain` empty) and at `state.repos.<repo>.head_sha`. If someone edited by hand after the build, say so and ask: re-run `/software-factory:build <slug>` (re-review) or ship as is.

## 1. Show what will ship
Compact view: title, type, branch, per repo: commits (`git log --oneline <base_sha>..HEAD`), diff stat, checks, review rounds, remaining minor findings. Point to `factory/<slug>/summary.md` (the PR description).

## 2. Ask for the merge target (human decides)
For each repo touched, list remote branches (`git -C <wt> ls-remote --heads origin`) and ask in **one** AskUserQuestion call (one question per repo, max 4):
"Merge `<branch>` (<repo>) into which branch?" options: `<base_branch>` (Recommended), other likely targets that exist (`develop`, `dev`, `staging`, `release/*` latest), and "Other" for free text. Verify the chosen branch exists on the remote.

Then ask the final confirmation: **"Push `<branch>` and open <N> PR(s) into <targets>?"** — **Push & open PRs** / Open as draft / Cancel. Cancel → release lock, stop, nothing pushed.

## 3. Sync with the target
For each repo:
1. `git -C <wt> fetch origin <target>`.
2. If the branch **has never been pushed**: `git -C <wt> rebase origin/<target>`.
   If it **was already pushed** (re-approval after a revision): `git -C <wt> merge --no-edit origin/<target>` — never rewrite pushed history, never force-push.
3. Conflicts → `git rebase --abort` / `git merge --abort`, leave everything as it was, tell the human which files conflict and suggest `/software-factory:revise <slug> resolve conflicts with <target>`. Release the lock and stop.
4. If anything changed (new base), re-run the full gate (`lint`, `format_check`, `typecheck`, `test`, `build`) in that worktree. Failures → stop and report (same suggestion). Record the new `base_sha` / `head_sha`.

## 4. Push
`git -C <wt> push -u origin <branch>` per repo. On network errors retry up to 4 times with backoff (2s, 4s, 8s, 16s). Auth/permission errors → stop and show the error; don't retry.

## 5. Open the PRs
Title: `<type>(<scope>): <summary>` (conventions §4). Body: `summary.md`, with "Related PRs" filled after step 6. Write the body to a temp file in the feature folder (`factory/<slug>/pr-body.<repo>.md`) and pass it by file.

Resolve the host per repo: `repos.<repo>.host` if not `auto`, else from `git remote get-url origin`. Run commands **inside the worktree** so the CLI picks the right remote. If a PR/MR for this branch already exists, update its body instead of creating a new one.

| Host | Create | Existing? / update |
|---|---|---|
| GitHub | `gh pr create --base <target> --head <branch> --title "<t>" --body-file <f> [--draft] [--label <l>…] [--reviewer <u>…]` | `gh pr view <branch> --json url` / `gh pr edit <branch> --body-file <f>` |
| GitLab | `glab mr create --source-branch <branch> --target-branch <target> --title "<t>" --description "$(cat <f>)" --yes [--draft] [--label <l>]` | `glab mr view <branch>` / `glab mr update <branch> --description "$(cat <f>)"` |
| Gitea / Forgejo | `tea pr create --base <target> --head <branch> --title "<t>" --description "$(cat <f>)"` | `tea pr ls` |
| Azure DevOps | `az repos pr create --source-branch <branch> --target-branch <target> --title "<t>" --description "$(cat <f>)" [--draft]` | `az repos pr list --source-branch <branch>` |
| Bitbucket / other / CLI missing or not logged in | Don't fail: the branch is pushed. Print the "new PR" URL (Bitbucket: `https://bitbucket.org/<ws>/<repo>/pull-requests/new?source=<branch>&dest=<target>`; others: the host's compare page if known) and the title + body file path for the human to paste. | — |

Apply `pr.labels`, `pr.reviewers`, `pr.draft` (or the human's "draft" choice) where the CLI supports them; skip silently otherwise.

## 6. Cross-link related PRs
When more than one repo was shipped, update each PR's "Related PRs" section with the other PRs' URLs (edit command from the table). On hosts without a CLI, include the links in the text you print.

## 7. Record and learn
- `state.json`: per repo `target_branch`, `pr_url`, `head_sha`; `status: "shipped"`; history note with the PR URLs.
- Update `summary.md` with the PR links.
- **Learnings**: read this feature's `reviews/*/triage.md`. For findings that reveal a *reusable* lesson about this project (a pattern the builder got wrong, a convention a reviewer had to enforce, an endpoint missing an auth check), append 1–5 short lines to `factory/learnings.md` in the documented format. Skip one-off issues. Don't duplicate existing lessons.

## 8. Clean up (ask)
Ask: **"Remove the local worktrees for <slug>?"** — **Keep until merged** (Recommended) / Remove now. Remove = `git -C <repo> worktree remove <abs worktree path>` per repo (the branch stays, local and remote). Never delete branches.

Release the lock. Final message: PR links per repo, target branches, and anything that needs a human action (manual PR creation, reviewers to assign).
