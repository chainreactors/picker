---
title: Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes
url: https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html
source: The Hacker News
date: 2026-12-22
fetch_date: 2026-12-23T08:03:26.930295
---

# Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes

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

# [Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html)

**Swati Khandelwal**Dec 22, 2026Vulnerability / Data Breach

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhYsnUafazldnm0KvACdYa1j1dkDtOmE7EguDRizQUmBKF4P2r0DjapJt5TB7rGNJuAjN-doRBrBfqETVXq-xqOHAX6A1oXjhYut83Veoa3IND-VVjbKM3SF7QJ2uFZVKwL-YjwgsQ6M1mnG11ydemCZUgDh0dPdv1TQRsaDpPEdsrD6yEhFAZStN5a-UM/s1700-nu-rw-lo-l85-e365/www.jpg)

The **World Wide Web Consortium** (W3C), the web standards organization, has reset every account password after an attacker broke into its network through its public HTML validator and copied its store of hashed account passwords, the organization said yesterday.

The attacker got in late last week and moved through internal systems for 32 hours before being cut off.

The attacker also read or copied several staff and board mailboxes, and member records, internal documents, and source code were within reach.

The flaw is in the **Nu HTML Checker**, the open-source software behind the validator, which organizations can also run as their own web service.

Its maintainers released a fix today and told anyone running the checker as a web service to upgrade and to look for signs that their own servers were attacked.

The flaw lets anyone who can send requests to a checker running as a web service run commands on the server, with no login or user interaction needed, the maintainers said in their [security advisory](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr). They rate it critical, with a CVSS score of 9.8. The flaw is tracked as **GHSA-h42g-x9f9-rgvr** and has no CVE identifier.

The fix is in version 26.12.22. Running commands needs a Saxon build that allows its Java extension calls: the Saxon 9.1 bundled in vnu.jar, vnu.war, the npm package and the Docker image does, and so do the Saxon-PE and Saxon-EE editions. The Maven artifact comes with Saxon-HE, which refuses those calls, so an attacker there can read files on the server but not run commands.

The attacker used the flaw to run commands on the validator's servers, then moved deeper with SSH keys and system passwords found along the way, including credentials the configuration and backup systems rely on, the organization said in its [incident report](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/).

That gave the attacker read access to many of its servers, its configuration management system and its source code repositories. An alert about an access token the organization had not created led to the discovery the next day, and the attacker's access was cut off that same day.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The copied directory is the one that stores account credentials, and the organization has not said how many password hashes it held. "Passwords are not stored in plain text, but hashes can be attacked offline," the report says.

The attacker searched the stolen mail for payment, banking and cryptocurrency terms, which the organization takes as a sign of a financial motive. Some of the messages relate to invoices and bank transfers, as does ordinary business mail. The organization has found no evidence to date that this information has been misused.

Everything the attacker could read is treated as exposed: internal databases holding member and participant records; internal documents and support tickets, some of which are restricted to members and the board; source code; configuration; and the credentials that its servers use to communicate securely with each other.

The organization verified that its specifications and published documents were unchanged and found no evidence that the attacker sent email from its systems.

Every account holder now needs a new password. The organization recommends:

* Set a new password through the [account recovery page](https://www.w3.org/account/recover/), and change it on any other service where it was reused.
* Confirm any message that appears to come from the organization and asks for an urgent payment or new bank details through a channel you already trust.
* Watch for phishing that quotes real conversations: the organization never asks for a password by email.

"The attack spread because a single compromised public service could reach too much of our internal network, and because some long-standing credentials gave broad access," the report says.

In response, every credential its systems use is being replaced, from database passwords to TLS certificates, and the affected servers have been cleaned or rebuilt. The organization plans to isolate services that process content from the internet, harden its backup and configuration systems, move secrets into a dedicated secrets manager and add alerting that catches unusual activity within minutes.

The validator and five other checking services remain offline, according to their [service status](https://status.w3.org/incidents/rldclvrkyfxb) pages. The validator will stay down until the fix is in place and the service runs in a more isolated environment.

### What Self-Hosted Checker Operators Should Do

The flaw that let the attacker into W3C comes down to how the checker service handled schemas, the rule files it checks documents against. The service fetched and compiled any schema a request named.

A Schematron schema could then call Java functions through the bundled Saxon component, including the function that runs system commands, and could also read files on the server, the advisory says.

Version 26.12.22 closes the route: the service now accepts only the schemas it loads at startup from its presets file and its built-in checkers, Schematron support has been removed, and Saxon is no longer bundled or declared as a dependency.

Exposure before the fix depends on how the checker runs:

| Deployment | E...