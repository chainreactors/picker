---
title: Cloud Infra Provider Latitude Shuts Down VMs, Urges Credential Rotation After Security Incident
url: https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html
source: The Hacker News
date: 2026-12-08
fetch_date: 2026-12-09T13:51:21.484176
---

# Cloud Infra Provider Latitude Shuts Down VMs, Urges Credential Rotation After Security Incident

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

# [Cloud Infra Provider Latitude Shuts Down VMs, Urges Credential Rotation After Security Incident](https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html)

**Swati Khandelwal**Dec 08, 2026Cloud Security / Cloud Computing

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhxIb2rwtgJNTrplQp0QaLptCob1Vk8MERRKChZ-yHa2G38BwxWAZL26aJE1BJM1zhyphenhyphenTxDIA0WszCk9RvCpFBQgXiEhDYUVcNYruohulCiQzk8WSnE3FOF4X8_jhCaPAVz7nx2GvcoJPmLqRyy9nTRfwHU94a5ypRbpeqvKojB4Wugk1G-zTrRFqXul43I/s1700-nu-rw-lo-l85-e365/latitude.jpg)

Cloud infrastructure provider **Latitude.sh** has suspended customer access to its virtual machines and taken its management services offline while it investigates a security incident.

The company has told every customer to change root passwords, check SSH keys, rotate stored secrets and watch for suspicious activity as a precaution.

Its Australian parent company, Megaport, halted trading in its shares on the Australian Securities Exchange on Tuesday, pending an announcement on a security incident.

The precautions came in a status update early on Tuesday, which said virtual machine access remained suspended and asked customers to act immediately:

* Change the root password
* Review SSH keys for unexpected entries
* Rotate secrets kept on servers
* Monitor for suspicious activity on accounts and servers

As of its most recent update, posted at 10:17 UTC on Tuesday, the company had not said what caused the incident, whether any customer systems or accounts were compromised, or when virtual machine access would be restored. It is posting [incident updates](https://status.latitude.sh/) to its status page.

The restrictions began on Monday, when the company took its management API offline, saying its team was working on an issue affecting the platform. The dashboard, CLI and Terraform provider also became unavailable, and customers could not request new deployments, reinstalls or power actions.

Virtual machines were switched off later on Monday, and access to them was suspended until further notice. Dedicated physical servers that were already running, which the company sells as bare metal, stayed online. "At this stage, active bare metal services are not affected and remain online," the company said.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

The parent's [trading-halt notice](https://announcements.asx.com.au/asxpdf/20261208/pdf/077lwvsgrhct7g.pdf), filed under ASX Listing Rule 17.1, seeks the halt "pending an announcement by Megaport in relation to a security incident" and does not name Latitude.sh. Reuters connected the halt to the incident at the subsidiary.

Shares fell as much as 15.6% to A$11.890, their lowest since mid-May, before trading was paused, according to the [Reuters report](https://www.reuters.com/world/asia-pacific/australias-megaport-halts-share-trading-after-security-incident-cloud-computing-2026-12-08/). Unless the announcement comes sooner, the halt will remain in effect until normal trading resumes on Thursday.

Application hosting provider Fly.io, which rents bare-metal servers from Latitude.sh, said it is checking those machines for indicators of compromise. "We have not confirmed any impact on Fly.io hosts or customer workloads," the hosting provider said in its [incident thread](https://community.fly.io/t/latitude-sh-security-incident/29289), adding that it does not yet have details on what happened or what was accessed.

The parent's November 2025 [acquisition announcement](https://www.megaport.com/media-releases/2025-11-11.pdf) put the company's business at more than 1,150 customers and over 7,700 servers in 20 key markets across 10 countries. Those are company figures from that time, not a count of customers or systems affected by this incident.

In the 10:17 UTC update, the company said it was working to restore virtual machine, API and control plane access, with forensic investigations continuing and an external cybersecurity firm brought in to assist.

It also said Megaport's core network runs on systems separate from the company's compute and management platforms and remains operational. Another update was promised within six hours.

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

[Cloud computing](https://thehackernews.com/search/label/Cloud%20computing), [Cloud security](https://thehackernews.com/search/label/Cloud%20security), [Credential Management](https://thehackernews.com/search/label/Credential%20Management), [Incident response](https://thehackernews.com/search/label/Incident%20response), [Infrastructure Security](https://thehackernews.com/search/label/Infrastructure%20Security), [Virtualization](https://thehackernews.com/search/label/Virtualization)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

How to Keep Your Security Picture Current When Attackers Move at AI Speed](https://thehackernews.com/2026/11/how-to-keep-your-security-picture.html)

[![The Hacker News](data:image/svg+xml;base64...)

Foundational Doesn't Mean Easy: The Security Questions Business Leaders Should Ask About AI](https://thehackernews.com/202...