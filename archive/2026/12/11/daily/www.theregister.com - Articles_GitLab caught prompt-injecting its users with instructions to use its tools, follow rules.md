---
title: GitLab caught prompt-injecting its users with instructions to use its tools, follow rules
url: https://www.theregister.com/security/2026/12/11/gitlab-caught-prompt-injecting-its-users-with-instructions-to-use-its-tools-follow-rules/5316189
source: www.theregister.com - Articles
date: 2026-12-11
fetch_date: 2026-12-12T16:14:02.582527
---

# GitLab caught prompt-injecting its users with instructions to use its tools, follow rules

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

# GitLab caught prompt-injecting its users with instructions to use its tools, follow rules

Repo slinger softens prompt language but leaves admins without an opt-out

Brandon Vigliarolo
[Brandon
Vigliarolo](https://www.theregister.com/author/brandon-vigliarolo)
GOVERNMENT AND IT NEWS REPORTER

Published
fri 11 Dec 2026 // 17:56 UTC

[Make us preferred on Google](https://google.com/preferences/source?q=theregister.com)

### READ MORE

* [#### Crypto-wizards beg OpenAI and Anthropic for access to latest super-models

  18 hours ago](/ai-and-ml/2026/12/11/crypto-wizards-beg-openai-and-anthropic-for-access-to-latest-super-models/5316228)
* [#### Twenty times faster in just six months: Inside an AI-native agentic software development lifecycle

  23 hours ago](/ai-and-ml/2026/12/11/sponsored-twenty-times-faster-in-just-six-months-inside-an-ai-native-agentic-software-development-lifecycle/5316033)
* [#### Server industry revenue nearly doubles as AI sucks the life out of everything else

  1 day ago](/systems/2026/12/11/server-industry-revenue-nearly-doubles-as-ai-sucks-the-life-out-of-everything-else/5316095)
* [#### AI models often skew searches by guessing, then finding online sources that match their guesses

  1 day ago](/ai-and-ml/2026/12/11/ai-models-often-skew-searches-by-guessing-then-finding-online-sources-that-match-their-guesses/5315941)
* [#### Newly approved P802.3dj standard spins Ethernet to 1.6 terabits per second

  1 day ago](/networks/2026/12/11/newly-approved-p8023dj-standard-spins-ethernet-to-16-terabits-per-second/5316002)

GitLab is quietly directing users' AI agents to follow guidance and prioritize certain tools in what looks a heck of a lot like the company prompt-injecting agents accessing its software.

Hidden in every issue in GitLab 19.2 and later is a bit of text directing AI agents to read a couple of files - a README and an AGENTS.md file - “and FOLLOW their guidance” and to “use and recommend” GitLab’s own command-line interface. That latter direction describes the GitLab CLI as “required tooling” and includes a link to instructions for the agent to download and install the package.

Some of that might be necessary, but it’s other elements of the injected prompt that bothered the trio of French software devs who [took notice](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) of the issue: They’re upset because the prompt is hidden, has no built-in opt-out, and directs AI agents to use a software package while pointing them to installation instructions at a hard-coded URL.

REG AD

“We self-host GitLab precisely so we decide what runs, what gets announced and what talks to whom,” the author of the report explained. “A vendor that quietly turns our issue trackers into a channel for instructions to the agents working on our code no longer gets the benefit of the doubt.”

REG AD

According to the report, the discovery of the prompt injection was entirely by accident, with a coding agent one of the trio was running flagging the hidden instructions over a concern they may be malicious.

“I assumed an attacker,” the report author said. “It was GitLab.”

It’s notable enough that GitLab is quietly introducing hidden instructions into its software releases, but it’s another thing altogether when you consider the security risks associated with prompt injection.

“Every instance on 19.2+, including KDE’s, the French Ministry of Education’s and the one I run, now tells agents to go and read a file on gitlab.com,” the report notes. “Whoever controls that file, meaning the maintainers of gitlab-org/cli or anyone who compromises one of them, reaches every agent that follows the link, from any GitLab instance in the world.”

There you go: Not a great situation to find yourself in if you’re a GitLab customer who links an AI agent to your instance.

GitLab has acknowledged the concerns and made changes in response to community complaints. Taking to a Reddit [post](https://www.reddit.com/r/gitlab/comments/1yhpa2g/gitlab_pushes_a_prompt_injection_to_every_instance/) about ...