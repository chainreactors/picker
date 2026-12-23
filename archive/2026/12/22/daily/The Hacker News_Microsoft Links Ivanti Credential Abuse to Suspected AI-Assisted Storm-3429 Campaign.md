---
title: Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign
url: https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html
source: The Hacker News
date: 2026-12-22
fetch_date: 2026-12-23T08:03:27.643803
---

# Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign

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

# [Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)

**Ravie Lakshmanan**Dec 22, 2026Cloud Security / Threat Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi0MEfBnWNIrrsV-37K-tak5zNSqgFcjuZDkrhgMDNXdJOuPWqxh3RlvP9KiJPPzam5OK-jobUdFuISO8OUhQfRqG1oZavkslNFBU34AZrAhOWb2_ooyhRmas9GXGUCqR-QHrESris9iFI7FPEDv3659mwgKtz9IuShC1eoldxh7vL32Yrgno4HUWm45Dgc/s1700-nu-rw-lo-l85-e365/ivanti-hacks.jpg)

Microsoft on Monday [disclosed](https://x.com/MsftSecIntel/status/2135135786915807389) details of an artificial intelligence (AI)-assisted campaign that has targeted Ivanti's service principals and application integrations created under Entra ID tenants since December 19, 2026.

The campaign is being tracked by the tech giant under the moniker **Storm-3429**.

"The activity involved unauthorized access and use of application credentials used to access Microsoft Graph, conduct reconnaissance, search mailboxes, and establish persistent access," Microsoft said in an X post.

The development comes as Ivanti has [taken](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html) its cloud-hosted IT Service Management (ITSM) service offline in response to a [security incident](https://status.ivanticloud.com/incidents/7s1snlgcr914) involving suspicious login activity from Hong Kong, China, and Singapore. As part of its containment process, Ivanti has stopped VPN, BIDS, and Anonymous User service as a proactive measure.

"We are only aware of a handful of customers whose data may have been impacted, and we have been in contact with these customers," Ivanti [said](https://hub.ivanti.com/s/article/Ivanti-IT-Service-Management-Security-Incident?language=en_US).

The company has also corroborated Microsoft's assessment that the attack is automated using artificial intelligence (AI)-driven tooling, including [ARTEX](https://reliaquest.com/blog/inside-artex-what-defenders-need-to-know-about-agentic-offensive-frameworks/), adding there is no evidence of a zero-day vulnerability.

"What makes ARTEX significant is how quickly it can connect security gaps, such as exposed passwords, API keys, or misconfigured applications, to reach sensitive data or systems," ReliaQuest [noted](https://reliaquest.com/blog/inside-artex-what-defenders-need-to-know-about-agentic-offensive-frameworks/) last month, pointing out that "most users are opportunistic data-extortion groups, not ransomware groups."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"While a human operator still steers the tool, AI automates the heavy lifting. This gives threat actors the speed and scale to target more organizations at once, allowing them to focus on building new exploits or negotiating with the organizations they are extorting."

Ivanti is also recommending that customers immediately rotate credentials to reduce risk to their environment following reports that "credentials harvested during the attack have been used on a limited number of customers' environments."

These include the following -

* Microsoft Exchange ([OAuth](https://unit42.paloaltonetworks.com/future-of-oauth-threats/) client secrets, mailbox passwords)
* Gmail (Service-account private keys), IMAP / POP3 (incoming mailbox passwords)
* Microsoft Graph (Application client secrets used for email and calendar)
* Microsoft Teams / Workbot (Bot secrets, ITSM API keys, recipe credentials)
* SMTP (Outgoing mail-server passwords)
* ADFS / SAML (Certificate private keys, PFX passwords)
* Authentication principals (Account passwords, temporary authentication passwords)
* LDAP / Active Directory (Directory bind-account passwords)
* Microsoft Entra ID (Application client secrets, OAuth client secrets)
* OIDC / SSO (Identity-provider OAuth client secrets)
* Azure DevOps / Jira (Authentication tokens)
* GitHub (ITSM integration API keys)
* SAP (Integration passwords, service-account passwords, API keys)
* Salesforce (Account passwords, security tokens, ITSM API keys)
* DSM (ITSM API keys, client authentication keys, integration passwords)
* Ivanti Automation / EPM (Service-account passwords, API keys, client secrets)
* Ivanti Neurons / Bots / Patch (Application registration client secrets)
* Rapid7 InsightVM (API keys / credentials)
* CMDB / Database imports (Database passwords, connection-string credentials, connectors)
* FTP / SFTP (File-transfer account passwords)
* Agentic AI (Bot secrets, REST API keys)
* Custom AI / Translation (Third-party AI provider API keys)
* Custom integrations / Global constants (Stored passwords, API keys, tokens, and secrets)
* REST / SOAP / Webhooks (API keys, bearer tokens, service-account passwords)
* Workflow / Quick Actions (Embedded API keys, bearer tokens, authentication passwords)
* Remote Host / WinRM (Remote Windows account passwords)
* Voice / IPCM / VoIP (SIP passwords, trunk passwords, web-service passwords)
* Wi-Fi / MDI (Stored Wi-Fi passwords)
* Trusted Agent (Activation keys, SignalR API keys, LDAP passwords, signing private keys)

"If you need to sequence the work, start with Email & collaboration and Identity & access management," Ivanti said. "These categories are recommended as the first rotations, followed by the remaining categories in the order listed."

Microsoft said the use of an agentic offensive framework (AOF) to automate the activity underscores how threat actors can combine compromised application credentials with AI-enabled tooling to speed up reconnaissance and access to organizational resources without requiring interactive user sign-ins.

The Windows maker is urging organizations to carry out the following steps -

* Review service principal sign-ins for unusual activity, especially when originating from network ranges normally not used by Ivanti applications or from the IP addresses attributed to the activity....