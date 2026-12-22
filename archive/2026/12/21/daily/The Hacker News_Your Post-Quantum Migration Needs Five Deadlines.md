---
title: Your Post-Quantum Migration Needs Five Deadlines
url: https://thehackernews.com/2026/12/your-post-quantum-migration-needs-five.html
source: The Hacker News
date: 2026-12-21
fetch_date: 2026-12-22T08:10:18.330898
---

# Your Post-Quantum Migration Needs Five Deadlines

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

# [Your Post-Quantum Migration Needs Five Deadlines](https://thehackernews.com/2026/12/your-post-quantum-migration-needs-five.html)

**The Hacker News**Dec 21, 2026Enterprise Security / Cloud Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjDVqOATyH-VBjRpry9igk1SST5siF-ts5ULVGMmZF62WkkY5kjUFORpqOp8Yr-dKR1iEbIFG6_DMtMeiFhB5rsLtisHphuIBCdrURuwqJ-6kxfwQvH85eBt46P2QuXtr870w-tXjPcXE52wRMO1tp51Xn-rcYqW8TOrlaA59fZcBfwfTlbWwTz4LfPbpc/s1700-nu-rw-lo-l85-e365/post-token.jpg)

Your post-quantum deadline is not 2030. NIST says it will set an earlier date, and Chrome has already set one for March 15, 2027.

Both moves followed a week of [AI-driven cryptography news](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html). On Nov. 30, Anthropic published a theoretical quantum attack on the math behind ML-KEM and ML-DSA. It does not break either standard, and NIST says it remains confident in both. Even so, the NSA on Dec. 2 and NIST on Dec. 3 both urged faster migration.

We recommend five deadlines below. Some of these deadlines are already being imposed by the industry. Others are milestones we recommend enterprises set for themselves to stay ahead of accelerating cryptographic risks. Together, they provide a practical timeline for 2027.

## **2030-2035: The Old Official Deadlines Are Still Here, for Now**

The official US deadlines remain in effect for now. Under its October schedule, NIST will [deprecate quantum-vulnerable public-key cryptography after 2030](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf), and disallow it under its standards after 2035. There are also [stricter stipulations](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/) for federal agencies’ high-value and high-impact systems.

As the recent advances “do not present an immediate and widespread threat”, it makes sense that the deadlines haven’t moved yet. [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) from the Office of the National Cyber Director, National Security Agency, and Cybersecurity and Infrastructure Security Agency made a recommendation "to expeditiously upgrade our digital infrastructure", and a day later [NIST said](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) it “will soon release a revised and more aggressive deprecation timeline”.

There is a major difference between encrypted content and the authentication process when cryptography is broken. The former can be recorded and stored, waiting for a day when it can be decrypted. The latter is secure as long as it’s conducted while the authentication algorithms and keys remain secure.

So, your date of migration to post-quantum cryptography is in fact two dates:

1. When your sensitive traffic becomes quantum-resistant
2. When your services stop accepting pre-quantum authentication

Meeting these deadlines is as much an identity management challenge as it is a cryptographic one. Updating algorithms requires knowing where they are used, which identities rely on them, who owns those identities, and which services accept their credentials.

For [non-human identities](https://www.token.security/use-cases/non-human-identity-security?utm_source=thehackernews&utm_medium=3rdparty&utm_campaign=thehackernews&utm_content=dec-21), this can be particularly challenging. Service accounts, applications, automated workloads, and increasingly, AI agents rely on credentials distributed across cloud, SaaS, and on-premises environments. Many of these credentials have no expiration date or clearly established owner.

With this in mind, we recommend five deadlines to help enterprises prepare for the post-quantum transition:

### **1. March 15, 2027: Look at your chain**

In less than three months, all newly issued public TLS certificates will be **[capped at 100 days](https://cabforum.org/working-groups/server/baseline-requirements/requirements/)**. On the same date, Chrome **[intends to stop trusting](https://blog.google/security/keeping-https-connections-safe-in-chrome/)** certificate authority keys that use P-256 (excluding locally trusted private PKIs), and Firefox has [announced the same date](https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c). These two are calls to action**.**

Chrome’s root program [already warns](https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o) that new information could mean moving this date earlier.

Complete by the target date: Your chain has no P-256 CA key, and 100-day renewals are automated

### **2. June 30, 2027: Confidentiality - Working back from the data**

**[Mosca’s theorem](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)** was articulated to indicate whether companies are behind in migrating to post-quantum cryptography. It’s X+Y>Z, with X being your data’s required secrecy life, Y being your migration timeline, and Z being the time until quantum computers can break today’s encryption.

Z now increasingly looks like a collapsing horizon, so it’s time to take a hard look at your X and Y. Also, since hybrid key exchange is available ([Chrome encourages X25519MLKEM768](https://blog.google/security/keeping-https-connections-safe-in-chrome/)), you can now enable it for every peer that supports it. Traffic on classical-only connections stays recordable until those peers are upgraded. You should set an end date, after which peers won’t be able to connect using classical-only key exchange.

Complete by the target date: Hybrid key exchange runs on every peer that supports it, with an end date for classical-only

### **3. Jan 31, 2027: Static Key Removal - A date for every key that never expires**

In the environments we see at Token, every user-managed service account key gen...