---
title: "Tell Your AI Code Reviewer to Report Everything the First Time"
date: 2026-12-26
description: >-
  My AI code review instructions were clear but never said to report every
  problem at once, so each fix round found something new. Here is the fix.
categories: ["Software Engineering"]
tags: ["AI Agents", "Code Review", "Software Delivery", "agency"]
summary: >-
  Good review instructions that left out one sentence cost two AI coding runs
  all of their fix rounds. What was missing, and what I changed.
---

I had a well-written set of instructions for an AI code reviewer. They said
what blocks a change, what doesn't, and how to report it. They never said to
report *everything*, and that omission cost me two blocked runs in a day.

## What happened

[agency](https://github.com/rustyeddy/agency) is the tool I use to run
[the AI development life cycle](/software/ai-software-development-life-cycle/)
on my own projects. One model writes the code, the repository's checks run, and
a different model reviews the commit. The coder gets two fix rounds. After that
the run stops and a person sorts it out.

Two runs in a row stopped that way:

| Run | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| [Merge command](https://github.com/rustyeddy/agency/issues/67) | 3 blocking findings | 1 new | 1 new |
| [Approval prompt](https://github.com/rustyeddy/agency/issues/69) | tests failed, no review | 1 blocking finding | 3 new |

The findings were legitimate. The timing was the problem. In the second run, the
last three were one mistake in three places: help text that still said a
command changed nothing, when it now could. That text was already wrong when
the reviewer first saw the code. It came up in the final round, when there were
no fixes left to spend on it.

Not every late finding was an oversight. One in the first run was caused by the
fix for an earlier one, which is what a second review is for.

## What was missing

Two things, both obvious afterward:

- **Nothing asked for a complete list.** The instructions defined a blocking
  finding carefully. They didn't say to keep looking after finding one.
- **Nothing explained the follow-up.** Later rounds were handed the previous
  findings with no word on what to do with them, so each round was a fresh
  first review.

A person would probably have assumed both. The model did what it was told, which
is the usual complaint about software.

## What I changed

The [new instructions](https://github.com/rustyeddy/agency/pull/73) give the two
kinds of review different jobs:

1. **First review:** report every problem now. Go through the plan requirement
   by requirement and every changed file to its end, including help text,
   comments, tests and docs the change makes false. Report a repeated mistake
   in each place.
2. **Follow-up review:** check that each blocking finding is fixed and that the
   fix broke nothing. Still report anything else, but block only for wrong
   results in normal use, lost data or money, or weaker security.

I tried both by hand while finishing the second run. Told to report everything,
the reviewer listed nine places in one pass, six of them blocking. After one
round of fixes, the follow-up approved the change with two minor notes. The new
wording is now in agency. One trial isn't proof, so I'll be watching how the next
few runs go.

## The tradeoff

A narrower follow-up can let a real problem through that the first review
missed. So late findings are still reported, just not always blocking, and agency
now shows me whatever the approving review left before anything is published. I
decide whether one matters.

If you're setting up AI review for a team, check your own instructions for
three things: that they ask for a complete list, that they say what a second
review is for, and that a person sees whatever didn't block. A clear definition
of a problem isn't the same as an instruction to find all of them.
