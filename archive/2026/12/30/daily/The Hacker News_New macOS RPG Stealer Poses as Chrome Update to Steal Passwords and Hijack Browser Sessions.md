---
title: New macOS RPG Stealer Poses as Chrome Update to Steal Passwords and Hijack Browser Sessions
url: https://thehackernews.com/2026/12/new-macos-rpg-stealer-poses-as-chrome.html
source: The Hacker News
date: 2026-12-30
fetch_date: 2026-12-31T08:50:18.984622
---

# New macOS RPG Stealer Poses as Chrome Update to Steal Passwords and Hijack Browser Sessions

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

# [New macOS RPG Stealer Poses as Chrome Update to Steal Passwords and Hijack Browser Sessions](https://thehackernews.com/2026/12/new-macos-rpg-stealer-poses-as-chrome.html)

**Ravie Lakshmanan**Dec 30, 2026Malware / Windows Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjgIMvNFeFYpTESKFed9mq736kzf_AsSvjVlPg3SkWI_fzVcGjirEIrABDmHguQ1pfiKnW2RN_ZhXB8QfHkMmbghZ0GIzYEFYfIka3pfAIhIG5e8hnRAXpUbZxfo_Nu2XDFEYYJwDZrU3no1HUwGroklmJnlMcd7l_8sBbPHXFBvqIWnjfwyTLSbeSuk2sT/s1700-nu-rw-lo-l85-e365/chrome-macos.jpg)

Cybersecurity researchers have disclosed a new macOS information stealer named **RPG Stealer** that masquerades as a Google Chrome updater and can harvest a wide range of data from compromised Macs.

According to [Jamf Threat Labs](https://www.jamf.com/blog/rpg-stealer-signed-macos-stealer/), the malware can steal browser passwords, cryptocurrency wallet data, and credentials for artificial intelligence (AI) coding tools, including Claude Code, Codex, and GitHub Copilot.

RPG Stealer is delivered as part of a two-stage chain. The first is a loader that carries a valid Apple Developer ID signature of "DRASA STUDIO LTD (HFB2HC2T4J)." The loader installs a macOS [LaunchAgent](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html), which mimics an Apple service to fly under the radar.

The second part of the attack is an Objective-C agent that enables broad data theft and remote access, including via hidden browser sessions (HVNC).

Apple has since revoked the developer ID following responsible disclosure. According to the Apple device management company, the certificate became valid on December 7, 2026, 11 days before the loader was first submitted to the VirusTotal platform.

The starting point of the attack chain is a [ClickFix](https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html) lure that users are tricked into running on their Mac Terminal app, in this case, a curl command that retrieves the loader from "196.251.107[.]17:8443."

"The loader is fetched with a ClickFix-style curl command from the same server that hosts the command-and-control (C2) API and the operator panel," security researcher Thijs Xhaflaire said.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The loader functions akin to a [dropper](https://learn.microsoft.com/en-us/defender-xdr/criteria#:~:text=Dropper%3A%20A%20type%20of%20malware%20that%20installs%20other%20malware%20files%20onto%20your%20device.%20Unlike%20a%20downloader%2C%20a%20dropper%20doesn%27t%20need%20to%20connect%20to%20the%20internet%20to%20drop%20malicious%20files.%20The%20dropped%20files%20are%20typically%20embedded%20in%20the%20dropper%20itself.%20https://thehackernews.com/2026/10/apple-plans-tighter-macos-full-disk.html) in that it contains the final payload in encrypted form within itself, as opposed to downloading it from an external server. The loader then decrypts the module and unpacks two apps -

* Chrome.Updater.app, the agent
* System Services.app, the watchdog that ensures the malware is running

The loader then installs a LaunchAgent with the name "com.apple.systemservices.launcher," which runs the watchdog component that, in turn, restarts the agent process is not found among the list of running processes. The agent is a 2 MB universal Mach-O binary that's responsible for the data theft and remote access functionality.

"macOS does not let an app grant itself Full Disk Access (FDA), so the agent relies on social engineering, gated in code to macOS 27 and later," Jamf said. "It opens its own window with the Chrome icon, titled 'Google Chrome needs a security update,' which claims Chrome Updater needs Full Disk Access to finish the update."

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg6v4ncO0DvguJLNSfzxuMWHjB-Jpi7zPJ5X8tJz-mCF_f6_4O2VKEVKGVtw5xA2m1DM4QFTLO0DmGjUWzJgP-NFzh_2ihNG8Yi5ngj1lwnJ7f5DTtir3AYvXD7NqjsSr_G5jBR2ipZL4DA7M20A-ZghMcbtsXRf9_eNOmCVBmKNNUQGt83uX3anaXq4GwT/s1700-nu-rw-lo-l85-e365/chrome.jpg)

Once access is granted, RPG Stealer targets the following apps and data -

* Cookies and passwords from Chromium-based web browsers and Mozilla Firefox
* login.keychain-db, which is the macOS user login Keychain database, and then runs the "security dump-keychain -d" command to dump the contents of the Keychain after acquiring the system login password
* Cryptocurrency wallet browser extensions for MetaMask, Phantom and Coinbase Wallet, and desktop wallets such as Exodus, Ledger Live, Trezor Suite, and Electrum
* Password managers like 1Password, Bitwarden, and KeePassXC
* Messaging apps like Telegram, Signal, WhatsApp, Discord, Slack and iMessage
* Developer secrets like ~/.ssh, ~/.aws, Microsoft Azure, Google Cloud, Docker and Kubernetes configurations, .env files, shell history, and credentials for Claude Code, Codex, Gemini, Cursor and GitHub Copilot
* Apple Notes
* Apple Safari data
* Two-factor authentication (2FA) backup-code files
* Files stored in Desktop, Documents and Downloads (limited by size)

RPG Stealer is no different from other macOS-focused stealers in that it displays fake prompts to trick users into entering their login password and wallet recovery phrases for Ledger and Trezor. Interestingly, it also features a third prompt that coincides with the user's launch of Google Chrome and then displays the message "Google Chrome needs to be updated," along with an option to provide the Mac password to apply the purported update.

The malware's features go beyond data collection by polling a command-and-control (C2) server that allows the operator to run commands, open an interactive shell, browse and transfer files (up to 256 MB per download), route traffic through a SOCKS5 proxy, start a keylogger, and even update or uninstall the agent. One of the noteworthy tasks supported by the stealer is HV...