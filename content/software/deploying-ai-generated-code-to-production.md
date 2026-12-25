---
title: "Deliver: Deploying AI-Generated Code to Production, and Keeping It Working"
seo_title: "Deploying AI-Generated Code to Production: What Leads Own"
description: >-
  Lesson 6 of a free course: get an approved change to users, check it works
  in their hands, and name who watches it, rolls it back and answers the pager.
date: 2026-12-23
draft: true
weight: 11
course_lesson: 6
tags: ["Deployment", "Production", "AI Agents", "Software Delivery", "Course"]
categories: ["Software Engineering"]
summary: >-
  Merged isn't delivered, and delivered isn't working. Deploying AI-generated
  code to production means checking the change in the user's own workflow,
  and naming the people who watch it, roll it back and respond when it breaks.
---

*Lesson 6 of a free course on delivering software with AI on the team.
[Lesson 5](/software/ai-code-review-checklist/) decided the change was ready
to merge. New lessons arrive by email when you [join the email list](/newsletter/).*

## Key points

- **Merged isn't delivered.** A change is delivered when the people it was
  for can use it, and working when production says so.
- **Check the user's workflow, not just the service.** "It's up" and "they
  can do their job with it" are different tests.
- **Name the owners before you ship.** Who watches it, who can roll it back,
  who answers when it breaks. A role with no name is a role nobody fills.
- **Agents prepare; a gate checks; a person releases.** Agents don't hold
  deploy rights by default, and nothing they wrote ships without passing
  the same gates as everything else.
- **More changes means smaller releases.** Agents raise the rate of change,
  so each release should carry less of it.

## Where most AI coding advice stops

Most of what's written about AI coding agents ends at the pull request. The
agent wrote it, a reviewer approved it, it merged, and the article ends on a
satisfying green check, a bit like a flight review that ends at pushback.

That's a shame, because delivery and production are where software spends
nearly all of its life, and where most of the cost and risk live. They're
also the parts agents speed up the least on their own. A change can go from
idea to merged in an hour. Finding out whether it actually helped someone
still takes as long as it takes.

My background is in systems where "we'll restart it" wasn't a plan: routers
that carried other people's traffic, and now test software for boxes that
go on aircraft. Working on the bench and working in the air are different
claims. This lesson is about the distance between them.

## The pipeline, briefly

Versioning, building an artifact once, smoke tests after deployment, and a
rollback path you've tried before you need it: those are covered in
[Software Release Process: A Checklist for Small Teams](/software/release-process/),
including the release gates that matter more when agents write the code. I
won't repeat them. This lesson is about what a lead has to decide around
that pipeline.

## Check the user's workflow, not just the service

A deployment can succeed in every technical sense and still deliver
nothing. The health check passes, the version number is right, the logs are
quiet, and the user still can't do the thing the release was for.

Here's my own example, and it's not flattering. This site went through a
large cleanup this fall: pages merged, retitled and removed, with redirects
added for the old addresses. Every build passed. Every link check passed.
Then I looked at the analytics for mid-November to early December, and the
most-viewed page on the whole site was the 404 page. It edged out the
homepage.

When I finally dug in, seven pages deleted or merged over the past two years
had never been given a redirect at all. Those are fixed now. A good share of
the rest look like bots asking for pages that never existed, which no
redirect will fix, so I'm not expecting that number to drop to zero.
[Lesson 7](/software/ai-bug-triage/) picks up what the number turned out to
mean.

Nothing in the pipeline was wrong, exactly. The pipeline checked what I
told it to check. Nobody, me included, had checked what a reader arriving
from an old link actually saw.

The fix is a habit, not a tool. After a release, follow the path a real
user takes: the old bookmark, the email link, the command in the user's
guide. If you can't do it yourself, watch someone who can. Forward deployed
engineers, the people who sit with customers and stay until the software
helps, do this for a living. A lead can do a small version of it for every
release.

## Documentation for three readers

Every release changes something for one of three readers:

- **Users:** what changed for them, in their words, and what to do
  differently.
- **Operators:** how to deploy it, how to tell it's healthy, how to roll it
  back.
- **Developers:** what changed in the design, and where the decision is
  recorded.

Agents draft all three well, especially release notes assembled from the
merged tasks. They also describe the diff rather than the change, unless
you ask otherwise. "Refactored the provider registry" is a true release note
that helps nobody. The same change described as what the user can now do,
in their words, is the note worth sending. A person reads the user notes
before they go out.

