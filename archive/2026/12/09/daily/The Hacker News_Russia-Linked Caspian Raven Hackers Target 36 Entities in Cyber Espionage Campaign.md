---
title: Russia-Linked Caspian Raven Hackers Target 36 Entities in Cyber Espionage Campaign
url: https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html
source: The Hacker News
date: 2026-12-09
fetch_date: 2026-12-10T16:07:39.205894
---

# Russia-Linked Caspian Raven Hackers Target 36 Entities in Cyber Espionage Campaign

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

# [Russia-Linked Caspian Raven Hackers Target 36 Entities in Cyber Espionage Campaign](https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html)

**Ravie Lakshmanan**Dec 09, 2026Cyber Espionage / Phishing

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjmoXesenWihUnB8-2Psb66QUlnuKoaTj6aSZcdRZ7EmioPPSGqW5drJl3JLRbM1jU5j1y1AfS71DZA4xwlcHP84fD7xatyL5U0E_VO1UMF4hR5wV_kvxwxKhQFGdAwfl5ngcuKfGw5PjizO6DU5bHkr8kpGjjfAocTw70EUhJ1Pt5sLccIXOWODvVPwpru/s1700-nu-rw-lo-l85-e365/raven.jpg)

Cybersecurity researchers have disclosed details of a cyber espionage campaign targeting energy, defense, government, and aviation organizations across Central Asia and the Caucasus.

The activity, tracked by Check Point Research (CPR) under the moniker **Caspian Raven**, is assessed to be a Russian state-aligned operation targeting Kazakhstan, Uzbekistan, Armenia, Azerbaijan, Georgia, and Türkiye. The threat actor was first identified in October 2026.

"Caspian Raven uses reverse SSH tunnels to gain interactive remote access to targeted machines and later deploys Cloudflare Tunnel (cloudflared) on Windows to maintain that access," Check Point [said](https://research.checkpoint.com/2026/caspian-raven-targets-energy-and-defense-across-the-caucasus/) in a report published today. "The actor also scans internal networks for [SMB](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview) [Server Message Block] services."

It's believed that the end goal of the sustained cyber espionage effort is to collect email from Microsoft Exchange mailboxes, while likely relying on compromised email accounts to send additional phishing emails carrying malware-laced documents.

Check Point said the phishing document used by Caspian Raven shares persistence and response-checking techniques with a threat cluster referred to as [TAG-110 and UAC-0063](https://thehackernews.com/2025/01/uac-0063-expands-cyber-attacks-to.html), which is known to overlap with the Russian nation-state hacking group APT28.

In tandem, the adversary has been observed targeting internet-facing Fortinet FortiGate firewalls and SSL-VPN gateways with the goal of obtaining initial access to victim networks. Infrastructure associated with the attackers has also been found scanning IP cameras in Ukraine.

Attack chains mounted by Caspian Raven primarily revolve around password spraying, spear-phishing, and legitimate tunneling tools, with the threat actor striking internet-facing edge devices and Outlook Web Access (OWA) servers with a list of common passwords against multiple accounts at the same time.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

In one attack sequence highlighted by Check Point, a spear-phishing email bearing a Word document with an embedded [VBA macro](https://learn.microsoft.com/en-us/microsoft-365-apps/security/internet-macros-blocked) is used to persuade recipients into [enabling the content](https://thehackernews.com/2022/02/microsoft-disables-internet-macros-in.html). Once enabled, it saves a copy of the document as a template in Word's startup folder.

This, in turn, allows the macro to run again when Word loads the template every time it starts without the need for reopening the attachment. The macro then builds a list of 96 hostnames (e.g., regiontoday[.]com) and then tries each of them in sequence by sending an HTTP request containing system metadata.

"The macro checks each server response for the marker @--@," Check Point said. "If the response begins with that marker, the macro treats the remaining content as instructions for the next stage. It expects VBA code and the names of the objects to use when running it. This lets the operator choose what code to deliver after receiving the host information."

This approach is similar to the Word templates used by TAG-110 2025 in a 2025 phishing campaign targeting Tajikistan, with the key difference being that the macro searches for the "%%%%" marker at the start of the command-and-control (C2) response instead of "@--@."

Legitimate utilities like Plink and [Cloudflared](https://thehackernews.com/2023/08/hackers-abusing-cloudflare-tunnels-for.html) are employed to establish stealthy communication channels, execute commands remotely, and move laterally within compromised networks. Also put to use are the following tools -

* [Omnispray Scanner](https://github.com/0xZDH/Omnispray), an open-source Python framework for username enumeration and password spraying across authentication services, including Microsoft 365 and Outlook Web App (OWA), potentially granting the attacker unauthorized access to mailbox data.
* EWS Mailbox Downloader, a post-compromise utility that uses Microsoft Exchange Web Services (EWS) to connect to a mail server with stolen credentials, download users' mailboxes in bulk from Inbox, Sent, Trash, Junk, and Drafts folders, and save each message to disk for offline collection.

"Caspian Raven took steps to obscure the source of its activity, routing connections through up to three distinct virtual private server (VPS) IP addresses before reaching a target network," Check Point said. "Some connections originated from Starlink IP ranges geolocated to Bulgaria. Starlink traffic from neighboring countries can also exit through Bulgarian IP addresses, leaving the operator's physical location uncertain."

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhBMXVjOgic38Lf5oBjVLq0FYCOT-xqGLjkun2jgUVwTGrb_ztpU2yKXSAAsSm_fjn5L7t9X7vziFKA5yAY-4_hSDoX1jdwIMwOotydhNVadvBVxaFg3EsUwqIBDr1hyphenhyphenVjpelQn2Duds47BPeUZGjxY2w5PicDnIi11ykVL2JrRW0bw5t_QwodewNa65cYs/s1700-nu-rw-lo-l85-e365/starlink.png)

Confirmed data exfiltration was detected in two cases in Kazakhstan, although the specific nature of the information obtained remains unknown. In Uzbekistan, the threat actor managed to infect three machines within a sin...