---
title: Microsoft Patch Tuesday: December 2026, (Tue, Dec 8th)
url: https://isc.sans.edu/diary/rss/33588
source: SANS Internet Storm Center, InfoCON: green
date: 2026-12-08
fetch_date: 2026-12-09T13:51:18.244771
---

# Microsoft Patch Tuesday: December 2026, (Tue, Dec 8th)

# [Internet Storm Center](/)

[Sign In](/login.html)
[Sign Up](/register.html)

Handler on Duty: [Manuel Humberto Santander Pelaez](/handler_list.html#manuel-humberto-santander-pelaez "Manuel Humberto Santander Pelaez")

Threat Level: [green](/infocon.html)

* [previous](/diary/33584)

Click [HERE](https://www.sans.org/profiles/dr-johannes-ullrich) to learn more about classes Johannes is teaching for SANS

# [Microsoft Patch Tuesday: December 2026](/forums/diary/Microsoft%2BPatch%2BTuesday%2BDecember%2B2026/33588/)

**Published**: 2026-12-08. **Last Updated**: 2026-12-08 22:19:54 UTC
**by** [Johannes Ullrich](https://isc.sans.edu/handler_list.html#johannes-ullrich) (Version: 1)

[0 comment(s)](/diary/Microsoft%2BPatch%2BTuesday%2BDecember%2B2026/33588/#comments)

Microsoft today published patches for 1,329 vulnerabilities. Two of these vulnerabilities are already being exploited, and two others have already been made public. 107 of the vulnerabilities are marked as critical. This continues the recent trend of large Patch Tuesday releases exceeding 1,000 vulnerabilities.

### Noteworthy Vulnerabilities

**CVE-2026-145705**: This "iis2bleed" vulnerability appears to be trivially exploitable to obtain secrets like web.config from IIS. I would patch this one first (this week!). <https://iis2bleed.com/>

**CVE-2026-145693**: Microsoft published an advisory regarding this vulnerability this weekend, providing a workaround. This XSS vulnerability requires some user interaction and only affects Outlook Web Access.

**CVE-2026-139934**: This Azure API Management Elevation of Privilege Vulnerability is already being exploited. The issue was fixed in November, but customers must still rotate affected keys. This is why this is not marked as "no customer action required".

**Microsoft Exchange Server Remote Code Execution Vulnerabilities**: Several critical vulnerabilities affect Microsoft Exchange Server. These are patched in addition to the spoofing vulnerability that is already being exploited.

**various Microsoft Office Vulnerabilities**: A large number of vulnerabilities, critical and important, affect Microsoft Office products.

**Hyper-V**: Another focus of this update is Hyper-V, with around 30 different vulnerabilities being addressed, many of them critical. /p>

But the main feature is not the criticality of the vulnerabilities or the two already-exploited vulnerabilities, but the sheer number. Do not attempt to treat them individually. Spend time patching, not discussing what may or may not need patching.

| Description | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE | Disclosed | Exploited | Exploitability (old versions) | current version | Severity | CVSS Base (AVG) | CVSS Temporal (AVG) |
| .NET Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-128145](/vuln.html?cve=2026-128145) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133285](/vuln.html?cve=2026-133285) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133286](/vuln.html?cve=2026-133286) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-136570](/vuln.html?cve=2026-136570) | No | No | - | - | Important | 7.5 | 6.5 |
| .NET Framework Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-142748](/vuln.html?cve=2026-142748) | No | No | - | - | Critical | 9.8 | 8.5 |
| .NET Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-133287](/vuln.html?cve=2026-133287) | No | No | - | - | Important | 5.9 | 5.2 |
| .NET Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-133293](/vuln.html?cve=2026-133293) | No | No | - | - | Important | 8.1 | 7.1 |
| .NET Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-133284](/vuln.html?cve=2026-133284) | No | No | - | - | Important | 7.4 | 6.4 |
| [CVE-2026-133301](/vuln.html?cve=2026-133301) | No | No | - | - | Important | 5.9 | 5.2 |
| .NET Spoofing Vulnerability | | | | | | | |
| [CVE-2026-118738](/vuln.html?cve=2026-118738) | No | No | - | - | Important |  |  |
| ASP.NET Core Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-133288](/vuln.html?cve=2026-133288) | No | No | - | - | Important | 5.9 | 5.2 |
| [CVE-2026-133289](/vuln.html?cve=2026-133289) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133291](/vuln.html?cve=2026-133291) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-133292](/vuln.html?cve=2026-133292) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133295](/vuln.html?cve=2026-133295) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-133296](/vuln.html?cve=2026-133296) | No | No | - | - | Important | 3.7 | 3.2 |
| [CVE-2026-133298](/vuln.html?cve=2026-133298) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133299](/vuln.html?cve=2026-133299) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-133302](/vuln.html?cve=2026-133302) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-136568](/vuln.html?cve=2026-136568) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-136572](/vuln.html?cve=2026-136572) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-136580](/vuln.html?cve=2026-136580) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-136581](/vuln.html?cve=2026-136581) | No | No | - | - | Important | 6.5 | 5.7 |
| ASP.NET Core Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-133290](/vuln.html?cve=2026-133290) | No | No | - | - | Important | 7.5 | 6.5 |
| ASP.NET Core Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-133297](/vuln.html?cve=2026-133297) | No | No | - | - | Important | 5.9 | 5.2 |
| Active Directory Domain Services Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-142726](/vuln.html?cve=2026-142726) | No | No | - | - | Important | 7.0 | 6.1 |
| Application Information Services Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122898](/vuln.html?cve=2026-122898) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125502](/vuln.html?cve=2026-125502) | No | No | - | - | Important | 7.8 | 6.8 |
| Application Virtualization Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122894](/vuln.html?cve=2026-122894) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122953](/vuln.html?cve=2026-122953) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124111](/vuln.html?cve=2026-124111) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124117](/vuln.html?cve=2026-124117) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124128](/vuln.html?cve=2026-124128) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142674](/vuln.html?cve=2026-142674) | No | No | - | - | Important | 7.0 | 6.1 |
| Azure API Management Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-139934](/vuln.html?cve=2026-139934) | No | Yes | - | - | Critical | 9.8 | 9.1 |
| Azure Arc SQL Server Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-126521](/vuln.html?cve=2026-126521) | No | No | - | - | Important | 7.8 | 7.0 |
| Azure CLI Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125590](/vuln.html?cve=2026-125590) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-126522](/vuln.html?cve=2026-126522) | No | No | - | - | Important | 7.8 | 6.8 |
| Azure Center for SAP Solutions Remote Code Execution Vulnerability  (no customer action required) | | | | | | | |
| [CVE-2026-133300](/vuln.html?cve=2026-133300) | No | No | - | - | Critical | 10.0 | 8.7 |
| Azure CycleCloud Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-121666](/vuln.html?cve=2026-121666) | No | No | - | - | Important | 8.1 | 7.1 |
| Azure CycleCloud Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-120781](/vuln.html?cve=2026-120781) | No | No | - | - | Important | 6.5 | 5.7 |
| Azure DevOps Server Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-130223](/vuln.html?cve=2026-130223) | No | No | - | - | Important | 8.8 | 7.7 |
| Azure Functions Spo...