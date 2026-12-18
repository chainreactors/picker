---
title: New Cryptanalytic Results Against ECC
url: https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html
source: Schneier on Security
date: 2026-12-17
fetch_date: 2026-12-18T07:28:47.050096
---

# New Cryptanalytic Results Against ECC

# [Schneier on Security](https://www.schneier.com/)

Menu

* [Blog](https://www.schneier.com)
* [Newsletter](https://www.schneier.com/crypto-gram/)
* [Books](https://www.schneier.com/books/)
* [Essays](https://www.schneier.com/essays/)
* [News](https://www.schneier.com/news/)
* [Talks](https://www.schneier.com/talks/)
* [Academic](https://www.schneier.com/academic/)
* [About Me](https://www.schneier.com/blog/about/)

### Search

*Powered by [DuckDuckGo](https://duckduckgo.com/)*

Blog

Essays

Whole site

### Subscribe

[![Atom](https://www.schneier.com/wp-content/uploads/2019/10/rss-32px.png)](https://www.schneier.com/feed/atom/)[![Facebook](https://www.schneier.com/wp-content/uploads/2019/10/facebook-32px.png)](https://www.facebook.com/bruce.schneier)[![Twitter](https://www.schneier.com/wp-content/uploads/2019/10/twitter-32px.png)](https://twitter.com/schneierblog)[![Email](https://www.schneier.com/wp-content/uploads/2019/10/email-32px.png)](https://www.schneier.com/crypto-gram)

[Home](https://www.schneier.com)[Blog](https://www.schneier.com/blog/archives/)

## New Cryptanalytic Results Against ECC

Eike Kiltz, a human cryptographer, just published a [new cryptanalytic result](https://hexagonmath.org/pdf/2612.03048v1) against ECC. He improved on [another cryptanalytic result](https://hexagonmath.org/pdf/2612.02490v1), published by Kaiya Zhang, another human cryptographer, just a day earlier.

Thomas Ptacek’s [comments](https://news.ycombinator.com/item?id=50926820):

> If this holds this is a huge result. The constant factor in Zhang’s attack from yesterday was sqrt(12), and at that bound the crossover point for this attack (where it starts beating Pollard’s rho) was impractical and past mainstream curve strength. At c=2, rather than c=sqrt(12), we’d be in “P-256 and secp256k1 are dead” terrain. But the bounds currently hide a huge constant factor that takes the attack off the table as stated.
>
> Still, a drastic change in the trajectory of this line of attacks, in the span of just 12-24 hours.
>
> Note that the author of this work and Zhang himself are both academic cryptographer/mathematicians.

Did either of these cryptographers use AI to help them with their research? I actually don’t care. It’s a really exciting time in cryptography right now.

Related: An amusing [obituary](https//www.int08h.com/post/p-256-obituary/) for ECC P-256.

EDITED TO ADD: Zhang used GPT 6.3 Astra.

More [commentary](https://scottaaronson.blog/?p=10496).

Tags: [algorithms](https://www.schneier.com/tag/algorithms/), [cryptanalysis](https://www.schneier.com/tag/cryptanalysis/), [cryptography](https://www.schneier.com/tag/cryptography/)

[Posted on December 17, 2026 at 7:06 AM](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html) •
[10 Comments](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html#comments)

### Comments

Yohan Berthaud •
[December 17, 2026 7:51 AM](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html/#comment-460553)

What about Curve25519? It’s not obvious at first read why this result wouldn’t be applicable to it

wiredog •
[December 17, 2026 8:20 AM](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html/#comment-460555)

Fun footnote on the obit.

Ferentarius •
[December 17, 2026 10:20 AM](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html/#comment-460557)

If someone asks whether these cryptographers used machines to think for them; I tell them, man has always sought to replace his own mystery with tools. But the real marvel is not in the metal or the code—it is that in this age of restless ciphers, people still sense awe, for without awe, knowledge is dust.

Not really anonymous •
[December 17, 2026 11:26 AM](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html/#comment-460558)

Curve25519? It’s not obvious why it would apply to it either. Curve25519 has design constraints to make it resistant to some things P256 isn’t. Until someone describes what the actual attack is, we won’t know.

freedom •
[December 17, 2026 11:42 AM](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html/#comment-460559)

> Eike Kiltz, a human cryptographer,

Is there any other kind?

Clive Robinson •
[December 17, 2026 1:23 PM](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html/#comment-460562)

@ Bruce, ALL,

You cheerfully say,

> “It’s a really exciting time in cryptography right now.”

Hmm, I guess most people would not pick “exciting” maybe replace it with “frightening” or even “shorts changing” 😉

But to me it represents “collateral insecurity”…

Every time complex software gets changed it has high risk of insecurity due to just complexity[1]. Peps only need observe Microsoft this year to see that whilst the squeeze gives juice, they tend to forget that the harder the squeeze the greater the splatter…

And it’s cleaning up the splatter that takes the most work.

I’m not arguing that we should not make the changes, just cautioning that this would normally give a decade of cleanup… Now however it may be an endless “Red Queens Race” as Current AI LLM and ML systems alternates between,

1, Solving / breaking math
2a, Finding vulnerabilities
2b, Building working attacks

All not by “thinking or reasoning” but by simply shuffling “known issues” around with a bit of fuzzing, way way faster than humans can.

However the expected life-time of Current AI LLM and ML Systems is coming to an end as the curves indicate. When the successor to LLM and ML comes along, and it almost certainly will, and potentially fairly soon a question arises,

“What will be the effective gain in performance and in what direction?”

With the subsequent question of,

“What will that effect with regards security?”

Our host @Bruce noted getting on for two decades ago,

> *“Attacks always get better, they never get worse”*

Thus arguably,

**“At some point the security of usable connected systems, as we currently build and use them, will not be able to keep up.”**

In fact based on Microsoft’s bad year, and the fact that even CVEs are apparently not capable of keeping up, suggests that practically we may have crossed over already.

Which implies that we need a significant “re-think” about “on-line”.

Our host noted a few short weeks back, only half jokingly that as far as secure communications via online “Key Exchange Mechanisms”(KEM) we may have to fall back on the “One Time Pad”…

> *“Our nukes might refuse to detonate and our fighter jets might fall out of the sky, but we will still be able to communicate securely using one-time pads. There’s an optimism in that.”*

<https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html>

But people need to consider what happens if KEM systems get not a partial break but a full break…

Quantum Computing sufficient to break modern KEM systems may never happen but other AI assisted research into maths might break KEM systems.

Consider in essence KEM systems rely on the assumption “One Way Functions” with trap doors exist. Following it down you come to the P!=NP question that is not proved or refuted so still open. For very many reasons finding a proof or a refuting counter proof would have major consequences in many things and One Way Functions with Trap doors used in KEM is one of them.

It is in effect a mathematical mountain that would be a way to get your name immortalised if you scaled it first, oh and a trifling million dollars from the Clay Institute. So you can be sure people are not just thinking about it but actively using AI as an assistant.

And we have reason to believe that both Anthropic and OpenAI are working on it,
<https://www.coindesk.com/tech/2026/12/11/ai-is-solving-the-math-that-once-seemed-impossible-what-does-that...