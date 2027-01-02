---
title: "Deliver: Deploying AI-Generated Code to Production, and Keeping It Working"
seo_title: "Deploying AI-Generated Code to Production: What Leads Own"
description: >-
  Lesson 6 of a free course: get an approved change to users, check it works
  in their hands, and name who watches it, rolls it back and answers the pager.
date: 2026-12-31
weight: 11
course_lesson: 6
tags: ["Deployment", "Production", "AI Agents", "Software Delivery", "Course"]
categories: ["Software Engineering"]
image: "/img/ai-code-in-production.jpeg"
image_alt: >-
  Watercolor of a bridge being delivered. A robot presents a small wooden bridge
  on a cart to a person with one hand on the latch of a closed gate. Next, the
  robot proudly admires the bridge in place over a stream, though the path beyond
  it runs into a hedge. Last, the person scratches their head and a villager with
  a basket gestures at the hedge from the bridge, while the robot hurries up
  behind them with garden shears.
summary: >-
  Merged isn't delivered, and delivered isn't working. Deploying AI-generated
  code to production means checking the change in the user's own workflow,
  and naming the people who watch it, roll it back and respond when it breaks.
---

*Lesson 6 of a free course on delivering software with AI on the team.
[Lesson 5](/software/ai-code-review-checklist/) decided the change was ready
to merge. New articles arrive by email when you [join the email list](/newsletter/).*

## Key points

- **Merged isn't delivered.** A change is delivered when the people it was built
  for start using it. It's only working when production says so.
- **Check the user's workflow as well as the service.** "It's up" and "they can
  do their job with it" are different tests.
- **Name the owners before you ship.** Decide who watches it, who can
  roll it back, and who supports it when it breaks. A job with no name
  on it is a job nobody does.
- **The agent creates change, a gate checks the change, and a person
  releases.** Agents don't get deploy rights by default, and what they
  write goes through the same gates as everything else.
- **More changes should mean smaller releases.** Agents raise the rate of
  change, so each release should carry less change.

## Where most AI coding advice stops

Most of what I see written about AI coding agents ends at the pull request. The
agent wrote it, a reviewer approved it, it merged, and the article closes on a
satisfying green check, a bit like a flight review that ends at pushback.

That's a shame, because software spends nearly all of its life in production,
where most of the cost and risk are as well. It's also the part agents speed up
the least on their own. A change can go from idea to merged in an hour, but
finding out whether it actually helped someone still takes as long as it takes.

My background is in systems where "we'll restart it" wasn't a plan: routers that
carried other people's traffic, and now test software for boxes that go on
aircraft. You learn quickly that working on the bench and working on a live
network, or in the air, are not the same thing. This lesson is about the
distance from bench to production.

## The pipeline, briefly

[Software Release Process: A Checklist for Small Teams](/software/release-process/)
already covers the pipeline itself: versioning, building an artifact once, smoke
tests after deployment, and a rollback path you've tried before you need it. It
also covers the release gates that matter more when agents write the code. I
won't repeat any of that here. This lesson is about what a lead has to decide
around the pipeline.

## Check the user's workflow, not just the service

A deployment can succeed in every technical sense and still deliver nothing. The
health check passes, the version number is right, the logs show no errors, and the
user still can't do what they need to do.

I have an unflattering example of my own. This site went through a
large cleanup this fall, with pages merged, retitled and removed, and redirects
added for the old addresses. Every build passed, and so did every link check.
Then I looked at the analytics for mid-November to early December, and the
most-viewed page on the whole site was the 404 page. It outperformed
the homepage.

When I took a closer look, I found seven pages that had been deleted
or merged over the past two years without proper redirects. Those are
all fixed now. Most of the remaining errors appear to be bots
requesting pages that never existed. Since redirects won't resolve
those, I don't expect the number to drop to zero. [Lesson 7](/software/ai-bug-triage/)
picks up what that number turned out to mean.

The pipeline hadn't done anything wrong, exactly. It checked what I told it to
check. But nobody, me included, had looked at what a reader arriving from an old
link actually saw.

You don't need a new tool to fix this, just a new habit. After each
release, use the software the way a customer does, and start where
they start. Your team opens the new version directly, because they
know where it is. Your customers don't. They come in through a page
they bookmarked last year, a link in an old email, or a command copied
from the user's guide. If any of those still leads to the old version,
or to nothing at all, the release hasn't reached them.

Sometimes you can't test it yourself, because you don't have the
customer's account, equipment, or data. In that case, ask a customer
to share their screen while they try it. Forward deployed engineers do
this for a living: they work alongside customers until the software
solves the problem. A lead can do a small version of the same thing
after every release.

## Documentation for three readers

