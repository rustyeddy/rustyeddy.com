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
summary: >-
  The AI software development life cycle as I actually learned it: one agent
  writing code, then a second agent reviewing it, then merging and cleanup
  run by hand, and finally agency, an open-source orchestrator that keeps the
  gates for me. With the stage-by-stage map I ended up with.
---

*A companion to [Lesson 1: The Software Delivery Loop](/software/delivery-loop/).
Lesson 1 is the map. This is how I learned to draw it, and it introduces
agency, the orchestrator I'll use for examples in the rest of the course.*

This is a real AI software development life cycle example: my own path from
one coding agent to an orchestrator that runs the whole SDLC. I'm writing it
while I'm still working it out. Some of what follows is settled practice from
decades of shipping software that couldn't fail. Some of it I learned last
month, the expensive way. I'll try to be clear about which is which.

**What is the AI software development life cycle?** It's the ordinary
software development life cycle (SDLC), from intake and planning through
review, release and operations, with AI agents doing much of the work inside
each stage. The stages don't change. What changes is how fast work reaches
each gate between them, and who, or what, decides it may pass.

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

The other is the ordinary **software development life cycle with AI agents
on the team**, sometimes called the AI SDLC or the agentic SDLC: the stages
your team already runs, with models drafting plans, writing code, running
checks and reviewing changes. That's this article, written for whoever answers for what ships: tech leads, engineering
managers and small-company CTOs.

Most of what ranks for this phrase today is vendors describing their own
tools. Useful, but they tend to skip the question a lead actually has to
answer: *at each stage, who decides the work is good enough to move on, and
on what evidence?* I skipped it too, at first.

## Step 1: One agent, writing code

I started where most people start: give an agent a task, read what it wrote,
move on to the next task. It works, and it works fast. That turned out to be
the problem.

By October 2026 my trading research engine, Trader, had about 79 Go
packages, 172,000 lines of Go and 74 decision records. Agents had written
much of it. Each change did what its task asked. Together they had produced
two implementations of fixed-point money math, a well-designed data manager
that other code quietly went around, and a broker interface abstract enough
that I had trouble reasoning about it. An independent review called the
architecture "more complex than its current operational maturity warrants,"
which is the polite version.

