---
title: Attackers Target Ivanti ITSM Just One Day After Patch Released for CVSS 10.0 RCE Flaw
url: https://thehackernews.com/2026/12/attackers-target-ivanti-itsm-just-one.html
source: The Hacker News
date: 2026-12-10
fetch_date: 2026-12-11T17:21:12.976979
---

# Attackers Target Ivanti ITSM Just One Day After Patch Released for CVSS 10.0 RCE Flaw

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

# [Attackers Target Ivanti ITSM Just One Day After Patch Released for CVSS 10.0 RCE Flaw](https://thehackernews.com/2026/12/attackers-target-ivanti-itsm-just-one.html)

**Ravie Lakshmanan**Dec 10, 2026Cyber Attack / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj84pzoVbv2RLVcdKCLdjtdjBdaI6u0z3D_yZx6T1VP2M5hd6gubgZdAmD6vwOudPbN5uM-sTwVanqkogA7uJZYYZhXmUBCcTmQemuEzymUdY1VD7aI5KGiRIfkXH_q3jgizOezqEVoDJedI2z7Ilc7TKiFbCmrtczPqwALkwx70FEj2h11blTEIgtDyP_u/s1700-nu-rw-lo-l85-e365/ivanti-hackers.jpg)

Threat actors have been observed attempting to break into Ivanti IT Service Management (ITSM) and execute arbitrary code, according to telemetry data from Previdian.

The threat intelligence firm said it observed an exploitation attempt targeting Ivanti ITSM through its global honeypot network. The activity took the form of a crafted HTTP POST request containing a JSON-based .NET deserialization payload targeting an Ivanti ITSM decoy honeypot.

"The activity involves an insecure deserialization payload designed to achieve remote code execution," Ryan Dewhurst, Previdian founder and CEO, [said](https://blog.previdian.com/ivanti-itsm-exploitation-attempts/).

"The payload was designed to execute Windows operating system commands using PowerShell and initiate an outbound HTTP request to an external server. The captured command's purpose is to verify whether remote code execution is possible."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The development comes a day after Ivanti shipped patches for [CVE-2026-126124](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html) (CVSS score: 10.0), a critical deserialization of untrusted data flaw that allows a remote unauthenticated attacker to achieve remote code execution.

In an advisory released this week, the company [said](https://hub.ivanti.com/s/article/Security-Advisory-Ivanti-ITSM-Multiple-CVEs?language=en_US) the issue, along with three other SQL injection flaws (CVE-2026-126125, CVE-2026-126126, and CVE-2026-126127, CVSS scores: 8.8), has been patched in the following versions -

* Ivanti ITSM 2026.3 - 2026.3.1.3
* Ivanti ITSM 2025.3 (On-Prem) - 2025.3 Nov 2026 Security Patch
* Ivanti ITSM 2025.4 (On-Prem) - 2025.4 Nov 2026 Security Patch
* Ivanti ITSM 2026.1 (On-Prem) - 2026.1 Nov 2026 Security Patch
* Ivanti ITSM 2026.2 (On-Prem) - 2026.2 Nov 2026 Security Patch

Security researcher Mohamed Elawadly has been credited with discovering and reporting all four vulnerabilities.

Previdian said it's unclear if the attackers targeted CVE-2026-126124, or one of two previously disclosed Ivanti ITSM vulnerabilities ([CVE-2026-12744 and CVE-2026-12745](https://hub.ivanti.com/s/article/Security-Advisory-Ivanti-Neurons-for-ITSM-Multiple-CVEs?language=en_US), CVSS scores: 9.8) that share similar traits and were patched in September 2026.

It's worth noting that both CVE-2026-12744 and CVE-2026-12745 are insecure deserialization flaws affecting Ivanti Neurons for ITSM before 2026.2 that could allow an unauthenticated remote attacker to execute arbitrary code on the server.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

"All three concern the deserialization of untrusted data and allow unauthenticated remote attackers to execute code on vulnerable installations," Dewhurst said. "The available public technical information is not yet insufficient to confidently distinguish between them based on our observation."

The exact specifics of the deserialization payload have been withheld due to ongoing investigation and CVE attribution.

In light of the observed exploitation attempt, it's essential that organizations prioritize applying the latest available security updates, review for signs of unusual outbound network connections, and monitor for unexpected process execution originating from ITSM application servers.

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](#link_share)
[**](#link_share)
[**](#link_share)
**

[**Tweet](#link_share)

[**Share](#link_share)

[**Share](#link_share)

**Share

**
[**Share on Facebook](#link_share)
[**Share on Twitter](#link_share)
[**Share on Linkedin](#link_share)
[**Share on Reddit](#link_share)
[**Share on Hacker News](#link_share)
[**Share on Email](#link_share)
[**Share on WhatsApp](#link_share)
[![Facebook Messenger](data:image/png;base64...)Share on Facebook Messenger](#link_share)
[**Share on Telegram](#link_share)

SHARE **

[Cyber Attack](https://thehackernews.com/search/label/Cyber%20Attack), [enterprise security](https://thehackernews.com/search/label/enterprise%20security), [Ivanti](https://thehackernews.com/search/label/Ivanti), [remote code execution](https://thehackernews.com/search/label/remote%20code%20execution), [Vulnerability](https://thehackernews.com/search/label/Vulnerability)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

How to Keep Your Security Picture Current When Attackers Move at AI Speed](https://thehackernews.com/2026/11/how-to-keep-your-security-picture.html)

[![The Hacker News](data:image/svg+xml;base64...)

Foundational Doesn't Mean Easy: The Security Questions Business Leaders Should Ask About AI](https://thehackernews.com/2026/12/foundational-doesnt-mean-easy-security.html)

[![The Hacker News](data:image/svg+xml;base64...)

OpenAI and Anthropic Confirm Internet Cryptography Weaknesses Found During AI Model Testing](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html)

[![The Hacker News](data:image/svg+xml;base64...)

ThreatsDay: AI Attacks Hit 100+ Firms, GPU Root Exploit, Hackers Hack Hackers + 1...