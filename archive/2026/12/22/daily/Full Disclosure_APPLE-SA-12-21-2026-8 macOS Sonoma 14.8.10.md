---
title: APPLE-SA-12-21-2026-8 macOS Sonoma 14.8.10
url: https://seclists.org/fulldisclosure/2026/Dec/66
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:32.719252
---

# APPLE-SA-12-21-2026-8 macOS Sonoma 14.8.10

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

[![Previous](/images/left-icon-16x16.png)](65)
[By Date](date.html#66)
[![Next](/images/right-icon-16x16.png)](67)

[![Previous](/images/left-icon-16x16.png)](75)
[By Thread](index.html#66)
[![Next](/images/right-icon-16x16.png)](67)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-21-2026-8 macOS Sonoma 14.8.10

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 21 Dec 2026 17:56:43 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-21-2026-8 macOS Sonoma 14.8.10

macOS Sonoma 14.8.10 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150288.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

boringssl
Available for: macOS Sonoma
Impact: An attacker in a privileged network position may be able to
intercept network traffic
Description: A certificate validation issue was addressed with improved
certificate validation.
CVE-2026-114015: Substrate, with subsequent reports from OpenAI Codex
Security - Jeffrey Crowell, Tyler Nighswander with Anthropic Research,
Katherine Joan Leaver

macOS Sonoma 14.8.10 may be obtained from the Mac App Store or
Apple's Software Downloads web site:
https://support.apple.com/downloads/

All information is also posted on the Apple Security Releases
web site: https://support.apple.com/100100.

This message is signed with Apple's Product Security PGP key,
and details are available at:
https://www.apple.com/support/security/pgp/

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmspoVgACgkQ4Ifiq8DH
7PW/bRAApvVRK+GXeZOvz7K34MEeqqqQN05FvbmPiLLGd7uKuVH8nARcxbmzdP/8
4t2Sj7yeL9OAFinEXMVpPhoyL1neWAx1HyYUklYrdIAZ0bTrdAWSYjd8bQZn6Ddt
p8FgbQlJvYrz6LUXfx1FDrBB3m09Pxp/LTDOt27pDDvDp2PNX4DVw1tiQOwFm5C0
WHh0e5xhYrsi0B7GEOuEHTvDNL41LpoLXOwga16JnHaUWbEBT5VYOeh7+J2xiLw7
vLhsWMBYjNK4i6FcJApZ4s00kTjOcAiEdiVGIyDmQ7e43nU0UAX5Rr0cjHkdtiXM
R2+on3dPm+VpQuSJnvonw6t2ea7Lqmo2VYAswhU4aVAZzPKcTmrwaVxIPAyGC0lf
8cvnwhLJdqUVt0xa8rNtLZ109dXnN+7X9oRMx5fG2L2C9dsGjdgJ3mPRTsRSlhHA
KOVckQ1xhhRWKEqBMkuS/d0os27wc8jmk2YzgB/iVh0I+w+XwswixCB5ugLuDvge
OdqELhSd6I4F2CMydzKQjW5WUkoZUFi8xoaILVknzIsgb4DExYGycqlUQCVilDTb
w+U0HWb+kyvdvG5j46lZnQbG58IwyWMeZ5ZHdLhYMRo1y5XEp+z0z1ItZw6RuO8v
O+jIgX98eouUr2mBpKnIz5TmXzCw8fvzkT0vj4pdLg7ICqGlRn8=
=z/gT
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](65)
[By Date](date.html#66)
[![Next](/images/right-icon-16x16.png)](67)

[![Previous](/images/left-icon-16x16.png)](75)
[By Thread](index.html#66)
[![Next](/images/right-icon-16x16.png)](67)

### Current thread:

* **APPLE-SA-12-21-2026-8 macOS Sonoma 14.8.10** *Apple Product Security via Fulldisclosure (Dec 21)*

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