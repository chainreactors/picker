---
title: APPLE-SA-12-21-2026-7 macOS Sequoia 15.8.5
url: https://seclists.org/fulldisclosure/2026/Dec/65
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:30.713032
---

# APPLE-SA-12-21-2026-7 macOS Sequoia 15.8.5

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

[![Previous](/images/left-icon-16x16.png)](64)
[By Date](date.html#65)
[![Next](/images/right-icon-16x16.png)](66)

[![Previous](/images/left-icon-16x16.png)](64)
[By Thread](index.html#65)
[![Next](/images/right-icon-16x16.png)](75)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-21-2026-7 macOS Sequoia 15.8.5

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 21 Dec 2026 17:56:05 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-21-2026-7 macOS Sequoia 15.8.5

macOS Sequoia 15.8.5 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150287.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

boringssl
Available for: macOS Sequoia
Impact: An attacker in a privileged network position may be able to
intercept network traffic
Description: A certificate validation issue was addressed with improved
certificate validation.
CVE-2026-114015: Substrate, with subsequent reports from OpenAI Codex
Security - Jeffrey Crowell, Tyler Nighswander with Anthropic Research,
Katherine Joan Leaver

macOS Sequoia 15.8.5 may be obtained from the Mac App Store or
Apple's Software Downloads web site:
https://support.apple.com/downloads/

All information is also posted on the Apple Security Releases
web site: https://support.apple.com/100100.

This message is signed with Apple's Product Security PGP key,
and details are available at:
https://www.apple.com/support/security/pgp/

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmspoUQACgkQ4Ifiq8DH
7PWeYw//Rh6nobRYbq+WI6tL+xU9YzKVqqA5NuI90OdAOd0yxprpOtToTqC4UpgU
64FnJL9PHm2rpzo3vAbVOJop5hQAXGY8Az/22UIzwjsQTT7UdEqjuUxy+0pOGkUU
OI/ecTaP7oixVPtgy9Qoh7uj+erYWuUxFCRyLrvgNb4X0Xo6f3PLp0Fdxs8SOc0N
lqDSGyJH+2d7wSmuvPVuDG5mZSL6uB03tokYSzmcdm6HFJuaOvmBRiivWfASEnHA
dlVsKLIGZMW+5Oj2CAJ2cAFxG+Qlqc9LarAqJzISO3pbis73bEbCCHH+PKWNfONK
oUJhQCk15VndA+weqezloE1v27PDWUo9096+H8TYg0c2UQ8F9Tc+FPGTevOS4xdb
VV6u8bjhQ9cz/mTl3GtCYmjHTEd5n3jryDllFBoLFS/zI1DH64m6pPOb5RBFlvww
5NhRf6Oxi0bOaLv4ms4ZlOSpJVxPmEIstr83KRtY5miGTtP3B2FYlBksfMkZRnFS
FQrtL65u4E83nnq38wgTZ/Q48FxHEgiNRKI2/QH/3ye9nXuAWXzNLNASsGYLUrJ8
T5Lb5sZXJfwjfo7XCHBVCPJX5FTjZXx5vdDf5phnPqjlXPuCLxi2QrVwOWptJ9Zz
2o3lgW7g0NfieOYEN30EMtO00bWDdpOVVGA6AZ89KapNqxH5x9g=
=3pUk
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](64)
[By Date](date.html#65)
[![Next](/images/right-icon-16x16.png)](66)

[![Previous](/images/left-icon-16x16.png)](64)
[By Thread](index.html#65)
[![Next](/images/right-icon-16x16.png)](75)

### Current thread:

* **APPLE-SA-12-21-2026-7 macOS Sequoia 15.8.5** *Apple Product Security via Fulldisclosure (Dec 21)*
  + <Possible follow-ups>
  + [APPLE-SA-12-21-2026-7 macOS Sequoia 15.8.5](75) *Apple Product Security via Fulldisclosure (Dec 21)*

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