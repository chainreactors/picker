---
title: Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created
url: https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html
source: The Hacker News
date: 2026-12-23
fetch_date: 2026-12-24T08:05:45.051265
---

# Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created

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

# [Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created](https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html)

**Swati Khandelwal**Dec 23, 2026Cloud Security / Data Breach

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjVun_beq5IZAYU_P78Bku1Us-xrBv17HsAPif8v_BQN1rHLAUcpY-QJVrPYQv5zsHqbPN-bs0IDlSbyheKCHR1vdAHE3bQ-VpdMl6dIoynj-ozMPSsFGXw4J__l55GLTKtwRuFxbXnRukwSYm3OsJ8VeFcg0LN1sG1BYfzCAPXCNXTPkXLuGeu7eTBPZ0/s1700-nu-rw-lo-l85-e365/ivanti-ms.jpg)

Attackers who gained access to customers' Microsoft environments using credentials stolen from Ivanti's cloud service desk created their own secrets for other applications there and signed in with them, Microsoft said.

That means replacing the stolen credentials alone can leave the attackers a way back in.

The company matched key IDs recorded in later successful sign-ins to client secrets that the attackers had added, some of which were set to expire in December 2028. It has not reported any use of an added credential after a customer rotated or disabled its original Ivanti integration.

In some affected environments, where the compromised applications also had Azure access, the group tracked as **Storm-3429** retrieved storage account keys and administrator credentials for Azure Kubernetes Service clusters. Nothing in the report says those keys or cluster credentials were then used.

Monday's [service shutdown](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html) came after Ivanti found that a database storing credentials customers had supplied for integrations had been accessed.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Hundreds of customers have reported attempted use of the stolen credentials, and the vendor says the credentials were used on a limited number of customers' environments, without giving a number.

Its [incident status](https://status.ivanticloud.com/incidents/7s1snlgcr914) page still showed the ITSM and IT Asset Management cloud environments suspended as of 05:00 UTC today. A separate FedRAMP environment remains online, with no impact observed so far.

Microsoft said in the [investigation report](https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/) published yesterday that the attackers used the stolen credentials to obtain application tokens. With those tokens, they added client secrets and certificates to other applications and service principals in the same tenants between December 18 and 21.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEihfB9QQTAtMQ6I_3qsylneHjv8I_-blDQNHzZzHPJpGcI6RORW17odU-eHeyUfne5O9VOMPVSEhQSgN147fAalkPSYaDVA2KKglROf4fbW8ucJPtWamZ4-nonlILimY00roS52TnQerkCeBjYR0SFEKSjy1ewjoZu61Yjpnuhb_9LDc_YL1-iRYyNItWU/s1700-nu-rw-lo-l85-e365/ms-1.png)

Most attempts failed, and additions succeeded in multiple tenants. The added certificates were set to run until January 2027.

Its [earlier warning](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html) had told customers to look for credentials added to applications without authorization. The report ties the later sign-ins to those additions through the credentials' key IDs:

"The ServicePrincipalCredentialKeyId values in those sign-in records matched the key IDs of the newly added client secrets, which confirms that the actor set up, and used, access that doesn't depend on the original credentials," the report said.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgzmbB0rt3UiNqdEaT0Qa5Pf5XYzwfmdzErZLrc5uPHYtuaBYqUnCw4riaHVz7dkDM-FiMphfTKn28J899t8LWfCb3japbLH7hch7Ae3AxjwBGVpAhOOCNNXKuE9BFM_-A4gI_zoBzajr8BHLo5pPKdyvu9hyphenhyphenHU_Iw7TFYtV_a5KEjUuJJ2H2fRLGJlw3U/s1700-nu-rw-lo-l85-e365/ms-2.jpg)

In the cases it examined, the attackers also searched mailboxes via Microsoft Graph for terms such as password, secret, VPN, and API key, and then retrieved the full bodies of selected messages. Rotating application credentials does not protect secrets that have already been read from a mailbox.

The security company **Nomios** said in its [technical analysis](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-technical-analysis/) that it observed a shared mailbox search for credential terms and individual messages, followed by requests, all through read operations. It found no credentials, owners, or permissions added to applications in the environments it examined.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-breach-aid-gif3)

**Obsidian Security** recorded 4 successful sign-ins across 3 organizations in a burst that lasted about a minute last Sunday, and failed attempts at a fourth, according to its [sign-in analysis](https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants). When sign-ins resumed about 17 hours later, all 3 organizations had disabled the compromised application, and every attempt to sign in failed.

### What Affected Customers Should Do Now

The investigation window starts on December 17, the day the vendor first recorded activity.

* Preserve Entra ID sign-in and audit logs, Microsoft Graph activity records and mailbox audit events from December 17 now. Free-tier logs are kept for 7 days, so the first days' records can start dropping off as soon as tomorrow, and paid tiers keep 30 days ([retention periods](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention)).
* Review every application and service principal for secrets, certificates, owners or permissions added since December 17, and check sign-in logs for use of any credential you did not add.
* Replace the credentials that were supplied to the service at each...