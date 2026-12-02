## Summary
<2–4 sentences: what this PR does, in user-facing terms.>

## Why
<The problem / goal from spec.md. For bugs: observed vs expected and the root cause.>

## Changes
- <repo-relative file or area>: <what changed>
- …

## Acceptance criteria
| AC | Criterion | Status | Test |
|---|---|---|---|
| AC-1 | <criterion> | ✅ met | `tests/test_x.py::test_y` |

## How to test
1. <setup, e.g. run migrations / start backend and frontend>
2. <steps a reviewer can follow by hand>

Automated checks run by the factory: lint ✅ · typecheck ✅ · tests ✅ (<n> passed) · build ✅

## Review results
Reviewed in <N> round(s) by the factory's code, security, UX/UI and spec-conformance reviewers.
- Fixed during review: <count> (<short list of the notable ones>)
- Remaining minor notes (non-blocking):
  - <id> <title>

## Related PRs
- <other repo>: <link or "opened together on branch `feat/<slug>`">

## Risk & rollback
- Risk: <low/medium/high + why>
- Migrations: <none / description + downgrade>
- Rollback: <revert this PR (and the related PR) / feature flag>

---
Built with the Software Factory · plan: `factory/<slug>/plan.md`
