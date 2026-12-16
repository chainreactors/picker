---
title: APPLE-SA-12-14-2026-10 Xcode 27.3
url: https://seclists.org/fulldisclosure/2026/Dec/33
source: Full Disclosure
date: 2026-12-15
fetch_date: 2026-12-16T13:05:44.057856
---

# APPLE-SA-12-14-2026-10 Xcode 27.3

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

[![Previous](/images/left-icon-16x16.png)](32)
[By Date](date.html#33)
[![Next](/images/right-icon-16x16.png)](34)

[![Previous](/images/left-icon-16x16.png)](32)
[By Thread](index.html#33)
[![Next](/images/right-icon-16x16.png)](34)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-14-2026-10 Xcode 27.3

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 14 Dec 2026 18:04:09 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-14-2026-10 Xcode 27.3

Xcode 27.3 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150150.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

CoreDevice
Available for: macOS Tahoe 26.6 and later
Impact: An application may be able to access restricted files
Description: A permissions issue was addressed with additional
restrictions.
CVE-2026-145433: Gurpreet Shergill of Welch LLP

Xcode
Available for: macOS Tahoe 26.6 and later
Impact: Cloning a maliciously crafted repository may result in remote
code execution
Description: A file quarantine bypass was addressed with additional
checks.
CVE-2026-132383: Gurpreet Shergill of Welch LLP

Xcode Cloud
Available for: macOS Tahoe 26.6 and later
Impact: Authentication credentials may be sent to a server on another
origin
Description: A configuration issue was addressed with additional
restrictions.
CVE-2026-132384: Mohd Haji

Additional recognition

Xcode
We would like to acknowledge Yiğit Can YILMAZ (@yilmazcanyigit) for
their assistance.

Xcode 27.3 may be obtained from:

https://developer.apple.com/xcode/downloads/

To check that the Xcode has been updated:

* Select Xcode in the menu bar
* Select About Xcode
* The version after applying this update will be "Xcode 27.3".

All information is also posted on the Apple Security Releases
web site: https://support.apple.com/100100.

This message is signed with Apple's Product Security PGP key,
and details are available at:
https://www.apple.com/support/security/pgp/

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmsgZI0ACgkQ4Ifiq8DH
7PUNUA//U8ZNo11SZSmFOyaU1cfm7K9ZGlbUhyG+20D6ztf4/Xcy9OYBYfnxj+jU
g/k8w03VwfKQK74HyySJ+X29xOs7WX5Z5Ep44sy6qTiXrNkz5oJECGDLSPNYNi/d
bKUbOsC/SNEZ5+04qTBasdA07duGqnYq5Ni6EKEqa+SM/SnVkX6fe3K377sy3hx5
4vpGWDU/rrk8Fw2KLJj7hBvzLwe0UDyn3P3UBzbRMONpSNzxaRn3sPYsTibVyroZ
+8fwdqF2m4J3ovDxv0J7t8gXLlbSvyIwu2TU4kjcVuyJ5qB+RaVykZSpaiHbr40d
GW0U+B9d2St6tQTewUa6yZOUhWi2kxtjB5uW2c91VZxONgG459DxA22YpEz4hSvk
kq5Bsw/jgKMuz9ZYDfHgb3MpPHfW2FIU0WPorGK/c5nWsZwpeU9VT0qtC6hpASc8
zorvUHS8y+riozxK1U9A5KcvkNoT7a+7rHMypZeM1XG5jno3I8DX8tNwtdFsj5bn
lSXvrPBOeBQ21lDAAvsgXglNV1ls/p/iT9QTqOxZKV/lfuC/rh1GdUAtYxUbAjsD
6UsEk9uLn6InlSRvx945Q9NyxAj26kfSVklOlM50H4E2g63BmfPKQVGNjxhtcUb1
IquaU7enV6IB3Ngmk9RWu4lzWb+MI3AwS0RajMYI77/8jczqRV0=
=euw2
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](32)
[By Date](date.html#33)
[![Next](/images/right-icon-16x16.png)](34)

[![Previous](/images/left-icon-16x16.png)](32)
[By Thread](index.html#33)
[![Next](/images/right-icon-16x16.png)](34)

### Current thread:

* **APPLE-SA-12-14-2026-10 Xcode 27.3** *Apple Product Security via Fulldisclosure (Dec 15)*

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