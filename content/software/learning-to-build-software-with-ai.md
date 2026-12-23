---
draft: true
---

<!--
- Series editorial notes, not article copy:
- Teach what I know. Document what I’m learning. Be honest about the
  difference.
- Keep “I want to write about it now…” central. Capture the reasoning
  while it’s fresh.
- Make room for readers to teach me. Ask what they tried and what
  happened, then follow up when their advice changes how I work.

Things worth saying when they’re true:
- I don't know yet.
- This is working for me, but I haven't tried the alternatives.
- I spent considerably more time automating this than it would have taken to do it manually.
- I was wrong about this in an earlier article.
- I'm beginning to think I don't need an agent for this at all.
-->

# I know how to build software. I’m learning how to do it with AI.

“Claude, write the code. GPT, review it.”

That’s about how long it takes me to explain what I’d like to
automate. Then I start figuring out how to do it.

AI has made writing code, writing unit tests and reviewing changes
incredibly fast for me. I’m finding it useful well before I get to the
code, when I’m still figuring out what to build, what to leave out and
how to break the work up into GitHub issues.

Naturally, I’d like to string some of this together so I don’t have to
sit here and walk it through every step. The trouble is, I’m beginning
to appreciate how much I left out of those two sentences.

## What does the reviewer get to see?

In [The Delivery Loop](https://rustyeddy.com/software/delivery-loop/)
I wrote about a mistake on this site. An agent drafted a new title for
an article about Trader, my trading software. The title claimed the
code ran “the same for backtests and live trading.” Every automated
check passed. The change made it through review and got merged.

That version of Trader couldn’t trade live.

What caught the mistake the next day was another rewrite of the
article. This time the writer had worked from the current code. The
two versions didn’t agree.

Now suppose I’d automated the review. Would I have thought to give an
agent reviewing a title on my website access to the source code for my
trading software?

I doubt it.

I know which version of Trader the article is about. I know where the
code is. I carry quite a bit of that sort of information around in my
head, which is a poor place for an automated reviewer to look.

## How much software am I going to build to build software?

Take something as mundane as filing a GitHub issue. I can have an
agent draft it and read it before I tell the agent to file it. If I
want to keep that arrangement, is telling the agent to wait for my
approval good enough? Or should I make sure the agent doing the
drafting can’t write to GitHub in the first place?

Then there’s the fun part for a programmer. Do I already have a tool
that does what I need? Should I use an MCP server? Would a Bash script
do? At what point would I be better off writing a little Go program
that calls the GitHub REST API?

I’m also trying to sort out what I’m learning. If I get this working
on one platform and switch to another, how much of what I learned
about working with language models comes with me? How much did I just
learn about that particular platform?

Even picking a model gets complicated. I’d like to know what a review
costs me, including the time I spend sorting through the comments and
the cost of sending the work back for another pass. How do I keep
track of that well enough to know whether the cheaper model saved me
anything?

I’m an experienced software engineer. I’m a newbie at this part of the
job. It’s a little odd to sit down to write a series about building
software with AI and realize how much of it I’d like somebody to
explain to me.

I want to write about it now, while I can still remember why an idea
that didn’t work seemed like such a good idea when I tried it. When
something works well enough that I use it again on the next project, I
want to show you that, too.

I’ve got a question already for the next article, on planning. Suppose
we spend an hour kicking around ideas for a first release. Some of
them are pretty good. We even agree we ought to do them someday.

When I ask an agent to turn that conversation into GitHub issues, how
do I make sure it knows which ones we actually agreed to build?
