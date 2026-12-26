---
title: Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords
url: https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html
source: The Hacker News
date: 2026-12-25
fetch_date: 2026-12-26T07:58:40.107753
---

# Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords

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

# [Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords](https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html)

**Ravie Lakshmanan**Dec 25, 2026Malware / Cyber Espionage

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiGcwDxb6QWsP2-HgWeC8ocda224r38JJNJEy54e9qhWOEcyFyWUQlziY_JnwbSKFMhD-_SZmuhGf4pZRk_z1EGboeFdGptVLb4mbaH-NA-Tslp_jDSrKqy_G3W2N2kwqkWZ6avjdw5KRjMGyi4ZUFEmX2VMfDE1sMaiXizQB8gvQ0m35zgHAFHSntHugJw/s1700-nu-rw-lo-l85-e365/chrome-passwords.jpg)

Cybersecurity researchers have identified a new generation of a backdoor called **BLINDINGCAN** that has been put to use by the North Korea-linked **Lazarus Group** (aka Hidden Cobra), targeting a machine in Japan in November 2026.

"It keeps the command set and response formats of earlier builds, but its code is rewritten from scratch and now uses X25519 key agreement, ChaCha20 encryption, LZMA compression, libcurl for transport and indirect system calls," Gen Digital researcher Alexandru-Cristian Bardaș [said](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain) in an analysis published this week.

BLINDINGCAN, also referred to as AIRDRY aka ZetaNile, is a [remote access trojan](https://thehackernews.com/2022/09/north-korean-hackers-spreading.html) linked to Lazarus Group in connection with its [Operation Dream Job campaigns](https://thehackernews.com/2025/10/north-korean-hackers-lure-defense.html) since at least early 2020. It was first [publicly documented](https://www.cisa.gov/news-events/analysis-reports/ar20-232a) by the U.S. Cybersecurity and Infrastructure Security Agency (CISA) in August 2020.

Delivered via phishing emails through documents that masquerade as job offers and postings, the [malware](https://blogs.jpcert.or.jp/en/2020/09/BLINDINGCAN.html) serves as a [full-featured backdoor](https://www.sentinelone.com/blog/the-blindingcan-rat-and-malicious-north-korean-activity/) that [contacts](https://thehackernews.com/2021/10/latest-report-uncovers-supply-chain.html) an external server to conduct system reconnaissance, file and process management, keylogging, clipboard and credential theft, and arbitrary code execution.

The exact initial access vector used in the intrusion is unknown. That mechanism is used to launch malicious code inside of "svchost.exe" as a persistent service. The component is a reduced version of the backdoor, whose main responsibility is to stay connected to the command-and-control (C2) server and load the full backdoor.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The service-hosted stager self-reports to the C2 server as a Loader, while the backdoor goes by the name Core. Communication with the C2 server occurs over HTTPS POST requests. The initial exchange involves the following steps -

* The stager sends a "0x51" command to the server and expects to receive "0x51" as response with no data.
* It generates a X25519 private key and sends the computed public key with command 0x1A after encrypting it with a hard-coded ChaCha20 key ("CeOu21OF24qC1e0MpN2Y51i4t6Y10kfC").
* The server responds with its own 32-byte public key.
* Both sides compute the shared secret, which replaces the hard-coded key for the rest of the session.
* The stager sends a report containing system metadata using command "0x19."
* The stager sends a "0x5C" command with no data to request tasks.

"If none of the configured C2 servers answer after ten attempts, the stager retries using the system proxy settings instead of a direct connection, and then waits for the configured retry interval," Gen said.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiToVWpvBCYoHyGviHVnwCYMKfO5WE70jfiGxfrgjlQNDmzcpgjvEvcCYgYmk2W5Vgg22k4rA4dCJN9JLSpOBmc8uawnyCqGFkDWPyP-ME7Wu7oFY72oRYGPRmLLRfnYRDNIjtr3ljpGp6YovjRsDfqotcchcuK8Ibd7TWOZriuvLQAxdnHk8uIBRd60LIv/s1700-nu-rw-lo-l85-e365/service.png)

Besides 0x19, the malware supports three other commands -

* 0x0F, to sleep for a given number of minutes
* 0x13, to exit
* 0x1C, to download a module and load it into memory

The "0x1C" command is how BLINDINGCAN is delivered to the compromised host. A 64-bit DLL, it incorporates every feature built into the stager, but expands on its command set to support file management, process control, injection, persistence, execution of PE and DLL payloads, and plugin hosting.

The backdoor, unlike the stager, uses libcurl instead of WinINet for transport and Native API calls in place of "ntdll.dll" exports for process injection, token manipulation, handle operations, and sleeping.

For persistence, BLINDINGCAN creates a service in the privileged [netsvcs group](https://www.tanium.com/blog/back-basics-detecting-malicious-windows-services-tanium). Alternatively, when the backdoor is installed as a Local Security Authority (LSA) security package, its DLL is loaded by "lsass.exe" at the next boot, appending it to the "[HKLM\SYSTEM\CurrentControlSet\Control\Lsa](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection)," the Windows Registry key that stores configuration settings for LSA.

The latest version of the backdoor supports the same set of commands as its [October 2025 counterpart](https://thehackernews.com/2025/11/new-httptroy-backdoor-poses-as-vpn.html), while writing three DLL sideloading footholds to disk -

* %LOCALAPPDATA%\OpenAI\wkspbroker.exe and wininet.dll
* %LOCALAPPDATA%\DnsCache\AppVShNotify.exe and sspicli.dll
* %LOCALAPPDATA%\LINE\AppVShNotify.exe and sspicli.dll

The "wininet.dll" and "sspicli.dll" loaders within the "OpenAI" and "DnsCache" folders have been found to contain the same code designed to decrypt and launch an unknown encrypted payload named "dotnet.dll" using the ChaCha20 algorithm. The "sspicli.dll" loader placed in the "LINE" folder decrypts its payload f...