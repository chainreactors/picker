---
title: ARTEX Was Taken Down But 7,596 New Consoles Showed Up Anyway
url: https://thehackernews.com/2026/12/artex-was-taken-down-but-7596-new.html
source: The Hacker News
date: 2026-12-04
fetch_date: 2026-12-05T10:03:01.005972
---

# ARTEX Was Taken Down But 7,596 New Consoles Showed Up Anyway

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

# [ARTEX Was Taken Down But 7,596 New Consoles Showed Up Anyway](https://thehackernews.com/2026/12/artex-was-taken-down-but-7596-new.html)

**The Hacker News**Dec 04, 2026Artificial Intelligence / Security Operations

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh1lhzM9gvAcqTP2VDEeMEavw4YIyevSCWgMsZXCPtHvQuusE_PuootsjsZD48hi1Ribh1612M50OlRLXxPMZfFgjo9DQhkKUQXa7TQ9lZFuBLe5AC9n8yTeTJB98Bu_cap2ks_WWC9TODtv1OtZXZwD-BD39uzkPgKumOvrCTErYt_T2vrNJggsBPZ75s/s1700-nu-rw-lo-l85-e365/MAIN.jpg)

On October 8, 2026, the developer behind ARTEX pulled the project from GitHub and said it would go closed source. By then, security vendors had already tied the LLM-driven penetration testing framework to state-aligned intrusions. Pulling the code was supposed to slow it down.

The opposite happened. [Researchers tracking the framework](https://intezer.com/blog/artex-self-sealing-security?utm_source=the+hacker+news) counted every publicly exposed ARTEX console in Validin crawl data from June 1 to November 24, 2026. They found 8,427 in total, and 7,596 of them first appeared after the repository was gone.

That number matters beyond ARTEX itself. It shows how quickly AI hacking frameworks spread once they are public, why tool-specific defenses go stale, and where security teams should focus instead.

## **What 8,427 consoles tell us**

ARTEX is easy to fingerprint. Operators must host the web console themselves, and every build ships the same favicon. That includes the English translation and renamed forks such as ScopeWeaver and ARTEX-Pro. About three-quarters of exposed consoles sat on the default port, 8787.

Counting those consoles over time shows what the takedown actually did.

* **New consoles per week** went from fewer than 10 in August to between 900 and 1,300 a week after the repository came down.
* **About 4,200 consoles** were online in the final week of the data alone.
* **An English translation** appeared on GitHub the same day the original was removed. By November 24 it had passed 6,900 forks and nearly 18,500 stars. On November 20 it picked up a new fork about every two minutes.
* **Interface language** split 80% Chinese, 19% English and about 1% Korean among consoles with a readable title. This reflects the build that was deployed, which may differ from the operator's own language.
* **Lifespan** varied widely. The median console stayed reachable for 8 days, and 1,458 stayed up for 30 days or more.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjzbulxH-3nQ3TYGZdV1kfZBrhYAZmoBhrU4XqFyoC-z2ySixlsTip77xwmkgkgOugm0fYtGRINFo1qLoMWf11pi1naI-mXlRmOvUIitHn_bd5KxqpilMvBMcavXOphEDq7JFCyKoKbjVH4QQQb7673XGkY3sXrE0vgc7OL88fs0rCmro0qb-v0okJKJNc/s1700-nu-rw-lo-l85-e365/2.png)

ARTEX is also the most widely deployed framework of its kind by a wide margin, even though it is the newest. Using the same favicon method across the same period, the count looks like this.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjENksQYF0bQEVvfBfK06ldO4pwwSRAGaSmhExFdfqizgwp7xfdZaaJYBz3ooIXwbV9nWE4FKpG5tYC7TMw949Y2ob9DyUkbGnKqhCni92wt10WwaABnRAIawZ9R4OyNc-VGiAXFt4CZYJJNkyuoz9wqZtDFU1zsQ20kMK-GzPbqy3Qi-xM5UwfSI14xZ4/s1700-nu-rw-lo-l85-e365/3.png)

Two caveats apply. The count is by IP address, so a console that moves servers is counted twice, and many consoles belong to researchers and red teams. PentAGI and Cairn were also online before the data window began, so their totals run low. Even so, the direction is hard to miss.

## **Why indicator lists fall a fork behind**

When a new framework makes headlines, most teams ask for the same thing. They want hashes, IPs and domains to load into the firewall and SIEM by the end of the week. With ARTEX, that list goes stale almost as fast as it is published.

There is no ARTEX binary to find on a victim's machine, because the framework runs on the attacker's server. [ReversingLabs](https://www.reversinglabs.com/blog/threat-researchers-notebook-detection-strategies-for-artex-and-related-forks) analyzed 184 operator builds from 11 forks and found agents rotating user agents with each spray burst and replacing blocked IPs within minutes. And ARTEX has company. PentAGI, CyberStrikeAI, Cairn and HexStrike AI follow the same pattern, so a defense built around one name misses the others.

Published indicators are still worth running against historical logs. They just make a weak foundation. The behavior is what carries over from one fork to the next. Sign-in attempts spaced at exact one-second intervals, an application granting itself new credentials, a webshell in a web directory or a remote access tool launched by a valid account all look the same whatever the framework is called this month.

**A more durable habit**, as [one SOC veteran recently argued](https://intezer.com/blog/from-breached-to-noticed?utm_source=the+hacker+news), is to treat every new vendor report as a prompt for two checks.

1. **Were we hit?** Hunt for the behaviors the report describes, going back at least to August 2026, when the [FBI](https://www.ic3.gov/csa/2026/261113.pdf) dates the first malicious use of ARTEX.
2. **Would we catch it today?** Map those behaviors to MITRE ATT&CK, test them against your own detection rules and fix the gaps.

If running those two checks takes a quarter, the next framework will arrive before the last gap is closed.

## **Fast, cheap and very loud**

Under the hood, these frameworks do nothing exotic. An LLM plans the work and drives tools attackers have used for years, such as Nmap, nuclei, curl and password sprayers. Reconnaissance, initial access, privilege escalation and lateral movement all still happen. What changes is how little time passes between each step.

The recent cases make the tempo clear.

* A client of TrustedSec was hit by more than 30 agents at once. They went from valid logins to data theft and full encryption in 14 minutes, and the compa...