---
title: APPLE-SA-12-14-2026-5 macOS Sequoia 15.8.4
url: https://seclists.org/fulldisclosure/2026/Dec/27
source: Full Disclosure
date: 2026-12-15
fetch_date: 2026-12-16T13:05:45.497068
---

# APPLE-SA-12-14-2026-5 macOS Sequoia 15.8.4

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

[![Previous](/images/left-icon-16x16.png)](26)
[By Date](date.html#27)
[![Next](/images/right-icon-16x16.png)](28)

[![Previous](/images/left-icon-16x16.png)](26)
[By Thread](index.html#27)
[![Next](/images/right-icon-16x16.png)](28)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-14-2026-5 macOS Sequoia 15.8.4

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 14 Dec 2026 18:03:51 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-14-2026-5 macOS Sequoia 15.8.4

macOS Sequoia 15.8.4 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150145.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

Accounts
Available for: macOS Sequoia
Impact: An app may be able to access sensitive user data
Description: An authorization issue was addressed with improved state
management.
CVE-2026-145419: Mo7 Dawoud

AirPlay
Available for: macOS Sequoia
Impact: An app may be able to gain root privileges
Description: This issue was addressed with improved checks.
CVE-2026-112439: Andreas Jaegersberger & Ro Achterberg of Nosebeard Labs

AirPort
Available for: macOS Sequoia
Impact: An app may be able to overwrite arbitrary files
Description: This issue was addressed with improved handling of
symlinks.
CVE-2026-132306: wdszzml and Atuin Automated Vulnerability Discovery
Engine

APFS
Available for: macOS Sequoia
Impact: An app may be able to cause unexpected system termination or
corrupt kernel memory
Description: An out-of-bounds write was addressed with improved input
validation.
CVE-2026-113928: Jacob Hazak from Zero-Defense Labs

APFS
Available for: macOS Sequoia
Impact: An app may be able to cause unexpected system termination
Description: An integer overflow was addressed with improved input
validation.
CVE-2026-145376: Thanatos Tian (HKPolyU) & wgg with Diffract, HOJIN SEO

APFS
Available for: macOS Sequoia
Impact: An app may be able to cause unexpected system termination or
write kernel memory
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-112412: Thanatos Tian (HKPolyU) & wgg with Diffract

App Store
Available for: macOS Sequoia
Impact: Processing maliciously crafted web content may lead to
unexpected behavior
Description: An authorization issue was addressed with improved state
management.
CVE-2026-132404: ZeroClicks.ai Lab

Apple Software Restore
Available for: macOS Sequoia
Impact: A malicious app may be able to break out of its sandbox
Description: A buffer overflow was addressed with improved bounds
checking.
CVE-2026-145385: Thanatos Tian (HKPolyU) & wgg with Diffract, Tristan
Madani (@TristanInSec) from Talence Security

AppleFSCompression
Available for: macOS Sequoia
Impact: An app may be able to disclose kernel memory
Description: An out-of-bounds read issue existed that led to the
disclosure of kernel memory. This was addressed with improved input
validation.
CVE-2026-65387: Narendra Singh (@_3P1C), Tucker Willenborg, Jakob Pammer

AppleJPEG
Available for: macOS Sequoia
Impact: Processing a maliciously crafted image may lead to unexpected
app termination
Description: A buffer overflow was addressed with improved bounds
checking.
CVE-2026-132427: Juan Pablo Lopez Yacubian, Kwak Kiyong (@Pwnkai23),
Song Nuri, Mateusz Jurczyk of Google Project Zero

AppleJPEG
Available for: macOS Sequoia
Impact: Processing a maliciously crafted image may lead to unexpected
app termination
Description: An integer overflow was addressed with improved input
validation.
CVE-2026-132424: Mateusz Jurczyk of Google Project Zero

AppleJPEG
Available for: macOS Sequoia
Impact: Processing a maliciously crafted image may lead to unexpected
app termination
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132426: Mateusz Jurczyk of Google Project Zero

AppleRAID
Available for: macOS Sequoia
Impact: Mounting a malicious disk image may cause unexpected system
termination
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-43761: Jordy Zomer (@pwningsystems), Richard Zana, Lyutoon,
lokerxx, Narendra Singh (@_3P1C), George Stergiopoulos, InfoSec lab,
Athens University of Economics and Business, Greece, Aswin Kumar
Gokulakannan

Audio
Available for: macOS Sequoia
Impact: An app may be able to cause unexpected system termination or
corrupt process memory
Description: An out-of-bounds write was addressed with improved input
validation.
CVE-2026-112422: Nathaniel Oh (@calysteon)

Audio
Available for: macOS Sequoia
Impact: An app may be able to access sensitive user data
Description: A permissions issue was addressed with additional
restrictions.
CVE-2026-65386: Jakob Pammer

Audio
Available for: macOS Sequoia
Impact: An attacker on the local network may be able to disclose process
memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-112528: Nathaniel Oh (@calysteon)

Audio
Available for: macOS Sequoia
Impact: An app may be able to cause unexpected process termination or
disclose process memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-112527: Nathaniel Oh (@calysteon)

Audio
Available for: macOS Sequoia
Impact: An app may be able to disclose process memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132350: Meta Red Team X - Nik Tsytsarkin, Piotr Jerzy Duszynski

Audio
Available for: macOS Sequoia
Impact: An app may be able to break out of its sandbox
Description: An issue existed within the path validation logic for
symlinks. This issue was addressed with improved path sanitization.
CVE-2026-132337: Ye Zhang (@VAR10CK), 军 谢, Wojciech Regula of SecuRing
(wojciechregula.blog), Lyutoon

Audio
Available for: macOS Sequoia
Impact: Processing a maliciously crafted audio file may disclose
restricted memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
CVE-2026-132349: r3pwnx (@r3pwnx), ret2happy, Hcamael and 章鱼哥@aipy
(aipyaipy.com)

AVEVideoEncoder
Available for: macOS Sequoia
Impact: An app may be able to cause unexpected system termination
Description: An integer overflow was addressed with improved input
validation.
CVE-2026-132485: Hcamael and 章鱼哥@aipy (aipyaipy.com)

AVEVideoEncoder
Available for: macOS Sequoia
Impact: An app may be able to cause unexpected system termination
Description: A stack overflow was addressed with improved input
validation.
CVE-2026-132533: Bent Jung of VMRay, Hcamael and 章鱼哥@aipy
(aipyaipy.com), Narendra Singh (@_3P1C)

AVEVideoEncoder
Available for: macOS Sequoia
Impact: An app may be able to cause a denial-of-service
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-132343: greenbynox, Narendra Singh (@_3P1C)

AVEVideoEncoder
Available for: macOS Sequoia
Impact: An app may be able to cause unexpected system termination or
corrupt kernel memory
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
CVE-2026-132490: Hcamael and 章鱼哥@aipy (aipyaipy.com)

AVEVideoEncoder
Available for: macOS Sequoia
Impact: An app may be able to cause unexpected system termination or
write kernel memory
Description: An out-of-bounds write issue was addressed with improved
input validation.
CVE-2026-...