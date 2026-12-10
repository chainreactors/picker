---
title: Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts
url: https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html
source: The Hacker News
date: 2026-12-09
fetch_date: 2026-12-10T16:07:39.786188
---

# Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts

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

# [Hackers Poison WordPress Plugin Notification Feeds to Plant Hidden Admin Accounts](https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html)

**The Hacker News**Dec 09, 2026Supply Chain Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhZshEfPyxHN4-MxlQJ7qpYTO-GL9oKzciSCLRCP88-inlqO_3pNsi3FhRpSg763k7dFA9SFN94yzaSxv9pGeDTS8WlNWl-j1BY2NFHZ0rT5zRiQ3hxOsRCBCJ-rVKOUVYGKwSKM7lBH4Y8xLjxlFdWjJnCThEipPj34KjWZ0rAsWF2YCRAiWHtSIuIueY/s1700-nu-rw-lo-l85-e365/wp-admin.png)

Cybersecurity researchers have [disclosed](https://www.wordfence.com/blog/2026/12/extendthemes-supply-chain-compromise/) details of a software supply chain attack targeting the ExtendThemes ecosystem by poisoning the notification feeds associated with eight WordPress plugins to run malicious JavaScript and create rogue administrator accounts.

"The attackers did not modify plugin source code on WordPress.org. Instead, the threat actors poisoned the remote notification feeds that ExtendThemes plugins use to display promotional notices in the WordPress dashboard," Wordfence security researcher Alex Thomas said.

When the malicious notice is displayed, it can be used to run arbitrary JavaScript code in the browser of any logged-in user who opens wp-admin, and then abuse the administrator access to create additional administrator accounts, install a fake plugin, and create a second, hidden administrator account, and then send the new credentials to a command-and-control (C2) server.

The following WordPress plugins are affected -

* Kubio AI Page Builder [[kubio](https://wordpress.org/plugins/kubio/)] <= 2.9.5
* Colibri Page Builder [[colibri-page-builder](https://wordpress.org/plugins/colibri-page-builder/)] <= 1.0.392
* Mesmerize Companion [[mesmerize-companion](https://wordpress.org/plugins/mesmerize-companion/)] <= 1.6.179
* One Page Express Companion [[one-page-express-companion](https://wordpress.org/plugins/one-page-express-companion/)] <= 1.6.55
* Materialis Companion [[materialis-companion](https://wordpress.org/plugins/materialis-companion/)] <= 1.3.61
* SiteLeads [[siteleads](https://wordpress.org/plugins/siteleads/)] <= 1.3.0
* iConvert Email Marketer [[iconvert-email-marketer](https://wordpress.org/plugins/iconvert-email-marketer/)] <= 1.2.1
* iConvert Promoter [[iconvert-promoter](https://wordpress.org/plugins/iconvert-promoter/)] <= 1.3.0

The WordPress Plugins Team has taken the step of temporarily disabling downloads for six of them, pending a full review. The first confirmed compromise was reported on December 6, 2026. A fix for remote notification messages has been [committed](https://plugins.trac.wordpress.org/changeset/3847805/kubio) in Kubioversion 2.9.5.1. As of writing, the latest version of the plugin is 2.9.6.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The attack, at its core, takes advantage of the notification component built into the plugins to serve promotional notices from a vendor-controlled WordPress REST API endpoint in the form of admin notices in the WordPress dashboard. Attacker-controlled notifications have been found on two vendor-operated feeds, with the malicious notice executing only on Kubio so far -

* Kubio, SiteLeads, iConvert Email Marketer, and iConvert Promoter: https://kubiobuilder[.]com/wp-json/wp/v2/notification
* Colibri Page Builder, Mesmerize Companion, Materialis Companion and One Page Express Companion: https://extendthemes[.]com/wp-json/extendthemes/v1/notifications

All plugins are vulnerable to a cross-site scripting (XSS) flaw via the "message" field of the vendor's remote notification API, which stems from missing output escaping.

"An attacker who can alter a vendor notification feed can inject arbitrary web scripts into wp-admin pages," Thomas said. "The four legacy plugins fetch their feed over HTTP, so an attacker able to tamper with that network traffic could also deliver a malicious notice. If a malicious notice passes a plugin's display checks, its script runs when a logged-in user opens one of those pages."

The poisoned Kubio feed is designed to serve a notification that executes JavaScript hosted on the C2 server ("kiingxross[.]com/c-assets/loader.js") in an administrator's session. It performs the following steps -

* Checks if the site is already infected by sending a request to the C2 server.
* If not, it initiates two independent attack chains in parallel -
  + **Chain 1:**
    - Create a visible rogue administrator account with a 16-character password and send the account details back to the C2 server.
  + **Chain 2:**
    - Install a fake plugin named "WP Object Cache Extension" that's neither activated nor does anything when loaded by WordPress.
    - Create a second administrator account with a username that masquerades as support or backup, and send the account details back to the C2 server.
    - Write a must-use plugin to the "wp-content/mu-plugins/" directory with legitimate-sounding names matching the pattern "wp-content/mu-plugins/<name>-<6 hex>.php," where <name> is one of class-wp-query-filter, wp-session-handler, class-wp-cache, or wp-core-utils. The plugin is designed to remove the account from every user query, lower the user count by one, and remove the account from Wordfence's stored administrator list.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

"The attackers did not need access to the victim websites to deliver the malicious notifications," Wordfence said. "We observed attacker-controlled records with consecutive IDs (88002 and 88003) on two vendor-operated feeds, kubiobuilder.com and extendthemes.com. This shows control of the feed content; it does not establish whether either server, a shared account, or another publishing path was compromised."

Site administrators who run any of the above plugins are advised to check for suspicious administrator accounts or unexpe...