---
title: unixODBC 2.3.15pre Stack-Based Buffer Overflow in unixODBC	FILEDSN Processing
url: https://seclists.org/fulldisclosure/2026/Dec/36
source: Full Disclosure
date: 2026-12-17
fetch_date: 2026-12-18T07:28:48.084675
---

# unixODBC 2.3.15pre Stack-Based Buffer Overflow in unixODBC	FILEDSN Processing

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

[![Previous](/images/left-icon-16x16.png)](35)
[By Date](date.html#36)
[![Next](/images/right-icon-16x16.png)](37)

[![Previous](/images/left-icon-16x16.png)](35)
[By Thread](index.html#36)
[![Next](/images/right-icon-16x16.png)](37)

![](/shared/images/nst-icons.svg#search)

# unixODBC 2.3.15pre Stack-Based Buffer Overflow in unixODBC FILEDSN Processing

---

*From*: Ron E <ronaldjedgerson () gmail com>
*Date*: Tue, 15 Dec 2026 16:13:02 -0500

---

```
*Description*

The information system contains a stack-based buffer overflow vulnerability
within the unixODBC Driver Manager due to insufficient bounds checking
during FILEDSN connection-string processing.

The *SQLDriverConnect()* function performs an unbounded string-copy
operation into a fixed-size stack buffer without validating the length of
the source data against the destination buffer's capacity.
*Vulnerable Code Snippet*

*File:* DriverManager/SQLDriverConnect.c

The affected implementation declares a fixed-size stack buffer and
subsequently populates it using an unbounded string-copy
operation. The system does not adequately validate the connection-string
length against the destination buffer's capacity before copying.

The relevant operations from the supplied source are:

SQLCHAR local_conn_str_in[ 2048 ];

strcpy((char*)local_conn_str_in, (char*)conn_str_in );
conn_str_in = local_conn_str_in;

*Technical Evidence*

Dynamic testing confirmed an out-of-bounds stack write originating from the
connection-string copy operation.

FILEDSN=/tmp/repro.dsn;LONG=" + "A" * 2300

ERROR: AddressSanitizer: stack-buffer-overflow on address 0xffffa4811e10 at
pc 0xaaaae472f6bc bp 0xfffff1918d90 sp 0xfffff1918580
WRITE of size 2329 at 0xffffa4811e10 thread T0
    #0 0xaaaae472f6b8 in strcpy (/tmp/filedsn_probe+0xbf6b8) (BuildId:
5fbf3abc8312b32fdce408258d2600d38a3bad76)
    #1 0xffffa6458174 in SQLDriverConnect
/src/unixODBC/DriverManager/SQLDriverConnect.c:1084:17
    #2 0xaaaae478453c in main /tmp/filedsn_probe.c:23:11
    #3 0xffffa61284c0  (/lib/aarch64-linux-gnu/libc.so.6+0x284c0) (BuildId:
bdc1d7ba27eca48615c2a0dd25de151c9cdd1ef0)
    #4 0xffffa6128594 in __libc_start_main
(/lib/aarch64-linux-gnu/libc.so.6+0x28594) (BuildId:
bdc1d7ba27eca48615c2a0dd25de151c9cdd1ef0)
    #5 0xaaaae46a4f6c in _start (/tmp/filedsn_probe+0x34f6c) (BuildId:
5fbf3abc8312b32fdce408258d2600d38a3bad76)

--snip--
*Root Cause*

Use of an unbounded string-copy operation without validating the
destination buffer's capacity.
*Security Impact*

   - Stack memory corruption.
   - Unexpected application termination.
   - Denial of service.
   - Compromise of process integrity.
   - Arbitrary Code Execution.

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

[![Previous](/images/left-icon-16x16.png)](35)
[By Date](date.html#36)
[![Next](/images/right-icon-16x16.png)](37)

[![Previous](/images/left-icon-16x16.png)](35)
[By Thread](index.html#36)
[![Next](/images/right-icon-16x16.png)](37)

### Current thread:

* **unixODBC 2.3.15pre Stack-Based Buffer Overflow in unixODBC FILEDSN Processing** *Ron E (Dec 16)*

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