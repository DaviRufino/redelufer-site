# AGENTS.md

## Working rules for AI agents (Claude, Codex, Cursor)

- **One issue = one PR, one job.** Keep PRs small. Don't fix unrelated things; note them in the PR description instead.
- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`), matching the existing history.
- **Never** merge, deploy, run production migrations, write to production data, or change secrets/env vars. Davi does those after review.
- **Verify before claiming done:** run the project's checks and describe the real test you ran. "It compiles" is not verification.
- **Secrets:** never commit credentials, tokens or passwords (including in docs). Use `.env.example` with placeholders. Never write a credential's value anywhere: code, docs, tests, PR descriptions or comments, even one you are removing. Name it by its variable. PR text is scanned automatically and a hit blocks the PR.
- **Merge gate:** every PR is reviewed by the agent gate. When it asks for changes, fix exactly those findings on the same branch and update the PR description; nothing else.

<!-- BEGIN:t3-agent-rules -->

## Working in T3 Code threads

- **One thread = one worktree = one branch**, named `claude/<issue>-<slug>` (or `codex/<issue>-<slug>` for Codex threads). The agent gate only reviews `cursor/`, `codex/` and `claude/` branches, so if T3 gave the worktree another branch name, rename it with `git branch -m` before the first push. Never commit to the default branch or reuse a branch from another thread.
- **Every PR links an issue** (`Fixes #n`; the gate builds its acceptance criteria from the issue a PR closes). No issue yet: open one first (what and why, two lines), then link it.
- **`AGENTS.md`, `CLAUDE.md`, `.github/` and `.github/agent-policy.json` are the rules that judge your PRs.** Change them only in a PR of their own, never as a side effect of other work.
- **`t3.json` sets up the worktree** (its `scripts` entries that run on worktree creation, if any). Don't commit lockfile or tooling churn the task didn't need.
- **Verify before you say done, and show it.** Run `git diff --check` and a read-through of the changed files. The PR body needs a `## Verification` heading with a fenced block: the command, then the last lines of its output (the gate reads this; no section or an empty one makes the PR amber, so two reviewers). If the change is visible (pages, components, styles), also take before/after shots with `agent-browser` at 1440x900 and 390x844 and link the preview URL in the same section, one line per shot saying what it shows. Docs-only PRs just need the command and output.
- **Keep going on your own.** Stop and mark the thread as needing Davi only for: merging, deploying, secrets or env vars, spend, messages to people outside the repo, destructive commands, or a decision the issue doesn't settle.
<!-- END:t3-agent-rules -->
