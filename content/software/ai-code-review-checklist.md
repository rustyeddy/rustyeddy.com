---
title: "Committing and Review: An AI Code Review Checklist for the Merge Decision"
seo_title: "AI Code Review Checklist: Is This Change Ready to Merge?"
description: >-
  Lesson 5 of a free course: decide whether a change is ready to merge, with
  an AI code review checklist that covers the task, the evidence and the commit.
date: 2026-12-30
weight: 10
course_lesson: 5
tags: ["Code Review", "AI Agents", "Pull Requests", "Software Delivery", "Course"]
categories: ["Software Engineering"]
image: "/img/ai-code-review.jpeg"
image_alt: >-
  Watercolor of a change on its way to being merged. A robot proudly presents a
  gift-wrapped crate on a cart. A second robot in a green visor opens the crate
  and studies a puzzle piece through a magnifying glass, with an extra piece on
  the ground, while the first robot whistles and looks innocent. At a closed
  garden gate, a person holds up a puzzle piece with one hand on the latch as
  both robots wait beside the crate.
summary: >-
  The merge decision comes down to three questions: does the change do the
  task and only the task, is there evidence for the exact commit, and has
  someone other than the author judged it? An AI code review checklist splits
  those into what a script checks and what a person decides.
---

*Lesson 5 of a free course on delivering software with AI on the team.
[Lesson 4](/software/delegate-coding-tasks-to-ai-agents/) handed a task to an
agent. New articles arrive by email when you [join the email list](/newsletter/).*

## Key points

- **It comes down to one decision: is this change ready to merge?**
  Everything in this lesson feeds that yes or no, and a person needs to
  be responsible for the decision.
- **Three questions decide it.** Does the change do the task and only the
  task? Is there evidence for the exact commit? Has someone other than the
  author judged it?
- **A review has three possible answers.** They are blocked, no
  blockers and incomplete. If evidence is missing, the answer is
  incomplete, never "no blockers."
- **An approval belongs to a commit.** If someone pushes more work after the
  review, the review was about a different change, and the new one needs its
  own.
- **Split the checklist.** Let scripts check what can be checked mechanically,
  and save people for the rest.

## The cheap part got cheaper

When agents write the code, a pull request is the cheapest thing in the
building. I can have five of them before my coffee cools. Reviewing them hasn't
gotten any cheaper, and if anything it's harder, because agent-written changes
are well described but voluminous, with enough verbose detail to make a review
tedious and leave the reviewer overwhelmed.

This site already has two deeper pages on the subject.
[Peer Review When AI Agents Write Some of the Code](/software/peer-review/)
covers how to review, and
[Pull Request Merge Best Practices for Human and AI Teams](/software/pull-request-merge-best-practices/)
covers the repository settings that enforce it. This lesson sits above both of
them, and it's about the decision a lead has to make at the end: _to merge or
not to merge, that is the question_.

## Commit like someone will read it

Review starts with the commit. A good commit is small and tied to the
task, and its message explains why the change was made as well as what
changed. Agents are good at commit messages, but the message only
describes what the author meant to do, while the diff shows what
actually happened. A good reviewer reads both and will notice when
the message and the diff disagree.

Two habits help:

- **Say who or what drafted the change.** This isn't about blame. A reviewer
  reads an agent's change differently from a colleague's, and should.
- **Link the task.** When the pull request names the issue or card it serves,
  the reviewer can check the change against what was asked for, and not just
  against the author's summary of it.

[Version Control Practices for Teams Working with AI Agents](/software/version-control-systems/)
covers the mechanics.

## Question 1: does it do the task, and only the task?

Keep the card from Lesson 4 beside you while you review. The card has the
acceptance criteria and the limits, while the diff only has the author's
interpretation of them.

There are two things to look for, in this order:

1. **Every acceptance criterion has a test or another concrete
   check.** If one of them has no evidence behind it, the change can't
   be verified and therefore isn't done, no matter how good it looks.
2. **Nothing is in the diff that the task didn't ask for.** Agents like to tidy
   up. A function gets renamed "for clarity," and its neighbor gets refactored
   "while it was there." Any one of those changes might be fine, but together
   they're a second task that nobody agreed to, riding along with the
   first. These _piggyback_ changes should become their own pull request.

## Question 2: is there evidence for the exact commit?

When an agent says "all tests pass," that's a claim. CI results for the commit
you're about to merge are evidence, and the difference matters more than it
sounds.

- **Make sure the checks ran on this commit.** A green check from two pushes ago
  says nothing about the code as it is now.
- **Separate passing, failing, pending and missing.** A check that never ran
  hasn't passed, so don't merge as if it had.
- **Read past the green.** Lesson 1 told the story of a title change on this
  site: every check passed, and the title made a false claim about the product.
  Checks only cover what someone thought to automate, and whether a claim is
  true is still a judgment.

## Question 3: has someone other than the author judged it?

Authors don't get to approve their own work. That goes for an agent reviewing
its own change, and it goes for a person who asked an agent for some code and
then approves it without reading it. It does help to have a different model
review the change, since it will often catch mistakes the first one missed. Even
so, a person makes the final call on whether to merge.

