---
title: On the AI Cryptography “Crisis”
url: https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html
source: Schneier on Security
date: 2026-12-29
fetch_date: 2026-12-30T08:52:10.326329
---

# On the AI Cryptography “Crisis”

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

## On the AI Cryptography “Crisis”

I am not very worried about AIs “breaking” the cryptographic systems in current use. Yes, AIs are going to find all sorts of theoretical results, and maybe even some practical results…but conventional software security is so much worse.

Peter Gutmann wrote a [nice essay](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) about this:

> Let’s go back in time a bit. In 2012 a number of researchers independently discovered that the keys that a great many sites were using for DKIM email protection were extremely weak, going as low as 384 bits for RSA. This use of weak keys was pervasive across a who’s-who of sites that were tested, including Amazon, Apple, Dell, eBay, HP, HSBC, LinkedIn, Match.com, PayPal, SBCGlobal, Twitter, US Bank, and Yahoo. Out of a total of nearly 12,000 DKIM-using domains, over 4,000 were using keys so weak that they could be broken by a dedicated individual. A full fourteen years later there were still nearly 2,500 organisations using keys under 1024 bits, alongside 18 who had published their DKIM private keys in the DNS.
>
> Aaaand… nothing happened. Despite many of the DKIM keys being laughably weak, there is no evidence that anyone ever attacked them because they weren’t protecting anything worth attacking. The lack of effectiveness was informally confirmed more than a decade later when an evaluation of a range of email providers and software that used DKIM (alongside other email-protection mechanisms like SPF and DMARC) found that all of them were vulnerable to a range of spoofing attacks, making the strength, or lack thereof, of the crypto used irrelevant.

Read the whole thing.

Tags: [AI](https://www.schneier.com/tag/ai/), [cryptography](https://www.schneier.com/tag/cryptography/)

[Posted on December 29, 2026 at 7:04 AM](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html) •
[16 Comments](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html#comments)

### Comments

Victor Winters •
[December 29, 2026 7:46 AM](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html/#comment-460825)

It seems like AI is good at reworking current knowledge to try to make breakthroughs.

For example, in mathematics, the advances that have been made depended on tying current knowledge together in different ways.

In the case of breaking encryption methods, it seems more likely that to make breakthroughs would take much more than just reworking current knowledge.

I find it somewhat soothing by how often I ask AI a question and its answer has one or more obvious issues. It also makes me rather nervous.

Even the simplest of things can be an issue.

Yeah. AI may be good at putting ideas together, but that doesn’t mean that the results are reasonable and relevant. I have yet to see anything that makes me thing that AIs are going to actually be able to create new knowledge anytime soon.

yet another bruce •
[December 29, 2026 8:19 AM](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html/#comment-460826)

I am not sure how far Gutmann’s observations about DKIM generalize. I imagine that if HSBC had been using a similarly weak RSA key for TLS some jolly joker would have had a MITM field day.

Ferentarius •
[December 29, 2026 8:38 AM](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html/#comment-460830)

The problem isn’t that cryptographers are solving difficult problems. It’s that the industry sometimes confuses the difficulty of solving a problem with the importance of solving it.

An adversary doesn’t need to win a mathematical competition when administrative privileges are available through a phishing email.

Prepare for tomorrow’s threats, but don’t neglect today’s compromises. Cryptography is a security control, not a security strategy. The threat model should drive the technology, not the other way around.

Clive Robinson •
[December 29, 2026 8:59 AM](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html/#comment-460831)

@ yet another bruce,

> “I imagine that if HSBC had been using a similarly weak RSA key for TLS some jolly joker would have had a MITM field day.”

We kind of have proof that would probably not have happened.

You might remember from October this year a CA apparently had an error in a script that cut the size of a random number down to a byte?

The result was the CA ended up using 4 as the random number.

<https://www.theregister.com/security/2026/10/20/indian-certification-authority-emudhras-private-keys-compromised-one-of-them-was-the-number-4/5304312>

Whilst that business nolonger signs as a CA, I’ve not seen any Internet / Tech news saying that these private keys got exploited before they were revoked.

Clive Robinson •
[December 29, 2026 9:24 AM](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html/#comment-460832)

@ ALL,

In his essay Peter notes,

> *“you’ve probably never heard of EUF-CMA and its close cousin SUF-CMA, they’re part of a bunch of things cryptographers have made up to use against other cryptographers in arguments over whose design is the more cromulent”*

Asside of the nice use of a made up word from The Simpsons you can see from,

<https://blog.cryptographyengineering.com/euf-cma-and-suf-cma/>

Why he said it.

But if you read the last sentence of the ultimate paragraph on the page you find some really good news 😉

> “This might seem like a silly requirement, but it matters in some protocols. For example, this sort of malleability is possible in the ECDSA signature scheme, and has led to many problems in Bitcoin.”

Anything that leads to the Cryptocoin fan bois getting a pain in the wallet is always good news 😉

Clive Robinson •
[December 29, 2026 9:40 AM](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html/#comment-460833)

@ Victor Winters,

With regards to,

> “In the case of breaking encryption methods, it seems more likely that to make breakthroughs would take much more than just reworking current knowledge.”

We have proof that is not the case.

You might remember there was a bit of a shock when one of the candidate s for NISTs “Post Quantum Computing” competition (SIKE). Got not just theoretically broken but practically broken by software in four minutes running on a ten year old desktop,

<https://spectrum.ieee.org/quantum-safe-encryption-hacked>

It was based on work done a quarter of a century ago.

K.S •
[December 29, 2026 9:41 AM](https://www.schneier.com/blog/archives/2026/12/on-the-ai-cryptography-crisis.html/#comment-460834)

2027 could be a painful year for cryptographic security. AI doesn’t need to break the math; it can find where constant time breaks.

Researchers found timing flaws in the official reference code for CRYSTALS-Kyber (Kybe...