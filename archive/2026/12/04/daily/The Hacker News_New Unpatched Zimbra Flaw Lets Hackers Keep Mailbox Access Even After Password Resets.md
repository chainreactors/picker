---
title: New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets
url: https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html
source: The Hacker News
date: 2026-12-04
fetch_date: 2026-12-05T10:03:01.242381
---

# New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets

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

# [New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets](https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html)

**Swati Khandelwal**Dec 04, 2026Email Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh8o9fp1qseiQex27goemcSy12tMswG_U_6P5CyU6jFLFnKyucfmUuHX6Brjt0JW0Jja4vQEr31RJvojOcuFh5T8iPxFHwHdp2vazp54V93JJyaISuzleLQK6byeDaKhfaY0bCKv_Cx2ZWD9Ve99fBve5seQe4RKxqmpbQoEK4cAxsHjpUy7mpkHQmU13g/s1700-nu-rw-lo-l85-e365/zimbra-hacking.png)

An attacker who takes over a mailbox in **Zimbra Collaboration Suite**, a self-hosted email and calendar platform, can quietly retain access after the owner changes their password, cybersecurity company Rapid7 said on Wednesday.

The technique is one of nine vulnerabilities detailed in the report, five of which it lists as having no public fix.

Zimbra released version 10.1.22 the same day, but the update covers five flaws in the bundled NGINX proxy and, according to the researchers, none of the outstanding findings. No attacks using them have been reported so far.

The persistence trick abuses a mailbox right called loginAs, which allows one account to open another user's mailbox using its own credentials. Rapid7 found that a script running in a victim's webmail session can grant that right to an attacker-controlled local account.

Because the grantee signs in with its own credentials, the access does not depend on the victim's session or password. "Password changes and session revocation alone do not end that access," the report says in its remediation guidance.

The vendor blocked the main path for such grants in the 10.1.20 release on July 20, which its advisories describe as fixing an authorization issue in mailbox delegation. A second, legacy request path kept accepting the same right. That bypass, tracked as **CVE-2026-137843**, has no fix listed in its [CVE record](https://www.rapid7.com/db/vulnerabilities/cve-2026-137843/).

The grant also stays out of sight: Classic's Delegates view did not display it in the researchers' testing.

There are limits. Creating the grant takes an account that already has authority over the target mailbox, and the recipient must be a local account on the same server. An unrelated user cannot hand itself access to someone else's mail.

The first foothold comes from four other findings: stored cross-site scripting (XSS) flaws in the Classic and Modern web clients, each rated 9.3. A crafted email or calendar message can run script when a signed-in user interacts with it, according to the researchers' [technical analysis](https://www.rapid7.com/blog/post/ve-calendar-forgery-and-stored-xss-in-zimbra-part-2/).

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

That script runs within the victim's webmail origin, so it can read mailbox data and impersonate the user. The researchers demonstrated its use in creating the delegation grant above.

Zimbra fixed three of the four in the [10.1.21 release](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.21?_hsmi=440653229) on September 24. The fourth, CVE-2026-93648, affects the Classic Scheduler and has no fix listed. It fires when a recipient with Group Calendar enabled opens an invitation and selects Propose New Time.

The three calendar flaws need no interaction at all, and no account. A forged iCalendar message is processed automatically upon delivery, allowing an outside sender to cancel or change a meeting in a recipient's calendar, fake another attendee's RSVP, or insert a meeting that appears to come from someone else. The report rates them medium severity (CVSS 5.3), and they reach calendars, not the mailbox itself.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgp-FxjCNMZUDjUIdkTgIazQp34CpOH-Tp2sjkCUZKeFb6BNwO8MSK0qH41x_Ntai6-FecDurrZYchy8z5SjohsfFrsmwe2-6gSK_SpVOP-pX42tjks68MYpCcpXvaanzr-qSRSTCRBsvroAjZvxnaK-bOG8hYoPUA35q9LN4UiduQOkhmBOLniaZ74Q7E/s1700-nu-rw-lo-l85-e365/poc.png)

The fake-meeting trick works where automatic invitation insertion is turned on, and a sender needs details of an existing meeting to cancel or alter it.

The fix picture is uneven across the last three releases. July's 10.1.20 closed the original delegation flaw, September's 10.1.21 closed three XSS flaws along with OnlyOffice and password-recovery issues, and Wednesday's [release notes](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.22) list only the NGINX fixes.

Zimbra's [security advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories) page does not list the newer CVE identifiers, and it cautions that older unsupported versions often carry the same vulnerabilities.

The five findings the researchers list without a public fix:

* CVE-2026-93627: cancel or alter an existing meeting in a recipient's calendar (CVSS 5.3)
* CVE-2026-93628: forge another attendee's RSVP on an existing meeting (CVSS 5.3)
* CVE-2026-93629: insert a fake meeting naming someone else as organizer, where automatic insertion is on (CVSS 5.3)
* CVE-2026-93648: stored XSS in the Classic Scheduler, with Group Calendar enabled (CVSS 9.3)
* CVE-2026-137843: the delegation bypass behind the persistent mailbox access (CVSS 8.1)

The CVE records for the Scheduler and delegation flaws list releases 10.1.0 through 10.1.21 as affected.

### What Administrators Should Do

Proof-of-concept code for all nine findings is public in the researchers' GitHub tracker, the report says.

* Update to the current release. Three of the four XSS flaws were fixed in September's 10.1.21.
* Review each mailbox's access control list for loginAs grants and remove any that were not deliberately assigned, as the report recommends.
* Where a compromise is suspected, do not stop at a password reset and session revocation. The report found the grant survives both.

CISA's October 28 assessment of the main calendar flaw recorded no known exploitat...