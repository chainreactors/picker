---
title: AI’s Cryptography Breakthroughs Present a Danger—and an Opportunity
url: https://www.schneier.com/blog/archives/2026/12/ais-cryptography-breakthroughs-present-a-danger-and-an-opportunity.html
source: Schneier on Security
date: 2026-12-09
fetch_date: 2026-12-10T16:07:41.578922
---

# AI’s Cryptography Breakthroughs Present a Danger—and an Opportunity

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

## AI’s Cryptography Breakthroughs Present a Danger—and an Opportunity

*This essay originally appeared in [The Guardian](https://www.theguardian.com/commentisfree/2026/dec/08/ai-cryptography-digital-security).*

It’s been a crazy week for cryptography and AI.

For those who aren’t following the details, cryptography is the complex mathematics of modern secret codes. It’s what lets us do email, banking and other transactions knowing our messages won’t be intercepted in transit.

Getting that math right underpins pretty much all of computer security, which affects every aspect of our digital lives. And the same AI systems that have been producing fundamental advances in mathematics have suddenly gotten really good at breaking cryptographic algorithms: cryptanalysis. They’ve done it at least twice in the last week.

This sounds alarming, but—as a cryptographer—I want you to know that it’s not. Cryptanalytic advances happen all the time, and cryptographers design algorithms anticipating that computers will get faster and that cryptanalysis will get better, and that exceptionally clever people will spend considerable portions of their lives trying to break them.

We welcome that, even from AI. Every improvement in cryptanalysis informs how we design the next generation of cryptographic systems. AI is increasing the pace. In response, we need to increase the pace with which we deploy these advances. We know what to do; actually doing it is what’s hard.

Cryptographers are a careful bunch. We overengineer our algorithms. And by this, I mean we regularly say things like: “It’ll take four times the age of the universe” for an attacker to reverse this financial transaction. Or: “It requires more atoms than there are in the universe” to build a computer that makes an attack feasible. I’m not exaggerating; these are real safety margins.

When cryptographers talk about something being broken, we have a rather peculiar definition of the word. It sounds bad, but to us, it’s not. When someone discovers an attack that, say, requires a computer that’s only the size of the planet and takes one-tenth the age of the universe, we consider that a significant cryptographic break. It’s not enabling anyone to read your emails, empty your bank account, or impersonate you on WhatsApp, but it means the mathematics have moved forward—and we use that knowledge to improve the next algorithms we design.

An example is Anthropic’s recent cryptanalytic [result](https://x.com/AnthropicAI/status/2127538548119339339) against a lattice-based algorithm.

Lattice algorithms aren’t new, but they have resurged in the last decade because we’re trying to design algorithms that are secure against a still nonexistent quantum computer. Anthropic’s theoretical attack requires a computer we don’t know how to build, at a size that would be impossible to build—and is slower than existing attacks. Even so, it advances the science, meaning cryptographers can design better algorithms in the future.

Another reason we err on the side of caution is that we always assume that someone else got there first. Cryptography is inherently adversarial, with much of it happening in secret. When academics discover a new attack, we have no way of knowing that it hasn’t already been discovered by NSA mathematicians, or their counterparts in Russia, China or another secret spy organization around the world.

That may be the case with a new AI-discovered attack against elliptic-curve algorithms.

These algorithms are in wide usage, and underpin the security of things such as internet communications and blockchains. We [don’t know](https://gizmodo.com/here-are-the-best-guesses-about-the-undisclosed-encryption-flaws-found-by-anthropic-and-openai-2000849470) the details of what the AI discovered, but there’s [evidence](https://www.linkedin.com/feed/update/urn%3Ali%3Aactivity%3A7534562438206275584/) that the NSA knew about this type of attack a decade ago. And that the attack isn’t practical enough to subvert any real-world security—yet. Still, it’s why many applications use encryption whose keys are larger than the ones the NSA is sounding the alarm about.

Any new mathematics of attack also becomes a mathematics of defense. Cryptographers are constantly learning from breakthroughs in cryptanalysis to improve algorithm design. AI-fueled discoveries can help us design new cryptography. Or maybe AI systems will develop new algorithms with our help.

This is what excites me the most about AI-assisted advances in cryptography—we’re going to learn a lot.

Right now, it’s impossible to prove mathematically that an algorithm is secure. All we can say is: “A lot of really smart people have tried, over a long period of time, and none of us can break it.” This is why we prefer older and public—well-studied—algorithms over something new or secret. And another reason why AIs in this space will help security in the long run.

Because cryptographers are so careful, the math is almost never the weakest part of any system. We’re much better at designing secure cryptographic algorithms than we are at writing secure software, or building secure networks, or convincing people to behave securely. AI’s advances in hacking are much more dangerous to real-world security than its advances in cryptanalysis.

Sometimes, though, we still have to update our systems with new cryptography. This also isn’t new; the cryptographic community has done it repeatedly in previous decades with new cryptographic algorithms.

The DES algorithm from the 1970s was replaced with algorithms such as Idea in the 1990s and then AES in the 2000s. We updated our hash functions over the decades, from MD4 to MD5 to SHA, SHA-1, and SHA-256. We increased the parameter sizes of our public-key algorithms such as RSA and Diffie-Hellman, and also elliptic-curve systems. We have post-quantum cryptography standards: algorithms we believe are secure against a quantum computer, something that only exists today as a toy prototype in a few research labs.

Because we prioritize caution, we like to make these transitions before it’s a crisis.

We’re not great at it. Cryptography is embedded deep into the systems we use every day. It’s in our phones and computers. It secures interbank transfer systems and consumer purchasing. It protects everything. When we had to switch hash functions from MD5 to SHA in the late 1990s, it took companies like Microsoft a decade to do it.

That isn’t going to cut it any more. It’s heartening to see both Google and Mozilla [announce](https://www.reuters.com/technology/google-mozilla-move-ditch-widely-used-cryptographic-standard-after-nsa-warning-2026-12-05/) that they are updating their algorithms quickly.

[Pauses](https://cybernews.com/ai-news/openai-anthropic-encryption-research/) on cryptoanalytic research by the frontier AI companies are not a solution. Smaller, open-source models are just a f...