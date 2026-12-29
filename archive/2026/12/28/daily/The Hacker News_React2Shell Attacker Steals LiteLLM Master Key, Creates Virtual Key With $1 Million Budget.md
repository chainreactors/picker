---
title: React2Shell Attacker Steals LiteLLM Master Key, Creates Virtual Key With $1 Million Budget
url: https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html
source: The Hacker News
date: 2026-12-28
fetch_date: 2026-12-29T09:00:06.752484
---

# React2Shell Attacker Steals LiteLLM Master Key, Creates Virtual Key With $1 Million Budget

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

# [React2Shell Attacker Steals LiteLLM Master Key, Creates Virtual Key With $1 Million Budget](https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html)

**Ravie Lakshmanan**Dec 28, 2026AI Security / Cyber Attacks

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhet9U4XF9y-7neLhAkXNmHy_Jc-sHzZZTH95ruVsQ-xeLB6gZyg5Mq1tOWAVkMuJlEBn4WWljxeBTzbwkn_LquWjqqyrArRKapJJFZb5vcPRgyjg_Ct2rPUxfwSVQLIylUY5XKQTtkgg_dPz9fBJc0IHVt8fOqHHYYexvXLPyr_E0ITBJTeqIfSxajpRI_/s1700-nu-rw-lo-l85-e365/llm-keys.jpg)

Cybersecurity researchers have disclosed details of two campaigns that compromise **LiteLLM** deployments via different routes to target artificial intelligence (AI) provider credentials stored in the gateways.

The activity, according to **Lupovis**, involved two different operators and two different entry points, but targeted the same database table at the end of both routes.

"One reached a company's LiteLLM from the inside, through a compromised Next.js application in the same Kubernetes cluster, and walked from the gateway to the secrets manager to the finance database," the threat intelligence firm [said](https://www.lupovis.io/blog/litellm-gateways-ai-provider-keys-two-crews).

"The other went at internet-facing gateways from the outside, pulled the fix commit for an eight-month-old SQL injection, and extracted stored provider credentials one character at a time."

The two methods are listed below -

* Compromising a Turkish company via its Next.js front-end using [React2Shell](https://thehackernews.com/2025/12/react2shell-vulnerability-actively.html) (CVE-2025-55182), and then moving into its Kubernetes cluster to extract the LiteLLM master key from the app's environment and then mint a fraudulent virtual key with a $1,000,000 budget with the goal of extracting data from the LiteLLM\_CredentialsTable using the database password. The activity, spanning 53 numbered payload stages, originated from "172.86.86[.]97."
* Compromising an internet-accessible LiteLLM gateway using a now-patched SQL injection flaw ([CVE-2026-42208](https://thehackernews.com/2026/04/litellm-cve-2026-42208-sql-injection.html)) to extract encrypted AI provider credentials from the LiteLLM\_CredentialsTable table. The blind attack originated from "15.235.119[.]50."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The attacker "moved to the Infisical secrets manager and validated nine live AI provider keys (Anthropic, OpenAI, Gemini, Replicate, ElevenLabs) before going on to Gmail, Drive, App Store Connect, and the finance database," Lupovis CEO Xavier Bellekens told The Hacker News about the attack on the Turkish company. "A later payload tests a second organization's gateway with the prompt 'Reply with exactly: CL\_OK.'"

Lupovis said it also observed an MCP command execution attempt from "39.43.191[.]75" targeting its sensors on December 21, 2026, with an unauthenticated POST "/mcp-rest/test/connection" request with "transport":"stdio" and a Python one-liner calling an oast.online URL.

The request is consistent with [CVE-2026-42271](https://thehackernews.com/2026/06/litellm-flaw-cve-2026-42271-exploited.html) (CVSS score: 8.7), a LiteLLM command injection vulnerability that could allow any authenticated user to run arbitrary commands on the host. The security defect has since come under active exploitation in the wild.

According to data pulled from Shodan on December 21, 2026, there are 7,795 internet-facing hosts with "LiteLLM" in the page title, most of them located in the U.S. (1,891), China (1,118), Germany (597), Singapore (386), Japan (326), and India (301).

"LiteLLM's at-rest encryption held in both cases," Lupovis said. "It did not matter in the first, because the same keys sat in a secrets manager the application could read and in environment variables the application carried. It will not matter in the second if the master key doubles as the salt key and leaks once."

### Hackers Target LiteLLM Proxies

The disclosure coincides with a malicious campaign in which an unknown threat actor has been observed attempting to target AI infrastructure with an aim to steal credentials and compromise cloud accounts.

The activity, [detailed](https://www.security.com/threat-intelligence/mooncrack-ai-gateway-credential-theft) by Broadcom's cybersecurity division, took place between October 10 and 16, 2026. It involved a single IP address ("192.255.229[.]92") sending 267 requests to an internet-facing AI gateway honeypot to target LiteLLM proxy deployments and Model Context Protocol (MCP) tool-calling interfaces.

"An attacker attempted to execute Model Context Protocol (MCP) code injection, SQL injection, and cloud metadata theft targeting LiteLLM proxies, but was ultimately unsuccessful in achieving their objectives," security researcher Priti More said.

In the campaign detected by Broadcom, the attacker is said to have leveraged three different methods to get hold of the credentials -

* A server-side request forgery (SSRF) attack against the Amazon Web Services (AWS) instance metadata service to obtain cloud credentials and potentially access resources in the organization's cloud environment.
* Python code injection through MCP tool endpoints to access environment variables on the gateway, collect API keys and other secrets, capture host information, and exfiltrate the details to an external server.
* SQL injection through the HTTP Authorization header to extract sensitive information from LiteLLM-related database tables like LiteLLM\_CredentialsTable, LiteLLM\_ProxyModelTable, and LiteLLM\_ConfigTable.

The entire activity is prefixed by a reconnaissance phase where exposed AI gateways are identified and the supported AI models are identified.

"The attacker sprayed key management endpoints such as /key/list and /config with default and guessed bearer tokens within a seven-second window," More said. "The attacker queried the ho...