---
title: British tax agency was hacked and never told 8.5 million people their data was stolen
url: https://therecord.media/british-tax-agency-hacked-and-never-told-victims
source: Over Security
date: 2026-12-18
fetch_date: 2026-12-19T07:12:24.780508
---

# British tax agency was hacked and never told 8.5 million people their data was stolen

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

![hm treasury](https://cms.therecord.media/uploads/large_hm_treasury_uk_8ea4a50221.jpg)

U.K. government offices housing HM Treasury. Image: Kurt Bauschardt via Wikimedia Commons (CC BY-SA 2.0)

[Alexander Martin](/author/alexander-martin)December 18th, 2026

# British tax agency was hacked and never told 8.5 million people their data was stolen

His Majesty’s Revenue and Customs (HMRC) — the British tax agency — knew about a nearly six-year-old flaw in one of its servers and decided not to fix it. Five months later, hackers exploited the flaw to steal the names and addresses of 8.5 million people who still have not been informed about the breach.

The Information Commission, Britain’s data protection watchdog, reprimanded HMRC on Friday over its failure to patch [CVE-2017-10271](https://nvd.nist.gov/vuln/detail/cve-2017-10271) — an “easily exploitable” vulnerability in Oracle’s WebLogic server first disclosed in 2017.

According to the reprimand, HMRC only learned of the vulnerability in its systems in March 2023. At the time, it judged the risk “acceptable” because it had planned to imminently migrate out of the data center where the vulnerable server sat.

However, the imminent migration deadline slipped and later that year hackers used the vulnerability to break into HMRC’s servers, without the agency detecting the intrusion.

In January 2024, three months after the attackers’ last recorded activity in HMRC’s systems, Britain’s National Cyber Security Centre alerted HMRC to the breach.

As of publication, HMRC has still not told the 8.5 million people affected that their data was compromised.

In a statement issued in response to the reprimand, HMRC’s Permanent Secretary John-Paul Marks [said](https://www.gov.uk/government/publications/hmrcs-response-to-the-information-commission-report/hmrcs-response-to-the-information-commission-report-on-a-2023-data-incident) the agency accepts the ICO’s findings “in full.”

“We accept the ICO’s findings and recognise the seriousness of this incident we reported in 2024. Customers do not need to contact us,” said Marks.

“No customer accounts were accessed, and we’ve found no evidence of financial loss to taxpayers. We’ve fixed the issues identified by the ICO, strengthened our security checks and monitoring, and are replacing older technology with more modern systems.”

HMRC’s own breach report, quoted in the reprimand, warned that those affected “could become the target to subsequent phishing attacks” and that their details “could be sold on the dark web for other criminals to use.”

## Six years unpatched

The WebLogic bug was reported to HMRC by a third party in March 2023. The agency’s own patch policy, established two months earlier, required high-risk fixes to be applied within 30 days.

By the government’s own Cyber Essentials standard, which the regulator called the minimum for organizations of all sizes, high-risk vulnerabilities need to be patched within 14 days.

HMRC told the ICO that patching the aging system “required a high degree of planning” and could have disrupted critical customer-facing services. The ICO found the risk to the personal data held on the system should have “outweighed the burden and associated costs” of patching it.

After compromising HMRC’s systems, the attackers extracted data “on multiple occasions” according to the reprimand, and remained active in the tax man’s networks until at least October 25, 2023.

HMRC said the attacker also attempted to exploit a second unpatched vulnerability, [CVE-2020-2555](https://nvd.nist.gov/vuln/detail/cve-2020-2555?utm_source=chatgpt.com), to gain further access to its network although it said this attempt failed.

According to the reprimand, HMRC had neither scanned the affected systems for vulnerabilities nor conducted penetration tests before the hackers broke in. It eventually began patching the systems in February 2024 and did not finish until December that year.

The ICO concluded that the breach “could have been avoided” and found that HMRC had violated Britain’s data protection legislation from its entry into force in 2018 until 2024.

The stolen data came from HMRC call center records and includes callers’ names, addresses and the dates and times they contacted the agency.

The regulator did not find that HMRC had been required to notify those affected. It acknowledged, however, that without notification people “may therefore have been unable to properly attribute any harm” to the breach. The absence of complaints, it said, did not establish an absence of harm.

The regulator previously reprimanded HMRC in January 2022 and required it to improve its security. It finally stopped requiring progress reports from the agency on August 25, 2023 — a week before the attack began.

HMRC said it expects to close its remaining legacy data centers by the end of 2028.

The reprimand does not identify the attacker or say how the NCSC learned of the intrusion. HMRC declined to say who was responsible or whether the attack was part of a wider campaign, saying it does not discuss “such operational details, to avoid providing insight to bad actors.”

Asked who approved the decision not to patch the server, HMRC said only that the agency itself “is responsible for this decision.” It said it has since “taken action to thoroughly address the issues identified and strengthen our systems and monitoring.”

HMRC would not say whether any systems in its remaining legacy data centers still run with known unpatched flaws, citing security reasons. It said it actively finds and fixes vulnerabilities across its systems and is speeding up the replacement of older technology.

“Our systems and arrangements are materially different today and provide far greater protection for customers,” a spokesperson said.

The spokesperson added that the agency will not contact the 8.5 million people now that the reprimand is public. It said it judged that the names and addresses involved posed a low risk of harm and that those affected had no specific action to take.

HMRC cited the ICO’s finding that its decision not to notify was reasonable “given the low sensitivity of the data involved and the distress that data subjects may have experienced as a result of notification.”

The agency urged people to be wary of unexpected calls, emails and texts claiming to come from HMRC. It advised them not to reply to, click links, open attachments or share personal information if they are unsure whether a message is genuine.

* [Cybercrime](/news/cybercrime)
* [Government](/news/government)
* [Leadership](/news/leadership)
* [News](/ukraine-says-starshield-working-again-after-disruption)

[![Recorded Future](https://cms.therecord.media/uploads/2025_0514_Record_Ads_300x1050_1_0f2f11757e.png)](https://www.recordedfuture.com/?utm_source=therecord&utm_medium=referral&utm_content=post-sidebar-ad)

[![Recorded Future](https://cms.therecord.media/uploads/2025_0514_Record_Ads_970x250_1_d144dbf901.png)](https://www.recordedfuture.com/?utm_source=therecord&utm_medium=referral&utm_content=post-footer-ad)

No previous article

No new articles

[![Alexander Martin](https://cms.therecord.media/uploads/headshot_79eb085f87.jpeg)](/author/alexander-martin)

[Alexander Martin](/author/alexander-martin)

is the UK Editor for Recorded Future News. He was previously a technology reporter for Sky News and a fellow at the European Cyber Conflict Research Initiative, now Virtual Routes. He can b...