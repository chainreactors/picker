---
title: Microsoft Patch Tuesday for December 2026 — Snort rules and prominent vulnerabilities
url: https://blog.talosintelligence.com/microsoft-patch-tuesday-for-december-2026/
source: Over Security
date: 2026-12-08
fetch_date: 2026-12-09T13:51:05.237300
---

# Microsoft Patch Tuesday for December 2026 — Snort rules and prominent vulnerabilities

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

# Microsoft Patch Tuesday for December 2026 — Snort rules and prominent vulnerabilities

By
[Cisco Talos](https://blog.talosintelligence.com/author/cisco/)

Tuesday, December 8, 2026 16:47

[Patch Tuesday](https://blog.talosintelligence.com/category/microsoft-patch-tuesday/)

Microsoft has released its monthly security update for December 2026, which includes 1330 vulnerabilities affecting a range of products, including 108 that Microsoft marked as "critical."

Microsoft notes that 2 of the vulnerabilities disclosed this month have been exploited in the wild.

[*CVE-2026-145693*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) in Microsoft Exchange Server is described by Microsoft as follows: Improper neutralization of input during web page generation ('cross-site scripting') in Microsoft Exchange Server allows an unauthorized attacker to perform spoofing over a network. It has a CVSS base score of 9.3. Microsoft says a security update is forthcoming; its [*Exchange Team mitigation guidance*](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588) describes the available interim measures.

[*CVE-2026-139934*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) is an elevation of privilege vulnerability in Azure API Management. Incorrect authorization in Azure API Management allows an unauthorized attacker to elevate privileges over a network. It has a CVSS base score of 9.8.

Out of 108 "critical" vulnerabilities, 79 are remote code execution (RCE) vulnerabilities.

Microsoft considers exploitation of the following vulnerabilities more likely.

[*CVE-2026-130134*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-130134) is a remote code execution vulnerability in Microsoft Office Visio. Incorrect type conversion or cast in Microsoft Office Visio allows an unauthorized attacker to execute code over a network. It has a CVSS base score of 9.8.

Microsoft identified vulnerabilities in Windows Hyper-V: [*CVE-2026-116709*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-116709), [*CVE-2026-118284*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118284), [*CVE-2026-122203*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122203), [*CVE-2026-122272*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122272), [*CVE-2026-122200*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122200), [*CVE-2026-122209*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122209), [*CVE-2026-128272*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128272), [*CVE-2026-125611*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125611), [*CVE-2026-144368*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144368) and [*CVE-2026-144367*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144367).

[*CVE-2026-116709*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-116709) is a remote code execution vulnerability in Windows Hyper-V. Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. It has a CVSS base score of 7.5.

[*CVE-2026-118284*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118284) is a remote code execution vulnerability in Windows Hyper-V. Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. It has a CVSS base score of 7.5.

[*CVE-2026-122203*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122203) is a remote code execution vulnerability in Windows Hyper-V. Use after free in Windows Hyper-V allows an authorized attacker to execute code locally. It has a CVSS base score of 7.5.

[*CVE-2026-122272*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122272) is a remote code execution vulnerability in Windows Hyper-V. Concurrent execution using shared resource with improper synchronization ('race condition') in Windows Hyper-V allows an authorized attacker to execute code locally. Microsoft lists Use After Free. It has a CVSS base score of 7.0.

[*CVE-2026-122200*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122200) is a remote code execution vulnerability in Windows Hyper-V. Heap-based buffer overflow in Windows Hyper-V allows an authorized attacker to execute code locally. It has a CVSS base score of 7.5.

[*CVE-2026-122209*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-122209) is a remote code execution vulnerability in Windows Hyper-V. Release of invalid pointer or reference in Windows Hyper-V allows an authorized attacker to execute code locally. It has a CVSS base score of 7.5.

[*CVE-2026-128272*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-128272) is an elevation of privilege vulnerability in Windows Hyper-V. Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally. It has a CVSS base score of 7.5.

[*CVE-2026-125611*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-125611) is an elevation of privilege vulnerability in Windows Hyper-V. Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges locally. Microsoft lists Untrusted Pointer Dereference. It has a CVSS base score of 7.0.

[*CVE-2026-144368*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144368) is an elevation of privilege vulnerability in Windows Hyper-V. Use after free in Windows Hyper-V allows an authorized attacker to elevate privileges over a network. It has a CVSS base score of 8.0.

[*CVE-2026-144367*](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-144367) is an elevation of privilege vulnerability in Windows Hyper-V. Heap-based b...