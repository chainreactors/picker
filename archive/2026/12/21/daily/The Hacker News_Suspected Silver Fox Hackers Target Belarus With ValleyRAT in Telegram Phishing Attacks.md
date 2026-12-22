---
title: Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks
url: https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html
source: The Hacker News
date: 2026-12-21
fetch_date: 2026-12-22T08:10:17.755861
---

# Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks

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

# [Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing Attacks](https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html)

**Ravie Lakshmanan**Dec 21, 2026Malware / Cyber Espionage

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi1bqJZ-7-FIb9gACgdCcFe3bmr7vyI1WWu9IJzrTQ19PsDBJX_jQLuh0nSm9xbLbh7hrwjLkwUFh4mWckQAudlhpq8jvwttj9AsJDQ-DFerNvVVhP0WJkreMGszlPmun92GKRZhiyu4CYY1yIjEDwzerJurVP7wrsrjyvZqdYfw35wu_F_94WfsEXjBHgB/s1700-nu-rw-lo-l85-e365/trle.jpg)

A threat actor known for primarily attacking Asian countries and Russia has been observed targeting Belarus, suggesting a possible expansion of the group's victimology footprint.

The activity, [observed](https://securelist.com/tr/valleyrat-targets-belarus/122281/) by Russian security vendor Kaspersky in October 2026, involves the deployment of ValleyRAT (aka Winos 4.0), a remote access trojan (RAT) with broader information gathering capabilities. The activity has been attributed to a Chinese hacking group called **[Silver Fox](https://thehackernews.com/2025/09/silver-fox-exploits-microsoft-signed.html)** with medium confidence.

While [attacks](https://thehackernews.com/2026/03/silver-fox-expands-asia-cyber-campaign.html) mounted by the [group](https://thehackernews.com/2026/05/silver-fox-deploys-abcdoor-malware-via.html) have [leveraged](https://thehackernews.com/2026/07/silverfox-targets-japanese-manufacturer.html) tax-themed phishing emails and bogus websites offering malware-laced installers for popular software as initial access vectors, recent attacks have indicated that the threat actor is capable of switching up its tactics to trick users into installing the malware.

In August 2026, Kaspersky [said](https://securelist.com/valleyrat-backdoor-adware/121175/) it observed ValleyRAT being distributed under the guise of an installer for a modified version of QN Wallpaper, a signed Chinese adware application. Specifically, the installer binary employs the "QnWallpaper.exe" binary to sideload a rogue DLL ("libcef.dll") and ultimately launch ValleyRAT.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The latest attack is something of a departure from these approaches in that it begins with a phishing message on Telegram, which contains a ZIP archive with a malicious Windows shortcut (LNK) file. Once launched, the LNK file runs an obfuscated PowerShell command to trigger a multi-stage sequence that ends with the deployment of ValleyRAT.

It's worth noting that Silver Fox has been previously observed approaching victims through Telegram, WeChat, QQ, and WhatsApp to deliver malicious payloads.

The ZIP file uses a purchase order lure to get the victim to unpack the archive. The PowerShell command, for its part, downloads another ZIP archive ("Yonhu-55.zip") from an external server ("82.23.246[.]75"), extracts its contents, and runs two executables -

* **chgport.exe**, a legitimate component of Tonghuashun software that's used to sideload "LoggerCollector.dll"
* **LoggerCollector.dll**, which loads shellcode from "BBC.bin" (or "PW.bin" in some cases) and runs it in memory
* **BBC.bin**, which contains encrypted shellcode that downloads ValleyRAT ("myABC.dll") from "137.220.155[.]23" and executes it
* **vmtoolsd.exe**, a legitimate binary associated with VMware Tools that's used to sideload "gmodule-2.0.dll"
* **gmodule-2.0.dll**, which sets up persistence for "LoggerCollector.dll" by modifying the Registry's autorun keys to add "chgport.exe" so that it runs automatically after every reboot or user sign-in

"MyABC.dll" is an Online module that's responsible for loading the core component of ValleyRAT, called Login ("myDCB.dll"), from the remote server. The malware is equipped to collect sensitive data, run commands, retrieve additional modules, take screenshots, and delete Telegram, QQ, and browser data.

The malware contains no functions designed to target or collect data from region-specific applications, indicating that the operators are using it as is without any modifications or adapting it to specific regions.

The use of Telegram as a malware distribution vector is likely no coincidence, as the messaging app is the most commonly used communication platform on Android in Belarus, according to [Similarweb](https://www.similarweb.com/top-apps/google/belarus/communication/top-free/). In October 2026, Belarusian news outlet Nasha Niva [reported](https://nashaniva.com/en/407471) that more than three million people in the county use the platform monthly.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

"Interestingly, we found a similar infection chain on victim hosts in China, though we saw no Telegram phishing in those cases," Kaspersky said. "This suggests the same multi-stage loading scheme may be used across regions and with different initial access vectors."

The disclosure comes as Palo Alto Networks Unit 42 said it detected a "multi-host intrusion" using ISO disk images delivered via web messaging between December 8 and 9, 2026, to likely deliver ValleyRAT.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgT1EBo0KkU0js_dn5oLe_IVs35N2YsoRkXD6TUUGIuo3ZjzgGdxJsfISpnNFuU9vKL8ubt3yF-bxytpnu56ycMeWa-wk75zyUIxeZrkMAPNW5eG59UUw3vNp1d-E2IUUkMUymImH18831uDw3o5T3fYvi4EhBuLc5YcgwDogn4_b4HL7y-aXS3Njs7uxyL/s1700-nu-rw-lo-l85-e365/iso.png)

"Each ISO pairs a renamed, legitimately signed profiling executable with an unsigned or tampered VSPMsg.dll," Unit 42 researchers Sophie Castro and Gabriel Sestieri [said](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-15-Side-loading-activity-for-blockchain-staged-loader.txt). "These December 2026 builds add Polygon smart-contract staging, Salsa20 decryption, and DoH [DNS-over-HTTPS] rotation."

"Both C2 IP addresses and the persistence pattern match public ValleyRAT (Wi...