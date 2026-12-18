---
title: ProcessWire CMS 3.0.259 Server-Side Request Forgery via Image Variation Import
url: https://seclists.org/fulldisclosure/2026/Dec/46
source: Full Disclosure
date: 2026-12-17
fetch_date: 2026-12-18T07:28:47.223768
---

# ProcessWire CMS 3.0.259 Server-Side Request Forgery via Image Variation Import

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

[![Previous](/images/left-icon-16x16.png)](45)
[By Date](date.html#46)
[![Next](/images/right-icon-16x16.png)](39)

[![Previous](/images/left-icon-16x16.png)](45)
[By Thread](index.html#46)
[![Next](/images/right-icon-16x16.png)](39)

![](/shared/images/nst-icons.svg#search)

# ProcessWire CMS 3.0.259 Server-Side Request Forgery via Image Variation Import

---

*From*: Ron E <ronaldjedgerson () gmail com>
*Date*: Tue, 15 Dec 2026 23:18:35 -0500

---

```
*Description*

ProcessWire CMS 3.0.259 contains a Server-Side Request Forgery (SSRF)
vulnerability in the page export/import functionality when processing image
variations. An authenticated attacker with access to the page import
functionality can supply an attacker-controlled URL for an image variation
within imported page data. During import, ProcessWire attempts to retrieve
the supplied URL from the server environment without sufficiently
restricting the destination.

This behavior allows an attacker to cause the ProcessWire server to
initiate HTTP requests to attacker-selected hosts, including resources
accessible from the application's local or internal network.

*Resources Affected*

Page import functionality:
/processwire/page/export-import/

Affected source/component:
wire/core/PagesExportImport.php

Impact
Successful exploitation allows an authenticated attacker with page-import
privileges to cause the ProcessWire server to initiate arbitrary outbound
HTTP requests.
Depending on the ProcessWire deployment and network configuration, the
vulnerability could potentially be used to:

   - Reach services accessible only from the ProcessWire server or
   container.
   - Interact with internal HTTP services that are not directly exposed
   externally.
   - Perform network reconnaissance from the server's network position.
   - Access loopback, private-network, or container-network resources when
   routing permits.
   - Interact with cloud metadata or infrastructure-management endpoints if
   such services are reachable and are not independently protected.
   - Cause requests to attacker-controlled infrastructure from the trusted
   server environment.

*Technical Details*

ProcessWire's page import functionality supports importing image
information and associated image variations.
A crafted import payload was configured with an attacker-controlled image
variation URL:

http://host.docker.internal:18080/ssrf-proof

*Local SSRF Proof*

During the commit stage, ProcessWire reported:

Error downloading file (image variation):
http://host.docker.internal:18080/ssrf-proof

File could not be downloaded
(http://host.docker.internal:18080/ssrf-proof)
no data received (tried: curl, fopen, socket)

Although ProcessWire did not receive usable response data, the HTTP
listener recorded multiple requests originating from the server-side
download operation:

GET /ssrf-proof HTTP/1.1
Host: host.docker.internal:18080
Accept: */*

Additional connection attempts were observed:

GET /ssrf-proof HTTP/1.1
Host: host.docker.internal:18080
Connection: close

This demonstrates that ProcessWire attempted to resolve and access the
attacker-controlled URL from the server environment.

*External Callback Verification*

The behavior was independently tested using an external callback URL:

http://c8l4zvcjt2xps8vacz3n7dcgw72yqpee.oastify.com/ssrf-proof

The URL was supplied as the image variation source in the import payload.

After committing the page import, ProcessWire returned:

pwzip2_images (variation):
Added 1 file via HTTP download:
ssrf-proof-variation.png

Ron Edgerson
Vulnerability Researcher & Exploit Developer

CVE Research | Binary Exploitation | Application & Systems Security
Responsible Disclosure • Proof-of-Concept Development

🌐 https://github.com/ob1sec
🔗 https://www.linkedin.com/in/ronedgerson1
<https://linkedin.com/in/yourhandle>
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](45)
[By Date](date.html#46)
[![Next](/images/right-icon-16x16.png)](39)

[![Previous](/images/left-icon-16x16.png)](45)
[By Thread](index.html#46)
[![Next](/images/right-icon-16x16.png)](39)

### Current thread:

* **ProcessWire CMS 3.0.259 Server-Side Request Forgery via Image Variation Import** *Ron E (Dec 16)*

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