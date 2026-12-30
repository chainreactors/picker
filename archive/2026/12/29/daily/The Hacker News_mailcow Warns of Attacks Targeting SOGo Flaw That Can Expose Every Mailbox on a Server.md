---
title: mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server
url: https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html
source: The Hacker News
date: 2026-12-29
fetch_date: 2026-12-30T08:53:24.613707
---

# mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server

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

# [mailcow Warns of Attacks Targeting SOGo Flaw That Can Expose Every Mailbox on a Server](https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html)

**Swati Khandelwal**Dec 29, 2026Email Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjh4BX9q6Jz3hyxZIjIFXE-MRS7Q6RVLKRZcXECjjdgqyTbzWxtxlRWHXUYRoXCrxuyjeWHYDdzX26BQSa75vnjXBUrpTp0BfsN_PQu14r0v4DG-xEpDutPMglLcSMd_CQfnN9UDPSYp84KHLZQG_sqNGn__czMc6tEUSoPhuyHigNYVkL3v-AzksQi2vI/s1700-nu-rw-lo-l85-e365/mailcow.jpg)

Attackers are exploiting a flaw in **SOGo**, the webmail and calendar service that the open-source mail server suite mailcow turns on by default, the project warned yesterday after receiving reports of attacks.

The bug lets anyone read files inside the SOGo container without signing in, and it says the information in those files can give access to every mailbox on the server.

The only release with the fix is mailcow 2026-12b, published yesterday. Administrators who installed this month's earlier updates, 2026-12 on December 16 and 2026-12a on December 17, need to update again, because neither contains it. Older installations running SOGo fall under the same warning, which names no oldest affected version.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

A version check will not show the gap, because both the vulnerable and the patched builds ship SOGo 5.12.14. The difference is in two container images.

| Service | Through 2026-12a | In 2026-12b |
| --- | --- | --- |
| sogo-mailcow | `ghcr.io/mailcow/sogo:5.12.14-1` | `ghcr.io/mailcow/sogo:5.12.14-2` |
| dovecot-mailcow | `ghcr.io/mailcow/dovecot:2.3.21.1-6` | `ghcr.io/mailcow/dovecot:2.3.21.1-7` |

The [release notes](https://github.com/mailcow/mailcow-dockerized/releases/tag/2026-12b), titled "Critical security update, please update now," give the steps, with two options for servers that cannot update yet:

1. Update to 2026-12b by running `./update.sh` from the `mailcow-dockerized` directory. The [update guide](https://docs.mailcow.email/maintenance/update/) covers the script's options.
2. If `DOVECOT_MASTER_PASS` is set by hand in `mailcow.conf`, change it after updating and apply the change with `docker compose up -d`, as the [master-password guide](https://docs.mailcow.email/manual-guides/Dovecot/u_e-dovecot-static_master/) shows. A password that was never set needs nothing: mailcow generates a new internal credential every time Dovecot restarts.
3. If updating must wait, either set `SKIP_SOGO=y` in `mailcow.conf` and run `docker compose up -d`, which turns off webmail, CalDAV, CardDAV and ActiveSync, or create `data/conf/nginx/site.sogo-workaround.custom` with the project's rules below and run `docker compose restart`.

The three nginx rules, copied from the release notes:

`if ($request_uri ~* "^[^?]*(\x5c|%5c|%255c|%00)") { return 403; }`
 `if ($request_uri ~* "^[^?]*(/|%2f|%252f)(\.|%2e|%252e){2}(/|%2f|%252f|;|\?|$)") { return 403; }`
 `if ($request_uri ~* "^/*[^/?]*(%2f|%252f)") { return 403; }`

One webmail bug can reach every mailbox because of how mailcow wires SOGo to the mail store. SOGo gets an internal master credential for Dovecot, the server that keeps the mail, and Dovecot [master users](https://doc.dovecot.org/main/core/config/auth/master_users.html) can sign in as any mailbox. That, the project says, is the route from stolen files to opened mail.

The project's [code changes](https://github.com/mailcow/mailcow-dockerized/pull/7866) work at both ends. Two patches from SOPE, the framework SOGo is built on, check resource names and paths and correct URL decoding. The same update accepts the generated master credential only from localhost and the SOGo container.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-breach-aid-gif3)

A master password set by hand in `mailcow.conf` keeps its old, wider reach, which is why changing it is a separate step. The maintainer reports that logins, synchronization and filtering kept working on two test servers, and that the internal credential was rejected from outside.

Both SOPE patches show December 9 dates on GitHub, 19 days before they shipped in 2026-12b. The fix sat in SOGo's public sources for more than three weeks with no SOGo release, within reach of scanners, the project says.

Alinto, the company that maintains SOGo, has not shipped these patches in any release: its list of [SOGo releases](https://www.sogo.nu/news.html) still ends at 5.12.14, from November 24. That leaves SOGo servers outside mailcow with no fixed release from the maintainer.

The flaw does not yet carry a CVE identifier. The five SOGo CVE entries published this month all cover older bugs fixed in version 5.12.13 on November 4. Among them is CVE-2026-160955, a path traversal that needs a signed-in user, detailed in a [separate advisory](https://www.vulncheck.com/advisories/sogo-2.0.1-before-5.12.13-path-traversal-via-mail-draft-name) published yesterday.

The release notes do not say what the attack reports contain, how many servers were hit, or whether any mail was read, and they give no indicators for administrators to check logs against. Credit for the report and the nginx rules goes to a researcher using the handle TeamAggroDEV.

SOGo has been a target before: a [zero-click flaw](https://thehackernews.com/2026/10/russian-apt28-breaches-nato-naval.html), CVE-2026-8496, was exploited earlier this year and fixed in version 5.12.8.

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
[*...