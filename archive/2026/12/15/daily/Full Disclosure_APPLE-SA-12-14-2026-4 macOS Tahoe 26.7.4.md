---
title: APPLE-SA-12-14-2026-4 macOS Tahoe 26.7.4
url: https://seclists.org/fulldisclosure/2026/Dec/28
source: Full Disclosure
date: 2026-12-15
fetch_date: 2026-12-16T13:05:45.241856
---

# APPLE-SA-12-14-2026-4 macOS Tahoe 26.7.4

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

[![Previous](/images/left-icon-16x16.png)](27)
[By Date](date.html#28)
[![Next](/images/right-icon-16x16.png)](29)

[![Previous](/images/left-icon-16x16.png)](27)
[By Thread](index.html#28)
[![Next](/images/right-icon-16x16.png)](29)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-14-2026-4 macOS Tahoe 26.7.4

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 14 Dec 2026 18:03:48 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-14-2026-4 macOS Tahoe 26.7.4

macOS Tahoe 26.7.4 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150144.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

Accounts
Available for: macOS Tahoe
Impact: An app may be able to access sensitive user data
Description: An authorization issue was addressed with improved state
management.
CVE-2026-145419: Mo7 Dawoud

AirPlay
Available for: macOS Tahoe
Impact: An app may be able to gain root privileges
Description: This issue was addressed with improved checks.
CVE-2026-112439: Andreas Jaegersberger & Ro Achterberg of Nosebeard Labs

AirPort
Available for: macOS Tahoe
Impact: An app may be able to overwrite arbitrary files
Description: This issue was addressed with improved handling of
symlinks.
CVE-2026-132306: wdszzml and Atuin Automated Vulnerability Discovery
Engine

APFS
Available for: macOS Tahoe
Impact: An app may be able to cause unexpected system termination or
corrupt kernel memory
Description: An out-of-bounds write was addressed with improved input
validation.
CVE-2026-113928: Jacob Hazak from Zero-Defense Labs

APFS
Available for: macOS Tahoe
Impact: An app may be able to cause unexpected system termination
Description: An integer overflow was addressed with improved input
validation.
CVE-2026-145376: Thanatos Tian (HKPolyU) & wgg with Diffract, HOJIN SEO

App Store
Available for: macOS Tahoe
Impact: An app may be able to elevate privileges
Description: A logic issue was addressed with improved checks.
CVE-2026-132554: Claudio Bozzato and Francesco Benvenuto of Cisco Talos

App Store
Available for: macOS Tahoe
Impact: Processing maliciously crafted web content may lead to
unexpected behavior
Description: An authorization issue was addressed with improved state
management.
CVE-2026-132404: ZeroClicks.ai Lab

Apple Software Restore
Available for: macOS Tahoe
Impact: A malicious app may be able to break out of its sandbox
Description: A buffer overflow was addressed with improved bounds
checking.
CVE-2026-145385: Thanatos Tian (HKPolyU) & wgg with Diffract, Tristan
Madani (@TristanInSec) from Talence Security

AppleFSCompression
Available for: macOS Tahoe
Impact: An app may be able to disclose kernel memory
Description: An out-of-bounds read issue existed that led to the
disclosure of kernel memory. This was addressed with improved input
validation.
CVE-2026-65387: Narendra Singh (@_3P1C), Tucker Willenborg, Jakob Pammer

AppleJPEG
Available for: macOS Tahoe
Impact: Processing a maliciously crafted image may lead to unexpected
app termination
Description: A buffer overflow was addressed with improved bounds
checking.
CVE-2026-132427: Juan Pablo Lopez Yacubian, Kwak Kiyong (@Pwnkai23),
Song Nuri, Mateusz Jurczyk of Google Project Zero

AppleJPEG
Available for: macOS Tahoe
Impact: Processing a maliciously crafted image may lead to unexpected
app termination
Description: An integer overflow was addressed with improved input
validation.
CVE-2026-132424: Mateusz Jurczyk of Google Project Zero

AppleJPEG
Available for: macOS Tahoe
Impact: Processing a maliciously crafted image may lead to unexpected
app termination
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132426: Mateusz Jurczyk of Google Project Zero

AppleRAID
Available for: macOS Tahoe
Impact: Mounting a malicious disk image may cause unexpected system
termination
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-43761: Jordy Zomer (@pwningsystems), Richard Zana, Lyutoon,
lokerxx, Narendra Singh (@_3P1C), George Stergiopoulos, InfoSec lab,
Athens University of Economics and Business, Greece, Aswin Kumar
Gokulakannan

Audio
Available for: macOS Tahoe
Impact: An app may be able to disclose process memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132350: Meta Red Team X - Nik Tsytsarkin, Piotr Jerzy Duszynski

Audio
Available for: macOS Tahoe
Impact: An app may be able to break out of its sandbox
Description: An issue existed within the path validation logic for
symlinks. This issue was addressed with improved path sanitization.
CVE-2026-132337: Ye Zhang (@VAR10CK), 军 谢, Wojciech Regula of SecuRing
(wojciechregula.blog), Lyutoon

Audio
Available for: macOS Tahoe
Impact: Processing a maliciously crafted audio file may disclose
restricted memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132349: r3pwnx (@r3pwnx), ret2happy, Hcamael and 章鱼哥@aipy
(aipyaipy.com)

AVEVideoEncoder
Available for: macOS Tahoe
Impact: An app may be able to cause unexpected system termination
Description: An integer overflow was addressed with improved input
validation.
CVE-2026-132485: Hcamael and 章鱼哥@aipy (aipyaipy.com)

AVEVideoEncoder
Available for: macOS Tahoe
Impact: An app may be able to cause a denial-of-service
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-132343: greenbynox, Narendra Singh (@_3P1C)

AVEVideoEncoder
Available for: macOS Tahoe
Impact: An app may be able to cause unexpected system termination
Description: A stack overflow was addressed with improved input
validation.
CVE-2026-132533: Bent Jung of VMRay, Hcamael and 章鱼哥@aipy
(aipyaipy.com), Narendra Singh (@_3P1C)

AVEVideoEncoder
Available for: macOS Tahoe
Impact: An app may be able to cause unexpected system termination or
corrupt kernel memory
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-132490: Hcamael and 章鱼哥@aipy (aipyaipy.com)

AVEVideoEncoder
Available for: macOS Tahoe
Impact: An app may be able to cause unexpected system termination or
write kernel memory
Description: An out-of-bounds write issue was addressed with improved
input validation.
CVE-2026-145426: Franco Belman at Blackwing Intelligence, Anna Groza
(@pwnlambda) of Calif.io

Bluetooth
Available for: macOS Tahoe
Impact: An app may be able to cause unexpected system termination
Description: A type confusion issue was addressed with improved checks.
CVE-2026-112591: Apple, Alfredo Pesoli (@__rev) via Bynario Atlas
(bynar.io), Kun Peeks (@SwayZGl1tZyyy), 재영 정

Bluetooth
Available for: macOS Tahoe
Impact: An app may be able to cause unexpected system termination or
corrupt kernel memory
Description: A use-after-free issue was addressed with improved memory
management.
CVE-2026-112592: Apple, Drin Raci of sentry.security, 재영 정, Marco
Schmitt, an anonymous researcher

Bluetooth
Available for: macOS Tahoe
Impact: An app may be able to gain root privileges
Description: This issue was addressed with additional entitlement
checks.
CVE-2026-132464: Maher Azzouzi, 김도현, silo, Andrey Chernykh

Bluetooth
Available for: macOS Tahoe
Impact: An attacker on the local network may cause an unexpected app
termination
Description: A t...