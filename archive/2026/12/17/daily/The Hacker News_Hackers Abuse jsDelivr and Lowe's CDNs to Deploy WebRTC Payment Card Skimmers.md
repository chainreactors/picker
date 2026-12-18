---
title: Hackers Abuse jsDelivr and Lowe's CDNs to Deploy WebRTC Payment Card Skimmers
url: https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html
source: The Hacker News
date: 2026-12-17
fetch_date: 2026-12-18T07:28:57.530209
---

# Hackers Abuse jsDelivr and Lowe's CDNs to Deploy WebRTC Payment Card Skimmers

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

# [Hackers Abuse jsDelivr and Lowe's CDNs to Deploy WebRTC Payment Card Skimmers](https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html)

**Ravie Lakshmanan**Dec 17, 2026Cybercrime / Web Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjBx2riH7NtiWVyKpZ6lKD-szk9ArDQyTRrCSPzJP2CpwGj0XXrjDioUzXrLiQr2cY4jLuZ7R8ZREAIn3HMg1BWz9ggCLvGoZO6I5qecA8hSkUTDQ1ldYTM82ZKhXgWFymF21AWRfYA4gzxY1Lqg8N0r5Hi1jxXDqbZOMYXRqBhgVKjUDPtR73j5Z5P7J0W/s1700-nu-rw-lo-l85-e365/payment.jpg)

Cybersecurity researchers have disclosed details of a WebRTC-based [skimmer malware](https://www.akamai.com/glossary/what-is-web-skimming) on eight sites by abusing the jsDelivr content delivery network (CDN).

"It serves malicious JavaScript from the genuine jsDelivr CDN, disguised as Vue, jQuery and Bootstrap," Reflectiz security researcher Or Sahar [said](https://www.reflectiz.com/blog/webrtc-skimmer-github-jsdelivr/). "The loader opens a WebRTC data channel on UDP port 40000 and runs code it receives with eval."

The activity mirrors a campaign called [PaperCut](https://guard.io/labs/papercut---80-us-newspaper-websites-served-a-credit-card-stealer) that Guardio reported late last month, in which about 80 U.S. newspaper websites, including the Boston Herald, the Denver Post and the New York Daily News, were targeted through a shared checkout form hosted by the payment processor Payway.

The November campaign involved the attackers making a single-line change to the card form: adding a <script> tag pointing to a 12 KB JavaScript file ("jQuery.1.3.1.js") hosted on GitHub that's delivered via jsDelivr.

The GitHub payload, for its part, is a remote-control loader that retrieves and runs a skimmer designed to steal card numbers, expiry dates, Card Verification Value (CVV) numbers, and contact details (if the form has them). The malware presents itself as a "chat SDK" to evade detection.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

In both cases, the loader uses a [WebRTC data channel](https://sansec.io/research/webrtc-skimmer) on UDP port 40000 and executes code supplied by a remote server. The main difference is that the latest activity injects the code on the platform's own HTML on six of eight sites, causing the script to be loaded when a contact image on the sites' footer is loaded.

"When the image loaded, the browser fetched vue.global.prod.js from the genuine cdn.jsdelivr.net domain," Reflectiz said. "Visitors didn't have to click anything. Six regional sites on the platform used six different images, all pointing to the same 12,099-byte script."

The GitHub accounts used to stage the payloads have since been removed. Public jsDelivr statistics have revealed 240,383 requests in 30 days across nine files, although it's unclear how many shoppers had their card data stolen.

When reached for comment, Yuval Barkan, Vice President of Research and Innovation at Guardio, confirmed that the latest activity highlighted by Reflectiz is the work of the same operator behind PaperCut, adding that the campaign is larger in scope than previously thought. The same loader has been found on more payment pages and served from two GitHub accounts that are still online.

"As of today, three loader files are still being served," Barkan added. "I confirmed them on two live payment portals, on one of them directly on the card-entry page. My conclusion so far is that PaperCut was one deployment in a single ongoing campaign against third-party payment pages, active since at least November 10 and still running."

The development comes as Report URI [revealed](https://blog.report-uri.com/magecart-hits-the-fortune-100-lowes-infected-with-a-payment-card-skimmer/) that a JavaScript file hosted on Lowe's own CDN ("react@18.3.1.js") was modified on December 15, 2026, to load a payment card skimmer on lowes.com and use an encrypted WebRTC data channel to transmit the stolen data instead of a conventional HTTP request.

Specifically, the unauthorized modification has been found to leverage a loader ("mh-vendors-1.a9062d7.js") hosted on an external domain ("topadi[.]com") to fetch the skimmer ("64875\_18756252.js") using the same WebRTC channel. The domain is configured to return the script only when the request comes from a Lowe's page.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi3ERuZ5JGl_Dk-pyhya4OUKTil4CoFWgpHZfU8YeJ29gZXHahcAg26mDigzaOyJaJErG6XjG1ySkWD7OktezNUiLiPflHNjmAO6ZphUbcAKEgABrkL8RxCh36FK8Yo1dwvZoW_Fa-iTHhhLDFZ8Ax7taMbtYptCpqneYyZ3shtiC66aiz_RBwbS5DMGq7O/s1700-nu-rw-lo-l85-e365/secure.png)

It's unknown how many customers have been affected. The exact method by which the attackers modified the file has not been identified.

"The skimmer was designed to capture card numbers, expiry dates and CVVs, along with customers' names, addresses, phone numbers and email addresses," security researcher Scott Helme said. "The malicious file appears to have been in circulation for approximately nine and a half hours before it was restored, with some CDN edge servers continuing to serve the compromised version for several hours afterwards."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

Earlier this month, Report URI also disclosed details of a [Magecart](https://thehackernews.com/2026/01/long-running-web-skimming-campaign.html) kit running on over 60 Magento stores that modifies the sites' Content Security Policy (CSP) to allow the skimmer to run without triggering any violation reports. The skimmer, in this case, replaces the whole checkout form with a bogus one to capture contact details, shipping and billing addresses, then card number, expiry and CVV.

"It only fires on checkout pages, and the cookie means each shopper is only targeted once a month," Helme [said](https://blog.report-uri.com/attackers-arent-removing-your-csp-theyre-editing-it/). "T...