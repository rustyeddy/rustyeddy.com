---
title: "agency: An AI Coding Agent Orchestrator in Go"
seo_title: "AI Coding Agent Orchestrator with Human Approval Gates"
date: 2026-12-26
description: >-
  agency is an open-source AI coding agent orchestrator in Go. It runs
  repository checks and model review, and leaves publishing and merging to a person.
github: https://github.com/rustyeddy/agency
project_status: Active
tags: ["Go", "AI Agents", "SDLC", "Software Delivery", "agency"]
categories: ["Projects", "Software Engineering"]
---

Agency is a Go orchestrator for AI agents. I started with coding and
blog content, and I'm working on a general-purpose state machine for
other workflows. Give `agency develop` an approved plan for a GitHub
issue and it starts on a local branch. One model writes the code,
agency runs the repository's checks, and a different model reviews the
commit. You decide whether to approve the plan, publish the reviewed
commit as a draft pull request, and merge it.

I started with one coding agent and added the checks and approvals as I
needed them. [The AI Software Development Life Cycle, Learned the Hard Way](/software/ai-software-development-life-cycle/)
tells that story. Here's what agency does today.

## Project Status

**The workflow runs end to end and is still changing.** This page is based
on [agency@86a1693](https://github.com/rustyeddy/agency/tree/86a1693) from
December 26, 2026, with a newer planning update noted below. The project
had about 130 commits in its first week; the
[repository](https://github.com/rustyeddy/agency) is the place to check for
what's changed since.

What works:

- **Plan and review.** `plan` reads an issue and a snapshot of the repository,
  then proposes what's in scope, what to check, what could go wrong, and how
  to make the change. `review` reads a pull request at a specific commit and
  returns `BLOCKED`, `NO BLOCKERS`, or `INCOMPLETE` without posting to GitHub.
- **Develop.** `agency develop start` takes an approved plan through coding,
  checks, and review on a new local branch. The other commands let you
  inspect runs, resume an interrupted run, or abandon it.
- **Publish, merge and clean up.** Each one shows a preview first and acts
  only on the exact preview you approved. These moved from the old Python
  scripts to Go during December, and the Python launcher was removed on
  December 25.
- **The journal and metrics.** agency records runs in a journal, which
  `agency metrics` uses to report on them.

What isn't built yet:

- **One state machine for the whole life cycle.** You can resume a develop
  run, but agency doesn't yet track the state of an issue from plan to merge.
  That's still a
  [proposed design](https://github.com/rustyeddy/agency/blob/86a1693/docs/workflow-state-machine.md)
  in the repository.

  > I'm working on a general-purpose state machine that can support workflows
  > beyond software delivery.

- **Release and operations.** Merging a pull request won't trigger a release.
  I'll cut a release when enough significant changes have accumulated.
  Tagging every merge would clutter the GitHub Releases page.

## Why This Matters

Agents can already write code faster than most teams can review it. What
decides how fast a team actually ships is the set of gates between "an agent
wrote it" and "it's in production": who approves what, what counts as
evidence, and what happens when a check fails. I built agency to make those
gates explicit and boring, so I'm less tempted to skip a step just to ship
faster.

If you lead a team that's adding agents to its workflow, the design choices
below are the part worth borrowing, whether or not you ever use agency.

## How a Change Flows Through the Approval Gates

In the diagram, blue marks a decision you make, green marks an automatic
check, and gray marks work done by a model or a script.

![A person approves the plan, then one model writes the code, agency runs the checks, and another model reviews the commit. After up to two fix rounds, a person can publish a draft pull request. A model reviews a specific commit, a person approves the merge, and agency cleans up the local worktree and branch.](/diagrams/agency-gates.svg)

1. **Plan.** A model reads the issue and the repository and proposes a plan.
   You can edit it or throw it out. With the
   [December 27 planning update](https://github.com/rustyeddy/agency/pull/104),
   `agency plan` can save the plan to a Markdown file or post it as a
   comment on the GitHub issue after you approve it. `agency develop start`
   reads the plan from the issue comment unless you supply `--plan FILE`.

2. **Approve the plan.** `agency develop start` prints the issue, the base
   commit, the checks, the limits, the plan, and a digest. Approve at the
   prompt or rerun the command with `--approve DIGEST`. The digest ties
   your approval to the repository, the issue number, the plan, and the
   base commit. If the plan or base commit has changed, agency asks you
   to review the preview again.

3. **Develop.** Claude Code writes the code in a fresh Git worktree. agency
   runs the repository's checks, and Codex reviews the commit if they pass.
   The coder gets up to two rounds to fix failed checks or blocking findings.
   The reviewed commit stays on a local branch.

4. **Publish.** `agency develop publish` previews a draft pull request. With
   `--approve`, it pushes the run's own branch and opens the draft, and does
   nothing else: no comments, no approvals, no edits to the issue.

5. **Review.** A model reviews the pull request at one pinned commit, using
   rules read from the base branch, so a pull request can't rewrite the rules
   it's judged by.

6. **Merge.** Read the pull request, then run `agency develop merge` to preview
   the merge and cleanup. With `--approve`, agency asks GitHub to merge only
   if the pull request still points to the approved commit and the reported
   checks meet agency's merge rules. GitHub may report no checks at all;
   agency has already run the repository's local checks during Develop.

7. **Clean up.** After GitHub confirms the merge, agency removes the local
   worktrees and branches shown in the preview. Use `agency develop cleanup`
   if you merged the pull request yourself.

## Design Principles

**Approve what you previewed.** For steps that need your approval, agency
shows what it plans to do and prints a digest. You pass that digest back with
`--approve`. If anything the digest covers changes, you need a fresh preview.

**Evidence beats an agent's report.** An agent saying the tests pass is a
claim. That's why agency runs the checks itself and records the result. If
the reviewer can't read all the evidence, it returns `INCOMPLETE` instead of
`NO BLOCKERS`.

**One model writes, a different one reviews.** I use Claude Code to write and
Codex to review. A second model can question assumptions the first one made.

**A model's approval is advice, not permission.** A reviewer's `APPROVE` is
about one commit. Nothing merges except by `merge --approve`, and nothing is
deleted except by merge or `cleanup --approve`.

**Every run has limits.** A develop run defaults to six model calls and two
hours, resumed sessions included. The paid fallback to OpenRouter is off
unless you turn it on for that command, and it requires a dollar cap.

**Keep the record, including what you don't know.** The journal is append-only.
If a provider doesn't report a token count, agency records it as unknown.
Counting it as zero would make the cost report look better than it should.

## What Runs Where

From the repository's own
[isolation table](https://github.com/rustyeddy/agency/blob/86a1693/docs/develop.md#what-is-and-is-not-isolated):

| Part | Runs | Can reach |
| --- | --- | --- |
| Coder (Claude Code) | In Podman | The network and its Claude login. File tools only, no shell. |
| Checks | In Podman, no network | The worktree and read-only access to the repository's Git directory. |
| Checks with `--host-checks` | On your machine, no isolation | Everything you can. They run code no one has reviewed yet. |
| Reviewer (Codex) | On your machine, tools off | The plan and the diff are sent to OpenAI. |
| Paid fallback | Coder in Podman, reviewer over HTTPS | OpenRouter gets the plan, the code and the diff. |

To run checks on the host, you have to mark the repository as trusted and
explicitly choose `--host-checks`. The reviewer also receives your diff, so
check whether you're allowed to send that code to a third party.

## Building agency with agency

By December 26, ten of agency's own pull requests had been written by
`agency develop` runs: 24 commits, each written by one model and reviewed by
another, starting with
[pull request #54](https://github.com/rustyeddy/agency/pull/54). I read and
approved every one of them. Then I used `agency develop merge` to merge
the pull request and clean up the local branch and worktree.

After the merge, GitHub deletes the remote feature branch because I've
enabled automatic branch deletion. It also closes the linked issue
because the pull request body contains `Closes #N`.

That's the best test of the gates I have. If they're annoying, I'm the
one who's annoyed, and I can't blame the tool's author. Early on, one
of the first Go changes did little more than create a worktree. It
still took five rounds of review fixes in a day. Reviewing it took longer
than writing it, which is roughly the point.

## The General Engine

Underneath `develop` is a general workflow engine. A JSON file describes a
team of agents: their roles, their skill files, their models, and the
read-only tools each may call. The engine runs them in order, limits model
calls and tokens for each run, and can journal every step.

The repository includes two examples beyond software delivery: a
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
change works gets much better results than one that says "fix the bug."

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
  under written rules. Its `AGENTS.md` and decision records show how I handle
  some of the same decisions by hand.
- The repository's [setup guide](https://github.com/rustyeddy/agency/blob/86a1693/docs/setup.md)
  and [develop reference](https://github.com/rustyeddy/agency/blob/86a1693/docs/develop.md)
  explain how to set up and run agency.

## Repository

[rustyeddy/agency](https://github.com/rustyeddy/agency): Go 1.25.1 or later.
It builds and tests without network access, credentials, or a second checkout.
