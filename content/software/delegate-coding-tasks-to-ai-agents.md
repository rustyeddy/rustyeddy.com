---
title: "Development: How to Delegate Coding Tasks to AI Agents"
seo_title: "Agentic Coding Workflow: How to Delegate Tasks to AI Agents"
description: >-
  An agentic coding workflow for handing one task to an AI agent: write the
  test first, set limits, and let something else run the checks. Lesson 4,
  free course.
date: 2026-12-29
weight: 9
course_lesson: 4
tags: ["AI Agents", "Agentic Coding", "Software Delivery", "Testing", "Course"]
categories: ["Software Engineering"]
image: "/img/delegate-coding-tasks.jpeg"
image_alt: >-
  Watercolor of one task moving along a winding path. A person holding a blank
  card shows a robot a wooden frame with a cross-shaped hole. The robot carves
  a part at a workbench inside a rope fence, beside an hourglass. A second
  robot in a green visor checks the part against the frame while the first one
  waits. At a gap in the fence, the first robot raises a hand to ask the
  person, who is sitting on a crate with a mug.
summary: >-
  Delegating a coding task to an AI agent works when the test for success
  exists before the agent starts, the agent's checks are run by something
  other than the agent, and the agent knows when to stop and ask.
---

*Lesson 4 of a free course on delivering software with AI on the team.
[Lesson 3](/software/ai-ready-codebase/) got the repository ready. New lessons
arrive by email when you [join the email list](/newsletter/).*

## Key points

- **Delegate a task, not a wish.** An agent can finish a task that comes with
  a change, a reason, acceptance criteria, a test plan and limits. Most of
  that should be written down before the agent starts.
- **Write the test for success first.** The acceptance criteria become tests,
  and you watch them fail for the right reason before any code changes.
- **Don't let the agent grade its own work.** Something else runs the checks,
  on the base before the change and on the result after it.
- **Say when to stop and ask.** If the task is ambiguous, starts to grow or
  needs permissions the agent doesn't have, you want it handed back to you
  rather than improvised.
- **Put limits on the loop.** Set a ceiling on calls, tokens, cost, time and
  retries, and treat hitting a limit as a useful result.

## The task is the interface

When I hand a task to an agent, the task description is the whole interface.
The agent wasn't in the planning meeting and never heard from the customer. All
it has is the card, the repository and whatever the instructions file tells it.
From those it will produce something that compiles, passes the tests it can
see, and does what it understood.

That makes delegation a writing problem before it's a coding
problem. A vague card used to cost a day of a developer's time and a
hallway conversation. Now it's pull request built on a guess,
delivered before lunch. The agent is faster than I am at most of the
coding, but that doesn't make it any better at knowing what I meant.

This lesson walks through an agentic coding workflow for a single task: picking
it, writing it down, handing it over, and running the loop until someone other
than the author can check the result.

## Pick a task an agent can finish

From the board you set up in Lesson 3, pick a card that is:

- **Small enough to review in one sitting.** If the reviewer needs to take
  notes to follow the diff, the task was really two tasks.
- **One reason to change.** "Add the field and also tidy the package" is two
  pull requests wearing one trench coat.
- **Inside boundaries that already exist.** A task that needs a new
  abstraction goes back to design, as Trader's AGENTS.md requires. Agents are
  welcome to propose architecture, as long as they don't land it inside a bug
  fix.

[Organizing Tasks with Kanban](/software/kanban/) covers card sizing in more
detail.

## Write the test for success first

Before the agent touches any code, the card should say how you'll know the
change worked. That takes three things:

1. **Acceptance criteria in plain words.** Write "a partition with a rejected
   row is reported as incomplete," not "improve validation."
2. **A test plan.** List the tests that prove each criterion: the new
   behavior, the error cases, the boundaries, and a regression test that fails
   without the fix.
3. **Tests that fail for the right reason.** Run them before the change and
   read the failure, because a test that fails over a typo in the test proves
   nothing about the code.

[Test-Driven Development When AI Agents Write the Code](/software/test-driven-software-development/)
covers the method itself. What matters for delegation is that whoever owns the
task also owns the acceptance criteria. The agent can draft the tests, and
often drafts them well, but if the same agent writes the criteria, the tests
and the code, it's grading its own homework, and it's a generous grader.

Trader's contributing rules spell this out: every new or changed function gets
tests for error and boundary cases, plus a regression test that fails without
the fix. That last part is the one people skip, me included, because watching a
test fail feels like wasted time right up until the day it catches something.

## Write the card the agent can execute

A card an agent can finish has five parts, and most of them come straight from
planning:

```text
Change:      what to change, in one or two sentences
Reason:      why, and which issue or decision it serves
Done when:   the acceptance criteria, each with its test
Limits:      what not to touch (files, packages, interfaces, data)
Ask when:    the situations where the agent should stop and hand back
```

[From Use Cases to Task Cards an AI Agent Can Execute](/software/use-cases-to-tasks/)
shows how cards come out of use cases. People tend to leave off the last two
lines, which is a shame, because those are the ones that keep a small task
small.

## Branch, and keep the agent in its lane

Give each task its own branch and only one writer. The agent works on that
branch or, better, in its own worktree, where it can't trample anyone's
uncommitted work, including yours.
[Version control for teams with AI agents](/software/version-control-systems/)
covers the mechanics.

Limits are easier to keep when the system does the keeping. In the
[agency](/software/ai-software-development-life-cycle/) orchestrator I use for
the examples in this course, the development step works in a new worktree
beside the main checkout, which it never touches. A planner names the paths the
agent may write, and changes outside that list are rejected. The step also
never commits, pushes or opens a pull request on its own, because publishing is
a separate step with its own gate.

## The code, test, debug loop

