# Software Factory — shared conventions

Every `/factory-*` skill follows these rules. If a skill and this file disagree, this file wins.

## 1. Project layout the factory expects

The factory runs from the **project root** — the folder that contains the sub-repos. The project root itself is usually **not** a git repo; each part has its own repo:

```
my-app/                      ← run Claude Code here (project root)
├── factory/                 ← created by the factory, never committed anywhere
│   ├── config.yml
│   ├── learnings.md
│   └── <slug>/              ← one folder per feature / bug
├── backend/   (.git)        ← FastAPI repo
└── frontend/  (.git)        ← React repo
```

Repos are declared in `factory/config.yml` under `repos:`, so a project with one monorepo (`path: .`) or more than two repos also works. Everything below says "each repo touched", never assumes exactly two.

## 2. Feature folder

```
factory/<slug>/
├── state.json         machine state — the source of truth for status
├── spec.md            WHAT and WHY: problem, user stories, acceptance criteria (AC-n), out of scope
├── plan.md            HOW: tasks (T-n) grouped into waves, per repo, with files + verification
├── build-log.md       append-only log of everything the build did (checks, commits, rounds)
├── reviews/
│   └── round-<N>/     code.md, security.md, ux.md, conformance.md (+ screenshots/)
├── summary.md         final result; becomes the PR description
└── worktrees/
    ├── backend/       git worktree of backend repo on the feature branch
    └── frontend/      git worktree of frontend repo on the feature branch
```

**Slug**: kebab-case, 2–5 words, `[a-z0-9-]`, describes the outcome (`invoice-csv-export`, `fix-login-redirect-loop`). If `factory/<slug>/` exists, append `-2`, `-3`, …

## 3. Branch and commit naming

- Branch: `<type>/<slug>`, where `<type>` is `feat` or `fix` (also `chore`, `refactor`, `perf`, `docs` when the plan says so). Same branch name in every repo touched, so the PRs are obviously related.
- The branch is created from `repos.<name>.base_branch` (from config) at build time. The **merge target** is chosen by the human at `/software-factory:approve` and may differ; approve rebases onto it.
- Commits: Conventional Commits, one per plan task (or per fix round):
  `feat(<scope>): <imperative summary>` + blank line + `Factory: <slug> T3`.
  `<scope>` is the domain area (`invoices`, `auth`), not the repo name.
- The factory never force-pushes a branch that a human has pushed to, never pushes to the base branch, and never merges PRs.

## 4. PR title and description (any code host)

- Title: `<type>(<scope>): <summary>` — e.g. `feat(invoices): export invoices as CSV`. Under 72 chars.
- Description: rendered from `${CLAUDE_PLUGIN_ROOT}/templates/pr-body.md` (summary, why, changes, acceptance-criteria table, how to test, review results, related PRs, risk/rollback). Same body on GitHub, GitLab, Bitbucket, Gitea/Forgejo, Azure DevOps; only the CLI used to open it differs.

## 5. Status state machine (`state.json.status`)

```
/software-factory:plan ──▶ planning ──▶ planned ──(human approves plan)──▶ plan_approved ──/software-factory:build──▶ building
building ──▶ reviewing ──(clean)──▶ ready ──/software-factory:approve──▶ shipped
reviewing ──(blockers after max rounds / builder blocked)──▶ needs_human
ready | needs_human ──/software-factory:revise──▶ revision_planned ──(human approves)──▶ plan_approved
any ──▶ cancelled (only when the human says so)
```

Rules:
- Only a human moves `planned → plan_approved` and `ready → shipped` (via a question the skill asks, never assumed).
- Every skill reads `state.json` first and refuses to run from a status it doesn't accept, telling the user which command to run instead.
- Every status change appends `{ "status", "at" (ISO-8601 UTC), "note" }` to `state.json.history`.

## 6. Locking (concurrent features)

Several features can be in flight at once (each has its own worktrees and branches). Two sessions must not drive the **same** feature:

- Before a skill writes anything, it checks `state.json.lock`. If set and `lock.at` is less than 2 hours old, stop and tell the user (show `lock.by` and `lock.at`). Older locks are stale: take them over and note it in `build-log.md`.
- Take the lock: `"lock": { "by": "<skill>", "at": "<ISO time>" }`. Release it (`"lock": null`) when the skill ends, including on failure.

## 7. Review findings format

All reviewer agents end with one JSON block:
`{ "reviewer", "round", "verdict": "pass|fail", "findings": [ { "id", "severity": "blocker|major|minor", "repo", "file", "line", "title", "detail", "suggested_fix" } ] }`

- `blocker` and `major` must be fixed (or explicitly disputed by the builder **and** accepted by the orchestrator with a written reason) before `ready`.
- Any security finding that is `blocker` ALWAYS blocks shipping — `/software-factory:approve` refuses while one is open.
- `minor` findings are listed in the PR description and appended to `learnings.md` if they recur; they never block.

## 8. Agents (subagent types)

| Role | Agent | Default model |
|---|---|---|
| Builder / fixer | `software-factory:factory-builder` | sonnet |
| Code review | `software-factory:factory-code-reviewer` | sonnet |
| Security review | `software-factory:factory-security-reviewer` | sonnet |
| UX/UI review | `software-factory:factory-ux-reviewer` | sonnet |
| Spec conformance | `software-factory:factory-conformance-reviewer` | sonnet |
| Codebase exploration (planning) | built-in `Explore` | — |

If the namespaced `subagent_type` is rejected, retry with the bare name (`factory-builder`). Pass `model:` on the Agent call only when `factory/config.yml → models.<role>` differs from the default above.

## 9. Things the factory never does without the human

- Approve its own plan, push, open PRs, merge, delete remote branches.
- Touch files outside `factory/` and the feature's worktrees (the main checkouts of `backend/` and `frontend/` stay untouched).
- Install global tools, change git config, or edit CI pipelines unless the plan's task says so and the plan was approved.
