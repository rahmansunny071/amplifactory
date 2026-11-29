---
title: "amplifactory"
description: "An issue-driven agent factory for GitHub Copilot and Claude Code, packaged as a Copier template. You plan with the agent; agents design, build and review; you stay in the loop by exception."
hide:
  - toc
---

# amplifactory

amplifactory turns a repository into an **issue-driven agent factory**. In a GitHub Copilot or Claude Code
session (the **orchestrator**) you turn an idea into prioritized **lanes** of ordered GitHub issues. The factory then
takes each issue to a merged PR: a **builder** plans, builds and fixes, a fresh **reviewer** checks, and the
orchestrator merges when every gate passes. When it needs you, it asks on the PR and keeps working on other lanes.

It's a [Copier](https://copier.readthedocs.io/) template: one command creates a repo with the rules, the `factory`
skill, CI, labels, branch protection and a Project board. `copier update` brings in later releases.

[![The factory: you, the orchestrator, lanes, and what happens to each issue](assets/diagrams/overview.svg){ .diagram }](assets/diagrams/overview.svg)

*Indigo: agents. Slate: GitHub. Amber: CI, on GitHub's runners by default or on your Mac's [runner pool](concepts/local-ci.md). Rose: you. Green: merged. Dashed lines: what happens off the main path.*

## Why amplifactory

amplifactory began as a way to pursue personal projects with coding agents and still trust what they ship. Agents
write code fast, but speed only counts when the result is reliable, so every change goes through an issue, a plan,
CI and tests, and a fresh review before it merges. The aim was velocity, and a recipe that works the same way in
every project. The inspiration was the cookiecutter-style starter templates of the React world, where one command
gives you a working project to build on. amplifactory does the same for an agent factory: each repo generated from
the template starts with the same rules, skill, CI and gates, and a fix to the factory reaches all of them. [pensieve-traces](https://github.com/rahmansunny071/pensieve-traces) was the first
project built this way.

Five principles shape the factory. All of them came out of real runs:

| Principle | In practice |
|---|---|
| **Urgency over completeness** | Until the first release, only [blockers](concepts/pipeline.md#urgency-triage) are fixed inside a PR. Everything else becomes an `improvement` issue, so the main path works end to end first. |
| **Don't pay for context twice** | The builder that plans an issue also builds it and fixes the review's blockers. Only reviewers start fresh, and a replacement agent starts from the PR's Handoff, not from scratch. Agents hand work over through GitHub (the issue, the plan, the Handoff, review threads), so the messages they pass are also the record of how each decision evolved. See [Where knowledge lives](concepts/where-knowledge-lives.md). |
| **Flag and continue** | A decision only you can make goes on the PR as a question with options and a recommendation. Only that lane pauses; the run goes on. Reply in the thread when it suits you and say "resume": the agents apply your answer, reply on the thread and resolve it. See [Flag and continue](concepts/flag-and-continue.md). |
| **Lanes give the work its shape** | Work is lanes of ordered issues, ranked `P0`–`P3` and linked by "blocked by", so the order is explicit and visible on GitHub. See [Lanes](concepts/lanes.md). |
| **Proposals become issues** | Follow-ups the agent suggests become issues in the queue, not quick fixes slipped into a session. See [Proposals become issues](concepts/lanes.md#proposals-become-issues). |

## Get started

<div class="grid cards" markdown>

-   :material-flash-outline: **Quick start**

    ---

    One small CLI, from `copier copy` of the template to merged PRs, with CI on GitHub's hosted runners.

    [:octicons-arrow-right-24: Quick start](getting-started/quick-start.md)

-   :material-rocket-launch-outline: **Create a project**

    ---

    Generate a repo from the template, then run `bootstrap.sh` for the GitHub side: labels, branch protection and the Project board.

    [:octicons-arrow-right-24: Create a project](getting-started/create-a-project.md)

-   :material-play-circle-outline: **Your first run**

    ---

    Brainstorm into lanes, then say "run the factory" and watch the first issue go from plan to merge.

    [:octicons-arrow-right-24: Your first run](getting-started/first-run.md)

</div>

## What makes it work

| Idea | In short |
|---|---|
| [**Lanes and priorities**](concepts/lanes.md) | Features become lanes of ordered sub-issues; `P0`–`P3` and "blocked by" links set the schedule. |
| [**The pipeline**](concepts/pipeline.md) | One builder and one fresh reviewer per issue. Before a first release only blockers are fixed in the PR; the rest become `improvement` issues. |
| [**Flag and continue**](concepts/flag-and-continue.md) | Questions go on the PR with options and a recommendation. Answer whenever you like, then say "resume". |
| [**Real data**](concepts/real-data.md) | `never`, `with-approval` or `allowed`: how far agents may read real data. It is never committed or quoted. |
| [**Docs ship with the code**](concepts/docs-with-code.md) | Every code change brings its docs; the Handoff's Docs line is a merge gate. |
| [**Lessons**](concepts/lessons.md) | A factory problem found in your project becomes a `lesson` issue here, then a release, then an update in every project. |
| [**Copilot and Claude Code**](guides/copilot-and-claude.md) | Run the factory in either: setup, a model per role, what differs, and the Actions mode with each. |
| [**Keep up to date**](guides/keep-up-to-date.md) | `sync-root-factory` moves a repo to the latest release by PR; `factory-lesson` files factory problems in this repo. |
| [**Local CI**](concepts/local-ci.md) | One runner pool per Mac runs the CI of every factory repo on it, where GitHub-hosted runners are off. |
| [**Where knowledge lives**](concepts/where-knowledge-lives.md) | Issues, PRs, review threads, plans and Handoffs are the source of truth; the run log (`.factory/runs/`) and agent memory only point at them. |

## License

amplifactory is released under the [MIT License](https://github.com/rahmansunny071/amplifactory/blob/main/LICENSE). It covers the template; a project you generate is yours, under any license you choose (the template doesn't add one).
