---
title: oss-sec: MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more
url: https://seclists.org/oss-sec/2026/q4/1132
source: Over Security
date: 2026-12-13
fetch_date: 2026-12-14T16:30:52.462605
---

# oss-sec: MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more

[![](/shared/images/nst-icons.svg#menu)](#menu)
![](/shared/images/nst-icons.svg#close)
[![Home page logo](/images/sitelogo.png)](/)

[Nmap.org](https://nmap.org/)
[Npcap.com](https://npcap.com/)
[Seclists.org](https://seclists.org/)
[Sectools.org](https://sectools.org)
[Insecure.org](https://insecure.org/)

![](/shared/images/nst-icons.svg#search)

[![oss-sec logo](/images/oss-sec-logo.png)](/oss-sec/)

## [oss-sec](/oss-sec/) mailing list archives

[![Previous](/images/left-icon-16x16.png)](1131)
[By Date](date.html#1132)
[![Next](/images/right-icon-16x16.png)](1133)

[![Previous](/images/left-icon-16x16.png)](1131)
[By Thread](index.html#1132)
[![Next](/images/right-icon-16x16.png)](1140)

![](/shared/images/nst-icons.svg#search)

# MediaTek mt\_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more

---

*From*: Mohammed al-Ramadany <me () subjective work>
*Date*: Sat, 12 Dec 2026 09:22:04 +0300

---

```
Hi,

A note on topicality first: mt_wifi is MediaTek's proprietary Wi-Fi
access point driver, not open source software. I'm posting here
because it ships in the stock firmware of many routers that people on
this list run or support (GL.iNet, ASUS, Xiaomi, TP-Link, Cudy and
others), and because the practical fix for many of them is to move to
OpenWrt and the open source mt76 driver. If that is off-topic, please
drop this message.

Unlike mt76, mt_wifi does not use hostapd: it runs authentication, the
4-way handshake, SAE and WPS inside the kernel.

The issues below were run over the air against my own GL.iNet GL-MT6000
on firmware 4.11.4 (mt_wifi 7.6.7.1), from a device that does not know
the Wi-Fi password. This is published without prior coordination.

1. Authentication bypass (WPA3 and WPA2), in two steps.

   a. An association request that carries a WPS vendor element
      (dd 04 00 50 f2 04) is accepted without validating its RSN
      element, on any network with a visible SSID that is not
      WEP/TKIP-only. WPS does not have to be enabled.

   b. A refused association leaves its AKM on the station entry. A
      second association through (a) then starts a 4-way handshake in
      which the PMK is 32 zero bytes and both addresses are
      00:00:00:00:00:00. Message 1 is never sent, but the ANonce comes
      from GenRandom(), which is PRF-SHA1 keyed with 32 zero bytes over
      a MAC address and jiffies. The tick is recovered from any
      ordinary message 1. The handshake completed after 32 to 40
      guesses, followed by a DHCP lease. Works on WPA3-only (PMF
      required) and on WPA2-PSK; on WPA2 no legitimate client is
      needed.

2. Authentication bypass by reusing a stale SAE login. Association
   from the MAC address of a WPA3 client that logged in earlier and
   has left is accepted with no SAE exchange and no PMKID. The
   handshake then runs with a zero PMK and the real addresses, so
   nothing has to be guessed.

3. Unauthenticated frame injection. Plaintext data frames are accepted
   between association and the end of the 4-way handshake on WPA2, and
   from a station associated through 1a. The WPA2 case is
   CVE-2025-20674 (DEVCORE); the fix in MediaTek's 7.6.7.3 source is
   in none of the 7.6.x firmware images I examined.

4. Passive recovery of WPA3 session keys. RandomByte() is a 32-bit
   LFSR seeded once from jiffies. The AP's SAE rand and mask are 64
   consecutive output bytes, and their sum is sent in the clear as the
   commit scalar. Searching all 2^32 states takes about 10 seconds and
   gives the PMK of a captured WPA3 login without the password. The
   generator is known from WPS (CVE-2023-32831, pixiewps); its use for
   SAE is, as far as I can tell, not.

5. Predictable group key. The group master key equals the group nonce
   (both from GenRandom in the same tick). See Vanhoef and Piessens,
   USENIX Security 2016.

6. Client disconnection that bypasses PMF.

   a. One spoofed Authentication frame deletes a connected client's
      station entry: algorithm 1 to the client's own BSS, or algorithm
      0 to another BSS of the same AP. Related: CVE-2024-20137.

   b. One 4-address data frame naming another client as Address 4
      deletes that client's entry. GL.iNet 4.11.x requires a completed
      handshake from the sender; a session from 1b satisfies that.

7. Pre-authentication denial of service (router reboot).

   a. NULL pointer dereference in build_owe_dh_ie(): an association
      request that lists the OWE AKM without a Diffie-Hellman element.
      Two frames on a WPA2 network, three on WPA3-only. OWE does not
      have to be enabled.

   b. NULL pointer dereference in WPABuildPairMsg4(): an unencrypted
      EAPOL-Key frame shaped like message 3, sent to the AP after a
      WPA2 association. Three frames.

8. PMF bypass for action frames. The robustness check uses the
   category byte as received; the dispatcher clears its top bit.
   Category 0x85 is treated as not robust and handled as category 5.

The write-up lists 47 further issues found by fuzzing the driver in
emulation and by reading the binary, 17 of them memory safety bugs.
Some match CVEs that MediaTek has published; the fixes are mostly
absent from shipped firmware.

In the firmware images I examined, none fixes 1, 2, 4, 7 or 8.

Write-up, with links into copies of the driver source that third
parties have published:
  https://subjective.work/blog/saenguine/en.html

Mohammed
```

---

[![Previous](/images/left-icon-16x16.png)](1131)
[By Date](date.html#1132)
[![Next](/images/right-icon-16x16.png)](1133)

[![Previous](/images/left-icon-16x16.png)](1131)
[By Thread](index.html#1132)
[![Next](/images/right-icon-16x16.png)](1140)

### Current thread:

* **MediaTek mt\_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more** *Mohammed al-Ramadany (Dec 11)*
  + [Re: MediaTek mt\_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more](1140) *Mark Esler (Dec 13)*
    - [Re: Re: MediaTek mt\_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more](1141) *Jacob Bachmeyer (Dec 13)*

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