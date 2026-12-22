---
title: Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google Messages
url: https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html
source: The Hacker News
date: 2026-12-21
fetch_date: 2026-12-22T08:10:17.651436
---

# Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google Messages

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

# [Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google Messages](https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html)

**Swati Khandelwal**Dec 21, 2026Vulnerability / Mobile Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiNp3sEwmBKpzBsJSUoqhg7r7hK_1eISliKrrgHmd0AiduocahpVZgMy-rjRiYpQ0LtRqUjEa6yAUAj0GtJ7zjr3YmPAx5KysB9iZly7tu8B7BGQMLTpRjp-adkHcsMB1O99WQFH1vYLmz83mvHDTpfyyQECxl3hIUkaBeFVSbC9CiP3Vb6RV2R_aByyOg/s1700-nu-rw-lo-l85-e365/rcs.jpg)

A flaw in **Google Messages** could let an attacker run code inside the app on an Android phone through RCS messages, without the phone's owner tapping or opening anything, security researcher **Gabriele Digregorio** has shown.

The attack begins with a bug in how the app saves incoming attachments, chains several other weaknesses, and Google has changed Google Messages in more recent versions to break it.

RCS is the messaging standard Google Messages uses in place of SMS, and the app downloads incoming RCS attachments in the background by default, before the user opens the chat.

The entry point is a path traversal, a bug that lets a filename escape its intended folder. The app saved an attachment under the name the sender supplied without removing path characters, so a name starting with ../ wrote the file outside the attachment folder.

From there, the attacker plants files elsewhere in the app's private storage, including forged copies of two internal settings files that Google Messages reads to pick the on-device components that screen messages for spam. The next time Android restarts the app, it loads the forged settings, so the spam check points at the attacker's planted files instead of the real ones.

One ordinary text message from a number the phone has not saved as a contact then starts that check, which loads the planted code. The chain runs through the app's built-in TinyScheme interpreter and a heap memory-corruption bug to load and run an attacker-supplied native program.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The result is what the researcher calls zero-click native code execution inside the Google Messages process, detailed in his [technical analysis](https://towerofhanoi.it/writeups/google-messages-rcs-rce/) published today.

The researcher built and tested the chain on a Pixel 9 Pro XL running a Google Messages build and says it is not fully reliable because the memory-corruption step depends on heap conditions that do not always align and on addresses specific to that build.

A failed attempt can be repeated by sending another message, and the planted files survive an app crash, functioning as a backdoor until the phone's owner clears the app's data.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhjcB4vsRckd9Gmg4JNTn_Owz7G5doE7GQEWDVJHMhYA4OCrDDNLuqzGC97BXMajp-pph27hEjyjGkGVE6PbTz2-LUBhkOXXkjXPD6XmRsvAEoWn4Hz2sbdchn-V0bFRGpqgAaYB2W6PuqjuteZsUPR_-N325xrKKP_WX8KDSY1_UHbPgPawhjJh2Tpi4o/s1700-nu-rw-lo-l85-e365/rcs-ft-http-flow.png)

The attack also needs a working RCS account. The app keeps only the last part of a filename when its own send feature is used, so the crafted attachment must be sent directly through the RCS service. The work is a research demonstration, and the post reports no real-world attacks using the technique.

### What Google Changed, and What It Did Not

Digregorio reported the chain to Google's Mobile Vulnerability Reward Program on September 2, and the program accepted it on September 23. It considered the technique novel and awarded a "$5,000.00 novelty bonus" on November 19.

| Part of the chain | Changed after disclosure |
| --- | --- |
| RCS attachment filename traversal (entry point) | Yes. Incoming filenames are cut to their last component. First behind a server flag in build 323428063, then for everyone in 328483063. |
| TinyScheme component type | Yes. Rejected before any embedded code runs, in build 329290063. |
| Old TensorFlow Lite component format | Yes. No longer accepted, in build 329290063. |
| SharedPreferences .bak recovery | No. |
| Forged MDD settings state | No. |
| Second path traversal in MDD | No. |
| Spam-classifier trigger path | No. |
| STRING\_PROJECTION memory corruption | No. |
| vtable hijack and native payload loading | No. |

His reading of later builds, which he calls a best-effort reconstruction made with help from an AI model across 47 public versions, puts the filename fix in build 328483063 and the rejection of the two abused component formats in build 329290063. Google told him it removed TinyScheme, the interpreter the chain ran code in, in response to the report.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

Two of the underlying bugs are not fixed, he says: the second path traversal and the memory-corruption flaw both remain in current versions. But the attack reached them only through the entry-point bug the fix closes.

Because the fixes ship in the Google Messages app rather than in an Android security update, the only way to get them is to keep the app current through the Play Store, and phones with automatic updates enabled will already have them.

No CVE identifiers have been assigned. He asked which ones would cover the flaws but got no reply, and a search of the U.S. National Vulnerability Database today returned no record naming the chain.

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
[**Share on Faceboo...