---
title: Pointers to cryptographic analysis
url: https://shostack.org/blog/pointers-to-cryptographic-analysis/
source: Shostack & Friends Blog
date: 2026-12-04
fetch_date: 2026-12-05T10:01:54.782869
---

# Pointers to cryptographic analysis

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
3. Pointers to cryptographic analysis

Shostack + Friends Blog

# Pointers to cryptographic analysis

Adam Shostack, Shostack + Associates

Pointers to cryptographic analysis.
![see Ryan's post for an accessible version](/images/blog/img/2026/ryan-hurst-parse-of-nsa-statement-1000w.png)

Earlier this week, Matthew Prince made a lot of waves in the
security world with some [strong statements](https://x.com/eastdakota/status/2128329678633287903?s=20) “do not ignore this,” which
he [then walked back](https://x.com/eastdakota/status/2128381823898337691?s=20), saying “follow the NSA
guidelines.” These have been followed up with breathless stories
in the New York Times ([U.S. Agencies and Tech Giants Urge Cybersecurity
Upgrades as A.I. Concerns Grow](https://www.nytimes.com/2026/12/03/us/cybersecurity-encryption-ai-nsa.html)) and Wall St Journal ([AI Cryptography Breakthroughs Spark Fears of a Bitcoin Doomsday](https://www.wsj.com/finance/currencies/ai-cryptography-breakthroughs-spark-fears-of-a-bitcoin-doomsday-edbd6609)).

The NSA guidelines which Prince references are not very clear. Useful interpretations
come from:

* Ryan Hurst in [Why the NSA wants you to hurry](https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/). (My favorite,
  and the source of the image.)
* Filippo Valsorda’s [What
  to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/). Dives deeper into algorithm
  selection, widely cited.
* Steve Bellovin wrote [The NSA's New Advisory on Encryption Algorithms](https://www.cs.columbia.edu/~smb/blog/2026-12/2026-12-03.html) with
  more cryptographic history and context.
* Chris Soghoian wrote [Silence at NIST, Panic on X: Who Gets to Tell Us Our Encryption Is Broken?](https://soghoian.net/blog/silence-at-nist-panic-on-x/)

My current take is that the most important transition is from
custom cryptographic libraries to ones built into operating
systems and platforms, and to move away from TLS 1.0. The hardest
part of the transition will be in dependencies in unmaintained or
effectively frozen systems. As Ryan points out "Equipment bought
today may still be running in twenty years. Will you be able to
update it?"

Originally published by Adam on 04 Dec 2026

Categories:
  [security](/blog/category/security)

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

[![see Ryan's post for an accessible version](/images/blog/img/2026/ryan-hurst-parse-of-nsa-statement-175w.png)](/blog/pointers-to-cryptographic-analysis/)

### [Pointers to cryptographic analysis](/blog/pointers-to-cryptographic-analysis/)

04 Dec 2026

Pointers to cryptographic analysis.

[![a photograph of a robot, sitting in a library, working on a jigsaw puzzle. The robot holds up the jigsaw puzzle, and snow is falling inside the library](/images/blog/img/2025/appsec-roundup-winter-175w.png)](/blog/appsec-roundup-nov-2026/)

### [Appsec roundup - Nov 2026](/blog/appsec-roundup-nov-2026/)

02 Dec 2026

AI slop drowns the signal, coding agents leak secrets, AI-found bugs strain Microsoft, new threat modeling tools appear, and Space Rogue gets blunt about disclosure.

[![A broken, out of spec coin sits in the coin return tray of a vending machine.](/images/blog/img/2026/validate-dont-sanitize-gemnb-175w.jpeg)](/blog/validate-dont-sanitize/)

### [Validate, Don't Sanitize](/blog/validate-dont-sanitize/)

19 Nov 2026

Sanitization is almost always a mistake, and it’s important to understand why.

[![A robot sits beside a small carry-on suitcase while contemplating what to pack from the mountain of choices beside it.](/images/blog/img/2026/defenses-tradeoffs-175w.jpeg)](/blog/modeling-and-analyzing-defenses/)

### [Defenses: Protect, Detect, Respond and much more (Threat Model Thursday)](/blog/modeling-and-analyzing-defenses/)

12 Nov 2026

How do you choose defenses when you can’t cover everything and useability is something you shouldn't trade away?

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

[Podcasts](/blog/category/podcasts), [Videos](/blog/category/videos) + [Webinars](/blog/category/webinars)

Our site works best with Javascript enabled, however we have done our best to minimize any negative impacts to your experience without it.

* [Shostack + Associates on LinkedIn](https://www.linkedin.com/company/shostack-associates/?viewAsMember=true)
* [Shostack + Associates on Infosec.Exchange](https://infosec.exchange/%40shostackassociates)
* [Stostack + Associates on YouTube](https://bsky.app/profile/shostackassociates.bsky.social)
* [Shostack on Github](https://github.com/adamshostack/)
* © 2021-2026 Shostack + Associates  |  [Privacy Policy](/privacy-policy)
* [Stostack Videos on YouTube](https://youtube.com/c/shostack)
* [Contact Shostack and Associates](/contact)
* Call +1 866-APP-SECURE
* [Sitemap](/sitemap)