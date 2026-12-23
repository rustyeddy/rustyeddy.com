---
title: "Committing and Review: An AI Code Review Checklist for the Merge Decision"
seo_title: "AI Code Review Checklist: Is This Change Ready to Merge?"
description: >-
  Lesson 5 of a free course: decide whether a change is ready to merge, with
  an AI code review checklist that checks the task, the evidence and the head.
date: 2026-12-23
draft: true
weight: 10
course_lesson: 5
tags: ["Code Review", "AI Agents", "Pull Requests", "Software Delivery", "Course"]
categories: ["Software Engineering"]
summary: >-
  The merge decision comes down to three questions: does the change do the
  task and only the task, is there evidence for the exact commit, and has
  someone other than the author judged it? An AI code review checklist splits
  those into what a script checks and what a person decides.
---

*Lesson 5 of a free course on delivering software with AI on the team.
[Lesson 4](/software/delegate-coding-tasks-to-ai-agents/) handed a task to an
agent. New lessons arrive by email when you [join the email list](/newsletter/).*

## Key points

- **One decision: is this change ready to merge?** Everything in this lesson
  feeds that yes or no, and a person makes it.
- **Three questions decide it.** Does the change do the task and only the
  task? Is there evidence for the exact commit? Has someone other than the
  author judged it?
- **A review has three possible answers, not two.** Blocked, no blockers, or
  incomplete. Missing evidence is never "no blockers."
- **Approvals belong to a commit.** If the head moves after the review, the
  review is about a different change.
- **Split the checklist.** Scripts check what can be checked mechanically.
  People judge the rest.

## The cheap part got cheaper

When agents write the code, a pull request is the cheapest thing in the
building. I can have five of them before my coffee cools. Reviewing them is
not cheaper. If anything it's harder, because agent-written changes are
tidy, confident and well described, which are exactly the qualities that
make a reviewer relax.

This site already has two deeper pages on the subject:
[Peer Review When AI Agents Write Some of the Code](/software/peer-review/)
covers how to review, and
[Pull Request Merge Best Practices for Human and AI Teams](/software/pull-request-merge-best-practices/)
covers the repository settings that enforce it. This lesson sits above both.
It's about the decision a lead makes at the end: merge this, or don't.

## Commit like someone will read it

Review starts with the commit, because that's what the reviewer reads first.
A good commit is small, tied to the task, and says why, not just what.
Agents are good at commit messages, sometimes suspiciously so. The message
describes what the author intended. The diff shows what it did. The reviewer
reads both and notices when they disagree.

Two habits help:

- **Say who or what drafted the change.** Not as blame, as context. A
  reviewer reads an agent's change differently from a colleague's, and
  should.
- **Link the task.** The pull request names the issue or card it serves, so
  the reviewer can check the change against what was asked, not against
  the author's summary of what was asked.

[Version Control Practices for Teams Working with AI Agents](/software/version-control-systems/)
covers the mechanics.

## Question 1: does it do the task, and only the task?

Review the change against the card from Lesson 4, not just the diff in
front of you. The card has the acceptance criteria and the limits; the diff
has only the author's interpretation of them.

Two things to look for, in this order:

1. **Every acceptance criterion has a test or another concrete check.** If a
   criterion has no evidence, the change isn't done, however good it looks.
2. **Nothing is in the diff that the task didn't ask for.** Agents tidy up.
   A function gets renamed "for clarity," a neighbor gets refactored "while
   it was there." Each change might be fine. Together they're a second,
   unreviewed task riding along with the first. Ask for it as its own pull
   request.

## Question 2: is there evidence for the exact commit?

An agent saying "all tests pass" is a claim. CI results for the commit you're
about to merge are evidence. The difference matters more than it sounds.

- **Check that the checks ran on this head.** A green check from two pushes
  ago says nothing about the current code.
- **Separate passing, failing, pending and missing.** A check that didn't
  run is not a check that passed.
- **Read past the green.** Lesson 1 told the story of a title change on this
  site: every check passed, and the title made a false claim about the
  product. Checks cover what someone thought to automate. Whether a claim is
  true is still a judgment.

## Question 3: has someone other than the author judged it?

The author doesn't approve its own work. That holds for an agent reviewing
its own change, and for a person approving code they asked an agent to write
without reading it. A different model is a useful second reviewer. It's
fast and it misses different things. The merge decision is still a person's.

