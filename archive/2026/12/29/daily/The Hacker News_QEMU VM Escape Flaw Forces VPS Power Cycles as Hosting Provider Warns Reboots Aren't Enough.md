---
title: QEMU VM Escape Flaw Forces VPS Power Cycles as Hosting Provider Warns Reboots Aren't Enough
url: https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html
source: The Hacker News
date: 2026-12-29
fetch_date: 2026-12-30T08:53:23.162870
---

# QEMU VM Escape Flaw Forces VPS Power Cycles as Hosting Provider Warns Reboots Aren't Enough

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

# [QEMU VM Escape Flaw Forces VPS Power Cycles as Hosting Provider Warns Reboots Aren't Enough](https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html)

**Swati Khandelwal**Dec 29, 2026Vulnerability / Cloud Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi8SlUaWVYy1PjYvrQMuTLc7Czj9mgLuKrAMqcO8uTcQxlD7NHprK8DlL_bW0r8XPwG287Rn89zqmoDvviqM4iy9-VLfvhDeuc9Mi1vPtD90y9rnTxO3oHdJIfnlvJVQHbwa_rlbAMKQAbxsTz62M0ZL5Mn9LPs7yhc4lLSJdlNWm36nMsISZ2zgKrF3uo/s1700-nu-rw-lo-l85-e365/servers.jpg)

Customers of the German hosting provider **netcup** must switch their virtual servers off and back on to apply a fix for a high-severity flaw in QEMU, the virtualization software running underneath them.

The flaw can allow an attacker with admin rights inside a virtual machine to run code on the host machine itself. A reboot from inside the server does not count, and the provider says it will power-cycle any server that misses its deadline.

The deadlines went out by email rather than in the public notice. In a notification a customer shared on a hosting forum, the cutoff was 06:00 CET this morning, and the affected servers show a "KVM Update" notice in the Server Control Panel until the restart is complete.

The company will carry out the power cycle itself after the deadline, without further notice. The shared notification adds that it may intervene sooner if it detects signs of active exploitation.

netcup's [security notice](https://www.netcup-status.de/2026/12/wichtige-sicherheitsmassnahme-cve-2026-137688-important-security-measure-cve-2026-137688/), posted on Monday, describes the measure only as a security update and makes no mention of any attack or breach. At the time of writing, it still listed the work as in progress.

The reason a reboot does not help is that the fix sits on the host, not inside the customer's system. Each virtual server runs as a QEMU process on the provider's hardware, and the process keeps using the old code until the server fully stops and restarts.

"A reboot from within the operating system (e.g. using reboot) is not sufficient," says the notification shared on the [customer forum](https://lowendtalk.com/discussion/225657/cve-2026-137688-happy-christmas-anyone-and-esp-to-all-our-vps-providers).

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Proxmox, whose virtualization platform uses QEMU, told its users the same thing: running virtual machines keeps the old version until they are shut down and started again, or moved live to a host that already has the update.

The flaw, tracked as **CVE-2026-137688**, is a use-after-free memory bug in vhost-net, QEMU's accelerated network path for virtual network cards. A guest with such a card can re-arm a network queue that QEMU has already freed, and the host kernel then writes data the attacker partly controls into memory the QEMU process no longer owns.

Red Hat, which assigned the flaw a preliminary CVSS score of 8.2, said in its [CVE advisory](https://access.redhat.com/security/cve/CVE-2026-137688) that "exploitation resulting in code execution in the QEMU host process has been demonstrated." The bug was reported privately on November 25 and made public last week.

The attack needs admin rights inside the guest, and in hosting that is a low bar. A paying customer already has those rights inside a rented virtual server, while the provider keeps the host.

The flaw was found by Özgün Kültekin of the security firm Wakefield, whose [vulnerability report](https://gitlab.com/qemu-project/qemu/-/issues/4940) to the QEMU project describes full root on the host in lab tests: 22 of 22 runs on Proxmox VE 9.2, where QEMU runs as root without a seccomp sandbox, and repeated successes on Debian 13 and Ubuntu 26.04.

On AlmaLinux 10.2 with SELinux enforcing, reaching host root also took a second flaw in the libvirt management layer, which the researcher says has been reported to that project separately. The exploit code is being withheld and offered privately to maintainers.

Those results come from controlled tests, not observed attacks. Red Hat says that on its platform QEMU runs as an unprivileged user confined by SELinux, so a guest that escapes into the QEMU process gets only what that confinement allows.

### Patch Status

Fixes exist for some platforms, and installing one is only half the job: each virtual machine must then be stopped and started on the new build. As of today, this is where the fixes stand:

* **Proxmox VE**: Developers published a fixed pve-qemu-kvm package, version 11.1.3-5, across the platform's repositories the day after disclosure, according to their [forum posts](https://forum.proxmox.com/threads/cve-2026-137688-any-eta-for-a-patched-pve-qemu-kvm-package.188223/). A follow-up build, 11.1.3-7, was pushed to the test repository last week to fix a boot problem in VMs that use OVMF (UEFI) firmware with virtiofs.
* **Debian**: Every release is marked vulnerable in the distribution's [security tracker](https://security-tracker.debian.org/tracker/CVE-2026-137688), with no fixed package listed.
* **Ubuntu**: The qemu package is marked "Needs evaluation" for every release in the distribution's [tracker entry](https://ubuntu.com/security/CVE-2026-137688), and the flaw is rated Medium priority there.
* **QEMU upstream**: The project tagged versions 11.1.5 and 10.0.17 on Monday. Its [release tags](https://gitlab.com/qemu-project/qemu/-/tags) carry no notes saying whether they include the fix, and as of late last week the [bug entry](https://bugzilla.redhat.com/show_bug.cgi?id=2604707) tracking the flaw still listed the proposed patch as not yet merged.
* **Red Hat**: The company has issued no fixed packages yet, but it added a workaround to its advisory today: move untrusted VMs' virtio network cards off vhost-net to QEMU's own userspace networking, by adding <backend type='qemu'/> to each virtio interface in the guest's li...