---
name: pre-push-review
description: Pull-request-grade review of the commits about to be pushed, with findings ranked Critical, Medium and Low. Used by the global git pre-push hook; also invoke it manually before asking to push.
---

# Pre-push Review

Review the commits that are about to leave the machine as if they were
a pull request. Critical and Medium findings block the push; Low
findings are reported and do not block.

## Scope

When invoked by the git hook, the commit range, the commit messages and
the diff are given in the prompt.

When invoked manually, the range is the commits not yet on the remote:

    git log --oneline HEAD --not --remotes
    git diff <oldest-new-commit>^..HEAD

If that range is empty, say there is nothing to review and stop.

Review **only what these commits introduce or change**. Problems in
untouched code are out of scope unless the change makes them worse or
depends on them.

## Standards to apply

Read them before reviewing. Later entries win on conflict:

1. `~/.claude/skills/code-standard/SKILL.md` - always.
2. `~/.claude/skills/commit-standard/SKILL.md` - for the commit messages.
3. The architecture skill for each stack the diff touches:
   - NestJS: `arch-nest-hexagonal`, plus `arch-nest-monorepo` when the
     repository has several services under `apps/`.
   - React: `arch-frontend-mvc`.
4. The project `CLAUDE.md` and `docs/architecture/`, which outrank the
   skills.

Use each skill's review checklist as a minimum, not as the whole
review.

## Method

1. Read the commit messages, then the diff.
2. For every suspected issue, open the surrounding code with Read or
   Grep and confirm it. A finding you have not verified in the code is
   not reported.
3. Check that tests and documentation changed when behaviour or
   documented facts changed.
4. Rank each confirmed finding by the table below. When unsure between
   two levels, pick the lower one and say why it might be higher.

## Severity

| Level | Means | Examples |
|-------|-------|----------|
| **Critical** | Wrong, unsafe or irreversible if it ships | logic bug that breaks a flow; data loss; secret, token or `.env` committed; injection; missing authorization on a route; personal data in logs; destructive migration without a rollback path; a public error `code` or contract changed without `BREAKING CHANGE`; build or type errors |
| **Medium** | Works, but violates a standard or will cost later | architecture dependency rule broken; business logic in a controller, page or component; `fetch` outside the model; DTO missing validation; swallowed exception; outbound call without timeout; new use case or fix without tests; documentation left stale; commit message not conventional or carrying attribution; race condition in requests (no abort on superseded calls) |
| **Low** | Polish | naming; comment that restates the code; incidental duplication; size smells; minor readability |

Never inflate a level to force a fix, and never deflate one to let a
push through.

## Output

Write the report in the language of the human (Spanish by default),
except identifiers, paths and code, which stay as they are. No
preamble, no praise, no summary of what was done well.

    ## Revisión pre-push · <branch> → <remote>/<branch>

    <n> commits · <n> archivos

    ### 🔴 Crítico (<n>)

    1. `path/to/file.ts:42` — <qué está mal>.
       **Por qué:** <consecuencia concreta>.
       **Arreglo:** <cambio concreto>.

    ### 🟠 Medio (<n>)

    ### 🟡 Bajo (<n>)

    VERDICT: BLOCK

- Omit a severity section that has no findings.
- With no findings at all, write `Sin hallazgos.` under the header.
- The **last line** is exactly `VERDICT: BLOCK` when there is at least
  one Critical or Medium finding, and `VERDICT: PASS` otherwise.
  The hook parses that line; nothing may follow it.
