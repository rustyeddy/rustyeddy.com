---
title: "The Software Delivery Loop: From Idea to Production and Back, with AI on the Team"
description: >-
  Lesson 1 of a free course: the delivery loop and the developer task
  loop inside it, where AI agents fit, and the decisions that stay
  with people.
date: 2026-12-04
weight: 5
course_lesson: 1
image: "/img/the-two-loops.jpeg"
image_alt: >-
  Watercolor illustration of software delivery as an infinity loop
  drawn as a race track. The left loop, labeled build, many trips per
  release, holds the developer task loop: define the task, implement,
  build and test, integrate, and review, with defining the task and
  review marked as decisions a person makes. The right loop, labeled
  run and learn, one trip per release, runs through deliver,
  production, feedback, planning and design. A signpost at the
  crossing marks the release decision, made by a person.
tags: ["Software Delivery", "AI Agents", "Software Engineering", "Engineering Management", "Course"]
categories: ["Software Engineering"]
summary: >-
  Software delivery runs as two loops: the project's delivery loop,
  and the developer task loop that runs inside it many times per
  release. AI agents do most of their work in the inner loop. People
  decide what goes in and whether what comes out is accepted.
aliases:
  - /software/agile-software-development/
---

*Lesson 1 of a free course on delivering software with AI on the team.
New articles arrive by email when you [join the email list](/newsletter/).*

## Key points

Delivering software is not a linear race from beginning to end; it is
done in cycles, or loops. Specifically, two loops, one inside the other:

1. **The delivery loop** is the project's loop: decide what to build, design
   it, set up how the team works, build it, deliver it, run it, and learn
   from production what to do next.
2. **The developer task loop** runs inside development, once per task:
   understand the task, implement it, build and test, review, revise, and
   integrate.

AI agents now can do much of the work inside the task loop, and they
do it fast, really fast. That makes the points where a person decides
matter even more than before, definitely not less:

- **A person decides what goes into the loop.** Which problem, which task,
  and what "done" means.
- **A person decides whether what comes out is accepted.** Passing checks is
  evidence of correctness, but it should never be the substitute for a
  human decision.
- **The loop doesn't stop at the merge.** Delivery, production and feedback
  are where most of the cost and risk live, and agents speed up none of them
  on their own.

The rest of this course is six more lessons that follow the delivery loop. This
lesson is the map. For the path a single change takes, stage by stage, with
the gate at each stage and who decides, see the companion article
[The AI Software Development Life Cycle](/software/ai-software-development-life-cycle/).

## The infinity loop, with its left side opened up

Most teams have seen the DevOps "infinity loop": plan, code, build, test,
release, deploy, operate, monitor, and around again. It is a fair picture of
a project, and nothing in this course contradicts it. It just skips the part
where most of the work now happens.

What it leaves out is the loop inside "code." Every change goes around
a smaller loop of its own, many times per release, and that inner loop
is where AI agents now do a lot of their work. A diagram that shows
only the outer loop doesn't show where some of the most important work
lives, where a person checks it, or who decides it's good enough to
keep.

The illustration at the top of this page is the infinity loop with that
left side opened up. The right side, run and learn, goes around once per
release. The left side, build, goes around once per task, many times per
release. The blue stops are decisions a person makes. The signpost where
the two sides cross is the release decision.

## The delivery loop

Each activity answers one question. The activities overlap and repeat:
for example you will revisit design after production teaches you
something, and testing starts long before anything is delivered. Again,
this is not a one-time pass or a waterfall; a small team may go around
several times in an afternoon.

**Planning: what problem are we solving?** Who the customer is, what outcome
they need, and how you'll know you delivered it. This is also where you
decide what the first release does *not* include. [Use cases](/software/use-cases/)
are one way to write user goals down before anyone designs a solution.

To embrace a popular (if well-worn) term, you'll determine what the
*minimum viable product* (MVP) is going to be, or, broken down further,
the *minimum viable feature*.

