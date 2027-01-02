---
title: ThreatsDay: FBI Data Breach, Record OpenSSH Fixes, AI-Run Ransomware and 17 More Stories
url: https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html
source: The Hacker News
date: 2027-01-01
fetch_date: 2027-01-02T08:41:50.399596
---

# ThreatsDay: FBI Data Breach, Record OpenSSH Fixes, AI-Run Ransomware and 17 More Stories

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

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi8LFyS-4lUgG54DwAEPpPTQMeP9GBt6lq2HD9z6-VoPwYM3Ct_DskIgieVQS1QFJJOY666uHN6qekW2SyyPRnhe364u1BV_w7vhm9DH3D8izmfJlCrfGzDILPIK0aH7rWKwcMDo4wCMBFJHdhWlJHrD058gl4heSMzpDAlbeJDSqpZ1oRdKGeitjuYNnw5/s727-nu-rw-lo-l85-e365/tl-d.jpg)](https://thehackernews.uk/trust-agent-guide-d)

# [ThreatsDay: FBI Data Breach, Record OpenSSH Fixes, AI-Run Ransomware and 17 More Stories](https://thehackernews.com/2027/01/threatsday-fbi-data-breach-record.html)

**Ravie Lakshmanan**Jan 01, 2027Hacking News / Cybersecurity

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgPnbazKB4VuY65Vp3PzRDbZ_N-Cb41YjnQHlH71q8Ppv53zFqj6GV_R__oApE0bqlxXKVsCsK1eYpu5U9Y_EfMOvlbYzHZ2Gu4WWjZXlcNeGmXkb93VtdZQx_dMCsaZycT2pAsLoCWo2QdVD-4wDG4D4HqscmHisS4CXYQog7-4uSEkfnpOj-B6Y0SaLsR/s1700-nu-rw-lo-l85-e365/tt-day.jpg)

Some of the software showing up in this week's crime reports is stuff you'd happily pay for. Remote support tools, for one. The people using them to break into networks have little reason to build their own. Even an upgrade meant to make digital wallets safer has ended up costing users millions.

AI is making things messier in both directions. Researchers are finding bugs faster, criminals are handing more work to machines, and a few lines in an overlooked instruction file can become a security problem.

Even people on hacking forums are having their private messages leaked. Nobody seems particularly good at keeping track of what they've put their trust in. That makes for some interesting reading this week.

1. $36 million crypto theft

   [Bittensor Discloses Hack Cost About 230,000 TAO](https://x.com/opentensor/status/2138393471140716553)

   The Opentensor Foundation has [disclosed](https://x.com/opentensor/status/2138393471140716553) that decentralized AI network Bittensor suffered a security incident when unknown threat actors exploited a flaw in RISC Zero ([GHSA-2hwm-f3w3-mqh4](https://github.com/risc0/risc0/security/advisories/GHSA-2hwm-f3w3-mqh4)), a third-party post-quantum migration library used to verify wallet ownership during migration, to take control of six Bittensor accounts and transfer approximately 229,000 TAO (worth about $36 million) out of five of them. Roughly 91,000 TAO has been recovered. "The attacker exploited a wallet migration feature introduced on December 10 that lets existing wallets transition to post-quantum keys," the foundation said. "RISC Zero disclosed the vulnerability and released a fix on December 15, but Bittensor's protocol developers had not yet applied it when the attack took place on December 30." According to [Chainalysis](https://x.com/chainalysis/status/2138390995612160312), the Bittensor incident is linked to at least six recent DeFi hacks, including Neptune Finance, Kai Finance, and SynFutures, thanks to an operational error by the attacker, with Arisk also [finding](https://x.com/Arisk_io/status/2138532990804545926) that funds from the Bittensor exploit flowed through a network of wallets linked to 19 incidents dating back to September 2026.
2. Malicious extensions target finances

   [Portuguese Pop-Up Campaign Uses Browser Extensions to Steal Financial Data](https://www.fortinet.com/blog/threat-research/portuguese-pop-up-campaign-uses-browser-extensions-to-steal-financial-data)

   A multi-stage Windows-focused campaign has been observed using Microsoft impersonation and malicious browser extensions to target financial accounts. The attack campaign deploys a malicious browser extension to harvest sensitive data and perform unauthorized operations over WebSocket connections. Specifically, it installs an extension masquerading as a generic viewer alongside a remote access module. Throughout the attack, the threat actor makes use of spoofed Microsoft-branded components to appear legitimate and evade detection. "This campaign impersonates Microsoft software by using forged metadata, embedded comments, deceptive error messages, and common library names to reduce suspicion," Fortinet [said](https://www.fortinet.com/blog/threat-research/portuguese-pop-up-campaign-uses-browser-extensions-to-steal-financial-data). "It silently deploys a browser-based remote access module and a malicious extension to enable automated monitoring and remote control. The extension uses dynamic, server-supplied monitoring configurations to mirror legitimate site layouts and capture targeted data. Its dual-channel architecture supports C2 communication, monitoring, and data exfiltration over HTTP and WebSocket connections."
3. Unprecedented wave of bug fixes

   [OpenSSH Releases OpenSSH 10.7](https://www.openssh.org/txt/release-10.7)

   OpenSSH has [released](https://www.openssh.org/releasenotes.html) OpenSSH [version 10.7](https://www.openssh.org/txt/release-10.7) with an "unprecedented number of bug fixes," including some with security impact. "To put this in perspective, in the 2.5 months between openssh-10.6 and 10.7, more changes were committed than in the entirety of 2025," OpenSSH said. "This volume is due to reports from a large number of community members and to Anthropic's OSS scanner. This release also constitutes the OpenSSH project's initial response to the growing uncertainty about classical cryptography, especially Finite Field cryptography and Elliptic Curve cryptography in 256-bit prime fields. Our focus is to facilitate the move to post-quantum cryptography as quickly as possible, to prefer interim classical algorithms with increased security margin for cases where this is not immediately practical, and to accelerate deprecation of classical algorithms, starting with those with the least security margin. This release contains a number of new features and other changes towards this goal; there will be more to come." OpenSSH said it will be making more frequent releases to patch vulnerabilities to counter the risk posed by AI-assisted vulnerability discovery. "We have seen a number of cases where a security bug identified by AI tools is subsequently independently discovered by a different researcher," the maintainers said. "This suggests that adversaries who do not report bugs to OSS projects are likely to be able to discover these bugs too."
4. HTTPS interception risk

   [CVE-2026-114015 Capture Open-Source Tool Released](h...