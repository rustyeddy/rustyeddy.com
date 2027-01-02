---
title: "Feedback: AI Bug Triage and Retrospectives That Improve the Team"
seo_title: "AI Bug Triage and Coding Agent Retrospectives for Small Teams"
description: >-
  Lesson 7 of a free course: turn production feedback into the next plan with
  AI bug triage, and run retrospectives that improve the people and the agents.
date: 2027-01-01
weight: 12
course_lesson: 7
tags: ["Bug Triage", "Retrospectives", "AI Agents", "Software Delivery", "Course"]
categories: ["Software Engineering"]
image: "/img/ai-bug-triage.jpeg"
image_alt: >-
  Watercolor of feedback coming back along a path. A villager with leaves in
  their hair steps off a wooden bridge and tips a basket of leaves and broken
  planks into a startled robot's wheelbarrow. At a table, a second robot in a
  green visor studies a heap of leaves through a magnifying glass, beside a
  plank, a hinge and a boot, while a person picks out one broken plank. Last,
  the first robot walks ahead of a new bridge on a cart, carrying a measuring
  stick toward a path that winds into the trees.
summary: >-
  Feedback is what turns the delivery line into a loop. AI bug triage can
  gather evidence, reproduce and route reports, while a person sets priority.
  Retrospectives ask one more question: what change to a skill, test or review
  would have caught this sooner?
---

*Lesson 7, the last lesson of a free course on delivering software with AI on
the team. [Lesson 6](/software/deploying-ai-generated-code-to-production/)
got the change to the people who use it. New articles arrive by email when
you [join the email list](/newsletter/).*

## Key points

- **Feedback closes the loop.** It's the step that decides what the
  next round of planning works on, and without it the delivery loop is
  a straight path with a finish line.
- **AI bug triage does the legwork, then a person sets the priority.**
  Agents gather logs, try to reproduce problems, check for duplicates
  and draft the issue. Deciding what matters most stays with someone
  accountable for it.
- **When a problem slips through, fix the process too.** Fix the bug, then ask
  what would have caught it sooner: a better instruction to the agent, a
  clearer handoff, another test, or a closer review.
- **Change one thing at a time,** and check whether it helped on the next
  comparable tasks.
- **Measure delivery, not activity.** Lead time, change failure rate and time
  to restore say more than how many tasks an agent closed.

## The number that looked like a crisis

In Lesson 6 I confessed that the most-viewed page on this site, from
mid-November to early December, was the 404 page. That's a good story for a
lesson about delivery. It's a better one for a lesson about feedback,
because when I finally triaged it, the first reading turned out to be only
partly right.

Part of it was real. A search through the site's history found seven pages,
deleted or merged over two years, whose old addresses had never been given a
redirect. Anyone following an old link to them hit the 404 page.

Part of it was probably noise. Those 404 visits all ended on the spot, and
the analytics report for the 404 page doesn't say which addresses people
asked for, so it can't tell a reader with an old bookmark from a bot probing
for pages that never existed. Very short, single-page visits look a lot more
like the second.

So the problem was real, but smaller than the headline number suggested, and
the report couldn't tell me how much smaller. Most feedback looks like that
once someone takes the time to dig into it. A number on a dashboard tells you
where to start looking. It doesn't tell you what you'll find.

## Collect: where feedback comes from

Feedback comes from three places, and each kind tends to land somewhere
different:

- **Users** send bug reports, support emails, feature requests and replies to
  your newsletter. Those end up in an inbox or an issue tracker.
- **The system** produces errors, logs, alerts and audit reports. Trader, my Go
  engine for testing trading strategy ideas, has a command that audits its
  market data and reports every gap and rejected row. That's feedback just as
  much as an email from a user is.
- **The team** has review findings, incidents, the agent run that went sideways
  and the task that took three times as long as it should have. Much of that
  never gets written down at all.