[Lesson 2](/software/requirements-gathering-with-ai/) covers planning.

**Design: how should we solve it?** Non-functional requirements, security,
architecture, and the decisions worth recording so the next person (or
agent) knows why. Design ends in work someone can execute:
[task cards an agent can finish](/software/use-cases-to-tasks/).
[Lesson 3](/software/ai-ready-codebase/) covers recording those decisions and enforcing them.

**Setup: how will the team work?** Roles, decision authority, the
repository, CI, test strategy, the definition of done, and the instructions
every person and agent follows. You bootstrap this once and keep adjusting it. See
[AGENTS.md and CLAUDE.md for Teams](/software/writing-agent-instructions/)
for the agent side. [Lesson 3](/software/ai-ready-codebase/) covers this
too, as preflight prep.

**Developing: how do we build and verify it?** The task loop, below.
[Lesson 4](/software/delegate-coding-tasks-to-ai-agents/) covers
development, and [Lesson 5](/software/ai-code-review-checklist/) covers review.

**Delivering: how does it reach customers?** Acceptance tests,
documentation, versioning, deployment and rollback. A change isn't delivered
until a customer can use it. See the
[release process checklist](/software/release-process/).
[Lesson 6](/software/deploying-ai-generated-code-to-production/) covers delivery.

**Production: how do we keep it working?** Monitoring, incidents, patches.
This is the part demos skip, and where the software spends most of its
life. After all, successful software takes on a life well beyond the
demo, and nobody demos a pager going off at 3 a.m.
[Lesson 6](/software/deploying-ai-generated-code-to-production/) covers this
along with delivery.

**Feedback: what did we learn?** Bugs, requests, usage data, retrospectives.
Feedback is what turns the line from idea to production into a loop: it
decides what the next round of planning works on.
[Lesson 7](/software/ai-bug-triage/) covers feedback.

A proof of concept can skip most of this, and that's fine as long as
everyone knows it's a proof of concept.
[Proof of Concept vs. Production](/software/proof-of-concept-vs-production/)
covers how to tell the two apart and promote a demo on purpose.

## The developer task loop

Inside developing, every task goes around this loop:

1. **Define the task.** What to change, what "done" looks like, and how it
   will be checked. *A person decides this*, even when an agent drafted it.
2. **Implement.** A person or an agent writes the change.
3. **Build and test.** The project's own checks run, the same way every time.
4. **Review and accept.** Someone other than the author reads the change and
   decides whether it does what the task asked. *A person decides this.*
5. **Revise.** If review finds a problem, the change goes back around.
6. **Integrate.** The accepted change merges, and the delivery loop picks it
   up.

Agents are good at steps 2, 3 and 5, and they run them quickly. The two
decisions in steps 1 and 4 are where a team keeps control of what it ships.
Hand those to the same agent that does the work, and nobody is checking
anything. The author is grading its own homework, and it's a generous grader.
[Peer Review When AI Agents Write Some of the Code](/software/peer-review/)
covers what that review should look like.

Don't tell anyone, but we can have different models review code: for
example, Copilot/GPT can review code written by Claude. That doesn't
let the human off the hook.

### A real example from this site

This website runs on the same loop, with AI agents drafting many of the
changes. In November 2026 an agent drafted a search-optimization change to
one article: a new title and description. The task was clear, the change
was small, and every automated check passed. It was reviewed and merged.

The new title claimed the code ran "the same for backtests and live
trading." The change was confident, well formatted, and *wrong*. The
Trader it described, the rebuild, had no live trading at the time.
The old Trader did place orders in an OANDA demo account, but that
code had been archived.

> Trader had gone through a rewrite because these exact principles
> were not followed. I had allowed the agents to pretty much do
> whatever they wanted and the repo had gotten out of control. That
> story is coming up later in this lesson.

The checks couldn't catch that, because nothing in a build or a link
check knows what the project actually does. It was caught the next
day, and not by a check: a separate rewrite of the same article,
written against the project's current code, had to be merged on top
of it. Reconciling the two exposed the false claim, and the article
was corrected.

