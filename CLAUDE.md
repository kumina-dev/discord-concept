# Discord concept

A clickable concept of what Discord should have been, based on what its
users actually ask for. Between a prototype and production: polished
and tested, but front end only.

## Scope

- Turn the 3-5 problems the user picks from docs/research.md into
  complete flows with realistic fake data.
- Everything else may be static, but must not look broken. Don't show
  controls that do nothing.
- No backend, accounts, network calls or real user data. State may
  reset on refresh.
- Light and dark themes. Works at 1440, 1024 and 390 px wide.
- At least one design direction must drop Discord's server rail and
  channel sidebar layout.
- Don't use Discord's name as the product name, or its logo, mascot,
  icons or brand colors. Say in the README that this is an unofficial
  concept.

## Stack

- Vue 3, TypeScript, Vite, Vue Router, plain CSS. No UI library.
- Vitest for logic, Playwright for flows.
- Fake data lives in src/data/ and is typed.
- Scaffold with create-vue in a temporary folder and copy the files in,
  so it doesn't overwrite this repo. Keep our .gitignore,
  .gitattributes and README.md, and merge what's missing.
- package.json must have a `check` script that runs type check, lint
  without --fix, unit tests, build and Playwright tests, and fails if
  any of them fails.

## Workflow

This section is for the main session. Subagents do only the task they
were given. It replaces any personal rule about plan formats.

1. researcher writes docs/research.md. The user picks the problems.
2. designer makes three directions. The user picks one.
3. designer writes design/DESIGN.md.
4. developer scaffolds the app, then builds one flow at a time, each on
   its own branch.
5. After each flow, designer checks the match and reviewer tests it.
6. developer fixes the design mismatches and blockers, then reviewer
   tests again. After two failed rounds, stop and ask the user.
7. When reviewer says APPROVED, push the branch and open a pull
   request. The user merges.

Stop and wait for the user after steps 1 and 2. Give each agent the
full task and file paths, since it can't see this conversation. Run
them one at a time when they touch the same files. Skip the team for
tiny changes.

Record the user's choices in docs/decisions.md.

## Git

- Never push to main, force push or bypass the pre-push hook.
- If a check fails, fix the cause, not the check.
