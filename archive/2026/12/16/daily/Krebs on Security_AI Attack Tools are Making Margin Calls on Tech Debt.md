---
title: AI Attack Tools are Making Margin Calls on Tech Debt
url: https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/
source: Krebs on Security
date: 2026-12-16
fetch_date: 2026-12-17T07:59:35.360704
---

# AI Attack Tools are Making Margin Calls on Tech Debt

Advertisement

[![](/b-spycloud/1.png)](https://spycloud.com/check-your-exposure/?utm_medium=paid-ads&utm_source=third-party&utm_term=banner&utm_campaign=ads-cye-krebs-2026&cid=701UM00000o23RgYAI)

Advertisement

[![](/b-spycloud/6.png)](https://spycloud.com/check-your-exposure/?utm_medium=paid-ads&utm_source=third-party&utm_term=banner&utm_campaign=ads-cye-krebs-2026&cid=701UM00000o23RgYAI)

[![Krebs on Security](https://krebsonsecurity.com/wp-content/uploads/2021/03/kos-27-03-2021.jpg)](https://krebsonsecurity.com/ "Krebs on Security")

[Skip to content](#content "Skip to content")

* [Home](https://krebsonsecurity.com/)
* [About the Author](https://krebsonsecurity.com/about/)
* [Advertising/Speaking](https://krebsonsecurity.com/cpm/)

# AI Attack Tools are Making Margin Calls on Tech Debt

December 15, 2026

[20 Comments](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/#comments)

The recent proliferation of easy to use AI-based cyberattack platforms has unleashed a torrent of data breaches and tech outages across corporate America and the U.S. government in recent weeks. Security experts warn these attack platforms help to streamline and speed up intrusions, and that cybercriminals are finding rampant success with them not by exploiting novel “zero-day” vulnerabilities but by rapidly pinpointing where organizations have buried their infosec skeletons.

The FBI recently joined many security firms in [warning](https://www.ic3.gov/PSA/2026/PSA261205) about a spike in automated attacks from **ARTEX**, an AI-based autonomous penetration testing tool first released on GitHub in July 2026. ARTEX’s developer pulled the code offline in October after media reports identified its use in a growing number of cyber intrusions, but by that time the code had already been incorporated or “forked” into several dozen open-source copycat variants, with names like **CyberStrikeAI** and **Cairn**.

Experts say ARTEX and its ilk work by rapidly finding and chaining together multiple low-level misconfigurations, vulnerabilities, and exposed credentials to gain administrative control over a target. Using these platforms requires little to no technical sophistication, apart from connecting them to accounts at large language model (LLM) providers — particularly China-based LLMs that have fewer (or at least more pliable) guardrails restricting what users can do on their platforms.

Using natural language instructions, attackers can simply tell ARTEX what to attack or what they’re after, and the platform will spin up multiple AI “agents” that try to achieve that goal by aggressively probing the target and any of its suppliers and partners for known security weaknesses and exposed secrets. This rather “noisy” activity can include exploiting unpatched systems, brute-force “password spraying” attacks to break into online accounts, and poring over all public code commits made by employees at the targeted app, website or network in the hunt for leaked API keys.

According to the FBI, ARTEX excels at “identifying and exploiting peripheral systems receiving less security attention than flagship applications, including partner and supplier portals, mobile backends, employee applications, sales-support systems, legacy services, third party integrations, and applications created across different business units.”

There is a phrase in the lexicon of information security called “tech debt” that aptly describes why these autonomous attack platforms are having so much success right now. Put simply, tech debt is the accumulation and continued use of outdated IT infrastructure that is unpalatably expensive and/or inconvenient to replace. It describes a pattern of “security by obscurity” that involves hiding and limiting access to all of the IT stuff that’s woefully insecure, often while repeatedly kicking the can down the road on a variety of important security initiatives.

Tech debt often flows from a failure to revisit critical security assumptions made eons ago in Internet time, such as the amount of resources an attacker would likely need to exploit security gaps, or the likelihood of certain types of cyberattacks. But as the FBI explained in its warning, tools like ARTEX provide robust automation for the time-consuming phases of attacks — vulnerability enumeration and exploitation — meaning that even small shoestring-budget threat groups can now run concurrent intrusion campaigns at a scale previously unavailable to them.

**Patrick Gray**, co-host of the **Risky Business** podcast, put it succinctly in [a recent show](https://risky.biz/RB859/) that examined a spate of ARTEX-fueled breaches, noting that tons of organizations are still laboring under the delusion that it would take an entire army of attackers, nation-state level resources, and incredible persistence to break their security.

“I think there’s a lot of chickens coming home to roost,” Gray said. “I think for too long people really have relied on the fact that there aren’t enough man hours in the underground to go and exploit everything, and AI changes that.”

Many of these attack frameworks lack basic authentication features and are wide open to anyone who wishes to abuse them. Security firms report that they are increasingly finding wildly different types of threat actors conducting attack campaigns at the same time from the same hosts, which can muddy the waters and make correctly attributing cyberattacks more challenging.

“There are overlaps right now between the tools, the models, and the actors,” said **Chris Krebs**, former director of the Cybersecurity and Infrastructure Security Agency (CISA), in an interview with KrebsOnSecurty [no relation].

“A Chinese criminal group might be using the exact same operational setup as an MSS actor [China’s Ministry of State Security], so that their workflow and everything about it are going to be substantially the same as a state actor,” Krebs said. “There are a lot of people doing these attacks that don’t have the operational security you’d typically associate with a successful cybercrime group. So they’re leaving things wide open, making notes sitting on an unsecured server, and you can see everything.”

In late October, KrebsOnSecurity spoke with **Snorre Fagerland**, founding researcher with the security firm **NorForge**, as he pointed out several web-based panels for the Cairn exploitation framework that were openly accessible (Fagerland’s research was [first covered](https://www.reuters.com/legal/government/how-one-hacker-used-ai-agents-few-thousand-dollars-break-into-scores-sites-2026-10-19/) by Reuters). The homepage of each attack tool featured multiple projects or prior tasks set by users of the platform, and each of these could be viewed to see the various steps and logic that the platform’s AI agents followed to accomplish the requested task or “goal.”

[![](https://krebsonsecurity.com/wp-content/uploads/2026/12/Cairn-tasks.png)](https://krebsonsecurity.com/wp-content/uploads/2026/12/Cairn-tasks.png)

The landing page of a Cairn attack framework in late October, showing multiple different cybercrime tasks. Click to enlarge.

“These tasks trigger multiple workers to solve problems like, ‘How can I compromise this webpage?,’ and they would all then try to solve that in different ways and post their findings to an internal blackboard of sorts that they’d use to keep each other up to date,” Fagerland said, describing an attack panel powered by Cairn.

We can see this information sharing process in action in the screenshot below, with the blue rectangles representing “facts” about the target that the platform’s agents were able to uncover in their quest to reach their goal — which in this case was to steal payment card data from a financial services company based in Singapore.

[![](https://krebsonsecurity.com/wp-content/uploads/2026/12/cairn-cc-task.png)](https://krebsonsecurity.com/wp-content/uploads/2026/12/cairn-cc-task.png...