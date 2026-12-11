---
title: Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace
url: https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html
source: The Hacker News
date: 2026-12-10
fetch_date: 2026-12-11T17:21:11.974334
---

# Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace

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

# [Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace](https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html)

**Swati Khandelwal**Dec 10, 2026Linux / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjWVvLpsfydgORklRIRCpnn7a-kpcia3-9Gj4gYqiQMeBAfnQLwiweNjPWG7-4KQJIH1AUbbhzeG80umPBHb05hZUgO7c5wjDadlc1SL2zLbP5Ul0jaSuPn25dvzd0i_aWosv-Z2nUT5e2xALVY4gyRab_kPTl9xtDja57yWQOULtjJtDEAot6yf3jW61A/s1700-nu-rw-lo-l85-e365/linux-tcp-flaws.jpg)

Two flaws in the Linux kernel's TCP/IP code can let an ordinary local user gain root on an unpatched machine, security researcher **Hyunwoo Kim** reported yesterday.

His exploits did not need a user namespace, a kernel feature that defenders often restrict to make this kind of attack harder. Fixes for both are already in the main Linux branches.

The flaws sit in how the kernel handles network sockets, the objects a program uses to send and receive data. Both happen when a socket keeps state from an earlier role or address family after it has moved on, so later activity can reach memory the kernel has already freed, a bug type called a use-after-free.

The two flaws are tracked as **CVE-2026-143204** and **CVE-2026-143466,** and each is rated 7.8 on the CVSS scale, which is high but not critical. The two identifiers became public last week and earlier this week, before the research itself did.

Kim groups the work under the name Use-After-Rebirth and describes seven separate findings behind the two identifiers, each with its own exploit. "These two patches address most of the vulnerabilities in this bug class, though some remain," the researcher wrote. The remaining issues are not spelled out, and nothing in the research shows them getting past the two fixes.

The two CVEs are not seven separate vulnerabilities with seven public exploits. They cover a class of related findings, and only two of them have CVE identifiers.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Only the Linux results come with a public exploit. It targets Ubuntu 26.04 running the 7.0.0-30-generic kernel, where the researcher reports a root shell from an ordinary account, in a post to the oss-security [mailing list](https://www.openwall.com/lists/oss-security/2026/12/09/12) and a GitHub [technical write-up](https://github.com/V4bel/UAR). The result has not been reproduced outside his own testing.

He also says the flaws can be used to escape from a container. The first of them, CVE-2026-143204, gave an ordinary app root on a Samsung Galaxy S26 Ultra running One UI 9.5 beta firmware, he reports. Neither result has been checked independently, and the container case does not name the runtime, host, or settings it needs.

The Android exploit is being held back until Galaxy devices are fixed, and only its hash has been published. A malicious app already running on a phone is a different threat from an attacker over the internet, and it is not a remote or zero-click attack.

The networking code involved is old. It dates to the 2.6.12 kernel, released in 2005, though the individual defects were introduced at different times.

Fixed kernels were shipped late last week, and the two flaws do not share a single fix point across all branches. The table below gives the first release on each branch that carries each fix, drawn from the [kernel advisory](https://kernel.googlesource.com/pub/scm/linux/security/vulns/%2B/refs/heads/sasha-cvss-important/cve/published/2026/CVE-2026-143204.mbox) and the matching record for the second flaw.

Debian has shipped security updates for both flaws. Its [security tracker](https://security-tracker.debian.org/tracker/CVE-2026-143466) lists fixed packages for Debian 12 at 6.1.194-1 and Debian 13 at 6.12.121-1.

The 5.10 and 5.15 long-term branches were retired last week, so anyone still on them should move to a supported branch or a vendor kernel that backports the fix.

Ubuntu's own listing still shows both flaws as unresolved, with no fixed Ubuntu kernel package confirmed as this was written.

The fixes change how the kernel behaves toward programs, not just how it manages memory inside. "Both fixes change UAPI behavior," the researcher wrote, meaning software that relies on the now-blocked TCP transitions, or on the removed IPv6 conversion option, has to be rewritten.

The second fix removes the old IPV6\_ADDRFORM option outright. The kernel team says current dual-stack software does not need it.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

Red Hat reads the impact differently. On its [advisory pages](https://access.redhat.com/security/cve/cve-2026-143204), the company rates each flaw Moderate and calls the effect a denial of service, saying neither one grants higher privileges. Those same pages also show a preliminary 7.8 score, whose vector indicates high impact on confidentiality and integrity, which does not fit the denial-of-service label beside it.

The kernel records for both flaws note a recent rise in automated and AI-driven bug reports in this networking code, part of why maintainers chose to remove or block the old behavior rather than keep patching it. They do not say how the researcher found these particular bugs.

### What to Do

Update to a fixed kernel on each affected branch, check both CVEs separately, and confirm the running kernel after rebooting. Restricting user namespaces does not stop these attacks, so it is not a workaround here, and the sources reviewed give no other interim step.

Treat multi-user hosts, container nodes, and CI systems that run untrusted code as the priority. Those are where an attacker is most likely to have local access already; these attacks start from there.

As this was written, there was no public sign the flaws had been used in attacks, which is not the same as proof they are unused. Patching a kernel does not by itself un...