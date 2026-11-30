---
title: "Issues say why, what and when"
description: "Every issue the factory files or refines has a Background / problem, a What to fix and an Acceptance criteria section, and lanes.py spec-check enforces it."
---

# Issues say why, what and when

An issue is the only brief a builder gets that you wrote together. If it says "tune the consolidation
prompt" and nothing else, the builder has to guess why, the reviewer can't tell when it's done, and you
end up rewriting it later. So **every issue an agent files or refines has three sections**, each with
real content:

| Section | Says | Example |
|---|---|---|
| `### Background / problem` | what is wrong or missing today, why it matters, and where that is recorded | "The baseline scores 0.60; all 9 fact misses are write misses (PR #41, plan "M4 results")." |
| `### What to fix` | what should be true when it's done, and the agreed approach if there is one | "Tune the consolidation prompt with GEPA on the dev split." |
| `### Acceptance criteria` | checkable `- [ ]` statements a reviewer can tick off | "- [ ] `rsi compare` returns PROMOTE on dev and on test." |

The rest of the body (context and pointers, out of scope, areas) follows the
[issue format](https://github.com/rahmansunny071/amplifactory/blob/main/template/.claude/skills/factory/references/issue-format.md).
It applies to lane issues, ordinary issues, `improvement` issues, doc todos and `lesson` issues alike. The
doc-debt tracking issue is exempt, because it is never work.

## Stubs too

[Rolling-wave detail](lanes.md#rolling-wave-detail) still holds: later issues in a lane stay short. A stub is
short, but it isn't empty: the three sections are there, a few lines each, with what is known today. The
context, paths and full criteria come when the stub is about to become current.

## How it's enforced

- **The issue form** (`.github/ISSUE_TEMPLATE/factory-task.yml`) asks for the three sections first, all
  required, so issues you open by hand have them too.
- **`lanes.py spec-check`** checks issues by number, or draft bodies with `--body-file`, and exits 1 when a
  section is missing or empty (GitHub's `_No response_` filler and HTML comments don't count). Issue writers
  run it on their drafts, and `doc-debt add` refuses a body that fails it.
- **`queue.py`** marks a current issue that fails it `needs spec`, in the table and in "Work now".
- **Step 0 of every issue.** Before planning, the orchestrator runs `spec-check`. If the issue fails, it
  **refines** the issue first: it rewrites the body in the format from what GitHub and the repo already
  hold (the lane, linked PRs, docs, the code), checks each claim against the code, keeps what the body
  already said, and edits the issue. If the problem or the criteria can't be established from the record,
  it asks you on the issue ([flag and continue](flag-and-continue.md)) instead of planning a guess.

Issues filed before this rule are refined the first time the factory picks them up, so nothing has to be
rewritten in bulk.
