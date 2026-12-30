---
title: Citrix says breach exposed customers’ device management credentials
url: https://therecord.media/citrix-cyberattack-breach-cloud
source: Over Security
date: 2026-12-29
fetch_date: 2026-12-30T08:51:49.659594
---

# Citrix says breach exposed customers’ device management credentials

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

![Citrix](https://cms.therecord.media/uploads/large_ave_calvar_8_8xu_Jp8_M_unsplash_a03b8ab318.jpg)

Credit: Ave Calvar / Unsplash

[Alexander Martin](/author/alexander-martin)December 29th, 2026

# Citrix says breach exposed customers’ device management credentials

Citrix said an attacker broke into one of its cloud services on Christmas Eve and stole customer data, potentially exposing the passwords and keys organizations use to manage their employees’ phones and laptops.

The company publicly [disclosed](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/) the breach Monday in a notice saying it had directly contacted affected customers. The notice did not identify which customers were affected or provide a total count.

Its impacted service, Citrix Endpoint Management (CEM), allows organizations to manage their staff’s devices from the cloud. According to an [estimate](https://enlyft.com/tech/products/citrix-endpoint-management-xenmobile) by sales intelligence firm Enlyft, there are roughly 1,700 organizations using Citrix’s device-management software, including hospitals, banks, insurers and government bodies.

Citrix said the potentially compromised data ranged from staff names, email addresses and mobile numbers through to device location histories and some of the most sensitive information the platform holds, including credentials, tokens, certificates and keys.

“We are treating every credential and key stored in the service for an affected customer as exposed,” Citrix said.

The attacker exploited a known vulnerability, tracked as [CVE-2026-90436](https://nvd.nist.gov/vuln/detail/cve-2026-90436), in Apache Axis 1.4 — an obsolete and unmaintained software component that lets programs exchange data over the web.

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) [added](https://www.cisa.gov/news-events/alerts/2026/11/18/cisa-adds-four-known-exploited-vulnerabilities-catalog) the bug to its Known Exploited Vulnerabilities catalog on November 18, more than a month before the breach.

Citrix has not said when it first learned its cloud service was vulnerable or when it discovered the intrusion.

The company said the attacker had gained control of one server and subsequently accessed other parts of the service, including customer databases and backups.

Citrix has advised all CEM cloud customers, whether or not they have been notified of the breach, to replace their API keys, tokens and certificates, reset directory credentials, change Wi-Fi and VPN passwords, and check for any unusual activity since December 24.

The company also urged customers to warn staff that attackers could use the compromised personal information for phishing by impersonating employees.

Citrix told customers to assess themselves whether they have notification obligations as a result of the data protection breach. Under European and British data protection laws, organizations are generally required to notify regulators within 72 hours of becoming aware of a reportable personal data breach.

Citrix said it had rebuilt the cloud service, replaced its own affected credentials and removed the vulnerable software component. It said it had found no evidence that other products were accessed. The company has not attributed the attack or said whether any of the stolen credentials have been used.

Customers running Citrix’s on-premises device-management software, XenMobile Server, were not affected by the cloud breach, although Citrix said in a separate [advisory](https://support.citrix.com/external/article/CTX697472) that attackers have exploited the same bug against unpatched XenMobile servers.

Cloud Software Group, which owns Citrix, as well as Britain’s Information Commissioner’s Office and the National Cyber Security Centre did not immediately respond to requests for comment.

* [News](/ukraine-says-starshield-working-again-after-disruption)
* [Cybercrime](/news/cybercrime)

[![Recorded Future](https://cms.therecord.media/uploads/2025_0514_Record_Ads_300x1050_1_0f2f11757e.png)](https://www.recordedfuture.com/?utm_source=therecord&utm_medium=referral&utm_content=post-sidebar-ad)

[![Recorded Future](https://cms.therecord.media/uploads/2025_0514_Record_Ads_970x250_1_d144dbf901.png)](https://www.recordedfuture.com/?utm_source=therecord&utm_medium=referral&utm_content=post-footer-ad)

No previous article

No new articles

[![Alexander Martin](https://cms.therecord.media/uploads/headshot_79eb085f87.jpeg)](/author/alexander-martin)

[Alexander Martin](/author/alexander-martin)

is the UK Editor for Recorded Future News. He was previously a technology reporter for Sky News and a fellow at the European Cyber Conflict Research Initiative, now Virtual Routes. He can be reached securely using Signal on: AlexanderMartin.79

## Briefs

* [Wyoming latest state to declare state of emergency after series of cyber intrusionsDecember 29th, 2026](/wyoming-state-government-cyberattacks)
* [Testing environment for two AI models penetrated by attacker, Google saysDecember 29th, 2026](/google-gemini-cyberattack-ai)
* [Yale New Haven Health to pay $7 million for cybersecurity failings leading to 2025 breachDecember 29th, 2026](/yale-new-haven-health-to-pay-7-million-for-breach)
* [University of Arizona delays classes after cyberattackDecember 28th, 2026](/arizona-cyberattack-university-ai)
* [Cyberattack disrupts access to hundreds of scientific journalsDecember 28th, 2026](/cyberattack-disrupts-access-to-science-journals)
* [Coinbase confirms security incident after $84 million stolen on Christmas DayDecember 28th, 2026](/coinbase-crypto-theft-cyberattack)
* [Fidelity becomes latest UK investment platform to report data breachDecember 23rd, 2026](/fidelity-uk-investment-platform-data-breach)
* [Suspected cyberattack disrupts major Russian pharmacy chainsDecember 22nd, 2026](/russia-pharmacies-cyberattack-outage)
* [US unseals indictment of two alleged members of ShinyHunters cybercrime groupDecember 21st, 2026](/shinyhunters-breachforums-suspects-us-indictment-unsealed)

[## HashWhisker: A New Windows RAT with 22 Commands

![HashWhisker: A New Windows RAT with 22 Commands](https://www.recordedfuture.com/research/media_10681ade6268ac8b1d27d98ed0cecc326ffc3e658.gif?width=1200&format=pjpg&optimize=medium)](https://www.recordedfuture.com/research/hashwhisker-windows-rat-analysis?utm_source=therecord&utm_medium=referral&utm_content=post-sidebar-insikt)

[## Quantum Risk: What Security Leaders Need to Know

![Quantum Risk: What Security Leaders Need to Know](https://www.recordedfuture.com/research/media_1a144a9c2c6bef1c44ab4376c518f531c09ceba33.gif?width=1200&format=pjpg&optimize=medium)](https://www.recordedfuture.com/research/post-quantum-cryptography-migration?utm_source=therecord&utm_medium=referral&utm_content=post-sidebar-insikt)

[## AI Is Both Target and Tool for Threat Actors

![AI Is Both Target and Tool for Threat Actors](https://www.recordedfuture.com/research/media_15c15b757c6f55b97ec2c3879d1f04245d718103c.gif?width=1200&format=pjpg&optimize=medium)](https://www.recordedfuture.com/research/ai-cyber-threat-trends-2026?utm_source=therecord&utm_medium=referral&utm_content=post-sidebar-insikt)

[## Prediction Markets Emerge as a New Vertical for Traffer Teams

![Prediction Markets Emerge as a New Vertical for Traffer Teams](https://www.recordedfuture.com/research/media_1ebf8896...