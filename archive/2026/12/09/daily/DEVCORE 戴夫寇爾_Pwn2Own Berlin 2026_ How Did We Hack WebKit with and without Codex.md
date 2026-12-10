---
title: Pwn2Own Berlin 2026: How Did We Hack WebKit with and without Codex
url: https://devco.re/blog/2026/12/09/pwn2own-berlin-2026-how-did-we-hack-webkit-with-and-without-codex-en/
source: DEVCORE 戴夫寇爾
date: 2026-12-09
fetch_date: 2026-12-10T16:06:31.753913
---

# Pwn2Own Berlin 2026: How Did We Hack WebKit with and without Codex

[![](/images/logo.svg)](/en/)

* Services

  [## Red Team Assessment

  Simulation of real-world attacks to identify vulnerabilities and achieve objectives without disrupting business operations.](/en/services/red-team/)
  [## Offensive Product Security Research

  Assess high-risk vulnerabilities across hardware, firmware, and software from an attacker’s perspective—strengthening secure coding and hardening products against advanced threats.](/en/services/opsr/)
  [## Penetration Testing

  Infiltration of designated enterprise systems to uncover potential vulnerabilities and assess the risks or damages.](/en/services/penetration-test/)
  [## Security Consulting

  Consultation of resource distribution and long-term defensive strategies from the attacker’s perspective.](/en/services/security-consulting/)
  [## Security Training

  Instruction on defending and preventing incidents with the hacker mindset, also the response procedures and analysis of attacks when incidents happen.](/en/services/security-training/)
  [## OffSec Advanced Training

  Structured in-person (OffSec Live Training) and online training, featuring up-to-date offensive security skills with OffSec certification and resources.](https://training.devco.re/)
* Research

  [## Overview

  Research of updated cybersecurity techniques and trends, assess the security of products, and evolve the red team with broad experience.](/en/research/overview/)
  [## Competitions and Awards

  Awards from international cybersecurity competitions.](/en/research/awards/)
  [## Enterprise Vulnerability Reports

  Research of the risk of enterprise systems, identification of potential weaknesses, and report to vendors.](/en/research/bug-bounty/)
  [## International Conferences

  Sharing vulnerability research and security knowledge at international cybersecurity conferences.](/en/research/talks/)
  [## CVE List

  Discovery of critical vulnerabilities in leading international products and services.](/en/research/cve/)
* Company

  [## Company Overview

  Founded by a world-class white hat hacker team, providing cybersecurity services including Red Team Assessment, Penetration Testing, Security Consulting, and Security Training.](/en/company/about/)
  [## Team Members

  Composed of cybersecurity experts with the hacker mindset, exploring innovative exploitation techniques with high morality and extreme caution.](/en/company/our-team/)
  [## Achievements

  DEVCORE has been invited to leading cybersecurity conferences, has uncovered hundreds of critical product vulnerabilities, and helped enterprises improve their defensive capabilities.](/en/company/history/)
  [## Corporate Social Responsibility

  We provide diverse internship channels and programs to nurture the next generation and promote cybersecurity awareness.](/en/company/csr/)
  [## Job Opportunities

  Join us to secure the world and improve the cybersecurity industry together.](/en/company/jobs/)
  [## DEVCORE CONFERENCE

  DEVCORE’s annual technical conference focused on offensive security research, red team insights, and novel attack vectors from real-world operations.](https://conf.devco.re/)
* News

  [## BLOG

  Latest news](/en/blog/)
  [## Media Resources

  Media Kit, Logo and Usage Guideline](/en/media-kit/)
* [Search](/en/search/)
* [Contact](/en/contact/)

* Services

  [## Red Team Assessment](/en/services/red-team/)
  [## Offensive Product Security Research](/en/services/opsr/)
  [## Penetration Testing](/en/services/penetration-test/)
  [## Security Consulting](/en/services/security-consulting/)
  [## Security Training](/en/services/security-training/)
  [## OffSec Advanced Training](https://training.devco.re/)
* Research

  [## Overview](/en/research/overview/)
  [## Competitions and Awards](/en/research/awards/)
  [## Enterprise Vulnerability Reports](/en/research/bug-bounty/)
  [## International Conferences](/en/research/talks/)
  [## CVE List](/en/research/cve/)
* Company

  [## Company Overview](/en/company/about/)
  [## Team Members](/en/company/our-team/)
  [## Achievements](/en/company/history/)
  [## Corporate Social Responsibility](/en/company/csr/)
  [## Job Opportunities](/en/company/jobs/)
  [## DEVCORE CONFERENCE](https://conf.devco.re/)
* News

  [## BLOG](/en/blog/)
  [## Media Resources](/en/media-kit/)
* [## Search](/en/search/)
  [## Contact](/en/contact/)
* Language

  [## 中文](/)
  [## English](/en)

# BLOG

* [All Articles](/en/blog/)
* [Tech Editorials](/en/blog/category/Tech%20Editorials/)
* [Media Resources](/en/media-kit/)

[Tech Editorials](/en/blog/category/Tech%20Editorials)

[#Pwn2Own](/en/blog/tag/Pwn2Own/) [#Safari](/en/blog/tag/Safari/) [#WebKit](/en/blog/tag/WebKit/) [#RCE](/en/blog/tag/RCE/) [#Vulnerability](/en/blog/tag/Vulnerability/) [#AI](/en/blog/tag/AI/)

# Pwn2Own Berlin 2026: How Did We Hack WebKit with and without Codex

[Terrynini](/en/blog/author/terrynini)
2026-12-09

![](https://devco.re/assets/img/blog/20261209/cover.png)

---

[English Version](/blog/2026/12/09/pwn2own-berlin-2026-how-did-we-hack-webkit-with-and-without-codex-en/), [中文版本](/blog/2026/12/09/pwn2own-berlin-2026-how-did-we-hack-webkit-with-and-without-codex/)

## Prologue

The LLMs are starting to become good at finding vulnerabilities and writing exploits this year, which lowers the time and experience needed compared to the past. We can see a clue at Pwn2Own Berlin this year. Pwn2Own hit the maximum capacity for the first time in its 19-year history!

There are so many reasons why there are so many people who have exploits for Pwn2Own this year, I think there are mainly three reasons:

1. Some targets are really easy: you can use LLMs to find vulnerabilities with simply one prompt. But you likely got the same vulnerability as other teams.
2. LLMs can help narrow the experience gap: some targets are huge, with lots of components, and their architectures are complex. That needs some experience to know where to start. But LLMs can help to some extent, because they read code super fast.
3. Some “textbook” bugs are still there simply because no one has taken a look: some bugs are not that complex, they were not found just because of the complexity of the software, so people didn’t check those places carefully yet.

So, how did the ZDI decide who can participate in Pwn2Own this year? They did it by clarifying the attack scenario by asking a lot of questions. They want to ensure that if they pick you, you have a good chance of success on stage.

And although we prepared exploits for 15 targets:

* Web Browser - Microsoft Edge (Chromium) w/ Sandbox Escape
* Web Browser - Apple Safari w/ Renderer Only
* Server - Microsoft Exchange
* Server - Microsoft SharePoint
* Local Escalation of Privilege - Red Hat Enterprise Linux for Workstations
* Local Escalation of Privilege - Microsoft Windows 11
* Local Escalation of Privilege - Apple macOS
* AI Database - Oracle Autonomous AI Database
* Coding Agent - Anthropic Claude Code
* Coding Agent - OpenAI Codex
* Coding Agent - Cursor
* Local Inference - Ollama
* Local Inference - LiteLLM
* Local Inference - LM Studio
* NVIDIA - Megatron Bridge

We were only allowed to demonstrate four of them, we got 4 tokens:

* A registration token for Browser
  + We can choose to attack Edge or Safari
* A registration token for OS
  + We can choose to attack RHEL or Windows
* A registration token for Exchange
* A registration token for SharePoint

Since the exploit for Edge is the brilliant full-chain exploit from Orange Tsai, which scores 17.5 points compared to Safari’s 7.5 points, the decision is obvious. Thus, we didn’t have a chance to demonstrate this exploit on stage.

We used GPT 5.4 (with guardrails) to find the vulnerabilities except the PAC bypassing, and just like most people, we don’t have those fancy models willing to do anything for us. And as the old saying goes:

> “Premature optimization is the root of all evil”
>
> — Donald Knuth

Right, so we just slammed a simple prompt, some...