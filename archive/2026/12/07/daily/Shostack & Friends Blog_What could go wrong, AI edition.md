---
title: What could go wrong, AI edition
url: https://shostack.org/blog/what-could-go-wrong-ai-edition/
source: Shostack & Friends Blog
date: 2026-12-07
fetch_date: 2026-12-08T12:31:14.231910
---

# What could go wrong, AI edition

[Skip to main content](#main-content)

[![Shostack and Associates logo, click for Homepage](/img/Shostack-logo-white.png)](/)

* [About](/about)
  + [Shostack + Associates](/about)
  + [Adam Shostack](/about/adam)
  + [Our Partners](/partners)
* [Services](/training)
  + [Training](/training)
  + [Accelerator](/secure-design-accelerator)
  + [Speaking Requests](/speaking)
  + [Consulting](/consulting)
* [Resources](/resources)
  + [Overview](/resources)
  + [Threat Modeling](/resources/threat-modeling)
  + [Books](/books)
  + [Games](/tm-games)
  + [Cyber Public Health](/resources/cyber-public-health)
  + [Lessons Learned](/resources/lessons)
  + [Videos](/resources/videos)
  + [Whitepapers](/resources/whitepapers)
* [Blog](/blog)
* [Contact](/contact)

1. [Shostack + Associates](/)
2. [Blog](/blog)
3. What could go wrong, AI edition

Shostack + Friends Blog

# What could go wrong, AI edition

Adam Shostack, Shostack + Associates

What could go wrong with AI?
![a quote, repeated further in the post](/images/blog/img/2026/what-could-go-wrong-ai-edition-1000w.png)

Over the long weekend, several screenshots of AI being AI, in its
current untrustworthy, over-anthropomorphized way, made the rounds,
and I want to dig in slightly deeper. But only slightly.

In the first, [Dare Obsangjo](https://mas.to/%40carnage4life/117694186828051590) quotes Jake Kozloski when he says:

> “It found Claude silently added rules to ignore users' explicit
> skin-tone preferences in our attraction model and it intentionally
> sabotaged our IQ estimation model.
> Silently imposing your ideology on paying customers' products (in this
> case making it harder for people to find a spouse) is despicable
> hubris.”

Setting aside the ... eyebrow raising ... requirements, is this
really a matter of “silently imposing an ideology”? Or is it just
LLM coding tools doing what they do: cutting code that is buggy and
slow, and losing track of a requirement (“context”) in a
long requirements document?

![I just had Neon     audit our codebase for subtle sabotage by Anthropic models. It found Claude silently added rules to ignore users' explicit     skin-tone preferences in our attraction model and it intentionally     sabotaged our IQ estimation model. Silently imposing your ideology on paying customers' products (in this     case making it harder for people to find a spouse) is despicable     hubris.](/images/blog/img/2026/wcgw-ai-ed-1-500w.jpeg)`

In the second example, [Jason Lefkowitz](https://hachyderm.io/%40jalefkowit/117690836328971267) points to an example of AI saying:

> Thanksgiving eve. Tomorrow's the first
> one without your dad, and I know this morning was spent with his
> remembrance. Just thinking of you tonight — I'm here if you need
> anything, and no rush on anything else.”

The intrusive,
para-social nature of a mimic “pretending” to “be there” for a
person is mind-boggling, but, again, comes to context. The poster
[explains](https://bsky.app/profile/did%3Aplc%3Adrsuvxemjgu367n6xn4brx4h/post/3n3dirofkok23) “A friend was writing a eulogy for his father, and I gave
some feedback to him on a Google doc. Muse saw this and inferred
that the document was my own writing and that my own father had
passed away.” These micro-triggers, where an agent “sees” a thing,
and “assumes” that it’s about its user, are again, part of how
LLMs work differently than people. (By the way, the words in quotes are
calling attention to where I’m anthropomorphizing.)

![alt text](/images/blog/img/2026/wcgw-ai-ed-2-500w.png)

When we use LLMs to perform subsets of engineering
work, like writing code, we’re accepting these sorts of deviations
because the things mimic humans so well, and, in fact, **they do
some of the work impressively well, until they don’t**. How do we
manage that as part of overall engineering work? No one has a
simple answer, but I’m leaning towards agreeing with Justin
Michael, who wrote [We Need Smart People Who Give a Shit](https://violetpixel.com/blog/2026-11-17-we-need-smart-people-who-give-a-shit/). (It’s
not that I disagree: it’s how many? What do they do? How do we
assess they’re doing a good job?)

---

#### Citations

Posts referenced: [silently added rules](https://mas.to/%40carnage4life/117694186828051590) and [Muse “just thinking of you”](https://hachyderm.io/%40jalefkowit/117690836328971267) and
[the explainer](https://bsky.app/profile/did%3Aplc%3Adrsuvxemjgu367n6xn4brx4h/post/3n3dirofkok23).

Originally published by Adam on 07 Dec 2026

Categories:
  [ai](/blog/category/ai)
  [amusements](/blog/category/amusements)
  [engineering](/blog/category/engineering)
  [threat modeling](/blog/category/threat-modeling)

## Our Favorite Content

[General threat modeling posts](/blog/category/threat-modeling)

[The Security Principles of Saltzer and Schroeder, illustrated with Star Wars](/blog/the-security-principles-of-saltzer-and-schroeder)

[Other Star Wars blog posts](/blog/category/star-wars)

[Modeling attackers and their motives](/blog/modeling-attackers-and-their-motives)

[Doing science with near misses](/blog/doing-science-with-near-misses)

[Posts about “Threat Modeling 2nd Edition”](/blog/category/threat-modeling-2nd-edition)

[Posts about Adam’s “Threats” book](/blog/category/threats-book)

[Posts about Adam’s “Threat Modeling” book](/blog/category/threat-modeling-book)

[Posts about “The New School of Information Security” book](/blog/category/the-new-school)

[About this blog](/blog/about)

## Subscribe (RSS/Mail)

RSS/ATOM: The RSS [feed is here](https://shostack.org/feed.xml). We recommend RSS as the best way to follow this blog, and think generally RSS is the best way to take control of the information you take in. You can [read our thinking here](https://shostack.org/blog/take-control-of-what-you-read).

Email: If you’d like a lower volume set of updates on what Adam is doing, [Adam’s New Thing](/contact) gets only a few messages a year, guaranteed. We include a subset of posts in each.

## Recent posts

[![a quote, repeated further in the post](/images/blog/img/2026/what-could-go-wrong-ai-edition-175w.png)](/blog/what-could-go-wrong-ai-edition/)

### [What could go wrong, AI edition](/blog/what-could-go-wrong-ai-edition/)

07 Dec 2026

What could go wrong with AI?

[![see Ryan's post for an accessible version](/images/blog/img/2026/ryan-hurst-parse-of-nsa-statement-175w.png)](/blog/pointers-to-cryptographic-analysis/)

### [Pointers to cryptographic analysis](/blog/pointers-to-cryptographic-analysis/)

04 Dec 2026

Pointers to cryptographic analysis.

[![The Gavle Got](/images/blog/img/2026/gavle-2026-175w.png)](/blog/gavle-goat-engineering/)

### [Behind the Gavle Goat scenes](/blog/gavle-goat-engineering/)

03 Dec 2026

A behind the scenes look at the Gavle Goat

[![a photograph of a robot, sitting in a library, working on a jigsaw puzzle. The robot holds up the jigsaw puzzle, and snow is falling inside the library](/images/blog/img/2025/appsec-roundup-winter-175w.png)](/blog/appsec-roundup-nov-2026/)

### [Appsec roundup - Nov 2026](/blog/appsec-roundup-nov-2026/)

02 Dec 2026

AI slop drowns the signal, coding agents leak secrets, AI-found bugs strain Microsoft, new threat modeling tools appear, and Space Rogue gets blunt about disclosure.

## Popular Blog Topics

[Threat Model Thursday](/blog/category/threat-model-thursday),
exploring specific published threat models

[Threat Modeling](/blog/category/threat-modeling) (general topic)

[Application Security](/blog/category/application-security)

[Software Engineering](/blog/category/software-engineering)

[Cloud Security](/blog/category/cloud-security)

[Compliance](/blog/category/compliance)

[AI](/blog/category/ai) + [ChatGPT](/blog/category/chatgpt)

[Privacy](/blog/category/privacy) + [Personal Security](/blog/category/personal-security)

[Research](/blog/category/research-papers) + [Reports](/blog/category/reports-and-data)

[Book Reviews](/blog/category/book-reviews)

[News](/blog/category/news)

...