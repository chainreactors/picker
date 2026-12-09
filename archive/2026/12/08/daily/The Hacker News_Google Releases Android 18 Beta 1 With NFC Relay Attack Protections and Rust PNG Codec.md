---
title: Google Releases Android 18 Beta 1 With NFC Relay Attack Protections and Rust PNG Codec
url: https://thehackernews.com/2026/12/google-releases-android-18-beta-1-with.html
source: The Hacker News
date: 2026-12-08
fetch_date: 2026-12-09T13:51:21.851871
---

# Google Releases Android 18 Beta 1 With NFC Relay Attack Protections and Rust PNG Codec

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

# [Google Releases Android 18 Beta 1 With NFC Relay Attack Protections and Rust PNG Codec](https://thehackernews.com/2026/12/google-releases-android-18-beta-1-with.html)

**Ravie Lakshmanan**Dec 08, 2026Mobile Security / Social Engineering

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg6TBFctNA0gx_Jl0UVoCPbtTxIP9IjujFLFJpHNa6kjBpt6K2aLmPPA7JI1y8m2D4KkwmrzFezNOKNu0QacTcXLd0qwpLwwu5NwXc6VgvzI_8rQhMbPqNPF5ZtPKixb-wJ8f3eRmLo2tRsAlK7LRSHsKIcQW8_9DVBs0nbVaxSDVa3NFuoZAt-IQPiOWEh/s1700-nu-rw-lo-l85-e365/android-18.png)

Google has previewed the next major iteration of Android, outlining changes for contactless payments and a Rust-based PNG codec in its Skia 2D graphics library.

One of the most significant upgrades coming to [Android 18](https://developer.android.com/about/versions/18/release-notes) is the introduction of protections against [near-field communication (NFC) relay attacks](https://thehackernews.com/2026/08/windrelay-android-malware-turns-victims.html), which are used to collect live card data and transmit it to cybercriminals in real-time.

"To combat widespread NFC relay phishing attacks that abuse Android devices to intercept and replay contactless payment card transactions at Point-of-Sale (PoS) terminals or NFC-enabled ATMs, Android 18 introduces granular permission gating for financial Application Identifiers (AIDs)," Google [said](https://developer.android.com/about/versions/18/features-and-changes#protection-against-nfc-phishing-attacks).

To that end, the tech giant said it plans to separate financial transaction access into two dedicated normal-level permissions, rather than treating all NFC communications uniformly under the general android.permission.NFC permission. The two new permissions are listed below -

* **android.permission.NFC\_PAYMENT\_AID\_CE** for Host Card Emulation (HCE) payment services
* **android.permission.NFC\_PAYMENT\_AID\_READER** for reader-mode applications interacting with external payment cards

"Additionally, NfcAdapter.getAidsForPaymentPermission() allows applications to query the exact list of protected payment AID prefixes enforced by the platform," Google said.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The upcoming Android version also changes the default value of WebSettings.getAllowContentAccess() from true to false for applications targeting Android 18 or higher. The Android API is responsible for checking whether a WebView is allowed to access and load resources from content providers using "content://" URLs.

The change, Google said, is being implemented to safeguard apps using WebView from malicious content attempting to access data using the app's privileges.

"When allowContentAccess is disabled, WebView blocks all attempts to access content:// URIs via loadUrl(), <iframe>, <img>, fetch(), or other web APIs," the company [said](https://developer.android.com/about/versions/18/features-and-changes#disable-content-uris-in-webview-by-default).

Also coming to Android 18 is a Rust PNG implementation in Skia in place of the previous C++ libpng library when decoding and encoding PNGs and PNG-embedded ICO files.

"This drop-in replacement is designed to preserve pixel and feature parity, including NinePatch assets, gainmaps, and HDR metadata, while helping harden apps against memory-corruption vulnerabilities when rendering untrusted image data," Matthew McCullough, vice president of product management for Android Developer, [said](https://developer.android.com/blog/posts/the-first-beta-of-android-18).

### Android Developer Verification Goes Live Next Month

The release of Android 18 Beta 1 coincides with Google's plans to globally roll out [Android developer verification](https://thehackernews.com/2026/03/android-developer-verification-rollout.html) in January 2027 after launching it in select markets across Brazil, Indonesia, Singapore, and Thailand on September 30, 2026.

The [verification mandate](https://developer.android.com/blog/posts/android-developer-verification-2027) requires all Android app developers who [distribute](https://android-developers.googleblog.com/2026/06/android-developer-verification.html) their applications on Google Play and other third-party app marketplaces, including Galaxy Store, GetApps, HONOR App Market, OPPO App Market, Palm Store, and V-Appstore, to verify their identity before distributing them to certified Android devices.

The idea is to make Android safer by making it harder for scammers, malware creators, and other anonymous developers to distribute harmful apps. By introducing a verification layer, it allows Google to trace an app to its developer.

While the move [presents installation roadblocks](https://support.google.com/android-developer-console/answer/16561738) for users who attempt to download an app from an unverified developer on a sketchy app marketplace, Google has insisted that sideloading is not being completely abolished.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

Instead, the company is introducing an advanced flow for those who understand the security risks with installing arbitrary apps via APK files downloaded from the internet or shared on social media platforms. Specifically, it's a one-time setup that requires users to enable developer mode in system settings, confirm they are doing so out of their own volition, and restart the phone and enable it after a 24-hour waiting period.

"There is a one-time, one-day wait and then you can confirm that this is really you who's making this change with our biometric authentication (fingerprint or face unlock) or device PIN," Google [said](https://developer.android.com/developer-verification/guides/faq).

"The waiting period is a defense against social engineering and coaching scams. Fraudsters often pressure victims into making immediate security changes while on a live call. This 24-hour pause break...