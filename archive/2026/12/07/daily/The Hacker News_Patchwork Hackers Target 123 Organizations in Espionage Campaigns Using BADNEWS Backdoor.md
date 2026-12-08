---
title: Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor
url: https://thehackernews.com/2026/12/patchwork-hackers-target-123.html
source: The Hacker News
date: 2026-12-07
fetch_date: 2026-12-08T12:32:25.754006
---

# Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor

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

# [Patchwork Hackers Target 123 Organizations in Espionage Campaigns Using BADNEWS Backdoor](https://thehackernews.com/2026/12/patchwork-hackers-target-123.html)

**Ravie Lakshmanan**Dec 07, 2026Malware / Cyber Espionage

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEghuJ3_xcf3JYVrqvVeZqgForrAV6X3qySPWBEL3Co1WYf1WlVqkqjddhLZGiao2QJxMgHVtKyoRpckZfXDGB2Yo3j8u0PXmJ5eKQ71CnGbmW7L0UA5E_wq6o06ByIbAHkU0ikGZIJSCWsSnTQ8O8xUNxR7DJw6_uTJ0DXtp1Mm4MfoGC-b9e5sW_EJbhBm/s1700-nu-rw-lo-l85-e365/badnews.png)

Cybersecurity researchers have disclosed multiple cyber espionage campaigns orchestrated by an India-nexus threat actor dubbed **[Patchwork](https://thehackernews.com/2025/07/patchwork-targets-turkish-defense-firms.html)** (aka Chinastrats, Dropping Elephant, Louse, Operation Hangover, Quilted Tiger, and Zinc Emerson) targeting various organizations in Pakistan, China, and Sri Lanka.

Targets of the spear-phishing attacks primarily include government entities, telecommunications companies, and internet service providers in Pakistan, according to a [report](https://www.group-ib.com/blog/patchwork-exposed/) published by Group-IB. The campaigns, despite using a variety of lures, have been found to adopt a "consistent sequence of delivery, execution, persistence and command-and-control."

The attacks leverage compromised mailboxes and stolen legitimate documents as decoys, taking advantage of the trusted organizational assets to breach additional victims.

One such attack has been found to use a legitimate internal incident report related to fiber outages on the network of Zong, a Pakistan-based mobile operator. The company is a wholly owned subsidiary of China Mobile. In nearly all cases, the attacks culminate with the deployment of [BADNEWS](https://unit42.paloaltonetworks.com/unit42-patchwork-continues-deliver-badnews-indian-subcontinent/), a backdoor with information-stealing and file-executing capabilities.

It's known to be [exclusively](https://thehackernews.com/2022/01/badnews-patchwork-apt-hackers-score-own.html) used by [Patchwork](https://thehackernews.com/2023/07/patchwork-hackers-target-chinese.html) since December 2015. Typically launched via DLL sideloading, the implant was first documented by Forcepoint in August 2016 in connection with an espionage campaign codenamed MONSOON that targeted Chinese nationals within different industries and government agencies in Southern Asia.

"The BADNEWS malware is capable of arbitrary command execution, screenshots, self-updating, downloading and executing files, and directory listings," Forcepoint [noted](https://www.forcepoint.com/sites/default/files/resources/files/forcepoint-security-labs-monsoon-analysis-report.pdf) at the time. "The name was given due to its use of RSS feeds, forums, blogs, and Dynamic DNS providers for its C&C [command-and-control or C2] infrastructure."

Some of the other tools used by Patchwork in attacks include [Quasar RAT](https://thehackernews.com/2022/01/badnews-patchwork-apt-hackers-score-own.html), [Brute Ratel C4](https://thehackernews.com/2024/07/patchwork-hackers-target-bhutan-with.html) (a C2 framework), [xRAT](https://www.trendmicro.com/en_us/research/17/l/untangling-the-patchwork-cyberespionage-group.html) (a remote access tool), [NDiskMonitor](https://www.trendmicro.com/en_us/research/17/l/untangling-the-patchwork-cyberespionage-group.html), [EyeShell](https://thehackernews.com/2023/07/patchwork-hackers-target-chinese.html), [PGoShell](https://thehackernews.com/2024/07/patchwork-hackers-target-bhutan-with.html) (bespoke backdoors), [Protego](https://thehackernews.com/2025/07/patchwork-targets-turkish-defense-firms.html) (a C# downloader), and [VajraSpy](https://thehackernews.com/2024/02/patchwork-using-romance-scam-lures-to.html) (an Android remote access trojan).

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The phishing messages are sent from compromised mailboxes of legitimate organizations and masquerade as routine business correspondence, asking recipients to confirm a submission for an annual general meeting or proceed with a specific action item without delay. These emails either directly attack a password-protected RAR archive or provide a link to it. The password required to open the archive is embedded in the message.

"The phishing attacks follow similar patterns and align with the infection chains previously observed in Patchwork attacks, starting with a phishing email, often sent from a compromised mailbox, that delivers a RAR archive, usually password-protected, containing a malicious LNK file," Group-IB said.

"Once opened, the LNK file runs an obfuscated PowerShell command that displays a decoy document, downloads a legitimate executable together with a malicious DLL and creates a scheduled task that runs the executable every minute, which side-loads the DLL and provides the adversary with remote control of the system through the BADNEWS backdoor."

|  |
| --- |
| [![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgN_FRomtz5TyLAdHSEaDehp68-4zHN1p8fB6qb5VHLFE4BoPOiWsJ1mbfwn1CLyELbZAwEo0NUWT78PclwdLem3o5iWBkdST01IE4T2tHn5fnMqr9ktLWQsVIsMYjpbRpC9tzzyFYQAbZxJz5alITIt9qksrtlRyy0lycVHeegkLKP-4saLCifk40mt93d/s1700-nu-rw-lo-l85-e365/patch1.jpg) |
| Overview of the Infection Chain |

The PowerShell command launched by the LNK file comes in three flavors -

* Invoke "powershell.exe" directly, in some instances hiding the window using the "-w 1" argument
* Use "cmd.exe" (in some cases launched via "conhost.exe") to invoke PowerShell using the wildcard pattern "p\*s\*ll.?x?"
* Call a batch script ("pester.bat") that ships with [Pester](https://pester.dev/), a test framework for PowerShell to proxy execution of the command using the same wildcard pattern

Persistence on the host is accomplished by means of a scheduled task that masquerades as Google and Microsoft update services (e.g., Go...