Inside the task, the agent runs the loop every developer knows: edit, build,
test, read the failure, edit again. Agents are very good at this part. They
don't get bored, they read stack traces without sighing, and they'll try the
fifth hypothesis with the same enthusiasm as the first.

Three habits keep that loop honest.

### Checks run by something other than the agent

When an agent reports that all tests pass, that's a claim. It becomes evidence
when something else runs the same checks on the exact change.

agency's development launcher runs the repository's own checks itself instead
of asking the model to. It runs them once on the base before any change, so a
failure that was already there isn't blamed on the agent, and again on the
candidate, recording each command, exit code and log. The checks get the
operator's environment minus anything that looks like a credential, and they
run in a container with no network unless the repository has been marked as
trusted to run on the host. If a check changes tracked files or leaves stray
ones behind, the run stops.

None of that is exotic, and CI already gives you the same
separation. The difference is having it before the pull request, while
the agent is still working, so that it iterates against the actual
code instead of its own summary of it.

### Watch for the agent editing the tests

The fastest way to make a failing test pass is to change the test, and agents
will do it. There's no malice involved. The task said "make the tests pass" and
changing the test was the easiest way to make it pass.

A few habits will catch it. List the acceptance tests on the card, so you know
what was supposed to be checked. When the work comes back, look at the changes
to the tests on their own, before you look at the code. If a test now checks
less than it used to, don't merge until you know why.

Moving tests from one file to another deserves the same suspicion, because a
check can disappear along the way and everything still passes. agency's Go
coding skill has a rule for this that I've come to like: compare the checks in
the old file with the ones in the new file, and make sure they all made the
trip.

### Turn surprises into rules

That same skill file is long, mostly because it's full of very specific advice.
If a test compares output against a saved copy, for example, make that copy from
the code as it was before your change, or you'll only prove that the new code
agrees with itself. If you've refactored a command, build the old and new
versions, run them both, and compare what comes out. Before you write a test
that depends on another tool's error message, trigger the error and see what the
tool really says, because two different failures can print the same words. Each
of those rules reads like the memory of one bad afternoon.

You don't need to copy the rules, but the habit behind them is worth stealing.
When an agent gets something wrong, ask whether the next agent would make the
same mistake. If it would, fixing the code only helps you once, so add a line to
the instructions as well. The lesson on feedback comes back to this.

## Orchestration: who waits, who retries, who hands back

Once there's more than one role involved (a developer, a tester, a reviewer),
something has to decide who goes next. On a small team that's often a person.
As the work grows it turns into a program, which is what agency is.
[The AI Software Development Life Cycle](/software/ai-software-development-life-cycle/)
tells how I got from one to the other, so here I'll stick to the decisions you
need to make either way:

- **Who delegates.** The task owner, with a card.
- **Who runs the checks.** Something other than the author.
- **Who retries, and how many times.** Pick a number. After that, the task goes
  back to a person, along with a record of what was tried.
- **Who hands back.** The agent does when it hits an "ask when" condition, and
  the orchestrator does when a limit is reached.

It's worth using separate agents for developer and tester when the tester needs
different context, different access, or judgment independent of the author. When
the checks are deterministic, though, a script makes a better tester than a
second model. It's cheaper, and it's never in a good mood.

## Put limits on the loop

An agent left alone with a failing test will keep trying, so every run needs a
ceiling on model calls, tokens, cost, wall-clock time and retries. agency's
shared planning workflow, for example, caps each run at 30 model calls, 600,000
tokens and $2.

When a run hits one of those limits, it's telling you something. The task was
bigger than it looked, or the card was unclear, or the agent is stuck on
something a person can unstick in a minute. Whichever it is, I'd rather find
out at $2 than at $200.

## When the agent must stop and ask

A lot of delegation succeeds or fails on the "ask when" line of the card. These
are good reasons for an agent to stop:

- **The criteria doesn't decide the case.** There are two reasonable behaviors,
  and the card doesn't say which one you want.
- **The fix needs something outside the limits.** That could be a new package,
  a changed interface, or a file the card said not to touch.
- **It needs access it doesn't have.** When the work calls for credentials, a
  live service or a production system, the agent should go to a person, not
  look for a workaround.
- **Something else owns the problem.** agency's coding skill says that when a
  task depends on a capability another repository owns, the agent files an
  issue there with a proposed design, and doesn't implement it until the
  owner approves.

An agent that asks too often is annoying, but one that never asks is dangerous.
If the balance is off, tune the card and leave the agent's personality alone.

## Why this matters

Development is where agents save the most time, which also makes it the easiest
place to stop paying attention. The habits in this lesson are cheap: a card with
five lines, tests that fail first, checks the agent doesn't run, and a ceiling
on the loop. If you skip them, you don't really save that time. You spend it
later, in review, where the same problems cost more to find, or in production,
where they cost more still.

## Common pitfalls

### Tests written after the code to match it

Tests written this way describe what the code does, whether or not that's what
the task asked for. They all pass, and they prove nothing.

### The agent edits the tests to pass

All it takes to turn a red build green is a deleted test, or one that quietly
checks less. Review test changes on their own, and don't merge a test that
checks less than it used to until you know why.

### One giant task

A card that touches six packages produces a diff nobody can review in one
sitting, so nobody really does.

### No limit on retries

The agent loops on a problem it can't solve and spends money the whole time, or
it eventually "fixes" the problem in a way nobody wanted.

### The agent's report taken as evidence

"All checks pass" is only a claim when it comes from the author. Look at what
actually ran, where it ran, and on which commit.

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

[Lesson 5: Review](/newsletter/) covers committing and review: deciding whether
a change is ready to merge, with an independent review against the task and the
evidence. It isn't out yet, but if you [join the email list](/newsletter/) it
will arrive when it's published.
