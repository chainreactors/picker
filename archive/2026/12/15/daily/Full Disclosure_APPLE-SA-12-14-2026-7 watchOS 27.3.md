---
title: APPLE-SA-12-14-2026-7 watchOS 27.3
url: https://seclists.org/fulldisclosure/2026/Dec/30
source: Full Disclosure
date: 2026-12-15
fetch_date: 2026-12-16T13:05:44.764933
---

# APPLE-SA-12-14-2026-7 watchOS 27.3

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

[![Previous](/images/left-icon-16x16.png)](29)
[By Date](date.html#30)
[![Next](/images/right-icon-16x16.png)](31)

[![Previous](/images/left-icon-16x16.png)](29)
[By Thread](index.html#30)
[![Next](/images/right-icon-16x16.png)](31)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-14-2026-7 watchOS 27.3

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 14 Dec 2026 18:04:00 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-14-2026-7 watchOS 27.3

watchOS 27.3 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150147.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

APFS
Available for: Apple Watch Series 9 and later
Impact: An app may be able to cause unexpected system termination or
corrupt kernel memory
Description: An out-of-bounds write was addressed with improved input
validation.
CVE-2026-113928: Jacob Hazak from Zero-Defense Labs

AppKit
Available for: Apple Watch Series 9 and later
Impact: An app may be able to access sensitive user data
Description: A logic issue was addressed with improved file handling.
CVE-2026-145386: Csaba Fitzl (@theevilbit) of Iru and Gergely Kalman
(@gergely_kalman)

Apple Neural Engine
Available for: Apple Watch Series 9 and later
Impact: An app may be able to cause unexpected system termination
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-132465: Jakob Pammer, Vladislav Shevchenko (Positive
Technologies)

AppleAVD
Available for: Apple Watch Series 9 and later
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-145441: ozgun kultekin, wakefield (wakefield.co)

AppleJPEG
Available for: Apple Watch Series 9 and later
Impact: Processing a maliciously crafted image may lead to unexpected
app termination
Description: A buffer overflow was addressed with improved bounds
checking.
CVE-2026-132427: Juan Pablo Lopez Yacubian, Kwak Kiyong (@Pwnkai23),
Song Nuri, Mateusz Jurczyk of Google Project Zero

AppleMobileFileIntegrity
Available for: Apple Watch Series 9 and later
Impact: An app may be able to gain elevated privileges
Description: A logic issue was addressed with improved checks.
CVE-2026-132369: Kun Peeks (@SwayZGl1tZyyy)

Audio
Available for: Apple Watch Series 9 and later
Impact: An app may be able to disclose process memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132350: Meta Red Team X - Nik Tsytsarkin, Piotr Jerzy Duszynski

Audio
Available for: Apple Watch Series 9 and later
Impact: Processing a maliciously crafted audio file may disclose
restricted memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132349: Hcamael and 章鱼哥@aipy (aipyaipy.com), r3pwnx (@r3pwnx),
ret2happy

Audio
Available for: Apple Watch Series 9 and later
Impact: Processing a maliciously crafted audio file may lead to memory
corruption
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-145427: Ashish Kunwar, ret2happy, Meta Red Team X - Nik
Tsytsarkin

AVEVideoEncoder
Available for: Apple Watch Series 9 and later
Impact: An app may be able to cause unexpected system termination or
corrupt kernel memory
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-132490: Hcamael and 章鱼哥@aipy (aipyaipy.com)

BackBoardServices
Available for: Apple Watch Series 9 and later
Impact: An unprivileged app may be able to log keystrokes in other apps
including those using secure input mode
Description: A logic issue was addressed with improved validation.
CVE-2026-145401: Apple

BOM
Available for: Apple Watch Series 9 and later
Impact: Extracting a maliciously crafted archive may lead to unexpected
modification of file permissions
Description: A permissions issue was addressed with improved path
validation.
CVE-2026-132549: Apple

BOM
Available for: Apple Watch Series 9 and later
Impact: Processing a maliciously crafted file may lead to unexpected app
termination or corrupt process memory
Description: A memory corruption issue was addressed with improved
memory handling.
CVE-2026-132524: Apple

Compression
Available for: Apple Watch Series 9 and later
Impact: An app may be able to disclose kernel memory
Description: A memory initialization issue was addressed with improved
memory handling.
CVE-2026-132470: Apple, an anonymous researcher
CVE-2026-112411: Tucker Willenborg

CoreAccessories
Available for: Apple Watch Series 9 and later
Impact: An app may be able to cause unexpected system termination or
corrupt process memory
Description: A heap buffer overflow was addressed with improved bounds
checking.
CVE-2026-132467: Apple, Jonghoon Han (Aegis), Harrison Schmidt, Andrey
Chernykh

CoreAnimation
Available for: Apple Watch Series 9 and later
Impact: An app may be able to capture a user's screen
Description: An authorization issue was addressed with improved state
management.
CVE-2026-145436: Soh Satoh (@soh_satoh)

CoreAudio
Available for: Apple Watch Series 9 and later
Impact: An app may be able to cause unexpected system termination or
corrupt process memory
Description: The issue was addressed with improved memory handling.
CVE-2026-113920: Surej Sekhar

CoreGraphics
Available for: Apple Watch Series 9 and later
Impact: Processing a maliciously crafted file may lead to unexpected app
termination
Description: An integer overflow was addressed with improved input
validation.
CVE-2026-114001: Meta Product Security, Substrate

CoreGraphics
Available for: Apple Watch Series 9 and later
Impact: Processing maliciously crafted web content may result in the
disclosure of process memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-145398: Apple

CoreMedia
Available for: Apple Watch Series 9 and later
Impact: An app may be able to cause unexpected process termination or
disclose process memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132418: Hcamael and 章鱼哥@aipy (aipyaipy.com)

CoreMedia
Available for: Apple Watch Series 9 and later
Impact: Processing a maliciously crafted media file may lead to
disclosure of process memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-145400: Meta Red Team X - Nik Tsytsarkin, Andrew Calvano of
Meta Product Security

CoreMedia Playback
Available for: Apple Watch Series 9 and later
Impact: Processing a maliciously crafted media file may lead to
disclosure of process memory
Description: An uninitialized memory issue was addressed with improved
memory initialization.
CVE-2026-132531: Meta Red Team X - Nik Tsytsarkin

CoreSpeech
Available for: Apple Watch Series 9 and later
Impact: An app may be able to bypass Privacy preferences
Description: An authorization issue was addressed with improved state
management.
CVE-2026-145439: Apple

Game Center
Available for: Apple Watch Series 9 and later
Impact: An app may be able to access sensitive user data
Description: An issue in code signature validation was addressed with
improved checks.
CVE-2026-132445: onetwo, Eine Tasse Kaffee

Game Center
Available for: Apple Watch Series 9 and later
Imp...