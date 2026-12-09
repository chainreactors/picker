---
title: 0day Rubbish batch 20 - 6 advisories (1 unauthenticated) in closed-source products
url: https://seclists.org/fulldisclosure/2026/Dec/16
source: Full Disclosure
date: 2026-12-08
fetch_date: 2026-12-09T13:51:20.485293
---

# 0day Rubbish batch 20 - 6 advisories (1 unauthenticated) in closed-source products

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

[![Previous](/images/left-icon-16x16.png)](15)
[By Date](date.html#16)
[![Next](/images/right-icon-16x16.png)](17)

[![Previous](/images/left-icon-16x16.png)](15)
[By Thread](index.html#16)
[![Next](/images/right-icon-16x16.png)](17)

![](/shared/images/nst-icons.svg#search)

# 0day Rubbish batch 20 - 6 advisories (1 unauthenticated) in closed-source products

---

*From*: disclosure via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 7 Dec 2026 04:19:09 +0000

---

```
Hello,

We are publishing a batch of six advisories in closed-source products. Each
ships a full root-cause analysis and a working proof of concept. Summary:

1. D-Link DAP-1350 - CVSS 9.8
   unauthenticated root command execution via SQL injection login bypass and the diagnostics field
   https://0day-rubbish.com/blog/sqli-login-bypass-ping-command-injection-root-rce

2. 2N Access Commander - CVSS 7.2
   authenticated root command execution through the backup-storage username field
   https://0day-rubbish.com/blog/backup-storage-username-command-injection-root-rce

3. Lantronix SLB - CVSS 7.2
   authenticated root command execution through the CIFS/NFS passwd1 field
   https://0day-rubbish.com/blog/smbpasswd-command-injection-root-rce

4. TRENDnet TEW-827DRU - CVSS 7.2
   authenticated root command execution through the tools_admin hostname field
   https://0day-rubbish.com/blog/hostname-command-injection-root-rce

5. Edimax 3G-6218n - CVSS 7.2
   authenticated root command execution through the TestTTCP handler
   https://0day-rubbish.com/blog/testttcp-usbtest-command-injection-root-rce

6. Maian Responder - CVSS 7.2
   authenticated upload of executable PHP executed as the web user
   https://0day-rubbish.com/blog/authed-upload-rce

Repository: https://github.com/Exploit-Garbage/0day-Rubbish
Archive: https://0day-rubbish.com/blog

One is reachable with no session; the other five require an administrator
session. Nothing is withheld and no condition is attached.

Regards,
0day Rubbish Research Team
disclosure () 0day-rubbish com
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](15)
[By Date](date.html#16)
[![Next](/images/right-icon-16x16.png)](17)

[![Previous](/images/left-icon-16x16.png)](15)
[By Thread](index.html#16)
[![Next](/images/right-icon-16x16.png)](17)

### Current thread:

* **0day Rubbish batch 20 - 6 advisories (1 unauthenticated) in closed-source products** *disclosure via Fulldisclosure (Dec 07)*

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