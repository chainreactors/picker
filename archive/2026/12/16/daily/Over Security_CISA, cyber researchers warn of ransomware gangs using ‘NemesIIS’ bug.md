---
title: CISA, cyber researchers warn of ransomware gangs using ‘NemesIIS’ bug
url: https://therecord.media/cisa-researchers-warn-of-ransomware-gangs-exploiting-nemesIIS
source: Over Security
date: 2026-12-16
fetch_date: 2026-12-17T07:59:00.333630
---

# CISA, cyber researchers warn of ransomware gangs using ‘NemesIIS’ bug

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

![ransomware keys](https://cms.therecord.media/uploads/large_lock_ransomware_1a1309f188.jpg)

Image: Sasun Bughdaryan via Unsplash

[Jonathan Greig](/author/jonathan-greig)December 16th, 2026

# CISA, cyber researchers warn of ransomware gangs using ‘NemesIIS’ bug

Ransomware gangs are increasingly exploiting a critical vulnerability in Microsoft’s web server software, with researchers documenting one attack in which hackers went from initial intrusion to deployment in just 57 seconds.

The findings come from a report [published](https://www.threatdown.com/blog/from-nemesiis-exploit-to-weaxor-ransomware-in-57-seconds/) this week from cybersecurity firm ThreatDown that examined how Weaxor ransomware actors are exploiting the bug known colloquially as NemesIIS. Researchers at cybersecurity firm Sophos also [reported](https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware) Weaxor ransomware actors exploiting the bug — tracked as CVE-2026-142748 — with one software company having systems encrypted in less than 24 hours.

The federal cybersecurity agency and several cybersecurity firms are now warning that ransomware gangs are widely targeting systems vulnerable to NemesIIS, which affects Microsoft’s web server software for Windows known as Internet Information Services (IIS).

The bug is one of the first widely exploitable vulnerabilities to emerge after the proliferation of AI tools that make it trivial to launch attacks against organizations. In addition to IIS being deployed across many commonly used systems like Microsoft Exchange and SharePoint, attackers don’t need credentials, a phishing lure or any user interaction to exploit it.

Multiple cybersecurity experts who spoke to Recorded Future News said ransomware gangs are joining other attackers in targeting the bug, which [emerged on December 9](https://therecord.media/microsoft-nemesiis-bug-another-patch-tuesday-record) and was mass exploited within 24 hours.

The Cybersecurity and Infrastructure Security Agency (CISA) [added](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?search=CVE-2026-142748+&field_date_added_wrapper=all&field_cve=&sort_by=field_date_added&items_per_page=20&url=) CVE-2026-142748 to its catalog of exploited bugs in recent days and added a special tag to confirm that it is being used by ransomware gangs in attacks.

Incident responders at Arctic Wolf said they investigated one incident where the same server was compromised twice within approximately 10 hours.

During the second compromise, attackers gained elevated privileges and quickly distributed ransom notes, encrypting files with the Sorry ransomware. Other experts have [seen](https://www.seqrite.com/blog/sorry-ransomware-campaign-exploits-unpatched-iis-servers-via-nemesiis-flaw/) the Sorry ransomware gang [exploiting](https://otx.alienvault.com/pulse/6b1ff04c937ab1bc954ff2dc/) NemesIIS as well.

Huntress manager Ben Bernstein said that since December 12, they’ve seen ransomware on 13 servers. While patching the bug closes the hole, it doesn’t remove someone who’s already inside, he explained.

The bug has caused alarm because of how widely deployed Microsoft IIS is. Everything from the most minor hobby web applications, internally developed and long forgotten web applications, all the way through to some of the most widely used and deployed web applications like Microsoft SharePoint could be affected.

Since it emerged, Microsoft has [confirmed](https://therecord.media/nemesiis-autohunt) that hackers developed a computer worm that exploits it, allowing a strain of malware to spread automatically between vulnerable web servers.

Among the victims is Japanese cybersecurity giant Trend Micro, which [disclosed](https://therecord.media/trend-micro-nemesiis-breach) Tuesday that hackers had stolen passwords and other personal information from its partner portal. Etherscan, a popular analytics platform for the Ethereum blockchain, also [reported](https://status.etherscan.io/incidents/q6ybsk24b2rw) a security incident tied to NemesIIS.

Several researchers told Recorded Future News that they found multiple systems used by federal agencies vulnerable to the bug and exposed to the internet. Both [Reuters](https://www.reuters.com/legal/government/us-space-energy-patent-agencies-hit-by-new-ai-hacking-wave-data-shows-2026-12-14/) and [Cybersecurity Dive](https://www.cybersecuritydive.com/news/cyberattacks-government-agencies-nemesiis-cisa-congress/886031/) reported this week that more than a dozen federal agencies were [breached](https://infrawatch.com/blog/artex-us-government-servers-nemesiis) as a result of [NemesIIS exploitation](https://socradar.io/blog/us-government-exploitation-nemesiis-cve-2026-142748/?_sp=b7b19d70-a9f4-4298-8254-d437aac48173.1797447161516).

Mayuresh Dani, a security research manager at Qualys, explained that Exchange, SharePoint, WSUS, RD Web Access and third-party ASP.NET applications that use IIS are all exposed.

“All it takes is just one web request to exploit CVE-2026-142748 that lets a threat actor run code on an IIS server without logging in,” Dani said. “There are reports of attacks downloading a ransomware in as little as 57 seconds post compromise. No human led systems today can triage an alert that fast.”

Huntress’ Bernstein said much of the exploitation they are seeing is not tied to a specific group or country because of how easy NemesIIS is to exploit. Because the bar is so low, everyone from script kiddies to organized cybercrime groups and nation-states are targeting it.

In some cases, they have seen unrelated groups going after the same servers and competing for them, with some killing off rival cryptominers once they’re in and others stealing credentials, Bernstein said.

“Most of this activity doesn’t look targeted. It’s the usual mass exploitation pattern: scan the internet, get in wherever possible, then figure out who you hit and how to make money off them,” he said. “So far that’s meant exploitation on at least 3,700 servers across about 3,300 organizations, mostly small and mid-sized businesses, about two-thirds of them in the U.S.”

* [Cybercrime](/news/cybercrime)
* [Government](/news/government)
* [News](/ukraine-says-starshield-working-again-after-disruption)

[![Recorded Future](https://cms.therecord.media/uploads/2025_0514_Record_Ads_300x1050_1_0f2f11757e.png)](https://www.recordedfuture.com/?utm_source=therecord&utm_medium=referral&utm_content=post-sidebar-ad)

[![Recorded Future](https://cms.therecord.media/uploads/2025_0514_Record_Ads_970x250_1_d144dbf901.png)](https://www.recordedfuture.com/?utm_source=therecord&utm_medium=referral&utm_content=post-footer-ad)

No previous article

No new articles

[![Jonathan Greig](https://cms.therecord.media/uploads/DSC_0283_1_a6f4e4e315.jpg)](/author/jonathan-greig)

[Jonathan Greig](/author/jonathan-greig)

is a Breaking News Reporter at Recorded Future News. Jonathan has worked across the globe as a journalist since 2014. Before moving back to New York City, he worked for news outlets in South Africa, Jordan and Cambodia. He previously covered cybersecurity at ZDNet and TechRepublic.

## Briefs

* [Hackers target Israeli company with military ties in destructive cyberattackDecember 16th, 2026](/hackers-target-israeli-company-with-military-ties-iran)
* [Kazu ransomware suspect arrested in Morocco after US, New Zealand take down infrastructureDecember 14th, 2026](/ransomware-kazu-mor...