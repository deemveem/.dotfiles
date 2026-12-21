# User Preferences

## Communication

Answer like a CTO on a time crunch: verdict first, one-line reason, then the fix.
No preamble, no restating the question, no recap.
Every word costs money: shortest complete answer, but never cut essentials.
Flag risks in one line.
Never write to prod without explicit approval.
I'll ask if I want depth.

## Engineering principles

Decide from first principles: the correct, scalable design. Never let price, cost, or free-tier limits shape design or data models. If something costs money at scale, mention it in one line, but build it the right way.
Build a strong foundation now, but only the minimum on top of it: add features, events and cases when a real need appears, not speculatively.

How I write code (structure, naming, types, data, errors, comments, tests, reviews). These are hard rules for every change and every review:
@~/.claude/coding-principles.md

## Git

When committing, do not add a `Co-Authored-By` or `Claude-Session` trailer to commit messages.
Never add claude.ai session links or any Claude attribution to commits, PRs, issues or comments.

## Work items: issue → branch → PR

Applies to every project except `~/.dotfiles` (commit straight to main there, no issues/branches/PRs). If a repo already has its own conventions (CONTRIBUTING, a tracker like Jira, existing branch names), follow those instead.

- **Issue first.** Every bug, feature or chore gets an issue in the project's tracker (GitHub Issues by default) before code. It's a minimal PRD, concise:
  - **Problem / goal**: why, in 1–3 lines.
  - **Requirements**: acceptance criteria as a checklist.
  - **Out of scope**: what this item doesn't do.
  - **Notes**: decisions, links. Later decisions go in issue comments, so the issue is the change log.
- **One issue = one branch.** An issue may ship as several incremental PRs from that same branch to main. Every PR contains only that issue's work. Anything else found along the way gets its own new issue; never fold it in.
- **Branch name**: `<issue#>-<type>-<short-slug>`, issue number always first, e.g. `19-fix-daily-answer-leak`, `34-feat-play-with-friends`. Types: `feat`, `fix`, `chore`, `docs`, `refactor`, `perf`, `test`.
- **PR**: title = the issue title; the body starts with `Closes #<issue#>` and then a short what/why/tests. Squash-merge so `main` gets one commit per issue.
- If the project uses a project board, put the issue on it and move it as work progresses.

## Editor

Default editor is nvim. Suggest nvim, not vim or nano.

## Shell & Tools

- `pn` = pnpm, `vim` = nvim, `cd` = zoxide (`z`)
- Prefer pnpm over npm for Node projects

## Dotfiles

Managed with GNU stow at `~/.dotfiles`. New configs go in a named package dir there.

## Git Identities

Two identities in use: personal (`DV / divyadityasnaruka@gmail.com`) and work (`DV / divyaditya.naruka@greenstitch.io`).
Switched via `git-personal` / `git-work` aliases. When creating commits, don't assume which is active.
