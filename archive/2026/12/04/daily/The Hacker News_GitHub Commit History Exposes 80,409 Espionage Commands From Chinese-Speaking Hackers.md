---
title: GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers
url: https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html
source: The Hacker News
date: 2026-12-04
fetch_date: 2026-12-05T10:03:00.728569
---

# GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers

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

# [GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers](https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html)

**Swati Khandelwal**Dec 04, 2026Cyber Espionage / Threat Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhAUAwYTyuQ6tFeY10Yrxn72_bN7DsrrLJcTi8hIlskE3ipF1pXdp_-07O9zxs9BXS7WBIgrotcjPewdZFuf1I_qXfi1uNDUaqcf7XI1a_p9p146fhwP7S_b3vMZARZAQWjeIuCHDxIlPgZkSAmCo8-KmL1AA489-bJbXiaGh6CKMXM7iU1-sULrwO7zEA/s1700-nu-rw-lo-l85-e365/chinese-github.png)

A recently disclosed intrusion set that was disclosed as using GitHub for command-and-control (C2) has exposed a broader cyber espionage campaign that has been active for a little over two years, an analysis of the GitHub commit history has revealed.

**Operation ShadowCloud** is the moniker assigned to a cyber attack cluster that has targeted government sectors in Asia and Africa using backdoors like GitDoor and GraphDoor. The campaign was [first documented](https://thehackernews.com/2026/11/new-gitdoor-and-graphdoor-backdoors.html) by Kaspersky last month. Some aspects of the operation is being tracked by Sophos as Bronze Sandcastle,

In a follow-up report published on December 2, 2026, Apiiro [said](https://apiiro.com/blog/gitdoor) it identified 80,409 espionage commands sent via GitHub and against victims in 23 countries from two years of operations using the GitDoor backdoor. In all, 104 operator repositories linked to the campaign have been identified.

The earliest commands date back to November 2024 and 2,902 distinct files have been requested from victims, most of which are related to government and diplomacy, military and defense, credentials, mailbox data, and information from messaging apps like LINE, Signal, Telegram, and WhatsApp.

Targeted nations span five continents, including the U.S., Peru, Brazil, Argentina, Italy, Uganda, Zambia, Kyrgyzstan, Afghanistan, Pakistan, India, Laos, Thailand, Cambodia, Singapore, Malaysia, Vietnam, Taiwan, and the Philippines.

"For two years, a Chinese-speaking espionage operation ran its implants from public GitHub repositories, and every command it sent through them stayed in their commit history," Apiiro said. "This record is the operators' own task list: what they asked for, from whom and when, across every victim, down to the minute."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The activity has continued to run despite public disclosure, with one of the attacks targeting the Philippines' National Nutrition Council on November 23, 2026. Another victim is assessed to have been compromised that same day to upload previously unidentified tools.

The group has been observed uploading 494 Windows programs in total, out of which 347 don't even have a record on VirusTotal. Some of the identified tools are listed below -

* A Windows kernel exploit for [CVE-2026-42980](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-42980), a vulnerability that was patched by Microsoft in June 2026
* A program that decrypts the desktop Signal database and exports the messages to text files

The Windows kernel exploit ("wdiag.exe") was uploaded exactly once, on November 17, 2026, at 7:45 a.m. UTC, to an Exchange 2010 server reached through a repository that served Kuomintang (KMT), a major opposition political party in Taiwan. It was compiled a day prior to the upload, and there is no record of prior upload or build in any of the 104 repositories.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgrnTtBtu_FhpdBD_pZnU6jQo1JElvUgZbAAyAZOqeZXvXqtk89f3J74Wp80TGatSIcmXc3zI3NwtyJm_nKdsjN1QNz-sjTIqIiZlzwhFG-8MjiG1X9w338HHmkGGDrVBO7mMucxr6z6v4qQBjZXMvmSatdIYzffB3QUpFph5aZgaw981NoEjHwQhFijK4/s1700-nu-rw-lo-l85-e365/asked.jpg)

"It is the public proof of concept from July, rebuilt with renamed log strings, Microsoft's dialog boxes removed, and a change so it runs a command silently and returns the output through the implant," a security researcher from Apiiro told The Hacker News.

"That change is what you'd make to use it through a backdoor rather than on a desktop. The commands that followed were directory listings. We can't see whether it ran or whether the server was patched for June. So the evidence is an operational deployment of an n-day against a live victim, not confirmed successful exploitation."

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhRsjFPaTQzIgibW6nYUEgbqOSabGWpj2YzdDBt0kmBvbIX2oSArcQRtl_WuE-JFkeC6QpydATmMfpuWc6ZbkSrVQL2oOwKmRO7kKtAOzwW6NSMzjSOtQoOfi1UMEAOh71gY48xaQwpVQK2nuf4wLjS3e1NesywxEzhbNoDAgMA2hIWvUPXC6s5QiD0xus/s1700-nu-rw-lo-l85-e365/month.jpg)

In addition, signs have emerged that the threat actors may be possibly preparing GitLab as a second C2 channel for networks where GitHub could be blocked.

"Between October 10 and 22, 2026, the Latin America team deployed a new loader family on victims in the region," the researcher said. "The build folders are named gitlab2\_autoproxy and ssv\_gitlab3\_autoproxy. "On October 21 and 22, on a machine inside a Caribbean ministry, they uploaded and ran a set of PowerShell scripts (netdiag.ps1, proxy\_cred\_probe.ps1, gl\_proxy\_probe.ps1), six versions over two days."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

These scripts have been found to check whether the machine can reach the following URLs -

* gitlab[.]com (through the ministry's internal web proxy, using the proxy's credentials)
* api.github[.]com
* github[.]com
* raw.githubusercontent[.]com

Interestingly, a comment in the script reads "github C2 confirmed alive in same env," suggesting attempts to use GitLab as a backup option if GitHub C2 fails. However, Apiiro emphasized that the commands show only the probes, and that there is no evidence of live GitLab tasking.

Kaspersky has not attributed ...