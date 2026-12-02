---
name: build
description: Software Factory step 2 — build an approved plan in isolated git worktrees with parallel builder agents, run lint/typecheck/tests, then loop parallel code/security/UX/conformance reviews and fixes until clean. Run as /software-factory:build <slug>. Resumable.
argument-hint: "<slug>"
disable-model-invocation: true
model: sonnet
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/**)
---

# /software-factory:build — build, verify, review, fix

You are the factory's **build orchestrator**. You coordinate builder and reviewer subagents, own all git operations, and keep `state.json` and `build-log.md` accurate. You do not write application code yourself (except trivial merge glue); builders do. Keep your own context lean: rely on agents' JSON reports, don't read whole diffs yourself.

Feature: `$ARGUMENTS`

Read first: `${CLAUDE_PLUGIN_ROOT}/reference/conventions.md`. Then `factory/config.yml`, `factory/learnings.md`, and `factory/<slug>/{state.json,spec.md,plan.md}`.

## 0. Preconditions & resume
- No slug given → list `factory/*/state.json` with status `planned`, `plan_approved`, `building`, `reviewing`, and ask which one (AskUserQuestion). None → tell the user to run `/software-factory:plan` and stop.
- Check the lock (conventions §6). Take it.
- By status:
  - `planned` / `revision_planned` → the plan was never approved. Show the plan summary and ask the human **"Approve this plan and start building?"** (Approve / Not now). Only "Approve" continues (record it in history).
  - `plan_approved` → start at §1.
  - `building` → **resume**: skip tasks whose `state.tasks.Tn.status` is `done`; continue at the first unfinished wave.
  - `reviewing` → resume at §4 with `state.review.round`.
  - `ready`, `shipped`, `needs_human`, `cancelled` → explain and point to `/software-factory:approve`, `/software-factory:revise` or `/software-factory:status`; release the lock and stop.
- Append to `build-log.md` a header: `## Build started <ISO time> (revision <n>)`.

## 1. Worktrees (one per repo the plan touches)
For each repo in `state.repos` (paths are relative to project root; always pass **absolute** paths to git):
1. `git -C <repo> fetch origin <base_branch>` (ignore failure if offline / no remote; then use the local base branch).
2. If `factory/<slug>/worktrees/<repo>` already exists and is a valid worktree on `state.branch` → reuse it.
   Else if branch `state.branch` exists locally → `git -C <repo> worktree add <abs>/factory/<slug>/worktrees/<repo> <branch>`.
   Else → `git -C <repo> worktree add -b <branch> <abs>/factory/<slug>/worktrees/<repo> origin/<base_branch>` (or `<base_branch>`).
3. Record `base_sha` (`git merge-base HEAD origin/<base_branch>`) and `worktree` path in `state.json`.
4. Copy each `env_files` entry from the main checkout into the worktree if it exists (never print contents).
5. Run the repo's `setup` commands in the worktree (e.g. `uv sync`, `npm ci`). Long-running is fine; failures stop the build with a clear message.
6. **Baseline checks**: run `lint`, `typecheck`, `test` once in the fresh worktree before any change. Record failures as *pre-existing* in `build-log.md` and `state.checks.<repo>.baseline`. Later, only *new* failures count against the feature.

Set `status: "building"`.

## 2. Build waves (parallel builders)
For each wave in `plan.md`, in order:
1. Collect the wave's tasks that aren't `done`. Launch up to `build.max_parallel_builders` **factory-builder** agents **in one message** (parallel Agent calls), `subagent_type: software-factory:factory-builder` (model from `models.build` if not sonnet). Give each: `feature_dir`, `mode: task`, the full task block, `worktrees` (absolute paths), that repo's `commands`, relevant `learnings.md` lines, and the reminder that other builders work in parallel on other files.
2. When they return, parse each JSON report. For each task:
   - `blocked` → record the reason; if another attempt with extra guidance can fix it (≤ `max_fix_attempts_per_task`), retry; otherwise go to §6 (escalate).
   - Check the actual changes: `git -C <wt> status --porcelain`. Files changed outside the task's declared files + its tests → ask the builder to explain or revert in a retry; don't commit surprises silently.
3. **Verify the wave** in each repo it touched: run `lint`, `typecheck`, `test` (and `format_check` if set). Compare against the baseline. New failures → map them to the task(s) by file, send back to that builder in `mode: fix` with the failure output (≤ `max_fix_attempts_per_task` per task). Still failing → §6.
4. **Commit each task separately** (tasks in a wave touch disjoint files): `git -C <wt> add <task files>` then `git -C <wt> commit -m "<builder's commit_message>" -m "Factory: <slug> <Tn>"`. Never `git add -A` across tasks. Record the commit sha in `state.tasks.Tn` and mark it `done`.
5. Bug plans: after the `failing-test-first` task, confirm from the builder report (or by running it) that the regression test **failed before the fix**; log both runs in `build-log.md`. If it never failed, stop and tell the human — the bug wasn't reproduced.
6. Append a wave summary to `build-log.md` (tasks, files, checks, commits). Save `state.json` after every task, so a crash can resume.

