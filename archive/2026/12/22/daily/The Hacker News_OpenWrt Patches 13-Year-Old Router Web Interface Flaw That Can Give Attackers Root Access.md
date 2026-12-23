---
title: OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access
url: https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html
source: The Hacker News
date: 2026-12-22
fetch_date: 2026-12-23T08:03:27.409240
---

# OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access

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

# [OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html)

**Swati Khandelwal**Dec 22, 2026Vulnerability / Network Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgQZyn-hu0frkBBpl6flDjh0MDOykIeAa2U78HtYsy2HfGh6Ciw8UHhOChwPIQmktVhji8T4MUo3ZkxQYtzlzxE6nztLlVFeB-5Q0Vls3SIc-L1vcLh3iBolL676Z8YjoFDIiUTdrRMzvOfuZ4xBD3CWcBkD8LVaLKmhUKzveaYrie9y_b_3_e-kwLN3wo/s1700-nu-rw-lo-l85-e365/openwrt-hack.jpg)

**OpenWrt** released version 25.12.7 this week to fix a critical flaw that lets anyone able to reach a router's web interface run commands as root without logging in, the project said.

The flaw is in **uhttpd**, the web server enabled by default alongside LuCI, the browser interface for managing OpenWrt routers.

The default firewall blocks access to the web server from the internet, so with standard settings an attacker needs to be on the router's local network or on another network that is allowed to reach the web interface.

The flaw, tracked as **GHSA-788h-w5m4-j5xv**, is rated 9.8 out of 10 on the CVSS scale, and root access has so far been demonstrated on a single build.

The problem is not limited to the current release series. "The affected code dates back to 2013, so all OpenWrt releases that ship uhttpd-mod-ubus are affected," the project said, referring to the module that LuCI relies on.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The fix shipped in OpenWrt 25.12.7 and later and in snapshot builds made since November 6, according to the project's [security advisory](https://github.com/openwrt/uhttpd/security/advisories/GHSA-788h-w5m4-j5xv). Users who build their own images or update packages separately need uhttpd package version 2026.11.05~93b05e0b or newer.

The researcher who reported the flaw, credited as GitHub user jro-calif, demonstrated root command execution on OpenWrt 25.12.6 built for the armsr/armv8 target. "Their exploit depends on the heap layout of that build, but other builds and architectures should be considered exploitable too," the advisory said.

At a minimum, the attack causes the web server to crash. The vulnerable code handles a list request on the /ubus endpoint before login, and a request that references the same object path multiple times causes the response to grow until it reaches a 16 MiB size limit.

Before the fix, uhttpd did not check whether adding another nested section to that response had failed, and closing the failed section wrote outside the buffer, corrupting memory. The [fix commit](https://github.com/openwrt/uhttpd/commit/93b05e0b65d91c23c5aa8fdde378df1f174ec71d) adds the missing checks, caps the size of a response, ignores repeated paths, and limits how many paths a single request may name.

The project published the advisory on December 13, a week before the stable release. A note on the advisory page says the report "was submitted with AI assistance."

### What to Do Now

1. Install OpenWrt 25.12.7 or a later release for your exact device, through the [firmware selector](https://firmware-selector.openwrt.org/) or the downloads linked in the [release announcement](https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000092.html). The project strongly recommends updating, and upgrades within the 25.12 series can keep installed packages through Attended Sysupgrade.
2. If you cannot upgrade yet, follow the advisory's workarounds: allow access to the web interface only from trusted devices or networks, with firewall rules or by binding the service to a management address. Where the interface is not needed, stop and disable uhttpd and manage the router over SSH. Changing the administrator password does not help, because the flaw is reached before login.
3. OpenWrt 24.10 and older releases have no fixed version of their own. The project said in a December 8 [support notice](https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000091.html) that 24.10 reached end of life in September and no longer receives security fixes, and that a planned final 24.10.9 release "will not contain fixes for all known security bugs, just a warp [sic] up of what is already in the repository." Moving from 24.10 to 25.12 "should be transparent on most devices," the release notes say, while upgrades from 23.05 or earlier are not officially supported.

The flaw has no CVE number yet. OpenWrt said it has requested CVE numbers for the advisories in this release that do not have one and is waiting for GitHub to assign them.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-breach-aid-gif3)

No public report of attacks using the flaw has surfaced as of publication, and CISA's Known Exploited Vulnerabilities catalog carries no OpenWrt entry. The absence from the catalog does not mean that no attacks have occurred.

The same release closes two more uhttpd issues that are reachable without login: a denial of service rated 7.5 that could block LuCI and the server's other script handlers, and a memory over-read in the same list method rated 3.7. Neither is part of the reported root attack.

The root-access flaw is not the only critical flaw fixed in OpenWrt's default services this year. In July, the project patched a [DHCPv6 flaw](https://thehackernews.com/2026/07/critical-openwrt-dhcpv6-flaw-could-let.html) in the odhcpd server, tracked as CVE-2026-53921, that could also let an unauthenticated attacker run code as root.

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](#link_share)
[**](#link_share)
[**](#link_share)
**

[**Tweet](#link_share)

[*...