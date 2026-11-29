# amplifactory

**A [Copier](https://copier.readthedocs.io/) template for an issue-driven agent factory on GitHub Copilot or Claude Code.**

📖 **Documentation:** https://rahmansunny071.github.io/amplifactory/, built from [`docs/`](docs/index.md)

You plan with an agent: an idea becomes prioritized lanes of ordered GitHub issues. Then the factory takes each issue from plan to merged PR: a builder plans, builds and fixes, a fresh reviewer checks the work, and the orchestrator merges when the gates pass (by default Claude Opus orchestrates and reviews, and Claude Sonnet builds). When it needs you, it asks on the PR and keeps working. Every generated repo gets this process, with two ways to run it: the interactive **`factory` skill** in GitHub Copilot (the CLI or the app) or Claude Code (recommended), and an optional, async **GitHub Actions mode** (off unless you generate with `--data actions_agent=copilot` or `claude`). Either way you stay the only one who can start work, approve it, merge to `main` or publish.

```mermaid
flowchart LR
    you(["<b>You</b><br/>idea, answers, final say"]):::you
    orch["<b>Orchestrator</b><br/>your Copilot or Claude session"]:::agent
    lanes["<b>Lanes P0–P3</b><br/>ordered issues"]:::gh

    you -->|"idea"| orch
    orch -->|"brainstorm;<br/>you confirm once"| lanes
    lanes -->|"current issue"| builder

    subgraph issue["Per issue, in order"]
        direction LR
        builder["<b>Builder</b><br/>plan, build, fix"]:::agent
        pr["<b>Pull request</b><br/>with a Handoff"]:::gh
        reviewer["<b>Fresh reviewer</b><br/>inline comments"]:::agent
        ci["<b>CI</b><br/>GitHub-hosted, or your<br/>Mac's runner pool (opt-in)"]:::ci
        gates["<b>13 gates</b><br/>CI green, no blockers,<br/>Handoff, docs"]:::agent
        merge(["<b>Merge</b><br/>then the lane's next issue"]):::done
        ready["<b>Ready to merge</b><br/>merge refused: you merge"]:::you
        needs["<b>Needs you</b><br/>question on the PR; the<br/>lane pauses, others go on"]:::you

        builder -->|"opens"| pr
        pr --> reviewer
        pr --> ci
        reviewer -->|"blockers"| builder
        reviewer --> gates
        ci --> gates
        gates -->|"all pass"| merge
        gates -.->|"merge refused"| ready
        gates -.->|"a question, or<br/>a gate fails"| needs
    end

    later["<b>Issues for later</b><br/>improvements, doc-debt"]:::gh
    reviewer -.->|"non-blocking<br/>findings"| later
    needs -.->|"you answer, say resume"| orch

    classDef you fill:#00796B,stroke:#004D40,color:#fff,stroke-width:2px
    classDef agent fill:#5C5CE0,stroke:#3D3DB8,color:#fff
    classDef gh fill:#57606A,stroke:#30363D,color:#fff
    classDef ci fill:#F59E0B,stroke:#B45309,color:#1F1300,stroke-width:2px
    classDef done fill:#1A7F4B,stroke:#0F5132,color:#fff
    style issue fill:none,stroke:#00796B,stroke-width:2px,stroke-dasharray:6 4
```

*Blue: agents. Grey: GitHub. Amber: CI, on GitHub's runners by default or on your Mac's [runner pool](docs/concepts/local-ci.md). Teal: you. Dotted lines: what happens off the main path.*

### Diagram options (for comparison; temporary)

The same overview, drawn three other ways. One will replace the Mermaid diagrams across the docs; this section goes
once it's picked. The sources are in [`docs/assets/diagrams/`](docs/assets/diagrams/).

**1. D2, ELK layout** (text source [`overview.d2`](docs/assets/diagrams/overview.d2); the layout engine places
everything, `d2 --layout elk overview.d2 overview-d2.svg`)

<img src="docs/assets/diagrams/overview-d2.svg" alt="The overview diagram drawn with D2" width="520">

**2. Excalidraw** (hand-placed; open [`overview.excalidraw`](docs/assets/diagrams/overview.excalidraw) at
excalidraw.com to edit, then export as SVG)

<img src="docs/assets/diagrams/overview-excalidraw.svg" alt="The overview diagram drawn with Excalidraw" width="100%">

**3. draw.io** (hand-placed; open [`overview.drawio`](docs/assets/diagrams/overview.drawio) in diagrams.net or the
desktop app to edit, then export as SVG)

<img src="docs/assets/diagrams/overview-drawio.svg" alt="The overview diagram drawn with draw.io" width="100%">

## Quickstart

You need Python 3.9 or newer (the skill's scripts run as `python3`), [uv](https://docs.astral.sh/uv/), git, the [GitHub CLI](https://cli.github.com/) (`gh`, logged in), and [GitHub Copilot](https://docs.github.com/copilot/how-tos/copilot-cli) (the CLI or the app) or [Claude Code](https://claude.com/claude-code). The [Quick start](docs/getting-started/quick-start.md) walks this path on one small project, with the output you should see.

```bash
uvx copier copy gh:rahmansunny071/amplifactory my-project   # 1. answers a few questions
cd my-project
gh auth refresh -h github.com -s repo,workflow,project       # 2. gh scopes
./scripts/bootstrap.sh --private                             # 3. or --public; EMU work accounts can only use --private
copilot                                                      # 4. or claude; on the orchestrator model, then the factory skill
```

`bootstrap.sh` creates and pushes the GitHub repo, the labels, the "Documentation tech-debt" issue, a Project board and a ruleset protecting `main` (rulesets need a public repo or GitHub Pro; EMU work accounts can only use `--private`). From step 4 the skill works and needs no secret. Say "brainstorm X into issues", then "run the factory".

**Optional, last: the Actions mode.** It's off by default: generate with `--data actions_agent=copilot` or `--data actions_agent=claude`, or add it later with `uvx copier update --data actions_agent=…`. With `copilot`, its agents are the GitHub Copilot CLI, signed in with each workflow's own token: no secret, billed to your Copilot seat, and on your Mac's runner pool where GitHub-hosted runners are off (after adding it with `copier update`, run the command the update prints, which lets workflows open pull requests). With `claude`, they are Claude Code GitHub Actions, which need a Claude subscription: in Claude Code, once per repo, `/install-github-app`, pick the repo, choose your subscription, then close the installer's PR. If it fails on the `workflow` scope, see [Troubleshooting](docs/reference/troubleshooting.md). [The Actions mode](docs/concepts/actions-mode.md) explains both.

To let the skill merge PRs itself you can opt in with a permission rule; the one canonical copy is in [Flag and continue: Ready to merge](docs/concepts/flag-and-continue.md#ready-to-merge). The template does not ship it.

## Learn more

- **Get started:** [Quick start](docs/getting-started/quick-start.md), [Create a project](docs/getting-started/create-a-project.md) (including what a generated repo contains), [Your first run](docs/getting-started/first-run.md)
- **Concepts:** [Lanes and priorities](docs/concepts/lanes.md), [The pipeline](docs/concepts/pipeline.md), [Flag and continue](docs/concepts/flag-and-continue.md), [Real data](docs/concepts/real-data.md), [Docs ship with the code](docs/concepts/docs-with-code.md), [Where knowledge lives](docs/concepts/where-knowledge-lives.md), [Lessons](docs/concepts/lessons.md), [The GitHub Actions mode](docs/concepts/actions-mode.md)
- **Guides:** [Day-to-day](docs/guides/day-to-day.md), [Copilot and Claude Code](docs/guides/copilot-and-claude.md), [Adopt in an existing repo](docs/guides/adopt-in-existing-repo.md), [Keep up to date](docs/guides/keep-up-to-date.md), [Evolving the template](docs/guides/evolving-the-template.md)
- **Reference:** [Copier questions](docs/reference/questions.md), [Scripts](docs/reference/scripts.md), [Merge gates](docs/reference/gates.md), [Labels](docs/reference/labels.md), [Guardrails](docs/reference/guardrails.md), [Troubleshooting](docs/reference/troubleshooting.md), [`CHANGELOG.md`](CHANGELOG.md)

## Developing the template

The documentation site is built from `docs/` with MkDocs Material (`uvx --with mkdocs-material mkdocs serve`) and published by `.github/workflows/docs.yml`. Template files live in `template/`; files ending in `.jinja` are rendered. `.github/workflows/template-ci.yml` defines the template checks (render each variant, run the generated project's checks, assert every guardrail is present). It runs on GitHub-hosted runners, and `scripts/check.sh` runs it locally.

```bash
uvx copier copy --defaults --vcs-ref HEAD --data project_name=demo --data "description=Demo." . /tmp/demo
```

Without `--vcs-ref HEAD`, Copier renders the latest tag, not your working tree.

## License

amplifactory is released under the [MIT License](LICENSE). The license covers this template repo; a project you generate from it is yours, under any license you choose (the template doesn't add one).

Created by **[Sajjadur Rahman](https://sajjadur.net/)**.
