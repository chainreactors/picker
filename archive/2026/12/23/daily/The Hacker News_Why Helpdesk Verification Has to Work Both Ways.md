---
title: Why Helpdesk Verification Has to Work Both Ways
url: https://thehackernews.com/2026/12/why-helpdesk-verification-has-to-work.html
source: The Hacker News
date: 2026-12-23
fetch_date: 2026-12-24T08:05:44.480333
---

# Why Helpdesk Verification Has to Work Both Ways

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

# [Why Helpdesk Verification Has to Work Both Ways](https://thehackernews.com/2026/12/why-helpdesk-verification-has-to-work.html)

**The Hacker News**Dec 23, 2026AI Security / Enterprise Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEilWZ4CEAbwqWIDP9-nDiH-Bf7uYMVEDbdOIpWHH1GfcC6VasTpMEPuhhynQDUnYhr143eBoAVOx1fLm1ihUieqkQn8uycULOcIyDWNIcTSubJmuF05iiDadtn-uK7Ys7-syOD-eNxMUqPEAx6d9iPK1skxl70X6Ly5cei09Af_Fh2wXWzJP-RZakpPZcs/s1700-nu-rw-lo-l85-e365/spe.jpg)

A Teams message arrives from "IT Service Desk." Teams marks the sender as external, but the request sounds routine. There's a problem with the employee's mailbox, and IT needs a quick remote session to fix it. Could they open Quick Assist and enter the code IT is about to send?

Add the time pressure most social engineering relies on, and it's the kind of request that can catch even a careful employee off guard. Attackers are increasingly exploiting the trust employees place in IT, betting that staff trained to cooperate with support won't stop to check.

Most organizations have spent years applying Zero Trust to accounts, but many sensitive workflows between people still largely run on implied trust. That gap runs in both directions at the helpdesk; callers aren't always verified properly, and IT is rarely verified at all.

## The Trust Problem That Runs in Two Directions

Social engineering at the helpdesk has become a key tactic for attackers in recent years. Calling the service desk posing as employees and talking agents into resetting passwords or re-enrolling MFA means attackers can bypass many of the account controls designed to keep them out. [MGM Resorts](https://specopssoft.com/blog/mgm-resorts-service-desk-hack/?utm_source=thehackernews&utm_medium=referral&utm_campaign=thehackernews_referral_na&utm_content=article) and [Marks & Spencer](https://specopssoft.com/blog/marks-spencer-ransomware-active-directory/?utm_source=thehackernews&utm_medium=referral&utm_campaign=thehackernews_referral_na&utm_content=article) were both breached this way, causing huge disruption and financial losses.

Helpdesk impersonation reverses those tactics. Here the attacker plays the helpdesk and tricks an employee into taking actions like handing over control of their device or downloading a malicious payload. While organizations are increasingly strengthening verification at the service desk, there is a gap for helping employees confirm that IT is really IT. Most organizations rely on awareness training alone, which asks employees to spot a convincing impersonator in real time.

Only fixing one side of this issue simply means attackers will shift to the other.

## How Attackers Impersonate the Helpdesk

[Microsoft Threat Intelligence](https://www.microsoft.com/en-us/security/blog/2026/09/02/impersonating-it-support-threat-actors-turn-remote-session-into-enterprise-wide-access/?utm_source=thehackernews&utm_medium=referral&utm_campaign=thehackernews_referral_na&utm_content=article) described a campaign in September 2026 in which attackers, posing as IT support, reached employees through Teams external collaboration. Victims were persuaded to ignore security warnings and grant 'IT' remote access to their devices. Once in control, the attackers deployed a JavaScript-based backdoor that gave them persistent access. They then moved toward domain controllers and certificate authorities.

[Google has tracked](https://cloud.google.com/blog/topics/threat-intelligence/expansion-shinyhunters-saas-data-theft?utm_source=thehackernews&utm_medium=referral&utm_campaign=thehackernews_referral_na&utm_content=article) similar attacks, including ShinyHunters-linked groups using voice calls and fake sign-in pages to capture SSO credentials and MFA codes. The use of SSO was particularly worrying, extending the impact across multiple SaaS platforms and the level of access largely being determined by the permissions of the compromised account.

Much of this activity looks like routine IT work, which makes it hard to catch after the fact.

## The Risk Extends to AI Assistants

Organizations are giving chatbots and AI agents the ability to [reset passwords](https://specopssoft.com/blog/chatbot-secure-password-reset/?utm_source=thehackernews&utm_medium=referral&utm_campaign=thehackernews_referral_na&utm_content=article), unlock accounts and change MFA settings. Those systems inherit the helpdesk's verification problem, at a scale no human team can match.

In June 2026, Meta disclosed that attackers had exploited a verification flaw in its AI assistant for Instagram. Reportedly, [attackers shared the exploit on Telegram](https://krebsonsecurity.com/2026/06/hackers-used-metas-ai-support-bot-to-seize-instagram-accounts/?utm_source=thehackernews&utm_medium=referral&utm_campaign=thehackernews_referral_na&utm_content=article), detailing how using a VPN connection with an IP address near to the target's hometown could trick the chatbot into linking a new email address for the account. They could then get sent a password reset code. It's a consumer case, but the failure would look the same in an internal IT bot: the system acted on a request without adequately establishing who made it.

Names, employee IDs and plausible context don't prove identity, and an attacker can supply them to a bot as easily as to a person. Robust verification must be available for any channel to call, whether a request comes by phone, Teams, ticket or chatbot.

## What Mutual Verification Requires

* **Bind verification to enrolled authenticators:** Attackers can research knowledge-based questions and spoof caller ID. A number-matched push or biometric check on an enrolled device is much harder to fake.
* **Verify both parties for high-risk actions:** Resets, MFA enrollment, remote sessions and privilege changes should require both the requester and the person acting on the request to prove who they are.
* **Apply the same check on every channel:** If the phone lin...