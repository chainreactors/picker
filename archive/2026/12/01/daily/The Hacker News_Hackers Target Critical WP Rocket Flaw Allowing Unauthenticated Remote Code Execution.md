---
title: Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution
url: https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html
source: The Hacker News
date: 2026-12-01
fetch_date: 2026-12-02T23:31:54.011977
---

# Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution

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

# [Hackers Target Critical WP Rocket Flaw Allowing Unauthenticated Remote Code Execution](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html)

**Ravie Lakshmanan**Dec 01, 2026Web Security / Cyber Attack

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgQ8Gqcc-LJKQiuJzZ0y2tjBe9-S3iARnuDjopG63cfJniLMOvn0fBJiy9g4lkDvEhFXvTHHmrzIIM_jd6lfNV4Bo8pnD6o_TYPdrioKdsXxb1raPl36nwRbdWbliVmxsTjlCW-qF-hXcokJs0xv6BV2QdsgzXJ9Ep_jDVYPJ4mVn7Um1h48yu8kxz7qF0D/s1700-nu-rw-lo-l85-e365/wp-rocket.png)

Threat actors are actively exploiting a newly patched critical security flaw in the WP Rocket caching plugin for WordPress.

The vulnerability, tracked as **[CVE-2026-125812](https://www.cve.org/CVERecord?id=CVE-2026-125812)**, is rated 9.8 on the CVSS scoring system. It affects all versions of the plugin prior to version 3.24.2, which was [released](https://wp-rocket.me/changelog/) on November 19, 2026. According to [WP Rocket's website](https://wp-rocket.me/press/), the premium caching plugin is used by more than 5.5 million WordPress sites and over 386,000 customers worldwide.

CVE-2026-125812 "lets unauthenticated attackers write and execute PHP code on affected sites," Patchstack researcher Dave Jong [said](https://patchstack.com/articles/critical-wp-rocket-rce-cve-2026-125812-under-active-attack/) in a report published last week. "It affects WP Rocket versions before 3.24.2 on sites with either LazyLoad for CSS background images or Host Fonts Locally turned on."

At the heart of the problem lies a small script that the plugin runs in visitors' browsers to measure each page and report the results to a public AJAX endpoint and then optimize the page.

Because the plugin does not validate the reported URLs strictly enough, an attacker can send a crafted report to make the site download content from an attacker-controlled server and save it as a PHP file for subsequent execution.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"Two optimization features can be abused this way: CSS background lazy loading and local hosting of Google Fonts," Patchstack said. "Both are off by default, but both are common on performance-tuned sites."

According to the WordPress security company, the first exploitation attempt was recorded on November 25, 2026, at 3:27 p.m. UTC, with the activity directed against WP Rocket's measurement endpoint. Since then, the activity has escalated into large-scale, automated efforts, with tens of thousands of attempts blocked on November 26, 2026, alone.

The activity has originated from the following IP addresses -

* 103.235.74.71
* 157.245.122.230
* 152.89.170.194
* 180.232.236.101
* 103.235.74.72
* 201.79.120.217
* 112.78.154.32
* 167.71.75.155
* 43.163.8.253
* 51.79.199.209

Wordfence, in its own advisory, [said](https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-plugins/wp-rocket/wp-rocket-3242-unauthenticated-remote-code-execution) it has blocked 135 attacks targeting this vulnerability in the past 24 hours.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

Patchstack has also shared the following indicators of compromise -

* "rocket\_beacon" requests from clients that never loaded the page they report on.
* Outbound requests from the web server to unfamiliar hosts, "nip.io" domains, temporary "trycloudflare.com" tunnels, or other possibly compromised WordPress sites.
* Unexpected PHP files ("wp-media-\*.php") in the below directories -
  + wp-content/wp-rocket-config/
  + wp-content/uploads/
  + wp-content/

"The update stops new attacks, but it does not remove files an attacker already planted," Patchstack said. "If a site ran a vulnerable version without protection, check the directories above and review historical logs."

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

[Arbitrary File Write](https://thehackernews.com/search/label/Arbitrary%20File%20Write), [Cyber Attack](https://thehackernews.com/search/label/Cyber%20Attack), [remote code execution](https://thehackernews.com/search/label/remote%20code%20execution), [Vulnerability](https://thehackernews.com/search/label/Vulnerability), [Web Security](https://thehackernews.com/search/label/Web%20Security), [WordPress](https://thehackernews.com/search/label/WordPress)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

OpenAI and Cisco Unveil AI-Assisted Linux Security Tool to Block Exploits Before Patching](https://thehackernews.com/2026/11/openai-and-cisco-unveil-ai-assisted.html)

[![The Hacker News](data:image/svg+xml;base64...)

Google Researcher Shows How a Single Bit Change in .NET Files Bypassed Windows Code Integrity](https://thehackernews.com/2026/11/google-researcher-shows-how-single-bit.html)

[![The Hacker News](data:image/svg+xml;base64...)

VMware vCenter Hit by Another Critical 9.8-Rated Auth Bypass Flaw After Zero-Day Exploitation](https://thehackernews.com/2026/11/vmware-vcenter-hit-by-another-critical.html)

[![The Hacker News](data:image/svg+xml;base64...)

Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure B...