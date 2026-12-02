---
title: Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot
url: https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html
source: The Hacker News
date: 2026-12-01
fetch_date: 2026-12-02T23:31:53.111776
---

# Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot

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

# [Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure Boot](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html)

**Swati Khandelwal**Dec 01, 2026Vulnerability / Firmware Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhayhBPUoGoNXbnUtL3rWKAyN3DzPoNzA3cPWdGNJjmUsvq5i6il1wlM93UM3NxcsKav5XwRx3ci1nPHRonAs8dN2q05dgclyd9TCL_DHrEmdEeAkPZiMmuI2JdpcH7DOhHwXkwe97yIHmeB0U7Q4Df7QZEiBpEEVDSYkU9if6N2GaTNabSXWLr3bLsMl8/s1700-nu-rw-lo-l85-e365/uefi.png)

AI models at **Google** and **Anthropic** independently found a critical flaw in EDK II's network-boot code months before its October disclosure, the two companies said in accounts published last week and on Monday.

The 18-year-old bug, tracked as **CVE-2026-97631**, allows an attacker who can reach a machine over the network while it boots to run code on it before the operating system loads. In lab testing, Google's researchers used it to boot a machine past **Secure Boot**.

The code fix already exists. What is still arriving, model by model, is the vendor firmware that carries that fix onto servers.

**EDK II** is open-source code that most hardware makers use to build their UEFI firmware, the software that runs first when a computer switches on. The flaw lies in its PXE driver, which allows a machine to load its operating system over the network rather than from a local disk, a routine step when companies set up or reimage servers in bulk.

An attacker needs no password, but must reach the machine during the short window while it is network-booting, using oversized error messages that overflow a fixed memory buffer. A crash that stops the machine from booting is the guaranteed result. Running code also requires knowing the target's firmware build.

TianoCore, the open-source project that maintains EDK II, published its advisory on October 22 and rated the flaw 9.5 out of 10. The Hacker News covered [the October disclosure](https://thehackernews.com/2026/10/critical-16-year-old-uefi-flaw-can-run.html) at the time.

That earlier coverage called the bug 16 years old, dating it to the November 2010 code that carried it into the IPv6 path. The two companies trace the broken-length calculation further back to April 2008, which is the basis for the 18-year figure.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The same networking package was also the home of the [PixieFail flaws](https://thehackernews.com/2024/01/pixiefail-uefi-flaws-expose-millions-of.html), nine bugs disclosed in its IPv6 code in January 2024.

The two discoveries ran on different tooling and proved different things. Google's firmware security team found the bug in May with a review pipeline built on its Gemini models, one that cross-checks candidate findings, filters duplicates, and tests reachability before an engineer sees them, the company wrote in a [technical analysis](https://security.googlecloudcommunity.com/community-blog-42/pxecute-cve-2026-97631-eighteen-years-in-plain-sight-and-the-new-reality-of-firmware-embargoes-8595) last week.

The team then built a proof of concept. A small piece of attack code repaired the corrupted memory so the machine would not crash, then patched the firmware's signature checks.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhFCQAsOA-6lSLqns2Pnx5yIC122dHErnKoW1QGCwgyqHLuQryq7ePpcsfrogExTCe4SDrerNwvIUKIytSYHmgD6BlW2_sZQoGW8g2oSs4P09OWiYy8G024HzvaI-OQ-OCD64iSs1MUX6fPGJLBmntr2vDcdPG6WAlk032t1rJ8KT7FfaG0tLUWP22LwXg/s1700-nu-rw-lo-l85-e365/attack-surface.png)

"With Secure Boot still enabled, the firmware booted an unsigned OS image without complaint," staff engineer Dan Holmes-Mitra wrote.

Anthropic said in a [research writeup](https://www.anthropic.com/research/server-firmware-vulnerability) on Monday that an unreleased internal research model, which it presents as Claude, found the same flaw in early September. The model worked from the code alone, without crash dumps or test tooling to point the way. It also produced a fix, unit tests, backported patches, and detection rules, which the company's researchers verified before the fix went to the maintainers.

The flaw also sat in code nobody owned. NetworkPkg, the EDK II package that holds the PXE driver, has had no designated maintainer since mid-2023, the writeup says, and in February TianoCore ranked it as its highest-priority unmaintained package.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhnOxSJcD07vB0ga2aEUxSIui3b8F827EX1nWRfTHATtoa06OR_OPuYe6ijmrjjAlNOlyeygiWYd5QdngA8_Hkfy4u9C0B463l-aBaZdMsndq5OtuylPlWzhVT1fgLHcYUAMTlZ8bPmm_UURGRWwU4W2Ek6e0dr1GWoqd7jHOZ2pzx9JgBN83A-c-WQ1vg/s1700-nu-rw-lo-l85-e365/google.png)

Neither result covers every server. The bypass targeted vulnerable firmware in one lab, and whether code execution works on a given machine depends on its firmware build.

### Where the Fixes Stand

The code fix was merged into EDK II on October 15 and shipped in the project's stable release last week. The project's own [security advisory](https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m), however, still listed the patched version as "Not patched currently today," and the [stable release](https://github.com/tianocore/edk2/releases/tag/edk2-stable202611) notes do not mention the bug.

A fixed source tree does not fix a server. Hardware makers build, test, and sign firmware for each model separately, and operators then have to install it.

| Vendor or project | Status |
| --- | --- |
| HPE | Fixed BIOS builds dated November 11 to 13 for ProLiant Gen10 through Gen12, Synergy, Apollo, and Alletra models, per its [security bulletin](https://support.hpe.com/hpesc/public/docDisplay?docId=hpesbhf05190en_us&docLocale=en_US). |
| Supermicro | Fixed BIOS versions listed per model across Intel, AMD, and Ampere lines in its [BIOS advisory](htt...