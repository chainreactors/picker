---
title: Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords
url: https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html
source: The Hacker News
date: 2026-12-23
fetch_date: 2026-12-24T08:05:43.632647
---

# Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords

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

# [Critical MongoDB Ops Manager Flaw Lets Unauthenticated Attackers Reset Admin Passwords](https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html)

**Swati Khandelwal**Dec 23, 2026Database Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjDAp3AjT6ltxu-JJd8fd0IeufuUEvDNng8oMM14ZygGock-WHHopgyFB_YQww1C_8wKDfr1XGsF6dqTWbplTSus_Cf2QzFegwAF7M5s6NddyuvSmig8M7jXZOuzJ9AslnqJRbkIzqoLD-RBAXCInUSh4250_A5PdU12LxgaRksieFkLUSDBsSSfS6snTU/s1700-nu-rw-lo-l85-e365/mongodb.jpg)

A critical flaw in **MongoDB Ops Manager** lets an attacker without a login set the password of another local user account, including the Global Owner, the management console's most privileged account.

MongoDB disclosed the flaw, tracked as **CVE-2026-155101**, yesterday and says it affects installations that let new users register themselves, a setting the company calls the default.

Ops Manager is software that organizations run on their own systems to monitor and back up their MongoDB servers. Its user accounts are separate from MongoDB database users, and the flaw concerns these local console accounts, not database credentials.

Installations running 8.0.0 through 8.0.28 or 9.0.0 through 9.0.2 are affected. The two builds listed as stable for download, 8.0.29 and 9.0.3, released December 3, contain the fix.

The company initially listed 8.0.29 and 9.0.3 inside the affected ranges, and at publication no fixed version was named in its [security alert](https://www.mongodb.com/resources/products/alerts), the [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-155101), or on the [download page](https://www.mongodb.com/try/download/ops-manager). The CVE record was revised on December 24 to mark both builds as the fixed releases, with matching fix notes added to the [8.0 release notes](https://www.mongodb.com/docs/ops-manager/v8.0/release-notes/application/) and [9.0 release notes](https://www.mongodb.com/docs/ops-manager/current/release-notes/application/). Administrators should update to 8.0.29 or 9.0.3.

The company traces the flaw to a mismatch in how uppercase and lowercase Unicode characters are handled in the password reset feature.

Its alert title reads, "A case-fold twin's reset token sets the Global Owner's password." A case-fold twin is an account name that matches another except for letter case.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The vendor's scores are 9.3 under CVSS 4.0 and 9.8 under CVSS 3.1, both critical, reflecting an attack that works over the network with no privileges and no user interaction.

The Global Owner role combines the privileges of every other role, with one exception: the three project roles that grant Data Explorer access, listed in the console's [roles reference](https://www.mongodb.com/docs/ops-manager/current/reference/user-roles/).

The company warns that a takeover could grant full administrative control, allow the attacker to read and modify data across every organization and project in the console, and lock out the account's real owner.

The disclosed capability is a password change, and a sign-in is recorded as a separate event in the application's audit log. The company's two-factor authentication documentation describes the second factor as a check at sign-in and does not say whether it limits this flaw.

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) recorded no known exploitation in an assessment yesterday, while judging that an attack could be automated. The flaw was also absent from the agency's Known Exploited Vulnerabilities catalog as of its update yesterday.

### What Administrators Can Do

After updating, the first check is the registration policy. The mms.user.invitationOnly setting, described in the Ops Manager [settings reference](https://www.mongodb.com/docs/ops-manager/current/reference/config/ui-settings/), controls sign-ups: set to true, new users need an invitation, and set to false, anyone with the Ops Manager URL can register.

MongoDB's alert does not say whether invitation-only mode fully blocks the attack, so switching it on where open sign-up is unneeded reduces exposure but is not a fix.

The second check is the audit log. Among its documented [audit events](https://www.mongodb.com/docs/ops-manager/current/reference/audit-events/), PASSWORD\_RESET\_EMAIL\_SENT\_AUDIT, PASSWORD\_RESET\_AUDIT and PASSWORD\_UPDATED\_AUDIT separate a reset request from a completed reset and an ordinary password change, so unexpected reset entries can be reviewed with the account's owner alongside the sign-in records.

### Update (December 24, 2026)

MongoDB told The Hacker News that a fix was issued and is available, and that it found and disclosed the flaw itself through its internal security program. The company revised the CVE record on December 24, narrowing the affected ranges to builds before 8.0.29 and 9.0.3 and marking those two releases as fixed, and added matching fix notes to both branches' release notes, which named no fix for this flaw when this story was published.

The story originally reported, per the record at the time, that 8.0.29 and 9.0.3 were inside the affected ranges; the version guidance above has been updated to reflect the correction.

Public proof-of-concept exploit code for the flaw has since been published. The Hacker News has not verified that the code works, and no exploitation has been publicly reported, but the appearance of such code raises the urgency of updating to 8.0.29 or 9.0.3.

The technique relies on registering an account whose username resembles an existing one through lookalike Unicode characters, so alongside the audit-log checks above, administrators can watch for newly created accounts whose names mimic an existing user.

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQ...