---
title: "Feedback: AI Bug Triage and Retrospectives That Improve the Team"
seo_title: "AI Bug Triage and Coding Agent Retrospectives for Small Teams"
description: >-
  Lesson 7 of a free course: turn production feedback into the next plan with
  AI bug triage, and run retrospectives that improve the people and the agents.
date: 2026-12-23
draft: true
weight: 12
course_lesson: 7
tags: ["Bug Triage", "Retrospectives", "AI Agents", "Software Delivery", "Course"]
categories: ["Software Engineering"]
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

- **Feedback closes the loop.** It's the step that decides what the next round
  of planning works on, and without it the delivery loop is a line.
- **AI bug triage does the legwork; a person sets priority.** Agents gather
  logs, try to reproduce, check for duplicates and draft the issue. Deciding
  what matters most stays with someone accountable for it.
- **Every escaped problem gets one question:** what change to a skill, a
  handoff, a test or a review would have caught it sooner?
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

So the honest summary is: a real problem, smaller than the headline number,
and a gap in the measurement itself. That's what most feedback looks like
once someone takes the time to look. It's also why "the dashboard says" is
the beginning of triage, not the end of it.

## Collect: where feedback comes from

Feedback arrives from three directions, and each lands somewhere different:

- **Users:** bug reports, support emails, feature requests, the reply to a
  newsletter. These land in an inbox or a tracker.
- **The system:** errors, logs, alerts, audits. Trader, my Go engine for
  testing trading strategy ideas, has a data audit command that reports gaps
  and every rejected row in the market data. Its output is feedback as much
  as any user's email.
- **The team:** review findings, incidents, the agent run that went sideways,
  the task that took three times as long as it should have.

The first job is getting all three into one place where someone will look.
Feedback scattered across an inbox, a dashboard and a chat channel is
feedback nobody acts on.

## Triage: where agents earn their keep

Triage is mostly legwork, and legwork is what agents are good at. For each
report, an agent can:

1. **Gather the evidence:** the logs around the time of the report, the
   version that was running, the user's steps.
2. **Try to reproduce it,** in a clean environment, with nothing but the
   report and the repository.
3. **Look for duplicates** and earlier issues on the same thing.
4. **Classify it:** bug, feature request, question, or "working as
   designed, badly explained."
5. **Draft the issue:** what happened, what was expected, how to reproduce,
   and what it might touch, with each fact marked as observed or assumed.
   (Lesson 2's tags turn out to be useful well after planning.)

What stays with a person is priority. Which of these matters most this week
depends on the customer, the plan, the cost of waiting and a dozen things
that aren't in the logs. An agent can propose a priority and say why. It
shouldn't set one.

The vendors selling AI bug triage tools mostly pitch speed: route tickets in
minutes instead of days. Speed is nice. The bigger win for a small team is
that every report arrives with its evidence attached, so the person setting
priority is deciding instead of investigating.

## Back into the plan

A triaged report goes to one of two places:

- **A bug** becomes a task card, with a regression test that fails before
  the fix (Lesson 4), and goes through review (Lesson 5) like any other
  change.
- **A feature request** goes back to planning (Lesson 2). It gets the same
  interview as the first release did, and it gets weighed against the "what
  waits" list, which is exactly what that list was for.

Technical debt gets weighed here too. The trade-offs recorded during
development were written down so they could be prioritized later, against
features, with evidence. Later is now.

## Retrospectives on the system, not just the sprint

A team retrospective usually asks what went well and what didn't. With agents
on the team, add one question for every problem that escaped to production
or to review:

> What change to a skill, a handoff, a test or a review would have caught
> this sooner?

The answer is usually not "a better model." It's a missing line in an
instruction file, a check nobody wrote, a review that didn't look at the
task, or a card with no "ask when" line.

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

A few measures say whether the loop is working, and none of them is the
number of tasks an agent closed:

- **Lead time:** how long an idea takes to reach users.
- **Change failure rate:** how often a release causes a problem.
- **Time to restore:** how long it takes to recover when one does.
- **Escaped problems per release,** and how many led to a change in a skill,
  test or review.

For agents specifically, add **cost and human interventions per task**.
A task an agent finishes cheaply but that needs three rounds of review isn't
cheap. The DORA research program popularized the first three; the last one is
mine, and I reserve the right to change my mind about it.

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

Reports pile up in an inbox, and the next plan is made without them.

### Taking the dashboard's first number at face value

The headline number is a symptom. Triage finds out how much of it is real,
and how much is the measurement.

### Blaming the model instead of the process

"The agent got it wrong" is where the retrospective starts, not where it
ends. Ask what would have caught it.

### Changing several things at once

Five instruction changes and a better week. Nobody knows which change
helped, so all five stay.

### Memory that keeps a wrong lesson

A note an agent wrote after a bad run keeps steering later runs long after
the code is fixed.

## A retrospective template for a mixed team

```text
Retrospective (problem, date, who was there)

What escaped:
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

Each lesson has a checklist or template. None of them is the point. The point
is a team that knows who decides what, and gets a little better every time
around. I'm still working on mine, and I'll keep writing about what breaks.
If you'd like those notes, [the email list](/newsletter/) is where they go,
and replies reach me directly.
