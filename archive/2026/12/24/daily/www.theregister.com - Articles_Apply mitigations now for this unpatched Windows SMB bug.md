---
title: Apply mitigations now for this unpatched Windows SMB bug
url: https://www.theregister.com/security/2026/12/24/apply-mitigations-now-for-this-unpatched-windows-smb-bug/5318418
source: www.theregister.com - Articles
date: 2026-12-24
fetch_date: 2026-12-25T08:19:15.145352
---

# Apply mitigations now for this unpatched Windows SMB bug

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
* [Podcasts](/tag/kettle)

REG AD

[security](/tag/security)

# Apply mitigations now for this unpatched Windows SMB bug

Publicly disclosed, but no known exploitation - yet

Jessica Lyons
[Jessica
Lyons](https://www.theregister.com/author/jessica-lyons)
Cybersecurity Editor

Published
thu 24 Dec 2026 // 16:48 UTC

[Make us preferred on Google](https://google.com/preferences/source?q=theregister.com)

### READ MORE

* [#### Train schedule board derails to demand an update

  1 day ago](/offbeat/2026/12/23/train-schedule-board-derails-to-demand-an-update/5318288)
* [#### Italy probes Google and Microsoft over moving subscription goalposts

  2 days ago](/saas/2026/12/22/italy-probes-google-and-microsoft-over-moving-subscription-goalposts/5318161)
* [#### Three UK councils suffer disruption amid suspected NemesIIS fallout

  6 days ago](/security/2026/12/18/three-uk-councils-suffer-disruption-amid-suspected-nemesiis-fallout/5317639)
* [#### When changing a Windows network setting could set your laptop on fire

  6 days ago](/offbeat/2026/12/18/when-changing-a-windows-network-setting-could-set-your-laptop-on-fire/5317284)
* [#### Bing Wallpaper caught interfering with Chrome default search dialog

  7 days ago](/personal-tech/2026/12/18/bing-wallpaper-caught-interfering-with-chrome-default-search-dialog/5317556)

An unpatched flaw in Windows’ Server Message Block (SMB) implementation could allow attackers who intercept certain SMB traffic to read or change shared files without a server account.

Microsoft warned that [CVE-2026-126983](https://nvd.nist.gov/vuln/detail/cve-2026-126983), a nonce reuse weakness in SMB 3.1.1, affects multiple Windows 11 releases (versions 23H2 through 26H2), along with Windows Server 2022 and 2025. It listed the bug as publicly disclosed, with no known exploitation, and deemed exploitation “less likely.”

“An attacker who can intercept SMB traffic for a session that negotiated AES-GMAC signing could forge signed SMB messages for that session,” Redmond warned in a Wednesday [security advisory](https://msrc.microsoft.com/update-guide/vulnerability/ADV260003). “The attacker could then read, modify or delete files that the signed-in user can access.”

REG AD

Redmond acknowledged OpenAI Global Government Cyber CTO Dave Aitel and Stefan Metzmacher of the Samba Team in its advisory. Samba is the open source project that lets Linux and Unix systems use SMB to communicate with Windows.

REG AD

Microsoft said that it is developing a patch, but, in the meantime, urged organizations to apply one of three mitigations: Enforce SMB encryption, remove AES-GMAC from the signing algorithm order, or disable SMB Multichannel.

The Windows giant also noted that “each mitigation trades some performance or functionality for protection, so customers should choose the option that fits their environment, with particular care for systems using SMB over RDMA.”

This, we’re told, is because of a pre-existing issue in RDMA payload signing that causes a system bug check when a signing algorithm other than AES-GMAC is used. While there’s also a fix in the works for this issue, in the meantime, the only supported mitigation for systems using SMB over RDMA is to enforce SMB encryption.

This option protects encrypted traffic against forged signatures - but the tradeoff is that clients without SMB 3.0 or later cannot connect.

Option 2 - removing AES-GMAC from the signing algorithm order - should not be used on systems running SMB over RDMA because of the risk of a system bug check. This option prevents AES-GMAC from being selected during SMB2 NEGOTIATE. “When GMAC is not negotiated, the connection uses AES-CMAC (the next preferred algorithm), which is not vulnerable to nonce reuse because it is a PRF-based MAC,” Redmond explained.

Microsoft’s disclosure also includes instructions for all three mitigation methods.

Option 3 - disabling SMB Multichannel - prevents session binding entirely and thus eliminates the session-binding nonce reuse path. The downside, however, is that it significantly reduces performance in multi-NIC and RDMA environments and also disables SMB Direct. ®

[...