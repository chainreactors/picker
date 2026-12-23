---
title: APPLE-SA-12-21-2026-13 Safari 27.3.1
url: https://seclists.org/fulldisclosure/2026/Dec/71
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:31.570386
---

# APPLE-SA-12-21-2026-13 Safari 27.3.1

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

[![Previous](/images/left-icon-16x16.png)](70)
[By Date](date.html#71)
[![Next](/images/right-icon-16x16.png)](72)

[![Previous](/images/left-icon-16x16.png)](70)
[By Thread](index.html#71)
[![Next](/images/right-icon-16x16.png)](72)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-21-2026-13 Safari 27.3.1

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 21 Dec 2026 17:58:27 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-21-2026-13 Safari 27.3.1

Safari 27.3.1 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150293.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

boringssl
Available for: macOS Sequoia and macOS Tahoe
Impact: An attacker in a privileged network position may be able to
intercept network traffic
Description: A certificate validation issue was addressed with improved
certificate validation.
CVE-2026-114015: Substrate, with subsequent reports from OpenAI Codex
Security - Jeffrey Crowell, Tyler Nighswander with Anthropic Research,
Katherine Joan Leaver

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: A website may be able to determine a user's IP address with
Private Relay turned on
Description: An information disclosure issue was addressed with improved
state management.
WebKit Bugzilla: 336615
CVE-2026-145443: Talal Haj Bakry and Tommy Mysk of Mysk Inc. @mysk_co

Safari 27.3.1 may be obtained from the Mac App Store.

All information is also posted on the Apple Security Releases
web site: https://support.apple.com/100100.

This message is signed with Apple's Product Security PGP key,
and details are available at:
https://www.apple.com/support/security/pgp/

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmspodMACgkQ4Ifiq8DH
7PXiDw/+OPdnjrrZvrIzUXXjBuCC6dNE8Par+NnA4KrQDU1HA+H5DJhbebVtm2U7
/8JV3L/RFP+6qwtpTHUy0hKNN3y/XpJKJ0KYQD2hO3oDxCxeFDI3cuu72VKJzGSf
Ngl6FbS/tBpBvIK3tDb5ulnAdnk6air48zer0L37O8Sqw6urGv9yyvCDcK0H/LGo
jSOs8BC6Nc15qxcodh0913hfXuzT3jb0L8IjSd1wv8mhwoJd26vrBwnqpGwPxEO0
T9I0grIpqtj8AmWTNo0BG7STp4QwgdfaNIZDGCW0HfSQd5UGR7EZSn+u6GbFUT+v
ogeo7sfpBsOO1ShET33Yrs/G3HZeLSZKiy3jIv1tPvSMNf2kDFuqx3ZiegsjYtRa
t9oMoGJRWovLdXsNUQrI6d6EuBJ4ISC1NoRc8c/x/RDzTFEG5nnOVgzzG1Z8DYEu
h95MBtjMTFoGdtxH79a3oqx2cQC2gRXPFcofWEJSjDAlwSEt2JLi1mPjBmEjQTJX
RT+/hk53YXSkEQXWsr/cKahp4luNisk+Pxh9TCCtrBkbPKDmfxkJ7QXPmkkIkmc9
AU0iGN9ErgZUKNsGvADPCm1YAfhB7bA7fvLWhQXI0+oMGNAJXpWxBloYndpKpvoe
XqUZk1D3HZBVyy4UUndzZGRiugudEEv1+cG+pv/CU5VYfx/8zzQ=
=ShkL
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](70)
[By Date](date.html#71)
[![Next](/images/right-icon-16x16.png)](72)

[![Previous](/images/left-icon-16x16.png)](70)
[By Thread](index.html#71)
[![Next](/images/right-icon-16x16.png)](72)

### Current thread:

* **APPLE-SA-12-21-2026-13 Safari 27.3.1** *Apple Product Security via Fulldisclosure (Dec 21)*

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