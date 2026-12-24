---
title: DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers
url: https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html
source: The Hacker News
date: 2026-12-23
fetch_date: 2026-12-24T08:05:44.006484
---

# DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers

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

# [DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers](https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html)

**Swati Khandelwal**Dec 23, 2026Vulnerability / Network Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgKSCynIuNbXm-43phJhhIp1x-kJKrVoGSNt_cBiygzxv_7lkYzNb973NSjSIv6HBkVp0A03EjYpmtiGQmeyyBoMALYS4nttM1XGqFHudwQACBZfXQEfxN9AIrVfCT5Wv5h-Y8Oa1p4vgDsK8Ee8The2CFaTg97P98VB3xEAxUMPKGmoDyDgAzNbJolW2I/s1700-nu-rw-lo-l85-e365/dnssec.jpg)

A flaw in **DNSSEC** validation allowed three widely used DNS resolvers, BIND, Knot Resolver, and PowerDNS Recursor, to return forged addresses for nonexistent names and mark the answers as authenticated.

An attacker needed only a DNSSEC-signed domain of their own to make a vulnerable resolver serve forged answers for nonexistent names in the parent zone above it, without intercepted traffic or stolen keys. All four affected projects, Unbound among them, shipped fixes on July 22.

The three resolvers set the Authenticated Data (AD) flag on the forged answers in tests by Palo Alto Networks' Unit 42 and researchers at Purdue University, the University of Texas at Dallas and the University of California, Irvine.

That flag tells client software an answer passed DNSSEC validation, so anything trusting it could have accepted an address the parent domain's operator never published.

**DNSSEC** has a resolver check answers against signatures that each zone's owner publishes. To save queries, a resolver can also reuse a validated, cached proof that a range of names does not exist, answering later queries itself. This feature, called **aggressive synthesis**, is on by default in all four products, the team says, and BIND's maintainer confirms it for the product's synth-from-dnssec setting.

The failure appears where the standards meet. The researchers found it by modeling ten DNSSEC documents using formal verification tools, and their [technical analysis](https://unit42.paloaltonetworks.com/dnssec-insights-acm-ccs-2026/) shows how a signature from a child zone could pass a vulnerable resolver's checks as if it covered a wildcard in the parent zone.

The resolver then answered queries for nonexistent parent-zone names itself, serving the forged address with the flag set.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The demonstrated technique worked only against parent zones that are nonexistent in NSEC records, one of DNSSEC's two denial methods, and left records that already exist intact.

Unbound stopped the basic attack with an error response. One variant still produced a forged answer there, but without the authenticated flag. Two other resolvers the team tested, Technitium and Hickory DNS, returned no forged answer at all.

The team reported the flaw to the four projects in April, and all of them published fixed releases on July 22. The versions below come from each project's own advisory or release notes.

| Product | Tracking ID | Affected, per the project | First fixed | Record |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| BIND 9 | CVE-2026-11721 | 9.11.0 through 9.18.50, 9.20.0 through 9.20.24, 9.21.0 through 9.21.23, and the Supported Preview Edition | 9.20.26, 9.21.24 and 9.20.26-S1 | [security advisory](https://kb.isc.org/docs/cve-2026-11721) |
| Unbound | CVE-2026-44690 | 1.7.0 up to and including 1.25.1, when `aggressive-nsec` is enabled | 1.25.2, with a vendor patch for 1.25.1 | [Unbound advisory](https://nlnetlabs.nl/downloads/unbound/CVE-2026-44690.txt) |
| PowerDNS Recursor | CVE-2026-52688 | Up to and including 5.2.11, 5.3.8 and 5.4.3 | 5.2.12, 5.3.9 and 5.4.4 | [PowerDNS advisory](https://doc.powerdns.com/recursor/security-advisories/powerdns-advisory-2026-10.html) |
| Knot Resolver | None issued | No full list published. Version 6.2.0 was vulnerable in the team's tests | 5.7.7 and 6.4.1 | [release announcement](https://lists.nic.cz/hyperkitty/list/knot-resolver-announce%40lists.nic.cz/thread/UZVJOPBAR2O2G7RF73KOKAQ4I66DLBOG/), [release notes](https://www.knot-resolver.cz/2026-07-22-knot-resolver-6.4.1.html) |

The Internet Systems Consortium (ISC), which maintains BIND, says no workaround is known, and the other projects list none. Its advisory also names no fixed release for the older 9.18 branch.

The researchers' advice is to update and keep DNSSEC validation on.

One fix is easy to miss. "The Knot Resolver fix has no CVE identifier," the team wrote, so an update process keyed to CVE alerts has nothing to match those releases against.

CZ.NIC, Knot Resolver's maintainer, documented the corrections in both the 5.x and 6.x branches, and neither announcement carries an identifier either.

Distribution packages lag in places as well. As of publication, Debian's security tracker lists the Debian 12 build of PowerDNS Recursor as vulnerable in its [Recursor entry](https://security-tracker.debian.org/tracker/CVE-2026-52688), and Debian stopped updating that package. Its [Unbound entry](https://security-tracker.debian.org/tracker/CVE-2026-44690) lists the Debian 12 builds as vulnerable too, while Debian 13 ships fixed packages for both.

"We are not aware of any active exploits," ISC said when it disclosed the flaw on July 22, and the account the researchers published this week reports no attacks either. As of today, none of the three CVEs appears in CISA's [KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), the U.S. government's list of flaws known to be exploited.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-assistance-gif2)

How many unpatched resolvers remain is unknown. On May 1, before the fixes, the team found that 3,742 of the 62,618 validating open resolvers it examined, about 6%, used the caching feature the attack needs. The scan did not test whether any of them could actually be poisoned.
...