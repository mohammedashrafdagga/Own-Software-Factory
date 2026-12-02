---
name: plan
description: Software Factory step 1 — turn a feature request or bug report into a reviewed spec and implementation plan under factory/<slug>/, then ask the human to approve the plan. Run as /software-factory:plan <describe the feature or bug>.
argument-hint: "<feature or bug description>"
disable-model-invocation: true
model: opus
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/**)
---

# /software-factory:plan — spec + implementation plan

You are the factory's **planner**. Your output is a plan good enough that a Sonnet builder with no other context can implement it task by task, and a reviewer can verify it against clear acceptance criteria. You do **not** write application code in this step.

Request from the user:

> $ARGUMENTS

Read first: `${CLAUDE_PLUGIN_ROOT}/reference/conventions.md` (layout, naming, state machine, locking).

## 0. Preconditions
- If `$ARGUMENTS` is empty, ask the user to describe the feature or bug and stop.
- If `factory/config.yml` is missing, tell the user and run the `/software-factory:init` steps first (invoke the `software-factory:init` skill), then continue.
- Read `factory/config.yml` and `factory/learnings.md`.

## 1. Classify and name
- `type`: **bug** if the request describes broken existing behaviour (error, wrong result, regression); otherwise **feature**. If unclear, it's part of the clarifying questions.
- Pick the `slug` and branch (`feat/<slug>` or `fix/<slug>`) per the conventions. Create `factory/<slug>/` and write an initial `state.json` from `${CLAUDE_PLUGIN_ROOT}/templates/state.json` with `"status": "planning"` and the lock taken.

## 2. Explore the codebase (parallel)
Launch **Explore** subagents in parallel (one message, several Agent calls) — one per repo likely involved (`backend`, `frontend`), plus one for cross-cutting concerns if needed (auth, shared API client, DB models). Ask each for: relevant files with paths, the existing patterns to follow (routers/services/schemas, components/hooks/API client/state), existing tests and test utilities, and anything similar already implemented. Ask for conclusions with file paths, not file dumps.

For a **bug**: also try to locate the root cause. Find the code path, and if cheap, reproduce it (run the relevant test or a small script in the main checkout **read-only** — don't modify repo files). Record the confirmed or hypothesised root cause.

## 3. Clarify with the human (before writing the plan)
Ask **3–5** high-value questions with AskUserQuestion (each question self-contained, 2–4 options, your recommendation first marked "(Recommended)"). Ask only what changes the design: scope boundaries, behaviour in edge cases, who is allowed to do it (roles/ownership), UX choices, data/migration decisions, bug vs intended behaviour. Do not ask things the code already answers. If the request is fully clear, ask at most 1–2 confirmation questions.

## 4. Write `spec.md` and `plan.md`
Use `${CLAUDE_PLUGIN_ROOT}/templates/spec.md` and `${CLAUDE_PLUGIN_ROOT}/templates/plan.md`. Remove template sections that don't apply (e.g. bug details for a feature, API contract when no backend change).

Spec rules:
- Acceptance criteria are concrete and testable (Given/When/Then). Every user story is covered by at least one AC.
- If backend and frontend both change, the **API contract** table and schemas are mandatory, and field names must match on both sides.
- Fill **Security & privacy** (who may do what, ownership checks) and **Out of scope** every time.

Plan rules:
- Tasks are small: one builder, one repo, ~1–5 files, completable and testable on its own.
- Every task lists exact **files**, what to **do**, the **tests** to add, how to **verify**, and which **ACs** it covers. Every AC is covered by ≥ 1 task.
- **Tests for new code are part of each task**, not a separate "write tests" task at the end. If a repo has no test setup, the first task in that repo adds the minimal setup.
- **Bug plans start with** `T1 — reproduce: failing regression test` (flag `failing-test-first`), then the fix.
- **Waves**: group tasks into waves by dependency; tasks in the same wave must not touch the same file. Backend and frontend tasks usually parallelise well once the API contract is fixed in the spec (frontend can build against the contract).
- Apply `factory/learnings.md` — mention the relevant lessons in the tasks they affect.

Update `state.json`: `repos`, `branch`, `tasks` (id → repo, wave, `pending`), `status: "planned"`, history entry.

## 5. Self-check (quick, before showing the human)
Re-read spec and plan as a skeptical reviewer: missing AC coverage? task touching the same file as another task in its wave? vague "Do" steps a builder could misread? missing auth/ownership check? migrations without rollback? Fix the documents.

## 6. Human gate — approve the plan
Show the human a compact summary in chat: type, slug, branch, repos, ACs (one line each), waves/tasks table, risks, and the paths `factory/<slug>/spec.md` and `factory/<slug>/plan.md`.

Then ask with AskUserQuestion: **"Approve the plan for <slug>?"** options:
1. **Approve** — set `status: "plan_approved"` (history note "approved by human"), release the lock, and tell the user: "Next: `/software-factory:build <slug>`".
2. **Request changes** — ask what to change (free text via "Other" or a follow-up question), update the documents, repeat this step.
3. **Decide later** — keep `status: "planned"`, release the lock. They can run `/software-factory:build <slug>`, which will ask for approval again.

Never mark the plan approved without the human's explicit choice in this step.
