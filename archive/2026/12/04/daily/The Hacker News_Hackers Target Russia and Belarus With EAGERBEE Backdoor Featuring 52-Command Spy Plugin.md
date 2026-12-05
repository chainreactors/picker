---
title: Hackers Target Russia and Belarus With EAGERBEE Backdoor Featuring 52-Command Spy Plugin
url: https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html
source: The Hacker News
date: 2026-12-04
fetch_date: 2026-12-05T10:03:00.594301
---

# Hackers Target Russia and Belarus With EAGERBEE Backdoor Featuring 52-Command Spy Plugin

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

# [Hackers Target Russia and Belarus With EAGERBEE Backdoor Featuring 52-Command Spy Plugin](https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html)

**Ravie Lakshmanan**Dec 04, 2026Malware / Cyber Espionage

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjaC7l3zA0QzkGwodAHQgzT6NMqeEm2uF7E4P4c9OqyQCF8gx1clVdhobOGbmJ_BDuIXt7m6z23lpbE5L4UQrcfqwy9PP8lYp1DCyIkmCTeZ1-bWc9Vu3OGe3-qS-iE5K1sj25KZT5ru6ZF7X18IP4vudY_2Hm1XMGhS89z2mpQngAmRTrE9a07fYFOE520/s1700-nu-rw-lo-l85-e365/malware-here.png)

Cybersecurity researchers have discovered a previously undocumented plugin associated with a backdoor called **EAGERBEE** that has been put to use in attacks targeting Russian and Belarusian entities since 2024.

The plugin, called **HiveMind**, supports more than 50 commands, according to a detailed [technical report](https://securelist.com/eagerbee-phantomnet-2026-backdoors-hellonet/122145/) published by Kaspersky. The exact initial infection vector remains unknown.

EAGERBEE (aka Donnect, HDMan, and Thumtais), first documented in late 2023, is designed to carry out system reconnaissance and deliver next-stage payloads. It also shares overlaps with a backdoor referred to as Cotx used by a China-linked threat actor tracked as [IronHusky and TA428](https://thehackernews.com/2022/08/chinese-hackers-targeted-dozens-of.html). The use of the backdoor has been linked to multiple China-linked groups like [Cluster Alpha or STAC1248](https://thehackernews.com/2024/06/chinese-state-backed-cyber-espionage.html) (within Crimson Palace), [CoughingDown](https://thehackernews.com/2025/01/new-eagerbee-variant-targets-isps-and.html), Obstinate Mogwai, [REF5961](https://thehackernews.com/2023/11/chinese-hackers-launch-covert-espionage.html), and [Worok](https://thehackernews.com/2022/11/worok-hackers-abuse-dropbox-api-to.html).

Obstinate Mogwai was [previously highlighted](https://rt-solar.ru/solar-4rays/blog/4329/) by Rostelecom's security division Solar in May 2024, detailing an Asia-based advanced persistent threat (APT) group's targeting of a Russian telecom service provider by exploiting a deserialization vulnerability in the ASP.NET VIEWSTATE parameter ([CVE-2020-0688](https://packetstorm.news/files/id/156620)) to gain access to the company's Microsoft Exchange Server and copy and exfiltrate data and mailbox contents.

Between 2023 and 2024, the group has also been observed using well-known malware tools KingOfHearts (a C++ backdoor previously attributed to [IAmTheKing](https://securelist.com/iamtheking-and-the-slothfulmedia-malware-family/99000/) or [PowerPool](https://www.eset.com/blog/en/research/powerpool-malware-exploits-zero-day-vulnerability/)) and Trochilus RAT (a custom variant deployed by [Webworm](https://thehackernews.com/2022/09/webworm-hackers-using-modified-rats-in.html)), along with [EAGERBEE and DimanoRAT](https://rt-solar.ru/solar-4rays/blog/5544/). The threat actor is assessed to be active since at least 2019.

In at least one instance investigated in 2023, Obstinate Mogwai is said to have established presence on a victim's Exchange Server environment in February 2021, coinciding with [zero-day ProxyLogon activity](https://thehackernews.com/2021/03/microsoft-exchange-cyber-attack-what-do.html) linked to another China-aligned hacking group known as HAFNIUM.

"Although we responded to the incident in 2023 (two years after the attack) and rotated all logs, we firmly believe, supported by evidence, that this is the vulnerability Obstinate Mogwai exploited in 2021 to initially penetrate the organization's network," Solar [noted](https://rt-solar.ru/solar-4rays/blog/4753/) at the time.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"However, we do not believe HAFNIUM and Obstinate Mogwai are the same group. Rather, both groups, sharing the same geographic origins, shared information they use for attacks."

A modular version of KingOfHearts, known as .NET KingOfHearts, has since been identified in the wild, allowing modules received from a remote server to be loaded into memory for later use.

"The new version is modular, like most known tools used by Asian groups (ShadowPad, PlugX, EAGERBEE)," Solar [said](https://rt-solar.ru/solar-4rays/blog/5441/) in an April 2025 report. "This may be due to the fact that researchers are not always able to obtain the entire set of modules, making it more difficult to uncover the malware's full functionality (and therefore develop effective defenses against it)."

The latest findings from Kaspersky delve into EAGERBEE infections discovered in Russia and Belarus, where the backdoor serves as a conduit for a previously unknown plugin called HiveMind downloaded from a command-and-control (C2) server. The DLL plugin supports a function known as "Transfile" that, by itself, implements a full-featured backdoor with support for 52 commands.

These commands, most of which have three or four sub-commands of their own, enable -

* System reconnaissance
* File operations
* Payload retrieval from the C2 server or a specific URL
* Lateral movement
* Collecting certificate information from the MY, CA, ROOT, and SPC (Software Publisher Certificate) stores
* A mini-shell for navigating the file system and loading DLLs
* Stealthy, slow exfiltration
* Library and process operations
* A hidden interactive "cmd.exe" shell
* Loading of DLLs into memory
* Additional plugin downloads
* A SOCKS proxy that relays traffic between the C2 server and the target host through the compromised system.
* Payload execution via "cmd.exe"

What's more, the earliest known EAGERBEE sample is believed to have been deployed by the attackers as early as April 2022, at least [five months prior to its use](https://www.elastic.co/security-labs/threat-command/introducing-the-ref5961-intrusion-set) in a targeted campaign against Mongolia, which until now represented the first documented evidence of activity assoc...