[Peer Review When AI Agents Write Some of the Code](/software/peer-review/#reviewing-a-change-an-agent-wrote)
lists the ways agent-written changes tend to fail: scope drift, plausible but
wrong, tests that agree with the code instead of checking it, and claims
about outside systems. That's the reviewer's half of the checklist.

## Three answers, not two

Most review tools have two outcomes: approve or request changes. That leaves
out the most important one.

The reviewer in [agency](/software/ai-software-development-life-cycle/), the
orchestrator I use for this course's examples, returns one of three verdicts:

- **Blocked:** at least one finding blocks the merge, backed by evidence the
  reviewer read.
- **No blockers:** the reviewer read the whole change and found nothing that
  blocks. That's not an approval, and the skill says so in as many words.
- **Incomplete:** some evidence was missing. The diff was cut off, a file
  couldn't be read, a criterion couldn't be judged.

The rule behind the third one: when in doubt between "no blockers" and
"incomplete," choose incomplete. The program around the reviewer enforces
it. If any read was truncated, or the diff was never read, it downgrades a
"no blockers" to incomplete on its own.

I like this enough that I made the opposite mistake first. Early on,
agency's reviewer marked a review incomplete whenever a pull request had no
CI checks at all, and whenever it asked for a file the commit didn't have.
Careful, and not quite right: "there are no checks" and "that file isn't
there" are answers, not failed reads. A fix in
December taught it the difference. Missing evidence and evidence of absence
look alike from a distance, and a reviewer has to tell them apart.

## Pin the head

A review is about one commit. If the author pushes again after the review,
even a one-line fix, the approval is about a change that no longer exists.

agency pins every review to the head commit it was asked about. Its reviewer
checks first whether the pull request has moved, and if it moved while the
review ran, the result is marked stale. Its merge helper goes one step
further: it merges only the reviewed commit, and only while the approval it
relies on is still that reviewer's latest word.
[The AI SDLC article](/software/ai-software-development-life-cycle/#step-3-the-whole-loop-by-hand)
tells how that last rule came about.

Most teams get the simple version from GitHub's branch protection: dismiss
stale approvals when new commits are pushed. Turn it on. It's one checkbox,
and it closes a gap agents are very good at finding by accident.

## Revisions and the loop back

A blocked review sends the change back to Lesson 4's loop: the author fixes
the findings, the checks run again, and the review runs again on the new
head. Two habits keep that loop from going on forever:

- **Fix the findings, not the reviewer.** An agent that argues with every
  finding, or quietly rewrites a test so the finding goes away, is a
  blocking finding of its own.
- **Bound the rounds.** After a few cycles, the problem is usually the task,
  not the code. Send it back to a person with what was tried.

## Hand the approved build to release

Approval isn't the end of the line. What goes to the next lesson, release,
is a specific commit with specific evidence: the head that was reviewed, the
checks that ran on it, and the approval that names it. If any of those three
don't match, release is working from a different change than the one that
was approved.

## Why this matters

When agents make changes cheap, review becomes the place where a team
decides what its product actually is. A team that reviews diffs but not
tasks ships scope creep. A team that trusts green checks ships whatever the
checks didn't think to test. A team whose approvals don't track commits ships
changes nobody approved.

None of the fixes are expensive. Most of them are a checkbox, a habit, or a
third word in the reviewer's vocabulary.

## Common pitfalls

### A green check standing in for review

Every check passed, so it merged. The checks didn't know what the change was
supposed to do.

### Approving a head that moved

The author pushed a fix after approval, and the approval quietly carried
over to code nobody reviewed.

### Reviewing style while missing scope

Twenty comments on naming, none on the refactor that wasn't in the task.

### Taking the agent's summary as the evidence

"All tests pass, coverage is 94%" in the pull request description, written by
the author. Check what actually ran, where, and on which commit.

### Treating "no blockers" as approval

A reviewer's "nothing blocking" is input to the merge decision, not the
decision itself.

## An AI code review checklist

Split by who can check each item. Put the first group in CI and branch
protection; keep the second group for a person.

```text
AI code review checklist (pull request, head commit, reviewer)

A script checks (CI and branch protection)
[ ] Build, tests, lint and static analysis ran on this exact head
[ ] Required checks passed; none are pending, failing or missing
[ ] An approval exists from someone other than the author
[ ] Approvals are dismissed when new commits are pushed
[ ] The pull request links its issue or task card

A person judges
[ ] Each acceptance criterion has a test or other concrete evidence
[ ] Nothing in the diff goes beyond the task
[ ] Tests check the requirement, not the implementation
[ ] No test was weakened or deleted to reach green
[ ] Claims about outside systems were checked against the source
[ ] Security, data and secrets: nothing new exposed
[ ] Docs and examples match the new behavior
[ ] Release and rollback impact is understood

Verdict (circle one):  blocked   no blockers   incomplete
Reviewed head:            Decided by:            Date:
```

## Next

Lesson 6 covers delivery: getting the approved change to the people who use
it, checking that it works in their hands, and deciding who watches it once
it's there. It arrives by [email](/newsletter/) when it's published.
