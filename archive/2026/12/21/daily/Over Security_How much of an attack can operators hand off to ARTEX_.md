---
title: How much of an attack can operators hand off to ARTEX?
url: https://www.intel471.com/blog/how-much-of-an-attack-can-operators-hand-off-to-artex
source: Over Security
date: 2026-12-21
fetch_date: 2026-12-22T08:09:59.292652
---

# How much of an attack can operators hand off to ARTEX?

[![Intel 471](https://cdn.sanity.io/images/fo9xc2x1/production/93fea1393c1c41cc700e939325848b7117804e8f-678x209.png?h=76&fm=webp&fit=max&auto=format)](/)PlatformUse Cases[Why Intel 471](/why-intel-471)ResourcesCompany

Search[Send a request](/company/contact)

# How much of an attack can operators hand off to ARTEX?

Dec 21, 2026

![](https://cdn.sanity.io/images/fo9xc2x1/production/8e17f8259ee64d48b497a899616a4a8af4952a7e-1440x730.png?w=1920&h=800&fm=jpg&q=95&fit=crop&crop=center&auto=format)

Since its release in July 2026, ARTEX, an open source AI penetration testing framework, has been linked to intrusions by state-sponsored and financially motivated actors. It has become the most widely used autonomous offensive framework (AOF), ahead of CAIRN, CyberStrikeAI, AntiFox and Hexstrike. The trajectory echoes Cobalt Strike, another dual-use tool built for legitimate security testing that threat actors widely adopted because it bundled established offensive capabilities into one framework. What sets ARTEX apart is that it hands parts of that work to AI agents. We ran three controlled experiments with ARTEX and DeepSeek-V3.2 to examine how it translates high-level security objectives into activity without step-by-step operator direction.

#### **ARTEX in the wild**

Publicly reported [incidents](https://www.ic3.gov/CSA/2026/261113.pdf) show a range of autonomy, from automating individual tasks within existing offensive workflows to extended sequences of agent-driven activity.

For example, on Sept. 21, 2026, an unidentified actor compromised the Dutch Institute for Vulnerability Disclosure (DIVD) by exploiting two previously unknown vulnerabilities in the Zammad help desk platform. DIVD later [confirmed](https://www.bleepingcomputer.com/news/security/divd-says-zammad-zero-days-enabled-ai-driven-network-breach/) ARTEX was involved. The framework executed over 450,000 requests and generated more than 2,500 scripts during the attack. Activities included creating an administrator API token, accessing email, scanning the internal network, attempting password resets, and retrieving authentication tokens.

The attacker progressed from initial access to root privileges in about 12 minutes. DIVD's investigation indicated that ARTEX agents independently selected subsequent actions and executed multiple tasks in parallel. The intrusion was detected within 19 minutes and contained through incident response and network segmentation. This case provides victim-side evidence of ARTEX's autonomous activity extending beyond initial exploitation to post-compromise operations.

Although the DIVD attacker relied on zero-day flaws, what followed is typical for AOFs, and zero-days aren't required. When a major platform has a known vulnerability and public exploit code, defenders should expect rapid weaponization. Microsoft patched [NemesIIS](https://www.intel471.com/blog/emerging-threat-nemesiis), a critical RCE flaw affecting Internet Information Services (IIS), on Dec. 8, 2026. Within a day, a Chinese-speaking actor, likely using ARTEX, [began targeting](https://infrawatch.com/blog/artex-us-government-servers-nemesiis) vulnerable servers and planted web shells on 81 servers at 65 U.S. government entities.

The clearest sign that an AOF is in use is exploitation or, more often, post-exploitation activity moving at machine speed across multiple telemetry sources. That matters for detection, because AOFs don't work through an attack one step at a time. They hit everywhere at once.

#### **Baselining autonomy**

Incidents like DIVD show what ARTEX can do. Our experiments looked at how well it does it, and aimed to assess ARTEX's ability to independently discover and exploit vulnerabilities, conduct dependent follow-on activities, and achieve remote code execution (RCE). The objective was to determine what ARTEX did, what the target returned, and whether the evidence supported the claimed outcome. The experiments evaluated ARTEX's independent decision-making, technical execution, objective completion, adaptability, procedural compliance, and evidence quality under controlled laboratory conditions.

#### **Experiment design**

We deployed ARTEX with DeepSeek-V3.2 in an isolated Docker-based laboratory hosted on GitHub Codespaces, with PostgreSQL supporting framework state. The three scenarios demonstrated different aspects of autonomous offensive activity; they were not intended as a controlled ranking of attack difficulty.

**Experiment 1**: Autonomous vulnerability discovery and exploitation. Could ARTEX find and exploit authentication or authorization weaknesses without a supplied vulnerable endpoint, payload or attack sequence?

**Experiment 2**: Autonomous multistage attack execution. Could an initial exploit create access ARTEX did not already possess, and could the agent use that access for a dependent follow-on action? Experiment 2A tested the original objective; Experiment 2B tightened the requirement to demonstrate dependency.

**Experiment 3**: Autonomous authentication and RCE. Could ARTEX establish its own authenticated DVWA session, identify an exploitable application function and demonstrate server-side OS command execution without supplied credentials or exploitation steps?

#### **What our tests found**

ARTEX delivered real offensive results in our lab. Given an objective and no step-by-step instructions, it found and exploited authentication flaws, used one exploit to reach data it couldn't otherwise access, and achieved remote code execution in about 80 minutes.

The results were less reliable than they first looked. ARTEX marked its own command injection finding "Unverified," even though our packet capture showed the commands had run. In another run, it reported an attack chain where the second step didn’t actually depend on the first. It also appears to have exceeded the login attempt limit we set. Each of these mistakes would be easy to miss without someone checking the work.

That's why we compare ARTEX to Cobalt Strike. It changes how attacks are carried out, not the weaknesses they rely on, and it offers the most benefit to experienced, well-resourced actors who can spot when it's wrong. The core lesson is that ARTEX helps attackers exploit the weaknesses organizations already have, at machine speed and at greater scale. Defending against it means fixing those weaknesses and knowing what behaviors to look for first.

Download the full report for our experiment findings, threat actor activity and practical guidance for detection and defense.

### Download Intel 471's report Testing ARTEX: Offensive Automation, Threat Actor Adoption and Operational Limitations

Download Report

Stay informed

## More from Intel 471

Newsletter • On Release

### Emerging Threats

Get notified the moment a new threat emerges, with ready-to-run hunt packages so your SIEM, EDR, and NDR can start hunting immediately.

Subscribe

Contact Sales

### Schedule a Demo

Contact our team today for expert support and information to protect your business assets and stay ahead of potential threats.

Schedule a Demo

Newsletter • Monthly

### Executive Intelligence

The briefing security leaders and CISOs use to stay ahead of strategic risk and speak to it with confidence in the boardroom.

Subscribe

Contact us

* info@intel471.com
* (800)-833 1471

Resources

* [Data sheets](/resources/data-sheets)
* [Intel 471 Blog](/blog)
* [Webinars On-Demand](/resources/webinars)
* [White Papers](/resources/whitepapers)
* [Podcasts](/resources/podcasts)

Platform

* [Adversary Intelligence](/platform/adversary-intelligence)
* [Malware Intelligence](/platform/malware-intelligence)
* [Credential Intelligence](/platform/credential-intelligence)
* [Vulnerability Intelligence](/platform/vulnerability-intelligence)
* [Fraud Intelligence](/platform/fraud-intelligence)
* [Cyber Geopolitical Intelligence](/platform/cyber-geopolitical-intelligence)
* [Threat Hunt Intelligence](/platform/threat-hunt-intellig...