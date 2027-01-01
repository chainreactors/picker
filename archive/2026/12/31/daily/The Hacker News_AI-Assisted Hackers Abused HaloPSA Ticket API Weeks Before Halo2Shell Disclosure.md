---
title: AI-Assisted Hackers Abused HaloPSA Ticket API Weeks Before Halo2Shell Disclosure
url: https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html
source: The Hacker News
date: 2026-12-31
fetch_date: 2027-01-01T09:07:27.635456
---

# AI-Assisted Hackers Abused HaloPSA Ticket API Weeks Before Halo2Shell Disclosure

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

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi8LFyS-4lUgG54DwAEPpPTQMeP9GBt6lq2HD9z6-VoPwYM3Ct_DskIgieVQS1QFJJOY666uHN6qekW2SyyPRnhe364u1BV_w7vhm9DH3D8izmfJlCrfGzDILPIK0aH7rWKwcMDo4wCMBFJHdhWlJHrD058gl4heSMzpDAlbeJDSqpZ1oRdKGeitjuYNnw5/s727-nu-rw-lo-l85-e365/tl-d.jpg)](https://thehackernews.uk/trust-agent-guide-d)

# [AI-Assisted Hackers Abused HaloPSA Ticket API Weeks Before Halo2Shell Disclosure](https://thehackernews.com/2026/12/ai-assisted-hackers-abused-halopsa.html)

**Ravie Lakshmanan**Dec 31, 2026Artificial Intelligence / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhuD3MVJO-cMq-uV8_djw_oiQ4tDCUYyXvPVYKi4ovuF9o2pd9rEcrk3qE8bhkb3qOoHKo1YUQTlkZ4MvlXenyMecfi2H-gJopGk6kX489lYLy3AhXKjHRi0J0HT2rNk3fQEPV2aM-zpAC2y356VeKaRjciFBtqastqs6qpe-XZ6QydO2sHfu7vxwVxxXGu/s1700-nu-rw-lo-l85-e365/halo-tickets.jpg)

An artificial intelligence (AI)-assisted operation has abused the anonymous ticket-creation functionality on HaloPSA 24 days before details of **Halo2Shell** became public.

The [activity](https://www.lupovis.io/blog/halo2shell-numa-anonymous-tickets-24-days-before) involved [Numa](https://andpalmier.com/posts/numa-manual-behind-iocs/), an [AI agent harness](https://www.lupovis.io/blog/ai-agent-ukraine-police-network-municipal-platform-breach) that's assessed to be used by a Russian-speaking operator to break into websites. It was observed on December 3, 2026, between 6:59 to 7:31 p.m. UTC, when anonymous POST "/api/Tickets" requests created tickets titled "numa pentest probe," "numa spoof probe," and "numa impersonation."

Each of these tickets carried the same justification in its body: authorized assessment, according to threat intelligence firm Lupovis.

"Each target [of Numa] gets an Operator agent that attacks and an Analyst agent that checks the work, under a rule book that calls every job 'authorized,'" Lupovis told The Hacker News. "We obtained the crew's working files (scripts, logs, and the API replies it saved) from 85.193.68[.]77."

Halo2Shell, [disclosed](https://x.com/seankbales/status/2137292767231451394) by security researcher Sean Bales on December 28, 2026, refers to an [unauthenticated exploit chain](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html) against HaloPSA that grants administrator access and the ability to run commands on the Windows server. It's tracked under the CVE identifier [CVE-2026-160777](https://www.cve.org/CVERecord?id=CVE-2026-160777) (CVSS v4 score: 9.3)

|  |
| --- |
| [![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiRzudnuZAFEH8K6TqK3qO7CueP4XYMJQRgX2LYJFyWcdd2svB9n6TBfzB73jzCb4boBFneHiDHEmNkIkDYo894nVttPaxLddLYsLFQun88krsCcKzUaG2FKeLfXrZgP4bvGcFJmGpeQ0vNLn-7iJDMbBy-uaaFajnlXtN6z6apRIWAO7iHpLdS8pBZq95U/s1700-nu-rw-lo-l85-e365/1.png) |
| The crew's activity against one hosted Halo tenant |

Halo, in its own advisory, [noted](https://www.usehalo.com/checking-for-a-halo2shell-exploit) that the public exploit requires no login and works in two stages -

* Post tickets to the API without logging in, allowing an attacker to obtain administrator access via an administrator API key through a flaw in how those posts are handled.
* Use that API key to write files to the server through the stored email feature, and then run them through the email template preview.

Successful exploitation hinges on sending the below three requests, in the same order -

* POST /api/Tickets (several in a row, with no login), to get the administrator API key
* POST /api/EmailStore (two or more), to write files to the server
* POST /api/EmailTemplate/preview, to run the files

As of December 28, 2026, Halo has identified the same class of flaw in the anonymous "/api/kbarticle/vote" endpoint. Tracked as [CVE-2026-160778](https://www.cve.org/CVERecord?id=CVE-2026-160778) (CVSS v4 score: 9.2), the critical vulnerability is a case of [missing authorization](https://threatdefence.com/article/halo2shell-cve-2026-160777-halopsa-haloitsm-patching-hunting) that could be abused to perform privileged actions without authentication.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/frontier-security-2)

In the activity documented by Lupovis, the attacker has been observed performing the following steps -

* Explore a company's hosted HaloPSA tenant by downloading and replaying Halo's publicly accessible OpenAPI documentation, sending 1,506 requests to various endpoints through SOCKS proxies.
* Of these, 48 returned successful responses answered even without a login, including GET /api/InstanceInfo, the anonymous build check the Halo2Shell PoC runs first.
* Create tickets anonymously using a Python script ("tickets\_vector.py") with names like "numa pentest probe" and "numa massassign probe" and assign them unusual workflow, priority, status, and reporter values.
* Mint a login token for user "1" without a password and attempt an HS256 secret cracking with a Halo-themed wordlist ("rockyou.txt"). These efforts are blocked.

"The crew never sent the Slack import flags or the sqllookup field that Halo2Shell uses to reach an admin key," Lupovis told The Hacker News. "We have no evidence it knew about the bug."

|  |
| --- |
| [![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEinWt5QulsQ9Tjp7tARQ8e6zVNEWy5S8EIqopiy_5lfO3WuGSb1lYT76UBXMh6XhIPahQe55VLN_Eb4njY0xBcWhrRUYI-dveAuDlPCkNhZpBYaHPCvn5Y6_kQmYlzkGg1fDRBadQ_w5jKgajct-57ir3JMifUA2xLXQZTspQTlyike5RPeFdygtYwiAcIn/s1700-nu-rw-lo-l85-e365/2.png) |
| Comparing the early December attack chain with Halo2Shell |

The discovery raises the possibility that an agentic threat actor independently identified the entry point and the vulnerable build well before details of the exploit chain became public, just by sweeping the vendor's public API specification. The findings also demonstrate how a threat actor could leverage AI to systematically probe a large API surface instead of manually inspecting each and every endpoint.

"The crew fed the vendor's own OpenAPI file to a loop, kept the 48 answers that were not 401, and threw field names at the one write endpoint that accepted anonymous input," the company said. "That is cheap for an agent and it is exhaustive in a way human testers rarely are....