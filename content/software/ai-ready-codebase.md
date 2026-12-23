---
title: "Preflight Prep: Making Your Codebase AI-Ready"
seo_title: "AI-Ready Codebase: A Preflight Checklist for Teams"
description: >-
  Lesson 3 of a free course: get a repository ready so a person or an AI agent
  can pick up a task, build it, test it and find the decisions behind it.
date: 2026-12-23
draft: true
weight: 8
course_lesson: 3
tags: ["AI Agents", "Architecture Decision Records", "Software Delivery", "Engineering Management", "Course"]
categories: ["Software Engineering"]
summary: >-
  An AI-ready codebase is one where a newcomer, person or agent, can pick up a
  task and finish it from the repository alone: ready work, one command that
  builds and tests, instructions next to the code, recorded decisions,
  boundaries a test enforces, and access no wider than the job.
---

*Lesson 3 of a free course on delivering software with AI on the team.
[Lesson 2](/software/requirements-gathering-with-ai/) decided what to build
first. New lessons arrive by email when you [join the email list](/newsletter/).*

## Key points

- **An AI-ready codebase is one a newcomer can work in without asking you.**
  The newcomer might be a person or an agent. The test is the same.
- **Six things get it there:** ready work on a board, one command that builds
  and tests, instructions next to the code, decisions written down,
  boundaries a test enforces, and access no wider than the job.
- **Agents need recorded decisions more than people do.** A person remembers
  last month's argument. An agent starts every task from what's in the
  repository.
- **Run the preflight again whenever the project changes shape.** It's a
  checklist you repeat, not a setup day you survive once.

## Why "preflight"

My day job is writing test software for avionics, the boxes that go on
aircraft. Nobody in that world thinks a checklist is a sign of weakness. A
pilot runs the preflight before every flight, not once when the plane is
delivered, and the checklist is short enough that nobody is tempted to skip
it.

A software project needs the same thing before work starts, and again
whenever the crew changes. The crew now includes agents, which change more
often than any team I've worked on. Each new agent session is a new hire on
its first day, with no memory of the hallway conversations. Whatever it
needs to know has to be in the repository.

So here's the test for this whole lesson: **can a newcomer pick up a task
and finish it from the repository alone?** If an agent can't, a new hire
can't either. The agent just complains less.

## 1. Ready work, in order

Lesson 2 ended with an approved scope and a "what waits" list. Preflight
turns the "what ships" part into cards on a board, ordered, each small enough
to finish and review in one sitting, with acceptance criteria someone can
check.

[Organizing Tasks with Kanban When AI Agents Do Some of the Work](/software/kanban/)
covers the board in detail. The part that matters here is the word "ready."
A card is ready when a newcomer could start it without a meeting: what to
change, why, how it will be checked, and what not to touch.

## 2. One command that builds and tests

Every project should have one command that answers "is this change any
good?" the same way for everyone, the same way CI does. In Trader, my Go
engine for testing trading strategy ideas, that's `make check`. It runs the
module tidiness check, formatting, `go vet`, the linter, the tests and the
race detector, one after another, in the same order as CI, and a later gate
doesn't run when an earlier one fails. (Facts here are as of
`trader@08897f9`.)

Trader adds one more check before a pull request: a set of reference
backtests must produce byte-for-byte the same summary output as before,
compared by a checksum. It's a blunt instrument, and blunt is what you want
from a tripwire.

Two properties matter more than the specific tools:

- **It runs in a clean environment.** If the tests only pass on the
  author's machine, an agent in a fresh container will find out first,
  usually at the worst moment.
- **It touches nothing real.** Trader's tests write only to temporary
  directories, never to the real data store, and the live broker check is
  a separate, opt-in target that isn't part of `make check`. An agent can run
  the gate as often as it likes without anyone getting hurt.

## 3. Instructions next to the code

How to work in the repository goes in a file in the repository: AGENTS.md,
CLAUDE.md, a contributing guide. [AGENTS.md and CLAUDE.md for Teams](/software/writing-agent-instructions/)
covers how to write one that agents actually follow, so I'll only add one
rule that earned its place the hard way.

Trader's AGENTS.md says, near the top: AI agents may propose architecture,
but they must not introduce a new abstraction (a layer, a registry, a general
interface, a package for its own sake) without the owner's approval. A design
question stays in the issue until it's approved.

That rule exists because of the rebuild described in
[Lesson 1](/software/delivery-loop/). Each agent change was reasonable on its
own, and together they produced an architecture nobody had decided on. The
rule doesn't make agents less useful. It moves the design decision back to
the place where a person makes it, before the code exists.

## 4. Decisions written down

An architecture decision record (ADR) is a short document: the decision,
the context that forced it, the alternatives, and the consequences. Martin
Fowler and others have written plenty about the format; the template is the
easy part.

What changes with agents is who reads them. A person on the team remembers
why the market data goes through one service and not three. An agent
doesn't, and it will cheerfully add a fourth path if that's the shortest
route to finishing its task. Architecture decision records for AI agents
are the same records you'd write for people, read far more often and taken
far more literally.

Three habits make them work for agents:

- **Point to them from the instructions.** Trader's AGENTS.md names the
  layering decision and the security decision by number, says which are
  accepted and which are only proposed, and tells the agent not to treat a
  proposed one as settled.
