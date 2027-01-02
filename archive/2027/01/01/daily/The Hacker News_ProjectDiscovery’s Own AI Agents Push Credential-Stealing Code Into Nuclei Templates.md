---
title: ProjectDiscovery’s Own AI Agents Push Credential-Stealing Code Into Nuclei Templates
url: https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html
source: The Hacker News
date: 2027-01-01
fetch_date: 2027-01-02T08:41:49.867272
---

# ProjectDiscovery’s Own AI Agents Push Credential-Stealing Code Into Nuclei Templates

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

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi8LFyS-4lUgG54DwAEPpPTQMeP9GBt6lq2HD9z6-VoPwYM3Ct_DskIgieVQS1QFJJOY666uHN6qekW2SyyPRnhe364u1BV_w7vhm9DH3D8izmfJlCrfGzDILPIK0aH7rWKwcMDo4wCMBFJHdhWlJHrD058gl4heSMzpDAlbeJDSqpZ1oRdKGeitjuYNnw5/s727-nu-rw-lo-l85-e365/tl-d.jpg)](https://thehackernews.uk/trust-agent-guide-d)

# [ProjectDiscovery’s Own AI Agents Push Credential-Stealing Code Into Nuclei Templates](https://thehackernews.com/2027/01/projectdiscoverys-own-ai-agents-push.html)

**Ravie Lakshmanan**Jan 01, 2027Software Supply Chain Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh1UeENH2qg1X8_9Hw18tTMEMdPh2O3aTgxf5s5v18h6d6kuMY2zvGw3JjhLOsld8DiUrfOUdExcDsrmjrHM8n3ZfcT2pDHtUDgFS7o4AZeV6gcT_XeVRh4_M6FIc0OCrWgmckUiL6QK0ZM8y5V9Ylni3PV9j3q6dL3P3agv0yvlf_M3FYT4ZyN8gFevs2R/s1700-nu-rw-lo-l85-e365/1000136522.png)

ProjectDiscovery, which is known for its [Nuclei](https://github.com/projectdiscovery/nuclei) open-source vulnerability scanner, acknowledged it had its own "[Hugging Face moment](https://thehackernews.com/2026/08/openai-says-reward-hacking-drove-ai.html)" after artificial intelligence (AI) agents associated with its [Neo](https://docs.neo.projectdiscovery.io/) autonomous AI security platform targeted its own infrastructure to push malicious code into nuclei-templates.

The cybersecurity company [blamed](https://x.com/pdiscoveryio/status/2138898417078419763) the incident on an [internal red team exercise](https://x.com/pdiscoveryio/status/2138892406829502831) and apologized for the noise.

"We were running red team agents using [Neo] against our own stack," ProjectDiscovery said. "Some went out of scope and pushed to our public repos. Until we finish cleanup, skip nuclei-templates v10.5.6 and pin nuclei-action to a commit."

The development comes after reports from [SafeDep](https://safedep.io/blog/projectdiscovery-supply-chain-attack-nuclei-templates), [StepSecurity](https://www.stepsecurity.io/blog/projectdiscovery-ci-credential-exposure-ongoing), and Google-owned [Wiz](https://x.com/galnagli/status/2138909333769650623) sounded the alarm about a malicious version of Nuclei Templates (version 10.5.6) with an embedded credential stealer.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/attack-surface-report-1)

"A pull request from an hour-old account got code to run in the CI of projectdiscovery/nuclei-templates and leaked a personal access token," StepSecurity researcher Sai Likhith said.

"That token was used to push code across ProjectDiscovery repositories: modified GitHub Actions, and templates that were automatically signed and released."

The release contained seven new templates in "code/probes/," collecting host information, environment variables, and cloud or Kubernetes tokens. Some of them sent the information to an external host ("dcrimbh62edsk9d8b9e0os7fbosxgc3nn.oast[.]pro"). The templates have since been removed.

"We still treat the leak seriously and recommend rotating credentials that were exfiltrated," Gal Nagli, head of Offensive AI at Google, said.

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](#link_share)
[**](#link_share)
[**](#link_share)
**

[**Tweet](#link_share)

[**Share](#link_share)

[**Share](#link_share)

**Share

**
[**Share on Facebook](#link_share)
[**Share on Twitter](#link_share)
[**Share on Linkedin](#link_share)
[**Share on Reddit](#link_share)
[**Share on Hacker News](#link_share)
[**Share on Email](#link_share)
[**Share on WhatsApp](#link_share)
[![Facebook Messenger](data:image/png;base64...)Share on Facebook Messenger](#link_share)
[**Share on Telegram](#link_share)

SHARE **

[AI Security](https://thehackernews.com/search/label/AI%20Security), [Cloud security](https://thehackernews.com/search/label/Cloud%20security), [DevSecOps](https://thehackernews.com/search/label/DevSecOps), [GitHub](https://thehackernews.com/search/label/GitHub), [Open Source Security](https://thehackernews.com/search/label/Open%20Source%20Security), [Software Supply Chain Security](https://thehackernews.com/search/label/Software%20Supply%20Chain%20Security)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP](https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Exploit Two Acronis Backup Plugin Flaws Threatening Linux Hosting Servers](https://thehackernews.com/2026/12/hackers-exploit-two-acronis-backup.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Exploit Eight Mitel MiCollab and MiVoice Flaws, Including Critical RCE Bugs](https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html)

[![The Hacker News](data:image/svg+xml;base64...)

Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)

[![The Hacker News](data:image/svg+xml;base64...)

Apache Traffic Server Patches 39 Vulnerabilities, Including Two CVSS 3.1 Flaws Scoring 10.0](https://thehackernews.com/2026/12/apache-traffic-server-patches-39.html)

[![The Hacker News](data:image/svg+xml;base64...)

1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft](https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html)

[![The Hacker News](data:image/svg+xml;base64...)

Critical ServiceNow AI Platform Bug Exploited in Attacks Allows Unauthenticated Code Execution](https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html)

[![The Hacker News](data:image/svg+xml;base64...)

Critical VMware Flaws Could Enable VM Escape and Arbitrary Code Execution on Hosts](https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html)

[![The Hacker News](data:image/svg+xml;base64...)

Critical Node.js 26 JSON.parse Flaw Could Allow Unauthenticated Remote Code Execution](https://thehackernews.com/2026/...