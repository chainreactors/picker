---
title: WebRTC Skimmer May Have Stolen 32,000+ Supré Customers’ Credit Card Data
url: https://thehackernews.com/2026/12/webrtc-skimmer-may-have-stolen-32000.html
source: The Hacker News
date: 2026-12-26
fetch_date: 2026-12-27T07:57:38.300505
---

# WebRTC Skimmer May Have Stolen 32,000+ Supré Customers’ Credit Card Data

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

# [WebRTC Skimmer May Have Stolen 32,000+ Supré Customers’ Credit Card Data](https://thehackernews.com/2026/12/webrtc-skimmer-may-have-stolen-32000.html)

**Ravie Lakshmanan**Dec 26, 2026Web Security / Data Breach

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjTelDWq9y4przbxE0Hw7powLII86BiEoAtNCkhy7eNEZ3VjeVB3tXHrSL98glQ3miIvvv8jyXM6mU9EMTrMmpKYBZLXXkrDjKeySOlBIC-dtabKtXGJVNdLoBgWfMTJKPT0sp99WICESP1d87anpzH8P33eRgzVA77yz_-T-L597YBLGX94T1kk8j2_w4J/s1700-nu-rw-lo-l85-e365/1000132634.png)

Australian fashion retailer Supré has disclosed that more than 32,000 customers may have had their credit card information stolen by threat actors as part of a skimming attack that [recently came to light](https://www.google.com/url?q=https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html&sa=D&source=editors&ust=1798268194528965&usg=AOvVaw188r2DZCHxAXsFQD4VfBAd).

According to [ABC News](https://www.google.com/url?q=https://www.abc.net.au/news/2026-12-24/supre-card-details-skimming-attack/107535746&sa=D&source=editors&ust=1798268194529212&usg=AOvVaw1LncpkkEFrub4VRIlz5nJ0), the skimmer was present on the retailer's checkout page from November 10 until December 24, 2026. In a statement shared with Australia's public broadcaster, a spokesperson for the company said the skimmer has since been removed from the site.

The compromise of Supré's website has been attributed by Ohey and Sansec to a threat actor tracked as **KghRtc** (aka QuickFetch), with the skimmer leveraging WebRTC to steal card information.

The development comes as [multiple skimmer crews](https://www.google.com/url?q=https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html&sa=D&source=editors&ust=1798268194529608&usg=AOvVaw1Jy6fCnRkw-9tYYWnOHkWq) have been attributed to a massive surge in attacks targeting online retail, ticketing, accessibility, and furniture platforms in recent days.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

These attacks don't directly compromise the websites themselves. Rather, they hit open-source content delivery networks (CDNs) like jsDelivr, accessibility widgets, ad and analytics scripts, and rogue Google Tag Manager containers to deliver the skimmer malware.

According to reports published by security researcher Matt Kirkland and Sansec, KghRtc has been observed changing third-party scripts hosted by Clarip, OneLink, NextBee, Adora POS, ArrowPOS, SeatEngine, Queue-Fair, UserWay, SkyGlue, Preciso, and NuCitrus as a distribution vector.

"When a shopper reaches checkout, KghRtc hijacks the browser's video-call channel so stolen cards never appear in ordinary web logs," Kirkland said.

"Its loader negotiates a WebRTC session over HTTPS encrypted with AES-256-GCM, receives credentials for a [TURN](https://www.google.com/url?q=https://developers.cloudflare.com/realtime/turn/what-is-turn/&sa=D&source=editors&ust=1798268194530199&usg=AOvVaw0SKpxJ1WSw6EleVIiBjo2M) relay (a forwarding server that carries video-call traffic past firewalls), pulls the actual card-stealing script over the data channel, and sends RSA-1024-encrypted card and gift-card fields back the same way."

December's card skimmers have so far hit six kinds of "choke points," per Ohey -

* Accessibility widgets (UserWay, accessiBe)
* Privacy and consent banners (Clarip, Seers)
* Ad, analytics, and translation tags (TransPerfect OneLink, BrightEdge, Preciso, SkyGlue, NuCitrus)
* Vertical commerce, payment and ticketing CDNs, and county-hosted S3 buckets (RenCommerce, SeatEngine, Laissez-Passer, Theater Toolkit, ArrowPOS, Lunchbox, Payway, Grupo Aviatur, Funraisin, Capture CAMA)
* Public open-source CDNs (jsDelivr backed by GitHub)
* Rogue Google Tag Manager containers

The disclosure also follows a decision by Electrolux to disable online payment gateways on its Australian websites following the [discovery](https://www.google.com/url?q=https://ozbreach.com/reports/electrolux-card-skimmer&sa=D&source=editors&ust=1798268194530961&usg=AOvVaw1drIaHdqpH0tlErsAflw1Q) of an RTCGnaw-linked skimmer, [ABC News](https://www.google.com/url?q=https://www.abc.net.au/news/2026-12-25/card-skimming-attack-confirmed-on-electrolux-australia-websites/107537006&sa=D&source=editors&ust=1798268194531105&usg=AOvVaw0lbyHsIZvCSs1MBRspqKmF) and [News.com.au](https://www.google.com/url?q=https://www.news.com.au/finance/business/retail/supre-issues-apology-payment-details-of-up-to-32k-customers-breached/news-story/cb8432af226b09e3eb7f7b0efeb1f680&sa=D&source=editors&ust=1798268194531257&usg=AOvVaw0Z_ETQkrBeiiyEk8oTrWgu) reported. Affected websites include Electrolux, Westinghouse, AEG Australia, Beef Eater BBQ, and Unilux Accessories -

* shop.electrolux.com[.]au
* shop.westinghouse.com[.]au
* shop.aegaustralia.com[.]au
* shop.beefeaterbbq.com[.]au
* shop.uniluxaccessories.com[.]au

"It looks like the Electrolux skimmers were there for ~4 months," Report URI security researcher Scott Helme [said](https://www.google.com/url?q=https://x.com/Scott_Helme/status/2136168700222820435&sa=D&source=editors&ust=1798268194531783&usg=AOvVaw23EkpN3tPdEaLg075er749) in an X post. "Evidence shows the skimmer was on the first two by 3 Sep, and on all five by 8 Sep."

Also affected by the same RTCGnaw are other stores, Ohey noted -

* battlefoam[.]com
* directpetsuppliesperth.com[.]au
* westkiss[.]com
* thelane[.]com

As [previously reported](https://www.google.com/url?q=https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html&sa=D&source=editors&ust=1798268194532362&usg=AOvVaw3gQl_ubl02CI3PE-dUGILK) by The Hacker News, [RTCGnaw](https://www.google.com/url?q=https://ohey.ca/threats/web-skimmers/rtcgnaw/&sa=D&source=editors&ust=1798268194532461&usg=AOvVaw1swChXhNyxwjsi6yr0zx4k) (aka [hybridWs](https://www.google.com/url?q=https://report-uri.com/threat-intel/hybridws-websocket-loader&sa=D&source=editors&ust=1798268194532571&usg=AOvVaw1r7kS4SUON0P3hb6Rtf0oy)...