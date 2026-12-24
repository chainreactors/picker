---
title: Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets
url: https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html
source: The Hacker News
date: 2026-12-23
fetch_date: 2026-12-24T08:05:44.611152
---

# Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets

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

# [Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets](https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html)

**Ravie Lakshmanan**Dec 23, 2026Web Security / Cybercrime

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhtjMgB804LMD9LuSIROkCFxhZGRnpEpfcoT_hcxV4OxoHV3TS3-VT3tzOBpNFTLuXN3Ae9eSnoBsf9FZinijGidlQIr7SvsdO8gGtXW2dZy-Id5pLRfzvODnt-jiRjFMuusfPQUR4fG_ey_H2jdGA2U3ueYpZWqbEhy6J79QMXSsFzTpsvRpJ4c5HcsCpr/s1700-nu-rw-lo-l85-e365/news-iphone.jpg)

A [cluster of nine news sites](https://www.iverify.com/blog/ios-exploit-kits-global-news-sites) in the U.A.E., Turkey, Argentina, Venezuela, Nigeria, and Georgia has been observed serving the Coruna and DarkSword exploit chains.

This includes the website of Khaleej Times ("khaleejtimes[.]com"), one of the Gulf's largest English-language newspapers and digital news outlets.

"Add the ten media brands reached by November's Optimizely supply-chain attack, including CNN and the BBC, some of the most visited news sites in the world, and that's at least 19 news outlets across nine countries," Austin Larsen, head of threat intelligence at iVerify, [said](https://austinlarsen.me/blog/ios-exploit-kits-news-sites/).

The most persistent case involved khaleejtimes[.]com, wherein all 37 JavaScript files loaded from its content delivery network (CDN) carried a hidden iframe element to an iOS exploit kit router from November 28 until December 10, 2026. The other eight news sites were first observed delivering the kit between December 2 and 7, 2026.

As of December 12, 2026, the injected code is said to have been removed from every affected site. The exploit kit server continues to remain online as of December 22, 2026, so the operators could reuse it elsewhere, iVerify said.

The activity follows the same modus operandi as that of the Optimizely attack, with the threat actor relying on the same framework through a different provider's CDN to serve a tampered copy of the JavaScript. The final payload delivered by the attack chain is designed to steal messages, keychain passwords, and cryptocurrency wallets.

Every infection sequence observed to date targets iOS 18.7.2 or earlier, while those on iOS 26 and later are served nothing. Some aspects of the campaign were first flagged by [security researcher Scott Helme](https://x.com/Scott_Helme/status/2131092608071958638) of Report URI earlier this month.

According to the mobile security vendor, the activity has also targeted the homepage of sabis[.]net, an international school network, suggesting growing use of the iOS exploit kit among criminal groups to target iPhone users who are still on an older version of iOS.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"A router used in the Optimizely attack served a build of the same obfuscated loader seen on the channel behind Khaleej Times and SABIS," iVerify said. "That loader is widespread across Chinese-language scam sites, so we assess with moderate confidence that both campaigns draw on the same toolset."

The injections on both Khaleej Times and SABIS have been found to serve a nine-language "open in Safari" full-page dialog when the websites are visited from Google Chrome on iPhone, along with the message "This page works best in Safari."

The prompt to switch from Chrome to Safari is noteworthy, as even though both Chrome and Safari on iOS are based on WebKit, the complete exploit chain appears to work reliably only in the latter.

"Chrome on iOS uses WebKit, so the first stage can still start there," Larsen told The Hacker News. "The problem for the attackers comes at the next step: escaping the browser's sandbox."

"The operators say so themselves. A comment in a loader from the same kit framework says the exploit starts in Chrome and in-app browsers such as Facebook and Instagram, but the sandbox escape does not land. They logged 96 successful hits over two days, all from Safari. Those are the operators' own numbers and we have not verified them independently."

Once the target opens the site on Safari, a hidden one-pixel iframe that's positioned off-screen with zero opacity and no referrer pointing to the kit's router, which then decides the exploit kit to be served based on the browser's iOS version -

* iOS 13.0 to 17.2.1 - Coruna (Only decoy page observed, no exploit retrieved)
* iOS 18.4.0 to 18.6.2, 18.7.0 to 18.7.2, and 18.1.1 - DarkSword
* iOS 26 and later - Do nothing
* Other iOS versions - Do nothing

"A helper script, beacon-shim.js, hooks the browser's network functions so that the reporting hosts built into the original chains are redirected to the operator's own server," iVerify said. "In other words, the operators did not rebuild DarkSword and Coruna."

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiUQ9gol5iJFPiN3v-VDCWDaSkrm96jNo0XPADg6yprYOYa0tlyuu5C3R2JZo4FjEFjL989eTexN8W5q6kTmcaxqd69EbPyf3UgTSIEwlfUTPARzEHFPrKbK5YBe0X4UzrVvverCgd-19c_15wAIVnNPNj8L8wfoPdyX3Mfqmcpx3Tb_Epl2Ujs2MjiQZq2/s1700-nu-rw-lo-l85-e365/safari.jpg)

Evidence points to the attackers also using malicious ads as a vector to direct victims to pages. The DarkSword attack path is used to deliver a JavaScript stealer that targets the following apps and services -

* iCloud Keychain and [keybags](https://support.apple.com/en-us/guide/security/sec6483d5760/web)
* Messages from SMS, iMessage, WhatsApp, and Telegram
* Apple Mail
* Apple Notes
* Contacts
* Call history
* Location history
* Safari cookies and browser history
* Saved Wi-Fi passwords and known networks
* iCloud Drive files
* Hidden photos in the Photos app
* Cryptocurrency wallets, such as OKX, Bitget, Solflare, Cake, Stack, and Bitbill

The activity has been attributed with moderate confidence to a financially motivated, primarily Chinese-speaking ecosystem in which several affiliates share one kit.

"News outlets are an idea...