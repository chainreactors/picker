---
title: APPLE-SA-12-21-2026-6 macOS Tahoe 26.7.5
url: https://seclists.org/fulldisclosure/2026/Dec/64
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:33.005927
---

# APPLE-SA-12-21-2026-6 macOS Tahoe 26.7.5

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

[![Previous](/images/left-icon-16x16.png)](63)
[By Date](date.html#64)
[![Next](/images/right-icon-16x16.png)](65)

[![Previous](/images/left-icon-16x16.png)](63)
[By Thread](index.html#64)
[![Next](/images/right-icon-16x16.png)](65)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-21-2026-6 macOS Tahoe 26.7.5

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 21 Dec 2026 17:55:49 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-21-2026-6 macOS Tahoe 26.7.5

macOS Tahoe 26.7.5 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150286.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

boringssl
Available for: macOS Tahoe
Impact: An attacker in a privileged network position may be able to
intercept network traffic
Description: A certificate validation issue was addressed with improved
certificate validation.
CVE-2026-114015: Substrate, with subsequent reports from OpenAI Codex
Security - Jeffrey Crowell, Tyler Nighswander with Anthropic Research,
Katherine Joan Leaver

macOS Tahoe 26.7.5 may be obtained from the Mac App Store or
Apple's Software Downloads web site:
https://support.apple.com/downloads/

All information is also posted on the Apple Security Releases
web site: https://support.apple.com/100100.

This message is signed with Apple's Product Security PGP key,
and details are available at:
https://www.apple.com/support/security/pgp/

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmspoSMACgkQ4Ifiq8DH
7PX4EA/7BhDaC3Gb0dU+2c+VRsVLNIaXUFgFsogVcFE9MqiFOuzGlRYy3ZZK/Dgh
l2N3a9JA31VmJpIOUSUwe1a22rE05TxdGS9vF4MnMmOp2dAPJj3A0yXbzurNjhrB
KmdAQClOhtgCVfEbIJq4PwhzQGAjM/NltJ2kOWbYVQFZmzsJMCx2Tz8nYEfoCHBt
Mtk9OmAgP42TKaZ0XRbNf8IHBrPkLfqPMvaFjmbyC1QZ4gvbM9dk1QGyVK0/OVhT
Q30nAAD3tneb/Vvp/DkkxEQ9XjclDTNTchZBG6GOtwPxSSXHfSGQV2QTpc2oIxhB
4Vl0JgVvk8WfH3Lmdne8VSc68C0UB2MQyFKLgRIqdnltp7ZfV/1QJbUwoWAKfj6e
dnMAed1i/A3TunITl2asfIuKKCMBe2K4IxNzTXrc/ZX7JIEVzkvqKasb/ZQbQ39J
jW+4W2MuH9celylRcV0GSEifORnDkbisMMKoE9B3WGLPtVsKCRvjnx5dlt2LkhrH
gQWESq20GMbLhHFUJJ0iPVj2WyEPBH7eetRLdE/AQdIMrZz+hW1TZmKAF9d119sh
NJWOhfD2uS8ZwLWzRa8ilFs/4rBaihb07yy6FTZ4ZVUjgcTOS3lJJOyxKOZ3Na+h
mDdBq/SEDiJiq6nz+X7wYgaUP55yQnPCOmRpab0yTg1MNWiUf2U=
=p51t
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](63)
[By Date](date.html#64)
[![Next](/images/right-icon-16x16.png)](65)

[![Previous](/images/left-icon-16x16.png)](63)
[By Thread](index.html#64)
[![Next](/images/right-icon-16x16.png)](65)

### Current thread:

* **APPLE-SA-12-21-2026-6 macOS Tahoe 26.7.5** *Apple Product Security via Fulldisclosure (Dec 21)*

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