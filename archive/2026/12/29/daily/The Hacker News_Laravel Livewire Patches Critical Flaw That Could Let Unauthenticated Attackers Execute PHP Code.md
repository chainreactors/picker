---
title: Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code
url: https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html
source: The Hacker News
date: 2026-12-29
fetch_date: 2026-12-30T08:53:23.375153
---

# Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code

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

# [Laravel Livewire Patches Critical Flaw That Could Let Unauthenticated Attackers Execute PHP Code](https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html)

**Ravie Lakshmanan**Dec 29, 2026Vulnerability / Web Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgck5k4l7XFQjJ7HTdL4C9dAvyDRSfeH67PHrOR_TVBEs5LmxDJjxdeGqKXkZA0i1Ln5VYJxpfEyTJY7I_UmwerfCBqGjU5Aijh3-nLMkDtvpt4nLbeldm3JvuJKtLzE91WesYU3RVn_EXlmHZjEu3Ml0vf3q4ZJ4HKh7SjkwS22mMNDZQQN_tGxwfVWPa_/s1700-nu-rw-lo-l85-e365/php-code.jpg)

[Livewire](https://github.com/livewire/livewire), a full-stack framework for Laravel, has released patches for a critical security flaw that, if successfully exploited, could result in remote code execution.

The vulnerability, which does not have a CVE identifier, is tracked by the GitHub Security Advisories (GHSA) identifier **GHSA-cj62-77f8-5j8p**.

It has been described as a shortcoming arising from the [use of unvalidated external input](https://cwe.mitre.org/data/definitions/470.html) to dynamically load or invoke classes, methods, or code via reflection, which, in turn, can allow an attacker to execute code or modify critical system state.

"Livewire 4.3.2 through 4.4.13 allowed an unauthenticated attacker to get the server to sign crafted data that Livewire later trusted as type information during a component update, letting the attacker instantiate objects of arbitrary classes," Livewire [said](https://github.com/livewire/livewire/security/advisories/GHSA-cj62-77f8-5j8p) in an advisory.

"Using classes that ship with Laravel, this can expose the application's APP\_KEY and configuration, read database records, and execute arbitrary PHP code on the server."

An application is impacted if an attacker can reach any Livewire component that uses the [WithPagination trait](https://livewire.laravel.com/docs/4.x/pagination), including components behind open registration. The WithPagination trait enables pagination without full-page reloads in Laravel Livewire.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-support-gif1)

Livewire noted that no other special configuration is required, adding applications running in production mode are affected.

The flaw affects the following versions -

* >= 4.3.2
* < 4.4.14

It has been addressed in version 4.4.14 of the PHP package ("livewire/livewire"). Livewire has credited [@lukmanazri](https://github.com/lukmanazri) and [@vicevirus](https://github.com/vicevirus) with discovering and reporting the flaw.

There are no workarounds that address the vulnerability other than updating to the latest version. While Livewire makes no mention of the flaw being exploited in the wild, users who suspect they may have been targeted prior to the upgrade are recommended to rotate their APP\_KEY and other credentials stored in the configuration.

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

[Laravel](https://thehackernews.com/search/label/Laravel), [Patch Management](https://thehackernews.com/search/label/Patch%20Management), [PHP](https://thehackernews.com/search/label/PHP), [remote code execution](https://thehackernews.com/search/label/remote%20code%20execution), [Vulnerability](https://thehackernews.com/search/label/Vulnerability), [Web Application Security](https://thehackernews.com/search/label/Web%20Application%20Security)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP](https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers](https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Exploit Eight Mitel MiCollab and MiVoice Flaws, Including Critical RCE Bugs](https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html)

[![The Hacker News](data:image/svg+xml;base64...)

Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)

[![The Hacker News](data:image/svg+xml;base64...)

Apache Traffic Server Patches 39 Vulnerabilities, Including Two CVSS 3.1 Flaws Scoring 10.0](https://thehackernews.com/2026/12/apache-traffic-server-patches-39.html)

[![The Hacker News](data:image/svg+xml;base64...)

1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft](https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html)

[![The Hacker News](data:image/svg+xml;base64...)

Critical ServiceNow AI Platform Bug Exploited in Attacks Allows Unauthenticated Code Execution](https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html)

[![The Hacker News](data:image/svg+xml;base64...)

Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts](https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html)

[![The Hacker News](data:image/svg+xml;base64...)

Crit...