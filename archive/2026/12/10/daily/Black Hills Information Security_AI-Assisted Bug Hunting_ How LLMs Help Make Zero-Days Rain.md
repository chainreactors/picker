---
title: AI-Assisted Bug Hunting: How LLMs Help Make Zero-Days Rain
url: https://www.blackhillsinfosec.com/ai-assisted-bug-hunting/
source: Black Hills Information Security
date: 2026-12-10
fetch_date: 2026-12-11T17:19:53.126643
---

# AI-Assisted Bug Hunting: How LLMs Help Make Zero-Days Rain

[Skip to main content](#main-content)

[![BHIS](/uploads/media/bhis-text-bhis-f909d4808e69428ba2547d42a650842f.png)![BHIS](/uploads/media/bhis-text-bhis-light-f0fc7d40d92b4eccb72ef18ffe68bef6.png)](/)

Services

[All Services](/services/ "All Services")

[Penetration Testing](/services/traditional-penetrating-testing/ "Penetration Testing")

[Continuous Penetration Testing](/services/antisoc/ "Continuous Penetration Testing")

[Web Application Testing](/services/web-appllication-testing/ "Web Application Testing")

[ActiveSOC](https://activesoc.blackhillsinfosec.com/ "ActiveSOC")

[Fusion PenTest](/fusion-penetration-testing/ "Fusion PenTest")

[AI Security Assessments](/services/ai-security-assessments/ "AI Security Assessments")

[Incident Response](/services/incident-response/ "Incident Response")

[Blue Team Services](/services/blue-team-services/ "Blue Team Services")

[Blockchain Security](/services/blockchain-security/ "Blockchain Security")

[High-Profile Risk Assessments](/services/high-profile-risk-assessments/ "High-Profile Risk Assessments")

[Complete Service Guide](/services/complete-service-guide/ "Complete Service Guide")

[Security Maturity Model](/security-maturity-model/ "Security Maturity Model")

[Governance, Risk and Compliance](/grc/ "Governance, Risk and Compliance")

[Contact Us](/contact-us/ "Contact Us")[BHIS Europe](/eu/ "BHIS Europe")

About Us

[BHIS Tribe of Companies](/bhis-tribe-of-companies/ "BHIS Tribe of Companies")

[Leadership Team](/about/leadership/ "Leadership Team")

[All Staff](/about/admin-staff/ "All Staff")

[Security Consultants](/about/security-consultants/ "Security Consultants")

[BHIS Privacy Policy](/bhis-online-privacy-policy/ "BHIS Privacy Policy")

Free Resources

[Blogs](/blog/ "Blogs")

[Webcasts](/webcasts/ "Webcasts")

[Free Cyber Security Tools](/free-cybersecurity-tools/ "Free Cyber Security Tools")

[Free Cybersecurity Webcasts](/free-cybersecurity-webcasts/ "Free Cybersecurity Webcasts")

[BHIS Podcasts](/bhis-podcasts/ "BHIS Podcasts")

[RITA](/rita/ "RITA")

Training

[BHIS & Antisyphon Training](/bhis-and-antisyphon-training/ "BHIS & Antisyphon Training")

[Wild West Hackin' Fest](/wild-west-hackin-fest/ "Wild West Hackin' Fest")

Community

[Connect](/community/ "Connect")

[Discord](https://discord.gg/BHIS "Discord")

[LinkedIn](https://www.linkedin.com/company/black-hills-information-security/ "LinkedIn")

[YouTube](https://www.youtube.com/c/BlackHillsInformationSecurity/videos "YouTube")

[Bluesky](https://bsky.app/profile/bhinfosecurity.bsky.social "Bluesky")

[Twitter/X](https://twitter.com/BHinfoSecurity "Twitter/X")

[Upcoming Events](/community/events/ "Upcoming Events")

Fun Stuff

[Backdoors and Breaches](/tools/backdoorsandbreaches/ "Backdoors and Breaches")

[Free Lab Fridays](/free-lab-fridays/ "Free Lab Fridays")

[Merch, Zines & More](/spearphish-general-store/ "Merch, Zines & More")

[PROMPT# Zine](/prompt-zine/ "PROMPT# Zine")

[REKCAH](/rekcah/ "REKCAH")

[Books](/tools/books/ "Books")

[Game of Life](/game-of-life/ "Game of Life")

1. [Home](/)
2. [Blog](/blog)
3. AI-Assisted Bug Hunting: How LLMs Help Make Zero-Days Rain

[AI](/blog?topic=AI)[Offensive Security](/blog?topic=Offensive%20Security)[Zero Day](/blog?topic=Zero%20Day)[Bug Hunting](/blog?topic=Bug%20Hunting)[Windows](/blog?topic=Windows)[Reverse Engineering](/blog?topic=Reverse%20Engineering)

![Matthew Eidelberg](/uploads/media/team/matthew-eidelberg.jpeg)

[Matthew Eidelberg](/blog?author=matthew-eidelberg "See all posts by Matthew Eidelberg")Security Consultant

![](/uploads/media/ai-assisted-bug-hunting-1c9a25fa529242d9903e2b3063884c86.png)

Security researchers have been using large language models daily for the past two years. How AI changes the work in practice, and who is producing results with it, is worth examining with specifics.

This post attempts to answer that question with specifics rather than speculation. What follows is a walkthrough of two Windows local privilege escalation zero-days, both now patched by Microsoft, that were discovered and weaponized with significant AI assistance. The vulnerabilities are real, the exploits work, and the process is repeatable. After the technical details, the post breaks down exactly how AI factored into the research: what worked, what did not, and what other researchers and defenders should take away from it.

## The Vulnerability Class: Phantom DLL Hijacking

Both discoveries fall into the same well-known class: phantom DLL hijacking. The pattern is straightforward. A Windows service running as NT AUTHORITY\SYSTEM calls LoadLibraryW with a bare filename, no full path, no LOAD\_LIBRARY\_SEARCH\_SYSTEM32 flag, for a DLL that does not actually exist anywhere on the system. Because the filename is unqualified, Windows walks the entire DLL search order, eventually reaching directories in the system PATH. If any of those directories are writable by a standard user, an attacker can plant a payload DLL and have it loaded by the SYSTEM service. Standard user to SYSTEM in one step, no UAC bypass required.

Phantom DLL hijacking has been documented for over a decade. The technique is not novel. What changed is the ability to systematically hunt for instances of it at a pace that was not previously practical for a single researcher. Traditionally, finding phantom DLL candidates involves manually auditing service binaries, setting up Process Monitor filters, rebooting, triggering services, and reviewing thousands of file-not-found events. It is effective but slow, the kind of work where a researcher can spend days and find nothing, or miss a result because the right code path was never triggered.

And yet, the pattern keeps resurfacing. In late 2026, php2shell (CVE-2026-109618 and CVE-2026-109619) gave attackers unauthenticated remote code execution through the PHP engine itself. The flaw was in the language runtime itself, not a plugin or a misconfiguration. A flaw that fundamental, hiding in one of the most widely deployed runtimes on the internet, for years. And it was found by a skilled researcher who understood the target deeply, not by someone typing "find me a PHP zero-day" into a chat window. These are old patterns hiding in plain sight, rediscovered because someone with the right expertise finally looked at the right component at the right time. The attack surface for these kinds of foundational flaws is far larger than most people realize.

![](/uploads/content/a6d6fde1cc724e94a46823a4d614d7a0.png)

Using an AI-augmented research process, one researcher identified two exploitable instances in default Windows services. Both have since been patched by Microsoft.

## The Writable PATH Problem

Both vulnerabilities depend on a writable directory existing in the system PATH. This is more common than it should be. The root of C:\ grants BUILTIN\Users and Authenticated Users the ability to create subdirectories and files by default. When software installers place applications at paths like C:\Python312, C:\Ruby32-x64\bin, C:\Go\bin, or C:\nodejs, those directories often inherit the permissive ACLs from C:\ rather than being locked down like C:\Program Files. On a significant number of real-world Windows installations, particularly developer workstations and enterprise endpoints, at least one directory in the system PATH is writable by a standard user.

## Vulnerability 1: StorSvc — Instant Privilege Escalation

The first discovery is in the Windows Storage Service (StorSvc). This service runs as NT AUTHORITY\SYSTEM and exposes an RPC interface over the ncalrpc transport. When the RPC method SvcResetUICC (opnum 6) is invoked, the service calls LoadLibraryW("SprintCSP.dll"). This DLL does not ship with Windows. It is not present in System32, SysWOW64, or anywhere else on any default installation.

The RPC method is callable by any authenticated user with no privilege check, no elevation, and no special group membership. Both parameters can be zero. The call is...