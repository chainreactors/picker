---
title: Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months
url: https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html
source: The Hacker News
date: 2026-12-05
fetch_date: 2026-12-06T09:37:05.881547
---

# Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months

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

# [Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html)

**Ravie Lakshmanan**Dec 05, 2026Spyware / Mobile Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg3Ij24NZkLaPJ1UFRAK1MPoJWxxMRq3wKSkyEGv14iTp7BwITcBDXPnV_uazWpsc-rMCdxrqHAV60QepErGGJDmBGcIqn9eksw0BeyBBF3mD-w6TOPvemv1XSZgIzFb83IuVptoseaFd_6FlUKMMwfn978yS8uTIa99R5oCVLh3ulSNS0WIPiIQvPvtPmL/s1700-nu-rw-lo-l85-e365/apple-spyware.png)

A previously unknown Italian spyware vendor named Robco SpA managed to sneak a spyware app into the Apple App Store, where it managed to stay undetected for six months, according to [new findings](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/) from Italian digital rights group Osservatorio Nessuno.

The spyware, dubbed **UltraMob**, was available on the app marketplace under the name [MySupport](https://apps.apple.com/it/app/mysupport/id6744459741) and targeted iPhone users in Italy. Statistics [available](https://app.sensortower.com/overview/6744459741?country=IT) on Sensor Tower show that the app was published by a developer named MKV Srls on March 31, 2026, and downloaded fewer than 5,000 times. It's no longer active on the App Store.

What makes the framework stand out is not only its cross-platform nature, but also its use of an [Apple shortcut](https://support.apple.com/guide/shortcuts/welcome/ios) as an activation mechanism for the infection. A shortcut, created and shared via the built-in Shortcuts app, refers to a custom automated workflow that chains multiple app actions together so they run with a single tap or voice command.

"We attribute UltraMob to Robco SpA, with MKV Srls used as a disposable publisher identity on the App Store, and both companies tied to Makrovision Srl through their common administrator," Osservatorio Nessuno said.

According to the App Store listing, the app claimed to help users "understand what's really happening to your network and calls when something isn't working as it should." It also included displaying nearby cell towers and accessing technical information to identify "issues related to coverage or signal quality."

Infrastructure linked to the operation includes two parts: phishing portals and spyware domains. The phishing infrastructure includes multiple websites, each masquerading as Italian mobile operators, such as Very Mobile, TIM, Vodafone, WindTre, Lyca Mobile, and Kena Mobile.

Every website is assessed to be a clone of the legitimate support page, incorporating two extra buttons that offer the ability to download or install a program named "Smart Scan." Regardless of the button clicked, both actions lead to the download of an APK file containing the Android version of the spyware. This indicates that Android users are lured into sideloading the app.

In at least one case, the phishing pages come with instructions that guide the victim to turn off [Google Play Protect](https://support.google.com/googleplay/answer/2812853?hl=en), an always-on security system built into Android that scans the device for harmful apps, enables the option to install apps from unknown sources, and ultimately grants it accessibility permissions.

Another phishing domain mimicking Lotto Italia, the Italian website for the Lotto game, features a link to an iOS Shortcut that, once executed, invokes the MySupport app ("com.mkv.MobAssistance") and extracts two values: a URL pointing to the spyware command-and-control (C2) backend and an encrypted device identifier ("deviceID").

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"However, by default the deviceID is empty, and a request to the C2 URL returns a boolean false, halting the Shortcut execution," Osservatorio Nessuno said.

The app also supports a "Pro" version that can be activated by entering a code. From then on, every time the shortcut is launched, it switches to an alternate execution path that checks if the deviceID value is not empty and proceeds to establish a C2 connection over a WebSocket channel.

Once the code is redeemed, the application also sends to the C2 server a unique Apple Push Notification service ([APNs](https://developer.apple.com/documentation/usernotifications/registering-your-app-with-apns)) device token, allowing the operators to send push notifications to the victim's phone.

It's suspected that the redeem mechanism is a method used to avoid infecting every user who installs the app. The redeem code is likely shared with users deemed of interest to the operators via some other means, such as a phone call or an SMS. Exactly how the victim is directed to download and run the shortcut is not known. However, it's presumed to be carried out as part of the app's setup or activation process.

The spyware leverages the WebSocket channel to facilitate a wide range of actions, including enabling a phone's mic, tracking its location, gathering contact lists, accessing all photos and videos, and accessing a user's WhatsApp chats.

Specifically, Version 1.1.7 of MySupport released on September 30, 2026, embeds an iOS sandbox escape dubbed [bad\_query](https://github.com/forcequitOS/bad_query) to access WhatsApp data. Although the exploit was made public in August 2026, it only works on iPhones running iOS 26.0 to 26.6.1 and iOS 27.0 beta 4. It has since been patched by Apple.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgLeKQqCm3_3C-78Ou3qNNatT1gVIpNNsI47YD538f-6nel6qKnXV_cCwss8fWNtGyMQrJHqvygMhINJSTA_tdbf9mBULdqkOnqnhiugfeX6t17MdHsX-IitaduV-8tBMRWMfYn-OSpfP4t3SXpjCcJbkK2k0v6OoeFk8fg_M6tmfRUjNXYuDSxmht4RAHE/s1700-nu-rw-lo-l85-e365/apple-1.jpg)

It also plays a silent MP3 file on a loop to prevent the app from being suspended by the operating system so that it continues to record in the background. The recording is stopped...