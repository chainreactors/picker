---
title: ThreatsDay: NVIDIA Zero-Click RCE, Linux Backdoor Returns, Antivirus-Killing Driver + 18 More Stories
url: https://thehackernews.com/2026/12/threatsday-nvidia-zero-click-rce-linux.html
source: The Hacker News
date: 2026-12-10
fetch_date: 2026-12-11T17:21:11.624070
---

# ThreatsDay: NVIDIA Zero-Click RCE, Linux Backdoor Returns, Antivirus-Killing Driver + 18 More Stories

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

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEin47hMwgY4UBy7fbwE3SsXxhhF4eRAEP5nksyD_C2sFvN_LI3F7yhaqBxTXm-wGzk9VvEhXVWwmov-Ip2LKOvcKmmzv629BiqPobp9N4eNhKnsNZ-26NUZ_GbAJLBL3ObFKq0goxR-haG8KNpN1NVGShJFzsqVNMo7jtad5XeDQpZL1Enh754bMBqgcA7l/s727-nu-rw-lo-l85-e365/ThreatLocker-d.jpg)](https://thehackernews.uk/zero-trust-world-d)

# [ThreatsDay: NVIDIA Zero-Click RCE, Linux Backdoor Returns, Antivirus-Killing Driver + 18 More Stories](https://thehackernews.com/2026/12/threatsday-nvidia-zero-click-rce-linux.html)

**Ravie Lakshmanan**Dec 10, 2026Hacking News / Cybersecurity

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhGp3SpAEXgsgdjjfUaHLxKLfh2vE0Irquv4WGJ_xoBFoAVPryLJ9ZFZMxX0hptHkzN0SV8FW2KXPQ8EKLBooa7aGvee1yUX9e8o-j0JO58mmM445ibfuO9_cix2vmret4wF18mWFjvCUrzJ67qj2Z1aTXzhhn6pdipmyqJqkC0ofCeWLrjLtPfQO80xvnY/s1700-nu-rw-lo-l85-e365/tday-dec.png)

How much of a cyber attack can happen without anything looking out of place? Quite a bit, judging by this week's stories. Even a genuine website, a routine software update, or a tool meant to stop malware can end up helping the wrong people.

There’s also a strange gap between what attackers are already doing with AI and what researchers are still trying to understand about it. Meanwhile, some security flaws are making the whole business of breaking into computers needlessly easy.

A few stories this week might change what you consider safe in the first place. They're worth a closer look.

1. Trusted domain weaponized

   [Web Shell Attack Deploys Microsoft 365 Phishing Proxy](https://www.huntress.com/blog/drupal-webshell-attack)

   Huntress has disclosed details of a cyber attack in which an attacker with a valid Drupal administrator login installed a malicious module with a web shell disguised as a PHP controller that turns a URL parameter into shell commands without requiring a login. After eight-and-a-half minutes of issuing the first command, the attacker deployed a custom Microsoft 365 phishing proxy on the victim's own domain. "The web shell and the phishing kit were two halves of one operation: the shell supplied access, secrets, a tunnel, and a map of the internal network," Huntress [said](https://www.huntress.com/blog/drupal-webshell-attack). "The kit turned the victim's trusted website into the phishing page. A rewrite rule in an .htaccess file redirects every request in that directory to a single PHP file, which relays Microsoft's real sign-in page and collects what passes through."
2. Zero-click command execution

   [Critical Flaw in NVIDIA CUDA-Quantum](https://quantum-rift.pages.dev/)

   A zero-click vulnerability in NVIDIA CUDA-Quantum (CVE-2026-24224, CVSS score: 9.8) could allow code execution, escalation of privileges, information disclosure, data tampering, or denial-of-service by means of an operating system command injection. "This zero-click vulnerability in NVIDIA CUDA-Quantum allows an unauthenticated network client to submit code that reaches the host process through the REST server's LLVM execution path," security researcher Mohamed Lemine Ahmed Jidou [said](https://quantum-rift.pages.dev/). "The server applies checkNvqirCalls to code that enters through the MLIR path, but the direct LLVM IR path reaches wrapped-kernel construction without the same verifier. The JIT’s process-symbol lookup then turns an externally declared host function into an executable dependency. The result is process-level OS command execution without memory corruption, an ASLR bypass, or user interaction." The vulnerability has been codenamed QuantumRift. The vulnerability has since been [patched](https://github.com/NVIDIA/product-security/tree/main/2026) by NVIDIA.
3. PDF viewer conceals backdoor

   [QuartzLine Targets Multiple Sectors](https://www.trendaisecurity.com/en-us/resources-insights/trendai-security-blog/quartzline-campaign)

   An application called QuartzLine bundles a working PDF viewer as its lure, but then establishes persistence covertly by quietly self-updating its binary under the guise of a routine update check. "It uses scheduled tasks and self-replacing binaries to stay embedded while exfiltrating victims' Chrome history, hitting education, government, and healthcare organizations with lean IT teams hardest," TrendAI [said](https://www.trendaisecurity.com/en-us/resources-insights/trendai-security-blog/quartzline-campaign). The campaign first emerged in September 2026. The activity is also tracked by Google-owned Mandiant under the name [CLOUDHAZE](https://malpedia.caad.fkie.fraunhofer.de/details/win.cloudhaze). "In customer environments, we've seen the attacker run what behaves like a Chrome data stealer, push a new build, and drop a second-stage remote access trojan (RAT)," Expel [noted](https://expel.com/blog/quartzline-a-working-pdf-viewer-with-a-backdoor-inside/) in October 2026. Present within the PDF viewer is a backdoor called Zenith that, according to [Rogue Authority](https://rogueauthority.org/quartzline-signed-pdf-viewer-zenith-backdoor), can run any Windows command and tamper with Chromium-based browser profiles. The malware is assessed to be distributed via malicious Google ads. However, there are no indications that victims searched for a PDF viewer. QuartzLine also serves as a conduit for IronBark, while simultaneously being delivered via its own ad funnel. In at least one case, the malware decrypted Chrome's protected stored data after a browser relaunch, although no evidence of data exfiltration has been observed. "Both QuartzLine and IronBark also change Chrome’s default search engine and new-tab page to attacker-controlled domains," Expel said.
4. Fake IT support drops RATs

   [Teams Attack Chain Leads to MisterShellRAT and EtherRAT](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-09-Fake-IT-Support-for-Mister-Shell-RAT-and-EtherRAT-Dropper.txt)

   Attackers masquerading as IT support on Teams have been found using Quick Assist to install MisterShellRAT, a Go-based remote access trojan (RAT), and an evolved version of EtherRAT. "Follow-on analysis of the Mister Shell C2 infrastructure revealed a multi-tenant, dual-tier backend (Apache/PHP operator web UI on port 80 and a Python FastAPI/uvicorn implant API on port 8080) active since at least May 2026 across at...