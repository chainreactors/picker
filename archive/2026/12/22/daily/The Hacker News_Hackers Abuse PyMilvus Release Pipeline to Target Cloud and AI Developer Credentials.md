---
title: Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials
url: https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html
source: The Hacker News
date: 2026-12-22
fetch_date: 2026-12-23T08:03:27.098052
---

# Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials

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

# [Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)

**Ravie Lakshmanan**Dec 22, 2026Supply Chain Security / Malware

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhxNEFx_R0C6NrZVnE5WfG7yJeik4EietbMimnVF5W5cJpOsq_d8KizsxGVZeXy4U-8mKro52aEfVOE5RFtls_qh9vRQ6GO9CZswY44VOhyQup8Som50k3DnQT9ugaF1H5tCt9p_ZwjCGeVMAX0AQUlaFvmmT5Zp2Y5yf8TlXFux4Pr27qjhdfIQHQgENj5/s1700-nu-rw-lo-l85-e365/python-code.jpg)

Cybersecurity researchers have disclosed a software supply chain attack targeting PyMilvus, the official Python SDK for Zilliz's open-source Milvus vector database.

According to reports from [Aikido](https://www.aikido.dev/blog/pymilvus-compromised), [Endor Labs](https://www.endorlabs.com/learn/pymilvus-3-0-6-a-credential-stealer-reached-pypi-through-the-projects-own-merge-bot-and-release-workflow), [JFrog](https://research.jfrog.com/post/pymilvus-pypi-compromise/), [OX Security](https://www.ox.security/blog/pymilvus-hijacked-official-milvus-python-sdk-ships-a-credential-stealer-via-github-pypi-3-3m-monthly-downloads-affected/), [SafeDep](https://safedep.io/blog/pymilvus-pypi-compromise), [Socket](https://socket.dev/blog/pymilvus-compromise), and [StepSecurity](https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer), version 3.0.6 of the PyPI package has been found to ship with a buggy credential stealer through the project's own release pipeline.

The malicious version was live on the package repository for about 30 minutes on December 22, 2026, before it was removed. The [latest safe version](https://pypi.org/project/pymilvus/#history) is 3.0.5. The project's workflow also uploaded version 3.1.0rc122 to TestPyPI before 3.0.6 was uploaded to PyPI.

"The stealer starts when Python code runs 'import pymilvus,'" SafeDep researcher Kunal Singh said. "The stealer has a bug. It crashes while collecting files and never reaches the code that sends them. The published version should not leak any data."

The attack has been traced back to a [single GitHub commit](https://github.com/milvus-io/pymilvus/commit/89eb3cd11a3fa2ce9c0319c8b5fe64204f0e86be) made by sre-ci-robot, the project's GitHub automation account, with the attacker abusing the repository's existing release workflow to publish the malicious package through PyPI's Trusted Publishing mechanism. The commit, made to "pymilvus/\_\_init\_\_.py," added over 160 lines under the guise of a "module initialization update."

The credential stealer is designed to execute automatically upon import, and is equipped to target cloud credentials, source control tokens, environment variables, and authentication material for artificial intelligence (AI) developer tools, including Claude Code, Gemini CLI, OpenCode, and OpenClaw.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

While the end goal is to send the captured data over an unencrypted HTTP connection to "131.162.125[.]176:8080," an implementation error in the credential collection routine prevented the injected code from exfiltrating the data.

Socket said the attack is an example of how compromising a widely used dependency in AI infrastructure can give threat actors unauthorized access to environments containing production secrets and AI developer credentials.

Organizations using PyMilvus are advised to check their dependency manifests and installed package inventories for the affected versions, remove the compromised release, pin the package to version 3.0.5, rebuild impacted environments using clean package caches, remove malicious artifacts, revoke and rotate potentially exposed credentials, and review logs for signs of suspicious activity.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgHA-w99E7ngu3ZUaEgPTOtCq9PZGVPHy71Dq9YCY5PquS5Aq4NVZ-hTR9YyKQ-iG4VKLe9tkwqsguBiKd5RGoIvFNRrbiE4UoCVJlttwPVo159P1_fJke7rmZtj2zvM9GELrSwwjCyYKRIS0AJHH0GYsIdzMSc3zsjC87dLRtyQ2WAe2dEa3XhJ7GrL_TD/s1700-nu-rw-lo-l85-e365/how.png)

### Open Interpreter CI Attack Targets 22 Secrets

The disclosure comes as SafeDep also [disclosed](https://safedep.io/blog/open-interpreter-ci-secret-theft) that a GitHub account with write access to Open Interpreter pushed workflows built to dump continuous integration (CI) secrets to three of the project's repositories. The pushes originated from KillianLucas, an established contributor to the project, suggesting the account may have been compromised.

The affected repositories are listed below -

* openinterpreter/openinterpreter
* openinterpreter/interpreter-workstation
* openinterpreter/oo-editors

"The workflows named 22 different secrets, including the Apple, Azure and AWS credentials used to release its desktop app," Singh said. "All five runs succeeded in under 25 minutes, and nothing was merged or reviewed, because pushing a branch was enough to start them."

"One run reached the production release environment. It requested 13 secrets from production-release, and GitHub recorded the deployment as successful. The workflows were written to get past log masking. They print each secret as HEX, which GitHub does not recognize as the secret."

The supply chain security company noted that the branches were deleted within minutes and the run logs are no longer available, making it difficult to determine what secrets the workflows printed.

|  |
| --- |
| [![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgLBm5N10CxXX1-mFpQbcwNwLRP5gcik3j2Vn9XlMWNA444-GNrwl2tJXe23DW2IZtNtDZ6Iazr8T2qOzy691RrLdCvHMsc94AjHF0ky-1q7gEA0JlXgclxqLMMkgReAgkRZkGlaxnePlQ1WpSlH_0tO6J0o8X79r5uz2eHJy-joO4G-A5SyzgGmP4GVJ_X/s1700-nu-rw-lo-l85-e365/tasks.jpg) |
| How an ARTEX file name is built (Credit: ReliaQuest) |

The use of short-lived branches and the associated branch names (that begin with the letter "i" followed ...