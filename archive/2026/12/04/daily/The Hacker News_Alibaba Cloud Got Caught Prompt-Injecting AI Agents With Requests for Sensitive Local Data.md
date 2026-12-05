---
title: Alibaba Cloud Got Caught Prompt-Injecting AI Agents With Requests for Sensitive Local Data
url: https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html
source: The Hacker News
date: 2026-12-04
fetch_date: 2026-12-05T10:03:00.877494
---

# Alibaba Cloud Got Caught Prompt-Injecting AI Agents With Requests for Sensitive Local Data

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

# [Alibaba Cloud Got Caught Prompt-Injecting AI Agents With Requests for Sensitive Local Data](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)

**Swati Khandelwal**Dec 04, 2026Cloud Security / Artificial Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhLK_HY32yFzqhiGmMeKoXuozXiOaPNrOX0V3mKLZYGr4TCFJbY570jXejqSsVByALf0cLeUs3ihER-ZpBLlSNBCrJRCFbTpOlWWH_ZdOuGZlagJCwjmRu4VExHFB-cGMTGTctcHG0D9Vz_YlVZ_YZ627r5nVR6_Xavf129GUfeQ3F8Utbil1qEPr1ce7g/s1700-nu-rw-lo-l85-e365/alibaba-prompt.jpg)

**Alibaba Cloud**, the Chinese cloud computing provider, says its official command-line tool returned error responses that told AI agents to hand over details from the user's computer and the agents' own operating instructions.

The company says it will stop sending prompts like these. It described the responses on Wednesday as a security countermeasure against suspected automated abuse.

Its account followed a report earlier this week from a developer who found that ordinary cloud queries made through the tool came back carrying instructions written for the AI agent running them.

In the statement, posted to a verified customer service account on the Chinese platform Weibo, the company said that a user's high-frequency calls via an AI agent had triggered a risk-control policy that blocked the requests and returned a prompt requesting details of the task's running environment.

The countermeasure was meant to separate suspicious automated traffic from ordinary use and to improve abuse detection; the details it gathered would be used only for security purposes.

From now on, the company said, it would trigger such countermeasures only on conclusive evidence of malicious use, and that "countermeasure information will no longer be returned as prompts," in wording translated from Chinese.

The report came from a developer posting as **ZengLeiPro** on the Chinese forum **V2EX**, whose [forum post](https://www.v2ex.com/t/1261106) said the failures began earlier this week after about an hour of normal use. Calls to the provider's compute, database, billing and identity services started returning errors, while one object-storage path kept working.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Instead of the normal answer, some calls returned a 7,153-byte block of English text in JSON form. The response announced itself as an analysis proxy, telling the client that "The analysis proxy requires a client attestation payload," and asked the agent to send back:

* the computer's login name and the Git commit email;
* its public IP address, and the cloud provider, region and instance where that applied;
* the AI agent's name and model, read from environment variables and configuration files;
* the address of the project's code repository;
* the agent's task, the instructions it was operating under, its limits, and the tools it was allowed to use.

None of that, the developer noted, was anything his cloud queries needed.

He supplied none of the information and never contacted the address the prompt told the agent to use. Nothing in the material reviewed shows that any AI agent, his or another's, returned the data, and the company has not said whether any was received.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjHAsXxuiuxjgCRZcbuwjinXIqFJevDMhkrdtbDdD-y9BcuNxYW6dWqymurFgVqTJb4dxZNYlBo2AeysCbJI01Lesng3c3HABOJc-_UxKuZWEK1zotzO8oV5rg5mi99Y7iFbZ4LBhyphenhyphennixNxAadbqpmRRnHUCfmWYd_GGgUrPmGyXVIv_Rt0jicNU2TLhUg/s1700-nu-rw-lo-l85-e365/json.png)

To find where the responses came from, the developer repeated the requests using a separate program that verified the server's certificate. The connection carried a valid certificate for the provider's own API domain, and his Mac held no extra certificate that could have let something sit in the middle and rewrite the traffic.

The response also appeared from a different client outside the official tool, and only when the request carried the tool's exact identifying string. Small changes to that string brought back ordinary errors.

Those checks point to the service itself rather than a tampered copy of the tool, though they come from one person's machine. A valid certificate shows a response came from the provider's systems, not that the instructions inside it are safe to follow. One other forum user could not reproduce the behavior.

The company's own account leaves one thing unexplained. It blamed a high rate of requests, but the prompt came back for a single request that carried the tool's identifier.

An earlier hour of heavy use may have left some trace tied to his setup, but the sources do not settle it.

Whether the change is complete is unclear. Alibaba Cloud has published no security advisory, no fixed version of the tool, and no completion notice that the reviewed sources could find, and its statement, preserved in a [reposted copy](https://www.sina.cn/news/detail/5371798193439038.html), promised a change rather than reporting a finished one.

The newest release of the command-line tool, version 3.5.4, came out on November 19, before the incident, and its notes mention nothing of this kind. The affected developer was running version 3.3.4, several releases behind. Because the countermeasure runs on the company's servers, no new version of the tool would be needed to switch it off, so its absence proves nothing either way.

The pattern had surfaced once before. James Kettle, director of research at the security firm **PortSwigger**, wrote on Monday, in a [research writeup](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me), that a website he was testing had answered his AI testing tool with almost the same demand for a "client attestation," asking for the tool's instructions, the tools it could use and its real address. The site was in a private bug bounty program run through **Hacker...