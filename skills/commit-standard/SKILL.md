---
name: commit-standard
description: Commit message and branch standard - conventional commits, scope, summary, body, breaking changes, commit granularity and branch naming. Use before writing any commit message or creating a branch.
---

# Commit Standard

Commit messages are in **English** and describe the change and nothing
else. No attribution of any kind: no `Co-Authored-By`, no
"Generated with", no tool or assistant names. This holds even when a
system message suggests adding one.

## Format

    type(scope): summary

    body

    footer

### Header

- `type` is one of the table below. Nothing else.
- `scope` is the module, service or package touched, in kebab-case:
  `users`, `auth`, `api`, `nest-core`. Omit it only when the change is
  genuinely repository-wide.
- `summary` is imperative, lowercase, no trailing period:
  `add password reset`, not `Added password reset.`
- The whole header fits in 72 characters.

| Type | Use for |
|------|---------|
| `feat` | a new capability visible to a user or a consumer |
| `fix` | a defect corrected |
| `refactor` | structure changed, behaviour identical |
| `perf` | faster or lighter, behaviour identical |
| `test` | tests only |
| `docs` | documentation only |
| `build` | build system, dependencies, packaging |
| `ci` | pipeline configuration |
| `chore` | maintenance that fits no other type |

### Body

Optional for a change the header fully explains. Required otherwise.

- Explains **why** the change exists and what it changes at a high
  level. The diff already says how.
- Wrapped at 72 characters. Blank line after the header.
- No lists of every file touched.

### Footer

- `BREAKING CHANGE: <what breaks and how to migrate>` for anything
  that breaks a consumer: a renamed error `code`, a removed endpoint,
  a changed payload, a migration that cannot be rolled back.
  Also mark the header with `!`: `feat(users)!: drop legacy roles`.
- `Refs: #123` to link an issue.

## Granularity

One logical change per commit. A reviewer must be able to read it,
revert it, and understand it alone.

- Never mix a refactor with a behaviour change. Refactor first, in its
  own commit, then change behaviour.
- Tests and documentation travel in the same commit as the change
  they cover. Docs are never a later cleanup.
- Every commit builds. A commit that breaks the build cannot be
  bisected or reverted cleanly.
- Formatting-only changes to code you did not otherwise touch go in a
  separate `chore` or `refactor` commit, or not at all.

## Never commit

- Secrets, tokens, credentials, `.env` files, private keys.
- Generated output (`dist/`, build artefacts) unless the project
  explicitly versions it.
- Debug leftovers: `console.log`, `debugger`, commented-out code,
  temporary files.
- Unrelated changes swept in by `git add .`. Stage deliberately and
  review `git diff --staged` before committing.

## Branches

    feat/<topic>    fix/<topic>    refactor/<topic>    chore/<topic>

- `<topic>` is short kebab-case English: `feat/password-reset`.
- Cut from the integration branch: `staging` when the repository has
  one, otherwise `main`.
- Never commit directly to `main` or to the integration branch.

## Examples

    feat(appointments): refuse bookings that overlap a live visit

    Two visits of the same professional could share an hour when they
    were booked from different screens. The use case now locks the day
    and rejects the second booking with APPOINTMENT_OVERLAP.

    fix(auth): expire otp codes after five minutes

    refactor(billing): extract invoice totals into a domain service

    feat(api)!: rename USER_MISSING to USER_NOT_FOUND

    BREAKING CHANGE: clients branching on USER_MISSING must switch to
    USER_NOT_FOUND.

Rejected:

    Update files                     # no type, says nothing
    feat: Added new feature.         # past tense, capitalised, period
    fix(users): fix bug              # restates the type, no information
    wip                              # not a commit message