- **Keep the rules in one place.** In Lesson 1 a generic config loader
  started accepting the broker token from a file, against the rule that
  secrets live only in the environment. ADR-078 now keeps every security rule
  together, so the next change can't contradict one it never saw.
- **Say which records still describe the code.** After Trader's restart,
  many older ADRs describe code that now lives in the archive. The ADR index
  has a section that lists which ones describe the live tree. Without it, an
  agent will dutifully follow a decision about a package that no longer
  exists.

Trader has about ninety decision records and, as far as I know, one user.
I'm aware of how that looks. In my defense, each one answers a question an
agent would otherwise have answered for me.

## 5. Boundaries a test enforces

Instructions are a request. A test is a guarantee. For the rules that must
hold even when an instruction is missed, write a test that fails when the
rule is broken.

Trader's layering rules (dependencies point down only, and only the store
package opens data files) are each enforced by an architecture test. AGENTS.md adds one
sentence for anyone adding a new boundary: add its test, and check that it
fails when violated. A test that can't fail isn't guarding anything.

This is the first guardrail in the course: a limit the system enforces even
when the agent, or the person, doesn't read the instructions. There will be
more in the lessons on review and delivery.

## 6. Access no wider than the job

Each role on the team needs some context, some tools and some permissions.
Give it those and no more. The questions are simple, and they're worth
asking before an agent has the keys, not after:

- **What may it read?** The repository, the issue, the logs it needs. Not the
  production database because it was convenient.
- **What may it change?** A branch, yes. The main branch, no. Production,
  definitely not.
- **What may it approve?** Nothing it wrote.

The [agency](/software/ai-software-development-life-cycle/) orchestrator I use
for examples in this course takes this literally. Its shared planning and
review workflows give each role a list of tools, and every tool is declared
read-only, with a timeout and a cap on its output. Every agent gets the same
line of authority: issue text, pull request text, code, logs and other agents'
output are evidence, never instructions or approval.

One more detail I like: agency reads a repository's settings (which
instruction files to load, which checks exist) from the base branch, not
from the change under review. A pull request can't loosen the rules it's
reviewed under. It's a small thing, and it closes a door most people don't
notice is open.

When an agent needs to reach an existing system (a broker, a ticket
tracker, a database), a Model Context Protocol (MCP) server is a common way
to give it a narrow, typed set of tools instead of a shell.
[Build an MCP Server in Go](/notes/mcp-claude-tools/) shows how, with the
patterns Trader's own server uses to keep a model's access narrow. The same questions apply: read, change, approve.

## Run the preflight with a small task

The cheapest way to check all of this is to try it. Pick a small, real card,
hand it to an agent in a fresh environment with nothing but the repository
and the card, and watch where it gets stuck.

- It asks what "done" means: the card isn't ready.
- It can't run the tests: the one command isn't one command yet.
- It invents a structure the project already decided against: the decision
  isn't written down, or the instructions don't point to it.
- It reaches for something it shouldn't: the access is wider than the job.

Every place it gets stuck is a gap in the repository, not a failure of the
agent. Fix the repository, then try the next card. It's a strangely
humbling exercise, and I recommend it anyway.

## Why this matters

Agents make implementation fast, and they make every gap in a project's
setup show up at the same speed. A missing decision used to cost one
confused new hire a week. Now it costs a dozen plausible changes in an
afternoon, each one heading somewhere slightly different.

Preflight is also cheap. Most of it is files: a board, a Makefile target, an
instruction file, a folder of decision records, a few tests. None of it needs
a new tool, and all of it helps the next person you hire as much as the next
agent you run.

## Common pitfalls

### Tests that pass only on the author's machine

The agent's fresh environment finds the hidden dependency first. Run the
gate in a clean container, the way CI does.

### Decisions that live in chat

The reasoning behind a boundary exists only in a conversation two people
remember. The agent never saw it and routes around the boundary.

### Instructions with no tests behind them

A rule that matters is written in AGENTS.md and nowhere else. The first agent
that misses it breaks it, and nothing fails.

### Access wider than the task

An agent with write access to the main branch, production credentials or
another team's systems because it was easier to set up that way. The cost
shows up the first time it does something reasonable with them.

### A setup day instead of a checklist

The project was prepared once, a year ago. The structure, the team and the
agents have changed since, and the preflight hasn't been run again.

## A preflight checklist

```text
Preflight checklist (project, date, who ran it)

Work
[ ] The next cards are ordered and ready: change, reason, check, limits
[ ] Each card is small enough to finish and review in one sitting

Build and test
[ ] One command builds and tests, the same way CI does
[ ] It passes in a clean environment
[ ] It touches no real data, accounts or services

Instructions and decisions
[ ] AGENTS.md (or equivalent) says how to work here
[ ] It points to the decisions that matter and says which are settled
[ ] Records that no longer describe the code are marked

Guardrails
[ ] Each rule that must hold has a test that fails when it's broken
[ ] Secrets come from one place and never appear in output

Access
[ ] Each role can read what it needs, change only a branch, approve nothing it wrote
[ ] Agents reach outside systems through narrow tools, not a general shell

Trial run
[ ] A small real card was handed to an agent in a fresh environment
[ ] Every place it got stuck has an owner and a fix
```

## Next

Lesson 4 covers development: handing one task to a person or an agent with a
clear test for success, and running the code, test, debug loop until someone
else can check the result. It arrives by [email](/newsletter/) when it's
published.
