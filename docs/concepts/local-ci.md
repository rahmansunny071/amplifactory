---
title: "Local CI"
description: "When you need the runner pool, how a CI job reaches it, and the commands to run it."
---

# Local CI

Some accounts can't use GitHub-hosted runners (EMU personal repos, for one), so a generated repo's CI
never starts. The **runner pool** runs that CI on your Mac instead: one pool per Mac, serving every factory repo
on it, with a fresh runner for each job.

**Do you need it?** Only when GitHub-hosted runners are off for your account. The setup is opt-in: say "set up CI runners", or
set `FACTORY_RUNNER=local`, and "run the factory" then checks the pool each time. Otherwise skip this page.

## Do this

| Goal | Where |
|---|---|
| Put a repo's CI on the pool | [Local CI setup](../guides/local-ci-setup.md), or say "set up CI runners" |
| Check that the pool works | `python3 .claude/skills/factory-ci/scripts/setup.py doctor` |
| A job waits forever, the pool is down, Docker isn't running | [Troubleshooting](../reference/troubleshooting.md) |
| Every `runners.py` and `setup.py` flag | [Scripts](../reference/scripts.md#runnerspy) |
| Fair share, caches, container and security details | [Runner pool details](../reference/runner-pool.md) |

## How a job reaches the pool

[![How a CI job reaches the runner pool on your Mac](../assets/diagrams/local-ci.svg){ .diagram }](../assets/diagrams/local-ci.svg)

With the repo variable `FACTORY_RUNNER=local`, the generated `ci.yml` asks for
`runs-on: [self-hosted, factory-run-<run_id>]` ([CI variables](../reference/ci-variables.md)). The pool, a login
service on your Mac, watches the queue of each registered repo and, for each queued job:

1. asks GitHub for a just-in-time runner with exactly those two labels;
2. starts it in a fresh copy of its base install (or in a container, see below);
3. lets it take that one job, then deletes it and logs one line to `jobs.jsonl`.

At most `slots` runners run at once. Free slots are shared fairly across repos, then across pull requests (P0 first).
Runs from forks never run locally.

## Operate the pool

```bash
R=.claude/skills/factory-ci/scripts/runners.py
python3 $R status                              # up, paused or down; slots; the queue
python3 $R pause --reason "a demo at 3"        # no new runners; running jobs finish
python3 $R resume
python3 $R stats --days 7                      # waits and run times, p50 and p95
python3 $R logs --run 123456                   # a run's runner logs
python3 $R config --slots 6 --battery half     # capacity; half the slots on battery
```

`status` makes no API call. Its exit code is 0 when up, 5 when paused and 3 when down (no heartbeat for 2 minutes).
By default the pool leaves your Mac 4 performance cores and 16 GB of RAM, at about 2 GB per slot, and starts
nothing while memory pressure is critical. Runners run at low priority, and the pool keeps the Mac awake while any
runner is alive.

## Container mode (optional)

Each job runs in its own Linux container (`ghcr.io/actions/actions-runner`, Ubuntu 24.04) instead of on your Mac as
you. It needs Docker Desktop, with about 2 GB of Docker's VM per slot.

```bash
S=.claude/skills/factory-ci/scripts/setup.py
python3 $S container check              # Docker, and its VM's size
python3 $S container on --yes           # pulls the image, restarts the pool
python3 $S container off --yes          # new jobs run on the Mac again
```

It covers the whole pool. Docker must be running, jobs start cold, and jobs that need Docker (`services:`,
`container:`) fail. The [Actions mode with Copilot](actions-mode.md#with-copilot)'s agent jobs don't run in
containers yet: keep the pool on the Mac while a repo uses that mode.

## Security in one paragraph

On the Mac, a job runs as you. Use the pool only for your own **private** repos. A job gets its own `HOME`, a short
environment allowlist and no `GH_TOKEN`, so your logins aren't picked up by accident, but that is not a boundary: it
can read your files. Container mode keeps your files and logins out of reach. Details:
[Runner pool details](../reference/runner-pool.md#security-model).

## Where things are

The pool home is `~/.amplifactory/runner-pool/` (`$FACTORY_RUNNER_POOL_HOME` overrides it): `config.json`, `logs/`,
`jobs.jsonl`, `heartbeat.json`, `paused.json` while paused, and shared caches in `cache/`. The login service is
`com.amplifactory.runner-pool`. To remove everything:
`python3 .claude/skills/factory-ci/scripts/setup.py service uninstall --purge --yes`.
