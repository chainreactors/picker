---
title: Public GCS Bucket Exposes 87, 874 Files at joinmostest.com (Wedding Planning Startup)
url: https://seclists.org/fulldisclosure/2026/Dec/39
source: Full Disclosure
date: 2026-12-17
fetch_date: 2026-12-18T07:28:47.133406
---

# Public GCS Bucket Exposes 87, 874 Files at joinmostest.com (Wedding Planning Startup)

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

[![Previous](/images/left-icon-16x16.png)](46)
[By Date](date.html#39)
![Next](/images/right-icon-16x16.png)

[![Previous](/images/left-icon-16x16.png)](46)
[By Thread](index.html#39)
![Next](/images/right-icon-16x16.png)

![](/shared/images/nst-icons.svg#search)

# Public GCS Bucket Exposes 87, 874 Files at joinmostest.com (Wedding Planning Startup)

---

*From*: Olivia via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Wed, 16 Dec 2026 16:31:49 -0500

---

```
A publicly accessible Google Cloud Storage bucket belonging to Mostest (
joinmostest.com), a wedding planning startup, was found to contain 87,874
files with no authentication required.

Exposed data included:
- Wedding contracts containing full names, addresses, phone numbers, and
signatures
- Government-issued identification documents
- Customer selfie videos submitted for identity verification
- Vendor payment details
- City event permits
- A guest list containing 221 names

The bucket was discovered during routine security research. Mostest was
notified and secured the bucket within a few days of disclosure.

Full writeup with timeline and screenshots:
https://nonnobis.io/mostest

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

[![Previous](/images/left-icon-16x16.png)](46)
[By Date](date.html#39)
![Next](/images/right-icon-16x16.png)

[![Previous](/images/left-icon-16x16.png)](46)
[By Thread](index.html#39)
![Next](/images/right-icon-16x16.png)

### Current thread:

* **Public GCS Bucket Exposes 87, 874 Files at joinmostest.com (Wedding Planning Startup)** *Olivia via Fulldisclosure (Dec 16)*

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