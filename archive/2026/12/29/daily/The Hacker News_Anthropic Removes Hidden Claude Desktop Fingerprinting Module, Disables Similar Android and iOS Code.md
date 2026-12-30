---
title: Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code
url: https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html
source: The Hacker News
date: 2026-12-29
fetch_date: 2026-12-30T08:53:23.057107
---

# Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code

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

# [Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code](https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html)

**Ravie Lakshmanan**Dec 29, 2026Artificial Intelligence / Mobile Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg9nyTdbG-fq6iN5KJYG5VZmL4FCPyFjr8IciYaIbJXtyMvm75GKZdDnmhAh7hpwJCGgQye9VvOEPAQIQniiY8ITckTKISSJrhALWcckerUxpDhWfmYGTCc0PcDA5mWI5yJ9BMSnu3dQH2hM6k61Q02YPti5cJ7j7BCfSFJGWspFBKkDETuPxgUDB2FMBoS/s1700-nu-rw-lo-l85-e365/claude-ai.jpg)

Anthropic on Tuesday said it has removed an "intrusive module" that was quietly slipped into the Claude Desktop app, and that it plans to remove similar code from its Android and iOS apps.

In a statement posted today, the artificial intelligence (AI) company [said](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) it discontinued what it described as a "fraud prevention test" that was run on less than 10% of Free, Pro, Max, and Ultra accounts. Anthropic also said the test was neither run on Team or Enterprise accounts, nor on third-party Claude nor Claude for Government.

"The test did not read your chats, documents, or anything you typed," it said. "Additionally, we are deleting the information collected as part of this test."

The test, Anthropic said, was run between December 15 and 27, 2026, after it detected a spike in account abuse, including "concerted efforts" to create fraudulent accounts in bulk and then resell them to those who have already been banned on the platform or reside in places where the service is not supported.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The intention behind the experiment was to better identify the accounts driving this activity and help keep users' accounts secure. The pieces of data collected as part of the test are listed below -

* Device identifiers (Machine IDs, hardware serial numbers, and public keys from the computer's security chip)
* Hardware information (Processor, memory, graphics card, and disk model)
* System and security settings (Operating system version, disk encryption status, and antivirus status)
* Network settings (Connection type, including flagging whether a VPN or proxy was in use)
* Region settings (Time zone, language, and country)
* Device setup (Whether the machine was accessed remotely or managed by an employer or school)
* Specific tools (Whether certain programs were present, including tools used to disguise a device)

The test code has been removed from the following versions of Claude Desktop -

* Version 20.3155.2 on the "stable" release channel
* Version 20.9373.0 or higher on the "latest" release channel
* Version 19.39161.8 or higher on the "staggered" release channel

Anthropic also said iOS and Android apps included code related to a similar test, which the company has now disabled to stop it from collecting further data. The captured data so far is also being deleted. The undocumented component will be removed from upcoming releases of the apps.

The company's decision to halt the data collection comes after Chinese developer WildVariable01 disclosed the existence of an embedded module named [Umber Finch](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md) in a post on X on December 27. "In offline testing of the Windows version, the module performed 153 system queries and generated a report containing 136 fields," WildVariable01 [said](https://x.com/WildVariable01/status/2137028909870858703).

According to security researcher Patrick Wardle, the sophisticated device fingerprinting component also exists in the macOS version of Claude Desktop, with the payload collecting 37 pieces of data, such as macOS version, CPU model, RAM, system locale, time zone, system uptime in minutes, and whether hardware acceleration is off, among others.

"So, would I classify Umber Finch as spyware in the traditional sense of the word? Based on what I could verify on macOS, I wouldn't," Wardle [said](https://objective-see.org/blog/blog_0x8B.html).

"If I were trying to ferret out account farms and the same public key kept showing up in reports from, say, a hundred different Claude accounts, I'd certainly take a closer look. So yes, Anthropic's explanation strikes me as quite plausible."

The [discovery](https://www.reddit.com/r/singularity/comments/1yw8c4o/update_on_the_intrusive_claude_desktop_scanner/) has [triggered](https://www.reddit.com/r/ClaudeAI/comments/1yvfv1d/umber_finch_claude_desktop_literally_installs/) [backlash](https://www.reddit.com/r/Anthropic/comments/1yvlxz7/anthropic_engineer_confirms_putting_a_trojan_in/) from [users](https://www.reddit.com/r/Anthropic/comments/1yw3a42/it_wasnt_just_your_pc_anthropic_confirms_claudes/) who have objected to the lack of transparency and described the module as "[literal spyware](https://www.reddit.com/r/claude/comments/1yvhthd/anthropic_and_the_spyware_situation_that_surfaced/)," while also raising concerns that the data collection may have violated data privacy laws, specifically those in the European Union.

Computer science researcher and applied cryptographer Nadim Kobeissi has called out the AI upstart for attempting to "gaslight about the [malware's actual capabilities](https://symbolic.software/blog/2026-12-29-umber-finch/) and minimize accountability for Anthropic," adding there is nothing that's stopping Anthropic from pulling the same thing again in the future after [updating its privacy policy](https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool).

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-support-gif1)

"Presumably whatever infrastructure allowed you to selectively deploy this experiment across your customer base could be repurposed to send the affected customers an email," Kobeissi [wrote](ht...