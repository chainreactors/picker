---
title: IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers
url: https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html
source: The Hacker News
date: 2026-12-09
fetch_date: 2026-12-10T16:07:39.874909
---

# IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers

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

# [IIS2Bleed: Researchers Turn 7.5-Rated Windows Flaw Into Unauthenticated RCE on IIS Servers](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html)

**Swati Khandelwal**Dec 09, 2026Vulnerability / Web Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgfYc46F-e1WEqEtwKRM3OmA2dc31uYPlXOHG_Czmd7zOpVOyw-V2V6AQe0LfPtBEOoyJRH6purzNIsyWlH000HgPsp-aaNcf5NYonLC9WWEbdix_bmj3SLQBiYo8BViGkrPMQhIBV-88GH4Pv9v5qDXxjvQ64RetuDGyG682wJ37oRJZHpFkC0-itEDCg/s1700-nu-rw-lo-l85-e365/iis2bleed.jpg)

A flaw in **HTTP.sys**, the Windows driver that answers web requests for IIS, can leak a server's memory to anyone who can reach it over the network.

Researchers at the security companies HWG Sababa and Equixly demonstrated in a lab that the leak can expose an ASP.NET application's cryptographic keys, allowing an attacker to run commands without logging in.

[Microsoft fixed the flaw](https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html), tracked as **CVE-2026-145705**, in [yesterday's security updates](https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html).

The company rates it 7.5 out of 10, as an information leak, and recorded no known attacks at release. The researchers call the flaw **IIS2Bleed** and rate their full attack chain on IIS 9.8 as critical.

The bug sits in how the driver builds replies when a client asks for several ranges of one file over HTTP/2 or HTTP/3. When one range cannot be served, the team found, the driver drops it but keeps the old count, and the reply gains an extra part read from memory past the end of the file.

On IIS, that memory belongs to the worker process that runs the websites. In the lab tests described in the team's [technical analysis](https://equixly.com/blog/2026/12/08/iis2bleed-cve-2026-145705-how-an-http-sys-crash-became-rce-on-iis/), it cached files such as web.config, the file where an ASP.NET application stores its machineKey, and, in one case, a database password.

The company's advisory says an attacker "could view heap memory from a privileged process running on the server."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

A single request using the bug can also crash the whole server, the researchers found. Any Windows service that serves HTTP/2 or HTTP/3 through the driver can leak memory the same way, not only IIS.

In the lab, the team pulled the machineKey of a DNN content management site and used it to run commands as the site's application pool account across 39 requests in about 1 second. The chain needs no login, but it has conditions: HTTP/2 or HTTP/3 enabled, an 8.3 short name for web.config, the runAllManagedModulesForAllRequests option not turned on, and a machineKey written into the configuration. The researchers describe those as default settings.

The official 7.5 score covers the memory leak alone. For a server that meets the conditions, the team's advice is to "treat it as a critical remote code execution."

The SANS Internet Storm Center, in its [Patch Tuesday analysis](https://isc.sans.edu/diary/Microsoft%2BPatch%2BTuesday%2BDecember%2B2026/33588/), wrote that the flaw "appears to be trivially exploitable to obtain secrets like web.config from IIS" and advised patching it first.

The team reported the flaw to Microsoft on November 21 and reached code execution in its lab on November 25. It says the report was closed as a duplicate, and the advisory credits six researchers with independently discovering the bug, including HWG Sababa's Pietro Foroni.

A machineKey matters because ASP.NET uses it to protect the data a website exchanges with browsers, including login state. An attacker who holds a valid key can forge that data and make the application run code.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiEpuqQOplRHnHPqkf0aGfQ89C4C1JgB9EJ0738M75a5AcAT-4EMHJDKvmgJ3FPy-okmPFPtF-2KhS0FKOLSFv05vWiXALA8JW_dxIPknK7SUkIxdlZlOmnHQ0c4RZY-8rOLSHrYP-PdIuX2X7MF1-4WlCfk2mOGi6thQWov9NKJ_-cx67nlRa8iIwVe48/s1700-nu-rw-lo-l85-e365/iis2bleed.gif)

In February 2025, Microsoft documented [earlier attacks](https://thehackernews.com/2025/02/microsoft-identifies-3000-publicly.html) in which an attacker used a publicly posted key to deliver the Godzilla post-exploitation tool, and said it had found more than 3,000 keys exposed in public code. Those attacks are not connected to this flaw. What is new is a demonstrated way to take a key that was never made public.

### Affected Versions and Updates

The company's [security advisory](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705) lists the affected versions and their fixed builds, all patched in updates released yesterday. An installation below the fixed build for its version is affected.

The Windows 11 24H2 package applies to Enterprise and Education editions. Windows Server 2016 and older releases are not on the list, but that does not mean they are safe. The researchers say every build they examined had the bug, and that versions missing from their table were not examined rather than cleared.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

For administrators, the order of work is:

1. Install yesterday's update for your Windows version, and restart where required.
2. If you cannot patch yet, turn off HTTP/2 and HTTP/3 in HTTP.sys, reboot, and confirm clients fall back to HTTP/1.1. "Only turning off HTTP/2 and HTTP/3 stops the over-read and the crash," the researchers say. Blocking the ~ character in URLs or removing 8.3 short names closes only the web.config route, and turning off HTTP/2 breaks features that need it, such as gRPC, as the [protocol documentation](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/protocols) notes.
3. If the server was exposed before it was patched, rotate the machineKey and any passwords stored in web...