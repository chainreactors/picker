---
title: Attacker Abuses University’s Firewall in WordPress Campaign That Scanned Over 351,000 Sites
url: https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html
source: The Hacker News
date: 2026-12-25
fetch_date: 2026-12-26T07:58:39.791984
---

# Attacker Abuses University’s Firewall in WordPress Campaign That Scanned Over 351,000 Sites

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

# [Attacker Abuses University’s Firewall in WordPress Campaign That Scanned Over 351,000 Sites](https://thehackernews.com/2026/12/attacker-abuses-universitys-firewall-in.html)

**Ravie Lakshmanan**Dec 25, 2026WordPress / Web Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgAXWFfXP2r9CM4SreXKkXvFunBN8DqblHrS3vnr_PTPAE1XTVu5KhNBmNuF1-s2szW22ejXm9BJ7GqNiNld_6kiXiX_IwKOJiOndlRzxOx1vAQ4aeCTkBbDR5ErJRd8MOxsj2iNEZ5G0omMfc1jN5RC3xJCFVfPmDe0zlW_NFQf43O1AxNeiG4iPR87IZt/s1700-nu-rw-lo-l85-e365/wordpress-exploit.jpg)

Cybersecurity researchers have disclosed details of a large-scale campaign in which a threat actor used a firewall belonging to an Indonesian university's network as attack infrastructure to target WordPress websites.

"The addresses 103.69.197[.]43 and 103.69.197[.]44 belong to an Indonesian university network and are one FreeBSD-based OPNsense firewall," Censys researchers Andrew Northern and Mark Ellzey [said](https://censys.com/blog/operator-mass-exploits-wordpress-file-upload-plugins-university-firewall/). "From December 22, 2026, the firewall served the operator's working directory, web shell payloads, and callback listeners."

More than 351,000 websites are said to have been scanned in a single operation targeting the Drag and Drop Multiple File Upload for Contact Form 7 plugin for WordPress, followed by 54,029 websites for Forminator and 24,995 websites for File Manager.

At a high level, the attack is designed to find WordPress sites running vulnerable plugins, exploit weaknesses in how those plugins handle file uploads, and use them to gain a foothold and deploy a web shell named Alfa Team for persistent remote access.

In the final stage, details of the compromised site are sent to the operator through Telegram. According to data from Censys, the attacker managed to successfully establish a web shell on six websites associated with five organizations, including a DNA testing company, a workplace consulting firm, a science communication project, a software company (with two demo sites), and one Ukrainian site.

The attacker's toolkit references 14 vulnerabilities disclosed in 2026, as well as attacks targeting plugins without assigned CVEs. Each attack sends unauthenticated requests to a public plugin endpoint. Some of the exploited plugin vulnerabilities are listed below -

* CVE-2026-0740 (Ninja Forms - File Uploads)
* CVE-2026-5718 (Drag and Drop Multiple File Upload for Contact Form 7)
* CVE-2026-13001 (Poodle Podcast Publisher)
* CVE-2026-18351 (Drag and Drop File Upload for Elementor Forms)
* CVE-2026-15748 (Forminator)
* CVE-2026-32475 (Elementor Pro)
* CVE-2026-81780 (Hash Form)
* CVE-2026-87902 (WordPress Core)
* CVE-2026-106125 (Sneeit Framework)
* No CVE (Bricksforge)
* No CVE (File Manager)
* No CVE (Locate and Filter)
* No CVE (Product Input Fields for WooCommerce)
* No CVE (WP Event Aggregator)

To establish persistence, the attacker has been observed making copies of the web shell outside the directories the plugins clean so as to prevent losing access to the website. In one site, a second copy of the web shell was placed in the "/wp-content/" directory. In another, the operator took pains to re-upload the web shell after the plugin's hourly cleanup removed it.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"On Contact Form 7 sites, the operator uploads an .htaccess file that turns PHP execution back on in the upload folder," Censys said.

The operation surfaced after the attack surface management platform discovered 1,103 publicly accessible files belonging to the attacker, including 424 Python scripts, 50 shell scripts, 15 compiled scanners, web shell payloads, target lists, and records of successful compromises.

The tooling, Censys noted, has some hallmarks of an artificial intelligence (AI)-assisted operation, with seven of the attacker's 15 compiled scanners referencing a temporary path associated with OpenCode, an open-source AI coding agent.

"The scripts show rapid, repeated revision: 171 of the 474 script names end in a version number. Fifty-six scripts target one non-profit's site to test its form and firewall," the researchers added.

The findings suggest that despite the extensive scanning activity, the number of documented successful compromises was relatively small, many of the targeted websites were running patched versions of the affected plugins.

Exactly who is behind the campaign is not known. However, build paths name an Apple macOS workstation user "/Users/alireza/anbar/" and a server path "/root/anbar/." An archive created by the operator on December 22, 2026, records a clock offset of UTC+03:30, which overlaps with the Iran Standard Time (IRST).

### AI-Assisted Campaigns Galore

The disclosure coincides with the discovery of an AI-augmented intrusion campaign targeting U.S. policy organizations, defense-related research institutions, and organizations involved in cross-strait affairs between July 22 and October 26, 2026.

The activity, codenamed **Cinnabar Starling** by Acronis Threat Research Unit (TRU), is believed to be aligned with Chinese strategic intelligence interests, given the targeting patterns and Chinese-language operational tooling.

"The operator's exposed staging server hosted two AI-driven penetration testing platforms: [CyberStrike AI](https://thehackernews.com/2026/10/cyberstrikeai-uses-44-ai-agents-to.html) (CSAI) and [Xalgorix](https://github.com/xalgorix/xalgorix)," Acronis [said](https://www.acronis.com/en/tru/posts/cinnabar-starling-an-ai-augmented-intrusion-campaign-targeting-us-policy-organizations/). The defining aspect of the operation is the use of AI for reconnaissance, vulnerability assessment, and vulnerability-specific exploitation attempts, while maintaining operational control over target selection, task management, and review of agent output.

The AI-focused tasking has been observed shifting from broad reconnai...