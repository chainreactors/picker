---
title: Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals
url: https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html
source: The Hacker News
date: 2026-12-24
fetch_date: 2026-12-25T08:19:15.688949
---

# Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals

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

# [Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and Social Security Portals](https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html)

**Ravie Lakshmanan**Dec 24, 2026Web Security / Threat Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhaYXd2E1EcP8_1r5lOWK0Ju6qGo_Q7Be2_BqYeI96O0JtIdzmKlLxWD0qcIZdzTfaB9Oc7-E7RpQa8IlRbylpmKrmXz_w7nbczXdacm45U7gwJtKKO14vWCPeryNsPwC3LmYJUvDSj0RhJ_ol1WCcOQt7PjSwl_HNv8jpdufvjiGJNv-8nP1exU_NVrFZz/s1700-nu-rw-lo-l85-e365/payment-skimmer.jpg)

The card stealer that was discovered last month on dozens of U.S. newspaper checkout pages has been identified as a single deployment that's part of a much broader operation that spans more than 300 payment pages in eight countries.

Guardio Labs, which [shared](https://guard.io/labs/partyline---the-card-skimming-crew-behind-papercut-on-300-payment-pages) its findings with The Hacker News ahead of publication, said the payment pages are associated with portals for parking fines, utility bills, county property taxes, social security, prison phone credits, ticketing, and a platform behind over 220 furniture stores.

The operation has been codenamed **PartyLine**. Some aspects of the campaign overlap with a recent string of findings from Reflectiz, [Report URI](https://blog.report-uri.com/magecart-supply-chain-attack-userway-accessibility-widget-compromised/), [Source Defense](https://sourcedefense.com/resources/sd-research/card-skimmer-on-spectrums-checkout-used-webrtc-to-steal-payment-data/), [Jscrambler](https://jscrambler.com/blog/card-skimming-off-the-record/), and Sansec over the past week.

The first wave identified so far dates back last month, when Guardio documented a campaign known as [PaperCut](https://thehackernews.com/2026/12/weekly-recap-exchange-0-day-iphone.html#:~:text=About%2080%20U,November%2013%2C%202026.) in which attackers modified a shared checkout form hosted by Payway, a payment processor, to serve a skimmer on about 80 U.S. newspaper websites, including the Boston Herald, the Denver Post and the New York Daily News.

Specifically, it adds a <script> tag pointing to a JavaScript loader hosted on GitHub that's delivered via jsDelivr. The loader is designed to retrieve a skimmer over a [WebRTC](https://thehackernews.com/2026/03/webrtc-skimmer-bypasses-csp-to-steal.html) data channel on UDP port 40000 and execute it.

Although the malicious line of code was removed on November 19, 2026, the operation has continued unabated, steadily expanding in scope by leveraging different methods.

In other cases, the malicious code is [disguised](https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html) as Vue, jQuery, and Bootstrap, or appended to [UserWay's accessibility widget](https://sourcedefense.com/resources/sd-research/one-attacker-toolkit-four-third-party-providers-inside-a-webrtc-magecart-campaign/) located at "cdn.userway.org/widget.js." The WebRTC-based mechanism has since been detected across other popular sites, including Lowe's and Spectrum.

"On UserWay, the code was disguised as a page-speed library and used the same name as UserWay's own script: widget.js," Source Defense [said](https://sourcedefense.com/resources/300000-websites-trusted-one-widget-an-attacker-turned-it-into-a-card-skimmer/).

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"It opened a WebRTC connection, the browser technology behind live chat and video calls, and bounced everything through relay servers so the browser never talked to the attacker directly. The skimmer had no web address and didn't appear as a normal web request, so web traffic tools and Content Security Policies might miss it."

Some of the other channels through which the skimmers have been propagated are follows -

* Adding malicious code to the jQuery file that [RenCommerce](https://sansec.io/research/rencommerce-webrtc-skimmer) serves to its furniture stores that loads a [card skimmer](https://blog.report-uri.com/one-jquery-file-285-stores-the-rencommerce-card-skimmer/) at checkout to steal card details when shoppers hover over the "Place order" button, even if they don't click.
* Adding malicious code to a JavaScript file ("d1a1ru1oi5ki3f.cloudfront[.]net/js/app.js") that [ArrowPOS](https://www.reflectiz.com/blog/arrowpos-supply-chain-skimmer/) serves to about 290 store ordering pages, including including Rosati's Pizza, Snappy Tomato, Guido's, Cassano's, Pizza Joe's, that loads a skimmer at checkout.

Dutch e-commerce security company Sansec, which is tracking the threat actor behind some of these attacks under the moniker QuickFetch, has revealed that the attackers have compromised third-party scripts used by DigiCert and Barnes & Noble to plant a credit card skimmer. The group is assessed to be active since at least June 2026.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEimdfN5xAqiNWGHepv650WS5azas5xjiAKCeGE8_pWTIcDgKhSDMd8CqbBq6mTvfHCSmPSDZn0dCx6A8IxbotBKMrF0AwIwyzo4_F1M6jAetXzeBZht9iJwhC0Z-QEVWbHzhl6_bOUcZedCQyqoaoZ6fVsYceb6bKHij1JnsXAqyAqc6Tn_FGOy5OZP0uwp/s1700-nu-rw-lo-l85-e365/from.png)

"A short line of code loads a script from a server that is named after the victim or imitates one of its files," Sansec [said](https://sansec.io/research/quickfetch-supply-chain-attacks). "This script, the loader, checks the page address. It does nothing unless the shopper is on a checkout page of the targeted store."

Like other cases, the loader opens a WebRTC connection to the attacker's server and uses the channel to send the skimmer and send the harvested card details in encrypted form. Other software vendors, retailers, and ticket sellers that have been ensnared in the net include Fandango, Gap, UWorld, SeatEngine, Boletia, Hawaiian Bros, SeatEngine, and The Children's Place.

As recently as this week, QuickFetch has been [observed](https://x.com/Scott_H...