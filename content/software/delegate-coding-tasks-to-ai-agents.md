---
title: "Development: How to Delegate Coding Tasks to AI Agents"
seo_title: "How to Delegate Coding Tasks to AI Agents (with Tests First)"
description: >-
  Lesson 4 of a free course: hand one coding task to an AI agent with a test
  for success written first, then run the code, test, debug loop safely.
date: 2026-12-23
draft: true
weight: 9
course_lesson: 4
tags: ["AI Agents", "Agentic Coding", "Software Delivery", "Testing", "Course"]
categories: ["Software Engineering"]
summary: >-
  Delegating a coding task to an AI agent works when the test for success
  exists before the agent starts, the agent's checks are run by something
  other than the agent, and the agent knows when to stop and ask.
---

*Lesson 4 of a free course on delivering software with AI on the team.
[Lesson 3](/software/ai-ready-codebase/) got the repository ready. New lessons
arrive by email when you [join the email list](/newsletter/).*

## Key points

- **Delegate a task, not a wish.** A task an agent can finish has a change, a
  reason, acceptance criteria, a test plan and limits. Most of that is
  written before the agent starts.
- **Write the test for success first.** The acceptance criteria become tests
  that fail for the right reason before any code changes.
- **The agent doesn't grade its own work.** Something other than the agent
  runs the checks, on the base before the change and on the result after it.
- **Say when to stop and ask.** Ambiguity, scope creep and missing
  permissions are reasons to hand the task back, not to improvise.
- **Put limits on the loop.** Calls, tokens, cost, time and retries all get a
  ceiling, and hitting one is a result, not a failure to hide.

## The task is the interface

When I hand a task to an agent, the task description is the whole interface.
The agent wasn't in the planning meeting. It didn't hear the customer. It has
the card, the repository and whatever the instructions file tells it, and
from those it will produce something that compiles, passes the tests it can
see, and does what it understood.

That makes delegation a writing problem before it's a coding problem. A vague
card used to cost a day of a developer's time and a hallway conversation. Now
it costs a confident pull request built on a guess, delivered before lunch.
The agent is faster than I am at most of the coding. It is not faster at
knowing what I meant.

This lesson is about one task: picking it, writing it down, handing it over,
and running the loop until someone other than the author can check the
result.

## Pick a task an agent can finish

From the board you set up in Lesson 3, pick a card that is:

- **Small enough to review in one sitting.** If the reviewer needs to take
  notes to follow the diff, the task was two tasks.
- **One reason to change.** "Add the field and also tidy the package" is two
  pull requests wearing one trench coat.
- **Inside boundaries that already exist.** A task that needs a new
  abstraction goes back to design, as Trader's AGENTS.md requires. Agents may
  propose architecture; they don't get to land it inside a bug fix.

[Organizing Tasks with Kanban](/software/kanban/) covers card sizing in more
detail.

## Write the test for success first

Before the agent touches code, the card says how you'll know it worked:

1. **Acceptance criteria in plain words.** "A partition with a rejected row
   is reported as incomplete," not "improve validation."
2. **A test plan.** Which tests prove each criterion: the new behavior, the
   error cases, the boundaries, and a regression test that fails without the
   fix.
3. **Tests that fail for the right reason.** Run them before the change and
   read the failure. A test that fails because of a typo in the test proves
   nothing about the code.

[Test-Driven Development When AI Agents Write the Code](/software/test-driven-software-development/)
covers the method itself. The delegation point is narrower: the person who
owns the task owns the acceptance criteria. The agent can draft the tests,
and often drafts them well, but if the same agent writes the criteria, the
tests and the code, it's grading its own homework, and it's a generous
grader.

Trader's contributing rules make this concrete: every new or changed
function gets tests for error and boundary cases, plus a regression test
that fails without the fix. The last part is the one people skip, me
included, because watching a test fail feels like wasted time right up until
the day it catches something.

## Write the card the agent can execute

A card an agent can finish has five parts. Most of them come straight from
planning:

```text
Change:      what to change, in one or two sentences
Reason:      why, and which issue or decision it serves
Done when:   the acceptance criteria, each with its test
Limits:      what not to touch (files, packages, interfaces, data)
Ask when:    the situations where the agent should stop and hand back
```

[From Use Cases to Task Cards an AI Agent Can Execute](/software/use-cases-to-tasks/)
shows how cards come out of use cases. The two lines people leave off are
the last two, and they're the ones that keep a small task small.

## Branch, and keep the agent in its lane

One task, one branch, one writer. The agent works on its own branch, or
better, in its own worktree, so it can't trample anyone's uncommitted work,
including yours. [Version control for teams with AI agents](/software/version-control-systems/)
covers the mechanics.

Limits are easier to keep when the system keeps them. In the
[agency](/software/ai-software-development-life-cycle/) orchestrator I use for
the examples in this course, the development step works in a new worktree
beside the main checkout, which it never touches. A planner names the paths
the agent may write, and changes outside that list are rejected. The step
never commits, pushes or opens a pull request on its own; publishing is a
separate, gated step.

## The code, test, debug loop

Inside the task, the agent runs the loop every developer knows: edit, build,
test, read the failure, edit again. Agents are very good at this part. They
don't get bored, they read stack traces without sighing, and they'll try the
fifth hypothesis with the same enthusiasm as the first.

