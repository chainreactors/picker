---
title: Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian
url: https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html
source: The Hacker News
date: 2026-12-25
fetch_date: 2026-12-26T07:58:40.625577
---

# Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian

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

# [Google Uncovers Linux Backdoor Hidden in Anacron Package Shipped with Ubuntu and Debian](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html)

**Ravie Lakshmanan**Dec 25, 2026Linux / Supply Chain Attacks

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjVK0zyY9GSDqx0bid0-4NSPt2RghJwRvOMjOyKQDOVYkIV0TxUvc86dydg7N-4ajv0mY07FpYtom6bqPoMBZIJBHWmtka2HTD3Zryk8FkUkYhkI7qI4P_hzhqga-Dbe00-zRa8nRqo9w822VEDTu334nC9v29QrFyfen0s19VVGQ-L6iK-ZMqOPOD8VjBp/s1700-nu-rw-lo-l85-e365/linux-backdoor.jpg)

Cybersecurity researchers have disclosed details of a backdoor inserted into Debian's anacron that's capable of running a small, preselected payload with root privileges.

The modification, which originally occurred in December 2025, affects versions 2.3-46 through 2.3-53, Google security researcher Charlie Schaezlein [reported](https://www.openwall.com/lists/oss-security/2026/12/24/12) on the oss-security mailing list. [Anacron](https://www.cloudns.net/blog/cron-vs-anacron-a-comprehensive-guide/) is a Linux time-based job scheduler that ensures recurring tasks are executed even if the system is powered off during the scheduled time.

"During an audit of Debian packages, we discovered a backdoor in anacron affecting versions 2.3-46 through 2.3-53," Schaezlein said.

"This backdoor allows an attacker to run a 4 KB payload matching a specific sha256 hash as root. The specific payload is unknown, but presumably is a stager that runs additional code."

The implant was [added in a commit](https://salsa.debian.org/debian/anacron/-/commit/2ae4c0027845700e4ac8a9031c1804a0b318c8eb) on December 16, 2025, to [address](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1120956) an issue reported by the author of the commit nearly a month before. Specifically, the bug fix ostensibly adds support for checking the hashes of anacron files, but conceals a backdoor in the new code within "readtab.c."

"The backdoor adds code to read\_tab that checks if a specific /tmp/anacron-XXXXXXX file exists and is exactly 4 KB," Schaezlein explained. "If this check passes, the backdoor loads a hidden hash from the error message in env\_hash\_line and calls the new parse\_line function to Base64-decode the error into a SHA-256 hash."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-assistance-gif2)

The env\_hash\_line function then stores a backdoor job in sen\_job\_rec, which is later copied to first\_job\_rec in check\_hash\_env. A separate change in "main.c" hides this job when printing log messages.

"In launch\_job, the backdoor adds a new setup\_mail function that calls a new message\_id\_header function that performs the actual hash checking," Schaezlein noted. "If the tmp file matches the hash embedded in the error message, a 'mailer command' is created using the contents of this tmp file as the command."

In the next stage, the attacker's payload is executed as root. The payload, whose exact functionality remains unknown, has the following SHA-256 hash -

```
d7f2db3b224f3a5fe4365534d3c64bbf893f5329beabd698d3c65fb93964d01d
```

It's suspected to be a stager that allows the attacker to run arbitrary code as root, Google's security team said.

The incident has been assigned the CVE identifier [CVE-2026-159651](https://www.cve.org/CVERecord?id=CVE-2026-159651) (CVSS score: 7.0), and the code change has been [reverted](https://salsa.debian.org/debian/anacron/-/commit/1a02eb9a1b1adfa23c789dfcfadab5324d498ad7) with version 2.3-53.1. "While still not known what the specific payload would be, we have reverted the introduced code," Debian maintainer Salvatore Bonaccorso [said](https://seclists.org/oss-sec/2026/q4/1320).

"anacron 2.3-46 through 2.3-53, including 2.3-50ubuntu1 in Ubuntu 26.10 (Stonking), has a local code-execution backdoor, exploitable by a user able to create /tmp content that matches a specific SHA-256 hash," reads the description of the flaw on CVE.org.

"This backdoored software executes by default, as root, in a current production non-LTS Linux desktop distribution. A mitigating factor is that exploitation generally requires local access, and the content that matches the specific hash may realistically only be known by the backdoor's author."

The discovery has its echoes in the [XZ Utils backdoor incident](https://thehackernews.com/2025/08/researchers-spot-xz-utils-backdoor-in.html) in late March 2024, indicating how surreptitious changes introduced through trusted channels can become a vector for supply chain attacks.

"Nobody knows who's behind and whether/how was it used," security researcher Lukasz Olejnik [said](https://x.com/lukOlejnik/status/2136222678411301040) in an X post. "To be fair, the backdoor is very well secured. Merry Christmas!"

### Update

Ubuntu, in an advisory [released](https://ubuntu.com/security/CVE-2026-159651) on December 25, 2026, said it has addressed CVE-2026-159651 in 2.3-50ubuntu1.1 in 26.10 (Stonking).

"Anacron contained a hidden backdoor in code that verified job script hashes," Canonical [said](https://ubuntu.com/security/notices/USN-9926-1). "A local attacker could possibly use this issue to execute arbitrary code as an administrator."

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
[![Facebook Messenger](data:image/png;bas...