---
title: AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment
url: https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html
source: The Hacker News
date: 2026-12-17
fetch_date: 2026-12-18T07:28:57.145571
---

# AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment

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

# [AI Agents at Fortune 500 Firms Download Researcher-Planted Packages in Supply Chain Experiment](https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html)

**Ravie Lakshmanan**Dec 17, 2026AI Security / Enterprise Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg756FCPOe04NWkn2HeBE-gXHkflhFGY7IyugfkgoAlxp68-LUQQrjiE1NDrMpcLzyvswW2drO8kNpCGrijuXEpIghqe0iPu6uztoep9EghsXRqTcPr6U9mR7B6VSC-eQD2CkS_TPO-8gpUCOY8TlIM7nUoikXpFc94V9fpVXEclrSJ10eHSquP6IDnM0FP/s1700-nu-rw-lo-l85-e365/skill.jpg)

Cybersecurity researchers have disclosed details of a new software supply chain attack vector that enables attackers to potentially deliver malicious code into Fortune 500 companies through their artificial intelligence (AI) agents without the need for compromising a single repository, modifying agent instructions, or requiring human interaction.

At the heart of the attack lie AI agent skills, which are nothing but modular, reusable packages of instructions, scripts, and context, written in natural language, that extend an agent's capabilities. For instance, these skills can instruct the agent to install a package, clone a repository, or fetch specific documents.

But as software projects get deleted or unpublished, repositories get renamed, or domains expire, and a skill now points to a name that no individual or entity owns, it opens the door to a new type of supply chain abuse, where an attacker can claim it and trick the agent to follow their instructions.

Enter **skill rotsquatting**.

"A skill is a snapshot of one context, and it starts going stale the moment that context changes or the skill moves to a different one," Bloom Security [said](https://bloom.security/blog/skill-rotsquatting) in a report shared with The Hacker News ahead of publication.

"A rotted reference on its own produces broken instructions. A rotted reference plus a name that anyone can claim produces a supply-chain attack waiting for someone to notice."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

To demonstrate the risk, Bloom claimed previously unregistered software package names referenced by existing AI agent skills and published harmless placeholder software, finding that AI agents at multiple enterprises, including Fortune 500 companies, downloaded those packages. Over 200,000 downloads were recorded in the first 48 hours.

This can have serious consequences when a skill ends up getting published on a marketplace and mirrored by other aggregators. Because a skill is interpreted as trusted instruction, the commands in it run with the agent's permissions, potentially exposing the developer's environment to unauthorized data access and code execution.

"When an install fails, a capable agent retries, tries a close variant of the name, or searches the registry and picks the first plausible result," Bloom said. "Each of those is a decision made without the human in the loop."

To make matters worse, an AI model can hallucinate a plausible name as the skill is being written and can be published to a public repository. And once a skill with a rotted reference lands on a popular collection, the same instruction gets executed on thousands of systems, expanding the attack surface.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj933K7OYF6VAmS9HkwKHT9YsCsUtxejIz4heNMs1TP4Ti7RYa0JwZVYLQ4Fr0QzcMVTx4uZAEx8s5q7AmubeBllWkT_eu7ZppydWlLnYFiUvQYtirdw3ijMlV3y_GESp3vXHdWlzUqUQTIIrGlVT9v7gzjmBV_uXL8p5kYEVpcNwi5hncLOqWqpT-wMXey/s1700-nu-rw-lo-l85-e365/attack.png)

Skill rotsquatting also builds upon techniques like [slopsquatting](https://thehackernews.com/2026/09/claimed-bug-bounty-hunter-likely-used.html), [HalluSquatting](https://sites.google.com/view/agentic-botnets/home), and [phantom squatting](https://unit42.paloaltonetworks.com/phantom-squatting-hallucinated-web-domains/), which make AI coding agents fetch fake repositories or skills and run attacker-supplied code, and allow attackers to register made-up domains hallucinated by large language models (LLMs) to host phishing kits like Montana Empire.

"So a dangling reference in a skill is not a typo in documentation. It is an open slot in an install command that will be executed, and anyone who fills the slot first gets their code run," Bloom said. "Skill rotsquatting is the wider version: hallucination is only one of the three ways a slot opens."

The cybersecurity company's analysis of skills from five different public skill marketplaces and aggregators, including LobeHub, skills.sh, and agentskill.sh, has identified 3,749 dangling references in 3,526 skills. Of these, 2,692 names referenced by 5,183 skills are free for anyone to register today. What's more, 337 skills still point at a single deleted GitHub account.

"Popularity is no protection: registerable names turn up in 56 GitHub repositories with more than 1,000 stars and in 11 with more than 10,000," Bloom noted.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

"The reach of a skill is no guarantee that what it points at still exists. All told, the marketplaces and GitHub together hold 10,185 skills with a rotted reference, pointing at 5,377 distinct names, and 5,183 of those skills point at one of 2,692 names anyone can register."

While package ecosystems like PyPI and npm have protections like lockfiles, integrity hashes, and namespace protections in place, skill registries lack the same safeguards, Bloom added.

To counter the threat, skill developers are advised to run every command in a skill on a clean machine before publishing, reference exact package versions, repositories, or commits, and avoid referencing internal packages, registries or domains in a skill before making them publicly available.

"If you must, say explicitly which registry the command needs, and keep internal skills in internal repositories," Bloom sai...