Every release changes something for at least one of three readers:

- **Users** want to know what changed for them, in their own words, and what to
  do differently.
- **Operators** need to know how to deploy it, how to tell it's healthy, and how
  to roll it back.
- **Developers** need to know what changed in the design, and where the decision
  is recorded.

Agents draft all three well, especially release notes put together from the
merged tasks. Left alone, though, they tend to describe the code that changed
and not what it means for anyone. "Refactored the provider registry" is a true
release note that helps nobody. Tell users what they can do now that they
couldn't do before, and have a person read those notes before they go out.

In Trader, my Go engine for testing trading strategy ideas, every binary is
stamped with the version `git describe` reports, and a user's guide documents
the commands. Neither one is glamorous, but between them they answer the first
two questions anyone asks during an incident: what's running, and how is it
supposed to behave?

## Name the owners before you ship

Three jobs need a person's name on them before a release goes out, even on a
team of one:

1. **Watching it.** Someone looks at the signals that say whether it's working:
   errors, latency, and the business number it was meant to move. A dashboard
   doesn't count unless there's a person who opens it.
2. **Rolling it back.** This is someone who knows how, has the access, and has
   tried it on this kind of release. The decision to roll back stays with a
   person.
3. **Answering when it breaks.** Someone gets the alert and knows what to do
   first. On a small team that's often the same person as the other two, which
   is fine as long as everyone knows who it is.

Agents can help with all three. They're good at summarizing logs, spotting
anomalies, drafting the incident timeline, and even proposing the rollback. What
they shouldn't have by default is the authority to act on production, and I'll
come back to that below.

## What changes when agents write the code

None of the work above is new, but three things about it change when agents are
writing the code.

### More changes, so smaller releases

Agents raise the rate of change. If you keep releasing on the same schedule,
each release carries more, and a problem has more places to hide. Release
smaller and more often, so that each release has one story you can tell and one
thing to roll back. Feature flags help when a change has to merge before it's
ready to turn on.

### Provenance: which change came from which task

When something breaks, the first question is "what changed?" and the second is
"why?" If you can follow a release back to its pull request, its task card and
the decision behind it, the answer is a few clicks away. If you can't, it's an
archaeology dig. Lessons 4 and 5 built most of that chain, and this is where it
pays off.

### Guardrails: the agent prepares, a gate checks, a person releases

A guardrail is a limit the system enforces even when the instructions fail. For
delivery, the important guardrail is about who can release code into production.

This site deploys automatically when a change lands on its main branch, so one
of the rules in its agent instructions is that no agent pushes to that branch.
Every change goes through a branch and a pull request, and CI runs the site's
checks on every pull request before anything merges. The deploy job runs only
for the main branch. An agent can do almost all of the work, but nothing gets
merged, and so nothing reaches readers, until I say so.

The [agency](/software/ai-software-development-life-cycle/) orchestrator does
the same thing one step earlier. Its publishing step starts with a preview of
exactly what would go to GitHub. If I approve it, that's what gets published,
and if anything has changed since the preview, it refuses. Then it opens a draft
pull request and stops. Merging is a separate step that needs its own yes.

Trader's instructions are stricter still about anything that touches a real
account. Agents can download market data when I've approved it, but they can't
place live orders, operate a broker account, or run any other command against a
live service for me. The live broker check is a separate, opt-in target that
reads its token from my shell, never from a file or a command line.

None of these rules assume the agent is malicious. They assume it's helpful,
fast and occasionally wrong, which describes most of us on a busy day.

## Why this matters

Software provides value after the merge, when someone uses it, and for as long
as it keeps working. Agents make everything before the merge faster and leave
everything after it about as hard as it was. If your team measures merges, it's
measuring the cheap part. Check the user's workflow, put names on the three
jobs, and keep production behind a gate, and you're looking after the part that
customers notice.

## Common pitfalls

### No rollback plan

The rollback gets improvised in the middle of the incident, by whoever happens
to be awake.

### Monitoring nobody reads

The dashboards exist, but watching them isn't anyone's job, so nobody does.

### Agent access to production

An agent can deploy, change configuration or touch live data because it was
convenient to set up that way. Nobody notices it has that access until the first
time it does something reasonable but wrong with it.

### Release notes that describe the diff

The notes say what changed in the code and leave out what changed for the user,
so users skip them and support answers the same question all week.

### Checking the service instead of the user

The health check passes and the version is right, but nobody followed the path a
real user takes to see what they actually get.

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

[Lesson 7: Feedback](/software/ai-bug-triage/) covers turning what production tells you into
the next plan, and into changes in how the team, people and agents alike, does
the work. New articles arrive by email when you
[join the email list](/newsletter/).
