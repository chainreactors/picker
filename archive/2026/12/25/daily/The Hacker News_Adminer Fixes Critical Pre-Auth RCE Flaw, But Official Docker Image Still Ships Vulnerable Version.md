---
title: Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version
url: https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html
source: The Hacker News
date: 2026-12-25
fetch_date: 2026-12-26T07:58:40.006847
---

# Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version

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

# [Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html)

**Swati Khandelwal**Dec 25, 2026Vulnerability / Container Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg4_uLFVbjp6P29XsMAVt0_R4fy1GGIyRG9a9A2hFbsKmWBT2NnxnsK8z_hpKmHVKEHUpy09oy04-sEbEl1Tp1ZhZ4GBCow-MRTiLsZUMuv4N__gfyuV7LkE1CzkHgOhvJqAtM64n65GGNxcxbVIlNJPhT-bv3OrrUGJ9U1x04ZqehnwFjHUPrhv9AJARY/s1700-nu-rw-lo-l85-e365/adminer.jpg)

**Adminer** has released version 6.3.4 to close a critical flaw that allowed a visitor without an account to run code on the web server via the login page.

The attack goes through the database management tool's PostgreSQL connection code. Its maintainer rates the flaw 9.8 out of 10 in a security advisory published today and says the official Docker image is affected as it ships.

Updating the usual way is not yet enough for Docker users. Shortly after 3:30 p.m. UTC today, the image's latest tag still pointed at 6.3.2, an affected release whose standard build installs the driver the attack needs.

The current tags were pushed last week, before the fix existed. Docker Hub counts more than 100 million pulls of the image, a figure for downloads rather than running copies.

No attacks on real installations had been publicly reported by publication time, though the advisory includes a working proof of concept.

The flaw lies in the order in which Adminer does its work. It opens a connection to the database server that a visitor names before checking the login, and the password is checked only afterward, so a strong password does not block the attack.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

A NUL byte, a character that marks the end of a text string, placed in the database name does the rest. PHP cuts the connection string at that byte and a closing quote is lost, so the user name the visitor typed is read as connection options, according to the [security advisory](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p).

One of those options makes OpenSSL load a file as a program library, and the visitor sends that file in the same request. In the published test, the uploaded file ran a test command as the adminer account inside the official image.

Version 6.3.1 added a NUL check to the plain pgsql driver, but the PDO variant had none. A request parameter lets a visitor pick the PDO path even where both are installed. Version 6.3.4 puts the check in the shared PDO code, which the advisory says covers every PDO driver.

Every Adminer release through 6.3.3 is in the affected range. The published attack needs four things to be true: the pdo\_pgsql driver is present, the web server can open a connection out to a host the attacker controls, the temporary directory allows programs to run, and OpenSSL 3.x with engine support is in use.

Both official 6.x Docker builds install that driver. The advisory reports the attack shown on the 6.3.3, 6.3.2, 5.4.2, and 5.0.6 images and, with 6.3.3, on Debian 13 under Apache with mod\_php and under nginx with PHP-FPM.

An organization that uses Adminer only for MySQL can still have the PostgreSQL driver installed. Whether the driver is present depends on the PHP runtime, not on which database the team uses.

Code run this way runs as the web server's account, not as root. In the Docker image, that account owns the web directory, so an attacker could change Adminer itself and collect the database logins entered into it, the advisory says. No escape to the Docker host has been demonstrated.

The flaw had no CVE number as of publication time. It is tracked as **GHSA-ppcf-545x-q33p** and, on the Packagist registry, as **PKSA-spqx-vywz-bqz9**, and it was reported by a researcher credited as thecasual.

The same release separately fixes **GHSA-g58q-jvwr-x3pg**, a flaw in which importing a database dump could execute text from a table row as the administrator's own SQL on MySQL and MariaDB.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-assistance-gif2)

What to do depends on how Adminer runs:

1. Replace the deployed PHP file with the [6.3.4 release](https://www.adminer.org/) or later, and look for any old copies kept under other filenames. The 5.x line is inside the affected range, and the project listed no fixed 5.x release at publication time.
2. Until the update is in place, limit who can access the login page at the network or web server level. "The login-ip plugin does not stop it," the advisory says, and it lists HTTP authentication in front of Adminer and blocking requests with %00 in the query string as options it has not tested.
3. On Docker, confirm the application version inside the running container and recreate the container rather than only pulling, because the [tag listing](https://hub.docker.com/_/adminer/tags) and the official [build manifest](https://github.com/docker-library/official-images/blob/master/library/adminer) still mapped latest to 6.3.2 at the time of the check.
4. Search web access logs for requests where the db parameter carries %00 and the user name carries sslkey, then trace the maintainer's own tests left.
5. Treat the update as a first step where a login page was exposed. Patching does not undo earlier tampering, so compare the deployed files with known-good copies and change database logins that were created during an installation that may have been tampered with.

Flaws that fire before Adminer's login check have piled up this year. July brought an unauthenticated code execution flaw through the Microsoft SQL Server driver, whose severity vector today's advisory reuses, and September brought two pre-authentication server-side request forgery flaws in the Elasticsearch and ClickHouse drivers, per the project's [advisory record](https://packagist.org/packages/vrana/adminer/adviso...