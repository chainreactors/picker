---
title: To Me, My PHP Admins! Get Ready for a Critical Security Release Coming December 17
url: https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html
source: The Hacker News
date: 2026-12-17
fetch_date: 2026-12-18T07:28:57.879766
---

# To Me, My PHP Admins! Get Ready for a Critical Security Release Coming December 17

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

# [To Me, My PHP Admins! Get Ready for a Critical Security Release Coming December 17](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html)

**Ravie Lakshmanan**Dec 17, 2026Vulnerability / Web Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhtsmXQ1QiSg8PN0mOHGkeKOT99NaZbVMYOOfHAkplGW89ERGBMYPwsc1GHVJR_tLjGemengEu5GT07M6YQ1sP1kC6aKrXclkZMzZgoYc41tZwMq769VLSkp8-R25NxjdiLIq7dXpb-6Y6q7RlWTTImnPP_F8Qdn_jBT_cf1N3-98Ufq7A9ZsX21bRbEgbz/s1700-nu-rw-lo-l85-e365/php-score.jpg)

The maintainer of the PHP programming language issued an advisory on Wednesday announcing an upcoming critical security release.

The security release, per the PHP Foundation, is scheduled for December 17, 2026, between 2:00 and 2:30 p.m. UTC.

**UPDATE:** [PHP patches 15 security flaws, including 5 critical RCEs — two of which have gone unfixed for over 20 years.](https://thehackernews.com/2026/11/php-fixes-7-critical-flaws-including.html)

"These releases are part of PHP's regular four-week release cycle and will address security vulnerabilities affecting all supported PHP versions," the maintainers [said](https://www.php.net/archive/2026.php#2026-12-16-1). "The highest severity is CRITICAL."

However, the foundation noted that the critical-rated issues require either non-default configuration or uncommon setups. Users are advised to prepare their environments to upgrade promptly once the releases become available.

The development comes nearly a month after the PHP Foundation [released](https://thehackernews.com/2026/11/php-warns-of-critical-security-flaws.html) security updates to address [multiple critical security flaws](https://thehackernews.com/2026/11/php-fixes-7-critical-flaws-including.html), including CVE-2026-115560 and CVE-2026-129289, that could be exploited to achieve remote code execution on affected deployments.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

"PHP's session upload progress feature lets an unauthenticated request write attacker bytes into the session store," Zest Security's Dvir Sasson [said](https://www.zestsecurity.io/resources/content/php2shell-the-third-one-cve-2026-115560) about CVE-2026-115560.

"When one part of a deployment writes sessions in the php\_binary or php\_serialize format and another part reads them in the default php format, a single | in a form field becomes an unserialize() of attacker data. With a stock gadget from Guzzle, that is remote code execution as the PHP worker."

CVE-2026-129289, according to security researcher Aviral Srivastava, is a decade-old PHP request smuggling flaw that allows an unauthenticated attacker to turn unread HTTP request data into an unauthorized FastCGI request and remote code execution.

"An attacker sends an HTTP request containing data that PHP doesn't completely consume," Srivastava [said](https://medium.com/%40aviral23/cve-2026-129289-how-i-found-a-critical-php-fpm-request-smuggling-rce-hidden-since-php-5-6-a62b4bee14b9). "Under certain conditions, when the backend connection is reused, PHP-FPM interprets the leftover bytes as an entirely new FastCGI request."

"That forged request can manipulate PHP configuration, bypass front-end routing restrictions, and execute attacker-controlled PHP code with the privileges of the PHP-FPM worker."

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

[Application Security](https://thehackernews.com/search/label/Application%20Security), [Open Source Security](https://thehackernews.com/search/label/Open%20Source%20Security), [Patch Management](https://thehackernews.com/search/label/Patch%20Management), [Vulnerability](https://thehackernews.com/search/label/Vulnerability), [Web Security](https://thehackernews.com/search/label/Web%20Security)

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

[![The Hacker News](data:image/svg+xml;b...