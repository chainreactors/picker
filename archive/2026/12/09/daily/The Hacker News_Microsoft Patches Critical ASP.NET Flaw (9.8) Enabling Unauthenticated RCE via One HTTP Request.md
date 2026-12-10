---
title: Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated RCE via One HTTP Request
url: https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html
source: The Hacker News
date: 2026-12-09
fetch_date: 2026-12-10T16:07:39.976770
---

# Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated RCE via One HTTP Request

#1 Trusted Cybersecurity News Platform

Followed by 5.80+ million[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.facebook.com/thehackernews)

[![The Hacker News Logo](data:image/png;base64...)](/)

**

**

[Get Updates](#email-outer)

* [Home](/)
* [Newsletter](#email-outer)
* [Webinars](/p/upcoming-hacker-news-webinars.html)

* [Home](/)
* [Threat Intelligence](/search/label/Threat%20Intelligence)
* [Vulnerabilities](/search/label/Vulnerability)
* [Cyber Attacks](/search/label/Cyber%20Attack)
* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Expert Insights](https://thehackernews.com/expert-insights/)
* [Awards](https://awards.thehackernews.com/)

**

**

**

Resources

* [Webinars](/p/upcoming-hacker-news-webinars.html)
* [Awards](https://awards.thehackernews.com/)
* [Free eBooks](https://thehackernews.tradepub.com)

About Site

* [About THN](/p/about-us.html)
* [Jobs](/p/careers-technical-writer-designer-and.html)
* [Advertise with us](/p/advertising-with-hacker-news.html)

Contact/Tip Us

[**

Reach out to get featured—contact us to send your exclusive story idea, research, hacks, or ask us a question or leave a comment/feedback!](/p/submit-news.html)

Follow Us On Social Media

[**](https://www.facebook.com/thehackernews)
[**](https://twitter.com/thehackersnews)
[**](https://www.linkedin.com/company/thehackernews/)
[**](https://www.youtube.com/c/thehackernews?sub_confirmation=1)
[**](https://www.instagram.com/thehackernews/)

[** RSS Feeds](https://feeds.feedburner.com/TheHackersNews)
[** Email Alerts](#email-outer)

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)](https://thehackernews.uk/zero-trust-world-d)

# [Microsoft Patches Critical ASP.NET Flaw (9.8) Enabling Unauthenticated RCE via One HTTP Request](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html)

**Swati Khandelwal**Dec 09, 2026Vulnerability / Windows Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjn5ezXkE3BtnQMgVOVj-DvfeH-3aZKDOuCbd9xz_IovEnIeyHNxeORRAErVL8qt2B-XBe_VBVzNSeCG5ykoYYreAO5x__ji_f3zyhEru6OQHgMdkl6ABTeGE4Icc5fB_tqGkqx33n2qfCCAQyCXHL5sKxVIuepNvw8OQHGO5TIFzIlpaNTc3BfyAA5iRk/s1700-nu-rw-lo-l85-e365/NemesIIS.gif)

A critical vulnerability in classic **ASP.NET**, the web framework that runs on the .NET Framework, allows attackers to run code without logging in on unpatched Internet Information Services (IIS) servers that have ASP.NET enabled.

Microsoft fixed the flaw, tracked as **CVE-2026-142748** and called **NemesIIS**, in yesterday's monthly security updates. The researchers have since published full technical details and a working exploit.

The flaw carries a severity score of 9.8 out of 10 and was discovered by a researcher at the security company **Searchlight Cyber**, who worked with models from **OpenAI**. The two firms reported it together last Wednesday, six days before the fix.

The affected versions are .NET Framework 3.5 and 4.6.2 through 4.8.1, in combinations Microsoft lists across Windows Server 2016 through 2025 and a range of Windows 10 and 11 releases. ASP.NET Core and .NET 5 or later are unaffected, and third-party applications built on classic ASP.NET can also be exposed.

The researchers demonstrated the flaw on a fresh Windows installation with IIS and ASP.NET enabled, without changing the default website, and their [security advisory](https://www.slcyber.io/research/nemesiis) says it "can be exploited with a single HTTP request."

The bug lets specially crafted characters in a request's URL path slip into the source code that ASP.NET generates and compiles while serving the request, allowing the server to execute the attacker-supplied code, according to the vendor.

Code run this way executes with the permissions of the application's IIS worker process, according to Akamai's edge provider.

Network security firm Corelight describes the chain as combining path traversal, cookieless-session URL rewriting and injection into VB.NET compilation, and says path normalization changes that arrived in .NET Framework 4.6.2 block the traversal step. Legacy path handling is currently believed to be required for exploitation, according to security firm watchTowr.

VulnCheck, a vulnerability intelligence firm, [said](https://www.vulncheck.com/blog/cve-2026-142748-nemesiis) in its own analysis that a successful request also needs a compressed .aspx page at a path the attacker can predict, and knowledge of the site's directory depth, which is 2 for a default IIS site.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

OpenAI, which examined how far the flaw reached, describes it in its [scope analysis](https://openai.com/index/vulnerability-response-with-ai/) as a "chain of logic flaws" in software shared by Microsoft Exchange Server and SharePoint Server.

On the Exchange server it tested, an attacker could run code without signing in. On the SharePoint server it tested, running code required an account with permission to add or edit site content. Its account does not say which product versions were tested.

No exploitation had been observed when the U.S. Cybersecurity and Infrastructure Security Agency (CISA) assessed the flaw at the time of disclosure, according to its entry in the [CVE record](https://www.cve.org/CVERecord/?id=CVE-2026-142748), and watchTowr reported none [earlier in the day](https://watchtowr.com/intelligence/nemesiis-microsoft-iis-cve-2026-142748-faq/), adding that the flaw was not in CISA's Known Exploited Vulnerabilities catalog. In their December 9 write-up, the researchers said the GreyNoise monitoring service recorded exploitation activity later that day; the write-up does not say whether that activity targets this flaw.

### Patches and Interim Protections

Microsoft's [upgrade guidance](https://techcommunity.microsoft.com/blog/azurenetworksecurityblog/addressing-cve-2026-142748-upgrade-guidance-and-azure-waf-mitigations/4580359) tells customers to install the latest .NET Framework security update on servers that host their own ASP.NET applications, restart them, and update third-party ASP.NET applications to a version that includes the fix.

The update is offered through an operating-system KB on some Windows versions, but the framework component packages are what actually installs, according to the December [release notes](https://github.com/dotnet/docs/blob/main/docs/framework/release-notes/2026/12-08-december-cumulative-update.md). Administrators should check for the component packages rather than the offering KB alone.

The KB pages recommend closing .NET Framework applications before installing, and a restart is required when framework files are in use.

For servers that cannot be patched yet, the same guidance includes custom Azure WAF rules for Azure Front Door, Application Gateway, and Application Gateway for Containers. The guidance says to "treat Azure WAF mitigations as supplementary protection," not a replacement for the update.

VulnCheck said another interim step for servers that cannot be patched is to turn off the legacy path handling the attack relies on, by setting `Switch.System.IO.UseLegacyPathHandling` to `false`.

Akamai has released a blocking rule for its customers, [Rapid Rule 3000993](https://www.akamai.com/blog/security-research/cve-2026-142748-unauthenticated-rce-nemesiis), and Corelight has published open-source [network detections](https://corelight.com/blog/nemesiis-cve-2026-142748-iis-aspnet-detections) for the Zeek and Suricata monitoring tools.

On Azure App Service for Windows, the platform applies the framework updates itself, while cus...