---
title: Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials
url: https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html
source: The Hacker News
date: 2026-11-30
fetch_date: 2026-12-01T18:17:07.392335
---

# Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials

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

# [Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials](https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html)

**Swati Khandelwal**Nov 30, 2026Vulnerability / Privilege Escalation

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhoSmv1wVrvDjv-wA339pSP0_Z4HGtw1JngF5I6qBEC6NYUfAcPSpSDzFJBbKNGwOEZ5f119weBXHmo5gtdjetJm64uqyVs2iqY1dWZUaJxoN3tzQJ5OoY-kPNvG3mrBdRSD9TvcqzTZEnSf3cSehG6neViAmVnKG6pNzDNeygTowIJg0nfXfgIsfdHIDw/s1700-nu-rw-lo-l85-e365/rabbitmq.jpg)

A critical vulnerability in the **RabbitMQ** message broker allows anyone who can reach the management port to mint privileged access tokens without credentials on deployments that use the management plugin's OAuth2 login.

The maintainers disclosed the flaw late last week, and fixed releases 4.4.1 and 4.3.8 have been available since November 16.

The flaw is tracked as GHSA-cfvg-5q96-8mhm, with a CVE assignment pending. The project rates it as Critical (9.1 on the CVSS scale), and no attacks targeting it have been reported so far.

Only deployments that follow the documented OAuth2 setup for the management interface are affected, with both the management and OAuth2 plugins enabled and a client secret configured.

What a minted token can do depends on the identity provider, and full administrator access requires a provider that grants the broker's client administrator scopes.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The management plugin includes a proxy that forwards token requests from the login flow to the identity provider, as detailed in the project's [security advisory](https://github.com/rabbitmq/rabbitmq-server/security/advisories/GHSA-cfvg-5q96-8mhm).

In the affected versions, that proxy answers callers who never authenticated, adds the broker's stored client secret to requests that lack one, and passes the requested scope through unchanged.

An anonymous caller can therefore have the broker act as its own OAuth2 client and request a signed token with whatever scopes the provider grants.

The researcher credited as shanz0ng, who reported the flaw, demonstrated it on the official RabbitMQ 4.4.0 management Docker image: minting a token with no credentials, confirming it carried administrator rights, creating a persistent administrator account, and logging in over AMQP with the same token. A token accepted on AMQP reaches the broker's queues and messages across all virtual hosts, not just the management interface.

The fix, merged on October 22 in a [fix pull request](https://github.com/rabbitmq/rabbitmq-server/pull/17937), restricts the proxy to the authorization\_code and refresh\_token grant types the management login uses. The fixed release was shipped on November 16, 11 days before the advisory went public, per the project's [release information](https://www.rabbitmq.com/release-information).

There is no community fix for the 4.2 branch: 4.2.13 is available only through Broadcom, which sells commercial RabbitMQ support, and community support for 4.2 ended on July 31.

Operators who cannot upgrade yet have two interim options from the advisory: remove the management.oauth\_client\_secret setting, or place authentication in front of the management port. The [management plugin documentation](https://www.rabbitmq.com/docs/management) notes that some identity providers require that secret for login or token refresh, so removing it can break those flows.

Patching narrows what the proxy relays but does not undo earlier abuse: an administrator account created through the flaw is not removed by the update. The advisory does not explain how operators can determine whether tokens have already been minted against their broker.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/threat-protection-d)

The flaw is one of seven RabbitMQ server advisories published the same day, listed in the project's [security advisory index](https://www.rabbitmq.com/security). The others include a high-severity cross-site request forgery in the management API, two rated medium, and three rated low, and upgrading to the November 16 release covers them all.

The vulnerable proxy is a recent addition: it arrived in the 4.3.3 release in July to fix OAuth2 logins failing in Safari, per its [release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.3.3), and the affected 4.3 and 4.2 ranges begin with releases from that month. Two [earlier OAuth flaws](https://thehackernews.com/2026/07/rabbitmq-flaws-could-leak-oauth-secrets.html) in RabbitMQ, disclosed in July, included one that let unauthenticated callers read the same client secret and exchange it for an administrator token.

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

[Access Control](https://thehackernews.com/search/label/Access%20Control), [Authentication](https://thehackernews.com/search/label/Authentication), [Authentication bypass](https://thehackernews.com/search/label/Authentication%20bypass), [OAuth](https://thehackernews.com/search/label/OAuth), [privilege escalation](https://thehackernews.com/search/label/privilege%20escalation), [Vu...