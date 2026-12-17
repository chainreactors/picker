---
title: New RandReaper UEFI Wiper Targets Israeli Defense-Linked Firm to Destroy Disk Data
url: https://thehackernews.com/2026/12/new-randreaper-uefi-wiper-targets.html
source: The Hacker News
date: 2026-12-16
fetch_date: 2026-12-17T07:59:34.936213
---

# New RandReaper UEFI Wiper Targets Israeli Defense-Linked Firm to Destroy Disk Data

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

# [New RandReaper UEFI Wiper Targets Israeli Defense-Linked Firm to Destroy Disk Data](https://thehackernews.com/2026/12/new-randreaper-uefi-wiper-targets.html)

**Ravie Lakshmanan**Dec 16, 2026Cyber Warfare / Threat Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgE0P81S3HEtGtQqXVCMAICBPziIqUsSHpwqa1wq1KrtPu4VXdc10Iy0DYVFkPJ0uqun-Bo4XW8obvjEbE46uxcoi17mCJt-gI-GTQS-J37nQgdzTxOTLcOnEHgWHjyJxgm4sqEod3ZYrF7lf4uOrFY4ZwKHwB_v-Kl_pIA4vi0qdczrtMkgN21Wbgel8nA/s1700-nu-rw-lo-l85-e365/randreaper.jpg)

A newly identified Iran-aligned threat group has been observed targeting an Israeli company with military ties using a Rust-based Unified Extensible Firmware Interface (UEFI) wiper called **RandReaper** with an aim to render systems inoperable.

According to ESET, the target of the attack was an Israeli construction and device manufacturing company with connections to the defense industry. The incident took place in late March 2026. The Slovak cybersecurity company is tracking the activity under the name **[Rusty Boots](https://thehackernews.com/2026/06/threatsday-bulletin-ai-agents-gone.html#iran-linked-israel-attacks)**.

"While we could not attribute this activity to any known APT group and despite the fact that we do not typically see Iran-aligned groups targeting pre-OS boot stages, the form and function of the wiper and targeting do align with the malware development capabilities of Iran-aligned groups," ESET researcher Martin Smolár [said](https://www.eset.com/blog/en/research/randreaper-uefi-wiper-targets-israeli-company/) in a report shared with The Hacker News.

"Moreover, the imagery and word choice in the Hebrew messages left for the victims suggest that the operation might have been motivated, at least in part, by ideological hostility rather than a sole objective of causing disruption."

The exact initial access vector used to deliver the wiper is unclear, and it's also unknown how the malware was executed on the host, as it's not signed and would be blocked by UEFI Secure Boot, a mechanism that should be enabled by default on systems shipped with Windows 10 or Windows 11.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

There are no signs of potential exploitation that would enable the attackers to circumvent the UEFI Secure Boot feature on the compromised systems.

That having said, the end goal of the malware is straightforward in that it rewrites all block devices on the system with random data generated using the [RDRAND](https://en.wikipedia.org/wiki/RDRAND) CPU instruction. If the CPU does not support the instruction, the malware does not wipe the data.

The wiper is delivered alongside a Rust installer, whose main purpose is to determine the firmware type (UEFI or legacy BIOS) and then deploy the final wiper component. On legacy BIOS machines, it attempts to rewrite the physical disk accessed through "\\.\PhysicalDrive0" with zeros and rewrites the Master Boot Record (MBR) with code that causes the device to display the following message after reboot:

```
Unfortunately, we have destroyed your system. You cannot do anything unless reinstalling your system!
```

On UEFI systems, the RandReaper binary embedded within the installer is deployed on the host. Regardless of whether the wiper is successfully deployed, the installer drops an image and sets it as a desktop wallpaper. The image contains Hebrew text that translates to "We do not intend to kill you. Entry to the place is forbidden until further notice."

"RandReaper shows that targeting the UEFI boot process does not necessarily require an advanced threat actor or tooling," Smolár said. "Its implementation flaws and the fact that the Rusty Boots operators did not even test the installer properly point to a relatively unsophisticated operation, yet one that might still have achieved its destructive objective under the right circumstances."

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
[![Facebook Messenger](data:image/png;base64...)Share on Facebook Messenger](#link_share)
[**Share on Telegram](#link_share)

SHARE **

[cyber attacks](https://thehackernews.com/search/label/cyber%20attacks), [Cyber warfare](https://thehackernews.com/search/label/Cyber%20warfare), [endpoint security](https://thehackernews.com/search/label/endpoint%20security), [Firmware Security](https://thehackernews.com/search/label/Firmware%20Security), [Malware](https://thehackernews.com/search/label/Malware), [Threat Intelligence](https://thehackernews.com/search/label/Threat%20Intelligence)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html)

[![The Hacker News](data:image/svg+xml;base64...)

GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html)

[![The Hacker News](data:image/svg+xml;...