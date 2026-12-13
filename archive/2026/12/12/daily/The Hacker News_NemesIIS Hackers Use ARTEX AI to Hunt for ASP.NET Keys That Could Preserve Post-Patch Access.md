---
title: NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access
url: https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html
source: The Hacker News
date: 2026-12-12
fetch_date: 2026-12-13T15:11:02.849728
---

# NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access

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

# [NemesIIS Hackers Use ARTEX AI to Hunt for ASP.NET Keys That Could Preserve Post-Patch Access](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html)

**Swati Khandelwal**Dec 12, 2026Vulnerability / Web Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiAszTB_IqzyfMVgHSOlR9ygU44T0cVQF1FfTxlisII3cdR5HBN9_Z5QY9FpRA5ZWKotKLXSbv4ewWiXE94ImiI6sTtQEfjCRtplDfMU8vNymWidJHN5xhD3lJe_DYQaDfd6i3PWbZNrAWr1AP128T_7aBoQNK8DuKN_MjgfQbsmdqKDlTjNGZc-VDEqGM/s1700-nu-rw-lo-l85-e365/artex-iis.jpg)

Attackers using the **[ARTEX AI framework](https://thehackernews.com/2026/10/chinese-hackers-use-ai-powered-artex-to.html)** searched for machine keys, database credentials, and other secrets on servers they had broken into via the **[NemesIIS flaw](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html)** in classic ASP.NET, Microsoft said on Friday.

On one server, the first command came about a second after the server compiled the attackers' code, and the searching ran for the next 21 minutes. The company does not say whether any of the searches succeeded.

"Microsoft Threat Intelligence analysts directly observed the use of ARTEX, an agentic offensive framework (AOF), in many of the attacks exploiting CVE-2026-142748, alongside other unidentified frameworks," the company said in its analysis.

**[CVE-2026-142748](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html)**, known as **NemesIIS**, allows anyone who can access an IIS server running classic ASP.NET on the .NET Framework to execute code with the web application's permissions via a single web request.

That includes Exchange Server, SharePoint Server and third-party applications built on ASP.NET, but not ASP.NET Core or .NET 5 and later. The company fixed it on Tuesday, and mass exploitation began within about a day.

Its advice: install Tuesday's .NET Framework update and Thursday's separate update for a second IIS flaw, then reboot the server. Replace the machine keys on any server where compromise is suspected: patching alone does not remove access an attacker gained with stolen keys.

The four servers in the company's [technical analysis](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/) were each accessed via NemesIIS and used for different purposes.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

On the first, the IIS worker process w3wp.exe compiled the injected code and about a second later ran a command that echoed the string artex-7421. ARTEX often writes its name and an intent number, the label for the task it is running, into its commands, which is how the analysts recognized it.

"Over the following 21 minutes, ARTEX agents explored what the application context could reach," the analysis says.

The agents searched the configuration for machineKey settings, ran database queries targeting account and password-hash data, probed a local Azure Arc identity endpoint, and ran privilege tools to test whether access could extend beyond the application's permissions.

On a second server, the agents searched configuration files and program binaries for HashiCorp Vault references, tokens, and connection strings, then ran DNS and domain discovery, and attempted to reach the IPC, NETLOGON, and SYSVOL shares on the domain with credentials.

On a third, they tried to write a web shell named sh.aspx under an Office Web Apps web root. On the fourth, they tried to fetch and run the privilege-escalation tool GodPotato, and a second tool, PrintSpoofer, looked for credential material, scanned SMB shares, and probed Redis with credential-like arguments.

"Security controls blocked parts of this activity, including the GodPotato activity," the analysis says; it reports only the outcome for any of the four.

The ARTEX link was public before Friday. Several firms had already reported ARTEX during [the exploitation wave](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html) earlier this week, and the security company Sophos said on Thursday that it had confirmed the framework was being used to exploit NemesIIS, with telemetry showing it running several attack chains that extended beyond the initial break-in.

On Friday the firm added, in [its findings](https://www.sophos.com/en-us/blog/nemesiis-exploitation-targets-asp-net-machine-keys): "Several campaigns carry artifacts of the ARTEX agentic offensive framework, and attempts to steal ASP.NET machine keys and cloud credentials continue at scale."

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg-hHDrluX_on5fg-lVkT0rzKZtcV_W8nP2qHWwUrqAHsbecDl52T716aYIDIRUcPTQ50e0BwODyNn9qxU2syKcFMrDdowCVnwZ2iTNW2i1CjhqG5fxt1INKDjSwSW4dU_1Glt8fY_H3H2pSObtWpjlLlpqxQjo45-9RC3y0BNngf6N1u21ncBufNuZt-s/s1700-nu-rw-lo-l85-e365/748.jpg)

Bitdefender's analysts examined 655 organizations in 62 countries and observed NemesIIS activity through Thursday morning UTC. In [their analysis](https://www.bitdefender.com/en-us/blog/businessinsights/nemesiis-ai-agents-join-edge-exploitation-playbook-in-four-hours), they rated 100 of them as showing suspected agentic activity, 96 at high confidence, and 4 at medium confidence.

"We call the first two groups suspected agentic," because most High ratings rest on framework markers, which identify the tool," they said. They did not measure human operators, so the speed has no human baseline to be set against.

In that data, the first ARTEX-style deployment, an antivirus killer and a remote access tool called v8agent, came 4 hours 25 minutes after the first exploitation on Wednesday morning UTC and had reached 66 organizations by the data cutoff.

eSentire said it confirmed the use of ARTEX and similar tools in several of [its cases](https://www.esentire.com/blog/iis-it-over-yet-tracking-nemesiis-...