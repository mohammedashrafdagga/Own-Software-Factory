---
name: revise
description: Software Factory feedback loop — turn human feedback on a built feature (or on its open PR, or an escalation) into a revision of the spec/plan with new tasks, get it approved, and hand back to /software-factory:build. Run as /software-factory:revise <slug> <feedback>.
argument-hint: "<slug> <feedback>"
disable-model-invocation: true
model: opus
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/**)
---

# /software-factory:revise — feed human feedback back into the factory

Input: `$ARGUMENTS` — the first word is the slug, the rest is the feedback. If the slug is missing or unknown, list features with status `ready`, `needs_human` or `shipped` and ask which one; if the feedback is empty, ask for it.

Read first: `${CLAUDE_PLUGIN_ROOT}/reference/conventions.md`, then `factory/config.yml`, `factory/learnings.md`, and `factory/<slug>/{state.json,spec.md,plan.md,summary.md}` plus the latest `reviews/round-*/triage.md`.

## 0. Preconditions
- Accepted statuses: `ready`, `needs_human`, `shipped` (PR open — e.g. feedback from PR review comments). Others → explain and stop.
- Lock check; take the lock.
- If the feedback references PR comments ("address the PR comments"), fetch them when a CLI is available (`gh pr view <branch> --comments`, `glab mr view <branch> --comments`) and treat them as part of the feedback.

## 1. Understand the feedback
Classify each point:
- **Change request** — new/different behaviour, bug in the build, UX change → becomes tasks.
- **Finding decision** — "accept SEC-2 because …", "CODE-4 is wrong" → recorded in `reviews/round-<latest>/triage.md` as `accepted_by_human` / `rejected_by_human` with the human's reason. This is the **only** way a security blocker can be closed without a fix. Update `state.review` counts.
- **Conflict resolution** — "resolve conflicts with <target>" → a task to merge `origin/<target>` into the branch and fix conflicts.
- **Scope change** — if it changes what the feature *is*, update `spec.md` (ACs, out of scope) and mark the changes `(rev <n>)`.

If anything is ambiguous, ask 1–3 clarifying questions (AskUserQuestion). Explore code only as needed (Explore agents, in the worktrees under `factory/<slug>/worktrees/` if they exist, else the main checkouts).

## 2. Write the revision
- `revision = state.revision + 1`.
- Append to `plan.md`:
  ```
  ## Revision <n> — <date>
  Feedback: > <verbatim feedback>
  ### Waves
  ### Tasks
  #### R<n>-T1 — …   (same task format as the main plan: Repo, Depends on, Files, Do, Tests, Verify, Covers, Flags)
  ```
  Same rules as `/software-factory:plan`: small tasks, tests for new code included, disjoint files within a wave.
- Update `spec.md` if behaviour changes (new/changed ACs keep their ids; new ones get the next number).
- `state.json`: add the new tasks as `pending`; `revision: <n>`; `review.revision_start_round = review.round`; `status: "revision_planned"`; history entry.
- Only finding decisions and no code change needed? Then skip tasks: set `status: "ready"` if no blocking findings remain (else keep `needs_human`), update `summary.md`'s review section, release the lock, tell the user to run `/software-factory:approve <slug>`. Done.

## 3. Human gate — approve the revision
Show the revision summary (what changes, tasks, spec changes) and ask: **"Approve revision <n> for <slug>?"** — Approve / Request changes / Decide later.
- Approve → `status: "plan_approved"`, release lock, tell the user: "Next: `/software-factory:build <slug>` — it reuses the existing worktrees and branch, builds only the revision tasks, then re-runs the review loop. If the PR is already open, `/software-factory:approve <slug>` afterwards pushes the new commits to it."
- Request changes → update and ask again.
- Decide later → keep `revision_planned`, release the lock.
