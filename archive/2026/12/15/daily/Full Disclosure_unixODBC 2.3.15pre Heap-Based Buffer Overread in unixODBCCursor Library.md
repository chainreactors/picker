---
title: unixODBC 2.3.15pre Heap-Based Buffer Overread in unixODBC	Cursor Library
url: https://seclists.org/fulldisclosure/2026/Dec/34
source: Full Disclosure
date: 2026-12-15
fetch_date: 2026-12-16T13:05:43.832753
---

# unixODBC 2.3.15pre Heap-Based Buffer Overread in unixODBC	Cursor Library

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

[![Previous](/images/left-icon-16x16.png)](33)
[By Date](date.html#34)
![Next](/images/right-icon-16x16.png)

[![Previous](/images/left-icon-16x16.png)](33)
[By Thread](index.html#34)
![Next](/images/right-icon-16x16.png)

![](/shared/images/nst-icons.svg#search)

# unixODBC 2.3.15pre Heap-Based Buffer Overread in unixODBC Cursor Library

---

*From*: Ron E <ronaldjedgerson () gmail com>
*Date*: Tue, 15 Dec 2026 12:33:09 -0500

---

```
*Description*

The information system contains a heap-based buffer overread vulnerability
within the unixODBC Cursor Library due to improper handling of SQL NULL
values during row retrieval.

The *fetch_row()* function performs string-copy operations without
adequately validating the contents and termination of the source buffer.
When processing NULL database values, the function may read beyond the
allocated heap memory. The vulnerable code was also disclosed by my
colleague and fellow security researcher, Daniel Owens.

*Vulnerable Code Snippet*

*File:* cur/SQLExtendedFetch.c

The implementation does not adequately account for SQL NULL indicators
before accessing the associated data buffer. The affected string-copy
operation assumes the source contains valid, null-terminated data.

if ( buffer && cbuf->bound_ind )
{
    if ( cbuf->bound_type == SQL_C_CHAR )
    {
        strcpy( buffer, cbuf->local_buffer );
    }
    else
    {
        memcpy( buffer, cbuf->local_buffer, cbuf->bound_length );
    }
}

*Technical Evidence*The probe bound an 8-byte SQL_C_CHAR column buffer.
ASan’s malloc_fill_byte=88 filled the untouched bytes
with X; fetch_row() then called strcpy() expecting a NUL terminator. It
read past the 8-byte allocation, triggering the reported overflow.

ERROR: AddressSanitizer: heap-buffer-overflow on address 0x502000000018 at
pc 0xaaaacc1aedec bp 0xffffebefb520 sp 0xffffebefad10
READ of size 9 at 0x502000000018 thread T0
    #0 0xaaaacc1aede8 in strcpy (/tmp/fetch_asan_probe+0xbede8) (BuildId:
08f84eb91d42f2481f16227e24335921be9c8f18)
    #1 0xaaaacc1ff0d8 in fetch_row
/src/unixODBC/cur/SQLExtendedFetch.c:352:29
    #2 0xaaaacc1fae08 in main /tmp/fetch_asan_probe.c:76:12
    #3 0xffff952a84c0  (/lib/aarch64-linux-gnu/libc.so.6+0x284c0) (BuildId:
bdc1d7ba27eca48615c2a0dd25de151c9cdd1ef0)
    #4 0xffff952a8594 in __libc_start_main
(/lib/aarch64-linux-gnu/libc.so.6+0x28594) (BuildId:
bdc1d7ba27eca48615c2a0dd25de151c9cdd1ef0)
    #5 0xaaaacc1292ec in _start (/tmp/fetch_asan_probe+0x392ec) (BuildId:
08f84eb91d42f2481f16227e24335921be9c8f18)

--snip--
*Root Cause*

Improper handling of SQL NULL indicators and insufficient validation of
source-buffer contents before performing string-copy operations.
*Security Impact*

   - Out-of-bounds heap memory access.
   - Disclosure of adjacent process memory.
   - Unexpected application termination.
   - Denial of service.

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

[![Previous](/images/left-icon-16x16.png)](33)
[By Date](date.html#34)
![Next](/images/right-icon-16x16.png)

[![Previous](/images/left-icon-16x16.png)](33)
[By Thread](index.html#34)
![Next](/images/right-icon-16x16.png)

### Current thread:

* **unixODBC 2.3.15pre Heap-Based Buffer Overread in unixODBC Cursor Library** *Ron E (Dec 15)*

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