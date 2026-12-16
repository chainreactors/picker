---
title: Backdoor.Win32.BotNet.dv (ZeuS) / Cleartext Communications
url: https://cxsecurity.com/issue/WLB-2026120001
source: CXSECURITY Database RSS Feed - CXSecurity.com
date: 2026-12-15
fetch_date: 2026-12-16T13:04:01.453202
---

# Backdoor.Win32.BotNet.dv (ZeuS) / Cleartext Communications

[![Home Page](https://cert.cx/cxstatic/images/12018/cxseci.png)](https://cxsecurity.com/)

* [Home](https://cxsecurity.com/)
* Bugtraq
  + [Full List](https://cxsecurity.com/wlb/)
  + [Only Bugs](https://cxsecurity.com/bugs/)
  + [Only Tricks](https://cxsecurity.com/tricks/)
  + [Only Exploits](https://cxsecurity.com/exploit/)
  + [Only Dorks](https://cxsecurity.com/dorks/)
  + [Only CVE](https://cxsecurity.com/cvelist/)
  + [Only CWE](https://cxsecurity.com/cwelist/)
  + [Fake Notes](https://cxsecurity.com/bogus/)
  + [Ranking](https://cxsecurity.com/best/1/)
* CVEMAP
  + [Full List](https://cxsecurity.com/cvemap/)
  + [Show Vendors](https://cxsecurity.com/cvevendors/)
  + [Show Products](https://cxsecurity.com/cveproducts/)
  + [CWE Dictionary](https://cxsecurity.com/allcwe/)
  + [Check CVE Id](https://cxsecurity.com/cve/)
  + [Check CWE Id](https://cxsecurity.com/cwe/)
* Search
  + [Bugtraq](https://cxsecurity.com/search/)
  + [CVEMAP](https://cxsecurity.com/search/cve/)
  + [By author](https://cxsecurity.com/search/author/)
  + [CVE Id](https://cxsecurity.com/cve/)
  + [CWE Id](https://cxsecurity.com/cwe/)
  + [By vendors](https://cxsecurity.com/cvevendors/)
  + [By products](https://cxsecurity.com/cveproducts/)
* RSS
  + [Bugtraq](https://cxsecurity.com/wlb/rss/all/)
  + [CVEMAP](https://cxsecurity.com/cverss/fullmap/)
  + [CVE Products](https://cxsecurity.com/cveproducts/)
  + [Bugs](https://cxsecurity.com/wlb/rss/vulnerabilities/)
  + [Exploits](https://cxsecurity.com/wlb/rss/exploit/)
  + [Dorks](https://cxsecurity.com/wlb/rss/dorks/)
* More
  + [cIFrex](http://cifrex.org/)
  + [Facebook](https://www.facebook.com/cxsec)
  + [Twitter](https://twitter.com/cxsecurity)
  + [Donate](https://cxsecurity.com/donate/)
  + [About](https://cxsecurity.com/wlb/about/)

* [Submit](https://cxsecurity.com/wlb/add/)

|  |  |  |  |
| --- | --- | --- | --- |
|  |  | |  | | --- | | **Backdoor.Win32.BotNet.dv (ZeuS) / Cleartext Communications** **2026.12.15**  Credit:  **[malvuln](https://cxsecurity.com/author/malvuln/1/)**  Risk: **Medium**  Local: **No**  Remote: ****Yes****  CVE: **N/A**  CWE: **N/A** | |

Discovery / credits: Malvuln (John Page aka hyp3rlinx) (c) 2026
Original source: https://malvuln.com/advisory/d534584286c4a832d37daebd07dd3982.txt
Malvuln Intelligence Feed: https://intel.malvuln.com/
Contact: malvuln13@gmail.com
Media: x.com/malvuln
Threat: Backdoor.Win32.BotNet.dv (ZeuS)
Vulnerability: Cleartext Communications
Description: Unencrypted raw TCP traffic between client (port 991) and backconnect server/bot (port 666), allowing on-path inspection of payloads.
Family: ZeuS
Type: PE32
Attack-pattern TTP: T1095 (Non-Application Layer Protocol)
MD5: d534584286c4a832d37daebd07dd3982
SHA256: ae8d287009b92a401db65e0470a03a9332a39cc2073c6b1d9e99839472279f39
Vuln ID: MVID-2026-0707
Disclosure: 12/14/2026
Exploit/PoC:
Backdoor.Win32.BotNet.dv.d534584286c4a832d37daebd07dd3982.exe listen -ipv4 -ipv6 -bp:666 -cp:991
ZeuS Backconnect Server 2.0.8.9.
Build time: 20:55:14 14.10.2010 GMT.
Listening on IPv4 port 666.
Listening on IPv4 port 991.
Listening on IPv6 port 666.
Listening on IPv6 port 991.
Press Ctrl+C key to shutdown server.
Waiting for incoming connections (port of bot: 666, port of client: 991)...
1) Run wireshark inspect traffic in clear, converting the Data: 424153544152444f210d0a from hex to ascii reveals "BASTARDO!".
Frame 122: 65 bytes on wire (520 bits), 65 bytes captured (520 bits)
Ethernet II, Src: Vmware\_1b:40:93 (00:0c:29:1b:40:93), Dst: Vmware\_47:39:81 (00:0c:29:47:39:81)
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
Transmission Control Protocol, Src Port: 991, Dst Port: 666, Seq: 1, Ack: 1, Len: 11
Source Port: 991
Destination Port: 666
[Stream index: 9]
[TCP Segment Len: 11]
Sequence number: 1 (relative sequence number)
[Next sequence number: 12 (relative sequence number)]
Acknowledgment number: 1 (relative ack number)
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
Disclaimer: The information contained within this advisory is supplied "as-is" with no warranties or guarantees of fitness of use or otherwise. Permission is hereby granted for the redistribution of this advisory, provided that it is not altered except by reformatting it, and that due credit is given. Permission is explicitly given for insertion in vulnerability databases and similar, provided that due credit is given to the author. The author is not responsible for any misuse of the information contained herein and accepts no responsibility for any damage caused by the use or misuse of this information. The author prohibits any malicious use of security related information or exploits by the author or elsewhere. Do not attempt to download Malware samples. The author of this website takes no responsibility for any kind of damages occurring from improper Malware handling or the downloading of ANY Malware mentioned on this website or elsewhere. All content Copyright (c) Malvuln.com (TM).

[**See this note in RAW Version**](https://cxsecurity.com/ascii/WLB-2026120001)

[Tweet](https://twitter.com/share)

Vote for this issue:
 0
 0

50%

50%

#### **Thanks for you vote!**

#### **Thanks for you comment!** Your message is in quarantine 48 hours.

Comment it here.

Nick (\*)

Email (\*)

Video

Text (\*)

(\*) - required fields.
Cancel
Submit

|  |  |
| --- | --- |
|  | **{{ x.nick }}** ![]() | Date: {{ x.ux \* 1000 | date:'yyyy-MM-dd' }} *{{ x.ux \* 1000 | date:'HH:mm' }}* CET+1  ---   {{ x.comment }} |

Show all comments

---

Copyright **2026**, cxsecurity.com

|  |

Back to Top