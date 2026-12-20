---
title: Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP
url: https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html
source: The Hacker News
date: 2026-12-19
fetch_date: 2026-12-20T07:16:42.180576
---

# Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP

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

# [Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP](https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html)

**Swati Khandelwal**Dec 19, 2026Linux / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg1-f8jWAlpgO2yNXevoT48AZpPpg7bi8Ti4mrMpa2JB_amf2oHKqPnXxrIqvlLFe_5DtLWhTMKGJ5BGCsPyjvFcpax21IpFf5Yk4l3sA3ahcu7uo1AGapPjoVDmg2fpi1bg-_sfui7xqVsyje2rGLZv3MW0JdaXWqbVTUXbY116b_J0uJGfjr8wfd4F6c/s1700-nu-rw-lo-l85-e365/linux-tcp%20%281%29.png)

A critical flaw in the Linux kernel's TCP code has been triggered over a single ordinary TCP connection, in a lab test that **Google Project Zero** researcher Jann Horn published yesterday.

The result shows that a server is not out of the flaw's reach just because Multipath TCP is switched off.

A kernel fix has been available since October. Horn ran the test on a modified kernel that widened the flaw's timing window, and his report does not claim the technique is practical for real attacks.

The flaw, tracked as **CVE-2026-98432**, is a race in the code that sets up new IPv4 TCP connections. The kernel hands a connection request's IP options to the new socket without copying them, and a badly timed retransmission can leave one processor core reading those options after another has freed them, a bug type called a use-after-free.

The bug has been present since kernel version 4.4, which means unpatched systems going back years carry it wherever they accept inbound IPv4 TCP connections. The kernel team rates it 9.8 out of 10 on the CVSS scale.

**Multipath TCP**, or **MPTCP**, is an optional feature that lets a single connection use multiple network paths at once, and until this week, it was the main publicly discussed route to the flaw.

In Anthropic's [October demonstration](https://thehackernews.com/2026/10/anthropics-unreleased-ai-model-chains.html), the AI company said on October 27 that an exploit built by one of its models used the flaw to run commands as root, without a login or user action, on a server with an MPTCP listener.

A broader warning came two days later. The Go programming language's security team said in its [October announcement](https://groups.google.com/g/golang-announce/c/PCoQcdxoScw/m/aD-MgXEvAAAJ) that the "underlying bug is not specific to MPTCP" and that systems with no MPTCP listener may be open to similar attacks.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Red Hat says the same in stronger terms in a bulletin updated December 5: turning MPTCP off is not a complete defense, the feature is not needed to reach the bug, and Red Hat Enterprise Linux is still vulnerable even though it ships with MPTCP disabled.

Horn's [technical analysis](https://projectzero.google/2026/12/linux-ip-concurrency.html) shows how a single connection can end up handled by two processor cores at once, the condition the flaw needs.

Network cards spread incoming traffic across processor cores using receive-side scaling, or RSS, which normally keeps all of a connection's packets on one core by sorting them by their addresses and ports.

Fragmented packets carry no port numbers, and on the card he tested, a Broadcom model with two receive queues, they were sorted by address alone and could land on a different core.

His test program opened a connection to a server's SSH service, then sent a duplicate connection request split into IP fragments, putting two cores to work on the same connection simultaneously.

A memory-error detector called KASAN then recorded the kernel reading freed memory in its IPv4 options code, the same use-after-free the October patch fixes. The memory had been freed by an SSH server child process exiting, which had to happen inside the race window for the error to fire.

The setup was tuned to make the race easy to hit. He ran kernel 7.2.9, one release below the fixed 7.2.10, with KASAN enabled, and he patched a 200-millisecond delay into the vulnerable code to keep the race window open.

His goal was "not to explore how feasible it is to exploit this bug in practice," he wrote, and the report claims no attacks and no code execution.

### What to Do Now

The answer has not changed since October: run a kernel that contains the [kernel fix](https://github.com/torvalds/linux/commit/e3f33b0a1d89d738e2b913dab519226eaf76e15b). The [CVE record](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/98xxx/CVE-2026-98432.json) lists the first fixed stable releases as 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.56, and 7.2.10, with the mainline fix in 7.3.

Distribution kernels carry the fix under their own version numbers:

* **Ubuntu:** 5.15.0-203.213 for 22.04 LTS, 6.8.0-149.149 for 24.04 LTS, and 7.0.0-43.43 for 26.04 LTS, per the distribution's [package status](https://ubuntu.com/security/CVE-2026-98432) page and [update notice](https://ubuntu.com/security/notices/USN-9018-1). Older LTS releases get the fix through Ubuntu Pro.
* **Debian:** 6.1.190-1 for Debian 12 and 6.12.113-1 for Debian 13 first carried the fix, per the project's [security tracker](https://security-tracker.debian.org/tracker/CVE-2026-98432). On Debian 12 the fixed kernel comes from the security archive, not the base release.
* **Red Hat Enterprise Linux:** match the installed release to its kernel update through Red Hat's [security bulletin](https://access.redhat.com/security/vulnerabilities/RHSB-2026-016).

Installing the package is not enough on its own: the host must be rebooted into the new kernel. On Ubuntu, the fixed kernels carry a new version number, so third-party kernel modules need to be rebuilt, which a standard upgrade normally handles on its own.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

A host that was marked safe because MPTCP was off, or because a scan found no MPTCP listener, is no safer than any other unpatched machine and needs the...