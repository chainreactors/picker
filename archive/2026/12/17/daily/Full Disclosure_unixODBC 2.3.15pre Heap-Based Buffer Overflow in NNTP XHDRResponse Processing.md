---
title: unixODBC 2.3.15pre Heap-Based Buffer Overflow in NNTP XHDR	Response Processing
url: https://seclists.org/fulldisclosure/2026/Dec/41
source: Full Disclosure
date: 2026-12-17
fetch_date: 2026-12-18T07:28:47.703431
---

# unixODBC 2.3.15pre Heap-Based Buffer Overflow in NNTP XHDR	Response Processing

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

[![Previous](/images/left-icon-16x16.png)](40)
[By Date](date.html#41)
[![Next](/images/right-icon-16x16.png)](42)

[![Previous](/images/left-icon-16x16.png)](40)
[By Thread](index.html#41)
[![Next](/images/right-icon-16x16.png)](42)

![](/shared/images/nst-icons.svg#search)

# unixODBC 2.3.15pre Heap-Based Buffer Overflow in NNTP XHDR Response Processing

---

*From*: Ron E <ronaldjedgerson () gmail com>
*Date*: Tue, 15 Dec 2026 17:15:53 -0500

---

```
*Description*

The information system contains a heap-based buffer overflow vulnerability
within the unixODBC NNTP driver due to insufficient array bounds checking
during Network News Transfer Protocol (NNTP) XHDR response processing.

The *nntp_xhdr()* function processes and stores header response entries in
a fixed-capacity heap allocation without adequately validating the array
index against the allocated capacity. As a result, response processing may
write beyond the allocated memory region.

*Vulnerable Code Location*

*Affected file:* Drivers/nn/nntp.c
*Affected function:* nntp_xhdr()
*Affected line:* 516

The affected implementation uses the response count as an array index when
storing parsed article numbers and associated header information.

The relevant parsing operation uses sscanf() to write the article number
into the indexed article_num member. The surrounding response-processing
loop does not adequately enforce the capacity of the idxs array. The
allocation provides a fixed number of response entries. However, the
response-processing implementation does not consistently enforce this
allocation boundary before storing additional entries.

The associated heap allocation is performed within nntp_openheader():

hd->hdrinfo->idxs = (nntp_xhdridx_t *)MEM_ALLOC(
    sizeof(nntp_xhdridx_t) * NNTP_HEADER_CHUNK);
*Technical Evidence*

Dynamic analysis identified the following memory-safety violation during
NNTP XHDR response processing:

capacity=128
221 header follows
1 (none)
2 (none)
3 (none)
4 (none)
5 (none)
6 (none)
7 (none)
8 (none)
9 (none)
10 (none)
11 (none)
12 (none)
13 (none)
14 (none)
15 (none)
16 (none)
17 (none)
18 (none)
19 (none)
20 (none)
21 (none)
22 (none)
23 (none)
24 (none)
25 (none)
26 (none)
27 (none)
28 (none)
29 (none)
30 (none)
31 (none)
32 (none)
33 (none)
34 (none)
35 (none)
36 (none)
37 (none)
38 (none)
39 (none)
40 (none)
41 (none)
42 (none)
43 (none)
44 (none)
45 (none)
46 (none)
47 (none)
48 (none)
49 (none)
50 (none)
51 (none)
52 (none)
53 (none)
54 (none)
55 (none)
56 (none)
57 (none)
58 (none)
59 (none)
60 (none)
61 (none)
62 (none)
63 (none)
64 (none)
65 (none)
66 (none)
67 (none)
68 (none)
69 (none)
70 (none)
71 (none)
72 (none)
73 (none)
74 (none)
75 (none)
76 (none)
77 (none)
78 (none)
79 (none)
80 (none)
81 (none)
82 (none)
83 (none)
84 (none)
85 (none)
86 (none)
87 (none)
88 (none)
89 (none)
90 (none)
91 (none)
92 (none)
93 (none)
94 (none)
95 (none)
96 (none)
97 (none)
98 (none)
99 (none)
100 (none)
101 (none)
102 (none)
103 (none)
104 (none)
105 (none)
106 (none)
107 (none)
108 (none)
109 (none)
110 (none)
111 (none)
112 (none)
113 (none)
114 (none)
115 (none)
116 (none)
117 (none)
118 (none)
119 (none)
120 (none)
121 (none)
122 (none)
123 (none)
124 (none)
125 (none)
126 (none)
127 (none)
128 (none)
129 (none)
.
ERROR: AddressSanitizer: heap-buffer-overflow on address 0x51d000000880 at
pc 0xaaaac8ed6354 bp 0xfffffd788e40 sp 0xfffffd788628
WRITE of size 8 at 0x51d000000880 thread T0
    #0 0xaaaac8ed6350 in scanf_common(void*, int, bool, char const*,
std::__va_list) asan_interceptors.cpp.o
    #1 0xaaaac8ed73f4 in __isoc99_sscanf (/tmp/nntp_xhdr_probe+0x573f4)
(BuildId: 432284f44809bf3ceaf613b7b58121680922fe40)
    #2 0xaaaac8f870f4 in nntp_xhdr /host/Drivers/nn/nntp.c:516:4
*Root Cause*

The vulnerability results from insufficient array index validation during
NNTP XHDR response processing. The implementation does not adequately
verify that the current response index remains within the allocated
capacity before writing parsed header information.

The underlying issue is the absence of effective array bounds enforcement
rather than the use of sscanf() itself.
*Impact*

The vulnerability may result in:

   - Heap memory corruption.
   - Corruption of adjacent heap allocations.
   - Unexpected application termination.
   - Denial of service against applications utilizing the affected NNTP
   driver.
   - Arbitrary code execution, depending on memory layout and applicable
   platform protections.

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

[![Previous](/images/left-icon-16x16.png)](40)
[By Date](date.html#41)
[![Next](/images/right-icon-16x16.png)](42)

[![Previous](/images/left-icon-16x16.png)](40)
[By Thread](index.html#41)
[![Next](/images/right-icon-16x16.png)](42)

### Current thread:

* **unixODBC 2.3.15pre Heap-Based Buffer Overflow in NNTP XHDR Response Processing** *Ron E (Dec 16)*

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