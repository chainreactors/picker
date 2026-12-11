---
title: Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs
url: https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html
source: The Hacker News
date: 2026-12-10
fetch_date: 2026-12-11T17:21:12.576071
---

# Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs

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

# [Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs](https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html)

**Ravie Lakshmanan**Dec 10, 2026Artificial Intelligence / Malware

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhko0z3lSrYJ4YOdLxJpTCcgvHnXGUVshQnkJXRa9xKe9dRG3ZhmCMaoLCuYEL1Xz3iM3VI5uLR30GmgO8ZQ_GR173PdlV9aBlkHtWOZnkQurFAwMvyXbZp2sBEz-Ze_HHqHGvhwd-nWTunvMa-jHDdwt7mKLG2y1STGoYCdXTjtRe70d45FlYHZPd1gVEE/s1700-nu-rw-lo-l85-e365/opencode.png)

Microsoft haș disclosed details of a [ClickFix](https://thehackernews.com/2026/11/romulus-clickfix-attacks-deliver-rat.html) campaign targeting cryptocurrency users to install a malicious browser extension and abuse a legitimate artificial intelligence (AI) coding agent.

"The campaign uses a fake CAPTCHA to instruct targets to paste a PowerShell command into the Windows Run dialog box," the tech giant [said](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/). "The command downloads an installer that adds a malicious PDF Viewer extension to browser profiles and runs a PowerShell task runner. The extension can collect browser cookies and screenshots and inject attacker-supplied JavaScript into web pages."

In addition, the PowerShell task runner launches a script to download [OpenCode](https://opencode.ai/docs/), if not already present, and supply it with attacker-controlled instructions.

"A scheduled task reruns the installer hourly, which refreshes and relaunches the task runner, enabling repeated execution of attacker-controlled prompts on the device," the Microsoft Security Research team added. "The AI agent component in the attack operates on the local computer running attacker-controlled prompts on the local device on a periodic basis, giving the attacker the ability to run malicious local device operations."

The starting point of the attack is a fake reCAPTCHA verification prompt displayed on a landing page ("[wln[.]ink](https://www.virustotal.com/gui/domain/wln.ink/detection)"), purportedly claiming to redirect users to a web page advertising cryptocurrency prices. As is the case with ClickFix attacks, victims are instructed to copy and paste a PowerShell command into the Windows Run dialog.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The command then launches an installer script ("i.ps1") hosted on the same domain that's responsible for installing the browser implant and a PowerShell task runner capable of launching OpenCode with malicious instructions to steal sensitive data from the host.

The extension is retrieved from a GitHub repository and masquerades as a "PDF Viewer" (ID: kklpcoclpjjfiboodbmcpogicnanoopp) and targets Chromium-based web browsers like Google Chrome, Microsoft Edge, Brave, and Opera.

It's designed to collect browser cookies, browsing history (up to 5,000 entries), screenshots, and form data; inject remotely supplied JavaScript into pages; and communicate over a WebSocket channel with the threat actor domain to execute remote commands.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiK12FLm71QSU2dk6-ATYwo4ZZwKMMH_LsnzKQA2OWDQRUQxIxawEfp337fXvv_UuiHWmsfXtcFSsUmg9TzXJ34rS_ARUpNcW2Tfb2eXdTecPh9OMvJwL-xc_9nfMhZGKxN33Xa4EKHDRF-ybR0zyfrzZew2KP3Q8SqYnajXx3bjs-nNil0KAHY7G2Dh4OC/s1700-nu-rw-lo-l85-e365/powershell.png)

In tandem, the installer writes and launches a second PowerShell script ("run-ai.ps1") to retrieve tasking JSON prompts from the server and pass them to the OpenCode agent. If the connection to the server fails, the script uses a repository-hosted prompt ("prompt-default.json") as a fallback mechanism.

"If the per-deviceAI task runner prompt retrieval fails, the AI task runner runs the repository-hosted prompt that requests system information and Chrome and Edge cookie databases, followed by ZIP staging and upload," Redmond said. The prompt is disguised as an emergency backup operation due to imminent "critical system failure."

The activity has not been attributed to a named threat actor or group. It's unclear when the campaign began or whether it resulted in any successful compromise. The primary domain was registered on September 22, 2026.

Microsoft has warned that removing the extension alone is insufficient to remove the malware's persistence mechanism. Instead, it's recommended to delete the extension, the AI task runner, and the scheduled task, followed by checks to determine if browser sessions or credentials were exposed.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

The disclosure coincides with a number of ClickFix campaigns that -

* Use a fake "Gateway Verification" page that lures a user into pasting a command into PowerShell that uses "mshta.exe" to launch an HTA dropper, which then downloads a PowerShell loader that fetches a PNG image and extracts a PowerShell injector hidden in its pixel data to load [ACR Stealer](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-11-24-ClickFix-campaign-for-ACR-Stealer.txt) in memory.
* Use fake banking and tax-portal "master data confirmation" email lures targeting German-speaking victims to trick them into pasting a PowerShell command into the Windows File Explorer address bar. The PowerShell loader leverages [browser-cache smuggling](https://thehackernews.com/2026/10/clickfix-smuggles-payloads-through.html) to bypass Script Engine blocking controls and deliver a C-based loader designed to retrieve [Olympic RAT](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-03-ClickFix-Activity-for-Olympic-RAT.txt), a C++ remote access trojan (RAT) featuring WebRTC screen viewing, hidden desktop access, keylogging, remote terminal, and in-memory module loading.
* Use a [compromised website](https://www.cyberproof...