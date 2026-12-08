---
title: Privacy Violations in LLMs
url: https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html
source: Schneier on Security
date: 2026-12-07
fetch_date: 2026-12-08T12:32:23.084668
---

# Privacy Violations in LLMs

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

## Privacy Violations in LLMs

Turns out LLMs regularly [violate privacy](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens#how-do-canary-tokens-detect-prompt-leaks):

> We sent nearly two million AI prompts containing unique, trackable secrets to AI providers, then watched where those secrets surfaced. What we found revealed security breaches, prompt theft, and widespread failures to protect customer data.
>
> Over a five-month period from July through November 2026, we submitted approximately two million prompts containing unique URLs and canary token credentials to widely used AI services and monitored what happened after inference. Our investigation uncovered three significant findings:
>
> * Evidence of provider compromises. We observed activity indicating that data from at least three AI providers was exposed. Our seeded test prompts were used in attempts to access our controlled test systems and canary AWS accounts.* Unauthorized access to customer prompts by inference marketplace providers. Multiple resellers operating through an AI inference marketplace were able to view and retain customer prompts using standard logging capabilities, without exploiting a vulnerability or bypassing platform controls.* Failures in privacy and data-handling practices. We observed multiple cases in which providers appeared not to honor customer privacy settings or published policies. Examples included prompts submitted to U.S.-based providers being transmitted to Chinese AI organizations, unique URLs being accessed months after a single inference request, and one seeded link ultimately appearing in an internal company chat in China.

Details at the link.

News [article](https://arstechnica.com/security/2026/11/a-leaky-ai-supply-chain-is-exposing-secret-user-data-at-an-alarming-rate/).

Tags: [AI](https://www.schneier.com/tag/ai/), [leaks](https://www.schneier.com/tag/leaks/), [LLM](https://www.schneier.com/tag/llm/), [privacy](https://www.schneier.com/tag/privacy/), [supply chain](https://www.schneier.com/tag/supply-chain/)

[Posted on December 7, 2026 at 7:03 AM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html) •
[13 Comments](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html#comments)

### Comments

[Uh, Mike](http://xkcd.com/722) •
[December 7, 2026 9:18 AM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html/#comment-460280)

Not only is the genie out of the bottle,
there is also no bottle.

yet another bruce •
[December 7, 2026 9:23 AM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html/#comment-460281)

If I read the article correctly, information was stolen from prompts sent to broker services. These broker services aggregate LLM tasks and direct them to service providers at the lowest spot price. These services often send prompts to lower cost “second tier” models.

It was not clear to me if this vulnerability affects prompts sent directly to big-name “Frontier” models. I still kinda want to know if Claude Codex cribbed the Navier-Stokes proof.

Martin •
[December 7, 2026 9:34 AM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html/#comment-460282)

So the middlemen are meddling with the data right to the MITM bottom? News at 11, I’d say.

Engineers are so thoroughly conditioned to trust cloud services that noone even bother to think twice.

freedom •
[December 7, 2026 11:06 AM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html/#comment-460285)

> So the middlemen are meddling with the data right to the MITM bottom?

The middlemen are spying. Cloudflare-NSA is spying and of course the AI mafia itself is all about spying. Every single bit sent to a chatbox is recorded forever by the U.S. govt.

But U.S. good, china evil.
U.S. “democracy”, china a repressive regime.
U.S. has the highest incarceration rate on the planet – oh wait nevermind.

Charlie Tangora •
[December 7, 2026 12:35 PM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html/#comment-460287)

Certainly gives momentum to the theory floating around that recent models are doing so well at decompiling and/or cloning commercial software partly because there’s NDAed code finding its way into the training data

lurker •
[December 7, 2026 12:39 PM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html/#comment-460288)

@Martin
“Engineers are so thoroughly conditioned to trust cloud services…”

Errrm, seems like the definition of “emgineer” might be drifting;
or, what’s the basis of trust in cloud services?

Ferentarius •
[December 7, 2026 3:25 PM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html/#comment-460290)

In the theater of human delusion, outrage is but the echo of a truth we never intended to face.

tfb •
[December 7, 2026 4:31 PM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html/#comment-460291)

Who knew? I mean, seriously: if you didn’t expect that organisations whose entire business model is based on the, erm, acquisition of vast amounts everyone’s data to train their models would be in the ‘acquiring your data and selling it to the highest bidder’ business, then you need to do some thinking.

Clive Robinson •
[December 7, 2026 7:08 PM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html/#comment-460292)

@ ALL,

A question to consider…

But first a little background to set the stage as it were.

I’ve noted before that one of the reasons Microsoft were pushing AI into every product, as hard and as fast as possible, is because AI is possibly the most powerful form of surveillance engine there is. I called it the “Be business plan”.

And that Microsoft were trying to catch up with Google and Meta on the surveillance capitalism income.

Which in essence means hoovering up and selling what you consider “Private or Personal” information for selling for unbelievable amounts of profit.

Thus I don’t find any “Surveillance by AI” surprising, I consider it “part of the tax” of supposedly,

“Owning nothing and you will be happy”

As the nut jobs that hang out at the “World Economic Forum”(WEF) decided was their benifitial future (not every one elses).

Realistically the only way Frontier AI can pay a return is by either forming as small and as tight a legally protected cartel, or by selling on Private and Personal information…

Or as the case appears to be, do both.

Is there anything people do not understand about this business model?

dave •
[December 7, 2026 8:53 PM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html/#comment-460293)

@Clive

There is a more succinct way of stating your thesis: LLMs are a data extraction device under the guise of a data extruding device. I’ve been saying ...