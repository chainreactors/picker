---
title: Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI Tokens
url: https://thehackernews.com/2026/12/hackers-breach-julia-programming.html
source: The Hacker News
date: 2026-12-16
fetch_date: 2026-12-17T07:59:34.174815
---

# Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI Tokens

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

# [Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI Tokens](https://thehackernews.com/2026/12/hackers-breach-julia-programming.html)

**Swati Khandelwal**Dec 16, 2026Supply Chain Security / DevSecOps

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiSHqJ0jdjxMRu4XuG_ZuD3aYntaHlWX1Hr1r7T2bGzP1FY4_ajG9ErsDPdKarGoz3wKTVsniEiPxJ3_CzerwtSF4lfDJrwHiTHKW_p5Pplu4O0SXn2PtBlMTXG8ThJ9QuhYXhZ3jRkPrdCm3NE2jR35EK8GSy7ka3LvGCKd2p-H2kYFhZSr994rc0k2Wg/s1700-nu-rw-lo-l85-e365/julia.jpg)

Attackers stole live secrets from the continuous integration (CI) systems that build and ship the **Julia programming language**, including 4 AWS access keys and 2 PyPI publishing tokens, the project's maintainers disclosed this week.

The access issue has been mitigated, and the maintainers do not believe users need to take any action.

The project's own checks have turned up no tampered artifacts and no malicious releases of the Python packages those tokens could publish, but gaps in its logging mean the theft of package server access logs cannot be ruled out.

It is the second compromise of the project's CI secrets this year, and it spread because a sealing key exposed in the earlier incident was reused for ecosystem-wide secrets and leaked again.

Julia is an open-source language whose project says has been downloaded more than 100 million times.

The trouble surfaced on the day of the disclosure, when the security team at **turbopuffer**, a vector-search company, reported that an IAM user from the project's AWS account had tried to access the search company's systems, the [security advisory](https://discourse.julialang.org/t/security-advisory-no-user-action-required-wide-scale-compromise-of-ci-secrets/143871) says.

That user was used only for testing CI scripts, and the repository in question contained an accidentally checked-in copy of the key that seals its own CI secrets.

Scanning for other leaks then turned up the bigger problem. The sealing key for Julia's base CI, the same key compromised in May through an arbitrary code execution issue found by security researchers, had been reused for ecosystem-wide secrets and had leaked in the output of a SciML benchmarks repository.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The team had been "under the mistaken impression that these keys were separate," the advisory says.

That earlier compromise forced the project to halt all CI services when it was disclosed on June 11, with the maintainers saying at the time they had "no evidence of any malicious activity." All signing secrets were rotated by July 3, according to the [June disclosure](https://discourse.julialang.org/t/psa-all-ci-services-temporarily-halted/137559).

These are the live secrets the attacker obtained, since revoked, and what the project's logs show about each:

* **4 AWS IAM access keys**: CloudTrail recorded 154 to 205 attempted API calls on each, mostly attempts to collect data or run inference on AWS Bedrock. Nearly all failed against narrowly scoped permissions.
* **2 PyPI publishing tokens**: live tokens for the enzyme-ad and enzyme-jax package accounts, which logs show were never used.
* **1 SSH deploy key**: used to create branches with GitHub Actions scripts in the SciMLBenchmarksOutput repository and to attempt privilege escalation, which the team believes failed, apart from the theft of the repository's Codecov upload token.
* **1 Cloudflare R2 access key**: broad enough, in theory, to overwrite artifacts served from Julia's package servers. Logs cannot show whether it was tried, a comparison with the upstream S3 store found no differences, and Julia checks every downloaded artifact against a tree hash before unpacking it.
* **The package server HLL key**: a secret used to hash the IP addresses in package server logs. It can confirm that a given IP address matches a stored hash, not reverse one, and the project is still deciding how to respond to its exposure.

Beyond that list, the attacker obtained a number of secrets that had already been revoked, and tried a leaked JuliaHub token that had already expired.

One of the AWS keys could also have reached the SciML documentation site, with no sign that it was used, and nothing indicates that the stolen Codecov token was used to falsify coverage reports.

The PyPI tokens could have been used to publish new releases of both Python packages. But the long-lived token had been out of use since a June [migration pull request](https://github.com/EnzymeAD/Enzyme-JAX/pull/2516) changed how releases are pushed, one of the packages' maintainers wrote in a follow-up, and PyPI's security logs show no suspicious activity.

Whether anyone copied the package server logs is the open question. One of the AWS keys could read their raw storage, and while the team considers theft unlikely, its logging cannot settle the point: "we cannot exclude the possibility that package server access logs may have been exfiltrated," the advisory says.

Those logs hold request IP addresses and usage statistics from the past 30 days, and no other user data. The advisory does not say when the malicious access began.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

The project has also revoked a GPG signing key and asked Apple to revoke a code signing certificate, both of which were carried over from its base CI. It had moved to signing new binaries with a different certificate but had not revoked the old credentials, since the May intruder was a known, cooperating security researcher and the risk of misuse seemed small compared to the disruption to installed copies. This actor appears malicious, and that changed the calculation.

The revocations are why older versions of Julia can start failing signature checks, and some operating systems may refuse to launch them, depending on their settings.

The maintainers recommend mo...