[Peer Review When AI Agents Write Some of the Code](/software/peer-review/#reviewing-a-change-an-agent-wrote)
lists the ways agent-written changes tend to go wrong: scope drift, code that's
plausible but wrong, tests that agree with the code instead of checking it, and
claims about outside systems. That's the reviewer's half of the checklist.

## Three answers, not two

Most review tools give you two choices, approve or request changes. That leaves
out the most important one, which is "I couldn't tell."

The reviewer in [agency](/software/ai-software-development-life-cycle/), the
orchestrator I use for this course's examples, returns one of three verdicts:

- **Blocked:** the reviewer found at least one problem that has to be fixed
  before merging, and can point to the evidence.
- **No blockers:** the reviewer read the whole change and found nothing that
  should stop it. That still isn't an approval, and the reviewer's instructions
  say so in as many words.
- **Incomplete:** some of the evidence was missing. Maybe the diff was cut off,
  a file couldn't be read, or there was no way to judge one of the criteria.

When the reviewer can't decide between "no blockers" and "incomplete," the rule
is to choose incomplete. The program around the reviewer backs that up. If
anything the reviewer read was cut short, or it never read the diff at all, a
"no blockers" gets downgraded to incomplete automatically.

I like this rule enough that I managed to overdo it. Early on, agency's reviewer
marked a review incomplete whenever a pull request had no CI checks at all, and
whenever it asked for a file the commit didn't have. That was careful, and not
quite right, because "there are no checks" and "that file isn't there" are
perfectly good answers. A fix in December taught it the difference. Failing to
find out and finding out there's nothing there look alike from a
distance, but the reviewer has to be able to tell them apart.

## Pin the head

The head is the latest commit on the branch, and it's the one a review is about.
If the author pushes again after the review, even a one-line fix, the approval
belongs to an older version of the change. _Any_ new code that gets pushed needs
a new review.

![An approval belongs to one commit. Commit A is the head, checks and review run on it, and a person approves it. If nothing new is pushed, commit A is merged. If the author pushes commit B, the approval of A is stale, and checks and review run again on commit B.](/diagrams/pinned-approval.svg)

agency pins every review to the head commit it was asked about. Its reviewer
starts by checking whether the pull request has moved, and if it moves while the
review is running, the result is marked stale. Its merge helper goes one step
further: it merges only the commit that was reviewed, and only while the
approval it relies on is still that reviewer's latest word.
[The AI SDLC article](/software/ai-software-development-life-cycle/#step-3-the-whole-loop-by-hand)
tells how that last rule came about.

Most teams can get the simple version from GitHub's branch protection, which has
a setting to dismiss stale approvals when new commits are pushed. Turn it on.
It's one checkbox, and it closes a gap agents are very good at finding by
accident.

## Revisions and the loop back

A blocked review sends the change back to the loop from Lesson 4. The author
fixes what the reviewer found, the checks run again, and the review runs again on
the new commit. Two habits keep that from going on forever:

- **Fix the problem, not the reviewer.** If an agent argues with everything the
  reviewer found, or quietly rewrites a test so the complaint goes away, that's
  reason enough on its own to stop the merge.
- **Limit the rounds.** After a few cycles the trouble is usually with the task
  and not the code. Send it back to a person, along with what was tried. If the
  reviewer keeps finding something new each time, the trouble may be the
  reviewer's instructions, which is why I now
  [tell my AI code reviewer to report everything the first time](/notes/ai-code-review-report-everything/).

## Hand the approved build to release

Approval isn't the end of the line. What you hand to release, the subject of the
next lesson, is a specific commit with specific evidence: the commit that was
reviewed, the checks that ran on it, and the approval that names it. If those
three don't all match, release is working from a different change than the one
you approved.

## Why this matters

When agents make changes cheap, review becomes the place where a team decides
what its product actually is. If you review the diff but never look at the task,
you'll ship scope creep. If you trust the green checks, you'll ship whatever the
checks didn't think to test. And if your approvals don't track commits, sooner
or later you'll ship a change nobody approved.

None of the fixes are expensive. Most of them are a checkbox, a habit, or a
third word in the reviewer's vocabulary.

## Common pitfalls

### A green check standing in for review

Every check passed, so the change was merged, but the checks had no idea what it
was supposed to do.

### Approving a head that moved

The author pushed a fix after the approval, and the approval quietly carried over
to code nobody had reviewed.

### Reviewing style while missing scope

The review has twenty comments on naming, and not one on the refactor that wasn't
in the task.

### Taking the agent's summary as the evidence

The pull request description says "All tests pass, coverage is 94%," and the
author wrote it. Look at what actually ran, where it ran, and on which commit.

### Treating "no blockers" as approval

When a reviewer finds nothing to stop the merge, that's useful input to the
decision. Somebody still has to make it.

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

[Lesson 6: Deliver](/software/deploying-ai-generated-code-to-production/) covers getting the approved change to the
people who use it, checking that it works in their hands, and deciding who
watches it once it's there. New articles arrive by email when you
[join the email list](/newsletter/).
