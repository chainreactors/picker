---
title: Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses
url: https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html
source: The Hacker News
date: 2026-12-15
fetch_date: 2026-12-16T13:05:47.508747
---

# Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses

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

# [Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses](https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html)

**Ravie Lakshmanan**Dec 15, 2026Vulnerability / Privacy

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiN4tkekO8jaS3jwHrsY-hNnexOc4ue0Ow8k5Na_smjVcf4yDMwdirS_EDFfX-MxwKIQDB_MmFWM7_dK-RuA4djeLOe7KWHkI2I-f8fDz70cLxwdPM0soO4t1f_RXJYdAJtzaifq186n9wJFlfGimey1BRttpNWlVAu1tcXRgzpG5Xmx8jAJdtMgaMMZiCT/s1700-nu-rw-lo-l85-e365/apple-ips.jpg)

Apple has reintroduced the [iCloud Private Relay IP address leak bug](https://thehackernews.com/2026/08/webkit-proxy-bypasses-can-expose-real.html) with the latest release of iOS.

The iPhone maker, on Monday, [shipped iOS 27.3](https://www.apple.com/newsroom/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/) with [numerous security fixes](https://support.apple.com/en-us/150141), along with an improved Siri AI, a revamped Health app, and new features to Safari, including an Adaptive Dark Mode and a new [Global Privacy Control option](https://support.apple.com/en-us/149195) that allows the browser to ask websites users visit not to sell or share their personal information.

Unfortunately, the update has also brought back a bug that Apple addressed with the release of iOS 26.6.1 and macOS 26.6.2 earlier this August, and remained so until iOS 27.2.1.

Security researchers Talal Haj Bakry and Tommy Mysk have [described](https://x.com/mysk_co/status/2132572645149270119) the situation as a "regression" that causes iCloud Private Relay to leak a device's real IP address through WebTransport.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

iCloud Private Relay is designed to limit IP address-based tracking on Apple devices. Bundled as part of the iCloud+ subscription, the feature makes use of two separate relays so that no single party, including Apple, can link a user's IP address to a website they visit.

In August, the researchers [flagged](https://thehackernews.com/2026/08/webkit-proxy-bypasses-can-expose-real.html) three different ways through which a user's real IP address is leaked even when iCloud Private Relay was enabled: DNS prefetching, WebAuthn Related Origin Requests, and [WebTransport](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport).

The WebKit information disclosure issue, assigned the CVE identifier CVE-2026-65352 (CVSS score: 4.3), was subsequently addressed by Cupertino with improved state management.

"A website may be able to determine a user's IP address with Private Relay turned on," Apple [said](https://support.apple.com/en-us/148282) in an update to its release notes for iOS 26.6.1 and iPadOS 26.6.1 on September 14, 2026.

The security researchers, in an X post [published](https://x.com/mysk_co/status/2132572645149270119) following the official release of iOS 27.3, noted major changes to WebTransport in WebKit, as part of which Apple appears to have revived the bug.

"Prior to these changes, WebTransport bypassed proxy configurations entirely and leaked the device's real IP address in iOS Tor browsers and Psylo," the researchers said.

"In iOS 27.3, WebTransport now respects the proxy configuration and will only establish a connection if a compatible HTTP/3 proxy server is available. Otherwise, the connection fails rather than bypassing the proxy."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

Haj Bakry and Mysk have theorized that some of the commits that were made to address the original Private Relay leaks may not have been incorporated into the code branch that introduced these WebTransport proxy changes.

The Hacker News has contacted Apple for comment, and we will update the story if we hear back. Until an official patch is released, the primary mitigation to counter the IP address leak is to enable [Lockdown Mode](https://support.apple.com/en-us/105120), which disables WebTransport entirely, thereby rendering the attack ineffective.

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

[Apple](https://thehackernews.com/search/label/Apple), [browser security](https://thehackernews.com/search/label/browser%20security), [iOS](https://thehackernews.com/search/label/iOS), [mobile security](https://thehackernews.com/search/label/mobile%20security), [Privacy](https://thehackernews.com/search/label/Privacy), [Vulnerability](https://thehackernews.com/search/label/Vulnerability)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over 3,200 Servers](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html)

[![The Hacker News](data:image/svg+xml;base64...)

GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories](https://thehackernews.com/2026/12/github-confirms-...