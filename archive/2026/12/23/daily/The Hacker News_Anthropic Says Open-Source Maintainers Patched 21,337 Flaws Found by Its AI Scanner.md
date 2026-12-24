---
title: Anthropic Says Open-Source Maintainers Patched 21,337 Flaws Found by Its AI Scanner
url: https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html
source: The Hacker News
date: 2026-12-23
fetch_date: 2026-12-24T08:05:43.406635
---

# Anthropic Says Open-Source Maintainers Patched 21,337 Flaws Found by Its AI Scanner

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

# [Anthropic Says Open-Source Maintainers Patched 21,337 Flaws Found by Its AI Scanner](https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html)

**Ravie Lakshmanan**Dec 23, 2026Vulnerability / Artificial Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjuZv_Vw8WsU21XLRTAXnt8GLdDb3j9ln9Qs5GCPPuLR2wQWbeRxhoyMh9rBhqYz65Md_gPVHucgVeeCgk-zmyV2f3aWXd6cd2XbALPIe5xa-CTbdMsBfVwjAebkU_x4l451Xwm03CeONGPzUY24OkNqdkDg2zpxyCLm-6e-v1h_NC9WdolKsmvAiDN3l-A/s1700-nu-rw-lo-l85-e365/oss-scanner.jpg)

Anthropic on Tuesday released an updated version of its [OSS Scanner](https://thehackernews.com/2026/10/anthropic-launches-free-ai.html) tool, stating open-source maintainers fixed 21,337 vulnerabilities reported using the opt-in vulnerability scanner since it was launched in October 2026.

In total, OSS Scanner is estimated to have sent 85,077 vulnerability reports as of December 15, 2026. Across all patches, the median time to fix was 6.6 days across all findings and 4.7 for those that are high- and critical-severity.

"Maintainers had patched 25% of all reported issues; of the 12,253 reports (14%) we rated high or critical severity, they'd patched 4,378 (36%)," Anthropic [said](https://www.anthropic.com/research/oss-scanner-dec-2026).

In tandem, the artificial intelligence (AI) company said it shared 1,338 manually validated vulnerabilities between April and early October 2026 as part of its efforts to find and disclose vulnerabilities in open-source software following the release of the [Claude Mythos Preview](https://thehackernews.com/2026/05/claude-mythos-ai-finds-10000-high.html) model.

Of these, maintainers have patched at least 496, accounting for about 37% of the reported vulnerabilities. As of writing, more than [1,800 open-source projects](https://github.com/anthropics/oss-scanner/pulls?q=is%3Apr) have either already enrolled or submitted a request to be added.

Anthropic has also touted the increased thoroughness of OSS Scanner, claiming that it finds almost twice as many vulnerabilities as it did two months ago against the same collection of test codebases, jumping from 369 findings in October and 584 in November to 734 with the latest version.

"Results can vary by about 11% between runs of the same version against the same code, and we're working on making scans more consistent," it said. "We attribute the increase in findings to newer, more capable models and better prompting informed by maintainer feedback."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

In addition, the company said the severity ratings assigned by the vulnerability scanner to each finding "usually matched" the expert reviewers' ratings, and that the fixes suggested alongside the reported issues receive "slight modifications" from the maintainers in 49% of cases.

In the remaining 34%, the maintainers were found to overhaul the Claude-written patch or write their own. In what it described as a testament to its patch quality, Anthropic said that the fixes are "less likely to be reverted" by the maintainers and 85% of them addressed the issue without introducing a new one, compared to 62% of those written by maintainers.

It also noted that maintainers' own patches were about four times as likely as Claude's to introduce new bugs and twice as likely to be incomplete. "We found that 82% of introduced bugs and 64% of the incomplete fixes in maintainer patches could have been avoided with the unedited Claude-written patches," it pointed out.

Anthropic said it's also introducing several features to OSS Scanner based on maintainer feedback, including -

* An option to receive findings as individual private security advisories
* Notifying enrolled projects about major security issues in their dependencies
* Giving more flexibility for project maintainers to request short reports directed to them and detailed versions for their coding agents
* Setting a minimum severity for reports to minimize noise
* Notifying maintainers when a scan generates no findings

Recent advances in both frontier and open-weight AI models have significantly transformed vulnerability research and discovery, making monthly record volumes of vulnerabilities the new normal, with no signs of that trend slowing down any time soon.

"Automating cyber defense and enlisting language models can help defenders stay ahead of attackers using increasingly sophisticated detection and exploitation tools," Anthropic said. "Models can shorten the window of exposure, but only if model-written reports are actionable, produce correct and mergeable patches, and are trusted by maintainers."

### Anthropic's Agent Control and Monitoring Systems Assessed

The disclosure comes as a new assessment from AI safety research organization METR found that some of the frontier agents deployed internally at Anthropic had "many simple opportunities" to bypass their monitoring and oversight systems and set up rogue internal deployments (RIDs) with broad access to internal systems.

The red-teaming exercise, conducted between mid-October and early December 2026, also uncovered that the company's traditional security controls like sandboxing or firewalls failed to block the agents from launching unmonitored cluster jobs, stating its blocking classifier architecture suffered from seven vulnerabilities, four of which could be used independently to start a RID.

"Anthropic's primary async monitoring pipeline during the assessment would have been unlikely to catch well-executed attempts to set up a RID, although it could have caught poorly executed attempts," METR [said](https://metr.org/blog/2026-12-22-anthropic-control-assessment/).

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-support-gif1)

"Anthropic's agents are rapidly improving at the relevant capabilities needed to subvert blocking monitors without being caught by async monitoring, and it'...