---
title: AI-Generated Attack on Bitcoin and Ethereum Cryptography Goes Public but Stays Impractical
url: https://thehackernews.com/2026/12/ai-generated-attack-on-bitcoin-and.html
source: The Hacker News
date: 2026-12-17
fetch_date: 2026-12-18T07:28:57.281258
---

# AI-Generated Attack on Bitcoin and Ethereum Cryptography Goes Public but Stays Impractical

#1 Trusted Cybersecurity News Platform

Followed by 5.80+ million[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.facebook.com/thehackernews)

[![The Hacker News Logo](data:image/png;base64...)](/)

**

**

[Get Updates](#email-outer)

* [Home](/)
* [Newsletter](#email-outer)
* [Webinars](/p/upcoming-hacker-news-webinars.html)

* [Home](/)
* [Threat Intelligence](/search/label/Threat%20Intelligence)
* [Vulnerabilities](/search/label/Vulnerability)
* [Cyber Attacks](/search/label/Cyber%20Attack)
* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Expert Insights](https://thehackernews.com/expert-insights/)
* [Awards](https://awards.thehackernews.com/)

**

**

**

Resources

* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Awards](https://awards.thehackernews.com/)
* [Free eBooks](https://thehackernews.tradepub.com)

About Site

* [About THN](/p/about-us.html)
* [Jobs](/p/careers-technical-writer-designer-and.html)
* [Advertise with us](/p/advertising-with-hacker-news.html)

Contact/Tip Us

[**

Reach out to get featured—contact us to send your exclusive story idea, research, hacks, or ask us a question or leave a comment/feedback!](/p/submit-news.html)

Follow Us On Social Media

[**](https://www.facebook.com/thehackernews)
[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.youtube.com/c/thehackernews?sub_confirmation=1)
[**](https://www.instagram.com/thehackernews/)

[** RSS Feeds](https://feeds.feedburner.com/TheHackersNews)
[** Email Alerts](#email-outer)

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)](https://thehackernews.uk/zero-trust-world-d)

# [AI-Generated Attack on Bitcoin and Ethereum Cryptography Goes Public but Stays Impractical](https://thehackernews.com/2026/12/ai-generated-attack-on-bitcoin-and.html)

**Swati Khandelwal**Dec 17, 2026Cryptography / Cryptocurrency

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgRrxBEA9hTvYxOucT0dWqiUmJnPm3a-q_xhekcBU6BsK0AKmOcvFpbGHKS3b0obregRpSI6H3hvC3o40223PYbOr2vWhHG1DqSfiMoCJh-o8QS829PWYuR924PAtlkvqeC4ulfsQlXqZ30mkZVZ7D7x1t1Aox3InVVN7IpE48DqGNXgrwUzX51qZS2hjA/s1700-nu-rw-lo-l85-e365/crypto.jpg)

A new algorithm for breaking **elliptic curve cryptography**, the signature math that secures **Bitcoin**, **Ethereum**, and much else online, went public this week.

Its author says it is mostly the work of an AI, and that no human has fully checked it. By his own rough estimate, it also cannot crack a real key faster than existing attacks, which are themselves far out of reach.

Ethereum's developers are not waiting for the checking to finish. The Ethereum Foundation said last week, before the paper appeared, that it has put post-quantum security ahead of everything else on its roadmap, and test networks for the upgrade are already running.

**Kaiyi Zhang**, a postdoctoral researcher at **Tsinghua University**, released the work on Tuesday. The paper claims a classical algorithm, needing no quantum computer, for the elliptic curve discrete logarithm problem, the hard math that stops anyone from computing a private key from a public one.

The claimed running time is subexponential, meaning its cost grows far more slowly than the cost of the best attacks known today as key sizes grow.

The [research preprint](https://hexagonmath.org/2612.02490v1) credits OpenAI Codex with much of the algorithm's design, the math, the formal proofs, and the writing. Its provenance statement says that, as of this version, "no part of the work has been both checked and understood by a human."

Zhang describes it as the first publicly disclosed classical algorithm to reach that speed bound for the general problem. The paper cites earlier work from this year on the same problem, and the ranking is his own, not an audited finding. He also says OpenAI suspended his account that Tuesday morning, before the evening release, and that the reason has not been stated publicly.

The paper landed in a month already loud with warnings. OpenAI and Anthropic said on December 5 that researchers at each company had separately found weaknesses in some of the cryptography that protects the internet, [private disclosures](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html) they are keeping restricted and describe as no immediate threat to the public.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The US government had acknowledged those findings three days earlier in an [agency warning](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html) urging faster upgrades, and NIST said the next day that it remains confident in its post-quantum standards. The companies say their findings are unrelated to Anthropic's public [lattice research](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html).

Whether those private findings and Zhang's public algorithm describe the same mathematics is not established.

### What Is Checked, and What Is Not

The release comes in two parts, and they carry different weight. A [machine-checked proof](https://github.com/kzoacn/math/releases/tag/ec-dlog-lean-v1) in the Lean language covers the weaker claim that such an algorithm exists with an unspecified constant factor in its running time, and the release says that two external proof checkers accepted it.

The sharper bound in the headline result has no end-to-end formal proof. The [supplementary checks](https://github.com/kzoacn/math/releases/tag/ec-dlog-sqrt12-v1) cover parts of it, and the paper flags that gap.

Outside contributors are working on that gap in public. A [proposed formalization](https://github.com/kzoacn/math/pull/7) claiming a complete machine-checked proof of the sharper bound was submitted today, and as of publication, it had neither an approving review nor a reply from the author.

Another contributor built an [independent verifier](https://github.com/kzoacn/math/issues/3) for three of the paper's sections, found 18 bugs, and reported that all 18 were in his own code, none in the paper. He did not test the sections where the claimed bound lives, and said so.

A third effort proved the sharper bound inside a simplified cost model, while stating that the link between that model and a real machine remains unverified.

The checks so far share a caution. Several declare AI assistance; the contributor who reported the fullest rebuild also wrote today's proposed proof, and none of it has a sign-off from the author or an outside auditor.

Scott Aaronson, writing on his blog Shtetl-Optimized, described the result as a major advance, though he said he had not checked the proofs himself.

None of this makes a wallet crackable today. Zhang's own rough estimate puts the method at about 2^151 operations on a 256-bit curve, worse than the roughly 2^128 operations of the best existing attack, which is itself far beyond what any real attacker can manage.

None of the numbers are measurements from real hardware. No recovery of a real key with this method has been demonstrated, or claimed, in the material published so far.

The Ethereum Foundation has already told users of one curve to act. A [security warning](https://blog.ethereum.org/2026/12/06/bn254-security-warning) it published on December 6 says the BN254 curve, used by privacy applications such as Tornado Cash, RAILGUN, and Privacy Pools, should now be treated as insecure even against ordinary computers.

The advisory tells Tornado Cash users to "calmly withdraw their funds in the coming weeks," each deposit to a fresh address, without ever sharing the secr...