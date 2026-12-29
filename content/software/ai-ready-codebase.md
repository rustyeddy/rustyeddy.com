---
title: "Preflight Prep: Making Your Codebase AI-Ready"
seo_title: "AI-Ready Codebase: A Preflight Checklist for Teams"
description: >-
  Lesson 3 of a free course: get a repository ready so a person or an AI agent
  can pick up a task, build, test and release knowing the decisions behind it.
date: 2026-12-29
weight: 8
course_lesson: 3
tags: ["AI Agents", "Architecture Decision Records", "Software Delivery", "Engineering Management", "Course"]
categories: ["Software Engineering"]
image: "/img/ai-ready-codebase.jpeg"
image_alt: >-
  Watercolor of a person with a clipboard and a robot at the start of a winding
  path. It passes a board of task cards, a workbench machine with a check mark,
  a guidebook and compass on a stump, an open record book with a quill, a low
  stone wall with flags, and a closed door with keys beside it, then goes
  through an open gate to a runway.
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

- **The real test is whether a newcomer can do the work without asking you.**
  The newcomer can be a person or an agent; the question is the same.
- **Six preparations get you there:** ready work on a board, one command that
  builds and tests, instructions next to the code, decisions written down,
  boundaries a test enforces, and access no wider than the job.
- **Agents depend on recorded decisions more than people do.** People
  remember last month's argument; an agent only knows what's in the
  repository.
- **Re-run the preflight whenever the project changes shape.** It's a
  checklist you come back to, not a one-time setup.

## Why "preflight"

My day job is writing _device validation_ (test) software for
avionics systems, the boxes that go on aircraft. Nobody in that world
thinks a checklist is a sign of weakness. Pilots run the preflight before
every flight, even in a plane they flew yesterday, and the list is kept short
enough that there's never a good reason to skip it.

A software project deserves the same treatment before work starts, and again
whenever the crew changes. Now that the crew includes agents, it changes all
the time. Every agent session is a new hire on their first day, one who missed
all the hallway conversations and has only the repository to go on. If
something matters to the work, it has to be written down in there.

So the test I'll keep coming back to in this lesson is a simple one: **can a
newcomer pick up a task and finish it from the repository alone?** If an agent
can't, a new hire probably can't either, though the new hire is more likely to
complain about it.

## 1. Ready work, in order

Lesson 2 ended with an approved scope and a "what waits" list. Preflight
turns the "what ships" part into cards on a board. Put them in order, and
make each one small enough to finish and review in one sitting, with
acceptance criteria someone can check.

[Organizing Tasks with Kanban When AI Agents Do Some of the Work](/software/kanban/)
covers the mechanics of the board. What matters here is the word "ready."
A card is ready when a newcomer could start it without a meeting: what to
change, why, how it will be checked, and what not to touch.

## 2. One command that builds and tests

Every project should have one command that answers "is this change any
good?" the same way for everyone, and the same way CI answers it. In Trader,
my Go engine for testing trading strategy ideas, that command is `make check`.
It runs the module tidiness check, formatting, `go vet`, the linter, the
tests and the race detector in order, matching CI. A later gate doesn't
run when an earlier one fails. (Facts here are as of `trader@08897f9`.)

Trader adds one more check before a pull request: a set of reference
backtests must produce byte-for-byte the same summary output as before,
compared by a checksum. That's a blunt instrument, which is exactly what you
want from a tripwire.

Two properties matter more than the specific tools:

- **It runs in a clean environment.** If the tests only pass on the
  author's machine, an agent in a fresh container will find out first.
  Usually at the worst moment.
- **It touches nothing real.** Trader's tests write only to temporary
  directories and never to the real data store. The live broker check is a
  separate, opt-in target outside `make check`. An agent can run the gate
  as often as it likes without anyone getting hurt.

## 3. Instructions next to the code

If there's a right way to work in your repository, write it down in the
repository, whether that's in AGENTS.md, CLAUDE.md or a contributing guide.
I've covered how to write one that agents actually follow in
[AGENTS.md and CLAUDE.md for Teams](/software/writing-agent-instructions/), so
here I'll stick to a single rule from Trader, one I learned the hard way.

Near the top of Trader's AGENTS.md, it says that AI agents may propose
architecture, but they must not introduce a new abstraction (a layer, a
registry, a general interface, a package for its own sake) without the owner's
approval. Until that approval comes, the design question stays in the issue.

The rule came out of the rebuild I described in
[Lesson 1](/software/delivery-loop/), where every change the agents made was
reasonable on its own, and together they added up to an architecture nobody had
decided on. Agents are still just as useful with the rule in place, but now a
person makes the design decision, and makes it before the code exists.

## 4. Decisions written down

An architecture decision record (ADR) is a short document: the decision,
the context that forced it, the alternatives, and the consequences.
[Martin Fowler](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html)
and others have written plenty about the format; the template is the easy part.

What changes with agents is who reads them. A person on the team remembers
why the market data goes through one service and not three. An agent
doesn't, and if the shortest route to finishing its task is a fourth path,
it will cheerfully take that path. Architecture decision records for AI
agents are the same records you'd write for people, only read far more
often and taken far more literally.

Three habits make them work for agents:

- **Point to them from the instructions.** Trader's AGENTS.md names the
  layering decision and the security decision by number, says which are
  accepted and which are only proposed, and tells the agent not to treat a
  proposed one as settled.
