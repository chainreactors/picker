---
title: Defenders warn of ‘NemesIIS’ as Microsoft breaks another Patch Tuesday record
url: https://therecord.media/microsoft-nemesiis-bug-another-patch-tuesday-record
source: Over Security
date: 2026-12-09
fetch_date: 2026-12-10T16:07:21.440577
---

# Defenders warn of ‘NemesIIS’ as Microsoft breaks another Patch Tuesday record

![](https://recordedfuture.matomo.cloud/matomo.php?idsite=2&rec=1)

[![Cyber Security News  | The Record](https://cms.therecord.media/uploads/The_Record_Centered_9b27d79125.svg)](/)

* [Leadership](/news/leadership)
* [Cybercrime](/news/cybercrime)
* [Nation-state](/news/nation-state)
* [Influence Operations](/news/influence-operations)
* [Technology](/news/technology)

* [Cyber Daily®](https://therecord.media/subscribe)
* [Click Here Podcast](/podcast)

Go

Subscribe to The Record

[✉️ Free Newsletter](/subscribe)

![Microsoft sign](https://cms.therecord.media/uploads/large_Microsoft_2e121dcbbb.jpg)

Image: Simon Ray via Unsplash

[Jonathan Greig](/author/jonathan-greig)December 9th, 2026

# Defenders warn of ‘NemesIIS’ as Microsoft breaks another Patch Tuesday record

Several incident response firms said hackers are targeting a new Microsoft vulnerability that affects a critical framework that supports web application development.

Cybersecurity experts [raised](https://www.vulncheck.com/blog/cve-2026-142748-nemesiis) alarms on Tuesday evening about [CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) — a bug affecting Microsoft’s web server software for Windows known as Internet Information Services (IIS).

Dubbed “NemesIIS,” the vulnerability carries a severity score of 9.8 and could allow attackers to compromise servers, steal sensitive information or move laterally around a corporate network.

A proof-of-concept (PoC) exploit was released and Microsoft published a fix for the bug within its Patch Tuesday [release](https://x.com/msftsecresponse/status/2130361832456192330), which had 1,329 vulnerabilities.

The bug was [discovered](https://www.slcyber.io/research/nemesiis) by Searchlight Cyber, which used OpenAI's Daybreak models to find it. Searchlight Cyber security researcher Adam Kues [shared](https://vimeo.com/1253567565?fl=pl&fe=ti) a video showing the bug being used.

“Working together with OpenAI and utilizing extended access to their cyber-capable frontier Daybreak models we were able to further map out the extent of the affected systems and develop multiple mitigation options for this vulnerability,” Kues said. “These were shared with both Cloudflare and Akamai to incorporate into their product as a first line of defence.”

Searchlight Cyber and OpenAI jointly reported the vulnerability to Microsoft on December 2 and initially said they would not publish a technical write up “given the widespread use of Microsoft IIS and the easy-to-exploit nature of the vulnerability.” The full writeup was [released](https://www.slcyber.io/research/nemesiis-writeup) on Wednesday in light of the widespread exploitation attempts.

Government agencies in [the U.K.](https://www.ncsc.gov.uk/news/active-exploitation-of-vulnerability-affecting-microsoft-net-framework-aspnet) and [Turkey](https://x.com/cbsiberguvenlik/status/2130731414186319914) also released warnings about the vulnerability.

Balazs Greksza, director of threat response at Ontinue, said organizations should prioritize remediation of affected IIS and ASP.NET environments in light of the critical severity, lack of authentication requirements, availability of public exploit code, and reported exploitation activity.

Organizations hosting externally accessible web applications, customer portals, authentication services, line-of-business applications, or legacy enterprise workloads on IIS should consider this vulnerability a high-priority remediation item, Greksza added.

Cybersecurity firm Huntress [said](https://x.com/huntresslabs/status/2130710953868357668) that it saw over 532 servers in about 465 organizations impacted by NemesIIS on Wednesday. Hackers using the bug were deploying cryptominers, stealing credentials and finding ways to escalate their privileges.

Multiple companies said they are seeing widespread exploitation on Wednesday, including the [Shadowserver Foundation](https://x.com/shadowserver/status/2130669088393289759), [GreyNoise](https://x.com/imposecost/status/2130536173399335374), [Defused](https://x.com/defusedcyber/status/2130625643742147024) [and](https://blog.previdian.com/nemesiis-cve-2026-142748-what-we-know-so-far/) [more](https://x.com/wiz_io/status/2130643290529874301).

Jake Knott, head of threat intelligence at watchTowr, said their system monitored attackers moving from probing and testing the bug to full on exploitation within hours of the vulnerability being publicized.

Attackers are now spraying the internet aggressively from anonymous or disposable IP addresses, Knott added.

“As we speak, we have observed a variety of different payloads designed to exploit the vulnerability and perform benign math calculations, return a known value, all the way to executing code and pulling down second-stage malware,” Knott said.

## IIS, everywhere

Knott explained that the blast radius for the bug is large because of how widely used Microsoft IIS is.

Everything from the most minor hobby web applications, internally developed and long forgotten web applications, all the way through to some of the most widely used and deployed web applications like Microsoft SharePoint, Sitecore, and more could be affected, he said.

“The potential attack surface for this vulnerability is astonishing, and we expect we’ll continue fighting instances of this vulnerability for the foreseeable future, and continuing to identify places it pops up,” Knott added.

The bug was among [more than 1,300](https://msrc.microsoft.com/update-guide/releaseNote/2026-Dec) disclosed by Microsoft in yet another large Patch Tuesday release.

Microsoft VP Tom Gallagher said in a blog post on Wednesday that this month’s release had more bugs than all of 2025 combined and he warned that the pace of discovery is likely to continue in the near term due to powerful new AI tools.

From July 2025 to June 2026, Microsoft paid $20 million in bug bounties and in the five months since then, they spent another $40 million on bounty awards.

Microsoft saw a 1,600% increase in monthly vulnerability reports year-over-year, with the share of high-impact bugs doubling.

Tenable engineer Satnam Narang said the problem extends beyond Microsoft and has also impacted Oracle’s patch updates and several others by large tech companies.

“What used to be a yearly record has become a monthly record, with no signs of stopping,” Narang said. “If the rate of the last few months of this year continues (~1,269 CVEs per month), 2027 is likely to see anywhere between 12,000 to 15,000 CVEs patched, which would represent an 86% to 135% increase.”

* [Technology](/news/technology)
* [News](/ukraine-says-starshield-working-again-after-disruption)

[![Recorded Future](https://cms.therecord.media/uploads/2025_0514_Record_Ads_300x1050_1_0f2f11757e.png)](https://www.recordedfuture.com/?utm_source=therecord&utm_medium=referral&utm_content=post-sidebar-ad)

[![Recorded Future](https://cms.therecord.media/uploads/2025_0514_Record_Ads_970x250_1_d144dbf901.png)](https://www.recordedfuture.com/?utm_source=therecord&utm_medium=referral&utm_content=post-footer-ad)

No previous article

No new articles

[![Jonathan Greig](https://cms.therecord.media/uploads/DSC_0283_1_a6f4e4e315.jpg)](/author/jonathan-greig)

[Jonathan Greig](/author/jonathan-greig)

is a Breaking News Reporter at Recorded Future News. Jonathan has worked across the globe as a journalist since 2014. Before moving back to New York City, he worked for news outlets in South Africa, Jordan and Cambodia. He previously covered cybersecurity at ZDNet and TechRepublic.

## Briefs

* [GCHQ’s recruitment problem is getting worse, watchdog figures showDecember 10th, 2026](/gchq-recruitment-problem-getting-worse)
* [UK’s governing Labour Party hit by cyber incidentDecember 10th, 2026](/uk-labour-party-cyberattack)
* [International Bank of Commerce says hackers stole customer data before extortion threatDecember 9th, 2026](/texas-bank-cyberattack-ransomware)
* [Major cybe...