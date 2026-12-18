---
title: unixODBC 2.3.15pre Improper Memory Copy Length Validation in unixODBC Connection Pooling
url: https://seclists.org/fulldisclosure/2026/Dec/42
source: Full Disclosure
date: 2026-12-17
fetch_date: 2026-12-18T07:28:47.610334
---

# unixODBC 2.3.15pre Improper Memory Copy Length Validation in unixODBC Connection Pooling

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

[![Previous](/images/left-icon-16x16.png)](41)
[By Date](date.html#42)
[![Next](/images/right-icon-16x16.png)](43)

[![Previous](/images/left-icon-16x16.png)](41)
[By Thread](index.html#42)
[![Next](/images/right-icon-16x16.png)](43)

![](/shared/images/nst-icons.svg#search)

# unixODBC 2.3.15pre Improper Memory Copy Length Validation in unixODBC Connection Pooling

---

*From*: Ron E <ronaldjedgerson () gmail com>
*Date*: Tue, 15 Dec 2026 21:57:28 -0500

---

```
*Description*

The information system contains a memory-safety vulnerability within the
unixODBC connection-pooling implementation due to improper validation of
calculated memory-copy lengths.

During connection reuse, the *SQLDriverConnect() *function calculates a
copy length based on the output connection-string buffer's capacity. The
resulting value is not adequately validated before being supplied to
memcpy().
*Vulnerable Code Analysis*

*File:* DriverManager/SQLDriverConnect.c

The affected memory-copy operation is located at line 935. The
implementation derives the copy length from the output-buffer capacity
without adequately validating the result.

The subsequent string-termination operation also relies on the calculated
buffer index. Both operations require independent boundary validation to
prevent invalid memory access.
*Technical Evidence*
(pool lookup; len=SQL_NTS): DRIVER=Template;
OUTPUT: non-NULL 8-byte buffer; conn_str_out_max=0

ERROR: AddressSanitizer: negative-size-param: (size=-1)
    #0 0xaaaacf755bfc in __asan_memcpy
(/tmp/sqldriverconnect_probe+0xd5bfc) (BuildId:
a6163c439aceb391a913c1f5696fb66875188b2b)
    #1 0xffffac8774c4 in SQLDriverConnect
/src/unixODBC/DriverManager/SQLDriverConnect.c:935:21
*Root Cause*

Insufficient validation of output-buffer capacities and calculated
memory-copy lengths, resulting in an invalid size parameter being supplied
to memcpy().
*Impact*

   - Unexpected application termination.
   - Denial of service.
   - Out-of-bounds memory access.
   - Memory corruption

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

[![Previous](/images/left-icon-16x16.png)](41)
[By Date](date.html#42)
[![Next](/images/right-icon-16x16.png)](43)

[![Previous](/images/left-icon-16x16.png)](41)
[By Thread](index.html#42)
[![Next](/images/right-icon-16x16.png)](43)

### Current thread:

* **unixODBC 2.3.15pre Improper Memory Copy Length Validation in unixODBC Connection Pooling** *Ron E (Dec 16)*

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