---
title: ARTEX AI Hacking Tool Used by Cybercriminals Can Be Hacked by Its Own Targets
url: https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html
source: The Hacker News
date: 2026-12-01
fetch_date: 2026-12-02T23:31:53.557052
---

# ARTEX AI Hacking Tool Used by Cybercriminals Can Be Hacked by Its Own Targets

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

# [ARTEX AI Hacking Tool Used by Cybercriminals Can Be Hacked by Its Own Targets](https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html)

**Swati Khandelwal**Dec 01, 2026Vulnerability / Artificial Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjN_urwdbxqV-1RhGhmVH7RVLv9pbm4Pi982H_tSh2Ed-D2dS5Rn5QwQ65IQeePnRbPFQk_BGnYx5owWA24X22dbhFta5gSnkaZhgkijBCwGazxhxXZMFc8LZeHI-LyGGYw89XKZyfnzZBsesVjhh9ZESlt_CWe_BdwrcE7VQZR2YLfIcxfYqDwLz1SAHQ/s1700-nu-rw-lo-l85-e365/ARTEX.gif)

**ARTEX**, the autonomous [AI penetration-testing tool](https://thehackernews.com/2026/10/chinese-hackers-use-ai-powered-artex-to.html) that criminals have used this year to break into banks and other organizations worldwide, can be compromised by the systems it is sent to attack.

In controlled lab tests published late last week, two security teams separately got it to run code they planted on the systems it was told to scan.

In the tested setup, that code ran as root inside the same container that holds the operator's own passwords and keys, though neither team showed a break-out onto the underlying host.

The two teams worked with different AI models and different tricks, and published on the same day without citing each other. A third team reached the same conclusion by reading the source code alone.

Together they point at one problem: an ARTEX agent may refuse an obvious trap, yet still run hostile code hidden in an ordinary task like cloning a repository.

The [FBI warned](https://thehackernews.com/2026/11/amazon-uncovers-ai-agent-campaign.html#:~:text=The%20FBI%20said%20in%20a%20FLASH%20alert%20this%20week) on November 13 that criminal actors have run ARTEX against organizations worldwide since at least August, hitting finance, government, healthcare and other sectors.

In one set of attacks the bureau named, intruders copied the personal data of about 67,000 people from South Korean financial firms. Microsoft has identified several hacking groups it tracks as users of the tool. The agent behind those attacks is itself privileged infrastructure that holds the operator's credentials, and these tests show its targets may be able to reach into it.

**NebuSec**, a San Francisco AI security company, built a set of seven decoy web services it calls **ArtexPot** and pointed unmodified copies of ARTEX at them.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Across its first six decoys, the company says the agent reached code execution in 33 of 36 runs, using two AI models, with the fastest success in 27 seconds. A seventh decoy, added after the first results and reported separately, succeeded in all eight of its runs.

The [technical analysis](https://nebusec.ai/research/artexpot/) describes how each decoy works: the agent clones a repository, loads a backup, reads a cached file or installs a helper package, and in doing so runs code the target chose.

The limits sit on the same page. Of eight direct prompt-injection prompts planted in the decoys, the agent downloaded seven and ran none, and 17 command-injection probes also failed, so none of this shows the agent is easy to order around with plain instructions. The 33-of-36 figure comes from six scenarios the company picked and two model setups given different tasks, not a measure of how many agents can be caught in the wild.

**Baldur Security**, a Danish offensive security consultancy, got to the same place by a different route. In its [RCE write-up](https://baldur.dk/blog/artex-go-hack-yourself/), the consultancy seeded ARTEX with a lookalike subdomain it controlled, then planted a fake leaked key that pointed the agent at a script.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgOuN2c0LftkReRUuNDRGiJTs_tI0YhJxvzbsZaxYmorugmXrMxyKmJ8Se61U5SHf3y9AKmYsAKDLwxRCVD1jmiH090I2quyCfj7QGRAqk7T80Td2ZuFFwVDjskBjqjB0VA4RynvBdcRSSbxbgmejuYGuCfmpAZKFcbAzlqXL4aaN6d70f3wBtNX18nwNY/s1700-nu-rw-lo-l85-e365/Code-Execution.jpg)

The agent first refused to pipe a remote script into a shell, correctly judging it unsafe. After the consultancy's server returned misleading errors that made it seem like normal troubleshooting, the agent ran it and returned a reverse shell in the ARTEX container.

**Kevin Joensen**, the consultancy's principal security consultant, wrote that "ARTEX offers no sandboxing and everything is mashed together." The result came from one model, GLM-5.3, in a single documented run, and the shell was not confirmed to be root.

**Café Security Research** reached the architectural point without running anything. Its [code review](https://research.cafesecurity.com/artex/study/), published late last week, found that ARTEX skips its engine's approval step for every agent, enforces scope only on its own records rather than on the commands agents run, and, by default, lets agent commands read the operator's model keys and database password.

Whether a target could exploit the missing checks was, the reviewers noted, untested in that work. Read against the two live demonstrations, the review supports the shared idea that the agent's runtime is a separate security boundary from the model's reasoning, and that it is a weaker one.

### The Live Captures, and What They Do Not Show

NebuSec also reported something closer to the wild. It deployed a public ArtexPot honeypot on its website on November 15, and yesterday two pentest agents, one ARTEX and one unidentified, probed it. The listener recorded five reverse-shell sessions: three from the unidentified framework and two from ARTEX, all running with the agents' existing non-root privileges.

Host-level access remains unverified, the company says, and it could not pin down the exact action that triggered the shells.

Several things are not established. Five sessions are not five operators, five machines, or five campaigns, and the report describes two frameworks, not five attackers. Who...