---
title: 5 AI Attacks of 2026: What to Test on Your Website Now
url: https://thehackernews.com/2026/12/5-ai-attacks-of-2026-what-to-test-on.html
source: The Hacker News
date: 2026-12-08
fetch_date: 2026-12-09T13:51:21.613291
---

# 5 AI Attacks of 2026: What to Test on Your Website Now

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

# [5 AI Attacks of 2026: What to Test on Your Website Now](https://thehackernews.com/2026/12/5-ai-attacks-of-2026-what-to-test-on.html)

**The Hacker News**Dec 08, 2026Agentic AI / Cyber Attack

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj44PVwDpzZWjmN3He-CqVpQWJtW9uRH5gNGb3J32uWnemhLnfUbXd_RJp9Aelg0Hfo7KjroWBugthsAP7SwvsXmoTNrW7lLxSdZ4P8YGu77iZR34WW9uRmSohDSdF_20TPLWpEidZ0WuibAcDit7owanhYhgiWiqo1zQTqEJojiYKOC0SPkF84cOCS_fc/s1700-nu-rw-lo-l85-e365/ref-main.png)

## **TL;DR**

* **AI agents did real operational work in 2026.** They scanned applications, exploited weaknesses, and helped steal data. Human involvement varied across campaigns.
* **Several campaigns repurposed open-source pentesting tools built for defenders** and pointed them at real organizations.
* **See what your web app exposes.** [Start your 30-day free trial →](https://www.reflectiz.com/offensive-free-trial/?utm_source=thehackernews&utm_medium=sponsored_article&utm_campaign=top5_ai_attacks_2026&utm_content=tldr)

The systems in these attacks were familiar: storefronts, APIs, bank support portals, helpdesks, and web application software. What changed was how much of the work attackers could hand to AI.

To make this list, a case had to involve real victims, documented operational use of AI, and credible research. Here is what each case suggests testing on your own applications.

## **1. The $25-a-scan skimming ring (disclosed September)**

**What happened:** [Gambit Security found](https://gambit.security/blog-posts/autonomous-ai-agents-online-retailers-25-a-company) an operator who chained three open-source agent frameworks: Strix to find weaknesses, Cairn to exploit them, and Hermes to run the campaign. The agents broke into at least 27 companies, including a Fortune 500 hospitality company, and planted card skimmers on victim sites.

Gambit reported more than 600,000 stolen card records from two companies; 79% of the cards were issued in the US. The skimmers hid in jQuery, Google tags, and Kubernetes deployments. At one bicycle retailer, cleanup routines dropped 180 database tables, including backups. The operator's recorded AI costs averaged $25.46 across 101 completed scans in this campaign.

**Why it matters:** One operator used AI agents to carry out much of the technical work across many targets.

**What to test:** Run agents against your checkout flows, logged in and out. Then verify every script on your payment page, including libraries like jQuery and tag manager tags.

## **2. One operator, 12 AI agents, and Taipei's emergency records (disclosed November)**

**What happened:** [Acronis researchers uncovered BOSSAI](https://www.acronis.com/en/tru/posts/bossai-inside-the-ai-attack-mesh-that-targeted-taiwans-emergency-services/), a system of 12 configured AI agents run by one operator in Taiwan. Nine were active when Acronis investigated, and the operator manually relayed results between them. It targeted hundreds of organizations in 11 countries, including emergency services, a lender, universities, and military systems, with about 10 confirmed compromised. An AI coding tool running a model with its safety training removed attacked an emergency-services site.

The agents retrieved dispatch records for seven Taipei districts through a 119 system API. They also found a fire department platform exposing patient records from 2018, including ECG readings and ambulance video, without authentication.

**Why it matters:** The operator still coordinated the work, but automated tools helped turn exposed services into confirmed data theft.

**What to test:** Map your web apps and APIs. Test what visitors can access without logging in, then compare permissions across accounts and roles.

**Could an unauthenticated visitor reach sensitive data on your site?** Test your own applications with Reflectiz. [Start your 30-day free trial →](https://www.reflectiz.com/offensive-free-trial/?utm_source=thehackernews&utm_medium=sponsored_article&utm_campaign=top5_ai_attacks_2026&utm_content=mid_box)

## **3. South Korea's bank side-door raids (disclosed October)**

**What happened:** [CrowdStrike says](https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/) activity from late September to early October hit South Korean financial firms. It assessed with moderate confidence that the operator was Chinese-speaking and financially motivated. The main tool was [ARTEX](https://www.reflectiz.com/blog/artex-web-application-attacks/?utm_source=thehackernews&utm_medium=sponsored_article&utm_campaign=top5_ai_attacks_2026&utm_content=artex), an open-source agentic pentesting tool, alongside Claude Code and models including DeepSeek, GLM, and Grok. [Shinhan Bank alone reported](https://www.koreatimes.co.kr/business/banking-finance/20261001/shinhan-bank-hit-by-data-breach-affecting-25000-customers) a leak of personal data on about 25,000 customers.

The reported breaches involved support systems, including a loan progress inquiry service used by financial brokers and an employee mobile work-support system. [The Korea Times reported](https://www.koreatimes.co.kr/business/banking-finance/20261001/shinhan-bank-hit-by-data-breach-affecting-25000-customers) that the Shinhan breach bypassed authentication and that some raised credential stuffing as a possibility, which was not confirmed.

**Why it matters:** Broker, partner, and employee portals deserve the same security attention as a company's main website.

**What to test:** [List every portal you expose](https://www.reflectiz.com/blog/ai-attackers-salesforce-portals/?utm_source=thehackernews&utm_medium=sponsored_article&utm_campaign=top5_ai_attacks_2026&utm_content=salesforce), including back-office, partner, and broker logins. Validate authentication, rate limits, and access between users and roles using authorized test accounts.

## **4. Hacking the vulnerability hunters (disclosed September)**

**What happened:*...