Two lessons came out of it, and both are about managing the project
effectively.

- **Passing checks is not acceptance.** Checks cover what someone thought to
  automate. Whether a claim is true about your product is a judgment the
  reviewer has to make.
- **Review needs someone who knows the system.** A quick read of a small
  change can pass anything that looks reasonable. What caught it was a
  comparison of the claim against the code.

In a similar vein, we'll see later that a 100% pass rate on *unit
tests* doesn't ensure a properly running system. It's a great
indicator that the supporting code is solid, but it cannot verify that
the program does what it needs to do.

## Following Trader through both loops

[Trader](/projects/trader/), my Go framework for FX strategy research, is the
primary example in this course. Alongside it I'll use
[agency](https://github.com/rustyeddy/agency), my open-source orchestrator, to
show what I'm learning about managing a team of AI agents.
[RedEye](/projects/redeye/) and [OttO](/projects/otto/) may turn up from time
to time.

Here is one real trip around Trader's delivery loop. Facts are as of
`trader@0090b0b` (December 2026); Trader is mid-rebuild, so details will
move.

- **The Rub.** The trip starts here, because Trader already had a
  past. A review of the repository in October 2026 found the
  architecture "more complex than its current operational maturity
  warrants": about 79 Go packages, 172,000 lines of Go (75,000 of
  them outside the tests), and 74 decision records. It ran
  backtests and studies, placed orders, printed account summaries, and
  traded in an OANDA demo account, which uses the same API as a
  real-money account at a different URL.

  AI agents had written much of that code quickly. Each individual
  hunk of code was fine; the agents had been productive. That turned
  out to be the problem.

  Each hunk accomplished the task at hand, but we ended up with
  duplicate implementations of basic functionality like fixed-point
  math.

  We also ended up with a system that had all market data going
  through a well designed *DataManager* but other parts of code that
  would circumvent the DataManager altogether.

  Worst of all, we had a broker/account/strategy interface that had
  become so abstract and complex it was difficult to reason about.
  That was my fault: I had started letting the agents take over.

  > I found it is easy to just let an agent get a task done and move
  > on to the next piece. But I had to realize that an agent takes the
  > path of least resistance for the task at hand. It doesn't
  > necessarily build according to the big picture, and the overall
  > elegance of the code was not an agent's priority.

- **Planning - Take 2.** The review recommended selective
  simplification, not a rewrite. I proposed a clean restart instead,
  and after some back-and-forth the reviewer agreed. Refactoring
  75,000 lines of tangled code would have been a buggy, error-prone
  mess and taken far more energy than starting clean, and I didn't
  want to refactor all that code.

  The plan was a restart from a small, executable design. Market data
  comes first, as its own milestone, because every result depends on
  it. The not-in-this-release list is written down: real-money
  execution is not scheduled, and more data providers and timeframes
  wait until a concrete use case needs them.

  Some limits were known and planned from the start, and the bid/ask
  spread is one. Backtests now include the spread when the data has
  bid/ask prices. Some historical data doesn't, and for that data the
  spread has to be simulated, if we want it at all.

- **Design.** The biggest decision drew lines through the project.
  Research, analysis, strategies and the custom AI agents moved to a
  separate repository, Strategies.

  The strategies are built against Trader's public SDK and run as
  separate programs that talk to a Trader server, and experiment
  results go to an archive called Portfolio. The Strategies repo is
  private, and not because there's a money machine hidden in it.

  Trader is an engine for testing ideas efficiently and executing
  strategies; it makes no claim to have found an edge or make anybody
  rich.

  Strategy agents can ask for a trade, but they cannot size, approve
  or place orders. Lesson 3 covers how to set limits like that.

  Smaller decisions get recorded as ADRs too. One came from a generic
  config loader that quietly started accepting the broker API token
  from a file, against the rule that secrets live only in the
  environment. ADR-078 now keeps every security rule in one place, so
  the next change can't contradict one by accident.

