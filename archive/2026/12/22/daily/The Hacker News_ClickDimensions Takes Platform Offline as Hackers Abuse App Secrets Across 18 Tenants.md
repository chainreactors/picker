---
title: ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across 18 Tenants
url: https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html
source: The Hacker News
date: 2026-12-22
fetch_date: 2026-12-23T08:03:27.722342
---

# ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across 18 Tenants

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

# [ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across 18 Tenants](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html)

**Ravie Lakshmanan**Dec 22, 2026Cyber Attack / Enterprise Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgVToHsiF5fqHzUwWqm9qkXI7-5BjpvM8g0Bk1DUHMULhE2s3aXz2ndr0aGc71BuJRKn1mgWqOyasT0le3wG47iOdgDwccCC9Iiq8KX6eklJIRr83IGY2Fe76Ms0d_Y8nTYnq5kOIZPvj5K0qdlzJW8iNKiD4Fzn6h8HeBHPYmaTo5UnuDwHsFhyphenhyphenr0dQD-I/s1700-nu-rw-lo-l85-e365/click-down.jpg)

Marketing automation platform Click (formerly ClickDimensions) has taken its service offline amid reports of "unauthorized abuse" of customer application secrets.

"As a precautionary measure, we have temporarily taken our platform offline while our technical teams investigate and assess unusual activity," Click [said](https://status.clickdimensions.com/) in an alert.

"We are treating this matter as a high priority and are working to restore services as soon as it is safe and appropriate to do so."

Out of an abundance of caution, the company is asking customers to perform the following actions -

* **Online customers:** Remove the client secret (password) associated with the Click application registration in Microsoft Entra ID. Do not create or enter a replacement secret into Click until further notice.
* **On-premises customers:** Change the service account password associated with the Click application.

The development comes as Huntress [said](https://x.com/HuntressLabs/status/2135095973110235579) it observed a threat actor engaging in a "pattern of unauthorized abuse of ClickDimensions customer application secrets" across multiple organizations.

The managed security provider said it detected this unauthorized abuse across 18 Microsoft 365 or Google Workspace tenants monitored by it.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"Apps use these secrets to prove their identity to Microsoft Entra ID; therefore, if attackers obtain a secret they can authenticate as the Service Principal and get tokens with whatever permissions the app has been granted," Huntress added.

Across the impacted tenants, it observed the secret being used to obtain tokens for Dataverse, Azure Resource Manager, and Microsoft Graph. In one of the tenants, the attacker has also been found to take over the app owner's password-only identity and add six new secrets across three apps.

Huntress has since revoked the secrets on behalf of those affected customers where the activity has been detected. The following indicators have been [identified](https://www.reddit.com/r/msp/comments/1yqg1fr/clickdimensions_secret_abuse_across_multiple/) as associated with the secret abuse -

* IP addresses
  + 38.179.74[.]0/24
  + 149.126.93[.]0/24
  + 154.64.155[.]0/24
* User-Agent strings
  + Python-urllib/3.12
  + python-requests/2.34.2

"If you're impacted, review the affected app's sign-in activity for unrecognized accounts, permissions, or secrets; and make sure to secure the app owner account and review its access (including MFA)," Huntress said.

### Update

"As a precautionary measure, we have temporarily taken our platform offline while our technical teams investigate and assess unusual activity," Click said. "We are also attempting to remove access permissions from the service user that Click uses to access your CRM."

Click noted that customers will have to add permissions back to the service user once the service is restored.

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

[Cloud security](https://thehackernews.com/search/label/Cloud%20security), [Credential Security](https://thehackernews.com/search/label/Credential%20Security), [Cyber Attack](https://thehackernews.com/search/label/Cyber%20Attack), [enterprise security](https://thehackernews.com/search/label/enterprise%20security), [Identity Security](https://thehackernews.com/search/label/Identity%20Security), [SaaS Security](https://thehackernews.com/search/label/SaaS%20Security)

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

[![The Hacker News](data:im...