---
title: SCHUTZWERK-SA-2026-003: Insecure Password Hashing Algorithm in Novalys Visual Guard Repository
url: https://seclists.org/fulldisclosure/2026/Dec/80
source: Full Disclosure
date: 2026-12-28
fetch_date: 2026-12-29T09:00:09.673197
---

# SCHUTZWERK-SA-2026-003: Insecure Password Hashing Algorithm in Novalys Visual Guard Repository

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

[![Previous](/images/left-icon-16x16.png)](79)
[By Date](date.html#80)
[![Next](/images/right-icon-16x16.png)](81)

[![Previous](/images/left-icon-16x16.png)](79)
[By Thread](index.html#80)
[![Next](/images/right-icon-16x16.png)](81)

![](/shared/images/nst-icons.svg#search)

# SCHUTZWERK-SA-2026-003: Insecure Password Hashing Algorithm in Novalys Visual Guard Repository

---

*From*: Jan Hüber via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Tue, 22 Dec 2026 16:39:16 +0100

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA512

Insecure Password Hashing Algorithm in Novalys Visual Guard Repository
======================================================================
```

Novalys Visual Guard before 2024.8 stores user passwords in the Visual
Guard repository as
salted SHA-256 hashes. SHA-256 is a fast, general-purpose cryptographic
hash function that
is not suitable for password storage. An attacker who obtains the
password hashes, which
Visual Guard's architecture exposes to users through database access or
remote API calls,
can recover user passwords through offline brute-force and dictionary
attacks.

```
Metadata
========

* Affected product: Visual Guard
* Affected version: < 2024.8
* Vendor: Novalys
```

\* Problem type(s): CWE-916 Use of Password Hash With Insufficient
Computational Effort

```
* CVE ID: CVE-2026-1957
* CVE URL: https://www.cve.org/CVERecord?id=CVE-2026-1957
* CVSS 4.0 score: 8.7
* Advisory URL: https://www.schutzwerk.com/en/blog/schutzwerk-sa-2026-003/
* Vendor release notes:
https://docs.visual-guard.com/docs/update-list/update-list-visual-guard-2024-8/

Details
=======
```

The Visual Guard Repository stores user passwords using SHA-256[0] with
randomly generated

```
per-user salts.

Risk
====
```

SHA-256 is a fast, general-purpose cryptographic hash that is
fundamentally inadequate as
a password hashing algorithm due to its design and performance
characteristics. The use of
SHA-256 makes the stored password hashes highly susceptible to offline
brute-force and
dictionary attacks. Attackers who gain read access to the hashes stored
in the database
can leverage powerful hardware (such as GPUs or ASICs) to rapidly test
millions of

```
password combinations.
```

Because Visual Guard's architecture allows users to access password
hashes via database
access or remote API calls, an attacker can compromise user credentials
using brute-force
attacks. This vulnerability enables the full recovery of user passwords,
especially those
that are weak or commonly used, significantly increasing the risk of
account takeover. The
risk is amplified when passwords are reused across accounts or when
users employ

```
predictable password patterns.

Solution/Mitigation
===================

Update to Visual Guard version 2024.8 or later.
```

Alternatively, it is recommended to migrate to a Visual Guard
architecture[1] that uses
the VG Identity Server, since this architecture does not expose the user
password hashes

```
to clients.

Timeline
========

* 2026-01-27 Vulnerability discovered
* 2026-02-05 Requested vendor security contact
* 2026-02-06 Shared technical details with vendor
```

\* 2026-02-24 Response from vendor and coordination of meetings to
discuss remediation

```
* 2026-03-09 Meeting to discuss remediation and further timeline
* 2026-06-26 SCHUTZWERK retested intermediate fixes and provided feedback
* 2026-08-24 Retest of a beta version containing additional fixes
```

\* 2026-10-12 Vendor informed SCHUTZWERK of the patch release (version
2024.9)

```
* 2026-12-22 Advisory released

Credits
=======

The vulnerability was discovered by:

* Marvin Louis of SCHUTZWERK GmbH
* Jan Hüber of SCHUTZWERK GmbH

Footnotes
=========
```

[0]
<https://www.visual-guard.com/EN/business-application-security/visual-guard-protect-against-breach-security.html>
[1]
<https://www.visual-guard.com/EN/business-application-security/visual-guard-architecture.html>

```
-----BEGIN PGP SIGNATURE-----

iQJOBAEBCgA4FiEEgLsg7Oj/wY3LSF87GrXfkTIXLrsFAmsqd5AaHGFkdmlzb3Jp
ZXNAc2NodXR6d2Vyay5jb20ACgkQGrXfkTIXLrvEGQ/8CEF436J/pDeuDj0Hvk9n
aPakyg5GXl3n3En80IJx6N7oMiMDrNWWzvAOoJSvjyh4Qjg7QL8OxLbelY07YcDS
Sqbru9iuk/vFgL4VyGQTGt/SXzc7ijLEucX4PzIeYe076RZSRWd09rO2e4r67GQw
uIOB/qoFq59o/7DAhyOGSISdF4GZVmLh4iRNl+1BsL2JODk7I4VO5uHAyUXJXMjK
qFxqfRx0vq9tpl2lHkQaBtFR7bFI5IF0/eYGNC9G/cphAgOdqUSUN1TigtEVSUao
8MB/lPxXIAhRk5imi5uQjIwvnTg0vfY4Fa7LnpzdYqZBMFTw9Y4+wbcuR/VrmiIC
V6BwxnrEZRg7yj53d3tWaLrsiV+AY0gtf0B0ZqwDi3WCu13p+n1agYZe5oajv9lZ
W31g1F2KeMFQzG94kueSMvZe4vnabNLUmgUZbmyif/iF5nSWWENGVJLovw1UNI12
CcYciGCF8+9JEV7gGpJXLji7mVBV4Ou6u6/qf6WLa6aXXAWZPYhzWlJVS7lw/sIe
+tT9a3lhYhyPEcCl5/Dsga7Glq+TWfcEuIh4ZrW9wE6bvJHOKqbsy17ZlzB0AlGa
RTmBVrZZaNp0+W1wHRU3ozdPv0KfxOe7H+PiITvGBo95/Ms+EY9f2xVrzdq46105
zhqCHP2o+RInrdVR9XyIaPo=
=jCpb
-----END PGP SIGNATURE-----

--
SCHUTZWERK GmbH, Pfarrer-Weiß-Weg 12, 89077 Ulm, Germany
Zertifiziert / Certified ISO 27001, 9001 and TISAX

Phone +49 731 977 191 0

advisories () schutzwerk com / www.schutzwerk.com

Geschäftsführer / Managing Directors:
Jakob Pietzka, Michael Schäfer

Amtsgericht Ulm /  HRB 727391
Datenschutz / Data Protection www.schutzwerk.com/datenschutz
```

**Attachment:
[OpenPGP\_signature.asc](att-80/OpenPGP_signature_asc.bin)**
*Description:* OpenPGP digital signature

```
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](79)
[By Date](date.html#80)
[![Next](/images/right-icon-16x16.png)](81)

[![Previous](/images/left-icon-16x16.png)](79)
[By Thread](index.html#80)
[![Next](/images/right-icon-16x16.png)](81)

### Current thread:

* **SCHUTZWERK-SA-2026-003: Insecure Password Hashing Algorithm in Novalys Visual Guard Repository** *Jan Hüber via Fulldisclosure (Dec 27)*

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
[![](/shared/ima...