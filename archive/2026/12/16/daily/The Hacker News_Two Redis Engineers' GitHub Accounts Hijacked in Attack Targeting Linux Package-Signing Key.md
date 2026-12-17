---
title: Two Redis Engineers' GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key
url: https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html
source: The Hacker News
date: 2026-12-16
fetch_date: 2026-12-17T07:59:34.411173
---

# Two Redis Engineers' GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key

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

# [Two Redis Engineers' GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html)

**Swati Khandelwal**Dec 16, 2026DevSecOps / Supply Chain Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiGpmyzpZyNcGiLDkBYMkaN6kEH9F7bV9PVlaW5qnR2uEbzAVM35yelmO4WLp3HLTXSQcP7WYtQ0F0FWClLQMJBTW3Seqgd2dnIw6CbAFF6UGeuLj8NR6TbhWi7QNhzAkdscYsqeHg_BXe8fHGr7RB5zW8Pz1MeKINdNSobhcv-v-wCz9ALAhX1QwWsDpQ/s1700-nu-rw-lo-l85-e365/redis-breach.jpg)

An attacker used two **Redis** engineers' GitHub accounts on Monday to push secret-dumping workflows to nine of Redis's code repositories, according to two security firms. Redis confirmed the attack on December 16.

Two of those workflows reached for the part of Redis's build system that holds the key used to sign its Linux software packages.

The attacker did obtain secrets. In a [statement](https://redis.io/blog/security-incident-redis-development-systems-122026/) published December 16, Redis said the malicious workflows exposed credentials in its internal repositories, and that the attacker separately retrieved backup data from 26 customer databases. No tampered software release has turned up. Redis says it has found no confirmed tampering of its packages or container images in the records reviewed so far, and that its release review continues.

Redis now traces the intrusion to December 13, the day before the pushes, when the attacker gained access to a service the company uses to manage software test results and, later that day, used a compromised access key to read stored credentials. The statement does not say how that first foothold was gained, and it attributes the repository pushes to compromised GitHub tokens rather than naming any engineer's account.

### Why a Benchmarking Tool Put the Signing Key in Reach

GitHub Actions runs a project's build jobs and hands each job the stored secrets it is allowed to see, and anyone who can write to a repository can add a new job.

StepSecurity, a security company that reconstructed the incident from GitHub's public records, traced the most serious exposure to memtier\_benchmark, a load-testing tool Redis maintains and ships through the same package servers as the Redis server itself.

That tool's December 8 release ran a signing job in an environment named Build that loaded the private key for the packages.redis.io APT indexes. The environment limited neither which code branches could use it nor who had to approve it, so a job on a throwaway branch could call it, and both of the attacker's workflows in that repository requested it.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The key is the one Redis's [install instructions](https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-redis/install-redis-on-linux/) tell Debian and Ubuntu users to trust, and it signs the index that tells the system a package is genuine.

Copying it alone would not let an attacker serve a fake package. That would also require write access to the storage behind the repository, and if the key left the build system, Redis would have to issue a new one for every user to import, as the researchers set out in their [technical analysis](https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline).

Across the nine repositories, the attacker pushed 27 commits in about 15 minutes: one harmless probe, then 26 secret-dumping workflows. Each read every secret its job could see and either printed it to the public build log, hex-encoded so GitHub's masking did not catch it, or wrote it back into the repository. None of the payloads sent data to an outside server.

Aikido Security, the application security firm behind the [initial disclosure](https://www.aikido.dev/blog/redis-github-accounts-compromised), says the secrets the workflows could read include Amazon Web Services keys, two GitHub App private keys, a publishing token for the jsonpath\_rs software library, and tokens for OpenAI and Claude Code.

A second account cycled the same branch three times in the Redis Cloud Terraform provider without pushing a workflow, and a tag push from it started that provider's version 2.21.0 release during the window. The firm reviewed that release and found its changes routine. Who pushed the tag is not known.

What actually ran is harder to pin down. The attacker's workflow survives in a single repository, with a single run that records no jobs, and the run numbers show four earlier runs that were deleted.

The firm assesses that the workflows probably ran and the attacker probably obtained the secrets, on four points, though it found no record of secrets leaving GitHub and no dump landing on any branch.

Redis's statement settles part of that. In its internal repositories, the company says, the workflows did expose credentials in job output and in some cases wrote them to files. The credentials reachable from the nine public repositories it describes as at risk, and says it has rotated.

### What Redis Users Should Do Now

Both firms say to pause automatic upgrades rather than assume tampered releases, and to pin what is already installed.

1. Pin Redis packages, container images, and the Terraform provider to versions released before December 14, and inventory anything installed since.
2. Because a version number alone will not catch a file swapped under the same name, pin package checksums or install from your own mirror, and pin images by digest.
3. If you run the official Redis 8.2, 8.4, 8.6 or 8.8 images, note that they build the Search, JSON and time-series modules from GitHub tags that are not write-protected, so a moved tag would reach them on the next rebuild. The redis:8 and 8.10 images use a checksum-pinned archive instead.
4. Watch the signing key's fingerprint for any change, and verify any replacement through a different channel than the one it repl...