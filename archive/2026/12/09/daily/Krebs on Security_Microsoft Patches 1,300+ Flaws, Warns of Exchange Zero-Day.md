---
title: Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day
url: https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/
source: Krebs on Security
date: 2026-12-09
fetch_date: 2026-12-10T16:07:44.078540
---

# Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day

Advertisement

[![](/b-flashpoint/1.png)](https://flashpoint.io/ignite/vulnerability-intelligence/?utm_source=krebsonsecurity&utm_medium=display&utm_campaign=brand-vuln&utm_content=vuln-a)

Advertisement

[![](/b-spycloud/2.png)](https://spycloud.com/check-your-exposure/?utm_medium=paid-ads&utm_source=third-party&utm_term=banner&utm_campaign=ads-cye-krebs-2026&cid=701UM00000o23RgYAI)

[![Krebs on Security](https://krebsonsecurity.com/wp-content/uploads/2021/03/kos-27-03-2021.jpg)](https://krebsonsecurity.com/ "Krebs on Security")

[Skip to content](#content "Skip to content")

* [Home](https://krebsonsecurity.com/)
* [About the Author](https://krebsonsecurity.com/about/)
* [Advertising/Speaking](https://krebsonsecurity.com/cpm/)

# Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day

December 8, 2026

[8 Comments](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/#comments)

**Microsoft** today released updates to plug more than 1,300 security holes in **Windows** and related software, the second-largest Patch Tuesday ever for Redmond. The software giant also warned that attackers are exploiting a critical, as-yet unpatched bug in **Outlook Web Access** to read or send email from vulnerable **Exchange Server** mailboxes.

![](https://krebsonsecurity.com/wp-content/uploads/2026/12/ss-awstoys.png)

Shutterstock.com: @awstoys.

The closing Patch Tuesday for 2026 addressed at least 1,326 vulnerabilities, including 105 Microsoft rated “critical,” meaning attackers can exploit them to seize remote control over a vulnerable system with little or no help from users.

Microsoft disclosed on Sunday, December 6 that attackers are exploiting a cross-site scripting bug in Outlook Web Access ([CVE-2026-145693](https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-145693)). **Adam Barnett** at **Rapid7** said an attacker could exploit the flaw by sending an email with a malicious script to an Exchange Server, hoping that a user will then view the email using Outlook on the Web (OWA). Once the malicious email is viewed, the attacker can read or send mail as the victim.

**Chris Goettl**, vice president of product management at **Ivanti**, said Microsoft has re-enabled the temporary mitigation it used for a previous Exchange zero-day in July ([CVE-2026-42897](https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-42897)) and has given no date for a permanent fix. He noted that Microsoft’s mitigation has known side effects: printing calendars from Outlook Web Access stops working, inline images may not display, published calendars may return an HTTP 500 error, and the OWACalendar.Proxy health check may show as unhealthy.

“The catch [is] admins were told to remove that mitigation after July’s update, and a mitigation that was blocked won’t come back on its own,” Goettl said. “The first job is checking each server’s mitigation status. Exchange Server 2016 and 2019 won’t get a fix at all, and Microsoft’s advice is to consider them permanently vulnerable.”

Another catch this month is [CVE-2026-139934](https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-139934), an **Azure API Management** vulnerability that earned a 9.8 CVSS (severity) scale and was being actively exploited. Microsoft has issued a fix for the flaw, but attackers have used it to steal API credentials, and those will require rotating for affected organizations.

Microsoft credits advancements in artificial intelligence for a recent spate of massive Patch Tuesdays, with what used to be a yearly record becoming the average monthly patch count.

“If the rate of the last few months of this year continues (~1,269 CVEs per month), 2027 is likely to see anywhere between 12,000 to 15,000 CVEs patched,” wrote **Satnam Narang**, senior staff researcher engineer at **Tenable,** noting that the total number of known exploited vulnerabilities is comparatively low. “While we are certainly floored by the sheer number of CVEs patched each month, the actual number of CVEs that impact most organizations remains smaller by comparison.”

The **SANS Internet Storm Center** calls attention to [CVE-2026-145705](https://isc.sans.edu/vuln.html?cve=2026-145705), a patch for the so-called “**iisbleed**” vulnerability that makes it simple to obtain secrets like web.config from Microsoft IIS servers. For anyone interested, SANS has [a clickable list](https://isc.sans.edu/forums/diary/Microsoft%20Patch%20Tuesday%3A%20December%202026/33588/) of all Microsoft updates released today, indexed by severity.

As always, please don’t neglect to back up your system and or data (ideally, *before* installing 1,300+ patches), and please leave a note in the comments about any difficulties applying updates from December’s Patch Tuesday.

**Update, Dec. 9, 10:01 p.m. ET:** Security experts are warning about mass exploitation of a severe flaw in Microsoft’s **ASP.NET** framework ([CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)) that allows unauthenticated remote code execution. **CrowdStrike** [reports](https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/) that threat actors are leveraging a public exploit to acquire ASP.NET machine keys that can provide persistent access to a server. “Patching does not prevent threat actors from regaining access to a server via machine keys,” Crowdstrike wrote. “If a compromise occurs or is suspected, rotating machine keys is highly recommended.”

*This entry was posted on Tuesday 8th of December 2026 07:42 PM*

[Latest Warnings](https://krebsonsecurity.com/category/latest-warnings/) [The Coming Storm](https://krebsonsecurity.com/category/comingstorm/) [Time to Patch](https://krebsonsecurity.com/category/patches/)

[Chris Goettl](https://krebsonsecurity.com/tag/chris-goettl/) [CVE-2026-139934](https://krebsonsecurity.com/tag/cve-2026-139934/) [CVE-2026-145693](https://krebsonsecurity.com/tag/cve-2026-145693/) [CVE-2026-145705](https://krebsonsecurity.com/tag/cve-2026-145705/) [CVE-2026-42897](https://krebsonsecurity.com/tag/cve-2026-42897/) [iisbleed](https://krebsonsecurity.com/tag/iisbleed/) [Ivanti](https://krebsonsecurity.com/tag/ivanti/) [microsoft](https://krebsonsecurity.com/tag/microsoft/) [Patch Tuesday December 2026](https://krebsonsecurity.com/tag/patch-tuesday-december-2026/) [sans internet storm center](https://krebsonsecurity.com/tag/sans-internet-storm-center/) [Satnam Narang](https://krebsonsecurity.com/tag/satnam-narang/) [Tenable](https://krebsonsecurity.com/tag/tenable/)

Post navigation

[← Lawmakers Probe Data Security at ID Verification Firms](https://krebsonsecurity.com/2026/12/lawmakers-probe-data-security-at-id-verification-firms/)

## 8 thoughts on “Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day”

1. [Rui Pereira](http://N/A) [December 8, 2026](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/#comment-662345)

   The sentence “He noted that Microsoft’s mitigation has known side effects: printing calendars from Outlook Web Access stops working, inline images may not display, published calendars may return an HTTP 500 error, and the OWACalendar.” seems unfinished.

   [Reply](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/?replytocom=662345#respond) →

   1. [BrianKrebs](http://www.krebsonsecurity.com)  Post author[December 8, 2026](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/#comment-662346)

      Thanks! There was a section of that sentence that got omitted somehow: OWACalendar.Proxy health check may show as unhealthy

      [Reply](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/?replytocom=662346#respond) →
2. Jojo [December 9, 2026](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/#comment-662349)

   I...