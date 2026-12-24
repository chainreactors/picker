---
title: Redis Confirms Stolen Credentials Were Used to Gain Unauthorized Access After Breach
url: https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html
source: The Hacker News
date: 2026-12-23
fetch_date: 2026-12-24T08:05:44.359869
---

# Redis Confirms Stolen Credentials Were Used to Gain Unauthorized Access After Breach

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

# [Redis Confirms Stolen Credentials Were Used to Gain Unauthorized Access After Breach](https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html)

**Swati Khandelwal**Dec 23, 2026Cloud Security / Data Breach

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhwu9JBtJ4Zy24fZbnYtgzJjOPoUXvEjB72KAFKGaYOm2EtXFyxYXH2QJ39-_4wSjsFICl7NrRAJz0oXR8qBYc233EeXTOZmXL_lSxMEEl45LBqfCMMgcjXtX49OpUekrjff-_CNsD7Zq9gGhU2GdszlCVwSWYr-OwXlE9vRYDxRtBDU-P1mUsWbnLPpOQ/s1700-nu-rw-lo-l85-e365/redis-hack.jpg)

Credentials exposed in last week's breach of Redis's development systems have been used to gain unauthorized access, the company said yesterday.

It has restricted the access it found, is still seeing attempts to use the exposed credentials, and has identified no additional affected customers.

Which systems the credentials unlocked, when the access began, and who was behind it remain undisclosed. The company has found no evidence that its published software was modified, and has not confirmed any additional exposure of customer database contents beyond the backups disclosed last week.

The company said it "identified and restricted access obtained using some of those credentials." It is verifying that the affected credentials and sessions can no longer be used.

On Monday, the company detected and blocked automated password-guessing attempts against Redis Cloud sign-in, according to the [incident update](https://redis.io/blog/security-incident-redis-development-systems-122026/). Its investigation so far has found no evidence that a customer account was accessed through those attempts, and it did not link them to the intruder who breached its development systems.

The [December breach](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html) began on December 13, when an attacker accessed a service the company uses to manage software test results and read stored credentials with a compromised access key.

The next day, the attacker used compromised GitHub tokens to plant malicious workflows in the company's repositories. The ones in internal repositories ran and exposed a limited number of credentials.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The attacker also retrieved 8.4 MB of backup data from 26 entry-level customer databases bought through third-party services. The owners of all affected databases have been contacted. The company found no access to the systems that run customer databases, and no production database was affected.

Redis completed its review of its software releases last week: the attacker did not modify, replace, or publish any of its software.

Its current guidance:

* If you install Redis Open Source from packages.redis.io, remove the old signing key and configure the replacement before your next install or update, following the [APT instructions](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/apt/) or [RPM instructions](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/rpm/).
* For Redis Cloud accounts, enable multi-factor authentication or single sign-on (see the [MFA instructions](https://redis.io/docs/latest/operate/rc/security/access-control/multi-factor-authentication/)) and use a password that is not used anywhere else.
* You do not need to roll back, pin, or reinstall any Redis software because of the breach. Earlier advice to pin to versions released before December 14 no longer applies.

The investigation is continuing, and the company said it will contact affected customers directly and update its advisory if it confirms any additional customer impact.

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

[Cloud security](https://thehackernews.com/search/label/Cloud%20security), [Credential Theft](https://thehackernews.com/search/label/Credential%20Theft), [data breach](https://thehackernews.com/search/label/data%20breach), [database security](https://thehackernews.com/search/label/database%20security), [Identity and Access Management](https://thehackernews.com/search/label/Identity%20and%20Access%20Management), [Software Supply Chain Security](https://thehackernews.com/search/label/Software%20Supply%20Chain%20Security)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP](https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers](https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Exploit Eight Mitel MiCollab and MiVoice Flaws, Including Critical RCE Bugs](https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html)

[![The Hacker News](data:image/svg+xml;base64...)

Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)

[![The Hacker News](data:image/svg+xml;bas...