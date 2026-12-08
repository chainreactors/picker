---
title: RustScan – Fast Port Scanner That Hands Open Ports to Nmap
url: https://www.darknet.org.uk/2026/12/rustscan-fast-port-scanner-nmap/
source: Darknet.org.uk
date: 2026-12-07
fetch_date: 2026-12-08T12:31:06.650233
---

# RustScan – Fast Port Scanner That Hands Open Ports to Nmap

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

You are here: [Home](https://www.darknet.org.uk/) / [Hacking Tools](https://www.darknet.org.uk/category/hacking-tools/) / RustScan – Fast Port Scanner That Hands Open Ports to Nmap

# RustScan – Fast Port Scanner That Hands Open Ports to Nmap

Published December 8, 2026 |

Views: 229

RustScan is a free, open-source port scanner that does one job quickly: it finds which TCP ports are open on a host, then hands that short list to Nmap so Nmap only has to look at ports that matter. It takes a minute to start using. It is also easy to be misled by, because on the current release a small config file in your home directory can quietly replace the options you type, and the tool’s own hint then blames something else. This guide covers installing it, a first full-range scan, the Nmap hand-off, the settings that decide its speed, and that config-file trap.

![RustScan: fast port scanner, beside a long wall of dark metal hatches with a few standing open on orange light.](data:image/svg+xml...)![RustScan: fast port scanner, beside a long wall of dark metal hatches with a few standing open on orange light.](https://www.darknet.org.uk/wp-content/uploads/2026/12/rustscan-fast-port-scanner-1024x576.webp)

## What is RustScan?

RustScan is a port finder, not a replacement for Nmap. It opens TCP connections to a large batch of ports at once, collects the ones that answer, and by default runs Nmap against just those ports with the extra arguments you give it. The README sells it as “The Modern Port Scanner” that “Scans all 65k ports in **3 seconds**“, and promises “Adaptive learning. RustScan improves the more you use it.” Treat both as the project’s own claims. The speed depends on your machine, your network and the target, and the wiki’s Adaptive Learning page only points to a tracking issue, closed in 2024, whose four items are all unticked.

Advertisement

It is licensed under the GPL v3. The latest release is 2.4.1, from 23 February 2025. Development has not stopped: by November 2026 the main branch was 227 commits ahead of that release, and two of the changes made there, both covered below, change how the release behaves. Until a new release ships, what you install is 2.4.1.

## How to install RustScan

Every install route I checked gives you 2.4.1. The README says the project “only officially supports Cargo installations”, which means installing Rust and then running:

cargo install rustscan

|  |  |
| --- | --- |
| 1 | cargo install rustscan |

The newest version on crates.io, the registry that command reads from, is 2.4.1. On Kali, the package is also 2.4.1 and installs with `sudo apt install rustscan`. On macOS, the README’s example is `brew install rustscan`, and Homebrew’s formula, again at 2.4.1, pulls in Nmap as a dependency.

The [2.4.1 release page on GitHub](https://github.com/bee-san/RustScan/releases/tag/2.4.1) also has prebuilt binaries, each zipped, including `x86_64-linux-rustscan.tar.gz.zip` and `x86_64-windows-rustscan.exe.zip`. The release publishes no checksums, so there is nothing to verify a download against. Record its SHA-256 yourself so you at least know if the file changes later. The Linux zip I used was 2,210,009 bytes, with this SHA-256:

f3a4365d939e3b81f25ba8c37852ce9ac9e938c3cc882c5b3e6fff6152c740be

|  |  |
| --- | --- |
| 1 | f3a4365d939e3b81f25ba8c37852ce9ac9e938c3cc882c5b3e6fff6152c740be |

Inside it is a tarball, and inside that a single `rustscan` binary. If you want the Nmap hand-off, Nmap has to be installed separately unless your package manager brings it, as Homebrew’s does.

## How to use RustScan: scanning all 65,535 ports

Give it an address with `-a` and a port range with `-r`. Only scan hosts you own or are allowed to test: the tool’s own help opens with a warning not to use it “against sensitive infrastructure”, because the target may not cope with that many connections at once. I ran the 2.4.1 Linux build in a sandbox whose only network was its own loopback, with three small web servers listening on ports 8080, 8443 and 9001, and scanned the whole range. `--scripts none` skips the Nmap stage, so the output is RustScan’s alone:

Advertisement

./rustscan -a 127.0.0.1 -r 1-65535 --scripts none

|  |  |
| --- | --- |
| 1 | ./rustscan -a 127.0.0.1 -r 1-65535 --scripts none |

![RustScan 2.4.1 terminal output for a full-range scan of 127.0.0.1: a hint to raise the batch size to 10140, open ports 8080, 8443 and 9001 plus three high ports, finished in 6.04 seconds](data:image/svg+xml...)![RustScan 2.4.1 terminal output for a full-range scan of 127.0.0.1: a hint to raise the batch size to 10140, open ports 8080, 8443 and 9001 plus three high ports, finished in 6.04 seconds](https://www.darknet.org.uk/wp-content/uploads/2026/12/rustscan-2-4-1-full-range-scan-1-65535.webp)

A full-range scan of loopback with the defaults: the three listeners, three high ports that changed from run to run, and 6.04 seconds.

It found all three listeners and finished in 6.04 seconds. That is on loopback, so it is a best case for the network and says nothing about how a real host or a firewall will respond. It also listed one to three high ports that were different on every run and did not appear in the greppable run below. I had started nothing on them. If a port like that turns up in your own results, scan that port again on its own, and look at it with Nmap, before you treat it as open.

For a list you can feed to another tool, `-g` prints only the result, one line per host, and never calls Nmap. The same scan with `-g` printed `127.0.0.1 -> [8080,8443,9001]` and nothing else. `-p 80,443,8080` scans a list instead of a range, and `--top` scans the top 1,000 ports.

## RustScan and Nmap: the hand-off after `--`

Anything after `--` goes to Nmap. The 2.4.1 source documents that option with the example `rustscan -t 1500 -a 127.0.0.1 -- -A -sC`, and notes that RustScan “adds -Pn -vvv -p $PORTS automatically to nmap”: Nmap skips host discovery, runs verbosely, and only looks at the ports RustScan found. So a typical first look at a lab box is:

rustscan -a 10.10.10.10 -- -sV -sC

|  |  |
| --- | --- |
| 1 | rustscan -a 10.10.10.10 -- -sV -sC |

Nmap’s version detection and scripts are why you would run it at all; RustScan only saves Nmap the slow part of trying every port. If you want RustScan without Nmap, use `--scripts none` or `-g`, as above. The `--udp` option exists too, but it only finds UDP ports that send something back, so silence does not mean closed.

## RustScan batch size and ulimit: `-b` and `--ulimit`

The batch size, `-b`, is how many ports RustScan tries at once, and the help describes it as the setting that “increases or slows the speed of scanning”. The default is 4,500. Each attempt needs a file descriptor, so on Linux and macOS 2.4.1 compares the batch size with the process’s open-file limit and cuts the batch down to fit when the limit is lower. `--ulimit` asks to raise that limit first, and warns if it cannot.

In m...