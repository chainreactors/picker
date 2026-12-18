---
title: PHP Patches 5 Critical Flaws, Including Decades-Old Command Execution Bugs in Its Apache Module
url: https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html
source: The Hacker News
date: 2026-12-17
fetch_date: 2026-12-18T07:28:57.028545
---

# PHP Patches 5 Critical Flaws, Including Decades-Old Command Execution Bugs in Its Apache Module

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

# [PHP Patches 5 Critical Flaws, Including Decades-Old Command Execution Bugs in Its Apache Module](https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html)

**Ravie Lakshmanan**Dec 17, 2026Vulnerability / Web Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj7QWWGqVzgF1nnUysosOC70rkq1t7ofPa8FucF11EyTyp0gZjR0SnWL8nNr4wrVlVG5by0V7kLjEAjudyY9mu-3S9autb4snU0Pc3zljimFyNo6C-gkd3ntz6RoLi8-FlFlHScYQPr6N8L4idMn_5VrQO7KUGstBMxn_WE2tuEih8k-jFXVubRwQzN0ogO/s1700-nu-rw-lo-l85-e365/php-rces.jpg)

The PHP development team has fixed 15 security flaws across all supported versions of the language, five of them rated critical. Two of the five have been part of PHP's Apache module since 2003 and 2005, according to the advisories published today.

Where a server's setup allows it, each of the two lets an attacker without an account crash a worker process, and command execution has been demonstrated through both.

The fixes are in PHP 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1. "The issues rated CRITICAL require either non-default configuration or uncommon setups," the security team said yesterday, and none of the advisories report attacks using the flaws.

These are the five critical and three high-severity vulnerabilities, along with the project's CVSS 4.0 scores and the conditions required for exploitation:

* **[CVE-2026-151070](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph)** (CVSS score: 9.3) - An SQL command injection vulnerability that can allow an attacker to change the SQL statement that the application runs, and read or modify data in the database and bypass checks that are implemented in SQL. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-150630](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r)** (CVSS score: 9.2) - A use-after-free vulnerability that can allow an attacker to leverage a reachable application path to cause memory corruption, disclose process memory, or execute arbitrary code with the Apache worker's privileges. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-151113](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q)** (CVSS score: 9.2) - A use-after-free vulnerability that can allow an attacker to cause a denial-of-service and potentially execute arbitrary code with the worker's privileges. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-150691](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m)** (CVSS score: 9.2) - An incomplete cleanup vulnerability that can cause memory corruption after a process is terminated during a compilation. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-128988](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)** (CVSS score: 9.2) - An operating system command injection vulnerability that can allow an unauthenticated attacker to run arbitrary commands with the privileges of the PHP process. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, 8.6.1)
* **[CVE-2024-8928](https://github.com/php/php-src/security/advisories/GHSA-626f-5vcj-8h2p)** (CVSS score: 8.7) - An uncontrolled resource consumption vulnerability that can allow an unauthenticated remote attacker to make repeated requests that causes startup to fail and leave PHP temporary files on disk, exhausting disk space or available inodes. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-150185](https://github.com/php/php-src/security/advisories/GHSA-m3cg-vcm6-v2vc)** (CVSS score: 8.7) - An incomplete cleanup vulnerability that can allow an unauthenticated attacker to hang every worker thread and make the application unavailable until the server is restarted. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-150739](https://github.com/php/php-src/security/advisories/GHSA-2cjx-4p9f-p5vq)** (CVSS score: 8.2) - An allocation of resources without limits or throttling vulnerability that can allow an unauthenticated attacker to keep a PHP worker at full CPU load for a long time, or to make PHP reach the hard memory limit, causing the PHP process to terminate. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)

Both Apache bugs affect only servers that run PHP within the Apache worker process, the setup known as mod\_php. PHP-FPM and PHP-CGI do not use the affected request handling.

The first, **CVE-2026-151113**, lets Apache start a second PHP request inside one that is still running, which frees memory the original request keeps using, the project's [security advisory](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q) says.

In the demonstrated attack, a malformed upload request causes Apache to serve an error page that PHP then handles, and commands are run with knowledge of the server's memory layout.

"A complete remote exploit is considered feasible," the advisory says, though the demonstrated approach still needs a way around address randomization, the protection that shuffles where code sits in memory. The bug was introduced in code released in 2005.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The second Apache bug, **CVE-2026-150630**, corrupts memory when a script pulled in through virtual() or server-side includes is cut off mid-run, for example by a fatal error or a closed connection.

Command execution was demonstrated in a controlled application with standard memory protections enabled, a [second advisory](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r) says, and the code dates to a 2003 release.

The two injection flaws sit in the escaping functions that applications use to make user input safe for a shell or a database. Where a legacy character set is in play, code that follows the documented pattern can still be attacked.

Where PHP or the system shell uses a legacy multibyte locale such as GBK, Big5, or ...