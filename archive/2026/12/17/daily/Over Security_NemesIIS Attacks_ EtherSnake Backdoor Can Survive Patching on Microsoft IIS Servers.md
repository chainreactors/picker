---
title: NemesIIS Attacks: EtherSnake Backdoor Can Survive Patching on Microsoft IIS Servers
url: https://any.run/cybersecurity-blog/nemesiis-ethersnake-backdoor/
source: Over Security
date: 2026-12-17
fetch_date: 2026-12-18T07:28:42.053357
---

# NemesIIS Attacks: EtherSnake Backdoor Can Survive Patching on Microsoft IIS Servers

[![ANY.RUN's Cybersecurity Blog](https://any.run/cybersecurity-blog/wp-content/uploads/2026/02/anyrun-logo.svg)](https://any.run)
/
[BLOG](https://any.run/cybersecurity-blog/)

* [Guides and tutorials](https://any.run/cybersecurity-blog/guides/)
* [Research](https://any.run/cybersecurity-blog/research/)
* Categories
  + [Malware Analysis](https://any.run/cybersecurity-blog/category/malware-analysis/)
  + [SOC & MSSP Strategy](https://any.run/cybersecurity-blog/category/soc-mssp-strategy/)
  + [Customer Success Story](https://any.run/cybersecurity-blog/category/customer-success/)
  + [Service Updates](https://any.run/cybersecurity-blog/category/service-updates/)
  + [Instructions on ANY.RUN](https://any.run/cybersecurity-blog/category/instructions/)
  + [Cybersecurity Lifehacks](https://any.run/cybersecurity-blog/category/lifehacks/)
  + [News](https://any.run/cybersecurity-blog/category/news/)
* [Write for us](https://any.run/cybersecurity-blog/write-for-us/)
* [Go to service](https://app.any.run/)
* [Register for free](https://app.any.run/?register)
* [Register for free](https://app.any.run/?register)

* Search

[![ANY.RUN's Cybersecurity Blog](https://any.run/cybersecurity-blog/wp-content/uploads/2026/02/anyrun-logo.svg)](https://any.run)
/
[BLOG](https://any.run/cybersecurity-blog/)

* [Guides and tutorials](https://any.run/cybersecurity-blog/guides/)
* [Research](https://any.run/cybersecurity-blog/research/)
* Categories
  + [Malware Analysis](https://any.run/cybersecurity-blog/category/malware-analysis/)
  + [SOC & MSSP Strategy](https://any.run/cybersecurity-blog/category/soc-mssp-strategy/)
  + [Customer Success Story](https://any.run/cybersecurity-blog/category/customer-success/)
  + [Service Updates](https://any.run/cybersecurity-blog/category/service-updates/)
  + [Instructions on ANY.RUN](https://any.run/cybersecurity-blog/category/instructions/)
  + [Cybersecurity Lifehacks](https://any.run/cybersecurity-blog/category/lifehacks/)
  + [News](https://any.run/cybersecurity-blog/category/news/)
* [Write for us](https://any.run/cybersecurity-blog/write-for-us/)
* [Go to service](https://app.any.run/)
* [Register for free](https://app.any.run/?register)
* [Register for free](https://app.any.run/?register)

* Search

[![ANY.RUN's Cybersecurity Blog](https://any.run/cybersecurity-blog/wp-content/uploads/2026/02/anyrun-logo.svg)](https://any.run)
/
[BLOG](https://any.run/cybersecurity-blog/)

* Search

![NemesIIS Attacks: EtherSnake Backdoor Can Survive Patching on Microsoft IIS Servers](https://any.run/cybersecurity-blog/wp-content/uploads/2026/12/EtherSnake_cover-scaled.png)

[Malware Analysis](https://any.run/cybersecurity-blog/category/malware-analysis/)

# NemesIIS Attacks: EtherSnake Backdoor Can Survive Patching on Microsoft IIS Servers

December 17, 2026

[Add comment](#comments-24831)
1157 views
20 min read

[Home](https://any.run/cybersecurity-blog/)[Malware Analysis](https://any.run/cybersecurity-blog/category/malware-analysis/)

NemesIIS Attacks: EtherSnake Backdoor Can Survive Patching on Microsoft IIS Servers

#### Recent posts

* [![](https://any.run/cybersecurity-blog/wp-content/uploads/2026/12/EtherSnake_cover-1024x497.png)

  #### NemesIIS Attacks: EtherSnake Backdoor Can Survive Patching on Microsoft IIS Servers

  1157
  0](https://any.run/cybersecurity-blog/nemesiis-ethersnake-backdoor/)
* [![](https://any.run/cybersecurity-blog/wp-content/uploads/2026/12/cover-1024x497.png)

  #### How to Get More from Your Security Investments with Actionable Threat Intelligence

  2870
  0](https://any.run/cybersecurity-blog/increase-roi-with-threat-intelligence/)
* [![](https://any.run/cybersecurity-blog/wp-content/uploads/2026/12/G2_winter-1024x497.png)

  #### ANY.RUN Celebrates Continued G2 Recognition With New Awards

  3922
  0](https://any.run/cybersecurity-blog/g2-awards-winter-2027/)

[Home](https://any.run/cybersecurity-blog/)[Malware Analysis](https://any.run/cybersecurity-blog/category/malware-analysis/)

NemesIIS Attacks: EtherSnake Backdoor Can Survive Patching on Microsoft IIS Servers

**Did your team patch NemesIIS (CVE-2026-142748)? Attackers may still have access to your Microsoft IIS servers.**

Microsoft patched the critical ASP.NET flaw on December 8, 2026. But attackers who got in earlier may have left a backdoor behind.

After reviewing **100 Sandbox analyses**, [ANY.RUN](https://any.run/?utm_source=anyrunblog&utm_medium=article&utm_campaign=nemesiis-ethersnake-backdoor&utm_term=171226&utm_content=linktolanding) researchers identified EtherSnake, uncovered evidence of a possible connection to EtherRAT, and traced how its operator switched command servers via Ethereum in under four hours.

Here’s what we found and where your SOC should look for signs of compromise.

## Key Research Findings

* **NemesIIS is the likely entry point on Microsoft IIS servers:** An encoded PowerShell command downloads the malicious loader, triggering an infection chain that requires no further user interaction.
* **Code analysis confirmed the presence of EtherSnake:** Our researchers found that 265 of 274 lines from an October EtherSnake build appeared in the same order in the December implant after normalization.
* **New evidence suggests a connection to EtherRAT:** A November Python build shared an Ethereum contract and wallet with earlier Node.js samples associated with EtherRAT.
* **The operator changed C2 addresses in under four hours:** Ethereum transaction records show that the original address was replaced just 3 hours and 47 minutes after it was first registered in the contract.
* **EtherSnake can execute arbitrary Python code remotely:** In one recorded Sandbox session, the backdoor opened a command shell and listed the host’s disks.
* **The US accounted for 43% of related Sandbox analyses:** ANY.RUN TI Lookup identified 101 campaign-related analyses from users in 24 countries on December 10–11.

## Meet EtherSnake, the Backdoor Your Team May Have Missed During the NemesIIS Attacks

Attackers are using NemesIIS (CVE-2026-142748), a flaw in ASP.NET on .NET Framework, to install EtherSnake on internet-facing Microsoft Internet Information Services (IIS) servers. EtherSnake is a Python backdoor, referred to below as the implant, that reads its command-and-control (C2) address from an Ethereum smart contract. One blockchain transaction lets the operator change the C2 address that infected hosts receive on their next successful lookup. As of December 11, 2026, the address had changed once.

ANY.RUN / THREAT INTELLIGENCEDecember 11, 2026

## EtherSnake

Python backdoor · Ethereum-based C2

9.8

CVSS score

Critical vulnerability

Dec 9

Earliest known activity

Domain registration

Target
:   Internet-facing Microsoft IIS servers

Likely entry point
:   CVE-2026-142748

Unauthenticated code execution in ASP.NET on .NET Framework

Malware lineage
:   Likely a Python port of EtherRAT

Security patch
:   December 8, 2026

Reveal technical infrastructure

### INFRASTRUCTURE PROFILE

Delivery server`45[.]86[.]68[.]64`

Loader path: /1[.]ps1

Copy

C2 resolution · Ethereum contract`0xe2204a0869ace9db931fb79730ae9fa867a67de8`

Blockchain-based address resolution

Copy

Current C2 address`proxy2[.]plexmex1bcd[.]tech`

Confirmed in the contract on December 11, 2026

Copy

Explore the EtherSnake Campaign

Find related sandbox analyses using the loader hash and IP addresses identified in this research.

[Investigate EtherSnake in TI Lookup (opens in a new tab)](https://intelligence.any.run/analysis/lookup?utm_source=anyrunblog&utm_medium=article&utm_campaign=nemesiis-ethersnake-backdoor&utm_term=171226&utm_content=linktotilookup#%7B%22query%22%3A%22sha256%3A%5C%22802d0178d4577b71094561bf590cb682c0fb4fcb8d5797e6ad4c2ade4f23edb9%5C%22%20or%20destinationIP%3A%5C%2245.86.68.64%5C%22%20or%20destinationIP%3A%5C%2268.164.5.179%5C%22%22%2C%22daterange%22%3A180%7D)
Back to threat profile

## One Compromised IIS Server Can Put Revenue and Customer Data at...