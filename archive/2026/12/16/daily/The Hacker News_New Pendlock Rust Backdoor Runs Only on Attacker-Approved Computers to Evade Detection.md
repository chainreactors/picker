---
title: New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade Detection
url: https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html
source: The Hacker News
date: 2026-12-16
fetch_date: 2026-12-17T07:59:34.291408
---

# New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade Detection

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

# [New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade Detection](https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html)

**Ravie Lakshmanan**Dec 16, 2026Cyber Espionage / Threat Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj-8aGadnhNF8tZk6x0qF21T5qiWcl88Y5v0nblSOOLWuC5LzCJ4r2MpVOmzeCAwwWQO5GaJHkmLp8fVphvzycy5FzaOpq1qe-1BqxtYez1AYnmaVIT8n_Re7tyU_C4cJmOiFxd0M2YJstz8ozwbnj3Fg6gLzxKGq8AmyiHMMFPR3LP9lj9dyaVwK8fbYst/s1700-nu-rw-lo-l85-e365/rust-malware.jpg)

Cybersecurity researchers have disclosed details of a new Rust backdoor called **Pendlock** that executes only on machines the operator has approved.

The backdoor, according to Bitdefender, has been detected in two intrusions at a U.K. and an Italian organization. The malware was first detected in October 2026.

"The stager fingerprints the host and waits as the server holds it in 'pending,' and only on approval does it receive the main implant," Bitdefender [said](https://businessinsights.bitdefender.com/pendlock-rust-implant-malware-research). "That implant arrives re-encrypted with a fresh key and locked to the computer name the stager reported, so a copy taken anywhere else exits immediately."

The approval gate mechanism is significant as it evades sandboxes and ensures each download is unique, thereby defeating hash-based detection. If the server response is "denied," no payload is released, and the stager exits.

The attack leverages a known technique called environmental keying, which uses cryptography to constrain execution to a specific target environment based on values present only on that machine, such as computer name, network shares, and volume serial number.

"By generating the decryption keys from target-specific environmental values, environmental keying can make sandbox detection, anti-virus detection, crowdsourcing of information, and reverse engineering difficult," MITRE [notes](https://attack.mitre.org/techniques/T1480/001/) in its ATT&CK framework.

"These difficulties can slow down the incident response process and help adversaries hide their tactics, techniques, and procedures (TTPs)."

Pendlock is no different in that the malware is locked to the victim, with the threat actor building the implant for one particular computer. If it's copied to any other machine, it terminates immediately and does not trigger the malicious behavior.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Bitdefender's analysis has found that attempts to run Pendlock at the U.K. organization were blocked by endpoint security solutions. However, that was not the case with an earlier victim in Italy, where the malware did execute, ultimately leading to the discovery of an older C++ version and a Go-based Linux RAT called Orion that share the same infrastructure backend.

Pendlock is also a Rust rewrite of OpsAgent, a C++ remote access trojan linked to an extortion threat group called [AuditTeam](https://www.dexpose.io/auditteam-strikes-russian-software-leader-i-sys/), according to Kaspersky. Attacks mounted by the crew have targeted dozens of organizations in Russia, Italy, the Philippines, Hong Kong, Senegal, Finland, and China. The campaign is assessed to have begun in January 2026.

Ransom notes dropped by AuditTeam demand an 'Audit & Consulting fee' in exchange for vulnerability reports, framing extortion as a paid security audit that Kaspersky has called a distinctive model among ransomware groups.

OpsAgent offers file system management, process injection, privilege escalation, keylogging, screenshot capture, shellcode injection, and network pivoting capabilities. Over the course of the campaign, the framework has witnessed a transition from C++ to Rust (called OpsAgent-rs), while adding new capabilities including interactive shells, directory creation, and WebSocket upgrades.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEizxELAtccrJR4YEzrlM-QARScJsiwCqW6XgVZudidqWVc9_BP2xSSa2WZT0WCiUE34iBUHVO4RqPEljanqL_cyKZ6KHGOtOvzfHhi-Yl7_9RaSEdYxN6PRhFVZ6O_QUuu9ifkCHiHCiaAqh72wUFMlKHe4jvUY14aXUJMws768cXGtiD30RYrQPf38g8h_/s1700-nu-rw-lo-l85-e365/bit-1.png)

"Its command-and-control domains use Amazon CloudFront subdomains, which OpsAgent discovers via a public GitHub repository," security researcher Vladimir Nestor [said](https://securelist.com/auditteam-opsagent-forced-audit/122031/). "Two specialized modules extend its functionality. These tools let the group neutralize defenses and optionally destroy data."

This includes an antivirus/endpoint detection and response (AV/EDR) killer module that uses a signed Jiangmin driver to disable security programs, and a cryptor module that terminates database processes, encrypts files, and removes shadow copies.

Pendlock extends OpsAgent with a multi-stage deployment process and an approval gate that ties the main implant to a single victim. The stager is launched by a loader that only opens in the victim's domain. The loader is used to sideload a DLL, which is used to decrypt the Pendlock stager and run it inside a hidden, suspended "msiexec.exe" process.

Specifically, the loader derives its key material from the system's Active Directory (AD) DNS domain name, binding its functionality to the organization. The second lock is what restricts the implant to the one computer.

Next, the command-and-control (C2) server builds the implant for the host that sent the request and embeds a hash of that machine's computer name inside its encrypted configuration. The implant then constructs the hash of the computer name at its end and compares the result with the sealed value. It proceeds only if the values match.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjTR0S6qOBtKYApaDMaDZRemeTfg9EJQHS1Fvv9nKv3IZwnnlGgBbyZsur7b2WxCRl6-CltLIpsaZJs6PcPnaHDQCNOQuQIGYatgsY5CvUGlgYVwICh7Z5w-TzWtA...