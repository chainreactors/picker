---
title: Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass
url: https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html
source: The Hacker News
date: 2026-12-11
fetch_date: 2026-12-12T16:13:58.814480
---

# Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass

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

# [Citrix Patches Six Critical NetScaler Flaws That Could Allow RCE and Authentication Bypass](https://thehackernews.com/2026/12/citrix-patches-six-critical-netscaler.html)

**Ravie Lakshmanan**Dec 11, 2026Network Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh4opYCdqfXjieQEtLjsJBpvC2K29VypU6cZeFkbUh_vJ5cqsabKXmFOYcDcCaXsr35RkjsOCGNQkgqOiV0OvymK2J3BQamoIQPD8wvcGMjLmzNrJfj1qdztMH9gV_orHfkmd8L6LmnX-qZ2gJdn6zNOGCCmICfsAXEsq2o4JVr3EW-Yi37TwoeqgUNPYYR/s1700-nu-rw-lo-l85-e365/citrix-flaws.png)

Citrix has published security updates to address multiple security flaws in customer-managed NetScaler ADC, NetScaler Gateway, and NetScaler Console products.

"As part of our commitment to continuously improving product security, Cloud Software Group has expanded its secure development lifecycle by integrating advanced, AI-assisted code analysis to proactively identify and remediate potential vulnerabilities," Citrix [said](https://community.citrix.com/techzone-blogs/110_security-updates/security-updates-for-netscaler-adc-netscaler-gateway-and-netscaler-console-r1669/).

"The security updates included in this release reflect these deeper reviews across our codebase, enabling our teams to uncover vulnerabilities and harden the products ahead of emerging threats."

The [critical-rated vulnerabilities](https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697390) affecting NetScaler ADC (formerly Citrix ADC), Citrix NetScaler Gateway (formerly Citrix Gateway) and Citrix NetScaler SVM are listed below -

* **CVE-2026-141110** (CVSS score: 9.4) - An unauthenticated attacker can bypass authentication controls to access restricted resources on the appliance. (Requires access to Citrix NetScaler SVM Management IP)
* **CVE-2026-141111** (CVSS score: 9.3) - Multiple memory-overflow vulnerabilities in NetScaler Gateway and AAA virtual-server handling can lead to unpredictable or erroneous behavior, including denial-of-service and potential remote code execution. (Requires NetScaler to be configured as a Gateway or an AAA virtual server)
* **CVE-2026-141112** (CVSS score: 9.3) - Multiple memory-overflow vulnerabilities in Load Balancing (LB) and Content Switching (CS) virtual-server traffic handling that can lead to unpredictable or erroneous behavior, including denial-of-service and potential remote code execution. (Requires NetScaler to be configured with lb or cs vserver or deployed as an authoritative DNS server by having ADNS type services, or as a large-scale NATting deployment with sip or rtsp alg enabled)
* **CVE-2026-141113** (CVSS score: 9.3) - Multiple memory-safety vulnerabilities in feature-specific datapaths (LSN/CGNAT, stateful NAT64, IP-in-IP/GRE/VXLAN/Geneve tunnels, DHCP client, LLDP, SASP, HA, cluster netprofile) that can lead to unpredictable or erroneous behavior including information disclosure, denial-of-service, and potential remote code execution. (Requires a specific feature must be configured: Large Scale NAT (LSN), stateful NAT64, an IP-in-IP/GRE/VXLAN/Geneve tunnel, the DHCP client (OFF by default), LLDP, SASP / LB Workload Manager, HA, or a cluster netprofile with IPv6 source IP)

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

The issues have been addressed in the following versions -

* Citrix NetScaler ADC and Citrix NetScaler Gateway 14.1-73.64 and later releases of 14.1
* Citrix NetScaler ADC and Citrix NetScaler Gateway 13.1-64.43 and later releases of 13.1
* Citrix NetScaler ADC 14.1-FIPS 14.1-73.64 FIPS and later releases of 14.1-FIPS
* Citrix NetScaler ADC 13.1-FIPS and 13.1-NDcPP 13.1-37.296 and later releases of 13.1-FIPS and 13.1-NDcPP
* Citrix NetScaler SVM 14.1-73.64 and later releases of 14.1
* Citrix NetScaler SVM 13.1-64.43 and later releases of 13.1

In tandem, patches have also been shipped for [two critical NetScaler Console flaws](https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697402) -

* **CVE-2026-141122** (CVSS score: 9.4) - Multiple memory-overflow vulnerabilities in NetScaler Console and NetScaler Console Agent that can lead to unpredictable or erroneous behavior, denial-of-service, and potential remote code execution. (Requires access to NetScaler Console IP)
* **CVE-2026-141123** (CVSS score: 9.4) - Multiple injection vulnerabilities in NetScaler Console and NetScaler Console Agent that could allow a low-privileged user/attacker to escalate privileges to root. (Requires access to NetScaler Console IP)

Both shortcomings have been addressed in NetScaler Console 14.1-74.36 and later releases.

Citrix said that it's not aware of any exploitation of the announced vulnerabilities. However, with Citrix devices being an [attractive target](https://thehackernews.com/2025/08/citrix-patches-three-netscaler-flaws.html) for [attackers](https://thehackernews.com/2026/10/citrix-netscaler-post-exploitation.html) in the past, it's essential that users move quickly to apply the updates.

"Citrix strongly recommends upgrading because the released software contains additional security fixes designed to enhance the security posture of NetScaler," the company said.

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](#link_share)
[**](#link_share)
[**](#link_share)
**

[**Tweet](#link_share)

[**Share](#link_share)

[**Share](#link_share)

**Share

**
[**Share on Facebook](#link_share)
[**Share on Twitter](#link_share)
[**Share on Linkedin](#link_share)
[**Share on Reddit](#link_share)
[**Share on Hacker News](#link_share)
[**Share on Email](#link_share)
[**Share on WhatsApp](#link_share)
[![Facebook Messenger](data:image/png;base64.....