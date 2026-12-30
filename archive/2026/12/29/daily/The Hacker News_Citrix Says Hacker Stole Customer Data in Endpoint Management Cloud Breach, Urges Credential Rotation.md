---
title: Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation
url: https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html
source: The Hacker News
date: 2026-12-29
fetch_date: 2026-12-30T08:53:24.048657
---

# Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation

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

# [Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach, Urges Credential Rotation](https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html)

**Swati Khandelwal**Dec 29, 2026Data Breach / Enterprise Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgjzItkgrQdMSEi8Js9QP3v69889qLWwy-3pTdSvsnZcwPSPsSzQs11EUaBsDT0v-Ogdx_nSbYSarPjNqQxf7ZyEA5usfZeiNCPaCKSMh_9M7Om4gc3Be8_R5wWJo2MON8lcyTHcJxW9fNxtUmoafNyXY6GjxSLvUiKQb1qYRuOQ6275M-TO5rkuCBlRko/s1700-nu-rw-lo-l85-e365/citrix-hacks.jpg)

An attacker broke into Citrix Endpoint Management (CEM), a cloud service that companies use to manage employee devices, and copied customer data last Thursday, Citrix said on Monday.

The theft affected some customers, but the advice is for all of them: rotate every credential configured through the service, even at organizations the company has not contacted.

The service stores secrets that reach far beyond it, including Active Directory and Microsoft Entra ID account passwords, Wi-Fi and VPN passwords pushed to devices through policies, and the certificates and tokens used for Apple device management.

The company is treating "every credential and key stored in the service for an affected customer" as exposed, encrypted values included.

In response, the company revoked the attacker's access, blocked their network addresses, isolated the affected servers for forensic analysis, rebuilt the service on new servers, patched the vulnerable component, and replaced the credentials, keys, and certificates it manages itself. The secrets customers configured themselves are a different matter: replacing those falls to the customers.

### What Cloud Customers Should Do

The company's [incident notice](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/) asks every cloud customer to do seven things:

* Rotate API keys and access tokens configured in the service, including Apple VPP and DEP tokens.
* Renew or replace certificates associated with the service, including the APNs certificate.
* Reset Active Directory and Microsoft Entra ID credentials set up through the service, including the LDAP bind service account password, which the service uses to read user data from the directory.
* Change passwords distributed through device policies, such as Wi-Fi and VPN passwords.
* Review devices enrolled through the service, and accounts set up through it, for unrecognized activity since December 24, 2026.
* Warn users to expect phishing that uses their names, email addresses, or mobile numbers.
* Check whether the stored data counts as personal data under applicable law, and whether that creates notification duties of your own.

One caution for Apple fleets: renew the APNs certificate with the same organization name and Apple ID, because a renewal under a different Apple ID means re-enrolling user devices, the [APNs documentation](https://docs.citrix.com/us/en/citrix-endpoint-management/authentication/apns.html) says.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The break-in started with **CVE-2026-90436**, a known flaw in Apache Axis 1.4, an outdated software component the hosted service was running. The attacker used it to take over one cloud server, then reached service credentials, customer databases, and backup data, the notice says.

Depending on the customer, the data can include user names, email addresses, and mobile numbers; device details, including location history; directory and gateway settings; and the credentials, tokens, certificates, and keys configured in the service.

The flaw had been public for weeks. The Apache Axis project said in its November 6 [disclosure notice](https://www.openwall.com/lists/oss-security/2026/11/06/12) that it does not plan a fixed release for the end-of-life 1.x line, and told users to migrate to another SOAP engine or patch their own builds. The bug makes Axis load a class named in an incoming request before a service's authentication checks run, which can let an attacker execute code on the server.

By mid-November, it was being used in real attacks. Rapid7 said in a [technical analysis](https://www.rapid7.com/blog/post/etr-rapid7-detected-exploitation-of-cve-2026-90436-against-atlassian-confluence-data-center-n-able-n-central-also-exploited/) that it observed exploitation against Atlassian Confluence Data Center on November 13, and that [attacks on N-central](https://thehackernews.com/2026/11/hackers-exploit-n-central-flaws-to.html) servers had been linked to the same flaw.

On November 18, the U.S. Cybersecurity and Infrastructure Security Agency (CISA), which scored the flaw 9.8 out of 10, added it to its Known Exploited Vulnerabilities catalog. The agency's [catalog listing](https://thehackernews.com/2026/11/cisa-warns-of-4-exploited-flaws-linked.html) gave federal civilian agencies until November 21 to act.

The intrusion at the hosted service came 36 days after that listing, and 48 days after the disclosure. Neither the notice nor the bulletin says when the service's exposure to the flaw was identified, or what protections were in place in the meantime.

### XenMobile Server Attacks and Hotfixes

The same flaw has also been used in attacks on the version of the product that customers run on their own servers. "Exploits of CVE-2026-90436 on unmitigated Citrix Endpoint Management - XenMobile Server instances have been observed," Cloud Software Group, Citrix's parent company, said in the [security bulletin](https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697472&articleTitle=Citrix_Security_Advisory_for_Impact_of_CVE_2026_90436_on_Citrix_Endpoint_Management_XenMobile_Server) it published on Monday. The bulletin rates the issue critical and urges affected customers to install the updated versions as soon as possible.

| Branch | Affected ...