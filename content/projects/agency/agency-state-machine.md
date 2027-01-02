---
title: "State Machines for AI Agent Workflows: What Changed in agency"
date: 2027-01-01
description: "How agency moved from a list of agents to a state machine, and what that shows about who picks the next step and what has to survive a crash."
draft: true
tags: ["AI Agents", "State Machines", "Software Architecture", "Go", "agency"]
categories: ["Projects", "Software Engineering"]
---

Once AI agents work in more than one step, something has to remember where the
work is and choose what comes next. If nothing clearly owns that job, the
symptoms are familiar: work lost when a process dies, actions that happen
twice, and loops that keep going because nobody told them to stop.

[agency](/projects/agency/) is my open-source orchestrator for AI agents. Its
first engine ran an ordered list of agents. It now has a table of states and
transitions too, because I want it to support workflows beyond software
delivery. This is what changed, what was turned down, and which parts may be
useful to a team that never runs agency.

The details are from
[agency@d20087d](https://github.com/rustyeddy/agency/tree/d20087d), dated
January 1, 2027. The project page describes the code as of December 26, so
this picks up where it stops.

## Key points

- **Agents report outcomes, and the table picks the next state.** An agent can
  say its draft is ready. It can't say where the draft goes.
- **Save the decision before acting on it.** After a crash, an action that may
  already have happened is checked for evidence before it runs again.
- **Every loop gets a limit or a person.**
- **One part is still missing.** `agency develop` and workflows written as JSON
  both run on the durable engine now, and both can be resumed. Steps done by
  separate programs are designed, not built.

## A list of agents goes a long way

The first engine, `internal/workflow`, runs agents in order. Each one gets the
outputs of the agents before it. The run stops at the first failure, and an
agent can stop it by answering `blocked` or `rejected`.

That's the whole idea, and it suits work that only moves forward. It's still
there, behind `agency run`. (The project page calls it the general engine. The
`engine` package described below is a different, newer one.)

Its limits are in the
[architecture document](https://github.com/rustyeddy/agency/blob/d20087d/docs/architecture.md):
no branches, no way back to an earlier agent, and no resuming an interrupted
run. `agency develop` could already resume, but with its own Go code for its
own steps. Another workflow with the same need would have had to write its own.

## Deciding what happens next, separately from doing it

I've described agency's design before as
[a deterministic controller with models making bounded judgments inside it](/software/ai-software-development-life-cycle/#step-4-agency-an-orchestrator-that-keeps-the-gates).
The new engine is that idea in a small Go package.

The decisions behind it are written up in the repository's
[decision records](https://github.com/rustyeddy/agency/tree/d20087d/docs/adr).
ADR 0001, from December 27, says that applications embed a public Go package
and that the command line tool is built from it. The `engine` package followed
on December 28.

At its center is a table of transitions: from a state, on an event, to a state.
A guard can restrict a row. A callback edits a copy of the data and describes
the actions that should follow. The engine
[executes nothing itself](https://github.com/rustyeddy/agency/blob/d20087d/engine/machine.go).

Deciding and committing are also separate. `Decide` proposes a transition
against a revision of the data. `Commit` installs it only if that revision is
still current, so a decision based on old data doesn't get in.

ADR 0004 settles two awkward cases. An event that matches no row is a result,
not an error. Two matching rows are an error.

## Save first, then act

A table says where work should go. It doesn't help much if the only copy of
where the work *is* disappears with the process.

The `engine/durable` package, added December 29, saves the whole instance in
one record per commit, before any action runs (ADRs 0003 and 0007). It uses
files, with no database or message broker to operate.

Each action is marked `started` before it's executed. That mark decides what
happens after a crash:

- **Pending:** the action never started, so it's safe to run.
- **Started:** it may already have happened. The action's adapter has to look
  for evidence first.

The evidence gives one of three answers: done, not done, or ambiguous.
Ambiguous pauses the workflow.

That pause is the cost of the design. Sometimes the work stops and waits when
the action had in fact gone through. The alternative is to guess, and a wrong
guess either repeats the action or skips it. The limit is written down too:
exactly-once effects in an outside system can't be guaranteed.

## agency's own workflow moves over

On December 29 and 30, `agency develop` moved onto the durable engine: starting
a run, coding and fix rounds, checks, review, publishing, revision and merging.
Each part has its own small state machine. There still isn't one machine that
follows an issue from plan to merge.

Review is a good one to look at, because it's a part where work goes backward.
The
[review machine](https://github.com/rustyeddy/agency/blob/d20087d/workflows/sdlc/internal/review_machine.go)
has three states: `awaiting_review`, `reviewing` and `reviewed`. Two of its
rules do most of the interesting work:

- If the pull request's head commit changes, the machine goes back to
  `awaiting_review` and drops the verdict.
- A result that belongs to an earlier request matches no row.

Together they keep a verdict on old code from being applied to new code. No
model has to notice that the review is out of date.

## Turning the table into data

Guards and callbacks are Go functions, so a workflow written in Python or C#
couldn't supply them. ADR 0008, on December 31, makes the table JSON. The
`engine/flow` package validates it and compiles it to the same engine.

Here's the example from the
[engine documentation](https://github.com/rustyeddy/agency/blob/d20087d/docs/event-state-engine.md).
It shows the format, but `agency catalog run` would refuse it today, because
`check-links` is a worker step and workers aren't built yet.

```json
{
  "id": "document-review",
  "version": "1",
  "initial": "drafting",
  "states": {
    "drafting": {
      "do": {"agent": "writer"},
      "on": {"ready": "checking", "blocked": "stopped"},
      "max_visits": 3,
      "exhausted": "stopped"
    },
    "checking": {
      "do": {"worker": "check-links"},
      "on": {"passed": "approval", "failed": "drafting"}
    },
    "approval": {
      "do": {"approval": "release"},
      "on": {"granted": "done", "changes": "drafting"}
    },
    "done": {"end": true},
    "stopped": {"end": true}
  }
}
```

Read it from the top: a writer drafts, a worker checks the links, and a person
approves. A failed check or a request for changes sends the work back to
`drafting`.

![State diagram of the document-review workflow. Work starts in drafting, done by an agent. Ready leads to checking, done by a worker, and blocked leads to stopped. In checking, passed leads to approval, decided by a person, and failed leads back to drafting. In approval, granted leads to done and changes leads back to drafting. A fourth entry to drafting goes to stopped instead.](/diagrams/agency-document-review.svg)

**Each state except an end state has one action,** done by an agent, a worker or a person. The keys
of `on` are the only outcomes it may report. The writer can answer `ready` or
`blocked`, and the table does the rest. An agent can't name a state or give an
approval.

**Late results are ignored.** Every entry to a state gets a new step number,
and a result has to repeat it. An answer from an earlier step doesn't count.

**Loops are bounded.** With `max_visits` at 3, the fourth entry to `drafting`
goes to `stopped` instead. The writer doesn't report that; the table does it. A
definition is refused if it contains a cycle with neither a limit nor an
approval.

**There are no conditions or expressions.** ADR 0008 keeps logic in agents and
handlers, so that the table doesn't grow into a programming language. The cost
is that a decision needing logic has to become a step with its own outcomes.

**Authors and operators control different things.** Workflow authors supply the
steps, agents and skills. The operator's own file decides which provider and
model a role runs on, the limits, and the tools. The
[catalog documentation](https://github.com/rustyeddy/agency/blob/d20087d/docs/catalog.md)
covers that split.

## The alternatives

ADR 0008 turned down three other designs:

- **One application with every workflow in it.** This is the simplest, and
  right for one or two Go workflows. It excludes other languages.
- **Each workflow keeps its own state and calls agency for services.** This is
  simpler for agency, but every workflow would build its own persistence,
  recovery and timers.
- **agency calls each workflow at a URL.** Every workflow would need a
  listener, and calls made while it's down would be lost or need a queue.

Instead of the third option, the design has workers fetch their work from
agency. That part isn't built.

## What runs today, and what doesn't

It's easy to read a design document and come away thinking you've read about a
product, so here's the split.

**What runs.** `agency catalog run` takes a JSON workflow from start to end in
[one process, in the terminal](https://github.com/rustyeddy/agency/tree/d20087d/internal/flowrun).

- Its steps can be agents and approvals. A person types the outcome of an
  approval and may give a reason, which later agents see.
- If a model call times out, a limit is reached or an answer is invalid, the
  run fails. That's never turned into an outcome such as `blocked`.
- A run that reaches an end state is `finished`, not `succeeded`, because
  `stopped` is an end state too.
- Every step is journaled, and `agency metrics --by step` reports tokens and
  cost by step.
- An interrupted or failed run can be resumed. Finished steps and approvals are
  kept, and the run goes on with the workflow, agents and skills it started
  with, even if the files have changed since.

Resuming was added on January 1. It carries out the interrupted step again, which
is safe here because agents' tools are declared read-only and an approval does
nothing by itself. The cost is the repeated model calls. A call that was cut off
may also be missing from the totals.

**What doesn't.**

- A workflow with a worker step is refused.
- Worker processes and their network API are only designed
  (issues [159](https://github.com/rustyeddy/agency/issues/159) and
  [160](https://github.com/rustyeddy/agency/issues/160)).
- `agency serve` is still dry-run only.

## Why this matters

Routing and recovery are design decisions whether or not anyone makes them on
purpose. Left alone, they end up spread across prompts, scripts and somebody's
memory, and you find out what was decided when something breaks.

Four questions bring them into the open for any multi-step agent workflow:

1. Where is the current state written down?
2. Who, or what, can change it?
3. What happens to an action whose result you don't know?
4. What stops each loop?

If an answer is "the agent handles that," it's worth asking what happens on the
day it doesn't.

## Common pitfalls

**Letting the agent choose the next step.** The route is then only as reliable
as the agent's answer. A fixed list of outcomes still leaves it the judgment,
and leaves you the route.

**Recording an action only after it happens.** A crash in between leaves no
sign that it may have happened, so the restart can do it again.

**Treating a timeout as `blocked`.** `blocked` is a judgment about the work. A
timeout says nothing about the work, and routing it as a judgment hides the
failure.

**Accepting a late result.** An old verdict gets applied to new work, and the
record says the new work was reviewed.

**Putting conditions in the table.** Each one looks harmless. Enough of them
and you're maintaining a programming language that nobody meant to design.

## What I would take from this

- Let an agent report an outcome, and keep the decision about what's next out
  of its hands.
- Save the decision before acting on it, and treat an action with an unknown
  result as unknown.
- Give every loop a limit or a person.
- Start with a plain list. Consider a table when work has to go back a step, and
  durable storage when it has to survive an interruption.

For how the gates around these steps came about, read
[The AI Software Development Life Cycle, Learned the Hard Way](/software/ai-software-development-life-cycle/).
For the limits and handoffs inside a single step, see
[How to Delegate Coding Tasks to AI Agents](/software/delegate-coding-tasks-to-ai-agents/).
The code and decision records are in the
[agency repository](https://github.com/rustyeddy/agency).
