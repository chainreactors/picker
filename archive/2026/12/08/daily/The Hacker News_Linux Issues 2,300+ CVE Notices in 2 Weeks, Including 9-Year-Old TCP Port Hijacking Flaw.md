---
title: Linux Issues 2,300+ CVE Notices in 2 Weeks, Including 9-Year-Old TCP Port Hijacking Flaw
url: https://thehackernews.com/2026/12/linux-issues-2300-cve-notices-in-2.html
source: The Hacker News
date: 2026-12-08
fetch_date: 2026-12-09T13:51:21.740381
---

# Linux Issues 2,300+ CVE Notices in 2 Weeks, Including 9-Year-Old TCP Port Hijacking Flaw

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

# [Linux Issues 2,300+ CVE Notices in 2 Weeks, Including 9-Year-Old TCP Port Hijacking Flaw](https://thehackernews.com/2026/12/linux-issues-2300-cve-notices-in-2.html)

**Swati Khandelwal**Dec 08, 2026Linux / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjVqVJgk4g3whXXHUXKPbOAYRQwefjb214gFQjE329-GVf56BtLzVjjLpcT0mcQnxRXL12l2k6z9IrGRQKNVkVi0B3z8zq_xwyzWNWIbsh0zKkIxCWCr9COgZ83PlXZvFhYzLpu-R1iuSf-hcPNKsPYdZ4BAMFwrM5NocmiYv3lix_nQpsIUUWwQomxT7A/s1700-nu-rw-lo-l85-e365/linux-tcp.png)

A nine-year-old flaw in the Linux kernel allows an unprivileged local user to take over a TCP port that another user's service is listening on, so new connections intended for that service reach the attacker instead.

The bug, tracked as **CVE-2026-143532**, was announced on the kernel's CVE list at the close of a two-week stretch, November 24 to December 7, in which the project issued more than 2,300 such notices. Fixes are available for all maintained stable kernels.

**Juan Agustin Niccolini**, the researcher who found and fixed the flaw, published a proof-of-concept script that takes over such a service and prints what connecting clients send, while the service keeps running.

The demonstrated case is a service that accepts connections on all of a machine's IPv4 addresses without also listening on IPv6, and the attacker needs no special permissions, only the ability to run code on the same machine and in the same network namespace.

He found the bug on November 6, the fix was merged into the mainline kernel on November 22, and the stable updates followed late last week.

The flaw dates to kernel 4.11, released in April 2017, when a cache was added to speed up repeated port binding. The cache did not compare settings such as the bound network device and the IPv6-only option, so a socket that conflicts with an existing listener could slip through the check that normally stops one user from binding over another user's port.

The fix is in stable releases 6.1.194, 6.6.164, 6.12.121, 6.18.67, and 7.3.8, as listed in the official [CVE record](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/143xxx/CVE-2026-143532.json), with full detail in the researcher's [technical write-up](https://agus.red/writeups/tcp-port-hijack/). The only complete remedy is updating.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The researcher suggests restricting unprivileged port binding as a stopgap, warning that it needs per-system configuration and can affect existing services. None of the records reviewed for this story report attacks using the flaw.

### What the 2,300 Figure Counts

The two-week total measures announcement messages, not bugs discovered in those two weeks. A count of the kernel's public CVE announcement list, run by The Hacker News today, found 2,310 messages in the window: 2,306 announcements of distinct CVE IDs and four notices rejecting earlier IDs. One announced ID, CVE-2026-143295, was itself rejected within the window, which leaves 2,305 standing.

That is 4.4 times the 521 messages of the previous two weeks, and the flow is heavily batched: about 97 percent of the messages landed on three days, November 30, December 3, and December 7.

The kernel's CVE team assigns an ID automatically once a fix reaches a stable tree, and its documentation calls the approach "overly cautious," noting that many entries will not apply to any given system.

A jump in notices therefore reflects fixing and assignment activity, not a measured rise in attacks or in newly found bugs. The policy is described in the kernel's [CVE process](https://docs.kernel.org/process/cve.html) documentation, and the daily lists are public in the [announcement archive](https://lists.openwall.net/linux-cve-announce/2026/12/).

### Other Flaws in the Batch

Four more entries stand out, by their official records:

| CVE (CNA score) | What it allows | Conditions | Fixed in |
| --- | --- | --- | --- |
| [CVE-2026-139219](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/139xxx/CVE-2026-139219.json) (7.8) | A packet buffer freed while still in use, through a reference counter overflow, with a path to memory corruption | Local, unprivileged | 6.1.193, 6.6.163, 6.12.119, 6.18.65, 7.3.6 |
| [CVE-2026-143136](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/143xxx/CVE-2026-143136.json) (8.1) | Stale memory reads and writes in Generic Receive Offload packet handling | Remote, rated high attack complexity; kernels 5.6 onward | 6.12.121, 6.18.66, 7.3.7 |
| [CVE-2026-143151](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/143xxx/CVE-2026-143151.json) (7.4) | TCP connections that require MD5 or AO signatures accepting unauthenticated data | Builds with only one of the two schemes compiled in; the record says every 32-bit kernel with MD5 signing enabled is affected; kernels 6.7 onward | 6.12.120, 6.18.66, 7.3.7 |
| [CVE-2026-143240](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/143xxx/CVE-2026-143240.json) (7.5) | A remote peer tying up CPU through repeated receive-queue work, a denial of service | Unauthenticated, against reachable TCP services; kernels 6.2 onward | 6.18.66, 7.3.7 |

As of the latest records, no fixed upstream release is listed for the 6.1 and 6.6 series in the Generic Receive Offload entry, or for the 6.6 and 6.12 series in the CPU exhaustion entry.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

Two of the findings carry AI credits. "This issue was found by Anthropic using Claude, and validated by Ada Logics," the record for the packet buffer bug says, while the Generic Receive Offload issue is credited to researchers Taesoo Kim and Cen Zhang, with LLM-assisted code analysis confirmed by reproducers. Those credits belong to individual entries and do not explain the size of the batch.

Separately, ...