---
title: APPLE-SA-12-21-2026-11 watchOS 26.6.2
url: https://seclists.org/fulldisclosure/2026/Dec/69
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:32.138643
---

# APPLE-SA-12-21-2026-11 watchOS 26.6.2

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

[![Previous](/images/left-icon-16x16.png)](68)
[By Date](date.html#69)
[![Next](/images/right-icon-16x16.png)](70)

[![Previous](/images/left-icon-16x16.png)](68)
[By Thread](index.html#69)
[![Next](/images/right-icon-16x16.png)](70)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-21-2026-11 watchOS 26.6.2

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 21 Dec 2026 17:57:37 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-21-2026-11 watchOS 26.6.2

watchOS 26.6.2 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150291.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

boringssl
Available for: Apple Watch Series 6, Apple Watch Series 7, Apple Watch
Series 8, Apple Watch SE (2nd generation), and Apple Watch Ultra
Impact: An attacker in a privileged network position may be able to
intercept network traffic
Description: A certificate validation issue was addressed with improved
certificate validation.
CVE-2026-114015: Substrate, with subsequent reports from OpenAI Codex
Security - Jeffrey Crowell, Tyler Nighswander with Anthropic Research,
Katherine Joan Leaver

Instructions on how to update your Apple Watch software are
available at https://support.apple.com/kb/HT204641

To check the version on your Apple Watch, open the Apple Watch app
on your iPhone and select "My Watch > General > About".

Alternatively, on your watch, select "My Watch > General > About".

All information is also posted on the Apple Security Releases
web site: https://support.apple.com/100100.

This message is signed with Apple's Product Security PGP key,
and details are available at:
https://www.apple.com/support/security/pgp/

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmspoYwACgkQ4Ifiq8DH
7PWgNw//bSCSFYTea0CBkUrzumd2Vu+FoxpDYzNzYhaLvYc+fZKYGPjc5z6a8WG9
cAek+zy7qDeIH/mav7NEPp6ODrf3J16OXJFFIufYJLx9hviGJI5QV//Jj2XCGG0i
i+ayJZjCRA5J4Dl9mVoxDWumgpquAJ5bDC3n4kJ6qpQ1fyp0RGRiMFuULH1hAI2y
EcLfpg1nsA93IGTZA5Yi7u8XfYJUDhghkwyDyyrBtySOg7Z20YhZ4TXfFRoceZpE
OtaDwZL8RQw/2u7cXyJIZZS1uvpC9ZdoGwbgHKxYLUkMEYr519G11fwBUIvVyalx
3yzu+cG58KFQmGjSNOrpyF77YJB5AkkSAWnxaaBg+JhheWg1G/x8I+VP+FwCOWbA
DP0pa6YsUljJksmOf0MMladKcv1rX342Yd8Sc7IiQTnqhF1IHXomLe4lnSusOYyi
IySq/GVNG8U3DMPu+gJbGjI0YEEJ3VNDgV4nvmjRXwvUBX0Ewt3BnSeV8Sbxde2N
pbwB3EBAYnkVH8mSZzTCZ37OGxldNtfA+ItEtbeKtNJhGo1p2wNgM1fTv74yg6Z1
Ww0lwe2JMgy4UgnZJxyiU/WFUgS2VQaAyIx7e5dLzM+8I60/s0hu3eEC1TQB6qGC
vwqXfGdhr0OwIr4oBrqE7HPrg6MEQGjakhLigpbmr6kXDptYnEY=
=JCQN
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](68)
[By Date](date.html#69)
[![Next](/images/right-icon-16x16.png)](70)

[![Previous](/images/left-icon-16x16.png)](68)
[By Thread](index.html#69)
[![Next](/images/right-icon-16x16.png)](70)

### Current thread:

* **APPLE-SA-12-21-2026-11 watchOS 26.6.2** *Apple Product Security via Fulldisclosure (Dec 21)*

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