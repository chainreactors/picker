---
title: APPLE-SA-12-14-2026-3 macOS Golden Gate 27.3
url: https://seclists.org/fulldisclosure/2026/Dec/26
source: Full Disclosure
date: 2026-12-15
fetch_date: 2026-12-16T13:05:45.784859
---

# APPLE-SA-12-14-2026-3 macOS Golden Gate 27.3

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

[![Previous](/images/left-icon-16x16.png)](25)
[By Date](date.html#26)
[![Next](/images/right-icon-16x16.png)](27)

[![Previous](/images/left-icon-16x16.png)](24)
[By Thread](index.html#26)
[![Next](/images/right-icon-16x16.png)](27)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-14-2026-3 macOS Golden Gate 27.3

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 14 Dec 2026 18:03:44 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-14-2026-3 macOS Golden Gate 27.3

macOS Golden Gate 27.3 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150143.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

AirPort
Available for: macOS Golden Gate
Impact: An app may be able to overwrite arbitrary files
Description: This issue was addressed with improved handling of
symlinks.
CVE-2026-132306: wdszzml and Atuin Automated Vulnerability Discovery
Engine

Analytics
Available for: macOS Golden Gate
Impact: A malicious app may be able to break out of its sandbox
Description: A parsing issue in the handling of directory paths was
addressed with improved path validation.
CVE-2026-132410: Csaba Fitzl (@theevilbit) of Iru

APFS
Available for: macOS Golden Gate
Impact: An app may be able to cause unexpected system termination or
corrupt kernel memory
Description: An out-of-bounds write was addressed with improved input
validation.
CVE-2026-113928: Jacob Hazak from Zero-Defense Labs

APFS
Available for: macOS Golden Gate
Impact: Mounting a maliciously crafted disk image may cause unexpected
system termination or corrupt kernel memory
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-132454: Thanatos Tian (HKPolyU) & wgg & 2st with Diffract,
Narendra Singh (@_3P1C)

APFS
Available for: macOS Golden Gate
Impact: An app may be able to cause unexpected system termination
Description: An integer overflow was addressed with improved input
validation.
CVE-2026-145376: HOJIN SEO, Thanatos Tian (HKPolyU) & wgg with Diffract

App Store
Available for: macOS Golden Gate
Impact: An app may be able to elevate privileges
Description: A logic issue was addressed with improved checks.
CVE-2026-132554: Claudio Bozzato and Francesco Benvenuto of Cisco Talos

App Store
Available for: macOS Golden Gate
Impact: Processing maliciously crafted web content may lead to
unexpected behavior
Description: An authorization issue was addressed with improved state
management.
CVE-2026-132404: ZeroClicks.ai Lab

AppKit
Available for: macOS Golden Gate
Impact: An app may be able to access sensitive user data
Description: A logic issue was addressed with improved file handling.
CVE-2026-145386: Csaba Fitzl (@theevilbit) of Iru and Gergely Kalman
(@gergely_kalman)

Apple Neural Engine
Available for: macOS Golden Gate
Impact: An app may be able to cause unexpected system termination
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-132465: Jakob Pammer, Vladislav Shevchenko (Positive
Technologies)

Apple Neural Engine
Available for: macOS Golden Gate
Impact: An app may be able to cause unexpected system termination or
corrupt kernel memory
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-113923: Cieuly Tan, Adrien Sacco, Chris Bailey - Short Circuit,
greenbynox

Apple Neural Engine
Available for: macOS Golden Gate
Impact: An attacker may be able to cause unexpected system termination
or corrupt kernel memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-113918: Aswin Kumar Gokula Kannan

Apple Software Restore
Available for: macOS Golden Gate
Impact: A malicious app may be able to break out of its sandbox
Description: A buffer overflow was addressed with improved bounds
checking.
CVE-2026-145385: Thanatos Tian (HKPolyU) & wgg with Diffract, Tristan
Madani (@TristanInSec) from Talence Security

AppleAVD
Available for: macOS Golden Gate
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-145441: ozgun kultekin, wakefield (wakefield.co)

AppleDouble
Available for: macOS Golden Gate
Impact: An app may be able to break out of its sandbox
Description: A logic issue was addressed with improved checks.
CVE-2026-132307: HajiM and 章鱼哥@aipy (aipyaipy.com)

AppleJPEG
Available for: macOS Golden Gate
Impact: Processing a maliciously crafted image may lead to unexpected
app termination
Description: A buffer overflow was addressed with improved bounds
checking.
CVE-2026-132427: Juan Pablo Lopez Yacubian, Kwak Kiyong (@Pwnkai23),
Song Nuri, Mateusz Jurczyk of Google Project Zero

AppleJPEG
Available for: macOS Golden Gate
Impact: Processing a maliciously crafted image may lead to unexpected
app termination
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132426: Mateusz Jurczyk of Google Project Zero

AppleJPEG
Available for: macOS Golden Gate
Impact: Processing a maliciously crafted image may lead to unexpected
app termination
Description: An integer overflow was addressed with improved input
validation.
CVE-2026-132424: Mateusz Jurczyk of Google Project Zero

AppleMobileFileIntegrity
Available for: macOS Golden Gate
Impact: An app may be able to gain elevated privileges
Description: A logic issue was addressed with improved checks.
CVE-2026-132369: Kun Peeks (@SwayZGl1tZyyy)

AppleRAID
Available for: macOS Golden Gate
Impact: Mounting a malicious disk image may cause unexpected system
termination
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-132364: Drin Raci of sentry.security, Pasquale Scola,
JeongOhKyea of Theori with Xint, 정우 하 (@repz_ret), Jakob Pammer, Niels
Hofmans, Thanatos Tian (HKPolyU) & wgg with Diffract, Tim Michaud
(@TimGMichaud) of Aginor.ai, Kwak Kiyong (@Pwnkai23), Song Nuri, Jay
Patel

Audio
Available for: macOS Golden Gate
Impact: An app may be able to disclose process memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132350: Meta Red Team X - Nik Tsytsarkin, Piotr Jerzy Duszynski

Audio
Available for: macOS Golden Gate
Impact: Processing a maliciously crafted audio file may disclose
restricted memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132349: Hcamael and 章鱼哥@aipy (aipyaipy.com), r3pwnx (@r3pwnx),
ret2happy

Audio
Available for: macOS Golden Gate
Impact: An app may be able to break out of its sandbox
Description: An issue existed within the path validation logic for
symlinks. This issue was addressed with improved path sanitization.
CVE-2026-132337: Ye Zhang (@VAR10CK), 军 谢, Lyutoon, Wojciech Regula of
SecuRing (wojciechregula.blog)

Audio
Available for: macOS Golden Gate
Impact: Processing a maliciously crafted audio file may lead to memory
corruption
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-145427: Ashish Kunwar, ret2happy, Meta Red Team X - Nik
Tsytsarkin

AVEVideoEncoder
Available for: macOS Golden Gate
Impact: An app may be able to cause unexpected system termination
Description: A stack overflow was addressed with improved input
validat...