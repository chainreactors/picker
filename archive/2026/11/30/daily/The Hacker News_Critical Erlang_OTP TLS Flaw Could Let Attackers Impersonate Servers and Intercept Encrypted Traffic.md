---
title: Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic
url: https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html
source: The Hacker News
date: 2026-11-30
fetch_date: 2026-12-01T18:17:08.181705
---

# Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic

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

# [Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic](https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html)

**Ravie Lakshmanan**Nov 30, 2026Network Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjSV7VTLNMK923QJh8PgwDBLvHpDfXp0nPkruTsKNpTxvql17Egs7oaHcn_ULspUPfy0vdzPs3odx69ae4LKf4IlUhZSQMmuWm6rkT48-RcYdSH2ZOJmd0HGAMVjro9ALQH8gBlby1iOSN55mni-mJGsvZ1LdFul6LNe3Lb2y8dmo1WrBL_nAkVbAcZp2GY/s1700-nu-rw-lo-l85-e365/erlang.jpg)

A critical security flaw has been disclosed in the Erlang/Open Telecom Platform (OTP) TLS client implementation that an attacker could exploit to impersonate a legitimate HTTPS/TLS server and intercept encrypted communication.

The vulnerability, tracked as **CVE-2026-124286**, carries a CVSS score of 9.1 out of 10.0.

"An Erlang/OTP TLS client configured with full server authentication completes a TLS 1.2 handshake for example an ECDHE\_RSA cipher suite when a malicious server sends no Certificate message and an unsigned ServerKeyExchange (that is, anonymous ECDH presented as an authenticated suite)," the maintainers [said](https://github.com/erlang/otp/security/advisories/GHSA-7mff-v332-665j) in an advisory released last week.

Security researcher Philip Calvin has been credited with discovering and reporting the flaw. It affects the following versions -

* OTP >= 17.0 (Fixed in 29.0.3, 28.5.0.9, 27.3.4.14)
* ssl >= 5.3.4 (Fixed in 11.7.3, 11.6.0.8, 11.2.12.10)

Successful exploitation of CVE-2026-124286 can allow an attacker to trigger the flaw, bypass crucial authentication checks, and negotiate a TLS 1.2 handshake without sending a digital certificate to prove its identity. As a result, a client incorrectly accepts the connection as authenticated.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/threat-protection-d)

An attacker in an adversary-in-the-middle (AitM) position could therefore impersonate a legitimate server to an affected client, and read and modify all traffic, even when the client is configured for full server authentication.

The flaw impacts Erlang applications acting as TLS clients. As workarounds, it's recommended to use TLS-1.3 only. TLS 1.3 connections are not affected.

"As a last resort, a client that must use TLS 1.2 and cannot yet take the fix can offer only static RSA key transport suites, which have no ServerKeyExchange and so are not subject to the unsigned-SKX bypass," Erlang said.

However, this option is discouraged because static RSA does not provide forward secrecy and many servers no longer support these cipher suites, causing the TLS handshakes to fail. It's essential that users move to a patched release, or restrict the client to TLS 1.3.

Over the last year, four critical-severity flaws in Erlang/OTP have been addressed, including [CVE-2025-32433](https://thehackernews.com/2025/04/critical-erlangotp-ssh-vulnerability.html) (CVSS score: 10.0), [CVE-2022-37026](https://github.com/erlang/otp/security/advisories/GHSA-f7jg-qm7f-ppm8) (CVSS score: 9.8), [CVE-2026-55953](https://github.com/erlang/otp/security/advisories/GHSA-c6cw-pr89-w882) (CVSS score: 9.1), and [CVE-2026-89422](https://github.com/erlang/otp/security/advisories/GHSA-rgxr-4g4w-j875) (CVSS score: 9.3).

Following public disclosure of CVE-2025-32433, the vulnerability [came under active exploitation](https://thehackernews.com/2025/08/researchers-spot-surge-in-erlangotp-ssh.html) in the wild in attacks targeting healthcare, agriculture, media and entertainment, and high technology sectors in the U.S., Canada, Brazil, India, and Australia to deliver reverse shells.

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](#link_share)
[**](#link_share)
[**](#link_share)
**

[**Tweet](#link_share)

[**Share](#link_share)

[**Share](#link_share)

**Share

**
[**Share on Facebook](#link_share)
[**Share on Twitter](#link_share)
[**Share on Linkedin](#link_share)
[**Share on Reddit](#link_share)
[**Share on Hacker News](#link_share)
[**Share on Email](#link_share)
[**Share on WhatsApp](#link_share)
[![Facebook Messenger](data:image/png;base64...)Share on Facebook Messenger](#link_share)
[**Share on Telegram](#link_share)

SHARE **

[Authentication bypass](https://thehackernews.com/search/label/Authentication%20bypass), [cryptography](https://thehackernews.com/search/label/cryptography), [Man-in-the-Middle Attacks](https://thehackernews.com/search/label/Man-in-the-Middle%20Attacks), [network security](https://thehackernews.com/search/label/network%20security), [TLS](https://thehackernews.com/search/label/TLS), [Vulnerability](https://thehackernews.com/search/label/Vulnerability)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

WhatsApp Patches 3 Security Flaws, Including Android Bug Suspected of Use in Scams](https://thehackernews.com/2026/11/whatsapp-patches-3-security-flaws.html)

[![The Hacker News](data:image/svg+xml;base64...)

Linux KVM Flaw CVE-2026-99312 Lets Guest VMs Access Host Memory on AMD Hosts](https://thehackernews.com/2026/11/new-linux-kvm-flaw-cve-2026-99312-lets.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Exploit Critical Cisco Expressway Flaw, Breach Four Devices and Reach Internal Network](https://thehackernews.com/2026/11/hackers-exploit-critical-cisco.html)

[![The Hacker News](data:image/svg+xml;base64...)

New Unpatched Windows 0-Day FastUnlock Lets Someone Holding a Locked PC Run Programs on It](https://thehackernews.com/2026/11/new-unpatched-windows-0-day-fastunlock.html)

[![The Hacker News](data:image/svg+xml;base64...)

ThreatsDay: GPT-6.2 Jailbreak Flaws, Bubbl...