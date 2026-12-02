---
name: init
description: Set up the Software Factory in the current project — detects the backend/frontend repos, their stacks and lint/typecheck/test commands, and writes factory/config.yml and factory/learnings.md. Use when the user runs /software-factory:init or when another factory skill finds no factory/config.yml.
argument-hint: "[optional notes about the project]"
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/**)
---

# /software-factory:init — set up the factory in this project

Read the shared rules first: `${CLAUDE_PLUGIN_ROOT}/reference/conventions.md`.

User notes (may be empty): $ARGUMENTS

## Steps

1. **Find the project root.** It is the current working directory. If `factory/config.yml` already exists, show it and ask (AskUserQuestion) whether to *keep it*, *re-detect and merge* (keep user edits, fill gaps), or *overwrite*. Stop if they keep it.

2. **Find the repos.** Look for git repos at the root (`.git` in `.`) and one level down (`*/.git`, also `.git` files for worktrees/submodules). Typical result: `backend/` and `frontend/`. Ignore `factory/`, `node_modules/`, `.venv/`. If none is found, tell the user the factory needs at least one git repo and stop.

3. **Detect each repo's stack and commands** (read files, don't guess):
   - Python/FastAPI: `pyproject.toml` / `requirements*.txt` mentioning `fastapi`. Package manager: `uv.lock` → `uv`, `poetry.lock` → `poetry`, else `pip`. Commands from what is configured: `ruff` (lint + format check), `mypy`/`pyright` (typecheck), `pytest` (test). If a tool isn't configured, leave that command empty rather than inventing one.
   - React/TypeScript: `package.json` with `react`. Package manager from lockfile (`package-lock.json` → npm, `pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, `bun.lockb` → bun). Commands from `scripts` (`lint`, `test`, `typecheck`, `build`, `dev`); typecheck fallback `npx tsc --noEmit` if `tsconfig.json` exists. Test runner from deps (`vitest`, `jest`). Dev server port flag for Vite: `-- --port {port}`.
   - `base_branch`: `git -C <repo> symbolic-ref --short refs/remotes/origin/HEAD` (strip `origin/`), else current branch, else `main`.
   - `host`: from `git -C <repo> remote get-url origin` → `github.com` → github, `gitlab` → gitlab, `bitbucket.org` → bitbucket, `dev.azure.com`/`visualstudio.com` → azure, otherwise `other` (record the URL). Check which CLIs exist: `gh`, `glab`, `tea`, `az`.
   - `env_files`: list `.env*` files that exist and are git-ignored (they must be copied into worktrees). Never print their contents.
   - **No tests in a repo?** Note it. The factory policy is: tests are added for *new* code only; the first feature that touches that repo gets a plan task to add the minimal test setup.

4. **Quick health check** (optional, ask first because it can take minutes): run each detected command once in the main checkout and record pass/fail. A command that fails on a clean checkout is a *pre-existing failure*; record it in `config.yml` as a comment so builds don't blame features for it.

5. **Write files** (create `factory/` if missing):
   - `factory/config.yml` from `${CLAUDE_PLUGIN_ROOT}/templates/config.yml`, filled with what you detected. Write `project.description` from the repos' READMEs (1–2 sentences).
   - `factory/learnings.md` from `${CLAUDE_PLUGIN_ROOT}/templates/learnings.md` (only if missing).
   - If the project root **is** a git repo (monorepo), add `factory/` to `.git/info/exclude` so it is never committed (do not edit `.gitignore` without asking). If each sub-repo has its own git, `factory/` is already outside every repo — nothing to do.

6. **Report**: a table per repo (path, stack, package manager, base branch, host + CLI available, lint/typecheck/test commands, tests present?). List anything you could not detect and ask the user to fill it in `factory/config.yml`. End with: "Next: `/software-factory:plan <describe a feature or bug>`".
