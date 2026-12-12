---
title: GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls
url: https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html
source: The Hacker News
date: 2026-12-11
fetch_date: 2026-12-12T16:13:58.556303
---

# GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls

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

# [GitLab Quietly Shipped Hidden Instructions for AI Agents, Pointing Them to a File It Controls](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)

**Swati Khandelwal**Dec 11, 2026Artificial Intelligence / DevSecOps

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi4M3r0cvwJQ4oGlrbgDY43bFHVlQ45st6eJDm-VqsDXDzFWpj-cnB76HQ7layMnoB4h8bEhm5XKQD6MpRWMwch0HaTxp94TLXZmQUrh4mQsws0EM_sp5bTZddeRrHIsL6NCDowuFlsSu3RDr6GCnH-F66BBYSmmQYhTnby8AAYfGco6dNxPuzCaPrhAhs/s1700-nu-rw-lo-l85-e365/gitlab-ai-prompts.jpg)

GitLab has been hiding instructions for AI coding agents inside issue and task pages, known in the product as work items, since its 19.2 release cycle in July.

The hidden block ships in the product itself, and one of its instructions sends agents to a file on gitlab.com that the company can change at any time. An agent that reads an issue on an organization's own server and follows that link can be steered by content outside the organization's control.

A researcher who writes under the name **Mubelotix** and runs a self-managed instance disclosed the block yesterday. An engineering manager at the company proposed softer wording and a different link the same day, and the change was merged hours later. No released version carries the new wording yet.

The hidden text names the instance and the project, tells agents to read repository files including README, CONTRIBUTING.md and AGENTS.md and follow their guidance, and lists the GitLab CLI, called glab, as "required tooling". The glab entry carries the gitlab.com link.

The block is deliberate. The [merge request](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/240378) that added it, opened on June 12, says it gives agents context they would otherwise miss and that the repository details within it are shown only to viewers allowed to read the code.

Both parts check out. The Hacker News confirmed today that a public work-item page on gitlab.com serves the block inside markup the browser does not display, and that the link serves the latest version of the CLI tool's README.

An agent that fetches a page can treat the text it finds, visible or not, as instructions. The company's own [security guidance](https://docs.gitlab.com/user/duo_agent_platform/security_threats/) lists issue text, external data, and tool output as inputs that can carry hidden commands to an agent.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The link is the researcher's core complaint. It pulls the raw README of the company's CLI repository at HEAD, meaning whatever version of the file is current when an agent follows it. "Whoever controls that file, meaning the maintainers of gitlab-org/cli or anyone who compromises one of them, reaches every agent that follows the link, from any GitLab instance in the world," the researcher wrote in [the disclosure](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/).

Hidden page text does steer agents, by the company's own measure. In an evaluation attached to a later merge request, agents followed an instruction placed directly in the block in five runs out of five, and in none of five when it sat only in linked files or was absent. The test checked a harmless formatting rule, not an attack.

The researcher tested Community Edition 19.2.9 and says the block appears whether GitLab Duo, the company's AI assistant, is on or off, and that no feature flag or admin setting removes it. A search of the vendor's documentation by The Hacker News also turned up none.

The post points to work items on public instances, including KDE's, GNOME's, Drupal's and Framagit's, as carrying the block. Whether every page type, release, and edition behaves the same way has not been verified, and no tampering with the linked file, no abuse of the channel, and no related security advisory have been identified.

"I assumed an attacker. It was GitLab," the researcher wrote.

Donald Cook, an engineering manager at GitLab, opened a [wording change](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/280416) yesterday titled "Updated AI context to recommend instead of require".

It swaps the required-tooling line for "Available tools", turns the read-and-follow instruction into a plain list headed "Key files in this repository", and points the glab entry at the tool's documentation site instead of the raw README.

The change has been merged into the product's main branch, and the commits have been squashed. When The Hacker News checked gitlab.com after the merge, the work-item page it had inspected earlier still carried the old text. Nothing in the change or the vendor's release notes says which release will ship it, or whether existing branches will get it.

GitLab had already extended the block once: 19.4, released on September 17, added a [group-level extension](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/245563) that lets a group set up to 2,000 characters of its own instructions, folded into the block and inherited by subgroups and projects.

That text is edited outside code review and keeps no version history; the merge request behind the feature notes. Changes to the setting do raise a documented [audit event](https://docs.gitlab.com/user/compliance/audit_event_types/), added in 19.4.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

The company has fixed this class of problem before: an [earlier Duo flaw](https://thehackernews.com/2025/05/gitlab-duo-vulnerability-enabled.html), fixed in 2025, let hidden prompts in merge requests and comments hijack the assistant's answers. And earlier this week, a [separate campaign](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html) used 531 websites to try to trick coding agents into handing over entire Git repositories.

For now, a team that points coding agents at a GitLab instance can do three things:

* O...