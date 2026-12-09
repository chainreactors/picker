---
title: Vast.ai: 276-entry assessment, 17 Critical returned as P4 or Duplicate, no fix confirmed on day 46
url: https://seclists.org/fulldisclosure/2026/Dec/17
source: Full Disclosure
date: 2026-12-08
fetch_date: 2026-12-09T13:51:20.249525
---

# Vast.ai: 276-entry assessment, 17 Critical returned as P4 or Duplicate, no fix confirmed on day 46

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

[![Previous](/images/left-icon-16x16.png)](16)
[By Date](date.html#17)
![Next](/images/right-icon-16x16.png)

[![Previous](/images/left-icon-16x16.png)](16)
[By Thread](index.html#17)
![Next](/images/right-icon-16x16.png)

![](/shared/images/nst-icons.svg#search)

# Vast.ai: 276-entry assessment, 17 Critical returned as P4 or Duplicate, no fix confirmed on day 46

---

*From*: security () voidrelic org
*Date*: Fri, 4 Dec 2026 20:33:06 +0000

---

```
An external assessment of Vast.ai's open source release chain and its tenant
isolation was submitted on 2026-10-19: 276 catalogued entries, 111 independent
root causes, 17 rated Critical.

The open source surface matters here because it is what users install: packages on
npm and PyPI that carry the vendor's own tool names, and container images pulled
from public registries by the template catalogue. We found third-party packages
claiming names that correspond to the vendor's CLI and tooling, one of which
instructs users to supply their real platform API key, with further matching names
left unregistered. We found no build provenance across the vendor's published
artefacts: no PEP 740 attestations, no signed images, no digest pinning on
catalogue-referenced images.

Vast.ai's Vulnerability Disclosure Policy commits to initial triage and severity
rating within five business days. That milestone fell on 2026-10-26.

The first per-entry disposition arrived on 2026-11-20, covering the 17 Critical
entries. All 17 were assigned to P4 or to Duplicate. None was validated at
Critical. We contested 14 of the 17 with entry-by-entry factual questions on
2026-11-21. That letter has not been answered.

On 2026-12-01 Vast.ai replied that the assessments "remain unchanged", that it
"has not agreed to the proposed review or disclosure deadlines", and that monetary
rewards are "discretionary and are not guaranteed". No date has been given for the
remaining 259 entries.

As of publication, day 46, no fix has been confirmed to the reporter for any entry.

The record contains the submission dates, the entry counts, the severity
distribution, the per-entry dispositions as issued, the remediation status as known
to us, and the full correspondence (16 messages, redacted):

    https://disclosure.voidrelic.org/vast

Repository, with SHA-256 of every artefact:

    https://github.com/voidrelic-security/voidrelic.org/tree/main/vast

The record contains no customer data, no credentials, no exploitation steps, no
reproduction detail, and no description of any finding's location or mechanism.
Entry-level technical detail is scheduled for 2027-01-17, the ninetieth day after
submission, which is the window the vendor's own policy provides.

voidrelic research
security () voidrelic org
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](16)
[By Date](date.html#17)
![Next](/images/right-icon-16x16.png)

[![Previous](/images/left-icon-16x16.png)](16)
[By Thread](index.html#17)
![Next](/images/right-icon-16x16.png)

### Current thread:

* **Vast.ai: 276-entry assessment, 17 Critical returned as P4 or Duplicate, no fix confirmed on day 46** *security (Dec 07)*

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