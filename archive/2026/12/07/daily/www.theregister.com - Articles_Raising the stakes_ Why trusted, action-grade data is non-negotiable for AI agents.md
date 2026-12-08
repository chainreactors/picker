---
title: Raising the stakes: Why trusted, action-grade data is non-negotiable for AI agents
url: https://www.theregister.com/security/2026/12/07/sponsored-raising-the-stakes-why-trusted-action-grade-data-is-non-negotiable-for-ai-agents/5314650
source: www.theregister.com - Articles
date: 2026-12-07
fetch_date: 2026-12-08T12:32:27.971929
---

# Raising the stakes: Why trusted, action-grade data is non-negotiable for AI agents

[Jump to main content](#main)

Search

TOPICS

* Security
  + [All Security](/security)
  + [Cyber-crime](/cyber_crime)
  + [Patches](/patches)
  + [Research](/research)
  + [CSO](/cso)
* Off-Prem
  + [All Off-Prem](/off_prem)
  + [Edge and IoT](/edge_iot)
  + [Channel](/channel)
  + [PaaS and IaaS](/tag/paas-iaas)
  + [SaaS](/saas)
* On-Prem
  + [All On-Prem](/on_prem)
  + [Systems](/systems)
  + [Storage](/storage)
  + [Networks](/networks)
  + [HPC](/hpc)
  + [Personal Tech](/personal_tech)
  + [Cx0](/cxo)
  + [Public Sector](/public-sector)
* Software
  + [All Software](/software)
  + [AI and ML](/tag/ai%20and%20ml)
  + [Applications](/applications)
  + [Databases](/databases)
  + [DevOps](/devops)
  + [OS Platforms](/tag/os%20platforms)
  + [Virtualization](/virtualization)
* Offbeat
  + [All Offbeat](/offbeat)
  + [Columnists](/columnists)
  + [BOFH](/bofh)
  + [Legal](/legal)
  + [Site News](/site_news)
  + [About Us](https://www.theregister.com/about_us)

* Special Features
  + [All Special Features](/special_features)
  + [SC 26](/special_features/sc26)
  + [Supercomputing Month 2026](/special_features/supercomputing_month_2026)
  + [Nvidia GTC Berlin 2026](/special_features/nvidia_gtc_berlin_2026)
  + [Cybersecurity Month 2026](/special_features/cybersecurity_month_2026)
  + [VMware Explore 2026](/special_features/vmware_explore_2026)
  + [Cloud Infrastructure Month 2026](/special_features/cloud_infrastructure_month_2026)
  + [HPE: AI Explainers](/explainer/ai-explainer)
  + [Agentic AI](/special_features/agentic_ai)
  + [The Future of the Datacenter](/special_features/future_of_the_datacenter)
  + [Nvidia GTC](/special_features/nvidia_gtc)
  + [Computex 2026](/special_features/computex)
  + [AI Infrastructure Month 2026](/special_features/ai_infrastructure_month_2026)
  + [The State of Storage 2026](/special_features/state_of_storage_2026)
  + [RSA Conference](/special_features/rsa)
* Vendor Voice
  + [All Vendor Voice](https://vendorvoice.theregister.com/)
  + [Modernizing Financial Services with FIS and AWS](https://vendorvoice.theregister.com/aws_fis_capital_markets/)
  + [Barco](https://vendorvoice.theregister.com/barco/)
  + [Infinidat](https://vendorvoice.theregister.com/infinidat/)
  + [Everpure](https://vendorvoice.theregister.com/everpure/)
  + [Rubrik](https://vendorvoice.theregister.com/rubrik/)
  + [Make it real with Capgemini and AWS](https://vendorvoice.theregister.com/aws_capgemini/)
  + [Money Movement Hub](https://vendorvoice.theregister.com/aws_fis/)
  + [ZTE](https://vendorvoice.theregister.com/zte_news_and_stories/)
  + [Nutanix: Scale Kubernetes. Not Chaos.](https://vendorvoice.theregister.com/nutantix_cloud_native_apps/)
  + [AWS New Horizon](https://vendorvoice.theregister.com/aws_new_horizon/)
  + [Digicert](https://vendorvoice.theregister.com/digicert)
  + [Netscout](https://vendorvoice.theregister.com/netscout)
* Resources
  + [Intelligence](https://intelligence.theregister.com)
  + [Webinars & Events](https://intelligence.theregister.com/events/list/)
  + [Newsletters](https://account.theregister.com/login?r=https%3A%2F%2Faccount.theregister.com%2Fedit%2Fnewsletter%2F)

Search

[![Go to frontpage. Logo, The Register](/view-resources/dachser2/public/theregister/logo.svg)](https://www.theregister.com)

[![Go to frontpage. Logo, The Register](/view-resources/dachser2/public/theregister/logo.svg)](https://www.theregister.com)

[![Go to frontpage. Logo, The Register](/view-resources/dachser2/public/theregister/logo.svg)](https://www.theregister.com)

* [Sign in](https://account.theregister.com/login)

* [AI](/tag/ai%20and%20ml)
* [Security](/tag/security)
* [Software](/tag/software)
* [Microsoft](/tag/microsoft)
* [DevOps](/tag/devops)
* [Open Source](/tag/open%20source)
* [BOFH](/tag/bofh)
* [Who, Me?](/tag/who%20me)
* [On Call](/tag/on%20call/)
* [Post-quantum panic](/tag/post-quantum%20cryptography)

security

# Raising the stakes: Why trusted, action-grade data is non-negotiable for AI agents

SPONSORED FEATURE:  When AI moves from recommending actions to taking them, observability data must also evolve

Phil Muncaster
[Phil
Muncaster](https://www.theregister.com/author/Phil-Muncaster)

Published
mon 7 Dec 2026 // 16:00 UTC

[Make us preferred on Google](https://google.com/preferences/source?q=theregister.com)

AI is changing the game for enterprise IT teams. Agentic deployments offer a tantalizing opportunity to scale and improve operations without scaling effort. It’s part of the reason why over a quarter of large organizations are ramping up their use of AI agents, according to [some estimates](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai#/)[.](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai#/)

But agentic AI also creates new challenges. Most traditional observability telemetry is not designed for AI that works autonomously and at machine speed. Too often it is self-reported, aggregated and incomplete. If the data on which your agents are reasoning and taking action can’t be trusted to tell the whole story, AIOps starts to break down.

By contrast, deep packet inspection (DPI) offers a path to sufficiently trustworthy observability data. The data generated from DPI provides the context, fidelity, timeliness, and consistency organizations need to be confident that AI agents are making the right calls. Without it, autonomous systems could amplify the impact of bad decisions. And the business will suffer.

## Why data matters

When AI moves from recommending actions to taking them, organizations must pay closer attention to the data that agents are leveraging. Agentic systems can fail when their evidence is incomplete or misleading, even when the underlying model is capable. Better models don’t necessarily produce better outcomes. But they can deliver more confidently wrong outcomes at a greater speed and scale.

So what does action-grade data look like?

Different observability data sources capture different aspects of system behavior, and it helps to think of observability telemetry as falling into one of two camps: sampled or observed. The distinction is whether teams and agents need to reconstruct what happened from sampled data or can work with a direct record of what happened. For example, logs record what an application chooses to record about itself, while packet-derived telemetry records the communications themselves as they happen. With an experienced human in the loop, sampled data can be sufficient for many use cases. But agents infer causes based only on the data available to them, and incomplete coverage can lead to incorrect conclusions. When the state needs to be reconstructed, the model is forced to fill in the gaps with a statistically likely estimation. Its output may appear authoritative but in reality it is anything but.

And that is why observed data is so crucial for AI-driven observability. The data generated by network-level sensors conducting deep packet inspection sees what is crossing the wire in real time. This reduces visibility gaps and the need to reconstruct what happened.

## When sampled data fails

There are various reasons organizations should be cautious about relying too heavily on sampled data sources like logs for agentic AI-powered ITOps. First, they are generated on the system it describes. A misconfigured system might misreport its own state. A crashed application may not log at all. And a compromised endpoint might offer up a misleading report.

“Once an attacker controls a host, everything that host says about itself is within their reach: its logs, health checks, even the monitoring agent,” explains NETSCOUT director of enterprise strategy, Jack Callahan. “A compromised application can report itself as healthy. But the traffic it sends across the network still shows who it’s actually talking to and how.”

There are other challenges. Instrumentation bias restricts observability only to what developer...