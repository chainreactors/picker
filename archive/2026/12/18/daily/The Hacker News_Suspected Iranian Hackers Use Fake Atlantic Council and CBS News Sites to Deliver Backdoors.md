---
title: Suspected Iranian Hackers Use Fake Atlantic Council and CBS News Sites to Deliver Backdoors
url: https://thehackernews.com/2026/12/suspected-iranian-hackers-use-fake.html
source: The Hacker News
date: 2026-12-18
fetch_date: 2026-12-19T07:12:55.690776
---

# Suspected Iranian Hackers Use Fake Atlantic Council and CBS News Sites to Deliver Backdoors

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

# [Suspected Iranian Hackers Use Fake Atlantic Council and CBS News Sites to Deliver Backdoors](https://thehackernews.com/2026/12/suspected-iranian-hackers-use-fake.html)

**Ravie Lakshmanan**Dec 18, 2026Cyber Espionage / Malware

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEinzBV77rVm5FkwzWPCOi231Khmdi__H6VAY5B0My_U4sWQwKKplS_HZf21xohji32tZbQBv04S1m111iKUjeu9yXjnviAJqVnBpCA-o_QB7SHHD59AM0fsJ4AOBOZQ2M3ihQsn6Y0LCC-NYSbIqcsZ_TBRxEKg8sxu03zwc_QtjGZicTZho-E0Ri8FCQDf/s1700-nu-rw-lo-l85-e365/iran-cbc.jpg)

A suspected Iranian cyber espionage campaign has leveraged fake Atlantic Council and CBS News pages to host macOS and Windows backdoors, according to [new findings](https://www.iru.com/blog/randapp-iranian-espionage-campaign) from Iru.

It's assessed that the goal of the campaign is to target think-tank fellows, former officials, and outside experts. First signs of the activity were recorded in July 2026.

"The July and December infrastructure point to the same audience: each lure and command-and-control (C2) domain names a policy institution, a news outlet, or politics, while the download name RandApp borrows the RAND Corporation's name," Iru security researcher Cristian Molina said.

"Both lures mimic the meeting and guest-booking routines these experts follow in their work—routines that documented espionage campaigns have exploited since 2021."

The lookalike Atlantic Council portal ("meet.atlanticcouncil[.]co") is designed to serve a bogus Cloudflare verification check that employs a [ClickFix-style lure](https://thehackernews.com/2026/11/romulus-clickfix-attacks-deliver-rat.html), instructing Mac visitors to paste a command into Terminal that downloads RandApp, which then serves as a conduit for a backdoor called DotNetAgent.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The backdoor, built with .NET Native AOT, is installed as a LaunchAgent masquerading as an update checker and periodically contacts an external server for shell, download, and upload tasks. The use of .NET Native AOT for malware tooling was [highlighted](https://thehackernews.com/2026/07/iran-linked-hackers-use-new-cavern-c2.html) by Check Point back in July in connection with an Iranian threat cluster dubbed Cavern Manticore.

"DotNetAgent installs itself as com.updatechecker.myrandapp, a LaunchAgent with a StartInterval of 300 seconds whose plist the July and December builds drop byte for byte, and waits a random 60 to 120 seconds before each poll of its C2 server," Iru said.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhIl0W1GfvQVcTOAxMvxbTtkCwnqOBFuDGeQFVl13jX3LkjE3TciLy3U8kVqzEgpxIXag5EsFC0kTfN8efyF7GRGkG0LEEwrp7VXovVKB0JOjCc44YnO3mKkM93PrT6rSOLZlVZSRmS_y9Mq6ALmcioZxEJF5lXX4qGRdZ0q-XCGbCINyw5bjZpGUXUnZsc/s1700-nu-rw-lo-l85-e365/randapp.jpg)

The decoy sites also target Windows visitors with a separate C++ backdoor ("umpdc.dll") that shares no code-level overlap with DotNetAgent, but is designed to perform the same functions as its macOS counterpart: fetch a task, return command output, download a file, and upload a file.

The attack downloads a number of payloads ("file2.t," "aa.b," "comdll.b," and "wsmsvc.b") and writes them into the site's private file storage, after which the command pasted via ClickFix is used to copy "file2,t" to the user profile and run it as PowerShell.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhQUA_hg_oxUKqTbZ-rhv5g3vIA86PMFd25znXI2_EhSIcJHxpoUBb9ri8pzgEi2x_qWBxl_Epq2LgFEpra_9KFysfgcjRZjd2Tp5eGaU5mMUGneTYavMJ1xloizK5jhYGj2MIj3nzRZCgSYE8O06QjPSjg5Hk8kBe8pwKQOZiin66tNytvAcd-4mZ4EHQN/s1700-nu-rw-lo-l85-e365/time.png)

"The lookalike Atlantic Council page fetches a file named wsmsvc.b in the backdoor's slot, and cbsnews[.]date hosted a URL named umpdc.b," Molina said. "wsmsvc.b likely carries umpdc.dll too, because the stager picks the backdoor out by its 355,840-byte size. The match rests on size alone, since VirusTotal holds no copy of wsmsvc.b. The stager prints Verifying... and installs the backdoor."

Persistence is achieved by means of a COM hijack that registers the scheduled task "Check System Updates," which starts a copy of "DataExchangeHost.exe" (a legitimate Windows component) beside "umpdc.dll" every 5 minutes. The placement of the binary suggests the use of DLL sideloading, although Iru said it could not confirm if the copy loads the DLL.

The threat actor has been observed delivering RandApp through a lookalike CBS News domain ("cbsnews[.]date") as early as July 5, 2026, and then through the meeting portal imitating the Atlantic Council starting August 13.

The architecture of the backdoor and the lack of a built-in data collection component suggests that the campaign is designed to facilitate standing access to the targets' hosts, allowing the operators to run arbitrary commands and payloads, Iru noted.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

The Iranian government nexus stems from the fact that the July campaign infrastructure was registered on February 17, 2026, merely days before the U.S.-Israel attacks on Iran commenced. That said, the dates only mark when the domains appeared, not when the targets were approached. It's unclear if the activity led to confirmed compromises.

"The campaign's infrastructure tracks the war calendar," Iru said. "News desks and think tanks seek out Iran experts during a war, so a fake guest form or meeting link would arrive among genuine requests," Iru said. "The lures fit this requirement without naming Iran."

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we ...