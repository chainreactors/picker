---
title: Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers
url: https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html
source: The Hacker News
date: 2026-12-11
fetch_date: 2026-12-12T16:13:58.213984
---

# Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers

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

# [Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html)

**Ravie Lakshmanan**Dec 11, 2026Vulnerability / Windows Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj0Cj8SE-sjfhYYrAFk7M_C2UdvXFNRAUzcHcDTB0fSjUdUiMFQqTO0Itz1ZniRESQV2xq50m-dBawmTR263eNmLyNO6XNL7nsRsofYxBHLgrTXlSMNAjUdNNZ88VgM90J1WdtamWql9JcUA6N_O9QEH_bMDOyfDL6ctlAzsswWGr2jRs9gkkhF8X9OPsDs/s1700-nu-rw-lo-l85-e365/iis2bleed-hack.jpg)

Threat actors have been observed probing for a newly patched Microsoft HTTP.sys vulnerability called **IIS2Bleed**, according to [Previdian](https://previdian.com/CVE-2026-145705).

The threat intelligence firm said it detected activity targeting **[CVE-2026-145705](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html)** (CVSS score: 7.5) against its decoy honeypots.

The vulnerability is a high-severity out-of-bounds read in the Windows HTTP.sys driver that could be exploited to leak the contents of web.config, including its machineKey, which an attacker can use to run commands on the server. It was [patched](https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html) by Microsoft as part of its December 2026 Patch Tuesday updates.

As of writing, Previdian has recorded 61 exploitation attempts from seven unique IP addresses located in China, Germany, Finland, India, South Korea, Switzerland, and the U.S.

"The requests are consistent with scanning for the vulnerability, which can expose sensitive server memory to unauthenticated attackers," Ryan Dewhurst said in a statement shared with The Hacker News. "Under certain IIS configurations, the disclosure of cryptographic secrets could also lead to remote code execution."

"While we haven't confirmed successful exploitation, we're now seeing evidence of real-world interest in the vulnerability."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

It's worth noting that while IIS2Bleed can be weaponized to leak the machineKey that ASP.NET uses to protect ViewState and requires no credentials, the vulnerability hinges on a [few preconditions](https://iis2bleed.com/) that may limit its exploitation potential -

* HTTP/2 or HTTP/3 must be enabled (HTTP/2 is the default for HTTPS sites on IIS 10)
* web.config has an [8.3 short name](https://techcommunity.microsoft.com/blog/iis-support-blog/iis-short-name-enumeration/3951320)
* ASP.NET does not handle every request (i.e., runAllManagedModulesForAllRequests is not true)
* web.config holds an explicit machineKey

"Keys that ASP.NET generates automatically are stored outside web.config," Broadcom-owned Symantec [said](https://www.security.com/threat-intelligence/nemesiis-iis2bleed-iis-vulnerabilities). "ASP.NET Core sites are outside the web.config route."

In light of probing attempts targeting the flaw, organizations are advised to prioritize applying Microsoft's December Windows security updates, specifically on internet-facing IIS servers.

The development comes as two other security flaws impacting ASP.NET ([CVE-2026-142748](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html) aka NemesIIS, CVSS score: 9.8) and IIS ([CVE-2026-105519](https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html), CVSS score: 8.1) have come under active exploitation in the wild, with the former registering [nearly 24,000 exploitation attempts](https://previdian.com/CVE-2026-142748) so far.

"The exploitation activity [targeting CVE-2026-142748] started on December 9," Huntress [said](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet). "As of December 10 at 21:16 UTC, we have seen 3,247 servers (in about 2,945 organizations under 1,656 partners) impacted by NemesIIS exploitation."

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

[Threat Intelligence](https://thehackernews.com/search/label/Threat%20Intelligence), [Vulnerability](https://thehackernews.com/search/label/Vulnerability), [Web Security](https://thehackernews.com/search/label/Web%20Security), [Windows Security](https://thehackernews.com/search/label/Windows%20Security)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

How to Keep Your Security Picture Current When Attackers Move at AI Speed](https://thehackernews.com/2026/11/how-to-keep-your-security-picture.html)

[![The Hacker News](data:image/svg+xml;base64...)

Foundational Doesn't Mean Easy: The Security Questions Business Leaders Should Ask About AI](https://thehackernews.com/2026/12/foundational-doesnt-mean-easy-security.html)

[![The Hacker News](data:image/svg+xml;base64...)

OpenAI and Anthropic Confirm Internet Cryptography Weaknesses Found During AI Model Testing](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html)

[![The Hacker News](data:image/svg+xml;base64...)

ThreatsDay: AI Attacks Hit 100+ Firms, GPU Root Exploit, Hackers Hack Hackers + 17 More Stories](https://thehackernews.com/2026/12/threatsday-ai-attacks-hit-100-firms-gpu.html)

[![The Hacker News](data:image/svg+xml;...