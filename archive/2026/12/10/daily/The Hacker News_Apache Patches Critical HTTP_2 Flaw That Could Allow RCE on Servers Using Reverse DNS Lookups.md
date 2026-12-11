---
title: Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups
url: https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html
source: The Hacker News
date: 2026-12-10
fetch_date: 2026-12-11T17:21:12.775817
---

# Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups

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

# [Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups](https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html)

**Swati Khandelwal**Dec 10, 2026Web Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEizbcgvT0HbNCK8hbkqNZig1G3HSdMa1JyrbYhN8w2rAHPAbpW2hJdwZui-jEFUYkFuusJ6uZ-nSWfBvbElzy9w5N-KHINde1nJ4nvAKcEuEomsom8qTIKJBFUs9ZPUMUlEIDjRlzPjsJGNFh-7QPmhIMNiioObm_uDFsA1xetMlXtYQFuEbGDc98SgU-Y/s1700-nu-rw-lo-l85-e365/apache-server.jpg)

A critical flaw in **Apache HTTP Server**'s HTTP/2 module allows a remote attacker to corrupt the server's memory, crash one of its child processes, and potentially lead to remote code execution.

Only servers that have HTTP/2 turned on and that perform reverse DNS lookups of a client's address are affected. Version 2.4.72, released yesterday, fixes the flaw.

The Apache Software Foundation disclosed the flaw, tracked as **CVE-2026-137827**, yesterday, as part of a release that fixes 14 security flaws in all. It is the second critical flaw disclosed in the server's HTTP/2 code in four weeks.

The bug affects versions 2.4.17 through 2.4.71, a range that spans more than a decade, and it sits in mod\_http2, the module that handles HTTP/2 traffic.

HTTP/2 allows a client to send multiple requests in parallel over a single connection, and the module fails to coordinate that parallel work when requests reach a resource that causes the server to look up the hostname associated with the client's IP address. That failure can corrupt the heap, the memory the server uses while it runs.

"Only servers with HTTP/2 enabled in a configuration which performs reverse DNS lookups of the client address (such as "Require host" or "HostnameLookups On") are affected," the project's advisory says.

Neither behavior is on in the server's default configuration. The server offers only HTTP/1.1 until a Protocols line adds HTTP/2, as the [module documentation](https://httpd.apache.org/docs/2.4/howto/http2.html) explains. The HostnameLookups directive, which turns a client's IP address back into a host name for logging, ships set to Off.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

A server can still make the lookups with that directive off. An access rule such as Require host triggers a reverse DNS lookup on the client's IP address regardless of the HostnameLookups setting, according to the [authorization documentation](https://httpd.apache.org/docs/2.4/mod/mod_authz_host.html), so the global setting alone does not put a server in the clear.

Upgrading to 2.4.72 is the fix the project recommends in its [security advisory](https://httpd.apache.org/security/vulnerabilities_24.html?idU=1). Every release of the standalone mod\_http2 module published on GitHub is affected as well. The advisory names no fixed standalone release, and the module's separate GitHub repository was archived by its owner in June.

Administrators who get the server from a Linux distribution should watch for their vendor's own advisory on CVE-2026-137827. At the time of writing, Debian's [security tracker](https://security-tracker.debian.org/tracker/CVE-2026-137827) showed a fixed package for Debian 12, 2.4.72-1~deb12u1, while its Debian 13 package was still listed as vulnerable.

The advisory lists no interim workaround. By its own conditions, a server with HTTP/2 turned off is outside the path to this flaw. Several of the 13 other bugs fixed in the release sit outside HTTP/2, so turning the protocol off is not a substitute for the upgrade.

Removing a Require host rule to stop the lookups also removes an access control, so it needs an equivalent rule in its place first.

The flaw was reported to the project on November 24 by Bartlomiej Dmitruk of striga.ai. No public exploit code and no report of attacks using the flaw had surfaced in the sources reviewed at the time of writing.

A second fix in the release also carries a potential risk of code execution.

CVE-2026-130807, rated important, is a use-after-free bug in mod\_ssl. An unauthenticated client can use it to crash a child process, and possibly to run arbitrary code, by sending a TLS protocol error on an HTTP/2 connection that still has requests underway.

That flaw does not depend on reverse DNS lookups. It was found separately by Simon Scannell and Anthony Weems of Google Cloud Vulnerability Research and by Adam Kues of Assetnote.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

Other fixes in the release close weaknesses in authentication and access checks, among them a per-location authentication bypass involving HTTP/2 and TLS, race conditions in cached authentication, and an LDAP authorization error.

CVE-2026-119618, the critical flaw fixed on November 11, was also present in mod\_http2 and could allow an attacker to run code without logging in on servers with HTTP/2 enabled. The project credited Anthropic's OSS Scanner and Google Cloud Vulnerability Research with finding [the November flaw](https://thehackernews.com/2026/11/critical-apache-http2-flaw-could-let.html).

Dmitruk was also one of the finders of [an earlier flaw](https://thehackernews.com/2026/05/critical-apache-http2-flaw-cve-2026.html) in the server's HTTP/2 handling, fixed in May.

Netcraft's [November survey](https://www.netcraft.com/blog/november-2026-web-server-survey) of the web server market counted Apache on about 2.66 million web-facing computers, 16.77 percent of those measured. How many of them run an affected version in a configuration that meets both conditions is not known.

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclu...