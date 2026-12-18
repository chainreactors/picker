---
title: MySQL Connector/ODBC 26.10.0 – Stack-Based Buffer Overflow in SQL LIMIT Clause Parsing
url: https://seclists.org/fulldisclosure/2026/Dec/44
source: Full Disclosure
date: 2026-12-17
fetch_date: 2026-12-18T07:28:47.415474
---

# MySQL Connector/ODBC 26.10.0 – Stack-Based Buffer Overflow in SQL LIMIT Clause Parsing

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

[![Previous](/images/left-icon-16x16.png)](43)
[By Date](date.html#44)
[![Next](/images/right-icon-16x16.png)](45)

[![Previous](/images/left-icon-16x16.png)](43)
[By Thread](index.html#44)
[![Next](/images/right-icon-16x16.png)](45)

![](/shared/images/nst-icons.svg#search)

# MySQL Connector/ODBC 26.10.0 – Stack-Based Buffer Overflow in SQL LIMIT Clause Parsing

---

*From*: Ron E <ronaldjedgerson () gmail com>
*Date*: Tue, 15 Dec 2026 22:22:53 -0500

---

```
*Description*

The information system contains a stack-based buffer overflow vulnerability
within the MySQL Connector/ODBC driver's *get_limit_numbers()* function due
to insufficient bounds checking during SQL LIMIT clause parsing.

The affected function stores numeric SQL values in a fixed-size stack
buffer without adequately enforcing its allocated capacity. The
implementation also fails to account for string termination when storing
the parsed numeric value.
*Vulnerable Code Snippet*
The supplied source excerpt shows that the numeric parsing implementation
does not adequately enforce the capacity of digit_buf during digit
collection and subsequent string termination.

*Repository:* mysql/mysql-connector-odbc
*Affected file:* driver/utility.cc
*Affected function:* get_limit_numbers()
*Buffer declaration:* Line 3967
*Confirmed out-of-bounds write:* Line 3988

The affected stack buffer is declared as follows:

char digit_buf[30];
int index_pos = 0;

// Collect the LIMIT number
while ((query_end > query) && myodbc_isnum(cs, query, query_end))
{
  digit_buf[index_pos] = *query;  // No bounds check
  ++index_pos;
  ++query;
}

if (!index_pos)
  return query;

digit_buf[index_pos] = '\0';      // Out of bounds when index_pos == 30
*Root Cause*

The vulnerability originates from insufficient array bounds validation
during numeric SQL clause parsing.

The implementation does not consistently validate the destination index
before writing to the stack buffer or reserve sufficient capacity for the
terminating null character.

The confirmed boundary violation is consistent with an off-by-one error.
The surrounding digit-processing logic also requires review for additional
out-of-bounds writes.

*Technical Evidence*

The vulnerability was reproduced using a sanitizer-instrumented MySQL
Connector/ODBC shared library on an AArch64 Linux environment. Both
sanitizer reports identify a memory access immediately beyond the allocated
digit_buf stack variable. The observed violation resulted in termination of
the instrumented process.

SELECT value FROM sanitizer_bit LIMIT 999999999999999999999999999999

/tmp/src/driver/utility.cc:3988:3: runtime error: index 30 out of bounds
for type 'char[30]'
    #0 0xffff9ebac16c in get_limit_numbers(myodbc::CHARSET_INFO*, char
const*, char const*, unsigned long long*, unsigned int*)
/tmp/src/driver/utility.cc:3988:24
    #1 0xffff9ebaca44 in find_position4limit(myodbc::CHARSET_INFO*, char
const*, char const*) /tmp/src/driver/utility.cc:4068:18
    #2 0xffff9eb8e800 in scroller_create(STMT*, char const*, unsigned long)
/tmp/src/driver/my_stmt.cc:587:27
    #3 0xffff9eb2df80 in do_query(STMT*, std::__cxx11::basic_string<char,
std::char_traits<char>, std::allocator<char>>)
/tmp/src/driver/execute.cc:101:7
    #4 0xffff9eb379f0 in my_SQLExecute(STMT*)
/tmp/src/driver/execute.cc:1548:16
    #5 0xffff9ebc12d0 in SQLExecDirect /tmp/src/driver/ansi.cc:297:10
    #6 0xffffa25d5470 in SQLExecDirect
(/lib/aarch64-linux-gnu/libodbc.so.2+0x15470) (BuildId:
0f5e04cc1b2e5f19eda04f9256f590cbfb24d4f5)

SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior
/tmp/src/driver/utility.cc:3988:3
=================================================================
==4330==ERROR: AddressSanitizer: stack-buffer-overflow on address
0xffffa000ca3e at pc 0xffff9ebac11c bp 0xffffe18c7950 sp 0xffffe18c7948
WRITE of size 1 at 0xffffa000ca3e thread T0
    #0 0xffff9ebac118 in get_limit_numbers(myodbc::CHARSET_INFO*, char
const*, char const*, unsigned long long*, unsigned int*)
/tmp/src/driver/utility.cc:3988:24
    #1 0xffff9ebaca44 in find_position4limit(myodbc::CHARSET_INFO*, char
const*, char const*) /tmp/src/driver/utility.cc:4068:18
    #2 0xffff9eb8e800 in scroller_create(STMT*, char const*, unsigned long)
/tmp/src/driver/my_stmt.cc:587:27
*Impact*

The vulnerability may result in:

   - Stack memory corruption within the ODBC client process.
   - Corruption of adjacent stack variables.
   - Unexpected application termination.
   - Denial of service against applications utilizing MySQL Connector/ODBC.
   - Compromise of application integrity.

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

[![Previous](/images/left-icon-16x16.png)](43)
[By Date](date.html#44)
[![Next](/images/right-icon-16x16.png)](45)

[![Previous](/images/left-icon-16x16.png)](43)
[By Thread](index.html#44)
[![Next](/images/right-icon-16x16.png)](45)

### Current thread:

* **MySQL Connector/ODBC 26.10.0 – Stack-Based Buffer Overflow in SQL LIMIT Clause Parsing** *Ron E (Dec 16)*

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