---
title: ProcessWire CMS 3.0.259 Arbitrary Local File Read via Page	Export/Import
url: https://seclists.org/fulldisclosure/2026/Dec/45
source: Full Disclosure
date: 2026-12-17
fetch_date: 2026-12-18T07:28:47.319465
---

# ProcessWire CMS 3.0.259 Arbitrary Local File Read via Page	Export/Import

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

[![Previous](/images/left-icon-16x16.png)](44)
[By Date](date.html#45)
[![Next](/images/right-icon-16x16.png)](46)

[![Previous](/images/left-icon-16x16.png)](44)
[By Thread](index.html#45)
[![Next](/images/right-icon-16x16.png)](46)

![](/shared/images/nst-icons.svg#search)

# ProcessWire CMS 3.0.259 Arbitrary Local File Read via Page Export/Import

---

*From*: Ron E <ronaldjedgerson () gmail com>
*Date*: Tue, 15 Dec 2026 23:12:42 -0500

---

```
*Description*

ProcessWire CMS 3.0.259 contains an arbitrary local file read vulnerability
in the page export/import functionality implemented by
PagesExportImport.php.

During processing of an imported page archive, file information originating
from the import data can be used to construct a filesystem path that is
subsequently supplied to ProcessWire's page-file handling functionality.

*Resources Affected*
/processwire/page/export-import/

*Affected source:*
wire/core/PagesExportImport.php

*Impact*
Successful exploitation allows an attacker with sufficient access to the
affected import functionality to disclose files readable by the web-server
process.

Depending on the application's deployment and filesystem permissions,
potentially exposed information may include:

   - Application configuration files
   - Database connection information
   - API credentials and tokens
   - Source code
   - Environment-specific configuration
   - Internal filesystem information
   - Other files readable by the PHP/web-server account

*Technical Details*
The vulnerable page-import workflow processes file information supplied
through an imported ProcessWire archive.

A crafted archive was submitted to:

POST /processwire/page/export-import/
Content-Type: multipart/form-data

import_zip=@pw-rootproof-poc.zip
submit_import=Continue

The test archive caused a local operating-system file to be copied into the
application's assets directory.

The resulting resource was accessible at:

/site/assets/files/101roof-20260921.txt

Request:
GET /site/assets/files/101roof-20260921.txt HTTP/1.1
Host: 127.0.0.1:8081

Response:
HTTP/1.1 200 OK
Content-Type: text/plain; charset=UTF-8
Content-Length: 839

root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin

*Root Cause*

The vulnerability results from insufficient validation of filesystem paths
derived from page-import metadata before they are passed into the page-file
import/copy workflow. Import-controlled path components should not be
permitted to resolve outside the temporary extraction or import directory.

Validation based solely on string concatenation or filename filtering is
insufficient because traversal sequences and path normalization behavior
can cause the final filesystem path to reference an unintended local
resource.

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

[![Previous](/images/left-icon-16x16.png)](44)
[By Date](date.html#45)
[![Next](/images/right-icon-16x16.png)](46)

[![Previous](/images/left-icon-16x16.png)](44)
[By Thread](index.html#45)
[![Next](/images/right-icon-16x16.png)](46)

### Current thread:

* **ProcessWire CMS 3.0.259 Arbitrary Local File Read via Page Export/Import** *Ron E (Dec 16)*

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