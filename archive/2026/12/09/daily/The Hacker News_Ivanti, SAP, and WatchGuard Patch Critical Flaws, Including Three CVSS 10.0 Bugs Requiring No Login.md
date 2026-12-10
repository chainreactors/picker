---
title: Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login
url: https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html
source: The Hacker News
date: 2026-12-09
fetch_date: 2026-12-10T16:07:40.205889
---

# Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login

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

# [Ivanti, SAP, and WatchGuard Patch Critical Flaws, Including Three CVSS 10.0 Bugs Requiring No Login](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html)

**Swati Khandelwal**Dec 09, 2026Enterprise Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhrzRDd4h2XW65FRjkmO-5MfEJB8QYqAB-7EOSh1WaTJRqeq9D5dn_HGkwtRRyDDXdYseMUh7OhYE6keEZtNzgQzX9Cf8s-bqjTeXx-l3HkPyaAi3pL7X_T9HqzCcqt8tjymSaSRgqg-LTe7k4yMsBU3KDMyVay2Hq1bfW13WMB8LTNxVI7KwkWkrkBvGA/s1700-nu-rw-lo-l85-e365/ivanti-sap.jpg)

**Ivanti**, **SAP,** and **WatchGuard** released patches yesterday for critical flaws in their enterprise software and firewalls, including three rated a maximum 10.0 on the CVSS scale that need no login to exploit.

The most severe allows a remote attacker to run code on Ivanti IT Service Management (ITSM) servers, while the other two allow outsiders to read and change protected data in SAP Commerce Cloud and SAP BTP Kyma deployments under particular configurations.

Ivanti and WatchGuard said they have seen no attacks involving their flaws.

The ITSM bug, tracked as **CVE-2026-126124**, stems from deserialization of untrusted data in the service desk software and allows an attacker with no account on the system to run code remotely.

Cloud-hosted ITSM instances have been fixed since November 8. The on-premises releases 2025.3, 2025.4, 2026.1 and 2026.2 each need a patch called the Nov 2026 Security Patch, which, despite the name, was only released yesterday.

The same patches close three SQL injection flaws in ITSM, each rated 8.8, which need an authenticated account to exploit. The company said in a [security update](https://www.ivanti.com/blog/december-2026-security-update) that it has no evidence any of the flaws it disclosed yesterday have been exploited, and that its other products are not affected. Its [ITSM advisory](https://hub.ivanti.com/s/article/Security-Advisory-Ivanti-ITSM-Multiple-CVEs?language=en_US) lists the patches as the only fix.

A separate upgrade, version 22.9R7, fixes Ivanti Virtual Traffic Manager, which manages application traffic. Versions 22.9R6 and earlier allow a remote attacker to bypass administrator authentication and gain full administrative access to the application (**CVE-2026-141275**, CVSS 9.8), and a second flaw (**CVE-2026-142393**) allows an attacker who already holds administrator access to run operating system commands.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Until the upgrade, restricting users to trusted IP addresses and keeping the admin panel on a dedicated internal interface reduces the risk, the [vTM advisory](https://hub.ivanti.com/s/article/Security-Advisory-Ivanti-Virtual-Traffic-Manager-CVE-2026-141275-CVE-2026-142393) says. Attackers exploited a [similar vTM bypass](https://thehackernews.com/2024/09/cisa-flags-critical-ivanti-vtm.html) in 2024.

SAP's fixes arrived in its [December bulletin](https://support.sap.com/en/my-support/knowledge-base/security-notes-news/december-2026.html), a month after [November's fixes](https://thehackernews.com/2026/11/sap-patches-four-cvss-100-flaws.html) closed four other maximum-severity flaws. The December list carries 32 new security notes and two GitHub advisories, plus four updates to earlier notes, with eight entries rated critical.

The Commerce Cloud flaw, **CVE-2026-120171**, affects deployments where the yForms modules are enabled and a configuration issue exposes the component to outside access. An attacker who reaches it needs no login to perform unauthorized operations, including changing content.

The fix is patch release 2211-jdk21.21, and applications must be rebuilt and deployed again for it to take effect, SAP security firm Onapsis said in its [technical analysis](https://onapsis.com/blog/sap-security-patch-day-december-2026/).

The second 10.0 flaw, **CVE-2026-120164**, affects the API Gateway of SAP BTP, Kyma Runtime, which decides which requests reach the interfaces of applications running there. When permissive and restrictive APIRule v2 rules overlap, the gateway stops enforcing authorization correctly, allowing unauthenticated users to send requests that read or modify backend data.

Versions 3.12.1 and earlier are affected, and 3.12.2 contains the fix, according to the project's [GitHub advisory](https://github.com/kyma-project/api-gateway/security/advisories/GHSA-5gqh-vj87-4rjh).

WatchGuard patched 46 CVEs across Fireware OS, the operating system of its Firebox firewalls, and WatchGuard System Manager (WSM), separate software that centrally manages them, according to the Multi-State Information Sharing and Analysis Center. Updating the firewalls does not fix the management software.

In WSM, **CVE-2026-142511** (CVSS 9.9) allows a remote attacker with no credentials to read sensitive configuration data and change server settings or credential store entries via an exposed management interface, the company said in its [security advisory](https://psirt.watchguard.com/CVE-2026-142511/).

A second WSM flaw, **CVE-2026-129093** (9.3), gives an unauthenticated attacker access to stored Log Server encryption keys and CA-signed certificates with their private keys. Both affect WSM from 12.0 up to, but not including, 2026.5, which contains the fix.

On the firewalls themselves, two memory-corruption flaws in the VPN code can be exploited before any authentication. CVE-2026-93887 (9.3), covered in a separate [VPN advisory](https://psirt.watchguard.com/CVE-2026-93887/), allows a remote attacker to run code on Fireboxes with Mobile VPN enabled and IKEv2 with EAP-MSCHAPv2 authentication.

CVE-2026-133164 (9.3) is a heap flaw in the iked VPN process that can expose memory and potentially allow code execution, and the advisory states no configuration is required. An [earlier VPN flaw](https://thehackernews.com/2025/12/watchguard-warns-of-active-exploitation.html) in that process was explo...