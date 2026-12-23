---
title: "The AI Software Development Life Cycle: What Agents Do and What People Decide"
seo_title: "AI Software Development Life Cycle: Stages, Gates and Who Decides"
description: >-
  The AI software development life cycle, stage by stage: what agents can do,
  the gate at each stage, who decides, and a real orchestrator as the example.
date: 2026-12-23
weight: 6
tags: ["Software Delivery", "AI Agents", "SDLC", "Engineering Management", "agency"]
categories: ["Software Engineering"]
summary: >-
  A stage-by-stage map of the software development life cycle when AI agents
  do part of the work: what each stage produces, the gate it has to pass, who
  makes the call, and how agency, an open-source orchestrator I'm building,
  handles each one today.
---

*A companion to [Lesson 1: The Software Delivery Loop](/software/delivery-loop/).
Lesson 1 is the map. This article goes one level down, stage by stage, and
introduces the orchestrator I'll use as the worked example for the rest of the
course.*

## Key points

- **The life cycle doesn't change when AI joins the team.** Intake, planning,
  development, validation, review, merge, release and operations are all still
  there. What changes is how fast work arrives at each gate.
- **Every stage has a gate, and every gate has an owner.** Agents can do most of
  the work between gates. Deciding that a gate is passed is a person's job or a
  deterministic check's job, never the job of the agent that did the work.
- **Evidence beats self-report.** An agent saying "tests pass" is a claim. A
  check run by something other than the agent, on the exact commit, is
  evidence.
