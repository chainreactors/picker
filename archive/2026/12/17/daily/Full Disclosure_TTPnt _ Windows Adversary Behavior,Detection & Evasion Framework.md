---
title: TTPnt / Windows Adversary Behavior,	Detection & Evasion Framework
url: https://seclists.org/fulldisclosure/2026/Dec/35
source: Full Disclosure
date: 2026-12-17
fetch_date: 2026-12-18T07:28:48.172564
---

# TTPnt / Windows Adversary Behavior,	Detection & Evasion Framework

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

[![Previous](/images/left-icon-16x16.png)](34)
[By Date](date.html#35)
[![Next](/images/right-icon-16x16.png)](36)

[![Previous](/images/left-icon-16x16.png)](34)
[By Thread](index.html#35)
[![Next](/images/right-icon-16x16.png)](36)

![](/shared/images/nst-icons.svg#search)

# TTPnt / Windows Adversary Behavior, Detection & Evasion Framework

---

*From*: hyp3rlinx <apparitionsec () gmail com>
*Date*: Wed, 16 Dec 2026 22:35:48 -0500

---

```
Lightweight, non-destructive closed-loop framework for emulating
adversary behaviors on Windows NT systems, verifying telemetry, Sigma
rule coverage, and testing detection evasion safely without
downloading external payloads, relying on dangerous commands, or
staging live malware/exploits.

Overview & Execution Modes
ttpnt is a lean transparent Windows-based TTP emulation and
closed-loop detection validation CLI. It runs TTPs (Tactics,
Techniques, and Procedures), chains, profiles, or scenarios, captures
telemetry (or synthetic audit records), and validates coverage against
Sigma rules without tampering with rules to force passes.

Native vs. Synthetic Mode
Native Mode (default): Executes commands locally on the target Windows
host, applies safe offline/local handling where defined, runs cleanup
when --cleanup is set provided a cleanup step is defined in the test,
and correlates real host telemetry e.g. (record_id, Image,
CommandLine, ScriptBlockText).
Synthetic Mode (--mode synthetic): Generates synthetic audit records
for closed-loop testing, isolated VMs, or CI/CD pipelines where mock
telemetry is sufficient. Synthetic matches are explicitly marked in
audit output so they are never confused with live host telemetry.

Why It's Built This Way
True gaps over inflated coverage scores: Unmatched commands are
reported as genuine detection gaps rather than hidden by tuning or
relaxing rules.
Environment constraints are visible: Non-zero exit codes from missing
local files, offline network rewrites, or unprivileged calls are
surfaced clearly instead of faking success.
Lean and self-contained: Built for detection engineers, purple
teamers, and lab/on-prem workflows that want fast, repeatable
command-to-rule verification without heavy fleet orchestration.

Capabilities
TTPnt executes controlled Windows-based adversary behaviors using
native utilities/Living-off-the-Land Binaries (LOLBins) or a synthetic
command-line option, evaluates resulting telemetry against Sigma
rules, and tracks coverage over time via audit history and the web
dashboard (config/dashboard_history.json).

Download:
https://github.com/hyp3rlinx/TTPnt

Demo:
https://www.youtube.com/watch?v=BV-R3l9XCAE

hyp3rlinx
_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](34)
[By Date](date.html#35)
[![Next](/images/right-icon-16x16.png)](36)

[![Previous](/images/left-icon-16x16.png)](34)
[By Thread](index.html#35)
[![Next](/images/right-icon-16x16.png)](36)

### Current thread:

* **TTPnt / Windows Adversary Behavior, Detection & Evasion Framework** *hyp3rlinx (Dec 16)*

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