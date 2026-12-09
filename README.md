# dispatch

A control plane that takes an issue and returns a pull request, unattended.

Status: **draft**. This repository holds the architecture, not an implementation yet. Nothing here is
decided that the [open decisions](#open-decisions) section does not say is decided.

## Why this exists

The workflow is already defined: issues are the backlog, a change is the unit of work, and gates
decide whether a change may merge (`octospec`, which extends OpenSpec). What is missing is the
part that runs it without a human typing a command per stage: somewhere to put a task, something
that picks it up, and a record of what happened.

Three execution planes were considered:

| | Plane | Scheduler | What it costs |
|---|---|---|---|
| A | GitHub Actions, hosted runners | GitHub | Nothing to maintain; minutes and no access to the LAN |
| B | GitHub Actions + self-hosted runners on k3s (ARC + KEDA) | GitHub | A cluster to maintain; keeps the YAML workflow as the source of truth |
| C | **Own queue + KEDA + Kubernetes Jobs** | this repo | The most to maintain; the most control |

**C is the one this repository describes**, because the interesting problems are the ones GitHub
Actions does not model: why a run ended without a pull request, what to run next when five are
queued, and how much a change cost.

## Where this sits

The factory is five verbs, not one tool. Each one owns one question and does not answer the others:

| Leg | Repo | The question it owns |
|---|---|---|
| Platform | `platform` | *What does good look like?* The conventions, the thresholds, the decisions worth recording |
| Harness | `octospec` | *What is the unit of work, and what blocks it?* Issue → change → tasks → PR, and the gates in between |
| Dispatch | **this repo** | *Who runs what, when, and how many at once — and what happened?* |
| Signal | `signal` | *What is it doing out there, and does it deserve the next change?* |
| Factory | `factory` | *How does all of it get turned on?* Installs and starts the other four; decides nothing at runtime |

Read it as one sentence: **platform decides, octospec judges, dispatch moves, signal informs,
factory switches it on.**

No leg implements another's question. Dispatch does not know what a good change looks like;
octospec does not know what is queued; platform does not know either.

**Factory is a distributor, not a control plane.** Its work is done once the others are running: it
installs, orders the boot, checks health and stops. If `factory` ever needs state at runtime — a
queue, a table, a daemon — it has stopped being the door and started being this repository again,
under a second name. The test is blunt: turn factory off; if the factory still delivers, it was
assembly. If it does not, it became a critical dependency nobody designed.

## The shape of it

```
        GitHub                          homelab (k3s)
 ┌──────────────────┐          ┌──────────────────────────────────────────┐
 │ issue + label     │ webhook  │  collector ──▶ queue ──▶ KEDA ──▶ Jobs   │
 │ "implement"       │─────────▶│      │                             │    │
 └──────────────────┘          │      │                             ▼    │
          ▲                    │      │                    ┌──────────────┐│
          │ PR + comments      │      │                    │ agent-runner ││
          └────────────────────┼──────┼────────────────────┤ (one Job per ││
                               │      │                    │  change)     ││
                               │      ▼                    └──────────────┘│
                               │   runs (ledger)                            │
                               └──────────────────────────────────────────┘
```

### Components

| Component | Responsibility | Notes |
|---|---|---|
| **collector** | Receives the GitHub webhook, resolves the issue and the change, enqueues one job, idempotent on `(repo, issue, attempt)` | Small Go service. Verifies the webhook signature. |
| **queue** | Durable list of pending work | One table with `FOR UPDATE SKIP LOCKED` is enough at this scale. No broker to operate. |
| **KEDA ScaledJob** | Turns queue depth into Jobs, 0 to N, back to 0 | Scaler reads the queue, not CPU. Max replicas is a hard cap, not a suggestion. |
| **agent-runner** | The container that does the work: preflight → implement → verify → publish → park | The only piece that knows how to run an agent. Same image everywhere. |
| **runs** | Ledger: one row per attempt, with the outcome and its reason | Without this, the dashboard is a guess. |
| **octospec** | Decides what "done" means: gates, spec validity, scenario↔test, review score | Runs inside the container. Does not know about queues or pods. |

### The job contract

Input (one row of the queue):

```
repo        Kerman-Sanjuan/finances
issue       118
change      gh-118-sync-retry          # the OpenSpec change the issue produced
branch      feat/118-sync-retry
attempt     2
```

Output (one row of `runs`), and the only thing the scheduler cares about:

```
outcome     pr_opened | stalled
reason      - | timeout | crashed | empty_diff | no_pr_requested | needs_human
pr          241
record      .octospec/runs/<sha>.json
```

The `reason` vocabulary is not cosmetic. A timeout, a crash, an agent that did the work but never
asked for a PR, and an agent stopped on purpose need different retries and different attention.
Collapsing them into "failed" is how a panel starts lying.

## Boundaries

- **octospec decides and checks; the repository executes.** The runner calls the repo's declared
  `verify:` command; it never learns which language the repo uses.
- **The scheduler knows nothing about agents.** It moves rows from `queue` to `runs`.
- **The agent knows nothing about Kubernetes.** It gets a workspace and a task, and writes to git.

## Non-goals

- Running many agents for the sake of it. The cap is deliberate: one node, three concurrent jobs,
  and the number is expected to be wrong only in the direction of too high.
- A hosted service. Everything runs in the homelab, reachable over Tailscale.
- Replacing CI. The repository's CI is still the source of truth for merge.

## Open decisions

These are the questions this draft exists to answer, and each one will be an ADR:

1. **Retry policy per reason.** `timeout` and `crashed` retry with a bigger budget; `empty_diff`
   does not; `needs_human` parks until a label changes.
2. **Where the change comes from.** Does the job run `/spec` itself when the change is missing,
   or does it refuse and park? Refusing is cheaper and keeps the human in the definition.
3. **Concurrency and fairness.** One job per repository, or one per change? How does a big repo
   avoid starving a small one?
4. **Credentials.** GitHub App installation token per job versus a fine-grained PAT. The App is
   more work and expires correctly.
5. **Cost accounting.** Tokens are reported by the agent, minutes by Kubernetes. Whether the record
   holds both, and whether a change gets a budget it cannot exceed.
6. **What octospec exposes.** Today it is a CLI plus a shell script. The container needs either the
   binary or a thin Go library: decide which, and keep one implementation of the gates.
7. **Where the run record lives.** Committed under `.octospec/runs/`, a PR comment, or only the
   ledger. Committed is auditable and pollutes the repo; the ledger is clean and invisible.

## Sizing

The current k3s lives in a 2-core / 7 GB LXC. An agent job with a Node and a Go toolchain needs
1.5-2 GB. **Two concurrent jobs fit; three do not.** Either the `futuro` node joins the cluster or
the runners get their own machine. This is the first thing to fix before writing the collector.

## What is already true

- `octospec` defines the loop, the gates and the artifacts.
- Issues, branches and PRs are the human surface; nothing here changes that.
- KEDA has a documented path from queue depth to runners, so the scheduler is not speculative.
