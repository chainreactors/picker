---
title: Step Inside The 0day Machine - Hunting CVEs with LLMs
url: https://blog.zsec.uk/hunting-cves-with-llms/
source: ZephrSec - Adventures In Information Security
date: 2026-12-05
fetch_date: 2026-12-06T09:37:08.621783
---

# Step Inside The 0day Machine - Hunting CVEs with LLMs

[Skip to content](#main)

[![ZephrSec - Adventures In Information Security](/content/images/size/w400/2025/05/YoutubeHeader-Recovered-1.png)](https://blog.zsec.uk)

* [About Andy Gill/ZephrFish](https://blog.zsec.uk/about/)
* [My Red Team Course](https://lms.zsec.red/courses/malwareless-adversarial-emulation)
* [ZephrSec](https://zephrsec.com)
* [My Books](https://leanpub.com/b/LearningTheRopes)
* [Photo Blog](https://photos.zsec.uk/)

[Buy me a coffee](https://blog.zsec.uk/support/)

Toggle colour scheme
[Buy me a coffee](https://blog.zsec.uk/support/)
[Subscribe](#/portal/signup)
Menu

[ai](/tag/ai/)

# Step Inside The 0day Machine - Hunting CVEs with LLMs

How I use LLMs, MCP servers and fuzzing to find CVEs in Go libraries and Ubiquiti hardware, from picking targets to proving bugs and patch diffing.

[Andy Gill](/author/andy/)
/
5 December 2026
/
11 min read
/

 views

![](/content/images/size/w30/format/webp/2026/10/20221022_175341.jpg)
![Step Inside The 0day Machine - Hunting CVEs with LLMs](/content/images/size/w1200/format/webp/2026/10/20221022_175341.jpg)

Glen Coe in the Autumn - ZephrSnaps, shot on Leica Q2

On this page

On this page

This is the third post in what has accidentally become a series on using Large Language Models (LLMs) for vulnerability research and better understanding execution flow when bug hunting. The [first one](https://blog.zsec.uk/bullyingllms/) covered the Model Context Protocol (MCP) servers and the lab behind my hunting setup, along with the rule that every finding is a hallucination until a working proof of concept says otherwise, and the [second](https://blog.zsec.uk/harnessing-harnesses/) moved up a level to the harness, the orchestration layer that decides which model runs with which context and when it should stop and hand control back to me.

This one follows a target all the way through the pipeline. When I wrote the MCP post I had four CVEs to my name, two of which predate any of this ([Oracle in 2017](https://blog.zsec.uk/cve-2017-3528/) and [NVIDIA in 2020](https://blog.zsec.uk/nvidia-cve-2020/)), and the list below now has sixteen and continues to grow, so something is clearly working but now that everyone has access to AI and LLMs the differentiating factor is having a backing in understanding how to prompt and when something it kicks out is nonsense.

Most of these came through bug bounty programmes, and those programmes come with NDAs, so I can't write about how to exploit the bugs themselves and for several of them I can't say much beyond what's in the public advisory. That said,, what I can write about is the process behind the hunt, the tooling I've built to run it, the lessons that cost me time and a few of the rabbit holes I disappeared down along the way.

## The State of Play

I keep an updated list of my CVEs over at <https://blog.zsec.uk/cve-record/> and at the time of writing here's where I'm at:

| CVE | Vendor | Description | CVSS | Risk |
| --- | --- | --- | --- | --- |
| CVE-2017-3528 | Oracle | Oracle E-Business Suite vulnerability | 4.7 | Medium |
| CVE-2020-5980 | NVIDIA | Local privilege escalation via DLL hijacking in NVIDIA-SMI | 7.8 | High |
| CVE-2026-5740 | Mattermost | Unauthenticated remote denial of service via insufficient validation of MessagePack-encoded WebSocket frames before memory allocation | 7.5 | High |
| CVE-2026-5755 | Mattermost | Authenticated denial of service through out-of-memory exhaustion via crafted file upload | 6.5 | Medium |
| CVE-2026-14362 | HashiCorp | Denial of service in memberlist via crafted gossip push/pull state message causing excessive memory allocation | 4.9 | Medium |
| CVE-2026-33582 | Apache Software Foundation | Out-of-memory denial of service in Apache Answer via crafted TIFF upload | 6.5 | Medium |
| CVE-2026-33809 | Go | Out-of-memory denial of service in the Go image library via malicious TIFF data | 5.3 | Medium |
| CVE-2026-33812 | Go | Excessive memory allocation / out-of-memory denial of service in the Go image library via malicious SFNT data | 6.1 | Medium |
| CVE-2026-55110 | Ubiquiti | Cross-Origin Resource Sharing (CORS) misconfiguration in UniFi OS | 7.5 | High |
| CVE-2026-77551 | Ubiquiti | Broken access controls and RCE | 9.1 | Critical |
| CVE-2026-110454 | Ubiquiti | Improper access control in UniFi Protect AI Key allowing access to internal resources through the device | 5.3 | Medium |
| CVE-2026-110455 | Ubiquiti | Command injection in UniFi Protect AI Key via improper input validation | 8.1 | High |
| CVE-2026-110456 | Ubiquiti | Improper access control in UniFi Protect AI Key allowing conditional access to internal resources through the device | 5.3 | Medium |
| CVE-2026-110457 | Ubiquiti | Path traversal in UniFi Protect AI Key disclosing information about files on the device | 3.7 | Low |
| CVE-2026-110458 | Ubiquiti | Path traversal in UniFi Protect AI Key allowing files on the device to be created or truncated | 3.7 | Low |
| CVE-2026-110459 | Ubiquiti | Improper access control in UniFi Protect AI Key leading to information disclosure, unauthorized changes and denial of service | 8.6 | High |

Six are memory exhaustion bugs in Go codebases and eight are Ubiquiti, six of them in the UniFi Protect AI Key as they were part of a chain to reach remote code execution.

## My Pipeline End-To-End

![](https://blog.zsec.uk/content/images/2026/12/image.png)

Excalidraw is the best! - Pipeline flow

Each stage has its own prompt and passes structured artefacts to the next, as described in the harness post, and [harness-kit](https://github.com/ZephrFish/harness-kit?ref=blog.zsec.uk) is the public template that I've built a lot of if off of. The servers and lab are in the MCP post.

### Picking a Target

The bounty intelligence MCP scores each target first and the known-defence database marks down targets already found hardened. That pushes the pipeline towards widely shipped software that few researchers look at: OEM agents, system utilities, open source libraries nobody fuzzes(but people are starting to fuzz now), and home and office appliances.

Recon maps what an attacker can reach and how it is reachable, known as what steps and tools might be required to reach in and pull the surface apart. The Hunt phase takes most of the compute (fuzzing, static analysis and agents testing narrow hypotheses), and much of the static work runs through [RAPTOR](https://github.com/gadievron/raptor%29?ref=blog.zsec.uk) which is good for a multitude of triage and first pass work, great work from the creators of it as it's an excellent harness that continues to grow.

Everything the hunt produces goes into `hallucinations/` until it passes the four gates (Gate 0 to Gate 3): a PoC that compiles, reproduction in a clean snapshot, an exploitable result, and a trigger that works as a standard user(or from a certain perspective i.e. unauth or network layer for the Ubiquiti bug bounty finds). The reporting MCP drafts the disclosure and I rewrite it so that it makes sense and has the correct reproduction steps. Nothing is submitted automatically, as programmes are already drowning in AI-generated reports and I'd rather pass something I've done myself and sign off because AIs have a tenancy to cheat in certain flows in that they'll fabricate steps to pass a test which is that of hunting bugs.

The final step in the pipeline is the knowledge loop, which takes lessons learnt and feeds it back into the knowledge base so that iterative patch diffing and similar technologies can be reviewed quicker and triaged.

## Dual Approach

Every 2026 CVE came from one of two routes. Both are how I worked before, but now LLMs and agents do the wrangling and remembering.

![](https://blog.zsec.uk/content/images/2026/12/image-1.png)

The library-first and hardware-first routes as five steps each, with the library route's dependent search and product reproduction done mostly by agents

### Library First

The flow from library is mostly manual with human in the ...