Three things keep that loop honest.

### Checks run by something other than the agent

An agent that reports "all tests pass" is making a claim. A check run by
something else, on the exact change, is evidence.

agency's development launcher runs the repository's own checks itself, not
through the model: once on the base before any change, so a failure that was
already there isn't blamed on the agent, and again on the candidate. It
records each command, exit code and log. The checks get the operator's
environment minus anything that looks like a credential, and they run in a
container with no network unless the repository has been marked as trusted
to run on the host. If a check changes tracked files or leaves stray ones
behind, the run stops.

None of that is exotic. It's the same separation CI gives you. The point is
to have it before the pull request, while the agent is still working, so the
agent iterates against real evidence instead of its own summary of it.

### Watch for the agent editing the tests

The fastest way to make a failing test pass is to change the test. Agents
know this. They don't do it out of malice; they do it because the task said
"make the tests pass" and the test was the shortest path.

Ways to catch it: keep the acceptance tests in the card, review test changes
separately from code changes, and treat a weakened assertion as a blocking
finding. agency's Go coding skill adds a rule I've come to like: when tests
move between files, diff the old assertions against the new ones, because
migrating tests loses assertions silently.

### Turn surprises into rules

That same skill is long, and most of its length is specific: freeze golden
output from the base branch, not from your change; prove a refactored
command behaves the same by building old and new binaries and comparing
their output; capture a tool's real error messages before writing a test
that depends on them, because two different failures can print the same
words. Each of those reads like the memory of one bad afternoon.

That's the habit worth copying. When an agent gets something wrong in a way
the next agent would too, fix the instructions, not just the code. The
lesson on feedback comes back to this.

## Orchestration: who waits, who retries, who hands back

Once there's more than one role (a developer, a tester, a reviewer),
something has to decide who goes next. For a small team that's often a
person. As the work grows, it becomes a program, which is what agency is.
[The AI Software Development Life Cycle](/software/ai-software-development-life-cycle/)
tells how I got from one to the other, so I'll stick to the decisions you
need either way:

- **Who delegates.** The task owner, with a card.
- **Who runs the checks.** Something other than the author.
- **Who retries, and how many times.** A bounded number, then the task goes
  back to a person with what was tried.
- **Who hands back.** The agent, when it hits an "ask when" condition, and
  the orchestrator, when a limit is reached.

When to use separate agents for developer and tester: when the tester needs
different context, different access, or judgment independent of the author.
When the checks are deterministic, a script is a better tester than a second
model. It's cheaper, and it's never in a good mood.

## Put limits on the loop

An agent left alone with a failing test will keep trying. Every run needs
ceilings: model calls, tokens, cost, wall-clock time, retries. agency's shared
planning workflow, for example, caps each run at 30 model calls, 600,000
tokens and $2.

Hitting a limit isn't a failure to hide. It's information: the task was
bigger than it looked, the card was unclear, or the agent is stuck on
something a person can unstick in a minute. Any of those is cheaper to find
out at $2 than at $200.

## When the agent must stop and ask

The "ask when" line on the card is where delegation succeeds or fails. Good
reasons to stop:

- **The criteria don't decide the case.** Two reasonable behaviors, and the
  card doesn't say which.
- **The fix needs something outside the limits.** A new package, a changed
  interface, a file the card said not to touch.
- **It needs access it doesn't have.** Credentials, a live service, a
  production system. The answer is a person, not a workaround.
- **Something else owns the problem.** agency's coding skill says that when a
  task depends on a capability another repository owns, the agent files an
  issue there with a proposed design, and doesn't implement it until the
  owner approves.

An agent that asks too often is annoying. An agent that never asks is
dangerous. Tune the card, not the agent's personality.

## Why this matters

Development is where agents save the most time, which makes it the easiest
place to stop paying attention. The habits in this lesson are cheap: a card
with five lines, tests that fail first, checks the agent doesn't run, and a
ceiling on the loop. Skipping them doesn't save that time. It moves it to
review, where the same problems cost more to find, or to production, where
they cost more still.

## Common pitfalls

### Tests written after the code to match it

The tests describe what the code does, not what the task asked for. They
pass, and they prove nothing.

### The agent edits the tests to pass

A weakened assertion or a deleted case turns a red build green. Review test
changes on their own and treat weakened assertions as blocking.

### One giant task

A card that touches six packages produces a diff nobody can review in one
sitting, so nobody really does.

### No limit on retries

The agent loops on a problem it can't solve and spends money doing it, or
eventually "fixes" it in a way nobody wanted.

### The agent's report taken as evidence

"All checks pass" from the author is a claim. Check what actually ran, where,
and on which commit.

## A delegation card

```text
Task card (issue, owner, date)

Change:
Reason (issue or decision):

Done when (each criterion, with its test):
-

Test plan:
[ ] New behavior    [ ] Error cases    [ ] Boundaries
[ ] Regression test that fails without the fix

Limits (do not touch):
-

Ask when:
- The criteria don't decide a case
- The change needs something outside the limits
- It needs access it doesn't have

Run limits: calls ___  tokens ___  cost ___  time ___  retries ___
Checks run by: ______ (not the author), on base and candidate
```

## Next

Lesson 5 covers committing and review: deciding whether a change is ready to
merge, with an independent review against the task and the evidence. It
arrives by [email](/newsletter/) when it's published.
