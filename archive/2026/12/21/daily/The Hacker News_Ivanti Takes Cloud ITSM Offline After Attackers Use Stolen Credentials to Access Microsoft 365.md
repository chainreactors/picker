---
title: Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365
url: https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html
source: The Hacker News
date: 2026-12-21
fetch_date: 2026-12-22T08:10:17.372505
---

# Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365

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

# [Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html)

**Swati Khandelwal**Dec 21, 2026Incident Response / Enterprise Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjPD4tmTaKxjqo0k9Bs1qsvnZ3KwNogv_NjET0N-ArjmlHTxExFoPkqa8SuZMdD1foI0TMaaZMBPxdlrRHRKB8p7Dl0SJNmVR-TLz3ZM4evfg7eSM2_-Kdu-GmtN1MXoDP8Hua4c1TBFsv6EjRz5F1Xw1UfYNf1T1tvdLzpxnG99nxqPYyc-iNCiGg_rII/s1700-nu-rw-lo-l85-e365/ivanti-down.jpg)

**Ivanti** has suspended its cloud-hosted IT Service Management (ITSM) service after attackers accessed a database of credentials that customers shared with the platform, the company said in a customer advisory.

Credentials harvested in the attack have been used against a limited number of customer environments, it said, and Nomios UK, a security firm and partner of the company, saw them used in sign-ins to customers' Microsoft 365.

The company announced the suspension on its cloud status page at 03:22 UTC yesterday. "To contain a security incident, Ivanti has proactively suspended ITSM service," the notice reads, and near-hourly updates through 18:05 UTC yesterday repeated it.

There is no restoration estimate: the advisory says the company does not want to give customers "a date we cannot stand behind."

The credentials belong to integrations, the connections that tie the hosted service desk into a customer's own systems, such as email and directories. An integration signs in as an application with its own secret, so whoever holds a valid secret can authenticate without any user's password or multi-factor prompt.

Nomios said in its [SOC advisory](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/) that its monitoring detected misuse starting at about 01:38 UTC on Sunday: failed and successful sign-ins using application credentials against Microsoft Entra applications linked to Ivanti ITSM integrations.

Where the sign-ins succeeded, Microsoft Graph requests followed, asking for directory information and other resources that the integrations could access. The access went no further than the permissions each application already held.

The company says it is aware of only a handful of customers whose data may have been affected and that it has contacted them directly. It is not aware of any other customer data being affected, and whether any data was actually taken has not been established.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The suspension capped four days of trouble. Ivanti's [disruption timeline](https://status.ivanticloud.com/incidents/25bwc1m88sl6) opened with a global VPN outage on Friday, and at 22:19 UTC that night the company cut access to all environments in its WAZ region, saying it did so "to protect our customer environments." The advisory says the company itself stopped VPN and two other services during containment.

On Saturday, it locked environments globally, then reported a fix in production and said it believed the suspicious activity was limited to WAZ at that point. The advisory now dates the first suspicious activity to last Thursday and says it reached other environments on Sunday.

Early yesterday, four minutes after the suspension was announced, the earlier status threads were marked resolved and folded into the new [incident notice](https://status.ivanticloud.com/incidents/7s1snlgcr914).

The resolved labels mean the threads were merged, not that service is back, and switching to disaster recovery infrastructure was not an option because of the nature of the attack, the advisory says.

### What Ivanti Customers Should Do Now

The advisory and the Nomios guidance set the same priorities:

1. List every integration and credential shared with the hosted service, starting with email and identity systems.
2. Rotate those application secrets, API keys and service-account credentials, and confirm the old ones no longer work.
3. Hunt for unusual application sign-ins and Microsoft Graph activity from December 17, last Thursday, onward, especially around apps holding Mail.ReadWrite, Mail.Send, User.Read.All or Directory.Read.All.
4. Cut each application's permissions to what it needs, and preserve sign-in and audit logs for the investigation.

According to the advisory, the suspicious sign-ins initially came from Hong Kong, China and Singapore and may shift to other regions. Customers can geofence those regions, and Tencent-based IP addresses can be blocked outright, because those will never be valid calls from the company's products.

The advisory lists 23 suspected malicious IP addresses, last updated at 10:15 a.m. Mountain Time yesterday and reproduced defanged below. An address match alone does not confirm a compromise, Nomios cautions, and it says it found more suspicious infrastructure that it is sharing through private channels.

* **IP**: `43[.]129[.]162[.]44`
* **IP**: `43[.]132[.]115[.]221`
* **IP**: `43[.]132[.]131[.]52`
* **IP**: `43[.]132[.]192[.]10`
* **IP**: `43[.]132[.]193[.]105`
* **IP**: `43[.]132[.]198[.]185`
* **IP**: `43[.]135[.]15[.]21`
* **IP**: `43[.]135[.]19[.]148`
* **IP**: `43[.]135[.]41[.]35`
* **IP**: `43[.]135[.]87[.]132`
* **IP**: `43[.]154[.]207[.]124`
* **IP**: `43[.]159[.]193[.]195`
* **IP**: `43[.]162[.]132[.]81`
* **IP**: `43[.]162[.]133[.]89`
* **IP**: `43[.]162[.]217[.]241`
* **IP**: `101[.]32[.]72[.]225`
* **IP**: `101[.]32[.]76[.]2`
* **IP**: `101[.]32[.]202[.]214`
* **IP**: `101[.]32[.]207[.]229`
* **IP**: `119[.]28[.]10[.]96`
* **IP**: `124[.]156[.]107[.]54`
* **IP**: `129[.]226[.]67[.]248`
* **IP**: `150[.]109[.]104[.]46`

The full [customer advisory](https://forums.ivanti.com/s/article/Ivanti-IT-Service-Management-Security-Incident) carries the company's rotation list, 30 credential types across mail, directory, business and infrastructure connectors, and is being updated as the in...