---
title: Detecting SilabRAT / SnappyClient C2 Traffic
url: https://www.netresec.com/?page=Blog&month=2026-12&post=Detecting-SilabRAT-SnappyClient-C2-Traffic
source: NETRESEC Network Security Blog
date: 2026-12-14
fetch_date: 2026-12-15T21:04:41.193581
---

# Detecting SilabRAT / SnappyClient C2 Traffic

Experts in network security monitoring and network forensics
[![Netresec](/images/Netresec_Logo_550x140.png)](https://www.netresec.com/)

[NETRESEC](/?page=Home)|

[Products](/?page=Products)|

[Training](/?page=Training)|

[Resources](/?page=Resources)|

[Blog](/?page=Blog)|

[About Netresec](/?page=AboutNetresec)

[NETRESEC](/)
»
[Blog](/?page=Blog)

Erik Hjelmvik

,

Monday, 14 December 2026 13:45:00 (UTC/GMT)

## [Detecting SilabRAT / SnappyClient C2 Traffic](/?page=Blog&month=2026-12&post=Detecting-SilabRAT-SnappyClient-C2-Traffic)

![malware researcher](https://media.netresec.com/images/malware-researcher_1850x1188.webp)

SilabRAT is a remote access trojan that has been sold on dark web forums since September 2025, according to [Group-IB](https://www.group-ib.com/blog/silabrat-hijackloader-trojan-malware/). Many antivirus companies track SilabRAT as [SnappyClient](https://malpedia.caad.fkie.fraunhofer.de/details/win.snappy_client), the name we use for this malware family.

The term “snappy” comes from the malware’s use of the [snappy](https://github.com/google/snappy) compression algorithm, as documented by [Zscaler](https://www.zscaler.com/blogs/security-research/technical-analysis-snappyclient).

SnappyClient is often delivered by HijackLoader (also known as GhostPulse). Zscaler notes possible links between the developers of the two malware families, based on code and functional similarities.

**SnappyClient C2 traffic**

SnappyClient communicates with its C2 server using a custom protocol rather than HTTP or HTTPS. Although most of the traffic is encrypted, some structural features remain visible:

* First server TCP segment is 48 bytes:
  + ChaCha20-Poly1305 key (32 bytes)
  + Nonce (12 bytes)
  + Session ID (4 bytes)
* First client TCP segment is 48 bytes:
  + Encrypted session key
* Second client TCP segment is 38 bytes:
  + Encrypted command
* Subsequent TCP segments from client that are larger than 38 bytes:
  + 2 bytes: Payload length (16 bit little-endian)
  + 1 byte: Output flag (0x00 or 0x01)
  + Remainder: Encrypted message

![C2 traffic to 5.231.240.40:3333](https://media.netresec.com/images/SnappyClient_transcript-markup_988x572.webp)

*Image: C2 traffic to 5.231.240.40:3333 from [ANY.RUN](https://app.any.run/tasks/c6573683-e1f7-439e-aae6-fde1c506d4fa/)*

The C2 characteristics described above are for the SnappyClient control protocol, which often runs on TCP port 80 or 3333. A similar protocol is used for data sessions, typically on TCP port 443 or 3334.

Further analysis of SnappyClient C2 traffic is available in posts by [Netomize](https://blog.netomize.ca/detect-snappyclient-c-c-traffic-using-packetsmith-yara-x-detection-module) and [Gianluca Tiepolo](https://mrtiepolo.medium.com/operation-turb00-part-3-unmasking-the-snappyclient-rat-f9336de9400a).

The visible header fields and relatively predictable message sizes in the SnappyClient C2 traffic can be used to create IDS signatures for such traffic. However, a signature based on these characteristics may generate false positives, limiting its usefulness in production networks. This can explain why many network-based IDS solutions don’t detect SnappyClient C2 traffic.

As an example, let’s take a closer look at the following sample:

* MD5: 34147fb5b5fcd4b8e12a8b137afad6ab
* File names: updater.exe / setup\_version\_12.9.02.exe
* Binary signed: 2026-12-02 18:14:00 UTC
* First VT submission: 2026-12-02 18:51:42 UTC

This sample is available on [Malware Bazaar](https://bazaar.abuse.ch/sample/036e8aa1cc7c9e869a19e4879af4e0f6a96cc0c1c0a661b114a32ab337880fce/) and [VirusTotal](https://www.virustotal.com/gui/file/036e8aa1cc7c9e869a19e4879af4e0f6a96cc0c1c0a661b114a32ab337880fce/).

![IDS alerts on VirusTotal for sample 34147fb5b5fcd4b8e12a8b137afad6ab](https://media.netresec.com/images/34147fb5b5fcd4b8e12a8b137afad6ab_VT_IDS_1113x440.png)

VirusTotal’s behavior tab for updater.exe shows two IDS alerts. Both were triggered by a DNS query for a .cc domain, but neither identified SnappyClient or SilabRAT. Next, let’s look at the connections VirusTotal has registered for this sample.

![IP Traffic on VirusTotal for sample 34147fb5b5fcd4b8e12a8b137afad6ab](https://media.netresec.com/images/34147fb5b5fcd4b8e12a8b137afad6ab_VT_Traffic_1113x422.webp)

VirusTotal’s traffic list shows a connection to 2.26.134.3:443, associated with unostroagesdeel[.]cc. Since early November 2026, this domain has been used to deliver malware including PureRAT, BlueLoader, Hermes RAT and SnappyClient. The next connection is to the [poker-hand port](https://netresec.com/?b=22479d5) 3333 on 146.70.121.41, which is the C2 server used by the SnappyClient implant delivered from unostroagesdeel[.]cc.

The two IDS alerts on VirusTotal both triggered on the .cc domain used by the loader in updater.exe, but nothing alerted us on the actual SnappyClient C2 traffic.
Luckily, it is still possible to detect SnappyClient C2 traffic. The packet structure and behavioral characteristics of this traffic make it a good candidate for FlowCarp’s statistical detection mechanism.

![FlowCarp](https://media.netresec.com/images/FlowCarp_2000x2000.webp)
**FlowCarp**

[FlowCarp](https://flowcarp.com/) identifies application-layer protocols by comparing statistical characteristics of network traffic with models of known protocols. These models can be built from example traffic, without a formal protocol specification.

We built FlowCarp’s SnappyClient detection model using 134 C2 sessions. None of the sessions shown in this post were used to train it.

The image below shows a FlowCarp alert for C2 traffic to 146.70.121.41:3333 from a sandbox execution of the updater.exe sample we looked at on VirusTotal:

![FlowCarp alert for SnappyClient C2 traffic](https://media.netresec.com/images/FlowCarp_aa3eca16-3fea-4edb-beca-b36251be1079_SnappyClient_1142x862.webp)

*Image: FlowCarp alert for SnappyClient C2 traffic.*

FlowCarp also generates a similar alert for subsequent SnappyClient data sessions to port 3334 on the same C2 server.

Feel free to use our FlowCarp [demo server](https://flowcarp.com/) to verify this output. SnappyClient C2 traffic for this sample can be found on [ANY.RUN](https://app.any.run/tasks/aa3eca16-3fea-4edb-beca-b36251be1079/) as well as [JoeSandbox](https://www.joesandbox.com/analysis/2019771/1/html). Upload PCAP files from sandbox executions of SnappyClient samples to the FlowCarp demo server to view the resulting Eve JSON.

Running FlowCarp locally to detect SnappyClient C2 traffic in your own environment requires a commercial [P2 license](https://www.netresec.com/?page=FlowCarp).

**Indicators of Compromise (IOC)**

The indicators below cover two distinct stages of the activity. The loader indicators are associated with delivery of the malware. The SnappyClient indicators are associated with the implant’s control and data sessions.

| Loader IOC | Last seen |
| --- | --- |
| unostroagesdeel[.]cc:443 | 2026-12-11 |
| 2.26.134.3:443 | 2026-12-11 |
| tom.maazahmed[.]com:443 | 2026-12-04 |
| zorvix[.]cc:443 | 2026-12-04 |
| 188.114.96.3:443 | 2026-12-14 |

| SnappyClient IOC | Last seen |
| --- | --- |
| 146.70.121.41:3333 | 2026-12-11 |
| 146.70.121.41:3334 | 2026-12-11 |
| 5.231.240.40:3333 | 2026-12-11 |
| 5.231.240.40:3334 | 2026-12-11 |
| 185.7.214.150:3333 | 2026-12-14 |
| 185.7.214.150:3334 | 2026-12-14 |
| new-zone[.]club:3333 | 2026-12-11 |
| new-zone[.]club:3334 | 2026-12-11 |

Posted by Erik Hjelmvik on Monday, 14 December 2026 13:45:00 (UTC/GMT)

Tags:
#[FlowCarp](/?page=Blog&tag=FlowCarp)​

Short URL:
<https://netresec.com/?b=26Cd35c>

### Recent Posts

» [Detecting SilabRAT / SnappyClient C2 Traffic](/?page=Blog&month=2026-12&post=Detecting-SilabRAT-SnappyClient-C2-Traffic)

» [CapLoader 2.2 Released](/?page=Blog&month=2026-10&post=CapLoader-2-2-Released)

» [Detecting AtlasRAT C2](/?page=Blog&month=2026-10&post=Detecting-AtlasRAT-C2)

» [NetworkMiner 3.2 Released](/?page=Blog&month=2026-10&post=NetworkMine...