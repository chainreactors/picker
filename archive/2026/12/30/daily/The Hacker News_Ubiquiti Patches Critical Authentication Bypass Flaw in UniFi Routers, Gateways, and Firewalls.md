---
title: Ubiquiti Patches Critical Authentication Bypass Flaw in UniFi Routers, Gateways, and Firewalls
url: https://thehackernews.com/2026/12/ubiquiti-patches-critical.html
source: The Hacker News
date: 2026-12-30
fetch_date: 2026-12-31T08:50:18.826784
---

# Ubiquiti Patches Critical Authentication Bypass Flaw in UniFi Routers, Gateways, and Firewalls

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

# [Ubiquiti Patches Critical Authentication Bypass Flaw in UniFi Routers, Gateways, and Firewalls](https://thehackernews.com/2026/12/ubiquiti-patches-critical.html)

**Ravie Lakshmanan**Dec 30, 2026Vulnerability / Network Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEixcawg2yWest-jrgYCUn3mLlVOfeXLFNH3xgwKgmzIbjBZkzcjrGKi-MbjcO4XgfvDLB_Y1Ut3mw4PKi_LltQyBK_3CS9Nuht9Mgb0peKYRHGXrK8r5CC09jH-uFYX7Nj_4qm48EWi5g7iOd-Mbb2V-dACHlgmEcO6qaQd2fbOng8mNe9c3Pd_1ZPAawIs/s1700-nu-rw-lo-l85-e365/unifi.jpg)

UniFi has [released](https://community.ui.com/releases/Security-Advisory-Bulletin-075/b532d872-07a2-4281-aa7a-c276010e5ee6) security updates to address 10 security flaws in **UniFi OS**, including critical bugs that could be exploited to expose sensitive information and bypass authentication.

The list of critical- and high-severity flaws is below -

* **CVE-2026-162355** (CVSS score: 9.6) - An external control of file name or path vulnerability that could be exploited by an attacker with access to the network and low privileges to obtain sensitive information that could be used to make unauthorized changes to user accounts in an external directory.
* **CVE-2026-162356** (CVSS score: 9.6) - A missing authorization vulnerability that could be exploited by an attacker with access to the network and low privileges to obtain sensitive information that could be used to make unauthorized changes to user accounts in an external directory.
* **CVE-2026-162357** (CVSS score: 9.0) - A session isolation vulnerability that could be exploited by an attacker with access to the network to bypass authentication and gain unauthorized access to the host device under certain conditions.
* **CVE-2026-162358** (CVSS score: 7.8) - An incorrect ownership assignment vulnerability that could be exploited by an attacker with local access and low privileges to escalate privileges on the host device.
* **CVE-2026-162359** (CVSS score: 7.1) - A missing authorization vulnerability that could be exploited by an attacker with access to the network and low privileges to make unauthorized changes to user accounts.
* **CVE-2026-162360** (CVSS score: 7.1) - A missing authorization vulnerability that could be exploited by an attacker with access to the network and low privileges to make unauthorized changes to the Directory configuration and disrupt Directory services.
* **CVE-2026-162361** (CVSS score: 7.1) - A missing authorization vulnerability that could be exploited by an attacker with access to the network and low privileges to perform unauthorized restore operations and disrupt Directory services.

UniFi has credited security researchers William Berthier and Rafael Cardoso Lino of Dague Offensive, [@mrea-st](https://github.com/mrea-st), Le Nguyen Khang, and bugbunny.ai for discovering and reporting the flaws.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-assistance-gif2)

The issues have been addressed in the following versions -

* Cloud Keys Version 6.1.13 or later
* Network Video Recorders Version 6.1.13 or later
* Enterprise Network Video Recorders Version 6.1.13 or later
* Network Attached Storage Version 6.1.13 or later
* Enterprise Network Attached Storage Version 6.1.13 or later
* Dream Machines Version 6.1.13 or later
* Dream Routers Version 6.1.13 or later
* Dream Wall Version 6.1.13 or later
* Cloud Gateways Version 6.1.13 or later
* Enterprise Firewalls Version 6.1.13 or later
* Express 7 Version 5.2.18 or later
* UniFi OS Server Version 6.0.27 or later

While there is no evidence that the aforementioned flaws have been exploited in the wild, users are advised to apply the updates to secure their systems from potential threats.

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
[**Share on Twitter](#link_share)
[**Share on Linkedin](#link_share)
[**Share on Reddit](#link_share)
[**Share on Hacker News](#link_share)
[**Share on Email](#link_share)
[**Share on WhatsApp](#link_share)
[![Facebook Messenger](data:image/png;base64...)Share on Facebook Messenger](#link_share)
[**Share on Telegram](#link_share)

SHARE **

[Access Control](https://thehackernews.com/search/label/Access%20Control), [Authentication](https://thehackernews.com/search/label/Authentication), [information disclosure](https://thehackernews.com/search/label/information%20disclosure), [network security](https://thehackernews.com/search/label/network%20security), [privilege escalation](https://thehackernews.com/search/label/privilege%20escalation), [Security Updates](https://thehackernews.com/search/label/Security%20Updates), [Vulnerability](https://thehackernews.com/search/label/Vulnerability)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP](https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers](https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Exploit Eight Mitel MiCollab and MiVoice Flaws, Including Critical RCE Bugs](https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html)

[![The Hacker News](data:image/svg+xml;base64...)

Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft](https://thehackernews.com/2026/12/critical-litellm...