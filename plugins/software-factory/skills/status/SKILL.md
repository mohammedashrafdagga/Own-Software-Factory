---
name: status
description: Show the Software Factory board — every feature/bug in factory/, its status, progress, review state, locks and PR links — or details for one feature. Also cancels a feature or cleans up worktrees of merged features. Use for /software-factory:status, or when the user asks what the factory is working on.
argument-hint: "[slug] [cancel|cleanup]"
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/**)
---

# /software-factory:status — the factory board

Arguments: `$ARGUMENTS` (empty → whole board; `<slug>` → details; `<slug> cancel`; `cleanup`).

Read `${CLAUDE_PLUGIN_ROOT}/reference/conventions.md` for the status meanings. If `factory/` doesn't exist, say the factory isn't set up here and suggest `/software-factory:init`.

## Board (no arguments)
Read every `factory/*/state.json`. Print one table, most recently updated first:

| Slug | Type | Status | Progress | Review | Lock | PRs | Next step |
|---|---|---|---|---|---|---|---|

- Progress: `done/total` tasks (incl. revision tasks).
- Review: `round N · B blockers / M majors / m minors open` (or `—`).
- Lock: `—`, or `<skill> since <time>` (mark **stale** if older than 2 hours).
- Next step: the command the human should run, from the state machine (`planned` → `/software-factory:build <slug>` (asks approval), `plan_approved` → `/software-factory:build <slug>`, `ready` → `/software-factory:approve <slug>` or `/software-factory:revise …`, `needs_human` → read the reason, then `/software-factory:revise …`, `shipped` → wait for merge / `/software-factory:revise` for PR feedback).

Below the table, one line per `needs_human` feature with its reason.

## Details (`<slug>`)
Status history, ACs with their latest conformance status, tasks table (id, repo, wave, status, commit), review rounds with counts, check results, worktree paths, branch, PR URLs, and the last 15 lines of `build-log.md`.

## `<slug> cancel`
Confirm with AskUserQuestion (Cancel feature / Keep). On confirm: `status: "cancelled"` with history note; then ask whether to remove its worktrees (`git -C <repo> worktree remove <path>`). Never delete branches or close PRs — tell the human to close any open PR themselves.

## `cleanup`
For `shipped` and `cancelled` features that still have worktrees: check whether each PR is merged when a CLI is available (`gh pr view <url> --json state`, `glab mr view …`). List them and ask which worktrees to remove (multi-select). Remove only the selected ones. Never delete branches or feature folders.

This skill only reads, except for `cancel` and `cleanup`, which change things only after the human confirms.
