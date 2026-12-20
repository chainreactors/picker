---
title: Fake Claude Desktop security update delivers Cobalt Strike through a signed Python sideloader
url: https://www.derp.ca/research/amthorpic-claude-cobalt-strike/
source: Over Security
date: 2026-12-19
fetch_date: 2026-12-20T07:16:22.196020
---

# Fake Claude Desktop security update delivers Cobalt Strike through a signed Python sideloader

[Skip to content](#main-content)

[![](/mascot/derp-beaver-sm.webp) Derp.ca](/)    [News](/)  [Malware](/malware/)  [Web Threats](/webthreats/)  [Ransomware](/ransomware/)  [Vulnerabilities](/vulnerabilities/)  [Research](/research/)  [About](/about/)

[News](/)  [Malware](/malware/)  [Web Threats](/webthreats/)  [Ransomware](/ransomware/)  [Vulnerabilities](/vulnerabilities/)  [Research](/research/)  [About](/about/)

1. [Home](/)
2. /
3. [Research](/research/)
4. /
5. Fake Claude Desktop security update delivers Cobalt Strike through a signed Python sideloader

# Fake Claude Desktop security update delivers Cobalt Strike through a signed Python sideloader

Kirk • December 19, 2026 • 16 min read

cobalt-strikedll-sideloadingloaderreverse-engineeringphishinginfrastructurec2

On this page

* [Attack flow](#attack-flow)
* [Sample overview](#sample-overview)
* [The email in my inbox](#the-email-in-my-inbox)
* [Getting past the cloaking on amthorpic[.]com](#getting-past-the-cloaking-on-amthorpiccom)
* [Bulletproof shared hosting and the TeamViewer link](#bulletproof-shared-hosting-and-the-teamviewer-link)
* [Inside Claude\_V16.92.742\_OMAN626.iso](#inside-claude_v1692742_oman626iso)
* [Unpacking the four-layer loader](#unpacking-the-four-layer-loader)
* [Cobalt Strike configuration](#cobalt-strike-configuration)
* [Confirming the beacon live in Hatching Triage](#confirming-the-beacon-live-in-hatching-triage)
* [Four-month lineage](#four-month-lineage)
* [Indicators of compromise](#indicators-of-compromise)
* [Campaign infrastructure](#campaign-infrastructure)
* [Certificate and payload markers](#certificate-and-payload-markers)

On Saturday, December 19, 2026, an email landed in my Proton Mail spam folder claiming Claude Desktop had a security vulnerability. It used Anthropic's wordmark, an orange `Update Claude Now` button, and a line warning that sessions from affected versions might be limited until I installed the update. The display name read `Anthropic`, but the address beside it was `noreply@coastapp.com`.

I pulled the headers, dropped the click-tracking link into [urlscan.io (opens in new tab)](https://urlscan.io), and kept pulling until the trail hit an ISO sitting in Cloudflare R2. Inside were two files: a real, signed copy of `pythonw.exe` renamed to `Claude_Installer.exe`, and a malicious `python314.dll` signed with a three-day Microsoft Trusted Signing certificate. Four static decryption layers inside that DLL unpack an x64 Cobalt Strike HTTPS beacon disguised as a CrowdStrike Falcon sensor, configured to talk to an Azure redirector at `paramount.centralus.cloudapp.azure[.]com`.

The campaign runs on the same R2 bucket and infrastructure pattern documented by [Zanshin Cyber Combat (opens in new tab)](https://zanshincybercombat.ch/fake-teamviewer-patch/) five days earlier on a fake TeamViewer patch site, and uses the same CrowdStrike Falcon disguise tracked by [Rogue Authority (opens in new tab)](https://rogueauthority.org/signed-loader-cobalt-strike-crowdstrike-disguise) in October and November (under Cobalt Strike watermark `1817228496` in those analyses).

---

## Attack flow

1. A sender on `23.132.164[.]75` authenticates to SendGrid using `coastapp.com`'s delegated account (`u56583719`) and sends a fake Claude Desktop update notice.
2. Clicking `Update Claude Now` goes through `u56583719.ct.sendgrid.net` and redirects to `https://amthorpic[.]com/`.
3. Automated scanners and datacentre requests receive a `404 Not Found` page. Residential Windows browsers get a cloned copy of `claude.com/download`.
4. Three injected inline scripts block non-Windows visitors and rewrite the Windows download button to fetch `GET /download/`, which returns a rotating `share.google` short link.
5. Following `share.google` redirects to a 15-minute presigned Cloudflare R2 URL delivering a 1.19 MB ISO image (`packed_20261219_080545_004.iso` or `_005.iso`).
6. Launching `Claude_Installer.exe` (signed `pythonw.exe` 3.14.10) sideloads the signed malicious `python314.dll`.
7. `python314.dll` decodes a Huffman-style letter resource, decrypts it with ChaCha20, unwraps a Base64 and 192-byte XOR reflective stub, restores a masked x64 PE, and starts a Cobalt Strike HTTPS beacon talking to `paramount.centralus.cloudapp.azure[.]com:443`.

---

## Sample overview

We analyzed the ISO statically on an isolated Linux box and submitted the same build to [Hatching Triage (opens in new tab)](https://tria.ge/261219-xja99sbh88/) for a 300-second Windows 11 LTSC 2024 run (`261219-xja99sbh88`), where it cleared its 102-second drip-load delay and beaconed live to the Azure C2 server. None of the four hashes from the analyzed build were present on VirusTotal at collection time.

| Component | Size | SHA-256 | Notes |
| --- | --- | --- | --- |
| `Claude_V10.25.949_BCYO296.iso` | 1,191,936 B | `ca2611b9b299120ad7819a44511a9edc...` (prefix) | First rotation captured at 18:07 UTC (`packed_20261219_080545_004.iso`) |
| `Claude_V16.92.742_OMAN626.iso` | 1,191,936 B | `c55fafafcdfea6d46f16a87b0fa733895a01f4d08c1ab5675692a2679448b6b8` | Analyzed build, 18:30 UTC (`packed_20261219_080545_005.iso`), [Triage 261219-xja99sbh88 (opens in new tab)](https://tria.ge/261219-xja99sbh88/) |
| `Claude_Installer.exe` | 104,672 B | `36392dade900489423a15686340bf5f95a64d661d9322bb4c0e0f1d4e6a84cb7` | Legitimate signed Python Software Foundation `pythonw.exe` 3.14.10 |
| `python314.dll` | 1,021,352 B | `9b9111b1553df67fe7ab6a683d9677f0e8427dc1994e7558a41df3009ae6f3f1` | Malicious sideloaded loader, compiled 2026-12-19 08:07:57 UTC |
| `stage1.bin` | 502,641 B | `c00fc63d4a0c399f77f935b6833baf21d216fac1324380ad13ef9e7b3cd34a26` | ChaCha20-decrypted x64 reflective stub |
| `stage2_payload.bin` | 369,168 B | `0c0adca87fc1fbebb50beea4ad5d57803456897e6c34fce8496f94394c012403` | Base64 and 192-byte XOR decoded inner container |
| `final.exe` | 369,152 B | `529d72538e3241bebc20af6297aa73fa59c6c73b19db9f4492179d03047e9614` | Masked x64 Cobalt Strike HTTPS beacon, compile timestamp 2025-01-08 |

---

## The email in my inbox

Proton Mail caught the message at 12:37 PM local time (17:37 UTC). It looked close enough to an official vendor advisory at a glance, apart from the sender domain.

![Phishing email header in Proton Mail showing Anthropic display name from noreply@coastapp.com](/images/research/amthorpic-claude-cobalt-strike/email-header.png)

The body was short and calm -- no typos, no countdown timer, just a note saying there was no evidence of active exploitation yet and urging an update on all devices.

![Email body urging a Claude Desktop security update with an Update Claude Now button](/images/research/amthorpic-claude-cobalt-strike/email-body.jpg)

The interesting part was in the raw headers. Every authentication check passed cleanly for `coastapp.com`.

![Raw Authentication-Results headers showing SPF, DKIM, and DMARC pass for coastapp.com](/images/research/amthorpic-claude-cobalt-strike/email-auth-headers.jpg)

That happens because `coastapp.com` delegates a subdomain to SendGrid: `em263.coastapp.com` CNAMEs to `u56583719.wl220.sendgrid.net`, and `s1._domainkey.coastapp.com` CNAMEs to SendGrid's DKIM key for the same account. The message was sent through SendGrid's legitimate outbound relay (`149.72.114.91`), so SPF aligned on `em263.coastapp.com`, DKIM passed with `d=coastapp.com`, and DMARC (`p=none`) passed as well.

One hop higher in the `Received` chain sat the actual submission address: `23.132.164[.]75`. [IPinfo (opens in new tab)](https://ipinfo.io/23.132.164.75)'s ASN data maps `23.132.164.0/24` to `AS218063` (`Raihan Fauzan Hakim`, `atomicmail.io`, registered country Indonesia, `hosting`, 3 prefixes -- announced under Netiface America / `10GIG.HOST`), while IPinfo's geolocation places the box itself in Frankfurt am Main, Germany (`50.1155, 8.6842`), with OpenSSH and RDP exposed. Coast itself (`coastapp.com`) is a legitimate maintenance-software company running Google Workspace for email and...