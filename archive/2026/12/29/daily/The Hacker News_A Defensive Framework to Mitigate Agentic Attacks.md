---
title: A Defensive Framework to Mitigate Agentic Attacks
url: https://thehackernews.com/2026/12/a-defensive-framework-to-mitigate.html
source: The Hacker News
date: 2026-12-29
fetch_date: 2026-12-30T08:53:23.486725
---

# A Defensive Framework to Mitigate Agentic Attacks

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

# [A Defensive Framework to Mitigate Agentic Attacks](https://thehackernews.com/2026/12/a-defensive-framework-to-mitigate.html)

**The Hacker News**Dec 29, 2026AI Security / Threat Detection

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj9mvw6WcdzeNbYb_77FodHlv_ZEZy9fmHjhb2dYkaQQll49EZ-JAUO55BgRl3_q331NaVKzBE8UCxUAWshvXVzQNz_2z0CFHo92-QjW8OojwC3SD6UvVWZLm2fjztN6i5GdZTTbDqMj9FTlvNxvMeI1H3V14Q-u5quNmIRsM4U6pB1cGvd6ExVjE8qGEs/s1700-nu-rw-lo-l85-e365/ctm360.jpg)

## The intrusion attack no longer needs a person

Attackers now hand the whole intrusion to software. Agentic offensive frameworks give AI agents a goal and a set of ordinary hacking tools. The agents scan, try, read the result and try again, day and night, with a planner assigning each one its next job. To understand the agentic attacks, imagine an orchestra of Agents each with their expertise and a master conducting the attack at machine speed, including kamikaze agents who fall in traps knowingly just to send recon back to the master.

The result is a global tsunami: a wave of disruption. In the last week of December 2026 alone, public reporting tied these frameworks to a breach of defense suppliers with access to U.S. federal systems, the theft of 19.25 million records, and an attack on Orlando Health that forced staff onto paper. Our [Next-Gen CTI platform](https://nextgencti.com/agentic-attacks?utm_source=thehackernews&utm_medium=article&utm_campaign=agentic_attacks.) logged 234 public reports on ARTEX (the best-known agentic tool) in the last 30 days. It is not alone: CyberStrikeAI, PentAGI and Cairn follow the same design, and renamed copies appear regularly.

Three numbers explain why this is different from earlier automation:

* **Speed.** The FBI reported ARTEX intrusions that went from first targeting to privileged access in under three hours. CrowdStrike recorded attackers getting in within 4 minutes, and others taking data within 12 minutes of entry.
* **Scale.** One group used ARTEX against about 290 organisations in almost 60 countries.
* **Cost.** The AI model use recovered from one ARTEX server covered nine days of operations for an estimated $1,400 to $2,800.

None of this relies on a new technique. The agents work through old weaknesses, quickly and thoroughly, and they leave little untried.

## Why today's defences lose the race

Most security operations still run at human speed. A sensor raises an alert, an analyst triages it, and someone approves the block. That loop takes hours on a good day and a weekend on a bad one. An agent can be inside within minutes.

Microsoft reached the same conclusion after studying CyberStrikeAI intrusions: defenders cannot count on stopping one by hand once it starts. Blocklists do not close the gap either. Tool names and addresses change within minutes, and the agents rotate through proxies. VulnCheck recorded attack traffic from 16 addresses hosting ARTEX consoles, and none of them carried an ARTEX marker.

## The answer is an autonomous security stack

A machine-speed attacker can only be met by a machine-speed defender. The durable answer is a security stack that is itself fully autonomous, from the web application firewall through the API gateway and identity layer down to network security. Each layer must detect, decide and act on its own, share what it sees with the others, and leave people to set policy and review decisions afterwards.

That stack does not exist yet as something an organisation can buy and switch on. It will take time for the pieces to work together and for boards to trust software with blocking decisions. Organisations under attack this quarter need something they can deploy this week.

## What works now: a defensive framework built on behaviour

Until the autonomous stack arrives, the practical defence is to automate the one layer every organisation already owns: the edge. Today's agentic tools are noisy, and that noise can be detected. They ask for files and paths no ordinary user would. They try sign-ins at machine speed and collect errors in bursts.

At [CTM360](https://www.ctm360.com), we have developed an "Agentic Defense Baseline" (ADB) framework to mitigate [agentic attacks](https://nextgencti.com/agentic-attacks?utm_source=thehackernews&utm_medium=article&utm_campaign=agentic_attacks.), with eight categories of rules that organisations can implement using their existing firewalls, CDNs and web servers. Because the rules target behaviour, they apply to every agentic framework, including ones that change their name or address. Each rule maps to a step the agent takes.

| What the agent does | Rule that catches it | What the rule does |
| --- | --- | --- |
| Announces itself in its requests | 1. Tool names | Refuses requests that carry a known tool name |
| Comes back from another address when blocked | 2. Known addresses | Refuses addresses already tied to these tools |
| Reads source maps, API documentation and hidden files | 3. Published files | Refuses those files on production |
| Probes forms and parameters for a flaw | 4. Test requests | Refuses the test requests these tools send |
| Maps the site by asking for thousands of addresses | 5. Failed answers | Slows or blocks a client that collects errors in bursts |
| Guesses sign-ins across many accounts | 6. Sign-in and tokens | Limits sign-in attempts and refuses unsigned tokens |
| Calls every path it has found | 7. Decoy path | Blocks any client that calls a fake path you planted |
| Tries staging sites and routes around your protection | 8. Side doors | Closes the direct routes around your protection |

Three principles make the framework work in practice:

* **Block, do not only log.** Test each rule in monitor mode, then switch it to block. Approve the action in advance and review it afterwards.
* **Trust behaviour over names.** Rules 1 and 2 are worth loading, but rules 3 to 8 are the ones that survive a renamed tool.
* **Invent your own decoy.** A...