- **[agency](https://github.com/rustyeddy/agency) is my running example.** It's
  an open-source Go orchestrator that takes a GitHub issue through planning,
  development and review with agents doing the work and the gates kept. It is
  early, and below I separate what works today from what is still design.

## What "AI software development life cycle" means here

The phrase gets used for two different things.

One is the life cycle of an **AI or machine-learning system**: collecting data,
training a model, evaluating it, deploying it and monitoring drift. That's a
real discipline, but it isn't this article.

The other is the ordinary **software development life cycle with AI agents on
the team**: the same stages your team already runs, with models drafting
plans, writing code, running checks and reviewing changes. That's what this
article covers, for the people accountable for what ships: tech leads,
engineering managers and small-company CTOs.

Most of what ranks for this topic today comes from vendors describing their own
tools. They're useful for seeing what's possible. What they tend to skip is the
question a lead actually has to answer: *at each stage, who decides the work is
good enough to move on, and on what evidence?*

## The stages, the gates and who decides

Here is the life cycle as I run it, with AI in it. Each row is a stage. The
gate is what must be true to leave it.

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

Two patterns stand out in that table.

First, **agents do their best work inside a stage, between gates.** Drafting a
plan, writing code, running the fix loop and reading a diff are all things
models do well and fast.

Second, **the gates are where a small team keeps control.** Several of them are
better handled by deterministic automation than by any model: CI, branch
protection, pinned commits and digests. The rest are judgment calls, and those
belong to a person who will answer for the result.

Lesson 1 makes the same point with two loops. This table is the same idea
written out per stage, so you can check your own process against it.

## Why an orchestrator at all

You can run this life cycle by hand: open an agent session, paste the issue,
review what comes back, run the checks yourself, open the pull request. Most
teams start there, and it's the right place to start.

It stops scaling for three reasons:

1. **Gates get skipped under speed.** When an agent produces a change every few
   minutes, "I'll check it properly later" becomes the process.
2. **Nobody can say what anything cost.** Which model did which step, how many
   tokens, how many retries, and did the result hold up?
3. **The agent's own report becomes the evidence.** "All tests pass" in a chat
   window is not the same as a check that ran on the commit you're merging.

An orchestrator fixes this by taking the control flow away from the agents.
The design principle I'm building agency around is simple: **the controller is
deterministic, and models make bounded judgments inside it.** The controller
decides what state an issue is in, which role runs next, what that role may
read and write, and whether its result is backed by evidence. No model
authorizes a merge or a release.

Roles are logical, not necessarily separate agents: Planner, Developer,
Validator, Reviewer, Documentor and Merger. Each role can use a different model
or provider, chosen in this order: **correctness first, then cost, then
speed.** Correctness is a gate, not a weight. A model that can't pass a stage's
exit criteria isn't a candidate, however cheap it is.

## Following one issue through agency today

This section describes agency at commit
[`228ab69`](https://github.com/rustyeddy/agency/commit/228ab6969cf0c8c0e3c150011dd6a07aa42a92ac)
(December 22, 2026). It is moving fast, so check the
[repository](https://github.com/rustyeddy/agency) for the current state.

agency has two parts. The `agency` command, written in Go, is a workflow
engine: it runs a team of agents described in a JSON file, with limits on
model calls, tokens and cost, and journals every step. The SDLC launcher is a
set of scripts that start development, review, merge and cleanup runs for
GitHub issues and pull requests. The launcher is being ported into the Go
command one step at a time.

### Planning: read-only, with a budget

The plan workflow reads a GitHub issue and the repository at a pinned base
commit, and returns a scope, acceptance checks, risks and steps:

```sh
agency run --runtime model --journal ~/agency-journal \
  --config workflows/sdlc/workflow.json \
  --workflow plan --repo ~/src/project --issue 12
```

It is read-only by construction. It writes no file, posts nothing to GitHub and
runs none of the repository's code. Its tools read git objects at full commit
SHAs, never the working tree, so uncommitted edits can't leak in. The shared
workflow caps each run at 30 model calls, 600,000 tokens, 40 tool calls and $2.
The result goes to the terminal and the journal, and **a person decides what
to do with it.** That's the planning gate.

### Development: isolated, checked by something other than the agent

Development creates a new worktree beside your checkout, on a new branch from
the verified base commit. Your own checkout is never switched or edited.

Before the agent changes anything, a planner picks which files it may read and
at most 32 paths it may write. agency rejects any write outside that scope.

The repository's own checks run twice: on the base before any change, and on
the candidate after. **The launcher runs them, not the model**, and records the
command, exit code and log for each. If a check changes tracked files or leaves
stray files behind, the run stops. Checks run in a container with no network,
or on your machine only if you've marked that repository as trusted.

Development never commits, pushes or opens a pull request. That's a separate
step.

### Review: a verdict tied to evidence

The review workflow reviews a pull request at one pinned head commit and
returns findings and one of three verdicts: `BLOCKED`, `INCOMPLETE` or
`NO BLOCKERS`.

The detail I care most about: **a review that couldn't read its evidence can't
say "no blockers."** If a read of the diff fails or is cut off, the verdict is
downgraded to `INCOMPLETE`. A missing file or a pull request with no CI is an
answer, and it counts as a successful read. A tool that failed is not.

The repository's rules for the review are read from the base branch, not from
the pull request, so a pull request can't change the rules it's reviewed under.

### Publish, merge and clean up: gated writes

Publishing commits the tested diff and opens a draft pull request, but only
when you pass the digest of the exact candidate you previewed. Merging goes
through a helper pinned to a commit SHA, and it stops if the reviewer's approval
no longer applies to the current head. Cleanup previews what it would remove
and refuses inputs that changed since the preview.

Each of those is the same pattern: **preview, pin, then act only on what was
previewed.**

### What isn't built yet

An honest list, as of the commit above:

- **The state machine is a design, not code.** The scripts each keep their own
  checkpoints today. A single durable state machine across the whole life cycle
  is proposed in the repository's docs.
- **The Go port is in progress.** The first slice of development in Go (an
  approved-plan record and worktree start) merged on December 22. The rest of
  the launcher follows one command at a time.
- **Model routing has gaps.** The design runs Claude-model work through the
  Claude Code subscription with an API fallback, and OpenAI-model work through
  Codex with an API fallback. The launcher doesn't fully follow that yet.
- **Release and operations aren't automated.** By design, a merged pull request
  doesn't imply a release, and operations feed back as new issues.

That's why it's a good example for this course rather than a product to adopt:
you can watch each stage get built, see where the gates sit and why, and see
what breaks.

## How this compares to AWS's AI-DLC

The most visible branded version of this idea is AWS's
[AI-Driven Development Life Cycle](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)
(AI-DLC), published in July 2025. It reorganizes the life cycle into three
phases (Inception, Construction and Operations), replaces sprints with short
cycles it calls bolts, and has the whole team validate the AI's proposals
together in sessions it calls mob elaboration and mob construction.

Where we agree: AI should be a collaborator inside the process, not an
autocomplete bolted onto it, and people make the critical decisions.

Where a small team should be careful: in AI-DLC as AWS describes it, the main
check on the AI is the team validating its proposals together, in real time. That works when the whole team can
gather around every unit of work. A two-to-five-person team can't do that for
every change. It needs gates that hold when nobody is watching: checks the
agent can't run for itself, commits pinned before review, and writes that only
happen on a previewed digest. People then spend their attention on the
decisions that need judgment.

## Why this matters

Your team's throughput at the gates sets your delivery speed, not the agents'
speed between them. If planning approval, review and release decisions are
slow or unclear, faster agents only make the queue in front of them longer.

Writing the gates down, per stage, with an owner for each, is the cheapest
improvement most teams can make. Automating them with an orchestrator comes
later, once you know which gates you actually use.

## Common pitfalls

### Letting the agent's report stand in for evidence

"I ran the tests and they pass" from the agent that wrote the change is not a
gate. Have something else run the checks, on the exact commit, and keep the
log.

### Giving the coding agent the keys

An agent that can push, approve and merge can skip every gate in the table
without anyone noticing. Give it a worktree and a write scope. Keep publishing
and merging as separate steps it can't take by itself.

### Reviewing a moving target

A review of a pull request whose head has moved since the review is a review of
something else. Pin the commit before reviewing, and treat any push after
approval as a new review.

### Automating the gates before you know them

An orchestrator encodes your process. If the process is unclear, you'll
automate the confusion. Run the stages by hand with the table above first,
then automate the gates you trust.

## Next

[Lesson 1: The Software Delivery Loop](/software/delivery-loop/) is the map this
article fills in. Later lessons use agency for their examples as it develops.
New lessons arrive by [email](/newsletter/).
