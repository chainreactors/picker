---
title: APPLE-SA-12-21-2026-10 watchOS 27.3.1
url: https://seclists.org/fulldisclosure/2026/Dec/68
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:32.424595
---

# APPLE-SA-12-21-2026-10 watchOS 27.3.1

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

[![Previous](/images/left-icon-16x16.png)](67)
[By Date](date.html#68)
[![Next](/images/right-icon-16x16.png)](69)

[![Previous](/images/left-icon-16x16.png)](76)
[By Thread](index.html#68)
[![Next](/images/right-icon-16x16.png)](69)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-21-2026-10 watchOS 27.3.1

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 21 Dec 2026 17:57:23 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-21-2026-10 watchOS 27.3.1

watchOS 27.3.1 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150290.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

boringssl
Available for: Apple Watch Series 9 and later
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

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmspoXsACgkQ4Ifiq8DH
7PU6lA//bgWO7HnF2NIoKR25hJPNVQNJgUeajN6IUwEvSqmPAiFNM2hHy8k8enfn
S8vlYcyxHdtU2tu11gaJdHy9VraJK2tD2TsM9K+VvADJLCG4xsiHQE53+edyOrhB
zjH2Z1HIk5CVtdBzZHz7mVbVzbudhOsHqrBJU1ZijGC8eddcZo58hBSWCbYo11Dn
XT+tk6239XAD7KAcuXs5d+dTkvji02VtMGOjK9Wx/frYXRCLZlkz9YAAuXH6f1gh
b4AdrSmI1khcYexmvdYEh4GDH5FgHIIgUP9/27xhTH7hktlMgG1L+7mAnNNTKUab
c+zxeHTEUDEqtstjI3QhOeDElzrRAPz406L6iJOftK5YZv2xSIQQTkU1Yy6tdh/U
S+8MuRE92eADlun2l2KyhW90tqRlxRVKwf0joO5tsTq8Gc+uu3mxHtcljm/H2JG1
ZGaOP64gNPXZz6NOnBrm9mu5kYQgr/rIi2yiR7mTW3IkAsMidOnYX3DhT4zZ6GsK
JsS4UkVbQiGuscUIPmxFRJSoj5GNKlX2v95zQn50Q3nUXrEu6d0mFEyIZxVslCy+
HlvmgDuxgSOHDnerbP89dUYc/VC0fEWpPL+qyL1GFu3ndpEqI5q0BkM51tyjbAx4
F9e3zwAM/ZYEJz2ERuJX2GgjXrnze/I1UgXzJXkPgmEovgjxdqY=
=dC4Y
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](67)
[By Date](date.html#68)
[![Next](/images/right-icon-16x16.png)](69)

[![Previous](/images/left-icon-16x16.png)](76)
[By Thread](index.html#68)
[![Next](/images/right-icon-16x16.png)](69)

### Current thread:

* **APPLE-SA-12-21-2026-10 watchOS 27.3.1** *Apple Product Security via Fulldisclosure (Dec 21)*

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