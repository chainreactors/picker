---
title: Backdoor.Win32.BotNet.dv (ZeuS) / Cleartext Communications
url: https://seclists.org/fulldisclosure/2026/Dec/23
source: Full Disclosure
date: 2026-12-15
fetch_date: 2026-12-16T13:05:46.553136
---

# Backdoor.Win32.BotNet.dv (ZeuS) / Cleartext Communications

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

[![Previous](/images/left-icon-16x16.png)](22)
[By Date](date.html#23)
[![Next](/images/right-icon-16x16.png)](24)

[![Previous](/images/left-icon-16x16.png)](22)
[By Thread](index.html#23)
[![Next](/images/right-icon-16x16.png)](24)

![](/shared/images/nst-icons.svg#search)

# Backdoor.Win32.BotNet.dv (ZeuS) / Cleartext Communications

---

*From*: malvuln <malvuln13 () gmail com>
*Date*: Mon, 14 Dec 2026 17:50:55 -0500

---

```
Discovery / credits: Malvuln (John Page aka hyp3rlinx) (c) 2026
Original source:
https://malvuln.com/advisory/d534584286c4a832d37daebd07dd3982.txt
Malvuln Intelligence Feed: https://intel.malvuln.com/
Contact: malvuln13 () gmail com
Media: x.com/malvuln

Threat: Backdoor.Win32.BotNet.dv (ZeuS)
Vulnerability: Cleartext Communications
Description: Unencrypted raw TCP traffic between client (port 991) and
backconnect server/bot (port 666), allowing on-path inspection of
payloads.
Family: ZeuS
Type: PE32
Attack-pattern TTP: T1095 (Non-Application Layer Protocol)
MD5: d534584286c4a832d37daebd07dd3982
SHA256: ae8d287009b92a401db65e0470a03a9332a39cc2073c6b1d9e99839472279f39
Vuln ID: MVID-2026-0707
Disclosure: 12/14/2026

Exploit/PoC:
Backdoor.Win32.BotNet.dv.d534584286c4a832d37daebd07dd3982.exe listen
-ipv4  -ipv6 -bp:666 -cp:991

ZeuS Backconnect Server 2.0.8.9.
Build time: 20:55:14 14.10.2010 GMT.

Listening on IPv4 port 666.
Listening on IPv4 port 991.
Listening on IPv6 port 666.
Listening on IPv6 port 991.

Press Ctrl+C key to shutdown server.
Waiting for incoming connections (port of bot: 666, port of client: 991)...

1) Run wireshark inspect traffic in clear, converting the Data:
424153544152444f210d0a from hex to ascii reveals "BASTARDO!".

Frame 122: 65 bytes on wire (520 bits), 65 bytes captured (520 bits)
Ethernet II, Src: Vmware_1b:40:93 (00:0c:29:1b:40:93), Dst:
Vmware_47:39:81 (00:0c:29:47:39:81)
Internet Protocol Version 4, Src: 192.168.18.130, Dst: 192.168.18.125
    0100 .... = Version: 4
    .... 0101 = Header Length: 20 bytes (5)
    Differentiated Services Field: 0x00 (DSCP: CS0, ECN: Not-ECT)
    Total Length: 51
    Identification: 0xcbd2 (52178)
    Flags: 0x02 (Don't Fragment)
    Fragment offset: 0
    Time to live: 128
    Protocol: TCP (6)
    Header checksum: 0x88a2 [validation disabled]
    [Header checksum status: Unverified]
    Source: 192.168.18.130
    Destination: 192.168.18.125
    [Source GeoIP: Unknown]
    [Destination GeoIP: Unknown]
Transmission Control Protocol, Src Port: 991, Dst Port: 666, Seq: 1,
Ack: 1, Len: 11
    Source Port: 991
    Destination Port: 666
    [Stream index: 9]
    [TCP Segment Len: 11]
    Sequence number: 1    (relative sequence number)
    [Next sequence number: 12    (relative sequence number)]
    Acknowledgment number: 1    (relative ack number)
    0101 .... = Header Length: 20 bytes (5)
    Flags: 0x018 (PSH, ACK)
    Window size value: 1026
    [Calculated window size: 1026]
    [Window size scaling factor: -2 (no window scaling used)]
    Checksum: 0x8495 [unverified]
    [Checksum Status: Unverified]
    Urgent pointer: 0
    [SEQ/ACK analysis]
    TCP payload (11 bytes)
Data (11 bytes)
    Data: 424153544152444f210d0a
    [Length: 11]

TCP PSH, ACK stream content
Data: 424153544152444f210d0a

Disclaimer: The information contained within this advisory is supplied
"as-is" with no warranties or guarantees of fitness of use or
otherwise. Permission is hereby granted for the redistribution of this
advisory, provided that it is not altered except by reformatting it,
and that due credit is given. Permission is explicitly given for
insertion in vulnerability databases and similar, provided that due
credit is given to the author. The author is not responsible for any
misuse of the information contained herein and accepts no
responsibility for any damage caused by the use or misuse of this
information. The author prohibits any malicious use of security
related information or exploits by the author or elsewhere. Do not
attempt to download Malware samples. The author of this website takes
no responsibility for any kind of damages occurring from improper
Malware handling or the downloading of ANY Malware mentioned on this
website or elsewhere. All content Copyright (c) Malvuln.com (TM).
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](22)
[By Date](date.html#23)
[![Next](/images/right-icon-16x16.png)](24)

[![Previous](/images/left-icon-16x16.png)](22)
[By Thread](index.html#23)
[![Next](/images/right-icon-16x16.png)](24)

### Current thread:

* **Backdoor.Win32.BotNet.dv (ZeuS) / Cleartext Communications** *malvuln (Dec 15)*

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