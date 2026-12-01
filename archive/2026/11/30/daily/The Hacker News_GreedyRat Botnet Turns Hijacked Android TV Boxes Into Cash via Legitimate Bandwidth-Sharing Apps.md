---
title: GreedyRat Botnet Turns Hijacked Android TV Boxes Into Cash via Legitimate Bandwidth-Sharing Apps
url: https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html
source: The Hacker News
date: 2026-11-30
fetch_date: 2026-12-01T18:17:06.825691
---

# GreedyRat Botnet Turns Hijacked Android TV Boxes Into Cash via Legitimate Bandwidth-Sharing Apps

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

# [GreedyRat Botnet Turns Hijacked Android TV Boxes Into Cash via Legitimate Bandwidth-Sharing Apps](https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html)

**Swati Khandelwal**Nov 30, 2026Malware / Cybercrime

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhuA97ApO38qgDS4eWumWTXoYFsY00GsioSdgwVmSmO9FIFfkbp1ttRVeUq18cogESoje8nK7WwlsRUS2aSNXxq8joaDOpeFObaN3YlZBm86aafqN5gPrylT_11tx08mjpVSaOLNzfv2qCItsqXQ9Ri_V2S6hFU2jxkvSezS1dLIsjxQUMcHm6fQnUR2_A/s1700-nu-rw-lo-l85-e365/android-botnet.jpg)

A botnet called **GreedyRat** has spent years hijacking cheap Android TV boxes and selling their owners' internet bandwidth, **XLab**, the threat research team of Chinese cybersecurity company QiAnXin, said today.

A typical infected box quietly runs 6 to 8 bandwidth-sharing programs from legitimate platforms such as Pawns.app, Honeygain, and Repocket, which pay for traffic routed through home internet connections.

The researchers conservatively put the botnet at more than 100,000 daily active nodes and say they do not have an exact infection count. They estimate the operation earns its operator around 500,000 RMB a month across bandwidth sales, ad clicks, proxy resale, and cloud phone rentals.

The team and partners it did not name took over a core botnet domain, aibigdatausa[.]com, on November 9, temporarily cutting the operator's control. The attackers can push new malware through the boxes' firmware update channel and regain control at any time, it warns.

XLab said in its [technical report](https://blog.xlab.qianxin.com/greedyrat-large-scale-malicious-resource-monetization-through-the-abuse-of-legitimate-commercial-ecosystems/) that the investigation started on July 14, when its telemetry flagged a sample called daemon12138. The team went on to track eight accounts registered on bandwidth-sharing platforms over four months. The earliest known samples date to August 2023, and one control domain has resolved since November 2022, the basis for its estimate of at least four years of activity.

One Pawns.app account alone earned about 1.15 bitcoin, around 560,000 RMB, between January 23 and September 7. The platforms pay about $0.20 per gigabyte of traffic routed through an infected device's connection.

A pool of 100,000 nodes on Pawns.app brought in about $4,500 in July, and three months of Repocket earnings between July and October passed $20,000. Seven wallets the team ties to the group hold about 3 bitcoin, and related accounts have earned more than 2 million RMB in total, most of it withdrawn as bitcoin.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The single biggest count came from one account's own statistics: more than 450,000 active nodes worldwide as of September 28, 97.9% of them on residential IP addresses. The team has collected more than 660,000 device MAC addresses in total, and that core domain alone had been drawing tens of millions of DNS requests.

Brazil leads with 19.4% of the botnet's DNS requests. The United States generates just 4.2% of requests but contributes the most bandwidth and brings in the most money, according to the report.

The hidden earning programs come from 15 different bandwidth-sharing SDKs. Each runs under a system-sounding process name such as systemServer7 and restarts automatically if it is killed.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhbMP_uly1nl19bM9wZsPy_j0SB2rjtFFdObu6XObdN-3gpGeur05RMRyD8mKtWwDx5yXwMap0C0Roz5L5ASng8S1BhxBsaEWo_xH8ASKwgrq2uMTjvZJcmMebn6aReMJY6do4tVd41c7csjEbMznKZ3LJ7VWIUpDlZzMJFQ458ymJBB8QWYKs3TcZGvsI/s1700-nu-rw-lo-l85-e365/ips.jpg)

The malware does more than sell bandwidth. Its control channel supports 24 commands, including launching DDoS attacks, installing and removing apps, and opening Android Debug Bridge access to the device.

Commands reached the researchers' monitoring between August 21 and October 20, then stopped.

The group also rents the hijacked boxes out as cloud phones, remote Android devices a customer controls over the internet. Each instance spoofs its own identity, down to the MAC address, IMEI, and GPS location. The researchers describe it as the industry's first observed cloud phone farm built from masses of real, hijacked devices.

Four of the SDKs, castarsdk, Packetsdk, EarnFM, and Honeygain, have already been targeted by industry action, and detection rates for GreedyRat's own samples remain very low, according to the report.

GreedyRat is the latest in a string of Android TV box operations. The same lab previously documented the [Kimwolf botnet](https://thehackernews.com/2026/01/kimwolf-botnet-infected-over-2-million.html), which grew past 2 million devices, most of them TV boxes turned into residential proxies.

Some boxes are infected before they are ever plugged in. The group runs a storefront at nas-lh[.]com that sells Android boxes with GreedyRat preinstalled, the researchers found, under the slogan "别人的盒子只会花钱，我们的盒子会赚钱", which translates from Chinese as: other people's boxes only spend money, our boxes earn money.

A firmware route has been reported as well. In 2025, a user on XDA Forums found an A95X F3 Air box automatically downloading a firmware update, A95X\_F3\_AIR\_M-9.0.0-202502281521, that contained the same daemon12138 sample, according to the report.

The researchers have not reproduced that process and cannot tell whether the vendor's update server was compromised or the vendor itself runs GreedyRat.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/threat-protection-d)

A box maker has faced that accusation before: in the [Videostrong takedown](https://thehackernews.com/2026/11/google-disrupts-13-million-device.html) in late October, Google said it was highly confident the maker itself had planted a backdoor and sold access to criminals.

### How to Check Your Box

Devices the team saw infected include T95MAX, T9...