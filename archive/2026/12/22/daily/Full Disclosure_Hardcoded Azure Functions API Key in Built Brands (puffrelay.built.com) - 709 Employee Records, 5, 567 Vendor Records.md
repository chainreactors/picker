---
title: Hardcoded Azure Functions API Key in Built Brands (puffrelay.built.com) - 709 Employee Records, 5, 567 Vendor Records
url: https://seclists.org/fulldisclosure/2026/Dec/78
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:29.828916
---

# Hardcoded Azure Functions API Key in Built Brands (puffrelay.built.com) - 709 Employee Records, 5, 567 Vendor Records

[![](/shared/images/nst-icons.svg#menu)](#menu)
![](/shared/images/nst-icons.svg#close)
[![Home page logo](/images/sitelogo.png)](/)

[Nmap.org](https://nmap.org/)
[Npcap.com](https://npcap.com/)
[Seclists.org](https://seclists.org/)
[Sectools.org](https://sectools.org)
[Insecure.org](https://insecure.org/)

![](/shared/images/nst-icons.svg#search)

[![fulldisclosure logo](/images/fulldisclosure-logo.png)](/fulldisclosure/)

## [Full Disclosure](/fulldisclosure/) mailing list archives

[![Previous](/images/left-icon-16x16.png)](77)
[By Date](date.html#78)
![Next](/images/right-icon-16x16.png)

[![Previous](/images/left-icon-16x16.png)](73)
[By Thread](index.html#78)
![Next](/images/right-icon-16x16.png)

![](/shared/images/nst-icons.svg#search)

# Hardcoded Azure Functions API Key in Built Brands (puffrelay.built.com) - 709 Employee Records, 5, 567 Vendor Records

---

*From*: Olivia via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Thu, 17 Dec 2026 16:42:16 -0500

---

```
Hardcoded Azure Functions API Key in Built Brands (puffrelay.built.com)
709 Employee Records, 5,567 Vendor Records

Vendor: Built Brands (built.com)
Product: Puff Relay purchase order system (puffrelay.built.com)
Vulnerability: Hardcoded Azure Functions API key in client-side JavaScript
Impact: Unauthenticated access to NetSuite ERP data (709 employee records,
5,567 vendor records with home addresses)
Discovered: December 3, 2026
Disclosed: December 4, 2026
Fixed: December 7-10, 2026
Vendor Response: None (four emails sent, no reply)

Summary:
Built Brands hardcoded an Azure Functions API key in the client-side
JavaScript of their Puff Relay purchase order system. The key authenticated
requests to a NetSuite RESTlet proxy without requiring a Microsoft sign-in.
With the key alone, an unauthenticated user could retrieve 709 employee
records (full names, work and personal email addresses, internal IDs) and
5,567 vendor records (company names, contact names, full mailing addresses
including home addresses).

This was discovered approximately 18 hours after Hershey announced a $2.8
billion acquisition of Built Brands through a subsidiary called Wonka
Merger Sub LLC.

The vulnerability was fixed between December 7-10, 2026, when the API key
was rotated and Puff Relay began requiring a sign-in token. As of December
17, 2026, Built Brands has not responded to any of the four disclosure
emails.

Full writeup with timeline and screenshots: https://nonnobis.io/built

Olivia
Non Nobis Cybersecurity
security () nonnobis io
https://nonnobis.io
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](77)
[By Date](date.html#78)
![Next](/images/right-icon-16x16.png)

[![Previous](/images/left-icon-16x16.png)](73)
[By Thread](index.html#78)
![Next](/images/right-icon-16x16.png)

### Current thread:

* **Hardcoded Azure Functions API Key in Built Brands (puffrelay.built.com) - 709 Employee Records, 5, 567 Vendor Records** *Olivia via Fulldisclosure (Dec 21)*

![](/shared/images/nst-icons.svg#search)

## [Nmap Security Scanner](https://nmap.org/)

* [Ref Guide](https://nmap.org/book/man.html)* [Install Guide](https://nmap.org/book/install.html)* [Docs](https://nmap.org/docs.html)* [Download](https://nmap.org/download.html)* [Nmap OEM](https://nmap.org/oem/)

## [Npcap packet capture](https://npcap.com/)

* [User's Guide](https://npcap.com/guide/)* [API docs](https://npcap.com/guide/npcap-devguide.html#npcap-api)* [Download](https://npcap.com/#download)* [Npcap OEM](https://npcap.com/oem/)

## [Security Lists](https://seclists.org/)

* [Nmap Announce](https://seclists.org/nmap-announce/)* [Nmap Dev](https://seclists.org/nmap-dev/)* [Full Disclosure](https://seclists.org/fulldisclosure/)* [Open Source Security](https://seclists.org/oss-sec/)* [BreachExchange](https://seclists.org/dataloss/)

## [Security Tools](https://sectools.org)

* [Vuln scanners](https://sectools.org/tag/vuln-scanners/)* [Password audit](https://sectools.org/tag/pass-audit/)* [Web scanners](https://sectools.org/tag/web-scanners/)* [Wireless](https://sectools.org/tag/wireless/)* [Exploitation](https://sectools.org/tag/sploits/)

## [About](https://insecure.org/)

* [About/Contact](https://insecure.org/fyodor/)* [Privacy](https://insecure.org/privacy.html)* [Advertising](https://insecure.org/advertising.html)* [Nmap Public Source License](https://nmap.org/npsl/)

[![](/shared/images/nst-icons.svg#twitter)](https://twitter.com/nmap "Visit us on Twitter")
[![](/shared/images/nst-icons.svg#facebook)](https://facebook.com/nmap "Visit us on Facebook")
[![](/shared/images/nst-icons.svg#github)](https://github.com/nmap/ "Visit us on Github")
[![](/shared/images/nst-icons.svg#reddit)](https://reddit.com/r/nmap/ "Discuss Nmap on Reddit")