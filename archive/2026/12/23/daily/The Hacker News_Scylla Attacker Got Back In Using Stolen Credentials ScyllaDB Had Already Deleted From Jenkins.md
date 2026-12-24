---
title: Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins
url: https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html
source: The Hacker News
date: 2026-12-23
fetch_date: 2026-12-24T08:05:44.764525
---

# Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins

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

# [Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins](https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html)

**Swati Khandelwal**Dec 23, 2026Cloud Security / Data Breach

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg9BYLKcoVpejTNfxdyqTT0AvgH-HdJC_5lS5ovRqLran5O-mUfHlcgdN47BL6fZ1wAGQKzg8ldHT2nmlQqpOQqlTxGGV4_PSlNa3At9Yhya2ZAQXUmF32snkseGbI02pJaA8z_3m7tVHbbkqnBy7QEUz3y6Nv8SX6omlPekafj8LdKeCuoV7fvOY-3Pps/s1700-nu-rw-lo-l85-e365/scylladb.jpg)

The attacker who broke into Scylla Cloud last week got back in on Saturday, using stolen credentials that ScyllaDB had already deleted from its Jenkins build server, according to NebuSec, the incident response firm the database company hired to investigate. The services that had issued those credentials still accepted them.

The attacker got into the cloud database service last week through a flaw in a small internal tool that faced the internet, and went on to read data in the database clusters of 11 customers, the company said.

The company responded on Saturday by restricting which identities could use the affected Amazon Web Services roles, and attempts to start new sessions through them then failed, the firm says. Neither company has reported any customer data access during the return.

The company declared the incident on Friday morning, after unexpected security group entries appeared in a customer's cloud account. Its [incident log](https://status.cloud.scylladb.com/incidents/8fs1nfq141x0) shows a day spent cutting the attacker off: credentials replaced, the attacker's addresses blocked, and the control plane, the systems that run customer clusters, taken offline that evening to rotate every secret it held.

Responders deleted the attacker's firewall rules in the company's own production account within 21 minutes of starting containment, according to the firm.

At 03:39 UTC on Saturday, the incident log carried the firm's assessment that the containment measures had "blocked further unauthorized access through the known entry points." The same update said host-level analysis was still running.

The last access the firm confirmed in the records it reviewed came at 18:52 UTC that evening, more than 15 hours after the update. Those are intervals between timestamps, and they do not show that the attacker was inside throughout or that the company knew of the return when the update went out.

Deleting a stolen credential from the server it sat on removes only that copy. Until the service that issued it revokes it, the stolen copy keeps working, and that is the gap the attacker used, according to the firm.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

NebuSec's [forensic report](https://nebusec.ai/research/scylladb-security-incident/), published yesterday, traces the break-in to an internal tool for viewing Jenkins build status that was reachable from the internet.

One endpoint of that tool had a server-side request forgery flaw, which let the attacker make the tool send its Jenkins administrator token to a server the attacker controlled. With that token, the attacker used the Jenkins script console to decrypt the credentials stored on that build server in bulk.

About 17 hours after the break-in, the attacker used a production access key to reach the control plane.

The company's incident letter says the attacker passed through an internal development and test environment on the way, and that the ScyllaDB database software itself was not the way in. Installations that organizations run themselves are outside the incident.

The first wave's damage was laid out by ScyllaDB itself, which disclosed the [initial intrusion](https://thehackernews.com/2026/12/recap-wechat-0-click-microsoft-365.html) on Friday and has updated its account since.

For the clusters it targeted, the attacker opened network access by adding firewall rules that let its own servers connect. The attacker then read data on some of those clusters, and network measurements showed data leaving a small number of them.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi-lnEwmIz1DB0ELvlsbOU3btxHma_rbSbQkIjqGibUk6sI77iEawNBzkJ_KuzswUkyhMkV0XXF3b2FtwZHBTcTEY8247nRDp7oF3VaT3pIvdiPuf9Xhxo8eO3NgEe_sJrifBVL9UdI2bK2PitpBb6e4B3oi56tCo1VZ8C_HcaNXQTbFEeZsR3QX6nHIMRD/s1700-nu-rw-lo-l85-e365/1000131919.png)

"We notified all 11 of those customers about the data breach," the company said in an update on Sunday. It has found no evidence the data was changed or deleted.

The credentials the attacker read included database passwords for several clusters, credentials for cloud account roles, production configuration, and the key used with the login provider. The company reported the incident to the FBI and the Israeli National Cyber Directorate.

During the first wave, the attacker also opened sessions in AWS accounts that customers own, through cross-account roles, the report says.

It also tampered with test branches in the company's code repositories, bypassed branch protections and opened a malicious pull request, activity that was stopped or reverted before release. The company scanned its published release files and found none changed during the incident window.

### What Scylla Cloud Customers Should Check Now

The service came back in stages over the weekend, and the incident was marked resolved on Monday. ScyllaDB's [incident FAQ](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/) and status updates tell customers what to check. Instructions the company sends you directly come first.

1. Change the password of every database user you own. Portal account passwords were reset as a precaution, and existing users set new ones at sign-in. You can also ask support to confirm that your cluster administrator passwords were changed.
2. Remove database users, roles and permissions you did not create....