---
title: APPLE-SA-12-14-2026-9 Safari 27.3
url: https://seclists.org/fulldisclosure/2026/Dec/32
source: Full Disclosure
date: 2026-12-15
fetch_date: 2026-12-16T13:05:44.272055
---

# APPLE-SA-12-14-2026-9 Safari 27.3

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

[![Previous](/images/left-icon-16x16.png)](31)
[By Date](date.html#32)
[![Next](/images/right-icon-16x16.png)](33)

[![Previous](/images/left-icon-16x16.png)](31)
[By Thread](index.html#32)
[![Next](/images/right-icon-16x16.png)](33)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-14-2026-9 Safari 27.3

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 14 Dec 2026 18:04:05 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-14-2026-9 Safari 27.3

Safari 27.3 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150149.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

libxslt
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: A double free issue was addressed with improved memory
management.
WebKit Bugzilla: 330608
CVE-2026-125350: Luc From Noventiq RedTeam, Ben Sparks, an anonymous
researcher

Safari Downloads
Available for: macOS Sequoia and macOS Tahoe
Impact: An app may bypass Gatekeeper checks
Description: A logic issue was addressed with improved checks.
CVE-2026-132374: Pasquale Scola

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: An attacker with arbitrary read and write capability may be able
to bypass Pointer Authentication
Description: The issue was addressed with improved memory protection.
WebKit Bugzilla: 325964
CVE-2026-132361: HexRabbit (@h3xr4bb1t) and NiNi (@terrynini38514) of
DEVCORE Research Team

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Maliciously crafted web content may violate iframe sandboxing
policy
Description: A logic issue was addressed with improved state management.
WebKit Bugzilla: 326965
CVE-2026-145416: AMRN Tech, 杉山 壮太

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: A malicious website may exfiltrate data cross-origin
Description: A cross-origin issue was addressed with improved tracking
of security origins.
WebKit Bugzilla: 327580
CVE-2026-145424: Yeongsik Moon, Leonardo Souza, Ozgun Kultekin of
wakefield (wakefield.co), hamayanhamayan

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: A use-after-free issue was addressed with improved memory
management.
WebKit Bugzilla: 327526
CVE-2026-145410: Euntae Jang
WebKit Bugzilla: 333825
CVE-2026-145409: OpenAI Codex Security - Amy Burnett, 장은태
WebKit Bugzilla: 328382
CVE-2026-145377: Vlad Stolyarov (Anthropic), assisted by Claude, Euntae
Jang
WebKit Bugzilla: 333836
CVE-2026-132415: Euntae Jang, Ongbokchi, Yeongsik Moon, OpenAI Codex
Security - Amy Burnett, Chris Rohlf with Anthropic Research

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to an
unexpected process crash
Description: An out-of-bounds read was addressed with improved bounds
checking.
WebKit Bugzilla: 327593
CVE-2026-145407: Mateusz Krzywicki (iVerify.io)
WebKit Bugzilla: 327266
CVE-2026-145405: Myungyong Lee

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: A type confusion issue was addressed with improved checks.
WebKit Bugzilla: 329816
CVE-2026-145406: Wojciech Regula of SecuRing (wojciechregula.blog)
WebKit Bugzilla: 327595
CVE-2026-145404: Marc Newlin of SkySafe, Vlad Stolyarov (Anthropic),
assisted by Claude, OpenAI Codex Security - Amy Burnett, Edouard Bochin
(@le_douds) and Tao Yan (@Ga1ois) of Palo Alto Networks, ZeroClicks.ai
Lab, Bahyun Lee, Myungyong Lee

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: A race condition was addressed with improved locking.
WebKit Bugzilla: 327865
CVE-2026-132528: Apple

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to an
unexpected process crash
Description: A type confusion issue was addressed with improved checks.
WebKit Bugzilla: 328360
CVE-2026-132525: Apple

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may result in the
disclosure of process memory
Description: An out-of-bounds read was addressed with improved bounds
checking.
WebKit Bugzilla: 327879
CVE-2026-132522: Chris Rohlf with Anthropic Research

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
WebKit Bugzilla: 328108
CVE-2026-132519: Apple
WebKit Bugzilla: 326635
CVE-2026-132512: Apple

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to an
unexpected process crash
Description: An out-of-bounds write issue was addressed with improved
bounds checking.
WebKit Bugzilla: 327322
CVE-2026-132518: Apple

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: A type confusion issue was addressed with improved memory
handling.
WebKit Bugzilla: 328019
CVE-2026-132517: OpenAI Codex Security - Amy Burnett, Chris Rohlf in
collaboration with Claude and Anthropic Research

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: A stack overflow was addressed with improved input
validation.
WebKit Bugzilla: 328534
CVE-2026-132515: Narendra Singh (@_3P1C), Stuart Wallace

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to an
unexpected process crash
Description: A type confusion issue was addressed with improved memory
handling.
WebKit Bugzilla: 333796
CVE-2026-132514: Apple

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to
unexpected behavior
Description: A type confusion issue was addressed with improved state
handling.
WebKit Bugzilla: 326944
CVE-2026-132411: an anonymous researcher

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: An out-of-bounds read was addressed with improved bounds
checking.
WebKit Bugzilla: 327883
CVE-2026-132509: OpenAI Codex Security - Amy Burnett

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to an
unexpected process crash
Description: A use-after-free issue was addressed with improved memory
management.
WebKit Bugzilla: 333829
CVE-2026-132408: Luke Francis (@lukefr09)

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: This issue was addressed through improved state management.
WebKit Bugzilla: 327884
CVE-2026-132406: Tariq Al-Rashid, Marouane Dahmani, OpenAI Codex
Security - Amy Burnett

WebKit
Available for: macOS Sequoia and macOS Tahoe
Impact: Processing maliciously crafted web content may lead to memory
corruption
Description: An out-of-bounds write issue was addressed with...