- **Keep the rules in one place.** In Lesson 1 a generic config loader
  started accepting the broker token from a file, against the rule that
  secrets live only in the environment. ADR-078 now keeps every security
  rule together, so the next change can't contradict one it never saw.
- **Say which records still describe the code.** After Trader's restart,
  many older ADRs describe code that now lives in the archive. The ADR index
  has a section listing which ones describe the live tree. Without it, an
  agent will dutifully follow a decision about a package that no longer
  exists.

Trader has about ninety decision records and, as far as I know, one user.
I'm aware of how that looks. In my defense, each one answers a question an
agent would otherwise have answered for me.

## 5. Boundaries a test enforces

However well you write the instructions, they're still only a request, and
sooner or later somebody will miss one. If a rule has to hold even then, back
it up with a test that fails when the rule is broken.

Trader's layering rules work this way (dependencies point down only,
and only the store package opens data files). Each rule is enforced by
an architecture test. AGENTS.md also asks anyone who adds a new
boundary to add a test for it, and to check that the test really does
fail when the boundary is violated. It's an easy step to skip, and a
test that can't fail isn't guarding anything.

This is the first guardrail in the course, meaning a limit the system
enforces whether or not the agent, or the person, read the
instructions. There will be more of them in the lessons on review and
delivery.

## 6. Access no wider than the job

Each role on the team needs some context, some tools and some permissions.
Give it what it needs and no more. The questions are simple, and they're worth
asking before an agent has the keys rather than after:

- **What may it read?** The repository, the issue, the logs it
  needs. But don't give it the production database just because it was
  convenient.
- **What may it change?** A branch, yes. The main branch, no. Production,
  definitely not.
- **What may it approve?** Nothing it wrote.

The [agency](/software/ai-software-development-life-cycle/) orchestrator I use
for examples in this course takes this literally. Its shared planning and
review workflows give each role a list of tools, and every tool is declared
read-only, with a timeout and a cap on its output. Every agent gets the same
line of authority: issue text, pull request text, code, logs and other agents'
output are evidence, never instructions or approval.

Agency also reads a repository's settings (which instruction files to load,
which checks exist) from the base branch, not from the change under review.
A pull request can't loosen the rules it's reviewed under. It's a small
detail, and it closes a door most people don't notice is open.

![What an agent may read, change and approve. Settings on the base branch supply the rules it works under. The issue, pull request text, code, logs and other agents' output are evidence, never orders. The agent has only the tools its role needs and, if its role allows, may change a working branch. A person approves before anything reaches the main branch.](/diagrams/agent-access.svg)

When an agent needs to reach an existing system (a broker, a ticket
tracker, a database), a Model Context Protocol (MCP) server is a common way
to give it a narrow, typed set of tools instead of a shell.
[Build an MCP Server in Go](/notes/mcp-claude-tools/) shows how, with the
patterns Trader's own server uses to keep a model's access narrow. The same questions apply: read, change, approve.

## Run the preflight with a small task

The cheapest way to find out whether any of this worked is to try it. Pick a
small, real card and hand it to an agent in a fresh environment, with nothing
but the card and the repository, then watch where it gets stuck. Each kind of
trouble points back to one of the preparations:

- If it asks what "done" means, the card wasn't ready.
- If it can't run the tests, your one command isn't one command yet.
- If it invents a structure the project already decided against, either the
  decision isn't written down or the instructions don't point to it.
- If it reaches for something it shouldn't, its access is wider than the job.

It's tempting to blame the agent, but treat every one of these as a gap in the
repository. Fix the gap, then try the next card. It's a humbling exercise, and
I recommend it anyway.

## Why this matters

Agents make implementation fast, and the gaps in a project's setup now show up
just as fast. A decision nobody wrote down used to cost one confused new hire a
week. Now it can cost you a dozen plausible changes in an afternoon, each one
heading somewhere slightly different.

The good news is that preflight is cheap. Apart from the board, most of it is
files you keep in the repository: a Makefile target, an instruction file, a
folder of decision records and a few tests. You don't need a new tool for any
of it, and the next person you hire will get as much out of it as the next
agent you run.

## Common pitfalls

### Tests that pass only on the author's machine

There's usually a hidden dependency that nobody notices until an agent starts
from a fresh environment and trips over it. Run the gate in a clean container,
the way CI does, and you'll find it before the agent does.

### Decisions that live in chat

If the reasoning behind a boundary exists only in a conversation two people
remember, the agent has no way of knowing about it. It sees something in the
way of finishing its task and routes around it.

### Instructions with no tests behind them

When a rule that matters is written in AGENTS.md and nowhere else, the first
agent to miss it will break it. Nothing fails, so you don't hear about it
until someone happens to notice.

### Access wider than the task

An agent ends up with write access to the main branch, production credentials
or another team's systems because it was easier to set up that way. You pay for
the shortcut the first time the agent does something perfectly reasonable with
them.

### A setup day instead of a checklist

Somebody prepared the project once, a year ago, and nobody has run the
preflight since. Meanwhile the structure, the team and the agents have all
changed, so what the repository tells a newcomer may no longer be true.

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

[Lesson 4: Development](/newsletter/) covers handing one task to a person or an
agent with a clear test for success, and running the code, test, debug loop
until someone else can check the result. It isn't out yet, but if you
[join the email list](/newsletter/) it will arrive when it's published.
