---
title: CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm Package's SVG Logo
url: https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html
source: The Hacker News
date: 2026-12-28
fetch_date: 2026-12-29T09:00:06.951819
---

# CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm Package's SVG Logo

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

# [CryRaster Hides 64 MB Windows Installer for CryBound RAT in npm Package's SVG Logo](https://thehackernews.com/2026/12/cryraster-hides-64-mb-windows-installer.html)

**Ravie Lakshmanan**Dec 28, 2026Malware / Developer Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjC95KY9wI6LrWqfzAPLD3F5NRr5a7u2vLJEAkKc6Dv8oFwypHHzSHjNgSXZ7R8tUY-HkQL-pRk5pyNlKBdGPfOZdSRUlAxQUP115Ppe_zAWclyhZuvsTUGtELkL3loW2WzDoFn60ZZgNS-laNDtBNI81iWmdLp03e6oHS8mKSco3TuGmm_eBoVYboun7Pl/s1700-nu-rw-lo-l85-e365/npm-svg.jpg)

Cybersecurity researchers have disclosed details of a sophisticated malware campaign dubbed **CryRaster** that employs three seemingly harmless npm packages to distribute a Windows remote access trojan (RAT).

The malware kit, [according](https://safedep.io/blog/raster-svg-npm-svg-dropper) to SafeDep, is split across the three packages so that no single package detonates the attack. The packages in question, which have been taken down from npm, are listed below -

* raster-svg
* raster-decode
* raster-run

"No public package runs anything. raster-svg reads a file," SafeDep said. "raster-decode decrypts a buffer and checks that it is a Windows program. Neither has install scripts, network calls or code that starts a process."

What's more, the code for "raster-run" is in npm [staged publishing](https://docs.npmjs.com/staged-publishing/), allowing it to stay private until a maintainer reviews and approves it with two-factor authentication before it's publicly available.

"The publisher approved raster-decode and raster-svg within four minutes, but not raster-run. npm serves only this placeholder for it," SafeDep added.

"Staging does not protect anyone here, because the attacker is the person who approves the release. The attacker can keep the launcher uploaded and ready. Until the attacker approves it, scanners and researchers can read only the two packages that do nothing alone."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Specifically, "raster-svg" has been found to contain an SVG logo file, which embeds an encrypted 64 MB Windows installer in its [<metadata> block](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Element/metadata). The second package, "raster-decode," uses a hard-coded key to decrypt the payload. In the final stage, "raster-run" serves as a launcher for the installer.

The installer is signed with a fake certificate and is used to deliver an Electron app with an obfuscated loader ("lib/app.js") that checks for the presence of sandboxes and then contacts an external server ("breakingxz[.]lat") to fetch a cryptographic key for decoding an encrypted second stage ("lib/cry.bin") also present within the app.

In the final stage, the decrypted payload checks in with the same server to download and deploy the RAT ("cry\_advanced.dll"). The malware is an "Advanced" build of the CryBound RAT that's advertised under a malware-as-a-service (MaaS) model starting at $80 per month.

It establishes communication with its command-and-control (C2) server ("artxz[.]lat") to accept 38 remote commands from the operator. It can steal Discord account secrets and backup codes, passwords and cookies from 11 web browsers, and eight cryptocurrency wallets, and stream the screen, capture webcam and microphone data, and run PowerShell commands.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgtcGRIIG6UL46lV7cGrZdz-_tko0AuUAlkysCHEzmC6N62LO7nuFd7EG2Il_WtzyccTfYh_E7uEejkvOYhVqQLJ20e9B4z1VhYIslAn1sIah_MEgYT8rwsiQZ09DedCfiJf19AUMTi6bq4Qp_mLWIuf6Sy3bKhKgMQgkB-wNiVfB_GeFuWc3oU-Quk7jmp/s1700-nu-rw-lo-l85-e365/raster.jpg)

The supported endpoints are listed below -

* /c2/register/, to register the infection
* /c2/commands/, to get commands every 750 ms
* /c2/command/result, to send execution results
* /screenviewer/ws, to stream the screen, webcam, and microphone over a WebSocket
* /proxy/ws, to relay network connections

"It uploads stolen data to /c2/sender/ on breakingxz[.]lat, with requests signed by HMAC-SHA256," SafeDep said. "It needs a licence value from xd.txt, the file that stage 2 writes. The code is C++, and its log text is in Portuguese. One command shows a fake PIX payment screen."

The packages were published by an account named "lofy0001" with the email address "zenite.bondes\_4q@icloud.com," indicating the abuse of Apple's [Hide My Email feature](https://support.apple.com/en-us/guide/icloud/mme38e1602db/icloud), which allows users to spin up random email addresses associated with their iCloud Mail address or any email address linked to their Apple Account.

The use of the name "lofy0001" is reminiscent of prior campaigns undertaken by [LofyGang](https://thehackernews.com/2022/10/lofygang-distributed-200-malicious-npm.html), a Brazilian-origin cybercrime group with a history of publishing malicious packages on npm to distribute stealer malware and harvest user account data from Discord Nitro, gaming, and streaming services.

Earlier this year, ZenoX [disclosed](https://thehackernews.com/2026/04/brazilian-lofygang-resurfaces-after.html) that the group was targeting Minecraft players with a new stealer called LofyStealer (aka GrabBot) by distributing it under the guise of a Minecraft hack called "Slinky." Interestingly, at least one build of CryBound has been [observed](https://github.com/ViniciusZanonato/crybound-cti/blob/master/README.en.md) being propagated as a fake Minecraft mod through a compromised Discord account.

SafeDep said it also identified Portuguese language error messages in "raster-decode." This, coupled with the naming, language, and targeting overlaps, raises the possibility that the latest activity could be the work of the same threat actor.

For the attack to succeed in its present form, a developer must install "raster-svg" and "raster-decode" and run the decoder routine. Users who have installed either of the two packages are advised...