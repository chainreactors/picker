---
title: Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts
url: https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html
source: The Hacker News
date: 2026-12-18
fetch_date: 2026-12-19T07:12:56.552275
---

# Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts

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

# [Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts](https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html)

**Ravie Lakshmanan**Dec 18, 2026Virtualization / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg0m0O_3vZbG-BtOTGRibAnWhkTWs3OlIXkcY3n6rVhVzDGgHYxklvb-bq8fhZ8j2H60yL5nAibG4bKwu2HD1HVGJo6Foscb-O_Dl95wjUoJ6IneTJATQocVpehyphenhyphenuyibC5dC4AWRm3aLnpNQLK-j_n3XEeUXy3jnPma7Xp1DY4fYxyOt9SlOpaffkIB86on/s1700-nu-rw-lo-l85-e365/vmware-flaws.png)

Broadcom on Thursday [released](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937) updates to address 13 security vulnerabilities impacting VMware ESX, vCenter, Workstation, Fusion, and Remote Console, including three critical-severity issues that could be exploited to execute arbitrary code on the system.

Four of the 13 vulnerabilities can lead to code execution on the system running the affected VMware software

* **CVE-2026-149556** (CVSS score: 9.3) - A heap out-of-bounds memory access vulnerability in the SVGA device virtual PCI graphics adapter of VMware ESX, Workstation, and Fusion that could allow a malicious actor with local administrative privileges on a virtual machine that has 3D graphics acceleration enabled to execute code on the host. (Fixed in
* **CVE-2026-149557** (CVSS score: 9.3) - A heap-overflow vulnerability in the shared folders feature supporting 9PFS of VMware Workstation and Fusion that could allow a malicious actor with local administrative privileges on a virtual machine that has shared folders enabled to execute code on the host. (The 9PFS feature is disabled by default.)
* **CVE-2026-149558** (CVSS score: 9.3) - An out-of-bounds write vulnerability in the VMXNET3 virtual network adapter of VMware Workstation and Fusion that could allow a malicious actor with local administrative privileges on a virtual machine with VMXNET3 virtual network adapter to execute code on the host.
* **CVE-2026-149568** (CVSS score: 8.8) - An out-of-bounds write An out-of-bounds write vulnerability in VMware Workstation, Fusion, and Remote Console that could allow a malicious actor to execute code on the host by convincing a user to open a specially crafted link.

In a supplemental FAQ, Broadcom [characterized](https://github.com/vmware/vcf-security-and-compliance-guidelines/blob/main/security-advisories/vmsa-2026-0012/README.md) CVE-2026-149556 as a virtual machine (VM) escape, adding that disabling 3D graphics may reduce exposure to the flaw.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"However, the change requires a guest operating system reboot for every virtual machine that has 3D graphics enabled," it said. "The VCF Security Configuration Guide control vm-9.deactivate-non-essential-3d-features recommends keeping 3D graphics disabled on virtual machines that do not require them."

Also patched by Broadcom is a high-severity "reparse point abuse" flaw in the Host-Guest File System (HGFS) shared folders feature of VMware Workstation for Windows that a malicious actor with local non-administrative privileges on a virtual machine could exploit to read, write, create, or delete files on the host outside the shared folder.

Successful exploitation requires the virtual machine to have a writable shared folder enabled. It's tracked as CVE-2026-149559 (CVSS score: 8.1).

The issues impact the following products and versions, along with the patched versions that address them -

* VMware Cloud Foundation and VMware vSphere Foundation 9.1.x.x - ESXi-9.1.2.0-25946735
* VMware Cloud Foundation and VMware vSphere Foundation 9.0.x.x - ESXi-9.0.2.0200-25953133
* VMware Cloud Foundation 5.x (ESX component) - 5.2.5
* VMware ESX 8.0 - ESXi80U3m-25926933
* VMware Workstation 26H1, 26H1u1 - 26H2
* VMware Fusion 26H1, 26H1u1 - 26H2
* VMware Remote Console 13.x - 13.1.2
* VMware Telco Cloud Platform 5.0.x, 5.1.x (ESX component) - [KB467817](https://knowledge.broadcom.com/external/article/467817) (requires login)

Another vulnerability of note is CVE-2026-149565 (CVSS score: 8.8), which is a command injection flaw in the SMB workflow of VMware vCenter that could allow a malicious actor with write access to the vCenter file-based backup repository to tamper with backup data to run arbitrary commands on vCenter.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

The shortcoming affects the following products and versions -

* VMware Cloud Foundation and VMware vSphere Foundation 9.1.x.x - 9.1.2.0100
* VMware Cloud Foundation and VMware vSphere Foundation 9.0.x.x - Fixed in vCenter 9.0.2.0400
* VMware vCenter 8.0 - 8.0 U3n
* VMware Cloud Foundation 5.x (vCenter component) - Async patch to 8.0 U3n
* VMware Telco Cloud Platform 3.0, 4.x, 5.0.x, 5.1.x, 5.2 (vCenter component) - [KB467817](https://knowledge.broadcom.com/external/article/467817) (requires login)
* VMware Telco Cloud Infrastructure 3.0 (vCenter component) - [KB467817](https://knowledge.broadcom.com/external/article/467817) (requires login)

"Update vCenter. Restrict write access to the backup repository to the account that vCenter uses to store backups and to the administrators who manage the repository," Broadcom said.

*(An earlier version assigned CVE-2026-149568 a CVSS score of 9.3 and counted it as the fourth Critical vulnerability. Its score is 8.8. Three of the 13 vulnerabilities are rated Critical. Update, December 19, 2026. Broadcom revised its advisory on December 18 to identify vCenter 9.0.2.0400 as the fixed release for VMware Cloud Foundation and VMware vSphere Foundation 9.0.x.x. The original version of this article listed that patch as pending.)*

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https...