So the first job is to get all of it into one place that someone checks
regularly. When it's spread across an inbox, a dashboard and a chat channel,
nobody sees the whole picture, and most of it never gets acted on.

## Triage: where agents really shine

Triage is mostly legwork, and legwork is what agents are good at. For each
report, an agent can:

1. **Gather the evidence:** the logs around the time of the report, the
   version that was running, the user's steps.
2. **Try to reproduce it,** in a clean environment, with nothing but the
   report and the repository.
3. **Look for duplicates** and earlier reports of the same or a related problem.
4. **Classify it:** bug, feature request, question, or "working as
   designed, but badly explained."
5. **Draft the issue:** what happened, what was expected, how to reproduce,
   and what it might touch, with each fact marked as observed or assumed.
   (Lesson 2's tags turn out to be useful well after planning.)

What stays with a person is priority. Which issue matters most this
week depends on the customer, the plan, the cost of waiting and a
dozen things that aren't in the logs. An agent can propose a priority
and say why, but it shouldn't set one.

The vendors selling AI bug triage tools mostly pitch speed: route tickets in
minutes instead of days. Speed is nice. The bigger win for a small team is
that every report arrives with its evidence attached, so the person setting
priority is able to decide with clear and complete information instead
of starting an investigation.

## Back into the plan

A triaged report goes to one of two places:

- **A bug** becomes a task card, with a regression test that fails before
  the fix (Lesson 4), and goes through review (Lesson 5) like any other
  change.
- **A feature request** goes back to planning (Lesson 2). It gets the same
  interview as the first release did, and it gets weighed against the "what
  waits" list, which is exactly what that list was for.

This is also the time to look at technical debt. During development you wrote
down the shortcuts you took, so that you could come back to them later. Later
is now. Weigh them against the new features, using what production has told you
about which ones are actually causing trouble.

## Retrospectives on the system, not just the sprint

A team retrospective usually asks what went well and what didn't. With agents
on the team, add one question for every problem that slipped through to
review or to production:

> What change to a skill, a handoff, a test or a review would have caught
> this sooner?

The answer is usually not "a better model." It's a missing line in an
instruction file, a check nobody wrote, a review that didn't look at the task,
or a card with no "ask when" line.

This site has a small example. An unquoted colon in a draft article's front
matter once broke the build, which is the sort of thing that happens exactly
once before you'd like it to stop. The fix wasn't only the colon. The site's
checks now run in CI on every pull request, a metadata script catches that
mistake before merge, and the agent instructions have a rule that says not
to do it and why. The full story, including the pull request that slipped
past the new check anyway, is in
[Software Release Process](/software/release-process/#a-gate-only-protects-branches-that-run-it).
That last part was the retrospective's retrospective.

Coding agent retrospectives have a property people retrospectives don't:
the fix can be tested. Change the skill, run it on the next few comparable
tasks, and see whether the problem comes back.

## Change one thing, then check

The temptation after a bad week is to rewrite every instruction file at
once. Resist it. If you change five things and the results improve, you
don't know which change helped, and you'll keep all five forever, including
the ones that do nothing but make the instructions longer.

Change one thing. Run it on comparable work. Compare. The
[agency](/software/ai-software-development-life-cycle/) orchestrator keeps an
append-only journal of every run, model call, tool call and check, and its
metrics command summarizes time, tokens and cost from that journal. A value
the journal didn't record is reported as unknown, never as zero. That's the
raw material for a comparison: not "it feels better," but "the same kind of
task took fewer review rounds and cost less."

## Memory that can be corrected

Agents increasingly keep notes between tasks: what they learned, what the
project prefers, what failed last time. That's useful, and it's a new place
for a wrong lesson to live.

Treat agent memory like any other configuration: written down, readable by
a person, and correctable. If a retrospective finds that an agent "learned"
something false, fixing the code isn't enough. Fix the note, or it'll
helpfully make the same mistake next week with the same confidence.

## Measuring the team

You can tell whether the loop is working from a handful of numbers. How many
tasks the agents closed isn't one of them.

- **Lead time:** how long does it take an idea to reach users?
- **Change failure rate:** how often does a release cause a problem?
- **Time to restore:** when that happens, how long does it take to recover?
- **Problems that slipped through:** how many did users find before you did,
  and how many of those led you to change an instruction, a test or a review?

If agents are doing some of the work, also track **what each task costs** and
**how often a person had to step in**. A task that was cheap for the agent to
finish isn't cheap if it took three rounds of review to get right.

Lead time, change failure rate and time to restore are adapted from the
[DORA research program](https://dora.dev/), a long-running study of what makes
software teams good at delivery. DORA starts the lead time clock when the code
is committed, and I start it at the idea. The other measures are mine, and I
reserve the right to change my mind about them.

## Why this matters

Agents make it cheap to build the next thing. Feedback is how a team finds
out whether the last thing worked, and whether the way it was built should
change. A team without a feedback step doesn't stand still. It speeds up in
whatever direction it happened to be pointing.

The retrospective question is also where the course comes full circle. The
team you've been building, people and agents together, gets better the same
way the software does: one observed problem, one change, one check at a time.

## Common pitfalls

### Feedback that never reaches planning

Bug reports and requests pile up in an inbox that nobody opens during
planning, so the next release gets planned as if they didn't exist.

### Trusting the first number on the dashboard

A big number gets everyone's attention, and the team starts fixing things
before anyone has checked how much of it is real. Some of it may only be the
way it was measured.

### Blaming the model

"The agent got it wrong" may be true, but if the discussion stops there,
nothing changes and it will happen again. Ask what would have caught the
mistake.

### Changing several things at once

You change five instructions and the next week goes better. Nobody knows which
one helped, so you keep all five, including any that do nothing.

### Agents that remember the wrong lesson

After a bad run, an agent writes itself a note, and the note is wrong. You fix
the code, but nobody fixes the note, so the agent keeps following it.

## A retrospective template for a mixed team

```text
Retrospective (problem, date, who was there)

What slipped through:
Where it was found (user, system, review, incident):
Evidence (observed) / guesses (assumed):

Where it could have been caught:
[ ] Planning: the requirement or scope
[ ] Preflight: instructions, decisions, access
[ ] Development: the card, the tests
[ ] Review: the checklist, the reviewer
[ ] Delivery: the user-path check, monitoring

The one change:
Owner:
How we'll know it helped (which tasks, compared how):
Check again on:
```

## The whole course on one page

That's the loop, all the way around:

1. [The delivery loop](/software/delivery-loop/): who does the work, who
   checks it, who decides.
2. [Planning](/software/requirements-gathering-with-ai/): what to build
   first, and what waits.
3. [Preflight prep](/software/ai-ready-codebase/): a repository a newcomer
   can work in.
4. [Development](/software/delegate-coding-tasks-to-ai-agents/): one task,
   tests first, checks the agent doesn't run.
5. [Committing and review](/software/ai-code-review-checklist/): the merge
   decision.
6. [Delivery](/software/deploying-ai-generated-code-to-production/): merged
   isn't delivered.
7. Feedback: this page, and the start of the next trip around.

Every lesson came with a checklist or a template. Use them, change them, and
throw out the ones that don't earn their keep. They were never the point.

Agents have made writing code the cheap part. Somebody still has to decide
what's worth building, notice when it's wrong, and answer for it once people
depend on it. That was the hard part of this job long before agents came along,
and it's still ours. A team that knows who makes those decisions, and learns
something each time around the loop, will do well with whatever tools come
next.

You don't need all seven lessons in place to begin. Pick the last thing that
went wrong, ask what would have caught it sooner, and change that one thing.
Then go around again.

I'm still working on my own loop, and I'll keep writing about what breaks. If
you'd like those notes, [join the email list](/newsletter/). Replies come
straight to me, and I'd like to hear what breaks in yours.
