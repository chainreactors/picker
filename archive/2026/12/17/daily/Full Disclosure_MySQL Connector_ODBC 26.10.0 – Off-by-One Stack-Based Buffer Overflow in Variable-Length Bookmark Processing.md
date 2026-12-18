---
title: MySQL Connector/ODBC 26.10.0 – Off-by-One Stack-Based Buffer Overflow in Variable-Length Bookmark Processing
url: https://seclists.org/fulldisclosure/2026/Dec/43
source: Full Disclosure
date: 2026-12-17
fetch_date: 2026-12-18T07:28:47.514677
---

# MySQL Connector/ODBC 26.10.0 – Off-by-One Stack-Based Buffer Overflow in Variable-Length Bookmark Processing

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

[![Previous](/images/left-icon-16x16.png)](42)
[By Date](date.html#43)
[![Next](/images/right-icon-16x16.png)](44)

[![Previous](/images/left-icon-16x16.png)](42)
[By Thread](index.html#43)
[![Next](/images/right-icon-16x16.png)](44)

![](/shared/images/nst-icons.svg#search)

# MySQL Connector/ODBC 26.10.0 – Off-by-One Stack-Based Buffer Overflow in Variable-Length Bookmark Processing

---

*From*: Ron E <ronaldjedgerson () gmail com>
*Date*: Tue, 15 Dec 2026 22:12:11 -0500

---

```
*Description*

The information system contains an off-by-one buffer overflow vulnerability
within the MySQL Connector/ODBC driver's *sql_get_bookmark_data()* function
due to improper destination-buffer boundary enforcement during
variable-length bookmark processing.

The affected implementation performs an additional null-termination
operation without adequately accounting for the remaining
destination-buffer capacity. This results in a one-byte write beyond the
allocated memory region.
*Vulnerable Code Snippet*

The affected implementation calculates the destination pointer using the
number of bytes copied into the bookmark buffer. However, the subsequent
null-terminator assignment does not verify that the destination pointer
remains within the allocated memory region.

The if (result_end) condition checks whether the pointer is non-null but
does not enforce buffer boundaries.

*Repository:* mysql/mysql-connector-odbc
*Affected file:* driver/results.cc
*Affected function:* sql_get_bookmark_data()
*Affected line:* 221:22
*Affected data type:* SQL_C_VARBOOKMARK

copy_bytes = myodbc_min(length, (size_t)cbValueMax);
result_end = (SQLCHAR *)rgbValue + copy_bytes;
if (result_end)
  *result_end = 0;
*Root Cause*

The vulnerability originates from an off-by-one error in
sql_get_bookmark_data(). The implementation does not account for the
additional null-terminator write when enforcing destination-buffer
boundaries during variable-length bookmark processing.

Binary bookmark data should not receive unnecessary string termination.
Where character termination is required, the implementation must reserve
sufficient destination-buffer capacity.
*Technical Evidence**Driver Compilation*

The MySQL Connector/ODBC shared library was successfully compiled with
sanitizer instrumentation.

[100%] Linking CXX shared module ../lib/libmyodbc26a.so
[100%] Built target myodbc-a

[ODBC driver] /tmp/build/lib/libmyodbc26a.so

Direct testing of the affected function using variable-length bookmark data
produced the following memory-safety violation:
sql_get_bookmark_data c_type=SQL_C_VARBOOKMARK destination_capacity=8
source_length=8 source="12345678" source_hex=31 32 33 34 35 36 37 38

ERROR: AddressSanitizer: stack-buffer-overflow on address 0xffffaf900d98 at
pc 0xffffadf642e0 bp 0xfffff490b190 sp 0xfffff490b188
WRITE of size 1 at 0xffffaf900d98 thread T0
    #0 0xffffadf642dc in sql_get_bookmark_data(STMT*, short, unsigned int,
void*, long, long*, char*, unsigned long, DESCREC*)
/tmp/src/driver/results.cc:221:22
*Impact*

The vulnerability may result in:

   - Stack memory corruption.
   - Corruption of adjacent memory objects.
   - Unexpected application termination.
   - Denial of service against applications utilizing MySQL Connector/ODBC.
   - Unpredictable application behavior.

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

[![Previous](/images/left-icon-16x16.png)](42)
[By Date](date.html#43)
[![Next](/images/right-icon-16x16.png)](44)

[![Previous](/images/left-icon-16x16.png)](42)
[By Thread](index.html#43)
[![Next](/images/right-icon-16x16.png)](44)

### Current thread:

* **MySQL Connector/ODBC 26.10.0 – Off-by-One Stack-Based Buffer Overflow in Variable-Length Bookmark Processing** *Ron E (Dec 16)*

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