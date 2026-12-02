---
title: [REVIVE-SA-2026-005] Revive Adserver Vulnerabilities
url: https://seclists.org/fulldisclosure/2026/Dec/12
source: Full Disclosure
date: 2026-12-01
fetch_date: 2026-12-02T23:31:57.211055
---

# [REVIVE-SA-2026-005] Revive Adserver Vulnerabilities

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

[![Previous](/images/left-icon-16x16.png)](11)
[By Date](date.html#12)
[![Next](/images/right-icon-16x16.png)](13)

[![Previous](/images/left-icon-16x16.png)](11)
[By Thread](index.html#12)
[![Next](/images/right-icon-16x16.png)](13)

![](/shared/images/nst-icons.svg#search)

# [REVIVE-SA-2026-005] Revive Adserver Vulnerabilities

---

*From*: Matteo Beccati <php () beccati com>
*Date*: Fri, 27 Nov 2026 10:29:30 +0100

---

```
========================================================================
Revive Adserver Security Advisory                     REVIVE-SA-2026-005
------------------------------------------------------------------------
https://www.revive-adserver.com/security/revive-sa-2026-005
------------------------------------------------------------------------
Date:                  2026-11-25
Risk Level:            Medium
Applications affected: Revive Adserver
Versions affected:     <= 6.0.9
Versions not affected: >= 6.1.0
Website:               https://www.revive-adserver.com/
========================================================================

========================================================================
1. SQL injection through banner IDs in zone linking
========================================================================
Vulnerability Type:    CWE-89: SQL Injection
CVE-ID:                CVE-2026-133210
Risk level:            Medium
CVSS Base Score:       6.5
CVSS Vector:           CVSS:3.0/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N
------------------------------------------------------------------------

Description
-----------
```

HackerOne community member Kaushalendra Dubey (titanrain) reported that
the zone banner-linking page did not cast the keys of the submitted
banner-selection array to integers. A manager, or a website user with
permission to link banners to zones, who owned the selected website and
zone could place SQL in an array key, which was concatenated unquoted
into the banner-lookup query. This allowed time-based blind SQL
injection as the application's database account. The single-banner link
path on the same page was already integer-constrained and was not affected.

```
Resolution
----------
```

Zone banner linking now accepts only positive integer keys in the
banner-selection array; any other key is discarded before the value
reaches the data-access layer, so a crafted key can no longer alter the
lookup query.

```
References
----------
https://hackerone.com/reports/4228805
https://github.com/revive-adserver/revive-adserver/commit/5cdfc648e
https://cwe.mitre.org/data/definitions/89.html

========================================================================
2. Reflected XSS through delivery macro re-injection
========================================================================
Vulnerability Type:    CWE-79: Cross-site Scripting
CVE-ID:                CVE-2026-133208
Risk level:            Medium
CVSS Base Score:       6.1
CVSS Vector:           CVSS:3.0/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N
------------------------------------------------------------------------

Description
-----------
```

HackerOne community member Ahmed Najeh (im4x) reported a reflected XSS
vulnerability through macro re-injection in the ad-delivery engine. An
unauthenticated attacker could place a macro token in the source or
target request parameter and supply malicious markup through the referer
parameter. Macro substitution could then insert unescaped markup into
generated banner output after the initial input encoding. A visitor
following a crafted delivery URL could execute attacker-controlled
JavaScript in the delivery origin. Exploitation requires an active
banner but does not require its template to contain the referer macro.

```
Resolution
----------
```

Source values are now URL-encoded in impression beacon URLs, and
request-supplied targets are restricted to ASCII letters, digits and
underscores. Macro replacement uses a single pass, preventing inserted
values from being interpreted as further macro instructions. The legacy
referer macro output is unchanged.

```
References
----------
https://hackerone.com/reports/4195061
https://github.com/revive-adserver/revive-adserver/commit/5e53d28d8
https://github.com/revive-adserver/revive-adserver/commit/0d2465cc3
https://cwe.mitre.org/data/definitions/79.html

========================================================================
3. Cross-advertiser tracker association exposes tracker metadata
========================================================================
Vulnerability Type:    CWE-284: Improper Access Control
CVE-ID:                CVE-2026-133202
Risk level:            Medium
CVSS Base Score:       5.4
CVSS Vector:           CVSS:3.0/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:L/A:N
------------------------------------------------------------------------

Description
-----------
```

HackerOne community member Marcio Carvalho reported that a manager with
access to two advertisers could link a tracker owned by one advertiser
to a campaign owned by the other. The tracker-campaign page checked
access to each object but did not compare their actual owners. The
invalid association was persisted and processed for conversions, causing
the first advertiser's tracker name and ID to appear in the second
advertiser's restricted conversion report. Access to tracker reports or
other data across agency boundaries was not demonstrated.

```
Resolution
----------
```

The tracker-campaign page now checks that the selected tracker's actual
advertiser matches the advertiser in the campaign context before it
accepts an association.

```
References
----------
https://hackerone.com/reports/4211442
https://github.com/revive-adserver/revive-adserver/commit/07513dca6
https://cwe.mitre.org/data/definitions/284.html

========================================================================
4. Cross-tracker conversion-variable injection can suppress conversions
========================================================================
Vulnerability Type:    CWE-284: Improper Access Control
CVE-ID:                CVE-2026-133203
Risk level:            Medium
CVSS Base Score:       5.3
CVSS Vector:           CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N
------------------------------------------------------------------------

Description
-----------
```

HackerOne community member Prakhar Porwal reported that an
unauthenticated caller could submit a variable for one tracker while
naming a conversion produced by another tracker. The public
variable-logging endpoint did not verify that the conversion belonged to
the supplied tracker, and maintenance attached queued values using only
the conversion ID and server identifier. A unique variable from the
first tracker could then be attached to the second tracker's conversion
and cause it to be marked as a duplicate, excluding it from conversion
reports. Values submitted for a tracker's own conversions remain
client-supplied by design.

```
Resolution
----------
```

Variable logging now verifies that the named conversion belongs to the
supplied tracker. Maintenance migrates a queued variable value only when
the variable belongs to the conversion's tracker, and duplicate
detection applies the same check to values already migrated.

```
References
----------
https://hackerone.com/reports/4215622
https://github.com/revive-adserver/revive-adserver/commit/56be2bd0d
https://github.com/revive-adserver/revive-adserver/commit/cc514c53e
https://cwe.mitre.org/data/definitions/284.ht...