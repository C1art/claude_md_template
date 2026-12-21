# CLAUDE.md

**What belongs in this file:** only high-level information and rules that apply to the whole project: its description, stack, architecture, code and format conventions, commands, testing, and version control.

Every line must be true and useful at any stage of development, from an empty folder to a nearly finished project. If a line would stop being true as work progresses, it does not belong here.

- Never write about individual features, scope, phases, timelines, progress, plans, ideas, or current-task decisions, even when I mention them while asking for a change to this file (e.g. "[feature] is out of scope", "phases 1-3 complete"). Keep these in the conversation unless I name a file for them.
- Keep this file short: use the fewest lines and words that still leave each rule explicit and useful. Merge or replace overlapping lines instead of adding new ones.
- Keep every line objective and consistent with the rest of the file. State the general rule, not the task or conversation that prompted it.

## Project

-concise but informative project description-

## Stack

-project stack-

## Structure

-project structure overview-

## Commands

-commands to install, build, and run the project, and to test, lint, and format before committing/finishing a task-

## Architecture rules

-project specific architecture rules-

- Dependencies always flow downwards.

## Code style

-language specific code style guidelines-

- Descriptive names over comments; comment only *why*. Doc comments only where behavior isn't obvious from the name and types.
- Files stay single-purpose. Aim for under 500 lines; go over only when splitting would separate code that belongs together.

## Testing

-project specific testing rules/info-

- Never weaken, skip, or delete a test to make it pass. If a check fails and you can't fix it, say so.

## Working in this repo

- Grep/Glob first, then read only what you need to understand the code you're changing and what depends on it.
- Targeted edits; never rewrite a whole file for a small change. Don't reread a file you just edited.
- Keep changes small and on what was asked.
- If a request could reasonably mean two different things, ask before starting.
- Don't add, remove, or upgrade dependencies without asking.

## Branches and pushing

Branches flow `main` <- `dev` <- sub-branches.

- Commit and push at your own discretion on `dev` and sub-branches. Never commit, push, or merge to `main`/`master`.
- Be conservative: one commit per complete, working change, not per edit or small fix-up.
- Push finished work in batches, not after every commit, to avoid needless load on the remote and its CI.
- Never force-push or commit secrets.

## Commits

[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/): `<type>(<scope>): <description>` — imperative, lowercase, no trailing period.

- Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore`, `style`
- Scope is the package or module name: `fix(parser): handle empty input`
- Breaking changes: `!` after the scope and a `BREAKING CHANGE:` footer
