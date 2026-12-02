---
title: Android Setup Wizard pre-provisioned state escape (Pixel, Samsung, Motorola, others), unpatched, vendor Won't Fix
url: https://seclists.org/fulldisclosure/2026/Dec/3
source: Full Disclosure
date: 2026-12-01
fetch_date: 2026-12-02T23:31:58.328462
---

# Android Setup Wizard pre-provisioned state escape (Pixel, Samsung, Motorola, others), unpatched, vendor Won't Fix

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

[![Previous](/images/left-icon-16x16.png)](2)
[By Date](date.html#3)
[![Next](/images/right-icon-16x16.png)](4)

[![Previous](/images/left-icon-16x16.png)](2)
[By Thread](index.html#3)
[![Next](/images/right-icon-16x16.png)](4)

![](/shared/images/nst-icons.svg#search)

# Android Setup Wizard pre-provisioned state escape (Pixel, Samsung, Motorola, others), unpatched, vendor Won't Fix

---

*From*: Major Johnson <majorjayyy1 () gmail com>
*Date*: Thu, 26 Nov 2026 09:31:03 -0800

---

```
Hi all,

I'm publishing research on escaping the Android Setup Wizard (OOBE) before
a device is provisioned. Google closed my report as Won't Fix, and current
retail devices are still affected.

Summary
On a new or factory-reset device, three independent entry vectors leave the
device in a pre-provisioned state (user_setup_complete=0,
device_provisioned=0) with interactive access. From there, APKs can be
installed and run, permissions granted, and the launcher reached. The apps
survive a reboot, and the device returns to a normal-looking Welcome screen
with no warning to the next user. No root, bootloader unlock, ADB or
developer options are needed.

Entry vectors
1. Invalid EMM provisioning QR code: the enrollment failure page leads
through Help & feedback and the share sheet to Chrome.
2. "Set up using another device": a lock screen can be set before
provisioning, giving Quick Settings and then the launcher.
3. PUK-locked SIM: the lock screen appears during setup, with the same
result.

Demonstrated impact
- Apps implanted before setup on sealed or resold devices, hidden in
Private Space or a work profile
- Persistent carrier-lock circumvention without unlocking the bootloader
- Partial FRP bypass on an FRP-locked device
- Repair Mode access before setup

Affected (tested)
Google Pixel, Samsung (One UI 7 and 8), Motorola, TCL, OnePlus, Sony,
Nothing and Oppo, Android 14 through 17. Vector 1 sits in shared
provisioning code and reproduced on every device I tested that offers QR
enrollment. It last reproduced in November 2026 on a retail Pixel 11 Pro
Fold and Galaxy Z Fold 8.

Timeline
2025-07-29 Vector 1 reported to Google Android VRP (434909818)
2025-08-13 Vector 2 reported (438558569), later closed as Duplicate
2025-08-19 Vector 3 reported (439921166), closed Won't Fix (NSBC)
2025-09-15 Combined report filed (444763720), closed as Duplicate
2026-11-25 434909818 rated Moderate, closed Won't Fix (Infeasible). I told
Google I would publish.
2026-11-26 Public disclosure

No CVE has been assigned.

Mitigation
Factory-reset any new, used or refurbished device yourself before first
use, even if it arrives sealed. An app installed before setup survives a
reboot but not a factory reset. Resellers and IT teams shouldn't treat a
device sitting at the Welcome screen as proof that it's clean.

The full write-up, with reproduction steps, QR payloads, tested builds and
the vendor correspondence, is here:
https://github.com/Majorjayyy1/android-preprovision-escape

Major Johnson IV
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](2)
[By Date](date.html#3)
[![Next](/images/right-icon-16x16.png)](4)

[![Previous](/images/left-icon-16x16.png)](2)
[By Thread](index.html#3)
[![Next](/images/right-icon-16x16.png)](4)

### Current thread:

* **Android Setup Wizard pre-provisioned state escape (Pixel, Samsung, Motorola, others), unpatched, vendor Won't Fix** *Major Johnson (Dec 01)*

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