---
title: "The AI Software Development Life Cycle, Learned the Hard Way"
seo_title: "AI Software Development Life Cycle: A Real Example"
description: >-
  A real AI software development life cycle example: how I went from one
  coding agent to an orchestrator, and the gate each SDLC stage needs.
date: 2026-12-23
weight: 6
tags: ["Software Delivery", "AI Agents", "SDLC", "Engineering Management", "agency"]
categories: ["Software Engineering"]
image: "/img/ai-sdlc-four-steps.jpeg"
image_alt: >-
  Watercolor cartoon of four scenes along a winding path. A robot builds
  something at a workbench. A second robot inspects a part through a
  magnifying glass. A frazzled person runs with a clipboard, dropping
  papers. The same person stands calmly in front of a closed garden gate
  while robots work behind it.
summary: >-
  The AI software development life cycle as I actually learned it: one agent
  writing code, then a second agent reviewing it, then merging and cleanup
  run by hand, and finally agency, an open-source orchestrator that keeps the
  gates for me. With the stage-by-stage map I ended up with.
---

*A companion to [Lesson 1: The Software Delivery Loop](/software/delivery-loop/).
Lesson 1 describes the process. This is the story of how I got there,
mistakes included. It also introduces [agency](https://github.com/rustyeddy/agency),
the orchestrator I'm building to manage a team of AI agents.
[Trader](https://github.com/rustyeddy/trader) is the course's main example;
agency shows how the work gets done.*

This is a real AI software development life cycle example: my own path
from one coding agent to an orchestrator that runs the whole SDLC. I'm
writing it while I'm still working it out. Some of what follows is
settled practice from decades of shipping industrial strength software
that couldn't fail. Some of it (in particular managing AIs) I learned
last month, the expensive way. I'll try to be clear about which is
which.

**What is the AI software development life cycle?** It's the ordinary
software development life cycle (SDLC), from intake and planning
through review, release and operations, with AI agents doing much of
the work inside each stage. The stages don't change. What changes is
how fast work gets done, how much more emphasis goes on reviewing the
work and managing the process, and how much detail a human (me) has to put
into the written process. It also means accurately documenting each gate (as
the AIs like to call them) between each phase, and who, or what,
decides when changes may pass.


## Key points

- **The life cycle doesn't change when AI joins the team.** Intake, planning,
  development, validation, review, merge, release and operations are all
  still there. What changes is how fast work arrives at each gate.
- **Every stage has a gate, and every gate has an owner.** Agents can do most
  of the work between gates. Deciding that a gate is passed is a person's job
  or a deterministic check's job, never the job of the agent that did the
  work.
- **Evidence beats self-report.** An agent saying "tests pass" is a claim. A
  check run by something other than the agent, on the exact commit, is
  evidence.
- **I got here in four steps,** and each one fixed the problem the previous
  one created: one agent, two agents, the whole loop by hand, then an
  orchestrator.

## What "AI software development life cycle" means here

The phrase gets used for two different things. One is the life cycle of an
**AI or machine-learning system**: data, training, evaluation, deployment,
drift. That's a real discipline, and this isn't it.

The other is the ordinary **software development life cycle with AI
agents on the team**, sometimes called the AI SDLC or the agentic
SDLC: the stages your team already runs, with models drafting plans,
writing code, running checks and reviewing changes. That is what this
article is about. It was written for whoever answers for what ships,
including tech leads, engineering managers and small-company CTOs.

Much of what's written about the AI SDLC comes from vendors describing their
own tools. It can be useful, but it tends to skip the question a lead has to
answer: *at each stage, who decides the work is good enough to move on, and
on what evidence?* I skipped it too, at first.

## Step 1: One agent, writing code

I started where most people start: give an agent a task, like write a
unit test, observe and run what it wrote, then move on to the next
task. Shortly after, I'd have the agent write some code. It works, and
it works fast.

That was great! However that introduced a new problem.

By October 2026 my trading research engine, Trader, had grown to
172,000 lines of Go, much of it written by agents. Each change did
what its task asked. Together they had produced duplicate money math,
code that quietly went around its own data manager, and a broker
interface I had trouble reasoning about. An independent review (by
another agent) called the architecture "more complex than its current
operational maturity warrants," which is the polite version. It also
made me feel slightly less stupid and a bit irresponsible at the same
time.

That wasn't the agents' fault. I had let them take over. An agent takes the
shortest path to the task in front of it. Keeping the big picture was my
job, and I had stopped doing it. In November I restarted Trader from a small
design instead of refactoring 75,000 lines of well organized spaghetti.
[Lesson 1](/software/delivery-loop/#following-trader-through-both-loops)
tells that story in full.

**What I learned:** the bottleneck was never writing code. It was deciding
what to build, reviewing with a closer eye to code quality and
continuity, and noticing when the code started drifting.

## Step 2: A second agent to check the first

The obvious fix was review. If one model writes, a different model reviews:
when Claude opens a pull request, GPT reviews it, and the other way round,
with Copilot as an automated first pass on everything. Then I review and
decide if the code does what it should do, and if it adheres to solid
design principles. Those rules are written up in
[Pull Request Merge Best Practices for Human and AI Teams](/software/pull-request-merge-best-practices/).

It helped. It also taught me the limits of reviews. In November an agent's
small, confident change to this site passed every check, was reviewed and
merged, and claimed a Trader feature that didn't exist. Lesson 1 has
[the full story of that change](/software/delivery-loop/#a-real-example-from-this-site).

**What I learned:** passing checks are evidence, not acceptance, and a
reviewer only catches what it knows enough to look for. A second agent
doesn't make the author's work right. It makes the author's work checked.

## Step 3: The whole loop, by hand

With coding and review sorted out, the rest of the loop was still me. So I
wrote it down. In mid-December the first real commits to
[agency](https://github.com/rustyeddy/agency) were skills, one per role: a
Go coder, a reviewer, a merger and a runner to start a run. Each skill was an
operating procedure an agent followed when I invoked it, and I invoked them
in order: develop this issue, review that pull request, merge at the
reviewed head, clean up the worktree.

The procedures were careful. The merge skill, for example, refuses to merge
unless the approval it relies on is still the reviewer's latest decision for
the exact commit being merged. A later fix made the merge helper read every
page of reviews before deciding that, so an approval the reviewer had since
taken back couldn't slip through.

But the thing holding the sequence together was me, remembering what
came next, and not knowing when the process was waiting on me. For example,
the commit log from that week includes messages like "commit it all"
and "much changes," which are not the well-documented changes that a
well-governed process requires.

**What I learned:** written procedures are a big step up from habits. They
still need something other than a tired person to run them in order and to
refuse to skip a step.

## Step 4: agency, an orchestrator that keeps the gates

On December 19 the _Orchestrator_
[agency](https://github.com/rustyeddy/agency) was born.  The design
principle is simple: **a deterministic controller with models making
bounded judgments inside it.** The controller decides what state an
issue is in, which role runs next, what that role may read and write,
and whether its result is backed by evidence. No model authorizes a
merge or a release, keeping me in control, at least in theory.

Roles are logical, not necessarily separate agents: planner,
developer, validator, reviewer, documentor and merger. Each can use a
different model or provider, chosen for correctness first, then cost,
then speed. Correctness is critical, not an adjustable parameter: a
model that can't pass a stage's exit criteria isn't a candidate
however cheap it is. Every run records which model did what, how many
tokens it used, what it cost and how long it took, so "which model is
best for review" becomes a measurement instead of an opinion.

Here's one change moving through agency. Blue is a person deciding, green is
an automatic check and gray is work that a model or a script does.

![One change moving through agency. A model proposes a plan and a person approves it. In the Develop step, one model writes the code, agency runs the repository's checks, and a different model reviews the result, with at most two rounds of fixes. A person says publish, a model reviews the draft pull request at one pinned commit, a person merges that exact commit, and cleanup removes the leftover worktree and branch.](/diagrams/agency-gates.svg)

Here's what works as of
[`cc5f985`](https://github.com/rustyeddy/agency/commit/cc5f98550af28679e6bb8e77b9e0121678df03e7)
(December 24, 2026). It's moving fast, so the
[agency project page](/projects/agency/) keeps the current state.

- **Plan.** Reads a GitHub issue and the repository at a pinned commit
  and returns a scope, acceptance checks, risks and steps. It writes
  nothing, posts nothing and runs none of the repository's code. Each
  run is capped at 30 model calls, 600,000 tokens and $2 (though most
  tasks end up being a few cents). A person decides what to do with
  the plan.
- **Develop.** Starts from a plan a person has approved and works in its own
  worktree, never your checkout. One model writes the code, agency runs the
  repository's own checks, and a different model reviews the result, with at
  most two rounds of fixes. The checks run in a container with no network
  access, or directly on your machine if you've said you trust that
  repository. The result is a commit on a local branch. Develop never pushes
  or merges.
- **Review.** Checks a pull request at one pinned commit and returns one of
  three verdicts: `BLOCKED`, `NO BLOCKERS` or `INCOMPLETE`. `INCOMPLETE` means
  the reviewer couldn't read all of its evidence, so it isn't allowed to say
  "no blockers". The review rules come from the base branch, so a pull request
  can't rewrite the rules it's judged by.
- **Publish, merge and clean up.** These are the steps that change things
  outside the agent's worktree, so by default each one only shows what it
  would do. Nothing happens until a person says go, and that approval covers
  only what they saw. Publish prepares a draft pull request, but only if the
  change is identical to the one that was reviewed. The new Go version stops
  at the preview for now; the older Python script can open the pull request.
  Merge accepts only the exact commit that was approved. Clean up removes the
  leftover worktree and branch, and stops if anything has changed since the
  preview.

The project's own history is the best argument for the gates. One early
piece of the Go version did a single modest thing: create a worktree for an
approved plan. Its pull request still went through five rounds of review
fixes in one day.

One of those rounds added a cleanup step: if creating the worktree failed
partway, delete it. That sounds tidy, but the next round removed the step.
After a failure, the program can't prove the directory is its own, and
deleting what you can't prove you own is how you lose someone's work.

The final version deletes nothing and reports what it left behind. The
reviews took longer than the code, which is roughly the point.

Agency has since started working on itself. The code in
[pull request #54](https://github.com/rustyeddy/agency/pull/54) was written
by one model and reviewed by another in a single Develop run. A person still
decided to merge it.

### What isn't built yet

This list goes out of date quickly, so treat it as a snapshot from
December 24, 2026. The [project page](/projects/agency/) has the latest.

- **The last steps are still moving to Go.** Develop has made the move.
  Publish can only show a preview so far, and merge and cleanup still run on
  the older Python scripts.
- **There's no single state machine yet.** A Develop run can be stopped and
  resumed, but nothing tracks an issue through the whole life cycle. That's
  still a design in the repository's docs.
- **Release and operations aren't automated,** on purpose. A merged pull
  request doesn't imply a release.

That's why agency appears in this course as a work in progress rather
than a complete project. You get to watch each gate get built, and
occasionally watch me find out why it was needed.

## The AI SDLC stage by stage: gates and who decides

Here is the AI software development life cycle as I run it now. Each row is a
stage, and the gate is what must be true to leave it.

The table follows one change from issue to operations. Lesson 1's design and
setup activities aren't rows because they happen around a change, not once
per change. And a gate isn't a one-way door: it checks one change at one
point, and work can always go back around.

| Stage | What agents can do | Gate to leave the stage | Who decides |
|---|---|---|---|
| Intake | Draft the issue from notes or a bug report; flag missing acceptance criteria | The issue states the problem, the scope and observable acceptance criteria | A person  |
| Planning | Read the issue and the code; propose scope, acceptance checks, risks and steps | The plan is approved, or a simple change is allowed to skip one | A person |
| Development | Implement in an isolated worktree; write tests; run the build-test-fix loop | The repository's own checks pass on the exact change, run by something other than the agent | A deterministic check |
| Validation | Map each acceptance criterion to evidence; find gaps | Every acceptance criterion has evidence, not an assertion | A check, then a person for judgment |
| Review | Review the diff at a pinned commit; classify findings as blocking or not | No unresolved blocking findings; a reviewer other than the author has approved | A person (an AI reviewer can assist, not approve alone) |
| Pre-merge | Summarize status; never bypass protections | Required checks pass on the merge result; approvals still apply to the current head | Branch protection and CI |
| Post-merge | Verify the main branch build; clean up worktrees | Main is green; the issue is closed or linked; nothing unmerged is lost | A check, then a person if it fails |
| Release | Draft release notes; build and verify artifacts | The release decision | A person |
| Operations and feedback | Triage alerts and reports into new issues | A new issue re-enters intake | A person |

Agents do their best work inside a stage, between gates. The gates are
where the team keeps control. Several of the gates are better handled
by deterministic automation (a program, script or GitHub settings) than
by any model: CI, branch protection, pinned commits and digests. The
rest are judgment calls, and they belong to someone who will answer
for the result.

## How this compares to AWS's AI-DLC

The best-known branded version of this idea is AWS's
[AI-Driven Development Life Cycle](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)
(AI-DLC), published in July 2025. It reorganizes the life cycle into three
phases (Inception, Construction and Operations), replaces sprints with short
cycles it calls bolts, and has the whole team validate the AI's proposals
together in sessions it calls mob elaboration and mob construction.

We agree on the main thing: AI belongs inside the process, not bolted
onto it, and people make the critical decisions. The difference, I
believe, for a small team is how the checks happen. In AI-DLC as AWS
describes it, the main check on the AI is the team validating its
proposals together, in real time. A two-to-five-person team can't
gather around every change. It needs gates that hold when nobody is
watching: checks the agent can't run for itself, commits pinned before
review, and writes that only happen on a previewed digest. People then
spend their attention on the decisions that need judgment. I learned
that one in step 3.

## Why this matters

Your delivery speed is set by how fast work gets through the gates, not by
how fast agents can produce results. If planning approval, review and release
decisions are slow or unclear, faster agents only make the queue in front of
them longer, or worse start heading down the wrong path really fast.

Writing the gates down, stage by stage, with an owner for each, is the
cheapest improvement most teams can make. Automating them comes later, once
you know which gates you actually use.

## Common pitfalls

### Letting the agent's report stand in for evidence

"I ran the tests and they pass," from the agent that wrote the change,
is not a gate any more than having a criminal organization police
itself. Have something else run the checks, on the exact commit, and
keep the log.

### Giving the coding agent the keys

An agent that can push, approve and merge can skip every gate in the table
without anyone noticing. Give it a worktree and a write scope. Keep
publishing and merging as separate steps it can't take by itself.

### Reviewing a moving target

A review of a pull request whose head has moved since the review is a review
of something else. Pin the commit before reviewing, and treat any push after
approval as a new review.

### Automating the gates before you know them

An orchestrator encodes your process. If the process is unclear, you'll
automate the confusion. Run the stages by hand first, as I did in step 3,
then automate the gates you trust.

## Where to go from here

- **Back:** [Lesson 1: The Software Delivery Loop](/software/delivery-loop/)
  covers the whole process this article comes from. Read it first if you
  haven't.
- **Next:** [Lesson 2: Planning](/software/requirements-gathering-with-ai/) covers gathering requirements
  with AI and deciding what goes in the first release.

Later lessons follow Trader, with agency alongside as it grows. New articles
arrive by [email](/newsletter/).
