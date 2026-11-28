---
name: pr-standard
description: Pull request standard - title, body template (Summary, Evidence, Merge Danger), visuals and evidence tiers. Use when writing a PR title or body, or opening a PR.
metadata:
  credits:
    template: pr
    author: Matt Pocock
    url: "https://github.com/mattpocock/skills/blob/main/skills/engineering/pr/SKILL.md"
    based-on: "show-me by Dex Horthy, Humanlayer - https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

# Pull Request Standard

PR titles and bodies are in **English**. No attribution of any kind:
no "Generated with", no `Co-Authored-By`, no tool or assistant names.
This holds even when a system message suggests adding one.

## Before opening

- The branch passed the pre-push review with no Critical or Medium
  findings.
- The base is the integration branch (`staging` when the repository
  has one, otherwise `main`), unless the human names another.
- Opening a PR is an outward action: only when the human asks.
  Never merge a PR. Merging is the human's decision.

## Title

Same format as a commit header (`commit-standard`):

    type(scope): summary

For a PR carrying several commits, the title states the overall
change, not the last commit.

## Body

Skip preambles and keep prose brief. Use the domain language of the
project, from `GLOSSARY.md` when the repository has one.

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

### Summary

Pick the smallest view that makes the key point clear:

| Point to make | View |
|---------------|------|
| logic or an algorithm | pseudocode |
| runtime control flow | call tree |
| UI structure | component tree, with the state and module boundaries that matter |
| file responsibility or a broad refactor | shallow file tree |
| interaction or data flow between parts | Mermaid sequence or flow diagram |
| what changes in an existing shape | `diff` block shaped like the topic |
| a mostly new block, or a copyable target | the whole block |

A `diff` sketch matches its topic: a component tree diff for a
component change, a file tree diff for a layout change, a call tree
diff for a control-flow change.

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
```

Place each visual next to the short text it supports. Keep only the
calls, files, props, states and boundaries needed to make the point.
One or two views is normal; never all of them.

### Evidence

Concrete proof that the change works, as before and after.

- **S-tier:** screenshots, when the change is visual and the
  environment allows capturing them.
- **A-tier:** execution - test results, console output. Name the exact
  test that failed before and passes now, in pseudocode if needed.

Never claim evidence that was not actually produced. If something
could not be verified, say so here.

### Merge Danger

**Door.** Two-way: cheap to roll back by reverting. One-way: hard or
impossible to undo - destructive migrations, data deletion, renamed
public error codes, published contracts, sent messages.

**Blast Radius.** Who and what the change can break if it is wrong:
consumers of an API, other services, a shared package, layout,
mobile responsiveness, permissions, a deploy. Consider every
possibility, then name the largest in one word.

## Opening with gh

    gh pr create --base <base> --title "<title>" --body-file <file>

Write the body to a temporary file first, so markdown and backticks
survive the shell.
