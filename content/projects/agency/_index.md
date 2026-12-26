---
title: "agency: An AI Coding Agent Orchestrator in Go"
seo_title: "AI Coding Agent Orchestrator with Human Approval Gates"
date: 2026-12-26
description: >-
  agency is an open-source AI coding agent orchestrator in Go. It takes an
  approved plan to a reviewed pull request, with human approval at each gate.
github: https://github.com/rustyeddy/agency
project_status: Active
tags: ["Go", "AI Agents", "SDLC", "Software Delivery", "agency"]
categories: ["Projects", "Software Engineering"]
---

agency is a Go orchestrator for AI coding agents. A deterministic controller
runs the steps, and models make bounded calls inside it. Its main job is
`agency develop`, which takes a plan you approved for a GitHub issue to a
reviewed draft pull request: one model writes the code, the repository's own
checks run, and a different model reviews the result. A person approves the
plan, the publish and the merge. No model gets a vote on any of those.

The story of how it came about, from one coding agent to this, is in
[The AI Software Development Life Cycle, Learned the Hard Way](/software/ai-software-development-life-cycle/).
This page is the current state of the project.

## Project Status

**Working end to end, still changing daily.** This page describes the code as
of [agency@86a1693](https://github.com/rustyeddy/agency/tree/86a1693)
(December 26, 2026). The project started on December 19 and had about 130
commits a week later, so check the
[repository](https://github.com/rustyeddy/agency) for anything newer.

What works:

- **Plan and review.** Read-only workflows for any repository. Plan reads an
  issue at a pinned commit and proposes a scope, checks, risks and steps.
  Review reads a pull request at a pinned commit and returns `BLOCKED`,
  `NO BLOCKERS` or `INCOMPLETE`.
- **Develop.** `start`, `resume`, `abandon`, `show` and `list` take an
  approved plan to a reviewed commit on a new local branch.
- **Publish, merge and clean up.** Each one shows a preview first and acts
  only on the exact preview you approved. These moved from the old Python
  scripts to Go during December, and the Python launcher was removed on
  December 25.
- **The journal and metrics.** Every run is recorded, and `agency metrics`
  reports on it.

What isn't built yet:

- **One state machine for the whole life cycle.** A develop run can stop and
  resume, but nothing yet tracks an issue from plan to merge as one thing.
  That's a
  [proposed design](https://github.com/rustyeddy/agency/blob/86a1693/docs/workflow-state-machine.md)
  in the repository.
- **Release and operations,** on purpose. A merged pull request doesn't imply
  a release.

## Why This Matters

Agents can already write code faster than most teams can review it. What
decides how fast a team actually ships is the set of gates between "an agent
wrote it" and "it's in production": who approves what, what counts as
evidence, and what happens when a check fails. agency is my attempt to make
those gates explicit and boring, so the speed doesn't come from skipping them.

If you lead a team that's adding agents to its workflow, the design choices
below are the part worth borrowing, whether or not you ever run the code.

## How a Change Flows Through the Approval Gates

Blue is a person deciding, green is an automatic check, and gray is work a
model or a script does.

![One change moving through agency. A model proposes a plan and a person approves it. In the Develop step, one model writes the code, agency runs the repository's checks, and a different model reviews the result, with at most two rounds of fixes. A person says publish, a model reviews the draft pull request at one pinned commit, a person merges that exact commit, and cleanup removes the leftover worktree and branch.](/diagrams/agency-gates.svg)

1. **Plan.** A model reads the issue and the repository and proposes a plan.
   You edit it or throw it out. The plan run writes nothing and posts nothing.
2. **Approve the plan.** `agency develop start` prints the issue, the base
   commit, the checks, the limits, the plan and a digest. Running it again
   with `--approve DIGEST` starts the run. If the plan or the base commit has
   changed since you read it, the run is refused.
3. **Develop.** In a fresh git worktree, Claude Code writes the code, the
   repository's checks run, and Codex reviews the commit. A failed check or a
   blocking finding goes back to the coder, for at most two fix rounds. The
   result is a commit on a local branch. Nothing is pushed.
4. **Publish.** `agency develop publish` previews a draft pull request. With
   `--approve`, it pushes the run's own branch and opens the draft, and does
   nothing else: no comments, no approvals, no edits to the issue.
5. **Review.** A model reviews the pull request at one pinned commit, using
   rules read from the base branch, so a pull request can't rewrite the rules
   it's judged by.
6. **Merge.** You read the pull request. `agency develop merge` previews the
   merge, and with `--approve` it merges only if the head is still the
   approved commit and every check passed.
7. **Clean up.** The run's worktrees and branches are removed, after a
   preview, and only once the run has merged.

## Design Principles

**A preview first, and approval covers only the preview.** Every step that
changes something outside the run's own worktree shows what it would do and
prints a digest. Approval is that digest. If anything it covers changes, the
step refuses and you look again.

**Evidence beats an agent's report.** An agent saying the tests pass is a
claim. agency runs the checks itself and records the result. A reviewer that
couldn't read all of its evidence returns `INCOMPLETE`, never `NO BLOCKERS`.

**One model writes, a different one reviews.** The coder is Claude Code and
the reviewer is Codex, so a blind spot has to be shared by two models from
two companies to get through.

**A model's approval is advice, not permission.** A reviewer's `APPROVE` is
about one commit. Nothing merges except by `merge --approve`, and nothing is
deleted except by merge or `cleanup --approve`.

**Every run has limits.** A develop run defaults to six model calls and two
hours, resumed sessions included. The paid fallback to OpenRouter is off
unless you turn it on for that command, and it requires a dollar cap.

**The journal is append-only, and unknown means unknown.** A provider that
doesn't report its token count gets recorded as unknown, not zero, so the
cost reports don't quietly flatter themselves.

## What Runs Where

From the repository's own
[isolation table](https://github.com/rustyeddy/agency/blob/86a1693/docs/develop.md#what-is-and-is-not-isolated):

| Part | Runs | Can reach |
| --- | --- | --- |
| Coder (Claude Code) | In Podman | The network and its Claude login. File tools only, no shell. |
| Checks | In Podman, no network | The worktree and the repository's git directory, read-only. |
| Checks with `--host-checks` | On your machine, no isolation | Everything you can. They run code no one has reviewed yet. |
| Reviewer (Codex) | On your machine, tools off | The plan and the diff are sent to OpenAI. |
| Paid fallback | Coder in Podman, reviewer over HTTPS | OpenRouter gets the plan, the code and the diff. |

Two rows deserve a second look. Host checks are only allowed for a repository
you've marked as trusted, and even then they're a choice, not the default.
And the reviewer sees your diff, which matters if the code isn't yours to
send to a third party.

## agency Building agency

By December 26, ten of agency's own pull requests had been written by
`agency develop` runs: 24 commits, each written by one model and reviewed by
another, starting with
[pull request #54](https://github.com/rustyeddy/agency/pull/54). I read and
merged every one of them.

That's the best test of the gates I have. If they're annoying, I'm the one
who's annoyed, and I can't blame the tool's author. It also caught me early:
one of the first Go pieces, which only created a worktree, went through five
rounds of review fixes in a day. The reviews took longer than the code, which
is roughly the point.

## The General Engine

Underneath `develop` is a general workflow engine. A JSON file describes a
team of agents: their roles, their skill files, their models and the
read-only tools each may call. The engine runs them in order, limits model
calls and tokens for each run, and can journal every step.

The repository ships two non-software examples, a
[document review](https://github.com/rustyeddy/agency/tree/86a1693/examples/document-review)
and a
[tool-use](https://github.com/rustyeddy/agency/tree/86a1693/examples/tool-use)
workflow, plus the shared plan and review workflows for software. The skill
files for software, content and web graphics are Markdown and don't depend
on the engine.

## Common Pitfalls

**Treating a model's approval as permission to merge.** It's one model's
opinion of one commit. Read the pull request.

**Vague plans.** The coder has file tools and no shell, so it can't go
exploring. A plan that names the files to read and the checks that prove the
change works gets much better results than one that says "fix the bug".

**Running checks on the host because the container is a hassle.** That's
running code no one has reviewed with your files and credentials. If the
container setup is the hard part, fix the container.

**Automating a gate before you know what it checks.** Every gate in agency
was a step I first did by hand, and most of them changed once I watched
them fail. Start by hand.

## Where It Fits

- [The AI Software Development Life Cycle, Learned the Hard Way](/software/ai-software-development-life-cycle/)
  explains why each gate exists.
- [Trader](/projects/trader/) is another project built with AI agents
  under written rules: its `AGENTS.md` and decision records do by hand some
  of what agency does with gates.
- The repository's [setup guide](https://github.com/rustyeddy/agency/blob/86a1693/docs/setup.md)
  and [develop reference](https://github.com/rustyeddy/agency/blob/86a1693/docs/develop.md)
  are the how-to, and they're kept current.

## Repository

[rustyeddy/agency](https://github.com/rustyeddy/agency): Go 1.25.1 or later.
It builds and tests with no network, credentials or other checkout.