- **Setup.** The old code moved to `_archive/` as a donor, to be
  ported or referenced one layer at a time instead of carried over
  wholesale.

- **Developing.** Agents still implement much of the work. A person
  defines the work and approves every merge, but that approval is mostly
  about direction: is this where the project should be going? Line-by-line
  checking is left to tests and to reviews by other models. It's an honest
  arrangement rather than a heroic one.

- **Delivering.** `make build` stamps every binary with the version `git
  describe` reports, and a user's guide documents each command.
- **Production.** For a research tool, production is real data: downloading
  years of broker candles, building canonical bars, and running
  `trader data audit` to report gaps and every rejected row.
- **Feedback.** What the audits and backtests turn up goes back into
  planning for the next milestone.

The agents did a lot of this work, and they did it fast. The decisions
that kept it honest were all made by a person: asking for a review,
choosing to restart rather than refactor, cutting scope instead of
adding to it, writing the deferrals down, and treating a passing test
suite as evidence rather than a verdict.

This process has been eye-opening. It really is a paradigm shift: from
a software engineer sitting at a desk iterating through code, compile,
test, debug loops most of the time, to overseeing projects. On a
project of significant size and complexity, what matters is staying on
top of the architecture and direction while everything moves at high
speed.

How I got from one agent writing code to a process with a check at
every stage is its own story, mistakes included:
[The AI Software Development Life Cycle, Learned the Hard Way](/software/ai-software-development-life-cycle/).

## Why this matters

When agents make the task loop fast, the delivery loop doesn't speed up to
match. Changes pile up waiting for review. Features merge that nobody planned
how to deliver. Production problems arrive faster than the team can learn from
them.

The fix isn't to slow the agents down. It's to make sure every
activity in the outer loop has an owner, and that the two decisions in
the inner loop are made by someone who can be held to them.

## Common pitfalls

### Treating the loop as a waterfall

"We'll do security after design is done" turns a loop into a one-way
trip, and the problems arrive late and become expensive. Checking each
change before it moves on is fine; every activity can still come back
around.

### Letting the author accept its own work

An agent that writes a change and then reviews it hasn't been reviewed.
Neither has a person who approves code they asked an agent to write without
reading it.

### Stopping at the merge

A merged change isn't delivered, and a delivered change isn't working until
production says so. Teams that measure only merges measure the cheap part.

### Measuring the inner loop's speed

"The agent closes ten tasks a day" says nothing about whether customers got
anything. No customer has ever asked how many tasks your agent closed.
Watch how long an idea takes to reach production, and what production
teaches you.

## How to use this course

The course follows the loop in seven lessons, counting this one. Some cover
more than one activity, and the last one ends with the whole course on one
page. You can use it two ways:

- **Starting a new project:** work through the lessons in order, and build
  each piece as you go.
- **Assessing a project you already run:** read the lesson for the activity
  that hurts most, and fill in the gaps there first. Most teams under
pressure have a strong developing step and weak delivering, production and
feedback steps. That's not a coincidence: developing is the fun part.

Either way, tailor it. A two-person team with low-risk software needs far
less ceremony than a team whose software moves money or flies on aircraft.
The process serves the project, not the other way around.

### Your first step: a one-page project baseline

Pick one real project to work through the course with, and fill in the
[project baseline worksheet](/downloads/project-baseline-worksheet.pdf)
(also as a [printable web page](/downloads/project-baseline-worksheet.html)).
It takes about fifteen minutes: the problem, who it's for, what success looks
like, where things stand today, who is on the team (people and agents), and
one next action. Where you don't know something, write "unknown." That's a
finding, not a failure.

## Next

[Lesson 2: Planning](/software/requirements-gathering-with-ai/) covers the
problem, the customer, success criteria, and scoping a first release so it can
actually ship. The deeper articles linked above cover parts of each activity.