In Trader, my Go engine for testing trading strategy ideas, every binary is
stamped with the version `git describe` reports, and a user's guide
documents each command. Neither is glamorous. Both answer the first two
questions anyone asks during an incident: what's running, and how is it
supposed to behave?

## Name the owners before you ship

Three jobs need a person's name on them before a release goes out, even on
a team of one:

1. **Watching it.** Someone looks at the signals that say whether it's
   working: errors, latency, the business number it was meant to move. Not
   a dashboard nobody opens; a person who opens it.
2. **Rolling it back.** Someone who knows how, has the access, and has
   tried it on this kind of release. The decision to roll back stays with a
   person.
3. **Answering when it breaks.** Someone who gets the alert and knows what
   to do first. On a small team that's often the same person as the other
   two, which is fine as long as everyone knows it's them.

Agents can help with all three: summarizing logs, spotting anomalies,
drafting the incident timeline, even proposing the rollback. What they
shouldn't hold by default is the authority to act on production. More on
that below.

## What changes when agents write the code

The job above isn't new. Three things about it are.

### More changes, so smaller releases

Agents raise the rate of change. If releases stay the same size, each one
carries more of it, and a bad release has more places to hide. Release
smaller and more often, so each release has one story you can tell and one
thing to roll back. Feature flags help when a change has to merge before
it's ready to turn on.

### Provenance: which change came from which task

When something breaks, the first question is "what changed?" and the
second is "why?" Keep the chain from release back to pull request, task card
and decision intact, so the answer is a few clicks, not an archaeology dig.
Lessons 4 and 5 built most of that chain. Delivery is where it pays out.

### Guardrails: the agent prepares, a gate checks, a person releases

A guardrail is a limit the system enforces even when instructions fail. For
delivery, the important ones are about who can reach production.

This site deploys automatically when a change lands on its main branch. So
one of the rules in its agent instructions is that no agent pushes to that
branch: every change goes through a branch and a pull request, and CI runs
the site's checks on every pull request before anything merges. The deploy
job runs only for the main branch. The agent can do almost everything, and
the one thing it can't do is the one thing that reaches readers.

The [agency](/software/ai-software-development-life-cycle/) orchestrator
applies the same shape one step earlier. Its publishing step previews
first, then publishes only the exact diff that was tested and reviewed,
identified by a digest of that diff. It opens a draft pull request and stops.
It never approves or merges. Trader's instructions go further for anything
that touches a real account: agents don't run live-network commands for me,
and the live broker check is a separate, opt-in target that reads its token
from my shell, never from a file or a command line.

None of these rules assume the agent is malicious. They assume it's
helpful, fast and occasionally wrong, which describes most of us on a busy
day.

## Why this matters

The value of software arrives after the merge: when someone uses it, and
for as long as it keeps working. Agents make everything before the merge
faster, and leave everything after it as hard as it was. A team that
measures merges is measuring the cheap part. A team that checks the user's
workflow, names its owners and keeps production behind a gate is measuring
the part customers notice.

## Common pitfalls

### No rollback plan

The rollback path is improvised during the incident, by whoever happens to
be awake.

### Monitoring nobody reads

The dashboards exist. Nobody's name is on watching them, so nobody does.

### Agent access to production

An agent can deploy, change configuration or touch live data because it was
convenient to set up that way. The first time it does something reasonable
with that access is the first time anyone notices it had it.

### Release notes that describe the diff

The notes say what changed in the code, not what changed for the user, so
users skip them and support answers the same question all week.

### Checking the service instead of the user

The health check passes and the version is right, and nobody followed the
path a real user takes to see what they actually get.

## A delivery checklist

```text
Delivery checklist (release, version, date)

Before
[ ] The release carries one story; anything unrelated waits
[ ] Version is stamped in the artifact and visible at runtime
[ ] User, operator and developer notes are written; a person read the user notes
[ ] Owners named: watching ______  rollback ______  on call ______
[ ] Rollback path tried on this kind of release
[ ] Agents have no deploy rights; the release goes through the same gate as everything else

After
[ ] Smoke tests pass on the deployed version
[ ] Someone followed a real user's path: old links, docs, the main task
[ ] Signals checked: errors, latency, the number this release was meant to move
[ ] Anything surprising has an issue and an owner
```

## Next

Lesson 7 covers feedback: turning what production tells you into the next
plan, and into changes in how the team, people and agents alike, does the
work. It arrives by [email](/newsletter/) when it's published.
