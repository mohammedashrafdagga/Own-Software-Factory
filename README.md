# Own Software Factory — a Claude Code plugin

A repeatable pipeline that takes a feature request or bug report and turns it into reviewed, tested pull requests, with a human approving at two gates.

```
/software-factory:plan "<feature or bug>"   Opus     clarifying questions → spec.md + plan.md
        │  ⛔ human approves the plan
/software-factory:build <slug>              Sonnet   git worktrees → parallel builders (per wave)
        │                                            → lint / typecheck / tests / build
        │                                            → parallel reviewers: code · security · UX/UI · spec-conformance
        │                                            → fix → re-review (max N rounds, then escalate to you)
        │  ⛔ human approves shipping
/software-factory:approve <slug>            you      pick target branch → rebase → push → PR per repo, cross-linked
```

Supporting commands:

| Command | What it does |
|---|---|
| `/software-factory:init` | Detects your repos, stacks and lint/typecheck/test commands; writes `factory/config.yml` |
| `/software-factory:status [slug]` | Board of all features in flight, or details for one; `cancel`, `cleanup` |
| `/software-factory:revise <slug> <feedback>` | Turns your feedback (or PR review comments, or decisions on findings) into a revision the factory builds |

Always call the commands by their full name (`/software-factory:plan`, `/software-factory:build`, …). The short names (`/plan`, `/init`, `/status`) collide with Claude Code's built-in commands.

## Install

```bash
claude plugin marketplace add mohammedashrafdagga/Own-Software-Factory
```

```bash
claude plugin install software-factory@software-factory
```

Or inside Claude Code: `/plugin marketplace add mohammedashrafdagga/Own-Software-Factory` then `/plugin install software-factory@software-factory`. For local development: `claude --plugin-dir ./plugins/software-factory`.

## Project layout it expects

Run Claude Code from the **project root** — the folder that contains your repos. Each part can have its own git repo; the `factory/` folder sits outside them, so it is never committed:

```
my-app/
├── factory/                  created by the factory
│   ├── config.yml            your settings (repos, commands, models, limits)
│   ├── learnings.md          lessons the factory learns about this project
│   └── invoice-csv-export/   one folder per feature/bug
│       ├── state.json  spec.md  plan.md  build-log.md  summary.md
│       ├── reviews/round-1/{code,security,ux,conformance,triage}.md
│       └── worktrees/{backend,frontend}/   isolated checkouts on feat/invoice-csv-export
├── backend/    (git, FastAPI)
└── frontend/   (git, React)
```

A monorepo (`repos: { app: { path: . } }`) or more than two repos also works.

## Design decisions

- **Two human gates.** The plan is approved before any code is written, and shipping is approved before anything is pushed. Nothing is merged by the factory.
- **Spec separate from plan.** `spec.md` holds the *what/why* and testable acceptance criteria (AC-n); `plan.md` holds the *how*: small tasks grouped into parallel waves.
- **Bugs reproduce first.** A bug plan starts with a failing regression test, which must fail before the fix and pass after it.
- **Deterministic checks before model reviews.** Lint, typecheck, tests and build must be green (compared with a baseline, so pre-existing failures aren't blamed on the feature) before reviewers run.
- **Four parallel reviewers.** Code, security (FastAPI + React checklist), UX/UI (runs the app and screenshots desktop and mobile with Playwright; only when the frontend changed), and spec-conformance (every AC has code and a test, no scope creep).
- **Bounded loop.** Blocker and major findings get fixed; after `max_review_rounds` the factory stops and escalates to you. A security blocker always blocks shipping, and only you can accept it, through `/software-factory:revise`.
- **Concurrency.** Tasks in a wave run in parallel builders (disjoint files, one commit per task). Several features can be in flight at once, each in its own worktrees and branches, protected by a per-feature lock.
- **Learnings.** After shipping, reusable lessons from review findings are added to `factory/learnings.md`, which future plans and builds read.
- **Model per role**, configurable in `factory/config.yml` (`models:`): plan and revise use Opus; build and all reviewers use Sonnet.
- **Any code host.** GitHub (`gh`), GitLab (`glab`), Gitea/Forgejo (`tea`) and Azure DevOps (`az`) get PRs opened automatically. Bitbucket and others get a pushed branch plus the ready-made PR title and body. Branch names, PR titles and PR descriptions follow the same rules everywhere (`reference/conventions.md`).

## What's inside

```
plugins/software-factory/
├── .claude-plugin/plugin.json
├── skills/            init · plan · build · revise · approve · status
├── agents/            factory-builder · factory-code-reviewer · factory-security-reviewer · factory-ux-reviewer · factory-conformance-reviewer
├── reference/conventions.md    the single source of truth: layout, naming, state machine, locking, findings format
└── templates/         config.yml · spec.md · plan.md · state.json · pr-body.md · learnings.md
```

## Requirements

- Claude Code with plugin support
- `git` 2.20+ (worktrees)
- For automatic PRs: an authenticated `gh` / `glab` / `tea` / `az` CLI
- For UX screenshots: Playwright with a Chromium browser (optional; falls back to code-only review)
