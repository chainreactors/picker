---
title: Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server
url: https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html
source: The Hacker News
date: 2026-12-24
fetch_date: 2026-12-25T08:19:16.248417
---

# Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server

#1 Trusted Cybersecurity News Platform

Followed by 5.80+ million[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.facebook.com/thehackernews)

[![The Hacker News Logo](data:image/png;base64...)](/)

**

**

[Get Updates](#email-outer)

* [Home](/)
* [Newsletter](#email-outer)
* [Webinars](/p/upcoming-hacker-news-webinars.html)

* [Home](/)
* [Threat Intelligence](/search/label/Threat%20Intelligence)
* [Vulnerabilities](/search/label/Vulnerability)
* [Cyber Attacks](/search/label/Cyber%20Attack)
* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Expert Insights](https://thehackernews.com/expert-insights/)
* [Awards](https://awards.thehackernews.com/)

**

**

**

Resources

* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Awards](https://awards.thehackernews.com/)
* [Free eBooks](https://thehackernews.tradepub.com)

About Site

* [About THN](/p/about-us.html)
* [Jobs](/p/careers-technical-writer-designer-and.html)
* [Advertise with us](/p/advertising-with-hacker-news.html)

Contact/Tip Us

[**

Reach out to get featured—contact us to send your exclusive story idea, research, hacks, or ask us a question or leave a comment/feedback!](/p/submit-news.html)

Follow Us On Social Media

[**](https://www.facebook.com/thehackernews)
[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.youtube.com/c/thehackernews?sub_confirmation=1)
[**](https://www.instagram.com/thehackernews/)

[** RSS Feeds](https://feeds.feedburner.com/TheHackersNews)
[** Email Alerts](#email-outer)

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)](https://thehackernews.uk/zero-trust-world-d)

# [Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and Windows Server](https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html)

**Swati Khandelwal**Dec 24, 2026Vulnerability / Network Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjixtVS-S8PMc0nVQ04Htqshse1AlakB-hd0dax2NEHLVX5CsB-_l0Be57NO_PdTdC12VvJym4NyjjNBAkoJjUHI-2nmewYOOVKDwi7s2RLDRQeeTgeonzbR3HEZKEXHM2Xu6yQgxRGh7J_OtR2GdCG8GCIud-3nnX1zas4sYtiCeuqwCDnUwZ4er4obSk/s1700-nu-rw-lo-l85-e365/windows-smb.jpg)

**Windows 11** and **Windows Server** carry an unpatched flaw in **SMB** signing, the protection meant to stop file-sharing traffic from being tampered with in transit, Microsoft warned yesterday.

An attacker who can intercept a session signed with the AES-GMAC algorithm could forge session traffic and read, change, or delete any files the signed-in user can access, without having an account on the server.

"Microsoft is developing a security update," the company said in its advisory, which lists three temporary options for administrators. Systems that run SMB over RDMA should use only one of them: requiring SMB encryption.

The reason is a second, older bug. Using any signing algorithm other than AES-GMAC on an RDMA system can crash Windows with a stop error (Bug Check 0x27), the company said, and a separate fix for that is planned.

Disabling SMB Multichannel is not an option for those systems either, because SMB Direct, the feature that carries SMB over RDMA, needs Multichannel to work.

The [security advisory](https://msrc.microsoft.com/update-guide/vulnerability/ADV260003) lists five Windows 11 releases, versions 23H2 through 26H2, and Windows Server 2022 and 2025, including Server Core installations, as affected. The flaw, tracked as **CVE-2026-126983**, is rated 7.4 on the CVSS scale and classed as spoofing.

When it published the advisory, the company said the flaw had been publicly disclosed but had not been exploited, and it rated exploitation as less likely. No reports of attacks have surfaced elsewhere either.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The weakness sits in how AES-GMAC builds the one-time value, called a nonce, that each signature depends on. The nonce is derived from the SMB message ID, and message IDs reset when a session is bound to an additional connection via SMB Multichannel, while the binding retains the session's existing signing key. The same nonce is then used twice with the same key.

Two signatures that share a key and a nonce let an interceptor recover enough key material to forge valid signatures for the rest of the session, so mandatory signing no longer protects it.

Several current editions require signing by default: Windows 11 24H2 Enterprise, Pro, and Education enforce it for both inbound and outbound connections, and Windows Server 2025 requires it for outbound connections, per the company's [signing requirements documentation](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing). Traffic under enforced SMB encryption stays protected against forgery, the company says.

The flaw has been public since December 10, when the Samba project shipped fixes for it in [security releases](https://lists.samba.org/archive/samba-announce/2026/000742.html) 4.25.3, 4.24.10 and 4.23.14, 13 days before the Windows advisory. The project maintains the open-source SMB software that runs on Linux servers and storage appliances, and the flaw is present in every release from 4.15.0 up to those fixes.

The session-binding nonce reuse is a problem of the SMB 3.1.1 protocol itself, the project said in its [technical advisory](https://www.samba.org/samba/security/CVE-2026-126983.html): "other implementations, including Windows, are affected as well. It was reported to Microsoft." It scores the flaw 8.1, above the company's 7.4, because its calculation counts an availability impact too.

The project's fix removes AES-GMAC entirely, since the flaw cannot be repaired without a protocol change, and falls back to AES-CMAC by default. Unpatched installations can remove AES-128-GMAC from their configured signing algorithms as a workaround. A configuration that lists it as the only algorithm is left unable to make SMB2 and SMB3 connections after the update.

Updating a Samba package does not fix Windows, so networks that run both have two fixes to track.

A proof of concept was discussed publicly during a review of SMB signing code for the Linux kernel, and the project credits researcher Ian Bridges for it, along with reports from OpenAI Security Research, James Burton, and Michail Andreas Michalopoulos.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-breach-aid-gif3)

The patches and advisory came from Stefan Metzmacher of SerNet and the Samba team, and Microsoft's acknowledgments name Metzmacher and Dave Aitel of OpenAI.

### What Administrators Can Do Now

The advisory's first step is an inventory: identify which systems negotiate AES-GMAC signing and, separately, which use SMB over RDMA, because the answers determine which of the three options is safe to apply.

* **Require SMB encryption.** The change takes effect immediately, and a restart is recommended to cover existing sessions. Both ends need SMB 3.0 or later, so older clients that cannot encrypt lose access to encrypted shares. This is the only option supported with SMB over RDMA.
* **Remove AES-GMAC from the signing algorithm order.** Connections then negotiate AES-CMAC instead. A restart is required, signing throughput drops somewhat on large transfers, and the change must stay off RDMA systems because of the crash risk above.
* **Disable SMB Multichannel.** The change takes effect immediately; again, a restart is recommended for existing sessions. SMB falls back to one connection per session, which costs performance on systems with several network adapters an...