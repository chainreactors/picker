---
title: 0day Rubbish batch 22 - 6 advisories (2 unauthenticated) in closed-source products
url: https://seclists.org/fulldisclosure/2026/Dec/88
source: Full Disclosure
date: 2026-12-29
fetch_date: 2026-12-30T08:53:27.149465
---

# 0day Rubbish batch 22 - 6 advisories (2 unauthenticated) in closed-source products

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

[![Previous](/images/left-icon-16x16.png)](87)
[By Date](date.html#88)
[![Next](/images/right-icon-16x16.png)](89)

[![Previous](/images/left-icon-16x16.png)](87)
[By Thread](index.html#88)
[![Next](/images/right-icon-16x16.png)](89)

![](/shared/images/nst-icons.svg#search)

# 0day Rubbish batch 22 - 6 advisories (2 unauthenticated) in closed-source products

---

*From*: disclosure via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Tue, 29 Dec 2026 18:10:00 +0000

---

```
Hello,

We are publishing a batch of six advisories in closed-source products. Each
ships a full root-cause analysis and a working proof of concept. Summary:

1. Oracle Enterprise Manager Ops Center - CVSS 9.8
   unauthenticated JSP write into the runtime webroot through the OCDoctor ECUpload handler, root command execution
   https://0day-rubbish.com/blog/unauth-rce-ocdoctor-ecupload-jsp-rce

2. BEWARD B102S IP camera - CVSS 9.8
   unauthenticated root command execution through the DDNS dnsdomain field
   https://0day-rubbish.com/blog/unauth-dnsdomain-command-injection-root-rce

3. Maian Support - CVSS 8.8
   apiKey-gated unrestricted upload through the ticket-create API leading to code execution
   https://0day-rubbish.com/blog/api-unrestricted-upload-rce

4. Maian Support - CVSS 7.2
   admin FAQ attachment upload with no extension allow-list leading to code execution
   https://0day-rubbish.com/blog/faq-upload-rce

5. Advantech EKI-1224-CE - CVSS 7.2
   authenticated root command execution through the PPP ping-target field
   https://0day-rubbish.com/blog/ping-command-injection-root-rce

6. Advantech EKI-1224-CE - CVSS 7.2
   authenticated root command execution through the DDNS configuration field
   https://0day-rubbish.com/blog/ddns-inadyn-command-injection-root-rce

Repository: https://github.com/Exploit-Garbage/0day-Rubbish
Archive: https://0day-rubbish.com/blog

Two are reachable with no session; the other four require an API key or an
administrator session. Nothing is withheld and no condition is attached.

Regards,
0day Rubbish Research Team
disclosure () 0day-rubbish com
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](87)
[By Date](date.html#88)
[![Next](/images/right-icon-16x16.png)](89)

[![Previous](/images/left-icon-16x16.png)](87)
[By Thread](index.html#88)
[![Next](/images/right-icon-16x16.png)](89)

### Current thread:

* **0day Rubbish batch 22 - 6 advisories (2 unauthenticated) in closed-source products** *disclosure via Fulldisclosure (Dec 29)*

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