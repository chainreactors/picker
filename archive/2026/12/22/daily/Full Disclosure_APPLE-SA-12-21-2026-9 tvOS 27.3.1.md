---
title: APPLE-SA-12-21-2026-9 tvOS 27.3.1
url: https://seclists.org/fulldisclosure/2026/Dec/67
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:30.421707
---

# APPLE-SA-12-21-2026-9 tvOS 27.3.1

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

[![Previous](/images/left-icon-16x16.png)](66)
[By Date](date.html#67)
[![Next](/images/right-icon-16x16.png)](68)

[![Previous](/images/left-icon-16x16.png)](66)
[By Thread](index.html#67)
[![Next](/images/right-icon-16x16.png)](76)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-21-2026-9 tvOS 27.3.1

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 21 Dec 2026 17:56:57 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-21-2026-9 tvOS 27.3.1

tvOS 27.3.1 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150289.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

boringssl
Available for: Apple TV 4K 2nd generation and later
Impact: An attacker in a privileged network position may be able to
intercept network traffic
Description: A certificate validation issue was addressed with improved
certificate validation.
CVE-2026-114015: Substrate, with subsequent reports from OpenAI Codex
Security - Jeffrey Crowell, Tyler Nighswander with Anthropic Research,
Katherine Joan Leaver

Apple TV will periodically check for software updates. Alternatively,
you may manually check for software updates by selecting
"Settings -> System -> Software Update -> Update Software."

To check the current version of software, select
"Settings -> General -> About."

All information is also posted on the Apple Security Releases
web site: https://support.apple.com/100100.

This message is signed with Apple's Product Security PGP key,
and details are available at:
https://www.apple.com/support/security/pgp/

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmspoWoACgkQ4Ifiq8DH
7PWiWhAAl4GOE/Xe8fXdMZGbBofg7TQLQRbADxywVDUtrwHTcIhm3qwHzoRq6TkK
r9fTShGbi4mBUTPWn+CGHNRwM+jVluJFFaR3FCXOjqwhuvBNz+11wqNaZwaaoSvZ
g24QR5eoUsPKn6HaQgm9oVbfSZ64QqzSoAHuoncsr6zrmmJAn/amvJ79x1iJl3vf
pMjj80Pdlt3Yq553XZdnhy0sOff7H252Du2OzaTd1Ufnz/yVd/Weg5b9TBXWfNfY
4XCb50eouc1g8vop7ONjdN/mY3RbSCtp0Ezvj4hhAahx8ARzbJIfRaJrbu47wJnq
lMIvwkdNP6raafAXrg1kXUcihsU7DmOf3fxllvaKEYWim91F70s1hmSmr2Ta5C7b
RaDNp1a/aVa97in/ERGgylDbkP78KUW5Gxe6ONsU13IPNVoObZDJh8uQ5zbmbx53
vzBXMU4syKkBKL2Z5Gc8WgB5nMYNqc2dQ1BSeae2sPq/sfX0Ze4MCdywIhwl/Kvj
nbvjyEdf8xfxiIxxCV8YwHptThq8UlmQJZvUa2+rP7bFcrqV5Aj49NNOrdKK6oa8
oUt3S0YPe2H9gfM2QmVQ/qouB0VgASV1r/0ZpUhT+szy2LbgY/6cDVW60yMYu0Ev
KawTzyzVPXspy+ve71zTYd8xJx85v+Bk3tF0GW9PH9qYYj00Ld8=
=ywM9
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](66)
[By Date](date.html#67)
[![Next](/images/right-icon-16x16.png)](68)

[![Previous](/images/left-icon-16x16.png)](66)
[By Thread](index.html#67)
[![Next](/images/right-icon-16x16.png)](76)

### Current thread:

* **APPLE-SA-12-21-2026-9 tvOS 27.3.1** *Apple Product Security via Fulldisclosure (Dec 21)*
  + <Possible follow-ups>
  + [APPLE-SA-12-21-2026-9 tvOS 27.3.1](76) *Apple Product Security via Fulldisclosure (Dec 21)*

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