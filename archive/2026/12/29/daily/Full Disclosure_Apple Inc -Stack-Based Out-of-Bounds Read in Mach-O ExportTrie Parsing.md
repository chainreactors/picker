---
title: Apple Inc -Stack-Based Out-of-Bounds Read in Mach-O Export	Trie Parsing
url: https://seclists.org/fulldisclosure/2026/Dec/92
source: Full Disclosure
date: 2026-12-29
fetch_date: 2026-12-30T08:53:26.271071
---

# Apple Inc -Stack-Based Out-of-Bounds Read in Mach-O Export	Trie Parsing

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

[![Previous](/images/left-icon-16x16.png)](91)
[By Date](date.html#92)
[![Next](/images/right-icon-16x16.png)](93)

[![Previous](/images/left-icon-16x16.png)](91)
[By Thread](index.html#92)
[![Next](/images/right-icon-16x16.png)](93)

![](/shared/images/nst-icons.svg#search)

# Apple Inc -Stack-Based Out-of-Bounds Read in Mach-O Export Trie Parsing

---

*From*: Ron E <ronaldjedgerson () gmail com>
*Date*: Mon, 28 Dec 2026 23:22:10 -0500

---

```
Description

A stack-based out-of-bounds read was identified in the Mach-O export trie
parsing implementation during security testing.

The mach_o::GenericTrie::recurseTrie() function accessed memory outside the
bounds of the supplied input buffer while processing malformed export trie
data. AddressSanitizer detected a one-byte read beyond the valid stack
allocation and terminated the instrumented process.

The observed behavior is consistent with incomplete boundary validation
during recursive export trie traversal. The precise missing validation
condition requires confirmation against the corresponding source revision.

Technical Evidence

AddressSanitizer reported the following violation.

ERROR: AddressSanitizer: stack-buffer-overflow on address 0x00016b542a21 at
pc 0x0001048be6b0 bp 0x00016b542290 sp 0x00016b542288
READ of size 1 at 0x00016b542a21 thread T0
    #0 0x0001048be6ac in mach_o::GenericTrie::recurseTrie(unsigned char
const*, dyld3::OverflowSafeArray<char, 4294967295ull>&, int, bool&, void
(char const*, std::__1::span<unsigned char const, 18446744073709551615ul>,
bool&) block_pointer) const+0x820 (exports_trie_asan:arm64+0x1000026ac)
    #1 0x0001048bd3b8 in TrieHarness::run()+0x2ac
(exports_trie_asan:arm64+0x1000013b8)
    #2 0x0001048bced0 in main+0x270 (exports_trie_asan:arm64+0x100000ed0)
    #3 0x00018acd7dfc in start+0x1b4c (dyld:arm64e+0x1fdfc)

The sanitizer identified an invalid one-byte read within recurseTrie(). The
stack-buffer-overflow classification indicates that the accessed address
fell outside the bounds of an instrumented stack object.

Mach-O export tries encode exported symbol information through
variable-length node data and child references. Parsing requires the
implementation to validate each referenced node and metadata field against
the input buffer boundaries.

The reported violation indicates that at least one read exceeded the valid
bounds of the instrumented object. The supplied excerpt does not identify
the specific metadata field or offset responsible for the access.
Impact

The demonstrated violation results in termination of the ASan-instrumented
process.

If the same invalid read is reachable through a production Mach-O
processing path, malformed export trie metadata could cause an affected
application to terminate unexpectedly.

The demonstrated impact includes an out-of-bounds read and
sanitizer-detected process termination. Information disclosure, arbitrary
code execution, and production-level denial of service remain unconfirmed.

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

[![Previous](/images/left-icon-16x16.png)](91)
[By Date](date.html#92)
[![Next](/images/right-icon-16x16.png)](93)

[![Previous](/images/left-icon-16x16.png)](91)
[By Thread](index.html#92)
[![Next](/images/right-icon-16x16.png)](93)

### Current thread:

* **Apple Inc -Stack-Based Out-of-Bounds Read in Mach-O Export Trie Parsing** *Ron E (Dec 29)*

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