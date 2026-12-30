---
title: PaperCut Ships Urgent Patches After Attackers Chain Up to 4 Flaws for Remote Code Execution
url: https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html
source: The Hacker News
date: 2026-12-29
fetch_date: 2026-12-30T08:53:24.287053
---

# PaperCut Ships Urgent Patches After Attackers Chain Up to 4 Flaws for Remote Code Execution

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

# [PaperCut Ships Urgent Patches After Attackers Chain Up to 4 Flaws for Remote Code Execution](https://thehackernews.com/2026/12/papercut-ships-urgent-patches-after.html)

**Swati Khandelwal**Dec 29, 2026Vulnerability / Cyber Attack

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEim9AOV9Ds3vDeSAyQIhf64QMoqvnfmgLPKzymlgFXQ73u8RIQNOmz6T-ZMS9z_T1dc6oBy5Byd3kg6dE5dblN6yuBnFkfyK97U614YzJXZFWHKJkoNLzBcE19mPCBzQifIdyXY-m7aRtofe5mQW8KfWCd2QCXyV_DAj4bIYCwNYg4JCftER2XMioL-9Lw/s1700-nu-rw-lo-l85-e365/papercut-exploits.jpg)

**PaperCut** has released security updates for its NG and MF print management software after attackers chained up to four vulnerabilities to run code remotely on internet-facing servers, the company said.

The updates, versions 26.0.8 and 25.0.15, went out today and address seven vulnerabilities, two of them rated critical. The company is aware of a small number of targeted attacks and has not determined which combination of flaws was used in them.

It urges administrators to install one of the two releases and then check every installation for signs of compromise, including servers that have already been upgraded and servers that cannot be reached from the internet.

All versions of NG and MF on Windows, Linux and macOS are affected. Hive, Pocket, Mobility Print and Print Deploy are not affected by the seven flaws.

"Attacks chained up to 4 vulnerabilities and multiple steps to obtain remote code execution," the bulletin says. Some of the seven issues were found during the subsequent investigation and through additional security testing, rather than in the attacks themselves.

One of the two critical flaws, [CVE-2026-160619](https://www.cve.org/CVERecord?id=CVE-2026-160619) (CVSS score: 9.2), affects MF device integrations that deserialize untrusted data. An unauthenticated attacker with network access who can place a crafted file in a sensitive location could run code with the privileges of the Application Server, the software's main server.

The other critical flaw, [CVE-2026-160620](https://www.cve.org/CVERecord?id=CVE-2026-160620) (CVSS score: 9.2), affects both NG and MF, which decide a user's access rights from a normalized form of the username rather than from the authenticated account. An attacker could register a user whose name normalizes to an administrator's and gain that administrator's rights.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The severity scores are the vendor's own, under CVSS 4.0. The full set is below.

| CVE | Severity | Product | What it allows |
| --- | --- | --- | --- |
| CVE-2026-160619 | 9.2 Critical | MF | Remote code execution through Java deserialization. Needs network access and the ability to place a crafted file in a sensitive location. No login needed. |
| CVE-2026-160620 | 9.2 Critical | NG, MF | Privilege escalation. A registered username that normalizes to an administrator's name can give the attacker administrator rights. |
| CVE-2026-160621 | 7.5 High | MF | Code execution through card number conversion scripts, on installations upgraded from versions before 22.1.1 that kept a legacy setting. Needs a privileged user. |
| CVE-2026-160616 | 7.1 High | NG, MF | An authenticated low-privilege user with API access can change restricted configuration and integration settings, removing security controls. |
| CVE-2026-160617 | 7.1 High | MF | An authenticated API user connecting from an allowed address can read sensitive settings values. |
| CVE-2026-150054 | 6.3 Medium | NG, MF | Weak Release Station tokens let an unauthenticated attacker view, redirect or cancel held print jobs where the interface is reachable, and create internal accounts where internal user management is on. |
| CVE-2026-160618 | 5.9 Medium | MF | A privileged API user can write files anywhere the Application Server account can, where scan-to-folder is configured. |

Fixed builds are available for the 26.x and 25.x branches, and the upgrade steps are outlined in the company's [security bulletin](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/). Sites on 24.x or earlier get no fix for these issues and should move to 26.0.8 after checking the upgrade requirements.

Two caveats from the [December 10 bulletin](https://www.papercut.com/kb/Main/security-bulletin-dec-2026/) carry over. On Linux and macOS, 25.0.15 does not include that bulletin's Print Provider fixes, so the vendor recommends 26.0.8 there. And Release Stations running on separate computers stop connecting after the upgrade unless the hardening steps published on December 10 were completed first.

| Current installation | What to install |
| --- | --- |
| 26.x up to 26.0.7 | 26.0.8, including sites that applied the December 10 update |
| 25.x up to 25.0.14 | 25.0.15 to stay on 25.x, or 26.0.8. Linux and macOS sites should prefer 26.0.8 |
| 24.x or earlier | 26.0.8. There is no fix on these older branches |

Servers that cannot be upgraded straight away should stay blocked from inbound internet access, including through reverse proxies, with internal access limited to trusted users and devices.

Patching is not the end of it. "installing the update alone does not remediate an existing compromise," the bulletin says. Where compromise is suspected, the vendor advises securing current backups, completely wiping and rebuilding the Application Server, and restoring a clean backup taken before any suspicious behavior was detected.

The bulletin lists signs to check for:

* **Accounts:** unfamiliar accounts, names that mimic an administrator's, accounts created and quickly deleted, unexpected changes to administrator rights, and the log line `New internal user account created via card self-registration`
* **Settings:** scan actions, Site Servers or configuration changes the team did not make, including the log entries `created a new scan action: "Scan to Archive"` and `server "pcsite" (pcsite.local)`
* **...