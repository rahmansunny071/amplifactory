---
title: "Lanes and priorities"
description: "How work is shaped: lanes are parent issues whose native sub-issues run in order, ranked by P0–P3 and linked with “blocked by”."
---

# Lanes and priorities

A **lane** is a feature one builder can carry from start to finish: a parent issue labelled `lane`, whose **native
sub-issues, in order**, are the lane's issues.

The example below is the first plan of [pensieve-traces](https://github.com/rahmansunny071/pensieve-traces), the first
project built with amplifactory. It turns coding-agent session traces into shareable trace formats (Hugging Face STS,
OpenRouter Broadcast) and ConvoMem-style memory datasets. The brainstorm produced four lanes
([A #30](https://github.com/rahmansunny071/pensieve-traces/issues/30), [B #31](https://github.com/rahmansunny071/pensieve-traces/issues/31),
[C #32](https://github.com/rahmansunny071/pensieve-traces/issues/32), [D #33](https://github.com/rahmansunny071/pensieve-traces/issues/33)):
the STS writer is the main path, and hardening waits for it.

```mermaid
%%{init: {"themeCSS": ".node.you .nodeLabel, .node.you .nodeLabel p, .node.agent .nodeLabel, .node.agent .nodeLabel p, .node.gh .nodeLabel, .node.gh .nodeLabel p, .node.done .nodeLabel, .node.done .nodeLabel p { color: #fff !important; } .node.ci .nodeLabel, .node.ci .nodeLabel p { color: #1F1300 !important; } .flowchart-link { stroke: var(--md-mermaid-edge-color) !important; } .marker { fill: var(--md-mermaid-edge-color) !important; stroke: var(--md-mermaid-edge-color) !important; } .edgeLabel, .edgeLabel p { background-color: var(--md-mermaid-label-bg-color) !important; color: var(--md-mermaid-label-fg-color) !important; } .cluster-label .nodeLabel, .cluster-label p { color: var(--md-mermaid-label-fg-color) !important; }"}}%%
flowchart LR
    subgraph D["Lane D: Hardening · P3"]
        direction LR
        d17["#35;17"]:::gh --> d18["#35;18"]:::gh --> dmore["…"]:::gh --> d25["#35;25"]:::gh
    end
    subgraph C["Lane C: OpenRouter traces · P2"]
        direction LR
        c7["<b>#35;7</b> current"]:::agent
    end
    subgraph B["Lane B: ConvoMem datasets · P1"]
        direction LR
        b5["<b>#35;5</b> current"]:::agent --> b8["#35;8"]:::gh --> b9["#35;9"]:::gh
    end
    subgraph A["Lane A: STS end-to-end · P0, the main path"]
        direction LR
        a4["<b>#35;4</b> current"]:::agent --> a6["#35;6"]:::gh
    end
    A -.->|"blocks"| D

    classDef you fill:#00796B,stroke:#004D40,color:#fff,stroke-width:2px
    classDef agent fill:#5C5CE0,stroke:#3D3DB8,color:#fff
    classDef gh fill:#57606A,stroke:#30363D,color:#fff
    classDef done fill:#1A7F4B,stroke:#0F5132,color:#fff
    style A fill:none,stroke:#00796B,stroke-width:2px
    style B fill:none,stroke:#57606A,stroke-dasharray:6 4
    style C fill:none,stroke:#57606A,stroke-dasharray:6 4
    style D fill:none,stroke:#57606A,stroke-dasharray:6 4
```

*Each lane is a parent issue; its sub-issues run in order. Blue: each lane's current issue. Lane D is blocked by
lane A, so it starts when `#6` merges. By default one lane runs at a time, highest priority first. Lanes grow as the
work goes: lane B later gained two more builder issues, and later lanes (E to H) followed.*

## The rules

| | Rule |
|---|---|
| **Within a lane** | Strictly in order, one issue at a time. The **current issue** is the first open sub-issue; when it merges, the next becomes current. |
| **Across lanes** | Ranked by priority. **One lane at a time by default**; when more are ready, the skill asks once whether to run them in parallel. |
| **Priority** | Exactly one label: `P0` must have now, `P1` next, `P2` later, `P3` someday or hardening. No label counts as `P2`. |
| **Dependencies** | Native **"blocked by"** links, between issues or whole lanes. A "Depends on #N" line in the body is read as a fallback. |
| **Questions** | A question on a lane's PR pauses **only that lane**. A paused lane uses no slot, so the next lane may start. |
| **Merges** | Always one at a time. |

## The main path

Every brainstorm names a **main path**: the smallest chain of issues that makes the thing work end to end. It's a
`P0` lane. Polish and hardening go in a low-priority lane.

## Rolling-wave detail

Only the **next one or two issues per lane** are written in full. Later ones are stubs (title, one-line goal,
dependencies) detailed when they come close.

## Parallel lanes

With `--lanes N`, up to N lanes are active at once, each with its **own worktree and builder**.

- Before a second lane starts, a **collision guard** compares its plan's "Files & interfaces touched" with the files
  the other active lane is changing, and holds it if they overlap.
- After each merge, the other active lanes' branches are updated with `main` before their review.

## Proposals become issues

Work the orchestrator proposes becomes issues, not an ad-hoc fix. This covers audit results, recommended follow-ups
and fixes it would offer at the end of a turn or in the final report. It proposes a sub-issue of the lane that fits,
a new lane if none does, or a doc-debt sub-issue, naming the lane, title and priority. One confirmation creates them
with `gh issue create`, wired with `lanes.py`, and the work goes through the queue. Findings inside a run keep their
routes (`improvement` issues, doc-debt, PR questions). Problems in the factory template repo are `lesson` issues
(the `factory-lesson` skill).

## Seeing it

- `python3 .claude/skills/factory/scripts/queue.py` prints the lanes, each lane's current issue and state
  (`active`, `replied`, `ready`, `asked`, `blocked`, `waiting`, `done`), and **"Work now"**.
- The **Project board** created by `bootstrap.sh`: group by **Parent issue** for each lane with a progress bar; sort
  by **Priority**.
- [`scripts/lanes.py`](../reference/scripts.md#lanespy) creates and reorders lanes, sub-issues, dependencies and
  priorities.
