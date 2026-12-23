---
title: APPLE-SA-12-21-2026-15 HomePod Software Version 27.3.1
url: https://seclists.org/fulldisclosure/2026/Dec/73
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:31.277113
---

# APPLE-SA-12-21-2026-15 HomePod Software Version 27.3.1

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

[![Previous](/images/left-icon-16x16.png)](72)
[By Date](date.html#73)
[![Next](/images/right-icon-16x16.png)](74)

[![Previous](/images/left-icon-16x16.png)](77)
[By Thread](index.html#73)
[![Next](/images/right-icon-16x16.png)](78)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-21-2026-15 HomePod Software Version 27.3.1

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 21 Dec 2026 17:59:04 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-21-2026-15 HomePod Software Version 27.3.1

HomePod Software Version 27.3.1 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150298.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

boringssl
Available for: Apple HomePod (all models) and Apple HomePod mini (all
models)
Impact: An attacker in a privileged network position may be able to
intercept network traffic
Description: A certificate validation issue was addressed with improved
certificate validation.
CVE-2026-114015: Substrate, with subsequent reports from OpenAI Codex
Security - Jeffrey Crowell, Tyler Nighswander with Anthropic Research,
Katherine Joan Leaver

All information is also posted on the Apple Security Releases
web site: https://support.apple.com/100100.

This message is signed with Apple's Product Security PGP key,
and details are available at:
https://www.apple.com/support/security/pgp/

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmspofUACgkQ4Ifiq8DH
7PUmsRAAhU+BGJf+ZviK4dFtq6LLkz33KSjuGECu0ZOqxk/8qxDLSuri6LQOFkUQ
ppu1upn9Oj7bW8Qe1jNM6ZY03XQJcx5H57uR27FwRbLhQ3xBRsliVE/eu3cFF+PU
bDdj3Gnp7+rMX8aEwQ4/Bk00VuBLIpt2gMC/cIOz79M2WdSzqF4qXKB3IBNxFw5W
6MegLEagZ5lJFMwDSoKHIcVD72+JCmbpEXHUrK88MNl0iifsQPfPM6CH6xUfpL+F
k1FPw6RY9G4MRplrfbou+ddbid5AglpSI5VVLGWLldtKAOJCj7BVmCwuSSOwCMcZ
RvTUZ4R5JVBJBJoSEMDQOu9LPzIXj7xCOc6jtsu//wLrd+MYysavMTDz63Cisbwc
sp1lNBjWc8Ux8p5N+2/lwulSC/LW7gPBYZYdm1LE2n/H8hjboIhc/mhQXGltHEE9
pKhmbp8qZ+KUNXNpUpv+2wl7VOpp6isnMK162PhIkygyOSTQ0cyEVwf5uiqaAvGX
haChTwD9I88Gc+UEbdGiK8cwJ7H0PgHwox9ax2s1knM23yG2jyqqy9uCjow2rF0H
iz1au362kT+2QQzMpYcejw9NTgjPXwjNMZnLT3bBIcOPdhlkzAt1ZRhWZrmoLxXA
5Z9EH4RMK437PQPfBrMjW9Fx6LdN6UXv9sZt5yqAR0twYNI+mDA=
=GaxG
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](72)
[By Date](date.html#73)
[![Next](/images/right-icon-16x16.png)](74)

[![Previous](/images/left-icon-16x16.png)](77)
[By Thread](index.html#73)
[![Next](/images/right-icon-16x16.png)](78)

### Current thread:

* **APPLE-SA-12-21-2026-15 HomePod Software Version 27.3.1** *Apple Product Security via Fulldisclosure (Dec 21)*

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