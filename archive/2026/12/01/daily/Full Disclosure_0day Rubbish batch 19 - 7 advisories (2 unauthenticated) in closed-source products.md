---
title: 0day Rubbish batch 19 - 7 advisories (2 unauthenticated) in closed-source products
url: https://seclists.org/fulldisclosure/2026/Dec/1
source: Full Disclosure
date: 2026-12-01
fetch_date: 2026-12-02T23:31:58.626944
---

# 0day Rubbish batch 19 - 7 advisories (2 unauthenticated) in closed-source products

[![](/shared/images/nst-icons.svg#menu)](#menu)
![](/shared/images/nst-icons.svg#close)
[![Home page logo](/images/sitelogo.png)](/)

[Nmap.org](https://nmap.org/)
[Npcap.com](https://npcap.com/)
[Seclists.org](https://seclists.org/)
[Sectools.org](https://sectools.org)
[Insecure.org](https://insecure.org/)

![](/shared/images/nst-icons.svg#search)

[![fulldisclosure logo](/images/fulldisclosure-logo.png)](/fulldisclosure/)

## [Full Disclosure](/fulldisclosure/) mailing list archives

[![Previous](/images/left-icon-16x16.png)](0)
[By Date](date.html#1)
[![Next](/images/right-icon-16x16.png)](2)

[![Previous](/images/left-icon-16x16.png)](0)
[By Thread](index.html#1)
[![Next](/images/right-icon-16x16.png)](2)

![](/shared/images/nst-icons.svg#search)

# 0day Rubbish batch 19 - 7 advisories (2 unauthenticated) in closed-source products

---

*From*: disclosure via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Tue, 1 Dec 2026 02:43:12 +0000

---

```
Hello,

We are publishing a batch of seven advisories in closed-source products. Each
ships a full root-cause analysis and a working proof of concept; details are in
the linked pages and in the repository. Summary:

1. Moxa MGate 5121 - CVSS 9.8
   unauthenticated root command execution through the local-log clear page's diff action
   https://0day-rubbish.com/blog/diff-command-injection-root-rce

2. Moxa MGate 5121 - CVSS 9.8
   unauthenticated root command execution through the arping diagnostic
   https://0day-rubbish.com/blog/arping-command-injection-root-rce

3. Moxa MGate 5121 - CVSS 7.2
   authenticated root command execution through the Accessible IP list (iptables system())
   https://0day-rubbish.com/blog/accessible-ip-command-injection-root-rce

4. NETGEAR R7000 - CVSS 7.2
   authenticated root command execution through the ReadyShare SMB username field
   https://0day-rubbish.com/blog/readyshare-smbpass-user-command-injection-root-rce

5. NETGEAR RAX50 - CVSS 7.2
   authenticated bftpd passwd-line injection into the OpenVPN configuration, root execution
   https://0day-rubbish.com/blog/bftpd-passwd-line-injection-openvpn-conf-hijack-rce

6. Advantech EKI-1221-CE - CVSS 7.2
   authenticated root command execution through the NTP server field
   https://0day-rubbish.com/blog/ntp-command-injection-root-rce

7. Advantech EKI-1221-CE - CVSS 7.2
   authenticated root command execution through the syslog remote-server field
   https://0day-rubbish.com/blog/syslog-command-injection-root-rce

Repository: https://github.com/Exploit-Garbage/0day-Rubbish
Archive: https://0day-rubbish.com/blog

Two are reachable with no session; the other five require an administrator
session and publish 7.2 at PR:H. Nothing is withheld and no condition is
attached to this publication.

Regards,
0day Rubbish Research Team
disclosure () 0day-rubbish com
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](0)
[By Date](date.html#1)
[![Next](/images/right-icon-16x16.png)](2)

[![Previous](/images/left-icon-16x16.png)](0)
[By Thread](index.html#1)
[![Next](/images/right-icon-16x16.png)](2)

### Current thread:

* **0day Rubbish batch 19 - 7 advisories (2 unauthenticated) in closed-source products** *disclosure via Fulldisclosure (Dec 01)*

![](/shared/images/nst-icons.svg#search)

## [Nmap Security Scanner](https://nmap.org/)

* [Ref Guide](https://nmap.org/book/man.html)* [Install Guide](https://nmap.org/book/install.html)* [Docs](https://nmap.org/docs.html)* [Download](https://nmap.org/download.html)* [Nmap OEM](https://nmap.org/oem/)

## [Npcap packet capture](https://npcap.com/)

* [User's Guide](https://npcap.com/guide/)* [API docs](https://npcap.com/guide/npcap-devguide.html#npcap-api)* [Download](https://npcap.com/#download)* [Npcap OEM](https://npcap.com/oem/)

## [Security Lists](https://seclists.org/)

* [Nmap Announce](https://seclists.org/nmap-announce/)* [Nmap Dev](https://seclists.org/nmap-dev/)* [Full Disclosure](https://seclists.org/fulldisclosure/)* [Open Source Security](https://seclists.org/oss-sec/)* [BreachExchange](https://seclists.org/dataloss/)

## [Security Tools](https://sectools.org)

* [Vuln scanners](https://sectools.org/tag/vuln-scanners/)* [Password audit](https://sectools.org/tag/pass-audit/)* [Web scanners](https://sectools.org/tag/web-scanners/)* [Wireless](https://sectools.org/tag/wireless/)* [Exploitation](https://sectools.org/tag/sploits/)

## [About](https://insecure.org/)

* [About/Contact](https://insecure.org/fyodor/)* [Privacy](https://insecure.org/privacy.html)* [Advertising](https://insecure.org/advertising.html)* [Nmap Public Source License](https://nmap.org/npsl/)

[![](/shared/images/nst-icons.svg#twitter)](https://twitter.com/nmap "Visit us on Twitter")
[![](/shared/images/nst-icons.svg#facebook)](https://facebook.com/nmap "Visit us on Facebook")
[![](/shared/images/nst-icons.svg#github)](https://github.com/nmap/ "Visit us on Github")
[![](/shared/images/nst-icons.svg#reddit)](https://reddit.com/r/nmap/ "Discuss Nmap on Reddit")