That wasn't the agents' fault. I had let them take over. An agent takes the
shortest path to the task in front of it. Keeping the big picture was my
job, and I had stopped doing it. In November I restarted Trader from a small
design instead of refactoring 75,000 lines of tangle.
[Lesson 1](/software/delivery-loop/#following-trader-through-both-loops)
tells that story in full.

**What I learned:** the bottleneck was never writing code. It was deciding
what to build and noticing when it drifted.

## Step 2: A second agent to check the first

The obvious fix was review. If one model writes, a different model reviews:
when Claude opens a pull request, GPT reviews it, and the other way round,
with Copilot as an automated first pass on everything. Then I review and
decide. Those rules are written up in
[Pull Request Merge Best Practices for Human and AI Teams](/software/pull-request-merge-best-practices/).

It helped. It also taught me the limits of review. In November an agent
changed the title of an article on this site to claim the code ran "the same
for backtests and live trading." The change was small, every check passed,
and it was reviewed and merged. It was also wrong: Trader had no live
trading at the time. Nothing in a build or a link check knows what a project
actually does, and a quick review of a small, confident change passes almost
anything. It came out the next day, when another rewrite of the same page
had to be reconciled with it.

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

But the thing holding the sequence together was me, remembering what came
next. The commit log from that week includes messages like "commit it all"
and "much changes," which is not what a well-governed process writes about
itself.

**What I learned:** written procedures are a big step up from habits. They
still need something other than a tired person to run them in order and to
refuse to skip a step.

## Step 4: agency, an orchestrator that keeps the gates

On December 19 agency became a Go program. The design principle is simple:
**the controller is deterministic, and models make bounded judgments inside
it.** The controller decides what state an issue is in, which role runs
next, what that role may read and write, and whether its result is backed by
evidence. No model authorizes a merge or a release.

Roles are logical, not necessarily separate agents: planner, developer,
validator, reviewer, documentor and merger. Each can use a different model or
provider, chosen for correctness first, then cost, then speed. Correctness is
a gate, not a weight: a model that can't pass a stage's exit criteria isn't a
candidate however cheap it is. Every run records which model did what, how
many tokens it used, what it cost and how long it took, so "which model is
best for review" becomes a measurement instead of an opinion.

Here's what works as of
[`228ab69`](https://github.com/rustyeddy/agency/commit/228ab6969cf0c8c0e3c150011dd6a07aa42a92ac)
(December 22, 2026). It's moving fast, so check the
[repository](https://github.com/rustyeddy/agency) for the current state.

- **Plan.** Reads a GitHub issue and the repository at a pinned commit and
  returns a scope, acceptance checks, risks and steps. It writes nothing,
  posts nothing and runs none of the repository's code, and each run is
  capped at 30 model calls, 600,000 tokens and $2. A person decides what to
  do with the plan.
- **Develop.** Works in a new worktree beside your checkout, which is never
  touched. A planner picks at most 32 paths the agent may write, and agency
  rejects anything outside them. The repository's own checks run before and
  after the change, run by the launcher rather than the model, in a
  container with no network unless you've marked the repository as trusted.
  Develop never commits, pushes or opens a pull request.
- **Review.** Reviews a pull request at one pinned commit and returns
  `BLOCKED`, `INCOMPLETE` or `NO BLOCKERS`. A review that couldn't read its
  evidence can't say "no blockers": a failed or cut-off read downgrades it to
  `INCOMPLETE`. The review rules come from the base branch, so a pull request
  can't rewrite the rules it's judged by.
- **Publish, merge and clean up.** Each previews first and acts only on what
  was previewed: publishing needs the digest of the exact candidate, merging
  is pinned to a commit, and cleanup refuses inputs that changed since the
  preview.

The project's own history is the best argument for the gates. The first
slice of the Go development step does one modest thing: create a worktree
for an approved plan. Its pull request went through five rounds of review
fixes in a single day. At one point a round added a rollback
that deleted the new worktree if checkout failed. The next round took it
out again, because after a failure the program can't prove it owns that
directory, and deleting what you can't prove you own is how you lose
someone's work. The final version deletes nothing and reports what it left
behind. The reviews took longer than the code, which is roughly the point.

### What isn't built yet

- **The state machine is a design, not code.** Today each step keeps its own
  checkpoints. One durable state machine across the whole life cycle is
  proposed in the repository's docs.
- **The move to Go is in progress.** The rest of the launcher follows one
  command at a time, each removed only after its Go version has worked on
  real issues.
- **Model routing has gaps.** The plan runs Claude-model work through the
  Claude Code subscription and OpenAI-model work through Codex, each with a
  pay-per-token fallback. Not every step follows that yet.
- **Release and operations aren't automated,** on purpose. A merged pull
  request doesn't imply a release.

That's why agency is a running example for this course rather than something
I'd ask you to adopt. You get to watch each gate get built, and occasionally
watch me find out why it was needed.

## The AI SDLC stage by stage: gates and who decides

Here is the AI software development life cycle as I run it now. Each row is a stage, and the gate is
what must be true to leave it.

| Stage | What agents can do | Gate to leave the stage | Who decides |
|---|---|---|---|
| Intake | Draft the issue from notes or a bug report; flag missing acceptance criteria | The issue states the problem, the scope and observable acceptance criteria | A person |
| Planning | Read the issue and the code; propose scope, acceptance checks, risks and steps | The plan is approved, or a simple change is allowed to skip one | A person |
| Development | Implement in an isolated worktree; write tests; run the build-test-fix loop | The repository's own checks pass on the exact change, run by something other than the agent | A deterministic check |
| Validation | Map each acceptance criterion to evidence; find gaps | Every acceptance criterion has evidence, not an assertion | A check, then a person for judgment |
| Review | Review the diff at a pinned commit; classify findings as blocking or not | No unresolved blocking findings; a reviewer other than the author has approved | A person (an AI reviewer can assist, not approve alone) |
| Pre-merge | Summarize status; never bypass protections | Required checks pass on the merge result; approvals still apply to the current head | Branch protection and CI |
| Post-merge | Verify the main branch build; clean up worktrees | Main is green; the issue is closed or linked; nothing unmerged is lost | A check, then a person if it fails |
| Release | Draft release notes; build and verify artifacts | The release decision | A person |
| Operations and feedback | Triage alerts and reports into new issues | A new issue re-enters intake | A person |

Agents do their best work inside a stage, between gates. The gates are where
a small team keeps control, and several of them are better handled by
deterministic automation than by any model: CI, branch protection, pinned
commits and digests. The rest are judgment calls, and they belong to someone
who will answer for the result.

## How this compares to AWS's AI-DLC

The best-known branded version of this idea is AWS's
[AI-Driven Development Life Cycle](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)
(AI-DLC), published in July 2025. It reorganizes the life cycle into three
phases (Inception, Construction and Operations), replaces sprints with short
cycles it calls bolts, and has the whole team validate the AI's proposals
together in sessions it calls mob elaboration and mob construction.

We agree on the main thing: AI belongs inside the process, not bolted onto
it, and people make the critical decisions. The difference is how the checks
happen. In AI-DLC as AWS describes it, the main check on the AI is the team
validating its proposals together, in real time. A two-to-five-person team
can't gather around every change. It needs gates that hold when nobody is
watching: checks the agent can't run for itself, commits pinned before
review, and writes that only happen on a previewed digest. People then spend
their attention on the decisions that need judgment. I learned that one in
step 3.

## Why this matters

Your delivery speed is set by how fast work gets through the gates, not by
how fast agents work between them. If planning approval, review and release
decisions are slow or unclear, faster agents only make the queue in front of
them longer.

Writing the gates down, stage by stage, with an owner for each, is the
cheapest improvement most teams can make. Automating them comes later, once
you know which gates you actually use.

## Common pitfalls

### Letting the agent's report stand in for evidence

"I ran the tests and they pass," from the agent that wrote the change, is
not a gate. Have something else run the checks, on the exact commit, and keep
the log.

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

## Next

[Lesson 1: The Software Delivery Loop](/software/delivery-loop/) is the map
this article fills in. Later lessons use agency for their examples as it
grows, mistakes included. New lessons arrive by [email](/newsletter/).
