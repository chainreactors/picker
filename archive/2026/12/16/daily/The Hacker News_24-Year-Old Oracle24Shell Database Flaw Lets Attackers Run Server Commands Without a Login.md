---
title: 24-Year-Old Oracle24Shell Database Flaw Lets Attackers Run Server Commands Without a Login
url: https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html
source: The Hacker News
date: 2026-12-16
fetch_date: 2026-12-17T07:59:35.059990
---

# 24-Year-Old Oracle24Shell Database Flaw Lets Attackers Run Server Commands Without a Login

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

# [24-Year-Old Oracle24Shell Database Flaw Lets Attackers Run Server Commands Without a Login](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html)

**Swati Khandelwal**Dec 16, 2026Vulnerability / Database Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgHUlEmiInf514zv-mYPckv_rGCvE33quYX-VDRSeG1pUnTXU_HpQZONrj7gRYa72E7GZ2Wd3TbbdEJ_KjKe-oJExYwUgr2Q5Js75JTRYoqgX55SbG55Kw3IffS4JRFwLDagXTxL_Nlr-gmsm74xyc1mIWMbOQahINSEVXM9ORaCGNX-gxSKYfttjoNp7I/s1700-nu-rw-lo-l85-e365/oracle24shell.jpg)

A flaw in **Oracle Database** allows an attacker to run operating-system commands on the server that hosts it, with network access to the database but no account on the database.

Oracle fixed the flaw yesterday in its monthly security update, and **Xint**, the security firm that discovered it, calls it **"Oracle24Shell**".

It lives in XML DB, a built-in part of the database that handles web requests and reads the login a caller sends before checking it, which is why no login is required to reach the flaw.

The affected versions, under the identifier **CVE-2026-127507**, are 19.3 to 19.32, 21.3 to 21.24, and 23.4.0 to 23.26.3. The fixed releases, the firm says, are 19.33 or later and 23.26.4 or later, with 21c covered by the update the vendor shipped yesterday.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The exact patched build numbers are not in the public advisory. They are in the vendor's customer patch document, listed by product and platform, so a version banner alone does not confirm the fix is installed.

| Release line | Affected versions | Fix |
| --- | --- | --- |
| 19c | 19.3 to 19.32 | 19.33 or later |
| 21c | 21.3 to 21.24 | December update (My Oracle Support CPU465) |
| 23ai | 23.4.0 to 23.26.3 | 23.26.4 or later |

[Oracle's security advisory](https://www.oracle.com/security-alerts/cspudec2026.html) rates the flaw 9.8 out of 10, critical, and says an attacker needs no login and no user interaction.

Trend Micro's Zero Day Initiative, which received the report and passed it to the vendor, traces the flaw in its [technical advisory](https://www.zerodayinitiative.com/advisories/ZDI-26-1268/) to the way XML DB reads the authorization header. Malformed input causes a length calculation to yield a negative value, and the database then writes a byte to memory outside the area set aside for it.

In the firm's [technical analysis](https://xint.io/blog/oracle24shell-remote-code-execution), that single write can be turned into a running command as the Oracle, the operating-system account that runs the database. The researchers showed this on one build, Oracle Database Free 23.26.3.0.0 on 64-bit Linux.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjOZE4KFRZ5SwWovGANBwyOGUZqLcwuYfuiXZWyqpAy6y9dmCqOsCeGDeiMKPwD6gRo5sQoFJlRkZHT0k13TsiKnFg3eoyvBRyDz8vW2VJiw1S1TIHf8HSMqaHH9q08RbkFX7vCmhs7n83li1bZF4YpxOa__a7PklBMO5a2H5SCngkYCiNTN5BWaz8OQ44/s1700-nu-rw-lo-l85-e365/Oracle24Shell.gif)

To reach the flaw, an attacker needs network access to the database and the name of a database on the server, which on the Free edition is set by default. The advisory lists the attack as arriving over HTTPS, but the researchers reached the same code through the ordinary database listener on TCP port 1521, so a server with no separate web port can still be exposed.

Xint says the same mistake has been present in Oracle Database since version 9.2.0.1, released in 2002, which is where the name "Oracle24Shell" comes from. The 2001 release did not have it. In older versions, the weak code was in a different login path that was enabled over a separate web port by default.

The flaw was found by **Taisic Yun**, a researcher at the firm, while preparing for the **Pwn2Own** hacking contest.

The flaw is separate from another [no-login route](https://thehackernews.com/2026/11/researcher-demonstrates-database-rce.html) into Oracle Database reported in November, which chained a bug in Oracle Text with one in Oracle REST Data Services.

Moving to 19.33 or 23.26.4 also does not clear another Oracle Text flaw rated 9.9, CVE-2026-127506, which is fixed in the same update, but it still affects those builds and requires a database login to use.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

To close the flaw, apply the fix for the version in use: move 19c and 23ai systems to a patched build and 21c systems to yesterday's update, following the vendor's instructions. The vendor lists only supported releases, so anyone on an older, unsupported version should plan to upgrade rather than wait for a fix.

Until the patch is in place, the researchers suggest two steps:

* Restrict the database listener on TCP port 1521 to trusted clients.
* Block the XML DB HTTP path if no application uses it.

A web application firewall is not a substitute, the firm notes, because it may never see traffic aimed at the database listener.

Database login records cannot show whether the flaw was used, because the vulnerable code runs before any login. The researchers point to listener connections and host process logs instead.

As of today, Xint says it is not aware of any attack exploiting the flaw, and it has published a write-up and a demo rather than exploit code. A U.S. government assessment of the flaw also records no known exploitation.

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
[**Share on Twitter]...