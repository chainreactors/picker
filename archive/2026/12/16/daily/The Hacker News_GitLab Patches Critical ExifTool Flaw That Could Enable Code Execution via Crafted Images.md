---
title: GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images
url: https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html
source: The Hacker News
date: 2026-12-16
fetch_date: 2026-12-17T07:59:34.690951
---

# GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images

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

# [GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via Crafted Images](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html)

**Ravie Lakshmanan**Dec 16, 2026Vulnerability / DevSecOps

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjzeOmIGockMYA-ASHPzAp7CBaXuoNO6TAFkHaEL3s3mM99G-iSvdk_pcApOTpdmVo9177_kQRuXSGVJl6uIh9yG7Ni950KM9sMkVoOloxy0s-ECSx6F00baIi-GijQCt8Jrobl4i0OGb5nk4xdeUa1ZIkcwZFfbUgmPkPtrCcucN4ACpqXuwjAbmqDIh4E/s1700-nu-rw-lo-l85-e365/gitlab-exiftool.jpg)

GitLab has [released](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-4-released/) security updates for Community Edition (CE) and Enterprise Edition (EE) to address a critical flaw in the Image::ExifTool library that could be exploited to execute arbitrary Perl code.

The [vulnerability](https://www.openwall.com/lists/oss-security/2026/12/13/3), tracked as CVE-2026-151084, affects [Image::ExifTool](https://exiftool.org/ExifTool.html) versions from 13.20 before 13.68 for Perl.

"This release addresses the security issue CVE-2026-151084, a vulnerability in ExifTool versions from 13.20 before 13.68 that evaluates Perl code from a specially crafted JSON object in image metadata when copying tags," GitLab said in an advisory.

"The fix updates the version of ExifTool bundled with GitLab. This issue has been remediated on GitLab.com, and in GitLab CE/EE versions 19.6.4, 19.5.11, and 19.4.13. In GitLab, under certain conditions, this could have resulted in code execution."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The shortcoming affects the following versions of GitLab CE/EE -

* From 18.7.0 before 19.4.13
* From 19.5 before 19.5.11
* From 19.6 before 19.6.4

GitLab is urging users of all installations running a version affected by the issue to update to the latest version as soon as possible.

For those on self-compiled GitLab installations, GitLab noted that the fix for CVE-2026-151084 updates ExifTool and hardens the ExifTool arguments that GitLab uses. The official GitLab Linux packages and container images already include the patched ExifTool.

Customers on self-compiled installations are advised to upgrade GitLab and ensure their systems use [ExifTool 13.68 or later](https://metacpan.org/release/EXIFTOOL/Image-ExifTool-13.68/changes), which fixes CVE-2026-151084.

GitLab has also [published](https://gitlab.com/gitlab-security-oss/tldr/-/blob/main/Detections/platforms/GitLab/Vulnerability%20Detections/workhorse_exiftool_strip_perl_error.md) a threat detection to support customers with self-managed instances that monitors the "Workhorse log for an ExifTool run that failed with a Perl runtime error while Workhorse was removing metadata from an uploaded JPEG or TIFF image."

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

[Application Security](https://thehackernews.com/search/label/Application%20Security), [DevSecOps](https://thehackernews.com/search/label/DevSecOps), [Patch Management](https://thehackernews.com/search/label/Patch%20Management), [Software Security](https://thehackernews.com/search/label/Software%20Security), [Threat Detection](https://thehackernews.com/search/label/Threat%20Detection), [Vulnerability](https://thehackernews.com/search/label/Vulnerability)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html)

[![The Hacker News](data:image/svg+xml;base64...)

GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html)

[![The Hacker News](data:image/svg+xml;base64...)

GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)

[![The Hacker News](data:image/svg+xml;base64...)

Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass](https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html)

[![The Hacker News](data:image/svg+xml;base64...)

Microsoft Issues Emergency Patch for Another Actively Exploited IIS RCE Vulnerability](https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html)

[![The Hacker News](data:image/svg+xml;base64...)

Critical Fortinet Flaw Allowing Unauthenticated Code Execution Under Active Exploitation](https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html)

[![The Hacker News](data:image/svg+xml;base64...)

Palo Alto Networks Warns of Exploited PAN-OS SAML Flaw That Can Disrupt Firewalls](https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html)

[![The Hacker News](data:image/svg+xml;base64...)

ThreatsDay: NVIDIA Zero-Click ...