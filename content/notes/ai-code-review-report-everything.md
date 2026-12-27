---
title: "Tell Your AI Code Reviewer to Report Everything the First Time"
date: 2026-12-26
description: >-
  My AI code reviewer found problems one round at a time. Two runs hit their fix
  limit before I asked the reviewer to report everything on the first pass.
categories: ["Software Engineering"]
tags: ["AI Agents", "Code Review", "Software Delivery", "agency"]
summary: >-
  Two AI coding runs ran out of chances to fix problems the reviewer could have
  caught earlier. I gave the first review and the follow-up different jobs.
---

My AI code review instructions spelled out which problems should block a
change and how to report them. They never asked the reviewer to report
*everything* on the first pass. In one day, two runs stalled because the
reviewer was still finding problems when the coder ran out of chances to fix
them.

## What happened

[agency](https://github.com/rustyeddy/agency) is the tool I use to run
[the AI development life cycle](/software/ai-software-development-life-cycle/)
on my own projects. One model writes the code, then agency runs the repository's
checks. If they pass, a different model reviews the commit. The coder gets two
rounds to fix problems from the checks or the review. If there are still
problems blocking the change, a person has to take over.

Two runs in a row stopped that way:

| Run | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| [Merge command](https://github.com/rustyeddy/agency/issues/67) | 3 blocking findings | 1 new | 1 new |
| [Approval prompt](https://github.com/rustyeddy/agency/issues/69) | Tests failed; no review | 1 blocking finding | 3 new |

In the second run, the help text still promised in three places that
the command wouldn't make any changes, even though it now could. The
reviewer could have flagged all three on its first pass. By the time
it did, the coder had used up both fix rounds.

In the first run, one of the fixes introduced a new problem. That's exactly
what a follow-up review should catch.

## What was missing

Looking back, I'd left two things out:

- **Nothing asked for a complete list.** The reviewer knew what counted as a
  blocking issue, but the instructions never told it to keep looking after it
  found one.
- **Nothing explained the follow-up.** The reviewer got the earlier findings
  but no instructions to verify the fixes or check for problems they might have
  introduced. It treated each round like another first pass.

A human reviewer would probably have filled in those gaps. The model did what
it was told, which is the usual complaint about software.

## What I changed

The [new instructions](https://github.com/rustyeddy/agency/pull/73) give the two
kinds of review different jobs:

1. **First review:** check every requirement in the plan and read every changed
   file all the way through. Look for help text, comments, tests, and docs that
   no longer match what the code does. Report every problem on this pass,
   listing each place a mistake appears.
2. **Follow-up review:** verify that each blocking issue was fixed and check
   whether the fixes introduced new problems. Report any other findings, too,
   but only block approval for problems that produce wrong results in normal
   use, cause data or money loss, or weaken security.

I tried the new instructions by hand while finishing the second run. On its
first pass, the reviewer flagged nine places, six of them blocking. After
one round of fixes, it approved the change and left two minor notes. I added
the new wording to agency. I'll watch the next few runs to see if that holds up.

## The tradeoff

A follow-up with fewer reasons to block can approve a change even when it
finds a real problem the first review missed. Before anything is published,
agency shows me the findings the reviewer reported without blocking the
change. I decide whether any of them need a fix.

If you're setting up AI review for a team, ask for a complete list of findings
on the first pass and spell out what the follow-up should verify. Make sure a
person sees any findings that didn't block approval. A clear definition of a
problem isn't the same as an instruction to find all of them.
