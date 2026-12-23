# CLAUDE.md: FreeScout Capstone (CSE 496)

Instructions for Claude Code in this repository. Human team rules live in `CONTRIBUTING.md`.

## Project
- FreeScout: an open-source help desk built on Laravel (PHP). We are customizing it into our customer support software for the CSE 496 capstone.
- Dev machine: Pop!_OS (Ubuntu 22.04 base), VS Code, integrated terminal only.
- Put our custom features in a FreeScout module under `Modules/` when possible, rather than editing core files in `app/`, `resources/`, `routes/` or `config/`. Core edits make FreeScout upgrades and merges harder. If a core edit is unavoidable, say so and explain why before making it.
- Never edit anything in `vendor/`.

## Before starting any task
1. Run `pwd` and confirm you are in the repository root.
2. Run `git status` and `git branch --show-current`.
3. If the current branch is `dist`, stop and create a branch first (see Git workflow).
4. If there are uncommitted changes you did not make, ask before touching them.
5. Use only the VS Code integrated terminal. Do not open other terminal windows.

## Git workflow (Dr. Squyres' rules)
Our main branch is `dist` (FreeScout's default branch, with `vendor/` included). Treat `dist` the way the slides treat `main`. Do not use `master` unless the team decides to switch.

Remotes: `origin` is my fork, `upstream` is the team/course repository. Check with `git remote -v`. If `upstream` is missing, tell me instead of adding it yourself.

Start every new piece of work this way:

```bash
git fetch upstream
git switch dist
git merge --ff-only upstream/dist
git push origin dist
git switch -c feature/<short-name>    # or fix/<short-name>, docs/<short-name>
```

If `git merge --ff-only` fails, local `dist` has commits it should not have. Stop and tell me. Do not fix it with `reset`.

- One branch per PR, one topic per branch.
- Branch names: `feature/`, `fix/` or `docs/` plus a short lowercase-hyphenated name, e.g. `feature/sla-timer`.
- Commit messages: short imperative summary of 72 characters or fewer, e.g. `Add SLA timer to ticket view`. Put unrelated changes in separate commits.
- Ask before every `git push` and before opening a PR. First show the branch name and the list of commits (`git log --oneline upstream/dist..HEAD`).
- Unless I explicitly ask, never: commit or push to `dist`, force-push, rebase or amend commits that are already pushed, or delete branches or remotes.

## Safety
Never commit, print or paste into chat:
- `.env` files (only `.env.example` may be committed), API keys, passwords, mail server credentials
- database dumps (`*.sql`, `*.sql.gz`), files under `storage/`, uploaded attachments
- real customer or client data. Use made-up demo data only.

Before every commit, check `git diff --cached` for secrets or personal data. If you find any, stop and tell me.

Ask for explicit confirmation before running:
- `rm -rf`, `git reset --hard`, `git clean`, `git checkout -- .`, `git restore .`, `git stash drop`
- `php artisan migrate:fresh`, `migrate:rollback`, `migrate:reset`, `db:wipe`, or anything that drops tables or databases
- `sudo`, `apt install`, global installs (`npm -g`, `composer global`), or changes to system, PHP, web server or MySQL configuration
- `composer update`, `composer require` or `composer remove` (they change `composer.lock`; use `composer install` for normal setup)
- new migrations that change existing tables

## Work style
- Make the smallest change that does the job. Do not reformat or refactor unrelated code.
- Before editing, list the files you plan to change and why.
- After editing, run the checks below, then show `git status` and `git diff`.
- Checks:
  - `php -l <file>` on every changed PHP file
  - `vendor/bin/phpunit` if tests exist for the area you changed
  - `php artisan freescout:clear-cache` after config, route or view changes
  - If a check cannot run, say so. Never claim a check passed if it did not run.
- Explain in plain English what changed, which files were touched, and how to test it in the browser. I am learning, so explain Git and Laravel terms the first time they come up.
- If a task touches remotes, branching, deployment or the database schema, confirm the branch and the plan with me first.

## Docs to keep updated
- `docs/decisions.md`: add an entry for each technical decision (date, decision, reason, alternatives considered).
- `README.md`: update the setup steps whenever you change how the project is installed or run.