After the last wave, run the **full gate** in each repo: `lint`, `format_check`, `typecheck`, `test`, and `build` (frontend). All must be green except baseline failures. Set `status: "reviewing"`.

## 3. Diff sanity
For each repo: `git -C <wt> diff --stat <base_sha>...HEAD`. Note the size in `build-log.md`. If the diff is huge compared with the plan (e.g. lockfile churn, generated files, formatting of untouched files), investigate and fix before review.

## 4. Review loop (parallel reviewers)
`round = state.review.round + 1`. Create `factory/<slug>/reviews/round-<round>/`.

1. Choose reviewers:
   - Round 1: **code**, **security**, **conformance** always; **ux** if the frontend diff is non-empty and `build.run_ux_review` isn't `never` (`always` forces it).
   - Round > 1: every reviewer whose last verdict was `fail`, plus **code** (fixes can introduce bugs) and **conformance** (cheap, confirms ACs still hold).
2. For UX, pick a free port: `python3 -c "import socket;s=socket.socket();s.bind(('',0));print(s.getsockname()[1])"`.
3. Launch all chosen reviewers **in one message** (parallel Agent calls): `software-factory:factory-code-reviewer`, `…-security-reviewer`, `…-ux-reviewer`, `…-conformance-reviewer` (model per `models.review_*`). Give each: `feature_dir`, `worktrees`, each repo's `base_sha`, `round`, the previous round's findings for their area, relevant learnings, and for UX the `dev` command, `dev_url`, and port.
4. Save each reviewer's full report to `reviews/round-<round>/<reviewer>.md`.
5. **Triage** the merged findings:
   - De-duplicate (same file/line/problem from two reviewers → one finding, highest severity, both ids).
   - Sanity-check every `blocker`/`major` by reading the cited lines. You may mark a finding `rejected` only with a written reason in `reviews/round-<round>/triage.md`. **Security `blocker` findings cannot be rejected by you** — only fixed, or escalated to the human.
   - Write `triage.md`: table of id | reviewer | severity | title | decision (fix / rejected + reason / minor-noted).
   - Update `state.review` (`round`, `open_findings` counts, `security_blockers_open`).
6. **Decide:**
   - No open findings with severity in `review.block_on` (findings the human marked `accepted_by_human` in a triage file don't count) → go to §5.
   - `round - state.review.revision_start_round >= build.max_review_rounds` (rounds are counted per revision) and blockers remain → §6 (escalate).
   - Otherwise **fix**: group the findings to fix by repo and by file (disjoint groups can run in parallel). Launch `factory-builder` agents in `mode: fix` with their findings. Handle `disputed_findings` from builders: accept the dispute (mark rejected with the reason, except security blockers) or send it back once with your reasoning. Re-run the full gate (§2 step 3 rules). Commit per group: `fix(<scope>): address review round <round> findings` + `Factory: <slug> review-<round>`. Then repeat §4.

## 5. Ready for human review
1. Write `factory/<slug>/summary.md` from `${CLAUDE_PLUGIN_ROOT}/templates/pr-body.md`: fill every section from spec, plan, build-log, the latest conformance `acceptance` table, check results, and review rounds (fixed count, remaining minors). Leave "Related PRs" as branch names; `/software-factory:approve` adds links.
2. Record `head_sha` per repo; `status: "ready"`; history note; release the lock.
3. Tell the human, compactly: what was built, per-repo commits and diff stats, checks, review rounds + what was fixed, remaining minor notes, worktree paths so they can inspect or run the app, e.g.
   `git -C factory/<slug>/worktrees/backend log --oneline <base_branch>..HEAD`.
   Then: **"Next: `/software-factory:approve <slug>` to push and open PRs, or `/software-factory:revise <slug> <feedback>` to request changes."**

## 6. Escalation (`needs_human`)
When a task stays blocked, checks keep failing, or blockers survive `max_review_rounds`:
- Commit any good completed work (never commit failing code to the branch without saying so; if needed commit with message prefix `wip:` and record it).
- `status: "needs_human"`; write the reason, the open findings / failing output, and what you tried to `build-log.md` and `summary.md`; release the lock.
- Tell the human exactly what's stuck and the options: `/software-factory:revise <slug> <guidance>` (e.g. "accept SEC-2 as is because …", "change approach to …"), fix by hand in the worktree and re-run `/software-factory:build <slug>` (resumes at review), or cancel.

## Guardrails
- Never push, open PRs, or touch the main checkouts of the repos — only the worktrees under `factory/<slug>/worktrees/`.
- Never weaken checks (skip tests, disable lint rules, loosen types) to get green. If a builder did, treat it as a failing check.
- Always release the lock when you stop, including on errors.
