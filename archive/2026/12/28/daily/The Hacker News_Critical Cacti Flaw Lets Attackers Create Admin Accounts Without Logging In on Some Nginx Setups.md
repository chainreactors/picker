---
title: Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups
url: https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html
source: The Hacker News
date: 2026-12-28
fetch_date: 2026-12-29T09:00:07.133200
---

# Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups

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

# [Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html)

**Swati Khandelwal**Dec 28, 2026Vulnerability / Server Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgRu1zZP86zhlG2dHeXK22_wWPaHSYJodepm9rMUsV3hpvjcg7yHKThV1zPjuAF2Z6oIavxrQLJpAgGnG_Xv9UDVVdt8Y8LIC55XHKrSi2i9l512JCcTcC4waFiU6H7P8kzcLkxrYGqBInq0PoaSkfVWv57S-MzyF4BXgufqwM1pAIhulBUhefJyb_hYnkp/s1700-nu-rw-lo-l85-e365/1000133272.jpg)

A critical flaw in the Cacti network monitoring tool lets someone with no login create a permanent administrator account, a researcher has found. The bypass works only where nginx hands requests to PHP-FPM without first checking that the requested file exists.

The advisory, published yesterday on the Cacti project's GitHub page, lists versions 1.2.0 through 1.2.31 as affected, scores the flaw 9.8 out of 10, and names no fixed release. Proof-of-concept code is public.

The finding comes from a researcher who uses the handle musicurgy. In lab runs, the bypass created an administrator account on Cacti 1.2.31 installed on Rocky Linux 9 with its packaged web server files unchanged, and on 1.2.31 and the development branch using the PHP configuration text that CentOS Stream ships.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Fedora, AlmaLinux and Rocky Linux 10 were not run, and neither were plugins or the older releases in the affected range. The number of exposed sites is unknown, and the report makes no claim of command execution.

The 9.8 score treats the vulnerable configuration as a given. If the configuration is counted as an extra hurdle instead, the advisory gives 8.1.

Three setups blocked the attack in the same lab: nginx with a file check, PHP-FPM with `cgi.fix_pathinfo=0`, and the EPEL package 1.2.30-2.el9 with its own nginx file.

The report was prepared with AI assistance, and the researcher says Claude was used "to review the source, write the reproducer and draft this report" and that the reproducer and its control run were executed in a private lab.

Cacti skips its login check for a small set of pages, the logout page among them, and it decides which page a request is for from the file name at the end of the path. Where nginx forwards without checking, a request for `/cacti/user_admin.php/logout.php/` runs `user_admin.php` while Cacti sees only `logout.php`, so the login check never happens.

An earlier fix, for the [cross-site scripting flaw](https://github.com/advisories/GHSA-v3j4-242x-4vhx) CVE-2018-10059, pointed the page-name code at its current source, and that source can still carry text from the URL, the advisory says.

The [security advisory](https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g) includes a suggested code change that decides by the file that actually runs, and the attack created no account on a 1.2.31 copy carrying it. No release includes the change, and 1.2.31, released on June 15, remains the latest.

### What to Do Now

Until a fix ships, the defense is configuration. It must cover every nginx server block that can serve Cacti, any default site included. nginx sends a request that matches no server name to the default server for its port, as its [request processing](https://nginx.org/en/docs/http/request_processing.html) documentation explains, and a forgotten default site can therefore end up serving the application.

The researcher warns that this second route can expose a server whose named site is protected, including servers built from the project's install guide. The current [nginx install guide](https://github.com/Cacti/documentation/blob/develop/Install-Under-Enterprise-Linux-LEMP.md) uses a separate document root and checks that files exist, so what decides exposure is the configuration actually running, not the guide text.

1. Limit who can reach the Cacti web interface while you review it. The attack needs only a network path to an affected setup.
2. List every active nginx site that can serve Cacti, including defaults, aliases and shared document roots.
3. Add the advisory's check to every PHP location that lacks one: `if (!-f $document_root$fastcgi_script_name) { return 404; }`. Setting `cgi.fix_pathinfo=0` in PHP-FPM also closed the route in the lab. The setting applies to the whole pool, so test the other applications it serves first.
4. Confirm the result: a request for a missing PHP file returns 404, and protected Cacti pages ask for a login again.
5. Watch the advisory and the Cacti [release page](https://github.com/Cacti/cacti/releases) for a fixed version.

Closing the route does not undo a break-in. The account the bypass creates is an ordinary Cacti user record, so a web server change does not remove it, and it can still sign in until it is disabled or deleted. Reviewing user accounts and their permissions belongs in the same cleanup.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-support-gif1)

The researcher also reports that the same trick shows a monitored device's record, with its SNMP community string, without creating an account. The string works like a shared password for reading the device, so a clean user list does not rule out exposure, and a string that may have been seen should be changed.

A review of public reports found no confirmed attack using the flaw as of today. It also has no CVE identifier yet, which leaves GHSA-qpc4-4j9q-wc9g as the way to track it.

It is separate from the [earlier Cacti flaw](https://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html) reported on November 27. That one was a SQL injection that required the guest account to be enabled and was reported as exploited in the wild, while this one needs no account and depends on the web server configuration.

Found this article interesting? Follow us on [Google News](https://n...