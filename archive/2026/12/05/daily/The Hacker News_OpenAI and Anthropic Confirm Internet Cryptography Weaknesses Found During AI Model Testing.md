---
title: OpenAI and Anthropic Confirm Internet Cryptography Weaknesses Found During AI Model Testing
url: https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html
source: The Hacker News
date: 2026-12-05
fetch_date: 2026-12-06T09:37:05.358771
---

# OpenAI and Anthropic Confirm Internet Cryptography Weaknesses Found During AI Model Testing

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

# [OpenAI and Anthropic Confirm Internet Cryptography Weaknesses Found During AI Model Testing](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html)

**Swati Khandelwal**Dec 05, 2026Cryptography / Artificial Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgPGC5J3robxK_XGzjjg2Kmwcd2ZqzrYhoHpQkoRNe2xgvoECDk4_tj7z4Fvz0EdCWsWP_M8B7bea-e6Bw9QPk64SUwYU6ROjeTB-16fW5yyvgkiBki51w6g1i6Jz2iUE2r9QGvXKjyka9sWrgX3WMPuqpBYq1zMk9XPMGNL0ivjWLgyE4-24Zrwy93gc8/s1700-nu-rw-lo-l85-e365/open-ai.jpg)

Researchers at **OpenAI** and **Anthropic** separately found the cryptography weaknesses behind this week's U.S. government warning, the two companies said today. The flaws, uncovered in recent months during tests of unreleased AI models, sit in some of the cryptography the internet relies on.

"The weaknesses are in the underlying mathematics and have always existed," the companies said. According to the statement, the findings leave NIST's post-quantum standards untouched and pose no immediate threat to the public. Those standards are the quantum-resistant replacements the U.S. government is urging organizations to adopt.

Both companies are moving their systems to post-quantum cryptography in the first half of 2027, years earlier than planned, with critical systems completing the transition first.

They are withholding their methods and exact discovery timelines, restricting access to the findings, and adding safeguards to keep their models from helping build new attacks on widely used cryptography.

Until today, the discoverers had not been officially named. In the [joint statement](https://www.anthropic.com/news/joint-statement-cryptography), the companies said the U.S. government was referring to their discoveries when it issued its [migration warning](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html) on Wednesday.

That warning came from the U.S. National Security Agency, which told the owners, operators and vendors of National Security Systems to immediately speed up their move to post-quantum cryptography.

"Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries" that affect some cryptographic systems in use, the agency said in its [press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), naming no company and no affected algorithm. SI, short for super intelligence, is the government's term for advanced AI.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The agency, together with the Office of the National Cyber Director and CISA, said the same day that the advances "do not present an immediate and widespread threat" to that cryptography. The two labs also signed an [industry pledge](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) that day alongside Amazon, Apple, Google, Microsoft and other major technology companies, backing a faster move to the NIST standards.

The Financial Times reported this week that the two companies were behind the disclosures. Neither confirmed it until today.

The weaknesses are unrelated to Anthropic's [lattice cryptography research](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html), the statement said. Those papers, released on Monday, describe a theoretical quantum attack on the math behind two of the new standards.

The Cryptography Incident Review Group, a panel of independent cryptographers, concluded in its [initial assessment](https://cirg.org/statements/1/) that the attack requires far more computing power than is available with known methods, which are already out of practical reach.

Browsers and infrastructure companies moved on Thursday, a day after the warning. Google Chrome will stop trusting certificate authority keys that use the ECDSA P-256 algorithm on March 15, 2027. Sites whose certificate chains include one will need new certificates before [the March deadline](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html), or visitors will see a full-page warning.

Mozilla said in its [transition plans](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) that it understands there has been a substantial advance in classical cryptanalysis against at least one widely used public-key system, though the discovery has not been shared with it.

Cloudflare moved its full post-quantum target forward from 2029 to 2027 under [Project Quantum Leap](https://blog.cloudflare.com/project-quantum-leap), and Let's Encrypt's [certificate plans](https://letsencrypt.org/2026/12/03/crypto-algorithms) aim to offer quantum-resistant certificates starting in early February 2027.

None of those announcements says what the labs actually found. Chrome's does not mention the discoveries at all.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

The companies backed the government's call rather than offering their own advice. For National Security Systems, the NSA's Wednesday guidance lists the steps: prioritize the CNSA 2.0 algorithms, inventory quantum-vulnerable cryptography, and check vendors' readiness.

Chrome and Mozilla both recommend that server operators turn on hybrid key agreement with X25519MLKEM768, and any site whose certificate chain includes a P-256 CA key needs a replacement to stay trusted in Chrome after March 15.

The companies did not say which algorithms are affected, whether exploiting the weaknesses needs a quantum computer, or what an attack would cost.

In July, a Claude-derived [attack on HAWK](https://thehackernews.com/2026/07/claude-ai-just-cracked-post-quantum.html), a candidate signature scheme, recovered a signing key from a test parameter, and a second result accelerated key recovery for a reduced-round version of AES. N...