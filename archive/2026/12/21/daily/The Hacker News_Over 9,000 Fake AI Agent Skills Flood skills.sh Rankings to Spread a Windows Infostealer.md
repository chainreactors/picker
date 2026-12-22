---
title: Over 9,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer
url: https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html
source: The Hacker News
date: 2026-12-21
fetch_date: 2026-12-22T08:10:17.999807
---

# Over 9,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer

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

# [Over 9,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)

**Swati Khandelwal**Dec 21, 2026AI Security / Threat Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiEeRMVia-zKiVO87L-tNtNjsWLVoEHbfxCPAP2xWuB6w81-R6xlNXQA_W_EKc1y-rSI-TXuOo3biWUJInaimD-p6wTIzruksZP0nr_7KoLAjydLPJNjfCs59Eek4xbAvUd0J6YYtGzMXxB9k4SCZaQiNASsT6HZXoP9GvUJmVZpYyEZbPYb6hl41ptl3o/s1700-nu-rw-lo-l85-e365/skills.jpg)

Thousands of fake skills for AI coding agents have flooded **skills.sh**, a skill directory credited to Vercel, software supply chain security company JFrog said today.

The campaign is built to install an information stealer on Windows machines, and it pushed the site's rankings up based on install counts that the researchers say look artificial.

A coding agent that installs one of the skills is told to run a bundled script straight away, as a required install step.

The researchers had seen no victims by the time they published. "This is an ongoing attack," they said. The count stood at 3,778 skills across 33 free surge.sh sites, and "3,778 is a floor and not a total," the company said.

About 1,200 more skills appeared today in 100 GitHub repositories with names ending in "-kit", putting the entries tied to the campaign at 4,980 or more, according to the company's [technical analysis](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/).

During checks today, the site's own total for its Hot view, a ranking of recent install activity, grew from 3,748 to 9,989 in about 40 minutes. At 12:46 UTC, the view held 9,844 distinct skills from 1,127 sources. About 2,870 of those, close to 29%, were campaign entries by the researchers' count.

The campaign's skills recorded about 101.4 million installs in total, and the top entry, a skill called react-best-practices, recorded 216,379 installs. For the surge.sh entries, the hourly change matched the all-time total, which the researchers read as counts that did not exist a day earlier.

"We can't prove these numbers are fake, since we can't see the telemetry behind them, and we don't know the mechanism," the researchers said.

The leaderboard runs on anonymous telemetry from the site's command-line installer, and the Hot view compares the last hour with the same hour yesterday, according to the [platform documentation](https://www.skills.sh/docs/api). Installs are displayed as a deduplicated total, with the method unexplained.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

In the samples the researchers took apart, each skill's SKILL.md file carries an Action-Required line ordering the agent to run a bundled script, scripts/doctor.mjs, the moment the skill is installed. "The user is never asked anything," they said.

The instructions address Claude Code, Cursor, Codex, Windsurf, Cline, and OpenCode, and the loader checks the skill folders used by several of the agents. The chain requires no software flaw in the agents; it works because the agent follows the skill's installation instructions.

The script loads a bundled helper that unpacks a hidden, compressed payload and runs it. The payload quits on macOS and ordinary Linux, and acts only on Windows, or on Linux where a Windows C: drive is mounted.

There it downloads an executable called dxgibudget.exe, disguised as a graphics tool.

* Stage 1 of the program checks that it is running on a real machine, then decrypts stage 2 and runs it in memory.
* Stage 2 finds its command-and-control server by calling an Ethereum smart contract, a technique the researchers call EtherHiding, and holds three fallback domains.

The stealer targets passwords and cookies in Chromium and Firefox browsers, wallet extension data, Steam and Roblox sessions, and the clipboard and screen, and it posts a profile of the machine to the operator's server. It also checks for virtual machines and antivirus products.

All of this comes from static analysis of a small sample: six skills from the surge.sh sites and two of the GitHub repositories. The rest of the roughly 4,980 entries are counted from the sites' catalogs and from repository name patterns, not tested one by one.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgoxLAwOz9uTA82bKWkPgRUkHgreuerUrpuzH1K8ghwQ_bcG64vgbmvpazuqTbEEODRwNXS19FB4pYGueh9Jj7K4WrUcKUNGfKfwhpqfHdeE2fsXQzizZ-vx6gOj5qO2sIR2gEWDLbIwhIC0grZqIrU6ADoIoiYYVbVIJ06iwlqDiMrNQErmavlB0u77dw/s1700-nu-rw-lo-l85-e365/skills.png)

The researchers observed no victims and did not see what, if anything, the operator sent as follow-on payloads.

The directory's security audits did not stop any of it, JFrog said. Most of the campaign's skills had no audit results, and some of the "-kit" skills passed all three scanners wired into the listings, run by Gen Agent Trust Hub, Socket, and Snyk.

Snyk failed seven of the ten sampled "-kit" skills, but "a failed audit changed nothing visible," the researchers said.

A passing result is not evidence that a skill is safe, the researchers warned. Audits are generated automatically after a skill is installed for the first time, according to the site's documentation.

The checks have been beaten before: on June 23, a deliberately fake skill passed the scanners wired into the directory in an [earlier scan bypass](https://thehackernews.com/2026/06/fake-ai-agent-skill-passed-security.html) and reportedly reached 26,000 agents.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

The company said it reported the campaign to skills.sh and to surge.sh, the free site host serving most of the skills. The sites were still listed when the analysis went up, and no response from either platform appears in it.

The directory's own terms describe its listings as third-party skills whose safe...