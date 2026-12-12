---
title: Hackers Use Malicious Chrome Extension to Hijack Bank Transfers and Hide Payment Fraud
url: https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html
source: The Hacker News
date: 2026-12-11
fetch_date: 2026-12-12T16:13:58.963229
---

# Hackers Use Malicious Chrome Extension to Hijack Bank Transfers and Hide Payment Fraud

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

# [Hackers Use Malicious Chrome Extension to Hijack Bank Transfers and Hide Payment Fraud](https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html)

**Swati Khandelwal**Dec 11, 2026Browser Security / Banking Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhSzhaUXamuop4VSvpjcJN-4IbI5sTB7pqOWvWzvAYfxzQRxrpc3l1_FQf2mYN12-nJjepSHYMrglo4XHbmljpw96v9qxueSeZWBSAuXpguWcrZPUi302TrlirYPuf6w8tEfdNkyVSu83Z7dHUSIu5-pLJ9prEoCsnZ_Ce-kW-J83iyahyjF0qcKWndMLE/s1700-nu-rw-lo-l85-e365/chrome-banking.jpg)

Attackers are using a malicious Chrome extension to take over online banking sessions and quietly reroute victims' money, the Milan-based fraud-prevention company **Cleafy** said this week.

The kit, which the company calls **WalletLink**, runs inside the browser on a victim's Windows computer and changes the recipient, and sometimes the amount, of a transfer the victim makes themselves.

It is also built to bypass the additional identity and payment checks that banks require, such as multi-factor authentication and strong customer authentication. The kit targets customers of 14 banking apps in Italy and Germany so far, both personal and business, according to the company.

The attack is what researchers call a **man-in-the-browser**: once the extension is installed in Chrome, or the closely related Microsoft Edge, it can read and change what a victim sees on their bank's real website as they use it. Each injected module is hand-built for one bank's site.

During a payment the victim starts themselves, the kit can swap in an account controlled by the attacker or a money mule, and sometimes raise the amount. It then rewrites the subsequent screens so that the victim still sees their own payment details. A separate part of the code blocks the bank's receipt and PDF downloads, so the record that would expose the fraud is never saved.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Some modules go after the bank's second security check. To get past it, they show fake overlay screens that relay one-time codes to the attacker, or get the victim to reveal hidden digits of their phone number. Others open a live channel that lets a human operator step in and drive the session by hand.

The company's [technical analysis](https://www.cleafy.com/cleafy-labs/walletlink-a-malicious-browser-extension-adapted-for-fraud-operations) calls the campaign "a meaningful shift" from the phishing and SIM-swap fraud that has long dominated Italian online banking, because it needs no help from the victim beyond the initial install.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhVtgZDGb1H0Yx8nd5tijn2yHJ28q5sfLFCLkYeoD60Dn4G8e6Mk_mqsvK9eDDU2cr61_N3UQEsDKmIcLkSzgoKf1vbmk7YEEvRXw3tX-rBvhnzp5vEqSNSXSDnD3QEVO5bPYHOSWaBdzqysUwA8F41nAaWz5aLiHL4Ks4TWqkGt9NE_5YidP23B0CojAw/s1700-nu-rw-lo-l85-e365/chrome-1.png)

The extension does not come from the **Chrome Web Store**, so the store's review never applies. Instead, Windows malware installs it in Chrome by abusing Chrome's enterprise policy settings, making it appear to be an extension approved by an IT department.

One delivery route was first described in June by D3Lab, an Italian anti-fraud firm, in its analysis of a [native-messaging backdoor](https://www.d3lab.net/breaking-out-of-chromes-sandbox-a-native-messaging-backdoor-observed-in-italy/). Victims received Italian-language emails posing as invoices, with an attachment disguised as a PDF that was really a script. Running it installed the extension and a companion program that let the browser run commands on Windows.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiMhez1kv4c9MLIDr8uD91n7P0aXjCq__TQEe3vL3qlhK453_xJUDhPuiSxi8p1g0grlGl_rYvL0yl7gvHd0m-Ufz-9etLExjb-uQsF7m8vnlD68icjkm77AcRg7GS4laPf7grKHhKa-kMmZzLjbiOsB9hGqhNYqYKfHMKn7bO1DwGH_y9sm0JNMwVyxys/s1700-nu-rw-lo-l85-e365/chrome-2.png)

Cleafy ties that campaign to the same operation through shared naming, the same design, and a campaign tag found in both.

The company has not published any count of victims or money lost. Its evidence comes from its own monitoring and from devices examined during incident response with one customer, and it puts the number of targeted apps at 14 as of the report, not a final tally. The report names no attacker or country.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

For people who bank online, Cleafy points to several signs of the kit and ways to limit the damage:

* An unfamiliar browser extension whose name starts with Cloud followed by a random string.
* A service worker from that extension, listed at chrome://serviceworker-internals/.
* A payment where the payee, account number, or amount reported by a second channel does not match what you entered.
* Invoice emails, especially about overdue invoices, that carry attachments. Turn on file-extension display in Windows so a script disguised as a PDF shows its real type.

If the extension is found, removing it is not enough. A companion program installed with it can run commands on the whole computer, so the safest fix is to wipe the device and reset banking passwords from a clean one.

For banks, the advice is to confirm payment details over a second channel and to require strong customer authentication when a customer adds or changes a payee.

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
[**Shar...