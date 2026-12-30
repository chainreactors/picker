---
title: New "BunkerBuster" Linux Kernel Flaw Lets Attackers Reach Services Blocked by IPv6 Firewall Rules
url: https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html
source: The Hacker News
date: 2026-12-29
fetch_date: 2026-12-30T08:53:23.272177
---

# New "BunkerBuster" Linux Kernel Flaw Lets Attackers Reach Services Blocked by IPv6 Firewall Rules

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

# [New "BunkerBuster" Linux Kernel Flaw Lets Attackers Reach Services Blocked by IPv6 Firewall Rules](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html)

**Swati Khandelwal**Dec 29, 2026Linux / Server Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhqR9xOVgMIxkqZHcG99QOTHYQ3VQDz2B0sVRa2M6uSFTWmzGpn6X7craZC0bCwAWT142EmDEIUY09jAVJKFhD63Pepv3OP5eHZjXlZ61xqRaMwGrjSdhVoEPvlveL84KcPWnuGhxpLIRHcM1yFgkjmgORAjnuBV5XxBQmtfgDyYml0KRryXnp0mYqjyok/s1700-nu-rw-lo-l85-e365/linux-firew.jpg)

A flaw in the Linux kernel can let traffic from the public IPv6 internet reach an SSH service that the server's own firewall blocks, researchers at Ikotas Labs, a security research firm, demonstrated yesterday.

The flaw, called **BunkerBuster** and tracked as **CVE-2026-157642**, needs its own fix, separate from an earlier IPv6 firewall bypass patched this month. The demonstration stopped at SSH's password prompt, and no attacks using the flaw have been reported.

The kernel team named the fixed releases when it disclosed the issue last week. As of today, Ubuntu, Debian, Red Hat Enterprise Linux, and Amazon Linux have not shipped fixed kernels for their stable releases.

Administrators who installed this month's kernel updates for the earlier flaw, CVE-2026-139281, are not covered against the new one. Each flaw has its own patch, and installing one does not fix the other.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The bug entered the mainline kernel in version 3.13 in January 2014, and the vulnerable code was also carried into the older 3.10.23 and 3.12.4 releases. The [kernel fix](https://github.com/torvalds/linux/commit/e048a66805d89abb1694a6cdb3353a0ec2322792), based on a patch from Ikotas researcher Ryosuke Iwahashi, first appears in these releases:

* 6.6 series: 6.6.166
* 6.12 series: 6.12.123
* 6.18 series: 6.18.69
* 7.3 series: 7.3.10
* 7.4 and later: included

No fixed release is listed for the 5.10, 5.15, or 6.1 series. That does not mean those kernels are safe, and distributions can backport the fix to the versions they ship. The kernel team says the [CVE record](https://www.cve.org/CVERecord/?id=CVE-2026-157642) will be updated if fixes are backported.

It also recommends updating to the latest stable kernel release rather than applying individual patches, because individual changes are never tested in isolation.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjFcaRtLF2eFCQfCL0hQgdUDbeZuH_RjwtgOcMI3c62JFTXFKe96pZPveECfnMbmTp0c6pLP9cyxFgxNZxNnDpBt47MXeNNWCDkJA2JeOwF5iYD9jJlfVA9_R_WFHs0ltzCJkSo5Wc84_4SxUyEw416E4eM_zPA3DneQA0LzBhcQx3cFGcVMcAnJj1imcM/s1700-nu-rw-lo-l85-e365/bunker.gif)

Ubuntu rates the flaw Medium, and its [status page](https://ubuntu.com/security/CVE-2026-157642) lists the standard kernels for 24.04 LTS and newer as work in progress, with older LTS releases marked vulnerable and no fix version named. Cloud and other variant kernels are tracked separately on the same page, and many are still listed as vulnerable. Debian's [security tracker](https://security-tracker.debian.org/tracker/CVE-2026-157642) shows the security kernels for Debian 12 and 13 as vulnerable.

Red Hat marks RHEL 8, 9, and 10 kernels as affected, with no update yet. Its record rates the flaw Important with a preliminary CVSS score of 7.6 and describes possible instability or denial of service rather than a firewall bypass.

Amazon Linux lists its fixes as pending on its [advisory page](https://explore.alas.aws.amazon.com/CVE-2026-157642.html). The flaw is not in CISA's Known Exploited Vulnerabilities catalog as of today.

The earlier flaw is what makes the separate fix easy to miss. That bug had been in the kernel since 2006 and carries a 9.1 out of 10 score from Red Hat. It was disclosed on November 30, and The Hacker News covered [the earlier bypass](https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html) on December 3.

The difference shows in Debian's package records. The security kernels for Debian 12 and 13, versions 6.1.195-1 and 6.12.122-1, are listed as fixed in the [earlier entry](https://security-tracker.debian.org/tracker/CVE-2026-139281) and as vulnerable to BunkerBuster in the current one.

The two bugs sit in the same reassembly code but fail differently. When a large IPv6 message arrives split into fragments, the kernel's connection tracking code puts the pieces back together before the firewall checks them. BunkerBuster makes the kernel record the wrong position for the part of the packet that names the destination port when other optional IPv6 headers come before the fragment data.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-assistance-gif2)

The firewall can then check one port while the kernel delivers the traffic to another, so a packet aimed at a blocked service can match a rule that allows something else, Ikotas found in its [research disclosure](https://ikotaslabs.com/en/news/2026-12-28).

In the company's video, a direct connection to TCP port 2222 on an Ubuntu 24.04 LTS server timed out because a firewall rule dropped traffic to that port. A second attempt, made through the flaw, returned the OpenSSH banner while the rule was still in place, and the researchers then signed in with a password as a regular user. "The service's own authentication still applies," the company said.

The bypass needs IPv6 fragments from the internet to reach an unpatched server and go through connection-tracking reassembly, and what an attacker can reach depends on what the firewall already permits. The researchers reproduced it on Ubuntu and Arch Linux. How many internet-facing systems could be reached this way is not established, and nothing in the demonstration covers IPv4 rules, separate firewall appliances, or cloud security groups.

Until a distribution update arrives, the only temporary ...