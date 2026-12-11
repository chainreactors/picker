---
title: Planning for the holidays, and your next cybersecurity event
url: https://blog.talosintelligence.com/planning-for-the-holidays-and-your-next-cybersecurity-event/
source: Over Security
date: 2026-12-10
fetch_date: 2026-12-11T17:20:56.249531
---

# Planning for the holidays, and your next cybersecurity event

[Blog](/)

[ ]

* [Intelligence Center](https://talosintelligence.com/reputation)

  [ ]

  + [# Intelligence Center](https://talosintelligence.com/reputation)
  + BACK
  + [Intelligence Search](https://talosintelligence.com/reputation_center)
  + [Email & Spam Trends](https://talosintelligence.com/reputation_center/email_rep)
* [Vulnerability Research](https://talosintelligence.com/vulnerability_info)

  [ ]

  + [# Vulnerability Research](https://talosintelligence.com/vulnerability_info)
  + BACK
  + [Vulnerability Reports](https://talosintelligence.com/vulnerability_reports)
  + [Microsoft Advisories](https://talosintelligence.com/ms_advisories)
* [Incident Response](https://talosintelligence.com/incident_response)

  [ ]

  + [# Incident Response](/incident_response)
  + BACK
  + [Reactive Services](https://talosintelligence.com/incident_response/services#reactive-services)
  + [Proactive Services](https://talosintelligence.com/incident_response/services#proactive-services)
  + [Emergency Support](https://talosintelligence.com/incident_response/contact)
* [Blog](https://blog.talosintelligence.com)
* [Support](https://support.talosintelligence.com)

More

* Security Resources

  [ ]

  # Security Resources

  + BACK

  Security Resources
  + [Open Source Security Tools](https://talosintelligence.com/software)
  + [Intelligence Categories Reference](https://talosintelligence.com/categories)
  + [Secure Endpoint Naming Reference](https://talosintelligence.com/secure-endpoint-naming)
* Media

  [ ]

  # Media

  + BACK

  Media
  + [Talos Intelligence Blog](https://blog.talosintelligence.com)
  + [Threat Source Newsletter](https://blog.talosintelligence.com/category/threat-source-newsletter/)
  + [Beers with Talos Podcast](https://talosintelligence.com/podcasts/shows/beers_with_talos)
  + [Talos Takes Podcast](https://talosintelligence.com/podcasts/shows/talos_takes)
  + [Talos Videos](https://www.youtube.com/channel/UCPZ1DtzQkStYBSG3GTNoyfg/featured)
* Company

  [ ]

  # Company

  + BACK

  Company
  + [About Talos](https://talosintelligence.com/about)
  + [Careers](https://talosintelligence.com/careers)

# Planning for the holidays, and your next cybersecurity event

By
[Pierre Cadieux](https://blog.talosintelligence.com/author/pierre/)

Thursday, December 10, 2026 14:00

[Threat Source newsletter](https://blog.talosintelligence.com/category/threat-source-newsletter/)

It that time of the year for many of us where we are planning, shopping, and thinking of seasonal dishes, celebrations, and distractions. I know my family and I are already planning what to do weeks from now when there are vacations from school and Cisco's annual shutdown. To me this is a time of lists: who I need to shop for, what I need to buy, what I bought, menus for the various gatherings, etc.

In cybersecurity, staying organized, making your lists, and checking them as many times as you like may save you some peace of mind and prepare you for the next “thing” you need to respond to. You may be explaining a new vulnerability, debunking a myth or incorrect information, responding to a question about your ability to detect the newest attack framework, or handling an incident. Thinking ahead to what questions you anticipate being asked will help to inform you what types of logs and detections you should prepare now.

With the recent drop of over 1,300 new vulnerabilities from Microsoft, I expect it will continue to be just as busy as it has been for the past three months or more. Give yourself and your teams credit for the continued work and acknowledge the successes along the way. You and your teams deserve thanks for the hard work of making sense of these new and previously unknown threats that are constantly being identified.

Ultimately, I do hope you all have a chance to enjoy the holidays, but even more I hope you are prepared for the next event.

## The one big thing

Talos is [breaking down Microsoft's monthly security update](https://blog.talosintelligence.com/microsoft-patch-tuesday-for-december-2026/) for December 2026, which addresses a massive 1,330 vulnerabilities across various products. Out of this release, 108 vulnerabilities are marked as "critical," with 79 specifically identified as remote code execution (RCE) flaws. Most notably, Microsoft warned that two vulnerabilities — CVE-2026-145693 in Microsoft Exchange Server and CVE-2026-139934 in Azure API Management — have already been exploited in the wild.

### Why do I care?

The sheer volume of vulnerabilities this month makes prioritization a challenge for security teams, especially with dozens of critical RCE flaws affecting widely used software like Windows Hyper-V, SharePoint, and Microsoft Office. The active exploitation of the Exchange Server cross-site scripting flaw and the Azure API Management privilege escalation vulnerability presents an immediate, tangible risk to organizations. If left unpatched, these flaws could allow unauthorized attackers to perform network spoofing, elevate privileges, and execute arbitrary code, paving the way for severe network compromises.

### So now what?

Organizations should prioritize patching the two actively exploited vulnerabilities, alongside the critical RCE flaws affecting internet-facing or business-critical systems. For the Exchange Server vulnerability, apply the interim mitigation guidance provided by the Microsoft Exchange Team until the official security update is fully deployed. Ensure that all Microsoft products are updated to their latest versions as soon as possible. Snort rules to detect exploitation of these vulnerabilities can be [found in the blog](https://blog.talosintelligence.com/microsoft-patch-tuesday-for-december-2026/).

## Top security headlines of the week

**“Dolos" AI attack hides malicious instructions inside images**
The steganographic threat vector represents the next, obfuscated phase of prompt-injection-style attacks that can derail AI agents. ([Dark Reading](https://www.darkreading.com/cyberattacks-data-breaches/dolos-ai-attack-malicious-instructions-images))

**Meta debuts WhatsApp scam alerts, powered by machine learning**
The optional feature prioritizes user control, no content leaving a device and no automatic reporting, the company said. ([CyberScoop](https://cyberscoop.com/meta-whatsapp-scam-alert-on-device-machine-learning/))

**Anthropic bans use of Claude AI to develop new attacks on widely used cryptography**
Anthropic on Tuesday announced new safeguards and updated its usage policy to bar its Claude AI models from being used to develop new methods that could be used to break cryptography. ([The Hacker News](https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html))

**Windows IIS2Bleed flaw lets hackers steal ASP.NET keys, gain RCE**
A new vulnerability dubbed IIS2Bleed (CVE-2026-145705) in Microsoft Windows allows unauthenticated remote attackers to read server memory and steal sensitive data, potentially leading to remote code execution (RCE) under certain IIS/ASP.NET configurations. ([Bleeping Computer](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/))

**Microsoft warns of exploited Exchange zero-day**
Tracked as CVE-2026-145693, the security defect can be exploited without authentication, via crafted emails containing JavaScript code. ([SecurityWeek](https://www.securityweek.com/microsoft-warns-of-exploited-exchange-zero-day/))

## Can’t get enough Talos?

[**Beers with Talos: Ranking the biggest security stories of 2026**](https://www.buzzsprout.com/2033817/episodes/20237307)
For the last recording of 2026, Hazel, Dave, Bill and Joe sat down to do the official BWT ranking of the biggest security stories of the year. Disagreements, there were many. Topics include the wave of vulnerability disclosures, Mythos, how attackers are using AI, Qilin and The Gentlemen’s year in ransomware, the Hugging Face incident and the Binance cryptocurre...