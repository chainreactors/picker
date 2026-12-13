---
title: Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory
url: https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html
source: The Hacker News
date: 2026-12-12
fetch_date: 2026-12-13T15:11:03.001840
---

# Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory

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

# [Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)

**Swati Khandelwal**Dec 12, 2026Malware / Cyber Espionage

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjPT7k8yS5OMgvCluVBPZJyngig97R_Z7IQBp7TV4i8pq1LoHTn9Sst6xjhFaZ8lqbCwiy8Ah3qoGB6RgSa-x1-clzr2LQXrRvuyBncnhVIGZ0d7aS0-oGKa3IVGI2zo4astoLdbOk1Zx7yaiwvm0gNmrZ7zG_ufNNT1HyhwNvRzAKBI29Y8UBOmruDiJA/s1700-nu-rw-lo-l85-e365/windows-csharp.jpg)

Attackers suspected of belonging to Russia's Turla espionage group are using a Windows backdoor called **ShadowWraith** that compiles and runs C# source code sent by its operators in memory on an infected machine, Microsoft said yesterday.

Because the code arrives from the operators, the backdoor's behavior is set after infection rather than being fixed in the file.

The company's threat intelligence team tracks the operators as **Storm-2453**, a cluster it "assesses with moderate confidence is a sub-cluster of Secret Blizzard," its name for the group other researchers call Turla.

The operators can send a block of code to run once, or have the backdoor compile it into a module that stays in memory for reuse. Other commands change a module's polling interval, add or remove command-server settings, stop execution, or remove the implant and its traces from the machine.

Storm-2453 mainly targets networks in Asia and the Middle East, and both it and a second Secret Blizzard sub-cluster actively target networks in Ukraine, where much of the group's current activity is concentrated, according to the company.

The analysis does not say when the backdoor was first observed, how it reaches a machine, or how many organizations were affected.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The company's [technical analysis](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/) focuses on a single sample: a 64-bit .NET executable. The team says the backdoor stands out from other .NET malware for the effort put into protecting its communication channel and for that choice between running code once and keeping it as a module.

When it runs, the backdoor reads an XML configuration from a set file path or uses an encrypted copy built into the program. The team had seen only the built-in copy in use when it wrote the analysis, and it assesses that an operator could load the file later in an attack or during initial access.

A configuration can hold several command servers. Each outgoing message is encrypted with a fresh 32-byte AES key, wrapped with an RSA public key from the configuration, and the hash of the encrypted message is signed so the server can verify it came from the implant. The result then passes through a second, configurable obfuscation layer, an XOR scheme in the samples analyzed, and goes to the server in a POST request.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj4Q8cUnAMzhnJulNRuPv5UgskccqyXeMTEXE7LaN1E1OrswmbpxMpA3sAb3QwFB-Egsxcbgs8cvXooUmcIlw6Jz89qps7xZzQ2zciPvKnRR_RxkkIpwLnBiP5xtYrKxbpT36KPsoqprlgrW14W1Scx0mWqc90Zdf6uLJanxR4hMKvcXOAb956NQD3YJ7Q/s1700-nu-rw-lo-l85-e365/layers.png)

Secret Blizzard is the group whose Snake malware operations the U.S. Cybersecurity and Infrastructure Security Agency attributed to a unit within Russia's FSB's Center 16 on May 9, 2023, at the time of the [Snake disruption](https://thehackernews.com/2023/05/us-government-neutralizes-russias-most.html).

Microsoft says its main targets are foreign ministries, embassies, government offices, defense departments and defense companies, and that it collects documents, PDFs and email.

The Storm label is the company's temporary name for a cluster of activity it has not yet tied with high confidence to a known actor. The second sub-cluster is what the company calls its Kazuar sub-cluster.

Kazuar is the backdoor that the company detailed in its [Kazuar analysis](https://thehackernews.com/2026/05/turla-turns-kazuar-backdoor-into.html) on May 14 as the basis for rebuilding into a modular botnet, and the sub-cluster mainly targets networks in Europe, Asia and South America.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjYWgOkujfKmgGWt7l5EWC0FHUJgou_rXljWKyA9sobuNfuPh2EUHS2sfQMhUUPgWBkfBFb0KLxBm_daV2MigKnTnuFs-B3cbyl9qqj1AEr3aS6LQHYKbIvgWuDFeLnTqj5WmI7JY4Ypgq9Cjr8i3_Vpyik_U7mMqXSUrZibwwTpuJ-HDhPvmAYnflrTls/s1700-nu-rw-lo-l85-e365/FrostyStash.png)

The same report covers two tools already in public view. **FrostyStash**, used by the Kazuar sub-cluster, is the framework Google Threat Intelligence Group calls **STOCKSTAY**, Microsoft says. Google made it public on June 25 in an [earlier disclosure](https://thehackernews.com/2026/06/google-details-turlas-new-stockstay.html).

FrostyStash splits its work across three programs: a network component that maintains a WebSocket connection to the command server, a system component that runs tasks such as file collection, screenshot capture, and command execution, and a bridge that passes work between them via a local SQLite database. Google's researchers traced suspected development of STOCKSTAY back to December 2022.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

**FrostyMorph**, the obfuscation library that protects both FrostyStash and Kazuar, is what the same researchers call **K1MORPHER**. It hides strings and other constants and builds the key to decode them from a GUID stored in the .NET assembly's metadata.

The company published a deobfuscator for it yesterday in its [deobfuscator repository](https://github.com/microsoft/MIRAGE/tree/main/projects/FrostyMorph/FrostyMorphDeobfuscator) on GitHub. The tool requires the .NET 10 SDK and a configuration file that specifies the...