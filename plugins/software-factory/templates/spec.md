---
slug: <slug>
type: feature            # feature | bug
title: <one-line title>
created: <YYYY-MM-DD>
repos: [backend, frontend]   # repos this change touches
---

# <Title>

## Request
> The user's original words, verbatim.

## Problem / Goal
What is wrong or missing today, who is affected, and why it matters. 2–5 sentences.

<!-- BUG ONLY -->
## Bug details
- **Observed:** what happens
- **Expected:** what should happen
- **Reproduction:** numbered steps or a request/payload that triggers it
- **Root cause:** file:line and explanation (confirmed during planning, or "hypothesis: …")
- **Blast radius:** who/what else is affected
<!-- /BUG ONLY -->

## User stories
- As a <role>, I want <capability> so that <benefit>.

## Acceptance criteria
Each criterion is testable and will be checked by the conformance reviewer and copied into the PR.
- **AC-1** Given <context>, when <action>, then <observable result>.
- **AC-2** …
<!-- BUG: AC-1 is always "the reproduction above no longer fails and a regression test covers it". -->

## API contract (if backend changes)
| Method | Path | Auth | Request | Response | Errors |
|---|---|---|---|---|---|
| GET | /api/... | user | query `from`, `to` | `200 InvoiceExport` | `400`, `403`, `404` |

Schemas (Pydantic ⇄ TypeScript names must match):
```
InvoiceExport { id: int, ... }
```

## UX notes (if frontend changes)
Screens/routes touched, main flow, loading / empty / error states, copy, responsive and accessibility expectations. Reference existing components to reuse.

## Data / migrations
New tables, columns, indexes, data backfills. "None" if none.

## Security & privacy considerations
Who may call what; ownership/tenant checks; sensitive data; input limits.

## Out of scope
Explicit non-goals. Reviewers flag anything in the diff that falls here.

## Open questions
Anything still unresolved after clarification (should be empty before plan approval).
