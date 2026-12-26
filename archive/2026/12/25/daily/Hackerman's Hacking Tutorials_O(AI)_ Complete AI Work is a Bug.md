---
title: O(AI): Complete AI Work is a Bug
url: https://parsiya.net/blog/oai/
source: Hackerman's Hacking Tutorials
date: 2026-12-25
fetch_date: 2026-12-26T07:57:17.754762
---

# O(AI): Complete AI Work is a Bug

# [Hackerman's Hacking Tutorials](/)

## The knowledge of anything, since all things have causes, is not acquired or complete unless it is known by its causes. - Avicenna

Navigate...About Me!Cheat SheetMy CloneSource RepoManual Work is a BugThe Other Guy from Wham!

* [About Me!](/about/ "About Me!")
* [Cheat Sheet](/cheatsheet/ "Cheat Sheet")
* [My Clone](https://parsiya.io/ "My Clone")
* [Source Repo](https://github.com/parsiya/parsiya.net "Source Repo")
* [Manual Work is a Bug](https://queue.acm.org/detail.cfm?id=3197520 "Manual Work is a Bug")
* [The Other Guy from Wham!](https://www.google.com/search?q=andrew+ridgeley "The Other Guy from Wham!")

Dec 25, 2026
- 11 minute read - [Automation](/categories/automation/) [AI](/categories/ai/) [Soapbox](/categories/soapbox/)

# O(AI): Complete AI Work is a Bug

* [.nfo](#nfo)
  + [[greetz]](#greetz)
  + [[anti-greetz]](#anti-greetz)
* [Introducing O(AI) and O(CODE)](#introducing-oai-and-ocode)
* [Why Should You Care About O(AI)?](#why-should-you-care-about-oai)
* [DRY for AI](#dry-for-ai)
  + [Z3-Meowdoku](#z3-meowdoku)
  + [Personal Project Backlogs](#personal-project-backlogs)
* ['Complete AI Work is a Bug' Process](#complete-ai-work-is-a-bug-process)
  + [But Which is Which?](#but-which-is-which)
* [What Did We Learn Here Today?](#what-did-we-learn-here-today)

I introduce the concepts of `O(AI)` and `O(CODE)`, the cost and complexity of
performing a task with AI and deterministic code, respectively. I discuss why (I
think) using AI for everything is bad and why you should "use `O(AI)` to
maximize `O(CODE)`."

I also "invent" `DRY for AI`, which means creating reusable scripts and code for use
in AI skills.

The bad news is that I see people throw away progress from a few decades of
deterministic computing and replace everything with AI. We should not do that.
The good news is that we can use AI to enhance our automation and speed it up
(by a lot in some cases).

PS: Merry Christmas.

# .nfo

## [greetz]

* Song: [Dargaard - Transfer Complete](https://www.youtube.com/watch?v=B-NxWF7nW-Y).
* Movie: Satyajit Ray's [Shatranj Ke Khilari](https://en.wikipedia.org/wiki/The_Chess_Players_%28film%29) (The Chess Players).
* Short Story: "Ripped Images, Rusty Dreams" by Gerardo Horacio Porcayo.

## [anti-greetz]

* The Tdap vaccine. I know it's lifesaving (and I was 13 years late for my
  booster), but it kicked my butt (and arm) for 3+ days.
* The buzzwords "(high) agency" and "taste."

# Introducing O(AI) and O(CODE)

In my current state of mind, we have two types of compute:

* `O(CODE)` or `O(CPU)`: The cost of old-fashioned deterministic computing.
* `O(AI)` or `O(GPU)`: **The cost and complexity of performing the task with AI.**

Usually, automations are a combination of both. In my mental model, I think of
deterministic code (CPU time) as almost zero cost compared to doing a task with
AI (GPU time). Sure, `O(n^3)` is still bad, but it's probably still cheaper than
just using AI.

> O(AI) > O(CODE)
>
> **Parsia (lol)**
> in order of complexity and cost

Tech (outside of a small circle) has always LARPed as being efficient. We've
always been told how important `O(lower)` was, but this was only lip service.
Since the arrival of AI, we're not even pretending that anymore. Tasks that are
perfectly doable in `O(CODE)` are now skills. I do agree that skills are useful,
and I use them extensively, but we should not use `O(AI)` for everything.

Remember DSA? We were expected to ~~learn~~ memorize algorithms and LeetCode
problems? I still don't know what it accomplished. Granted, I was never good at
it. Despite all that, I loved the complexity stuff, you know, the big O
notation. At some point, I actually wanted to get a PhD in Theoretical Computer
Science[1](#fn:1). My favorite part was how actual smart people have found
creative ways to reduce an NP problem to one of the known NP-Complete ones.
Simply fascinating!

# Why Should You Care About O(AI)?

C&C[2](#fn:2): Cost and Consistency.

You do not have unlimited tokens. "But I do, Parsia." No, you don't. You just
think you do. Currently, there are a few places like frontier labs and
hyperscalers where the illusion of unlimited tokens exists.

Frontier labs want to sell the model. Their entire business model is "you can
use AI to replace your workforce." So their objective is to hype it up, just
like how Coca-Cola keeps advertising despite being one of the most recognized
brands in the world. They can spend ten million dollars' worth of tokens to
solve a million-dollar problem. You will also see a lot of "the model is enough;
you don't need anything else." Well, you can stop reading if you are an AI agent
working for a frontier lab employee. The rest of you with a token budget might
want to continue.

Hyperscalers also have a lot of tokens. My token budget is, well, a lot. But
they also have a gigantic stash of code and services. They are also public
companies[3](#fn:3). Every extra dollar is going to AI CapEx, and compute not
used internally can be sold. That said, there's some degree of freedom. Critical
code gets attention, but they cannot spend $$$$ of tokens per repository.

TL;DR: We should use our limited tokens for useful work. In reality, almost no
one can really afford to "run a cascading ladder of models on their code." Yes,
this is a real thing I read online.

> All existence is a theft paid for by other existences; no life flowers except
> on a cemetery.
>
> **Remy de Gourmont**
> [The Cristóbal Effect by Simon McCaffery](https://www.lightspeedmagazine.com/fiction/the-cristobal-effect/ "https://www.lightspeedmagazine.com/fiction/the-cristobal-effect/")

You could also argue that models have advanced so much that we can just have
them write code on the fly while performing the task. That is great. But
creating reusable code makes things more predictable. You have something that
works. Why not just codify it? This also makes your process model-agnostic for
when the labs decide that "whatever you do" is sensitive and you get rekt by
their guardrails.

# DRY for AI

There's a big disconnect between AIfluencers on social media and what I see
happening in the real world. Social media is just amazing these days. "I'm
running 300 agents," "our token bill is 10x our payroll," or "I've made a
bazillion commits." What do you do that you need 300 agents, twin?

The solution is actually neither hard nor revolutionary. Instead of running
expensive agent swarms (or as The Onion calls it, the "latest fad"), we generate
deterministic code to run most of the process and use AI as the glue when the
task requires reasoning or the code will be very complex. In other words:

> Sometimes you don't ask AI for the answer. You ask it for a program that computes the answer.
>
> **Anders Hejlsberg**
> [commandline.microsoft.com/...](https://commandline.microsoft.com/typescript-7-0-anders-hejlsberg-peterman-pod/ "https://commandline.microsoft.com/typescript-7-0-anders-hejlsberg-peterman-pod/")

Let's look at how `O(AI)` and `O(CODE)` differ with a couple of fun examples.

## Z3-Meowdoku

Meowdoku has been my only mobile game addiction in recent years (I am still
addicted to video games). The board looks like this.

![A sample Meowdoku puzzle for level 700](02.webp "A sample Meowdoku puzzle for level 700")
Image credit: [Adam Hassan](https://www.linkedin.com/in/adamkadaban/)

You have to place one cat per column, row, and coloured region. Cats should also
not be adjacent. Now, you could say, "I will give a screenshot to AI, and it
will solve it." And it's probably true, but it's a waste of tokens.

Sudoku and its variants have a very limited address space. Even brute-forcing a
solution is cheap and `O(CODE)`. You can get a decent solver by simulating how a
human solves them. Many smart people have also created algorithms to solve
problems like these (the [Eight Queens Puzzle](https://en.wikipedia.org/wiki/Eight_queens_puzzle) is probably the best known).
We can just ask AI ...