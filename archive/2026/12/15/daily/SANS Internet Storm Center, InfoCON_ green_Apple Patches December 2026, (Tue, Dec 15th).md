---
title: Apple Patches December 2026, (Tue, Dec 15th)
url: https://isc.sans.edu/diary/rss/33626
source: SANS Internet Storm Center, InfoCON: green
date: 2026-12-15
fetch_date: 2026-12-16T13:05:51.299839
---

# Apple Patches December 2026, (Tue, Dec 15th)

# [Internet Storm Center](/)

[Sign In](/login.html)
[Sign Up](/register.html)

Handler on Duty:

Threat Level: [green](/infocon.html)

* [previous](/diary/33622)
* [next](/diary/33628)

Click [HERE](https://www.sans.org/profiles/dr-johannes-ullrich) to learn more about classes Johannes is teaching for SANS

# [Apple Patches December 2026](/forums/diary/Apple%2BPatches%2BDecember%2B2026/33626/)

**Published**: 2026-12-15. **Last Updated**: 2026-12-15 13:33:19 UTC
**by** [Johannes Ullrich](https://isc.sans.edu/handler_list.html#johannes-ullrich) (Version: 1)

[0 comment(s)](/diary/Apple%2BPatches%2BDecember%2B2026/33626/#comments)

Apple today released another update across its entire OS ecosystem. This update fixes 331 different vulnerabilities. None of the vulnerabilities are labeled as already exploited.

In recent days, details about a new iOS sandbox escape vulnerability, also known as the "hotd0g" vulnerability, were released. It does not look like this vulnerability is addressed in this update. There are a few additional sandbox escape issues this update fixes, and it is always possible that "hotd0g" is included in one of them.

While recent Apple updates did show an increase in the number of vulnerabilities patched, the increase is still much more muted compared to other patch releases, for example, Microsoft.

![](https://isc.sans.edu/diaryimages/images/applepatchesdec2026.png)

The graph shows the number of vulnerabilities patched each year (2024-2026). It shows an increase, but not as much of an increase as we have seen from other vendors.

| iOS 27.3 and iPadOS 27.3 | iOS 26.7.4 and iPadOS 26.7.4 | macOS Golden Gate 27.3 | macOS Tahoe 26.7.4 | macOS Sequoia 15.8.4 | tvOS 27.3 | watchOS 27.3 | visionOS 27.3 | Safari 27.3 | Xcode 27.3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **CVE-2026-112411:** An app may be able to disclose kernel memory.  Affects Compression | | | | | | | | | |
| x |  | x |  |  | x | x | x |  |  |
| **CVE-2026-112412:** An app may be able to cause unexpected system termination or write kernel memory.  Affects APFS | | | | | | | | | |
|  |  |  |  | x |  |  |  |  |  |
| **CVE-2026-112419:** Processing a maliciously crafted image may result in disclosure of process memory.  Affects ImageIO | | | | | | | | | |
|  | x |  | x |  |  |  |  |  |  |
| **CVE-2026-112420:** An app may be able to access sensitive user data.  Affects Photos Storage | | | | | | | | | |
|  |  |  | x | x |  |  |  |  |  |
| **CVE-2026-112422:** An app may be able to cause unexpected system termination or corrupt process memory.  Affects Audio | | | | | | | | | |
|  |  |  |  | x |  |  |  |  |  |
| **CVE-2026-112431:** An app may be able to gain root privileges.  Affects SharedFileList | | | | | | | | | |
|  |  |  | x | x |  |  |  |  |  |
| **CVE-2026-112435:** Processing a maliciously crafted image may lead to unexpected process termination.  Affects ImageIO | | | | | | | | | |
|  | x |  | x | x |  |  |  |  |  |
| **CVE-2026-112436:** An app may be able to break out of its sandbox.  Affects LaunchServices | | | | | | | | | |
|  |  |  | x | x |  |  |  |  |  |
| **CVE-2026-112439:** An app may be able to gain root privileges.  Affects AirPlay | | | | | | | | | |
|  |  |  | x | x |  |  |  |  |  |
| **CVE-2026-112445:** An app may be able to gain root privileges.  Affects libxpc | | | | | | | | | |
|  |  |  | x | x |  |  |  |  |  |
| **CVE-2026-112450:** Processing a maliciously crafted image may corrupt process memory.  Affects ImageIO | | | | | | | | | |
|  | x |  | x | x |  |  |  |  |  |
| **CVE-2026-112452:** Processing a maliciously crafted image may result in disclosure of process memory.  Affects ImageIO | | | | | | | | | |
|  | x |  | x | x |  |  |  |  |  |
| **CVE-2026-112458:** A malicious app may be able to break out of its sandbox.  Affects Printing | | | | | | | | | |
|  |  |  | x | x |  |  |  |  |  |
| **CVE-2026-112460:** An app may be able to access sensitive user data.  Affects Maps | | | | | | | | | |
|  |  |  | x | x |  |  |  |  |  |
| **CVE-2026-112461:** Processing a maliciously crafted 3D model may lead to memory corruption.  Affects Model I/O | | | | | | | | | |
|  | x |  |  |  |  |  |  |  |  |
| **CVE-2026-112463:** Processing a maliciously crafted image may corrupt process memory.  Affects ImageIO | | | | | | | | | |
|  | x |  | x | x |  |  |  |  |  |
| **CVE-2026-112489:** A remote attacker may be able to cause unexpected system termination.  Affects Kernel | | | | | | | | | |
|  |  |  | x |  |  |  |  |  |  |
| **CVE-2026-112490:** An attacker on the local network may be able to cause a denial-of-service.  Affects Kernel | | | | | | | | | |
|  | x |  | x | x |  |  |  |  |  |
| **CVE-2026-112509:** Processing a maliciously crafted image may result in disclosure of process memory.  Affects ImageIO | | | | | | | | | |
|  |  |  |  | x |  |  |  |  |  |
| **CVE-2026-112527:** An app may be able to cause unexpected process termination or disclose process memory.  Affects Audio | | | | | | | | | |
|  |  |  |  | x |  |  |  |  |  |
| **CVE-2026-112528:** An attacker on the local network may be able to disclose process memory.  Affects Audio | | | | | | | | | |
|  |  |  |  | x |  |  |  |  |  |
| **CVE-2026-112549:** An app may be able to cause unexpected system termination or write kernel memory.  Affects Kernel | | | | | | | | | |
|  | x |  | x | x |  |  |  |  |  |
| **CVE-2026-112564:** An app may be able to fingerprint the user.  Affects IOKit | | | | | | | | | |
|  | x |  |  |  |  |  |  |  |  |
| **CVE-2026-112573:** An app may be able to identify what other apps a user has installed.  Affects GlobalPreferences | | | | | | | | | |
|  | x |  | x | x |  |  |  |  |  |
| **CVE-2026-112574:** A malicious app may be able to break out of its sandbox.  Affects Wallet | | | | | | | | | |
|  |  |  | x | x |  |  |  |  |  |
| **CVE-2026-112578:** An app may be able to gain root privileges.  Affects IOKit | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112579:** Adding a malicious printer on the local network may lead to arbitrary code execution.  Affects CUPS | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112580:** A remote attacker may be able to cause a denial-of-service.  Affects Mail | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112581:** An app may be able to disclose kernel memory.  Affects Kernel | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112583:** An app may be able to cause unexpected system termination or corrupt kernel memory.  Affects IOGPUFamily | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112584:** An app may be able to disclose kernel memory.  Affects Kernel | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112586:** Connecting to a malicious Xsan server may cause unexpected system termination or corrupt kernel memory.  Affects Xsan | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112587:** An app may be able to cause unexpected system termination or corrupt kernel memory.  Affects Xsan | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112588:** An app may be able to cause unexpected system termination or corrupt kernel memory.  Affects Kernel | | | | | | | | | |
|  |  |  | x | x |  |  |  |  |  |
| **CVE-2026-112589:** An app may be able to gain root privileges.  Affects StorageKit | | | | | | | | | |
|  |  | x |  |  |  |  |  |  |  |
| **CVE-2026-112590:** An app may be able to cause a denial-of-service.  Affects Heimdal | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112591:** An app may be able to cause unexpected system termination.  Affects Bluetooth | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112592:** An app may be able to cause unexpected system termination or corrupt kernel memory.  Affects Bluetooth | | | | | | | | | |
|  |  | x | x | x |  |  |  |  |  |
| **CVE-2026-112597:** An unprivileged user m...