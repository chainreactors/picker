---
title: Chainsaw – Hunt Windows Event Logs with Sigma Rules
url: https://www.darknet.org.uk/2026/12/chainsaw-windows-event-log-sigma-hunting/
source: Darknet.org.uk
date: 2026-12-29
fetch_date: 2026-12-30T08:49:49.377225
---

# Chainsaw – Hunt Windows Event Logs with Sigma Rules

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

[![darknet.org.uk logo](https://www.darknet.org.uk/wp-content/uploads/2026/03/darknet_header_hacking_cybersec_vF-scaled.png)](https://www.darknet.org.uk/)

Darknet.org.uk

Darknet.org.uk is a cybersecurity site online since 2000. It covers security tools, technical research and hacking news, alongside an archive of earlier posts.

You are here: [Home](https://www.darknet.org.uk/) / [Forensics](https://www.darknet.org.uk/category/forensics/) / Chainsaw – Hunt Windows Event Logs with Sigma Rules

# Chainsaw – Hunt Windows Event Logs with Sigma Rules

Published December 29, 2026 |

Views: 167

Chainsaw is WithSecure’s command-line tool for tearing through Windows event logs during an incident: point it at a folder of EVTX files and a set of Sigma rules, and it prints a table of everything that matched. It is free, it is quick to set up, and it was built for the incident where there is no EDR telemetry to lean on. Until 23 December 2026 it also had a blind spot you would never have noticed from the output: a whole class of Sigma rules loaded without complaint and then could not match anything. The current release fixes it, with a catch. The fix is partly in the mapping file, so if you replace the binary and keep the mapping you already had, those rules stay dead. When I tried exactly that, the hunt missed four RDP tunnelling events in the sample logs and gave no sign that anything was wrong.

![Chainsaw: Windows event log hunting with Sigma rules, beside a steel mesh sieve over a heap of dark gravel, three small fragments caught in the mesh glowing orange.](https://www.darknet.org.uk/wp-content/uploads/2026/12/chainsaw-windows-event-log-sigma-hunting-1024x576.webp)

## What is Chainsaw?

Chainsaw is a single Rust binary from WithSecure Countercept that searches and hunts through Windows forensic artefacts: event logs first, and also the MFT, the SRUM database and the shimcache. It hunts with two kinds of rule, its own Chainsaw rules and Sigma, the vendor-neutral detection format, which it converts on load using a mapping file that tells it which event log field each Sigma field refers to. The README is candid about why it exists: Countercept needed something for incident response on estates where its EDR was not installed when the compromise happened. It is GPL-3.0 licensed, and the current release is 2.18.3, published on 24 December 2026.

Advertisement

The archive’s last word on this job was [APT-Hunter](https://www.darknet.org.uk/2021/03/apt-hunter-threat-hunting-tool-via-windows-event-log/) in 2021. Chainsaw does the same job with the whole public Sigma rule set behind it, in one command.

## How to install Chainsaw on Linux and Windows

Get it from the [2.18.3 release page](https://github.com/WithSecureOpenSource/chainsaw/releases/tag/v2.18.3). The simplest download is the all-in-one bundle, which unpacks to a `chainsaw` folder holding a binary for each platform, the Sigma rules, Chainsaw’s own rules, the mapping files and the EVTX-ATTACK-SAMPLES collection of event logs recorded from real attack techniques. Every file on the release page has a SHA-256 digest beside it. On Linux:

unzip chainsaw\_all\_platforms+rules+examples.zip
cd chainsaw
mv chainsaw\_x86\_64-unknown-linux-gnu chainsaw
./chainsaw --version

|  |  |
| --- | --- |
| 1  2  3  4 | unzip chainsaw\_all\_platforms+rules+examples.zip  cd chainsaw  mv chainsaw\_x86\_64-unknown-linux-gnu chainsaw  ./chainsaw --version |

On Windows, the same folder holds the Windows build. From PowerShell in that folder:

.\chainsaw\_x86\_64-pc-windows-msvc.exe --version

|  |  |
| --- | --- |
| 1 | .\chainsaw\_x86\_64-pc-windows-msvc.exe --version |

There are binary-only downloads too. I used the Linux one, `chainsaw_x86_64-unknown-linux-gnu.tar.gz` (3,809,900 bytes), with the bundle (52,379,524 bytes) for the rules and samples, and both matched their published digests. `chainsaw --version` reported `chainsaw 2.18.3`. The commands below run from inside the bundle’s `chainsaw` folder.

To build it yourself, the README’s route is a clone and Cargo:

git clone https://github.com/WithSecureLabs/chainsaw.git
cd chainsaw
cargo build --release

|  |  |
| --- | --- |
| 1  2  3 | git clone https://github.com/WithSecureLabs/chainsaw.git  cd chainsaw  cargo build --release |

The binary ends up in `target/release`. Since version 2 the Sigma rules and the sample logs are not part of the repository, so if you build from source, clone [SigmaHQ’s sigma](https://github.com/SigmaHQ/sigma) and EVTX-ATTACK-SAMPLES alongside it, or take the bundle for the rules and samples.

Advertisement

Expect your antivirus to object. The README warns that some engines flag Chainsaw, usually because the sample logs and Sigma rules are full of strings like “mimikatz”, and occasionally the binary itself. Unpack it somewhere you can exclude, or on an analysis box, rather than fighting the alert on a production machine.

## How to hunt Windows event logs with Sigma rules in Chainsaw

`chainsaw hunt` takes a folder of logs, the Sigma rules with `-s`, the mapping with `--mapping` and, optionally, Chainsaw’s own rules with `-r`. I ran it in a sandbox with no network, over the sample logs:

./chainsaw hunt EVTX-ATTACK-SAMPLES/ -s sigma/ --mapping mappings/sigma-event-logs-all.yml -r rules/

|  |  |
| --- | --- |
| 1 | ./chainsaw hunt EVTX-ATTACK-SAMPLES/ -s sigma/ --mapping mappings/sigma-event-logs-all.yml -r rules/ |

It printed its banner, then the two numbers that frame everything else:

[!] Loaded 3877 detection rules (1884 not loaded)
[+] Loading forensic artefacts from: /in/chainsaw/EVTX-ATTACK-SAMPLES/ (extensions: .evt, .evtx, .mft, .bin, .$MFT)
[+] Loaded 278 forensic artefacts (46.5 MiB)

|  |  |
| --- | --- |
| 1  2  3 | [!] Loaded 3877 detection rules (1884 not loaded)  [+] Loading forensic artefacts from: /in/chainsaw/EVTX-ATTACK-SAMPLES/ (extensions: .evt, .evtx, .mft, .bin, .$MFT)  [+] Loaded 278 forensic artefacts (46.5 MiB) |

Then came the detections, grouped and printed as tables, ending with `1833 Detections found on 1135 documents`. The “not loaded” figure is the count of rules Chainsaw could not load, and it is the only measure of coverage the output gives you.

For a real case, the README’s examples add `--csv --output results` to write CSV into a results folder, `--json` for something to feed another tool, and `--from` and `--to` to cut the hunt down to a time window. One thing the help does not make obvious: `--no-banner` is a global option, so it goes before the subcommand. `chainsaw hunt --no-banner ...` fails with `unexpected argument '--no-banner' found`; `chainsaw --no-banner hunt ...` works.

## How to search Windows logs with Chainsaw

When you already know what you are looking for, `chainsaw search` skips the rules and greps the parsed events. `-i` makes it case-insensitive:

./chainsaw --no-banner search mimikatz -i EVTX-ATTACK-SAMPLES/

|  |  |
| --- | --- |
| 1 | ./chainsaw --no-banner search mimikatz -i EVTX-ATTACK-SAMPLES/ |

Over the samples it loaded 346 files and reported `Found 12 hits`, each printed as the full event in YAML. That is the format to read when a hunt has pointed you at a host and a time and you want every field of the event, not the summary table. The README also shows `-t` for a field condition such as `'Event.System.EventID: =4104'` and `-e` for a ...