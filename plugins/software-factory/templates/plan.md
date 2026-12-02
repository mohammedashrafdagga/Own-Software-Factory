---
slug: <slug>
type: feature            # feature | bug
branch: feat/<slug>      # fix/<slug> for bugs
repos:
  backend: { base_branch: main }
  frontend: { base_branch: main }
---

# Implementation plan — <Title>

## Approach
3–8 sentences: the design, why this approach over the alternatives, and how it fits existing patterns (name the existing modules/components it builds on).

## Codebase findings
Key files and patterns discovered during exploration that builders must follow:
- `backend/app/api/routers/...` — routers are thin; logic lives in `services/`
- `frontend/src/api/client.ts` — all HTTP goes through this client
- …

## Waves
Tasks in the same wave run **in parallel** (different builders) — they must not edit the same files. A wave starts only when every task it depends on has passed its checks.

| Wave | Tasks | Notes |
|---|---|---|
| 1 | T1, T2 | backend schema + frontend types can start together |
| 2 | T3 | needs T1 |

## Tasks

### T1 — <short imperative title>
- **Repo:** backend
- **Depends on:** —
- **Files:** `app/schemas/invoice.py` (edit), `app/services/export.py` (new), `tests/test_export.py` (new)
- **Do:** precise description of the change. Mention functions/classes to add or change, and the patterns to copy.
- **Tests:** what tests to add and what they assert.
- **Verify:** `test_one: tests/test_export.py` + lint + typecheck
- **Covers:** AC-1, AC-2
- **Flags:** — <!-- e.g. failing-test-first (bug repro), migration, new-dependency -->

### T2 — …

## Risks & mitigations
- <risk> → <mitigation>

## Rollback
How to undo this change safely (revert PRs; migration downgrade; feature flag).

## Test strategy
Unit vs API vs component tests; which existing suites must stay green; any manual check the human should do.
