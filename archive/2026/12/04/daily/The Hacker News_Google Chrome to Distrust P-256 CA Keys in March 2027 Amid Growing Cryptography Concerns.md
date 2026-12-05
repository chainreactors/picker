---
title: Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns
url: https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html
source: The Hacker News
date: 2026-12-04
fetch_date: 2026-12-05T10:03:01.126704
---

# Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns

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

# [Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html)

**Swati Khandelwal**Dec 04, 2026Cryptography / Browser Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgczSftYv401DpiIjdny_9cqjVpNHCO7HH9vfHvW8EJTDYJOSYeYT7qgIZaDTF0HsTdPnNo5CLYtChhjXREwmuSMxGXuvjCW9VvLzqKU22X0Oqt-R9usAVbcE7Y-qTHpzB5YRW-auOj_o_1rwl0HnSSGDQ7YBDUmGaMHBKKXNR2X39EaPBDF1Feq_TknWU/s1700-nu-rw-lo-l85-e365/chrome-tls.jpg)

**Google Chrome** plans to stop trusting websites whose certificate chains rely on a certificate authority (CA) key that uses **ECDSA P-256**, one of the most common key types on the web, starting March 15, 2027.

From that date, under the plan Google announced yesterday, visitors to an affected site will see a full-page warning instead of the page. The trigger is the CA's key in the chain, not a website's own P-256 certificate key.

The change comes a day after a [U.S. government warning about cryptographic discoveries](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html) disclosed by artificial intelligence companies. The announcement itself does not mention that warning, and says only that the company is speeding up its post-quantum work because the urgency has grown.

The plan is to "stop trusting Certification Authority (CA) keys using ECDSA P-256 (secp256r1)," as the announcement puts it.

Affected sites need a replacement certificate whose chain contains no P-256 CA key before the deadline, ideally issued under a CA that follows the CNSA 1.0 algorithm suite, [Chrome's announcement](https://blog.google/security/keeping-https-connections-safe-in-chrome/) says. The company has contacted all CAs that use the affected keys, and it has not published a list of them. That leaves operators 101 days.

Two further recommendations are separate tasks: moving a site's own server keys off P-256 and enabling hybrid key agreement with X25519MLKEM768 to protect the traffic itself. Neither one addresses the chain requirement.

An [issuance analysis](https://ctlogs.dev/blog/post-quantum-tls-certificates) published yesterday by ctlogs.dev, a French certificate transparency search service, counted 629.3 million new TLS certificates in November. Of those, 173.2 million, or 27.5%, were signed by the 64 issuing CAs whose keys use P-256.

Those figures count certificates, not websites, and one month of new issuance rather than everything now in use. They also check only the CA that directly signed each certificate, so chains with a P-256 key higher up are missed, and the site calls its count a lower bound. P-256 is far more common as a site key, on 50.8% of the month's certificates, and a site key alone does not put a chain under the new rule.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The largest issuers in the affected category include Google's own CA, Google Trust Services, as well as ZeroSSL, SSL.com and Sectigo, according to the analysis.

A [certificate survey](https://news.sulat.com/2026/12/04/chrome-p256-ca-keys/) published today by JP Caparas at the tech news site Sulat found eight of 39 well-known sites chaining through a P-256 CA key at the time of his checks, among them bitcoin.org, Coinbase, Signal, Visa and Intel.

Six of the eight passed through Google Trust Services' WE1 intermediate, whose key is P-256 even though the root above it uses P-384, which is why the whole chain needs checking rather than the root or the site key alone. The other two ran through intermediates operated under SSL.com and Sectigo.

The sample was small and not random, and chains can differ by client and change at renewal, the author notes. A spot check by The Hacker News today found the same P-256 WE1 intermediate serving npmjs.com.

Google Trust Services has already moved. In an [incident notice](https://status.pki.goog/incidents/VSQyEJ7pzBoGYGBAkbUG) published yesterday, it said it highly discourages intermediates that chain up to its GTSR4 root and the GlobalSign ECC Root CA - R4, and it recommends moving to RSA certificates under GTS R1.

Certificates chaining to GTS R1 are now its default issuance until further notice, and it aims to stop issuing from the discouraged chains by the end of next week.

The policy's backdrop is [the NSA warning](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html) issued earlier this week. The U.S. National Security Agency advised an immediate move to post-quantum cryptography for national security systems, citing private disclosures of discoveries that affect the security of some cryptographic systems in use. Its [public statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) names neither the companies nor the algorithms.

A [joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) from the White House's Office of the National Cyber Director, the NSA, and CISA, issued the same day, assessed that the advances "do not present an immediate and widespread threat" to that cryptography, while urging industry and government to upgrade quickly.

That statement attributes the disclosures to American artificial intelligence companies and claims that frontier AI models have solved previously unsolved math problems.

The discoverers have not been officially identified. The Financial Times reported that OpenAI and Anthropic found the flaws and that RSA was not affected, and The New York Times reported that the agency wants further cryptography research coordinated closely with it, both according to a [Reuters report](https://www.insurancejournal.com/news/national/2026/12/04/894569.htm) published today. Op...