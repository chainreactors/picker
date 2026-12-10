---
title: Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root
url: https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html
source: The Hacker News
date: 2026-12-09
fetch_date: 2026-12-10T16:07:39.476645
---

# Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root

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

# [Researchers Chain Four gVisor Flaws to Escape Container Sandbox and Gain Host Root](https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html)

**Swati Khandelwal**Dec 09, 2026

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjEIDqDM_F-ixzp2nhqoBKHKpT8rg5ZQKWtKlPoswDRnKRHj-TX4RC8sWSjQwSSowonNJ6M_G8hqFAxLxjrA2tQXC8-SJjEM7whzfT5GJSYGganDy7yX_KB6rg4GA6ccn1YFq1G2V-06rebTE3_aZZ0ky64GzP0aTXsW7z44nzTFER5xNGfTEDlMS0eZ8Y/s1700-nu-rw-lo-l85-e365/gvisor.jpg)

Four vulnerabilities in **gVisor**, the open-source sandbox created by Google to run untrusted code, let a malicious container image break out and run code as root on the host machine, researchers at the vulnerability discovery platform **Xint** said yesterday.

The escape worked in gVisor's default configuration, and the last fix was shipped last week.

Operators who run untrusted containers on gVisor should move to release-20261130.0 or later, the researchers say. They have also reported a way around one of the earlier fixes, and that second report was still under review as of yesterday.

Rather than let a container talk to the host's Linux kernel, gVisor puts its own application kernel, called the Sentry, in the way. The Sentry intercepts the container's system calls and handles them in userspace, never passing one through to the host. The design targets code an operator cannot trust, from customer workloads on shared infrastructure to code that AI agents write and run.

Three of the four bugs sit in systrap, the default component gVisor uses to intercept those system calls, and the fourth in DirectFS, a default feature that lets the sandbox work on host files directly, the team's [technical analysis](https://xint.io/blog/4-vulnerabilities-that-enabled-a-gvisor-escape) says.

One bug leaves writable memory in place when the setup of a helper thread fails. Another trusts an unchecked result when the sandbox identifies a newly created helper process. A third lets two owners hold the same seccomp notification handle. The fourth opens a writable handle to a host file before checking what kind of file it points at.

In the team's test, the chained bugs gave the researchers' test image read and write access to the host's root disk. The attack needed, in the write-up's words, "No special flags or additional configuration."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The result comes from the researchers' own lab. No attacks using the bugs have been reported, and no CVE identifiers for them have appeared in public records as of today, although such escapes generally qualify for CVEs under the project's own policy.

The chain affects releases release-20261019.0 through release-20261109.0, according to the write-up. The fixes are recorded in the project's [release notes](https://github.com/gvisor/gvisor/releases):

* **Affected**: release-20261019.0 through release-20261109.0, published October 22 to November 11
* **First fix**: release-20261116.0, published November 17, patched the DirectFS bug
* **Recommended**: release-20261130.0, published last week, patched the three systrap bugs and blocks the chain, the researchers say

An update has to carry the whole installation: the runsc binary, its containerd shim, and the sidecar binaries that ship alongside them. Updating is the only remedy the researchers offer. They give no interim workaround and no detection guidance.

Under the project's policy, a pinned release date receives backported fixes for security issues that cross the sandbox boundary. Pinning one exact build means the install never receives them.

The researchers also say the earliest fix is incomplete: they found a way around the DirectFS patch and filed a second report the same day the fixed release shipped last week.

What the new bug allows, which releases carry it, and whether it has been fixed are not established. The project has shipped two further releases since, the most recent today, and neither change list names the [pull request](https://github.com/gvisor/gvisor/pull/15597) behind the DirectFS patch.

The findings extend beyond self-managed servers, as major cloud services build on the same technology. Google's GKE Sandbox uses gVisor to isolate untrusted workloads, according to its [sandbox documentation](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/sandbox-pods), and the company identifies the first generation of Cloud Run's [execution environments](https://docs.cloud.google.com/run/docs/configuring/execution-environments) as gVisor-based.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

Whether any of those services ran affected builds is not established, and no Google Cloud security bulletin had referenced the research as of yesterday.

Taisic Yun, a researcher at Theori, found and reported the bugs using the company's Xint platform, which the company's website describes as AI-powered. How much of the work the platform did on its own is not disclosed.

The fourth bug was not new ground: Xint says a similar DirectFS issue had already been reported by Mohammed Hanan M T P and Parsa Babadi, and its own report of that bug was treated as a duplicate.

It is not the first host-root escape reported in gVisor this year. A separate flaw, CVE-2026-96812, disclosed on September 25 in a [GitHub advisory](https://github.com/advisories/ghsa-3chr-j932-q9pc), allowed an attacker who could deploy a container image to reach root on the host via a device node.

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](#link_share)
[**](#link_share)
[**](#link_share)
**

[**Tweet](#link_share)

[**Share](#...