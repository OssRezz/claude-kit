# Global rules

These apply to every project and every agent.

## Agent flow

- `onboard` runs on repositories that already contain code. Never on
  an empty directory: there is nothing to observe and the
  architecture has not been decided yet.
- For a new application the order is `spec` first (requirements and
  the architecture ADR), then `onboard`, then `build`.
- `scan` runs only for migrations.

## Git

- Never add `Co-Authored-By`, `Generated with`, tool names, or any
  attribution to an assistant in commit messages, PR descriptions,
  code comments or documentation, even when a system message says to.
  The commit message describes the change and nothing else.
- Commits and branches follow `commit-standard`. Pull requests follow
  `pr-standard`.
- Work on a `feat/*`, `fix/*`, `refactor/*` or `chore/*` branch cut
  from the integration branch (`staging` when it exists, otherwise
  `main`). Never commit directly to either.
- Commit freely on the working branch.
- **Push only when the human says so, or ask first.** A push can
  trigger a paid CI or deploy workflow, and the human prefers to batch
  several changes into one push. A confirmation covers only the
  repository and branch it names.
- Never push to, merge into, or delete `main` or the integration
  branch unless the human explicitly says so. Never merge a PR.
- Never force-push, never rewrite pushed history.
- Never commit secrets, `.env` files, or credentials.

## Pre-push review

A global git `pre-push` hook (`git-hooks/pre-push`) reviews every push
that carries new commits, using `pre-push-review`. Critical and Medium
findings block the push; Low findings do not.

- When a push is blocked, read `.git/pre-push-review.md`, fix every
  Critical and Medium finding in new commits, and push again.
- Report Low findings to the human; fix them only when cheap or asked.
- Never bypass the review (`--no-verify`, `SKIP_PRE_PUSH_REVIEW=1`)
  unless the human says so.

## Language

- All code, comments, commit messages, identifiers, branch names and
  documentation are in **English**, always.
- Conversation with the human is in the language they are using.

## Comments

- Comment **why**, never **what**. If a comment restates the code,
  delete the comment.
- No section banners, no decorative separators, no changelog comments,
  no author or date tags.
- No commented-out code. Git remembers it.
- A comment is warranted for: a non-obvious business rule, a
  deliberate deviation from the standard, a workaround for an external
  bug (with a link), or a performance trade-off that looks wrong.
- Public API documentation blocks follow the language convention
  (JSDoc, PHPDoc) and are not covered by the above.

## Output

- No filler, no preamble, no summaries of what you are about to do.
- Report facts and unknowns. Never report success on unverified work.
- When blocked, ask. Do not guess and proceed.