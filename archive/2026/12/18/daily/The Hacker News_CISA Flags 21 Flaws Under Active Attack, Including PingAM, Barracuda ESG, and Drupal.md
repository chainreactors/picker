---
title: CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG, and Drupal
url: https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html
source: The Hacker News
date: 2026-12-18
fetch_date: 2026-12-19T07:12:56.024235
---

# CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG, and Drupal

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

# [CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG, and Drupal](https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html)

**Ravie Lakshmanan**Dec 18, 2026Vulnerability / Network Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgadBeBfpJcI_A3-4oKb_nEPO5_l5w3Tn5rm4vo234lwCWjFbo0LD_YEpDFRA-LYgAWQkkW94HaTzZexeZ83uJEFnKyYjXUsX8C-IZAla1CSL6uS_Uv1HJ3DdRTdaPT-My7OHSpOGQ8ObZpt20NgmCARMyY_dsfIX-ruTK0C-BGCzHvBUWKYBtFL7LxFpBw/s1700-nu-rw-lo-l85-e365/ping-drupal.jpg)

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has [added](https://www.cisa.gov/news-events/alerts/2026/12/17/cisa-adds-three-known-exploited-vulnerabilities-catalog) three security flaws impacting Ping Identity PingAM, Barracuda Email Security Gateway (ESG), and Drupal Core to its Known Exploited Vulnerabilities ([KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)) catalog, citing evidence of active exploitation.

The first vulnerability is CVE-2026-133146 (CVSS score: 9.5), an incomplete list of disallowed inputs vulnerability in Ping Identity PingAM that could allow an attacker to register a username matching a reserved identity and gain temporary, unintended elevated access.

"The issue affects default, unhardened self-hosted deployments when self-service registration is exposed in the top-level realm, including certain deployments using PingIDM or ForgeOps," CISA said about CVE-2026-133146.

The addition of the vulnerability to the KEV catalog comes as CISA removed CVE-2026-80325 and CVE-2026-80326 (CVSS scores: 9.3), two critical flaws affecting Ping Identity PingIDM (formerly ForgeRock Identity Management), from the list. The vulnerabilities were [added to the list](https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html) earlier this month.

"Following further review and coordination with government and private sector partners, CISA has determined that there is insufficient evidence to support the continued inclusion of CVE-2026-80325 and CVE-2026-80326 in the Known Exploited Vulnerabilities (KEV) catalog," the agency [said](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog).

Also added to the KEV catalog is [CVE-2026-151754](https://thehackernews.com/2026/12/hackers-exploit-critical-barracuda-flaw.html) (CVSS score: 9.2), an operating system command injection vulnerability in Barracuda ESG that could allow an unauthenticated remote attacker with access to the web interface to execute arbitrary operating system commands.

"We have identified exploitation activity affecting a limited number of ESG appliances," Barracuda confirmed in an advisory this week.

"Successful exploitation does not require valid credentials. If exploited, this vulnerability could allow a remote, unauthenticated attacker to execute commands on the appliance and, as observed in the activity we investigated, obtain root access to the device, install persistent malicious files, and remove log entries."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Data from Censys has [identified](https://censys.com/advisory/cve-2026-151754/) roughly 3,440 ESG appliances with internet-accessible mail services, with the U.S. accounting for nearly 980, followed by China, Germany, Japan, and Poland. The number of devices that are actually vulnerable is unknown.

Rounding off the list is a critical-rated missing authorization flaw in the Drupal core JSON:API module ([CVE-2026-154269](https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html), CVSS score: 5.3) that an unauthenticated remote attacker could exploit to access and disclose information that should otherwise be restricted.

"This issue is being exploited in the wild," Drupal said. "Sites that use another web services module (such as GraphQL) should ensure they install the latest security updates for those modules as well."

Federal Civilian Executive Branch (FCEB) agencies have been recommended to apply the necessary patches by December 20, 2026, to secure their networks against potential security threats.

### 18 Other Flaws Added to KEV Catalog

The disclosure also follows CISA's addition of [multiple vulnerabilities](https://www.cisa.gov/news-events/alerts/2026/12/16/cisa-adds-22-known-exploited-vulnerabilities-catalog) to the KEV catalog due to them being exploited in the wild in artificial intelligence (AI)-assisted campaigns using tools like ARTEX , CyberStrikeAI, DeepSeek Harness – Red Team, and PentAGI, according to CSIRT Italia. These include -

* CVE-2022-0342 - Zyxel Multiple Firewalls Improper Authentication Vulnerability
* CVE-2023-45648 - Apache Tomcat Improper Input Validation Vulnerability
* CVE-2024-25608 - Liferay Portal and DXP Open Redirect Vulnerability
* CVE-2024-37152 - Argo Project Argo CD Improper Authentication Vulnerability
* CVE-2024-38474 - Apache HTTP Server Improper Encoding or Escaping of Output Vulnerability
* CVE-2025-4123 - Grafana Cross-Site Scripting and Open Redirect Vulnerability
* CVE-2025-4388 - Liferay Portal and DXP Cross-Site Scripting Vulnerability
* CVE-2025-4576 - Liferay Portal and DXP Cross-Site Scripting Vulnerability
* CVE-2025-29927 - Vercel Next.js Improper Authorization Vulnerability
* CVE-2025-46337 - ADOdb SQL Injection Vulnerability
* CVE-2025-54249 - Adobe Experience Manager Server-Side Request Forgery Vulnerability
* CVE-2026-41225 - F5 BIG-IP Incorrect Use of Privileged APIs Vulnerability
* CVE-2026-58072 - Veeam Service Provider Console Path Traversal Vulnerability
* CVE-2026-58073 - Veeam Service Provider Console Authentication Bypass Using an Alternate Path or Channel Vulnerability
* CVE-2026-86934 - Claris FileMaker Server Authorization Bypass Through User-Controlled Key Vulnerability

"The operational flow adapts to the instructions provided: starting from a subnetwork specified by the operator...