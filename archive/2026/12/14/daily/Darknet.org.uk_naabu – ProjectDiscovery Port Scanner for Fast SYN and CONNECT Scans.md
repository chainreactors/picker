---
title: naabu – ProjectDiscovery Port Scanner for Fast SYN and CONNECT Scans
url: https://www.darknet.org.uk/2026/12/naabu-port-scanner-projectdiscovery/
source: Darknet.org.uk
date: 2026-12-14
fetch_date: 2026-12-15T21:03:23.416703
---

# naabu – ProjectDiscovery Port Scanner for Fast SYN and CONNECT Scans

* [Skip to main content](#genesis-content)
* [Skip to primary sidebar](#genesis-sidebar-primary)
* [Skip to footer](#genesis-footer-widgets)

* [Home](https://www.darknet.org.uk/)
* [About Darknet](https://www.darknet.org.uk/about/)
* [Hacking Tools](https://www.darknet.org.uk/category/hacking-tools/)
* [Popular Posts](https://www.darknet.org.uk/popular-posts/)
* [Darknet Archives](https://www.darknet.org.uk/darknet-archives/)
* [Contact Darknet](https://www.darknet.org.uk/contact-darknet/)
  + [Advertise](https://www.darknet.org.uk/contact-darknet/advertise/)
  + [Submit a Tool](https://www.darknet.org.uk/contact-darknet/submit-a-tool/)

[![darknet.org.uk logo](data:image/svg+xml...)![darknet.org.uk logo](https://www.darknet.org.uk/wp-content/uploads/2026/03/darknet_header_hacking_cybersec_vF-scaled.png)](https://www.darknet.org.uk/)

Darknet.org.uk

Darknet.org.uk is a cybersecurity site online since 2000. It covers security tools, technical research and hacking news, alongside an archive of earlier posts.

You are here: [Home](https://www.darknet.org.uk/) / [Hacking Tools](https://www.darknet.org.uk/category/hacking-tools/) / naabu – ProjectDiscovery Port Scanner for Fast SYN and CONNECT Scans

# naabu – ProjectDiscovery Port Scanner for Fast SYN and CONNECT Scans

Published December 14, 2026 |

Views: 174

naabu is ProjectDiscovery’s port scanner: a single Go binary that takes a host, a list of hosts or an address range and prints every open port as `host:port`, ready for the next tool in the chain. It is quick to start using, and its defaults do more of the deciding than most people notice. A plain run on the current release is a CONNECT scan of the top 100 ports, even though the README’s own first example shows a SYN scan, and asking for SYN without root quietly gets you CONNECT instead. This guide covers installing naabu 2.8.0, a first scan, choosing ports, which scan type you actually get, service detection with and without Nmap, and the two options new in 2.8.0.

![naabu: port scanner for SYN and CONNECT scans, beside a dark network patch panel with three cables plugged in and their connectors glowing orange.](https://www.darknet.org.uk/wp-content/uploads/2026/12/naabu-port-scanner-1024x576.webp)

## What is naabu?

naabu finds open ports and does little else, by design. It is MIT-licensed, part of the same ProjectDiscovery family as [subfinder](https://www.darknet.org.uk/2026/10/subfinder-passive-subdomain-enumeration-tool/) and [httpx](https://www.darknet.org.uk/2026/11/httpx-projectdiscovery-http-probing-toolkit/), and built to sit between them: subfinder finds the hostnames, naabu finds which ports they have open, and httpx works out which of those speak HTTP. Its output is plain text, one `host:port` per line, or JSON lines with `-json`, so it pipes cleanly. The latest release is 2.8.0, published on 2 December 2026.

Advertisement

## How to install naabu

The [2.8.0 release page](https://github.com/projectdiscovery/naabu/releases/tag/v2.8.0) has zipped binaries for Linux, macOS and Windows, including `naabu_2.8.0_linux_amd64.zip` and `naabu_2.8.0_windows_amd64.zip`, and musl builds for Alpine. On Windows, unzip the Windows build and run `.\naabu.exe -host 127.0.0.1` from PowerShell. On Kali, the package is one command, `sudo apt install naabu`; run `naabu -version` afterwards, because a distribution package can lag the release. Unlike a lot of small tools, it publishes checksums: every asset has a SHA-256 digest on the release page, and there is a `naabu-checksums.txt` beside them. The Linux zip I used was 11,588,030 bytes and matched its published digest:

6b93fd5d512fc571398cc1c3aae47afcd8573741a4cb9245ff6b30e88700b2e7

|  |  |
| --- | --- |
| 1 | 6b93fd5d512fc571398cc1c3aae47afcd8573741a4cb9245ff6b30e88700b2e7 |

If you have Go, the README’s install line builds the latest version from source:

go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest

|  |  |
| --- | --- |
| 1 | go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest |

The README also says to install libpcap “before installing naabu”, with `sudo apt install -y libpcap-dev` on Debian-style Linux, `brew install libpcap` on a Mac and Npcap on Windows. That is for packet capture, which the SYN scan and host discovery rely on. The 2.8.0 Linux binary I ran is not linked against libpcap at all and ran its CONNECT scans without it, so if you only need CONNECT scans you can try it before installing anything else.

## A first naabu scan, and the top 100 ports

Point it at a host with `-host`. Only scan hosts you own or are allowed to test. I ran the 2.8.0 Linux build in a sandbox whose only network was its own loopback, as an ordinary user, with three small web servers listening on ports 8080, 8443 and 9001. `-duc` turns off the update check, which would otherwise call out on every run:

./naabu -host 127.0.0.1 -duc

|  |  |
| --- | --- |
| 1 | ./naabu -host 127.0.0.1 -duc |

![naabu 2.8.0 output for a default scan of 127.0.0.1: Running CONNECT scan with non root privileges, open ports 8443 and 8080, Found 2 ports](data:image/svg+xml...)![naabu 2.8.0 output for a default scan of 127.0.0.1: Running CONNECT scan with non root privileges, open ports 8443 and 8080, Found 2 ports](https://www.darknet.org.uk/wp-content/uploads/2026/12/naabu-2-8-0-default-scan-top-100-ports.webp)

A plain run: a CONNECT scan of the top 100 ports, which finds 8080 and 8443 and never tries 9001.

It found two of the three listeners in 2.32 seconds. The one it missed, 9001, is not in the default port list, which the help describes as “top ports to scan (default 100)”. That is a sensible default for a quick look across many hosts, and an easy way to miss a service on one host you care about. `-top-ports 1000` found all three in 3.56 seconds. `-p 80,443,8080` scans a list, `-p 1000-2000` a range, and `-p -` all 65,535 ports, which took 133 seconds here on loopback. The help gives the rate as 1,000 packets a second, but that is the SYN figure: run as an ordinary user without `-rate`, naabu raises it to 1,500, its CONNECT default. The README notes that its defaults assume “you are running it from VPS”, suggesting you tune the flags and rate when running from a local system.

For more than one target, `-host` takes a comma-separated list or a CIDR range, and `-list hosts.txt` reads a file. To scan a subnet you are allowed to test:

Advertisement

./naabu -host 10.10.10.0/24 -p 22,80,443 -duc

|  |  |
| --- | --- |
| 1 | ./naabu -host 10.10.10.0/24 -p 22,80,443 -duc |

It also reads targets from standard input, which is how you feed it from subfinder, and that includes an ASN: the README’s example, `echo AS14421 | naabu -p 80,443`, takes the IP addresses available for that ASN and scans them.

## naabu SYN or CONNECT scan: which one you actually get

Read the README’s first usage example and you would expect a SYN scan. Its output says `Running SYN scan with root privileges`, but the banner on it is v2.0.3, a much older release. On 2.8.0 the scan type, `-s`, defaults to CONNECT: the help says `(default "c")`, and in the source the SYN path runs only when the scan type is SYN and the process is privileged. So a plain run is a CONNECT scan even as root. That matters because a CONNECT scan completes a full TCP handshake with every open port it finds, which the target is far more likely to log than a SYN scan’s half-open probe. If you want SYN, ask for it and run as root (plain `sudo naabu` if you installed it on your path):

sudo ./naabu -host 10.10.10.10 -s s

|  |  |
| --- | --- |
| 1 | sudo ./naabu -host 10.10.10.10 -s s |

The root part matters. Ask for SYN as an ordinary user and naabu runs a CONNECT scan instead, without saying it has ignored you:

![naabu 2.8.0 output for -p - -s s run without root: Running CONNECT scan with non root privileges, open ports 8080, 8443 and 9001, Found 3 ports](data:image/svg+xml...)![naabu 2.8.0 output for -p - -s s run without root: Running CONNEC...