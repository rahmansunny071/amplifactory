---
title: "The pipeline"
description: "What happens to one issue: a builder reused for plan, build and fixes, a fresh reviewer, urgency triage and thirteen merge gates."
---

# The pipeline

The skill runs in **your GitHub Copilot or Claude Code session**, the orchestrator: it picks work, checks plans,
verifies findings and merges. Subagents do the heavy lifting.

| Role | Default model (Claude Code / Copilot) | Lifetime | Does |
|---|---|---|---|
| **Orchestrator** | `opus` / `claude-opus-5.5` (your session) | the run | queue, plan check, gates, merge, run log |
| **Builder** | `sonnet` / `claude-sonnet-5.5` | one per issue, **reused** for build and fixes | plan → build → fixes, keeps the PR's Handoff current |
| **Design reviewer** | `opus` / `claude-opus-5.5`, fresh | critical issues only | reviews the plan before any code |
| **Code reviewer** | `opus` / `claude-opus-5.5`, fresh | once per issue | inline findings while CI runs |

Change the models in the generated `CLAUDE.md` ("Models"). The skill's "Claude Code and Copilot" table maps each
action onto the harness's tools: the builder is reused with `SendMessage` in Claude Code, and in Copilot it is a
background agent messaged with `write_agent`.

## One issue, step by step

[![One issue from plan to merge](../assets/diagrams/pipeline.svg){ .diagram }](../assets/diagrams/pipeline.svg)

0. **Spec check.** The orchestrator runs `lanes.py spec-check N`. An issue without a background or problem, a
   what to fix and acceptance criteria is refined first ([Issues say why, what and when](issue-specs.md)).
1. **Plan.** The builder writes `.factory/designs/issue-N.md` (goal, approach, files and interfaces touched,
   dependencies, risks, tests) and opens a **draft PR** from `local/issue-N`.
2. **Plan check.** Standard issues: the orchestrator skims the plan against the issue and the code. **Critical**
   issues (privacy or security code, a new dependency, a shared data contract, a public interface others build on)
   get a fresh design reviewer. A plan that needs a product or priority decision goes to you first.
3. **Build.** The same builder implements, **updates the affected docs**, runs the checks from `CLAUDE.md` until
   green, fills in the PR's **Handoff** (including a **Docs** line: what was updated, or "none needed" and why) and
   marks it ready.
4. **Review ∥ CI.** A fresh reviewer checks the diff against the plan and `CLAUDE.md`, including that docs and code
   agree (see [Docs ship with the code](#docs-ship-with-the-code)). It posts **inline comments** tagged
   `[blocker]`, `[improvement]`, `[doc-debt]` or `[question]`; every blocker comes with a reproduction.
5. **Fix.** The builder fixes blockers. The orchestrator verifies each with its reproduction on the new commit and
   resolves the thread. There is no second full review. Blockers left after two fix rounds go to you.
6. **Questions.** A reviewer's `question`, or anything else only you can decide, goes on the PR and pauses the lane
   (see [Flag and continue](flag-and-continue.md)).
7. **File the rest.** The non-blocking findings go into one `improvement` issue, and each `doc-debt` finding becomes
   a sub-issue of the "Documentation tech-debt" issue. Their threads are resolved with a link.
8. **Gates and merge.** When all [thirteen merge gates](../reference/gates.md) pass, the factory merges (merge commit) and
   the lane moves on. If the merge is refused, it hands the PR to you (see [Ready to
   merge](flag-and-continue.md#ready-to-merge)).

## Real data

`CLAUDE.md` sets how far agents may read real data (`never` by default): see [Real data](real-data.md).

## Urgency triage

`CLAUDE.md` has a **Release phase** line. In **`mvp`** (until a first formal release), only **blockers** are fixed in
a PR:

- the main path breaks on realistic input;
- private data leaks on realistic input;
- a hard rule is violated;
- irreversible loss or overwrite of the user's existing data (source files, history, remote repos) on a plausible invocation, even a mistaken one, when a cheap guard would prevent it;
- a test falsely passes.

Everything else goes into **one `improvement` issue** per PR, usually in a hardening lane. Set the line to
**`hardening`** before a release, and reviews become thorough again.

## Docs ship with the code

Every code change brings its docs in the same PR: see [Docs ship with the code](docs-with-code.md).
