---
title: New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA
url: https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html
source: The Hacker News
date: 2026-12-22
fetch_date: 2026-12-23T08:03:27.013852
---

# New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA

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

# [New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA](https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html)

**Ravie Lakshmanan**Dec 22, 2026Phishing / Cybercrime

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEghmN49fukzWREvUnvYyMl2mIPJu_3KO8z61cKYbhelW8_l4NX3aoeg-Q60WKj0I_BDVbY0NBewfi3HY7LfT6EVNp2tKn1tsONBPzEdg_LgY6SH03jWns_m_6NwZ89O-zFd9EMzWUHKVpDw4Y2VQa3kCKo5RnTjjWSvwkY6wsorN2IyYI7CC6eyUCXFlLlM/s1700-nu-rw-lo-l85-e365/ms365-deamon.jpg)

Cybersecurity researchers have disclosed details of a previously unreported adversary-in-the-middle (AitM) phishing kit called **Demon Cookies** that's used to steal access to Microsoft 365 accounts even with multi-factor authentication (MFA) enabled.

The discovery, reported by ZeroBEC, comes after it identified a phishing campaign on December 11, 2026, disguised as an Adobe Sign request lure containing a funding agreement PDF and a calendar invitation for a payment reminder.

"The recipient could open 'the document' in the PDF or select Join the meeting in the invitation," ZeroBEC [said](https://zerobec.com/blog/demon-cookies-microsoft-365-aitm-phishing-kit) in a report shared with The Hacker News. "Both links led to the same address on noacss[.]pk. The invitation gave the sender a second chance to reach the recipient."

The link redirects the victim to a fake Adobe sign-in page that prompts them to enter their email address, after which it displays a nine-digit verification code and instructs them to provide it in a verification pop-up window to open the purported agreement.

It's worth noting that this so-called verification is generated and validated locally on the browser, rather than being issued by Microsoft.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Unlike other phishing kits that abuse Microsoft's [OAuth Device Authorization Grant](https://www.optiv.com/insights/source-zero/blog/microsoft-365-oauth-device-code-flow-and-phishing) for [device code phishing](https://thehackernews.com/2026/09/microsoft-takes-down-eviltokens-device.html) and gain access to a victim's account without having to provide their credentials, Demon Cookies takes a different approach for generating the verification code -

* The Adobe sign-in page attempted to contact a backend endpoint named "office\_poll.php" by means of an HTTP POST request to the "noacss[.]pk" domain.
* When that request failed, JavaScript code embedded in the page invoked a client-side code generation routine to create the nine-digit code.
* The code and associated verification state were saved to browser storage in localStorage and sessionStorage.
* A separate verification window checked the code against that locally stored value.

Once the fake document challenge is complete, the browser is redirected to a Microsoft 365 lookalike login page hosted on "98oiukjq.f1maimigp[.]com" (with "av.f1maimigp[.]com" hard-coded as a fallback) to facilitate account takeover.

ZeroBEC said it identified some level of source code overlap between Demon Cookies and [DEBULL](https://thehackernews.com/2026/07/debull-tooling-abuses-microsoft-device.html) JavaScript, adding it identified two Microsoft 365 sign-ins for the same compromised account "almost back to back."

The second sign-in has been found to originate from a France-based IP address ("[94.154.32[.]198](https://www.virustotal.com/gui/ip-address/94.154.32.198)"), which also hosts Demon Cookies v3.5.9's admin panel on port 8443. Six additional panels have been identified in Turkey, Germany, the Netherlands, Romania, Spain, and Singapore.

"Built with Flask and Werkzeug, the panel had its own six-digit authenticator prompt for operators," the email security company said. "A design brief left in the panel code suggests AI [artificial intelligence]-assisted development."

The disclosure comes as ZeroBEC detailed NovaTokens, a phishing-as-a-service (PhaaS) platform with 70 active phishing control panels. The attack chain uses AI-related lures offering free AI model tokens to direct users to a fraudulent Anthropic Claude registration page with two authentication paths.

"Selecting Microsoft initiated OAuth device code phishing against Microsoft 365; selecting Google opened an Adversary-in-the-Middle (AiTM)-style Google Workspace sign-in page," the company [said](https://zerobec.com/blog/claude-free-tokens-scam-novatokens-phishing), adding it "observed Microsoft Graph and Exchange reconnaissance and device registration, consistent with an attempt at persistence" following one successful sign-in.

The findings also dovetail with the discovery of a cloaked phishing kit that's capable of targeting about 40 U.K. and U.S. banks that serves its content only after the operator approves each visitor, according to [urlscan](https://urlscan.io/blog/2026/12/15/Jugged-Vishing-Toolkit/). The phishing landing pages load a "Please wait..." spinner and poll the panel for a decision every three seconds.

"The phishing pages are hidden behind a proof-of-work browser check and a set of decoy pages," urlscan said. "Scans of these pages show either a CS:GO fan page, a 'Domain parked' notice, or a fictitious company website rather than phishing content."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-support-gif1)

Rejected visitors are displayed an "Access Denied" message, while those who are approved are asked to provide their username and password, mobile phone number, a six-digit one-time password (OTP), and Social Security Number (SSN), card details, and ATM PIN.

In the final stage, the victim is shown a "Confirmation Reference" (e.g., USAA-K7QF-2M9X) and asked to save it. The same code is simultaneously sent to the panel.

Infrastructure linked to the operation ("sip.refund[.]ac") has been found to stage a browser-based softphone running as a Telegram Mini App and JuggedSMS, a two-way SMS and MMS tool loa...