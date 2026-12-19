---
title: New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks
url: https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html
source: The Hacker News
date: 2026-12-18
fetch_date: 2026-12-19T07:12:55.397328
---

# New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks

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

# [New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix Attacks](https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html)

**Ravie Lakshmanan**Dec 18, 2026Malware / Cyber Attacks

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgP4onPvPKbVn75Lyv9xAyoRqoyUyKE6xdLH4Lx0iK6JUzKbQPzZ78oueCtxMJ2yvlyy842D908kIuE0rPmD2SLaE4DLKkDtTWvNLGVSG9Z_zhkX5teQq100RGlgnRjejw8CHCTu77ja7PLtURU3ITWdV8_GxLNxsngiyY4NwxPOkm8F5IaO4c0Ijms2-9e/s1700-nu-rw-lo-l85-e365/click.jpg)

[ClickFix](https://thehackernews.com/2026/11/romulus-clickfix-attacks-deliver-rat.html) social engineering lures served on compromised WordPress sites and delivered via the [KongTuke](https://thehackernews.com/2026/06/new-mistic-backdoor-linked-to-kongtuke.html) traffic distribution system ([TDS](https://thehackernews.com/2025/06/wordpress-sites-turned-weapon-how.html)) are being used to deploy a new Rust-based backdoor called **SUOMIRAT**.

"SUOMIRAT is delivered as a malicious loader DLL that decrypts, decompresses, and manually maps an embedded Rust agent into memory," Elastic Security Labs researchers Daniel Stepanic and Jia Yu Chan [wrote](https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke) in a technical report shared with The Hacker News.

"Observed samples abuse a legitimately signed Embarcadero binary as the host executable that runs the loader DLL."

The activity is being tracked by Elastic under the moniker **REF1732**, describing the malware as an evolution of a DLL artifact that Palo Alto Networks Unit 42 first [documented](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-08-12-ClickFix-Campaign-Abuses-Mozilla-Firefox-Binary.txt) in August 2026 as being distributed using ClickFix attacks and launched via DLL sideloading ("mozglue.dll") using legitimate signed Mozilla Firefox binaries ("plugin-container.exe").

The malware is designed to facilitate browser profile manipulation and command-and-control (C2) agent communication, as well as install a watchdog component that spawns and manages child processes, while configuring them to spoof their parent process.

Notably, it creates [mutexes](https://www.baeldung.com/cs/what-is-mutex) called "suomi\_com\_guard\_" and "suomi\_wd\_guard\_" prefixed to the computer name to ensure that only one instance of the malware is running at any given point in time.

SUOMIRAT improves upon its predecessor by incorporating new capabilities, such as a worming module, a persistence management framework, and a Node.js monitoring component. The latest attacks also abuse a legitimately signed Embarcadero binary to sideload the rogue DLL.

What's more, the surveillance component appears to monitor running processes for implants related to [NodeSnake and Interlock RAT](https://thehackernews.com/2026/07/threatsday-cloud-bucket-hijacking.html#ransomware-tooling-overlap), both of which are malware families associated with an extortion threat actor tracked by IBM X-Force as [Hive0163](https://thehackernews.com/2026/03/hive0163-uses-ai-assisted-slopoly.html). It's worth noting that both NodeSnake and Interlock RAT have been delivered via ClickFix lures, with the hacking crew known to rely on [SocGholish](https://thehackernews.com/2026/06/operation-endgame-disrupts-socgholish.html) and KongTuke for initial access.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"Our research into SUOMIRAT illustrates how quickly a previously undocumented malware can evolve in a short period of time," Stepanic, principal security research engineer at Elastic, said in a statement shared with The Hacker News.

"Within several months of its first appearance in ClickFix campaigns, the family branched out developing new features that include a persistence management framework, worming capability, and their own Node.js monitoring tied to NodeSnake / Interlock RAT. These additions suggest continued development around specific operational requirements."

The attack chain begins with KongTuke delivering ClickFix lures through compromised WordPress sites. KongTuke is the name given to a TDS that has pivoted from fake browser updates to ClickFix lures on infected websites. The kit is designed to fingerprint each visitor before loading the ClickFix element.

According to [research](https://kbourdakos.gr/articles/supply-chain-clickfix-rotating-c2-wordpress-backdoor.html) published by KKAA Solutions in October 2026, the WordPress sites are compromised by means of a supply chain attack, where the threat actors alter JavaScript files served by a trusted widget provider to inject malware that serves the ClickFix lure and checks if the visitor is currently logged in as a WordPress administrator.

If so, it abuses that elevated access to install a malicious plugin ("wmedia-optimizer") that can inject arbitrary JavaScript code into every visitor's browser, set up persistence by copying itself to the must-use plugin directory, and hide its presence from the site owner.

The end goal of the attack is to compromise WordPress sites and install malware that contacts an external server to fetch KongTuke JavaScript from a Base64-encoded URL that can show a ClickFix overlay, conduct credential theft, and other malicious activity.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiYOeMdllDBnu2ceQcFa7CJ5eEStMLAw6btjCVDV1yWcAYFf79SHPIK2rKI3DJoXT7gc3yIw1HA40iLpHNfITVVZ4DU0muWabmxvQk_K3t_-zx7-AIYk6ordxH4oRJwQJvcN3j5EO8RdMyAVBlm0heaPQR_Ax_AksU-fdqoI06lzPM8b4m9LAexL2r9O-3r/s1700-nu-rw-lo-l85-e365/worm.png)

"Depending on the implant, the browser either loads JavaScript directly from an external delivery host or retrieves it through a first-party path such as [/asset-cache/fjs](https://ohey.ca/research/kongtuke-canada-dry-clickfix/)," Elastic said. "In the latter case, the compromised website proxies requests to the adversary'...