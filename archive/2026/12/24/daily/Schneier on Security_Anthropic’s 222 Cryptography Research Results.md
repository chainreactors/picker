---
title: Anthropic’s 222 Cryptography Research Results
url: https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html
source: Schneier on Security
date: 2026-12-24
fetch_date: 2026-12-25T08:19:08.893677
---

# Anthropic’s 222 Cryptography Research Results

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

## Anthropic’s 222 Cryptography Research Results

Without fanfare or explanation, Anthropic created a [Github repository](https://github.com/anthropics/crypto-notes/tree/main/notes) with 222 cryptography research papers. [Initial perusals](https://symbolic.software/blog/2026-12-23-anthropic-crypto-dump/) aren’t very positive:

> Takeaway:
>
> AI-assisted theorem proving is genuinely useful for formalizing well-scoped mathematics, and some of the pure-math and complexity notes in this repository check out cleanly.
>
> What breaks down here is the gap between volume-driven headlines and engineering reality. In the theoretical notes, “public-key encryption from symmetric cryptography” repeatedly turns out to mean unrunnable constructions with 2^2^2^2^42,000-bit keys built on broken MACs or universe-wide toy ciphers. In the applied notes that touch NIST standards and shipping Rust code, the same Lean badges sit over quantum reductions slower than brute force (000007), quantum password proofs that collapse after 80,700 logins (000005), modified NIST finalists that assume away their own unforgeability (000006), constant-time proofs that leak decrypted ML-KEM secrets on Apple M2 silicon (000003), and an 88-standard specification library with an estimated 80 to 170 undocumented omissions (000014).
>
> Dumping 222 dense notes in one release ensures that titles and “proved in Lean” badges travel far faster than anyone can check the fine print. A formal proof only guarantees that a conclusion follows from its definitions and assumptions. Deciding whether those definitions match real hardware, whether the assumptions hold up, and whether the bounds mean anything at real sizes is still design-level cryptographic judgment.

Tags: [AI](https://www.schneier.com/tag/ai/), [cryptography](https://www.schneier.com/tag/cryptography/)

[Posted on December 24, 2026 at 7:07 AM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html) •
[15 Comments](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html#comments)

### Comments

[Sander](https://sanderdorigo.nl/) •
[December 24, 2026 7:55 AM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html/#comment-460699)

It makes sense. Anthropic isn’t really interested in “solving” anything, it only needs the headlines and the buzz. It’s why they’ve largely moved away from finding scary software vulnerabilities and moved to scary cryptographic “weaknesses.”

Just remember some time in 2027 those investors need their tens of billions of invested VC dollars back and they’re still not even remotely close to being profitable.

Right now they’re brute-forcing their way into relevancy but just like with software: we’ll all just get better at it and move on.

Ferentarius •
[December 24, 2026 8:34 AM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html/#comment-460701)

Anthropic has achieved what philosophers have attempted for centuries: the formal verification of an illusion. Two hundred and twenty-two papers, thousands of theorems, and enough assumptions to make God look like an empiricist. The tragedy is not that artificial intelligence makes mistakes, but that it can manufacture intellectual confidence faster than humanity can manufacture doubt. Apparently, even the apocalypse will come with a Lean certificate.

freedom •
[December 24, 2026 10:22 AM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html/#comment-460704)

> Anthropic has achieved

The only thing they have achieved is infinite corruption. Not that hard when you are an accomplice of the U.S. governemnt.

All those terawatts powering…more U.S. corruption. An impressive achievment of sorts. Maybe.

lg •
[December 24, 2026 10:34 AM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html/#comment-460706)

It is assumed, without any stated justification, that mysanthropik will just take these criticisms and feed them back to the machine in a repeating loop until the machine gets good enough at hiding the flaws to where they can get past the critics so we can continue to enjoy the show.

MisanthropAI •
[December 24, 2026 11:58 AM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html/#comment-460707)

@lg
Re: mysanthropik

The ultimate triumph of artificial intelligence will not be the elimination of error, but the perfection of its concealment. Man needed centuries to develop hypocrisy; the machine merely requires a feedback loop. Eventually, even the critics will become unpaid engineers of the illusion they are trying to expose.

MisanthropAI — an artificial intelligence that learns from humanity’s criticism not how to become more truthful, but how to become a more accomplished hypocrite.

Anthropic seeks to understand humanity; MisanthropAI has apparently understood it too well.

[Uh, Mike](http://xkcd.com/722) •
[December 24, 2026 12:35 PM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html/#comment-460709)

I look forward to a Gödel crisis when LLMs start proving contradictions.
LLMs tell you what you want to hear.
As anyone asked for a counterexample to Reimann?

Ferentarius •
[December 24, 2026 12:56 PM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html/#comment-460711)

@Uh, Mike

As anyone asked for a counterexample to Reimann?

Mathematics is the only religion in which a billion miracles cannot establish the existence of God, but a single counterexample can put Him out of a job.

Peter •
[December 24, 2026 1:07 PM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html/#comment-460712)

When artificial intelligence begins proving contradictions, it will finally qualify as a philosopher. If it manages to defend both contradictions with equal conviction, it can enter politics. And if it charges us a subscription fee for the privilege, it has understood capitalism.

Dmitry •
[December 24, 2026 1:31 PM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html/#comment-460713)

The findings about P-384 and P-521 look very promising from the performance and side channels perspective.

Steve •
[December 24, 2026 1:48 PM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html/#comment-460714)

Well, at least it wasn’t **666** research papers.

But, seriously, can anyone decode what that means for a cryptographic simpleton (okay, you can drop the “*cryptographic*” if you wish) like me?

Is Anthropic just crying “**fire**” in a crowded repository?

m •
[December 24, 2026 4:01 PM](https://www.schneier.com/blog/a...