---
title: Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft
url: https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html
source: The Hacker News
date: 2026-12-18
fetch_date: 2026-12-19T07:12:55.603454
---

# Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft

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

# [Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft](https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html)

**Swati Khandelwal**Dec 18, 2026AI Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEidM1EXEroggAfv5qoMRqakyPzZAs6SxlWH9R90GIgFJ76QtEuDE_d0N96THDM7BLcrSyidjVPPPLiRNY2BQXStmzeoKrbQD1gh71tNihQRCXDhtqfRDNVAVCllcTRoZwxO33IR1TDr42PbAsgjoY6mQF8fHZAgWTMxAbgOINNW-Z-Je6o8nyV0UeWHMLw/s1700-nu-rw-lo-l85-e365/litellm.jpg)

Flaws in the **LiteLLM** proxy could let a caller with any valid key take full administrative control of the gateway and read the secrets it holds, including AI provider keys and its master key, the project's maintainers disclosed today in five security advisories.

LiteLLM is an open-source AI gateway that sits between a company's applications and its AI model providers, holding the keys for those providers and issuing its own limited keys, called virtual keys, to callers.

Two of the advisories are rated critical, at 9.9 and 9.8 out of 10. Releases 1.108.33, 1.112.9, 1.113.7 and 1.114.1 fix the full set.

One of the two critical paths needed no key at all on older versions of the proxy. The maintainers closed that route in releases 1.108.21 and 1.111.1, separately and earlier than the rest of the fixes.

The 9.9-rated flaw is the most direct route. A caller with any virtual key, even one limited to a single model, could point a provider request at an address of their choosing and receive the provider API key configured for the model, according to the [credential-exposure advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv).

The same caller could direct that request to internal hosts that only the proxy can reach and could read the proxy's environment variables, including the master key, the database URL, and cloud credentials. "With the master key the caller has full admin access to the proxy," the advisory says.

The proxy read each request body twice, once at authentication to apply the key's checks and once in the route handler. For a form Content-Type header written in mixed case, authentication saw an empty body while the handler read the same body as JSON, so the checks that reject fields a caller may not set ran against nothing. Only routes that read the body again in the handler were affected.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The second route to full control runs through the proxy's spend logs. On a proxy with a database and its default logging, some request fields were written into those logs without type checks, the 8.8-rated [escalation advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg) says.

A crafted value in one of those fields could change the database query the proxy ran, letting a caller with any valid key create a proxy\_admin user and a key for it.

From there, the new administrator could add a custom\_code guardrail whose code escaped its sandbox and ran commands as the proxy process. That exposes the master key, salt key, database URL, and provider credentials in the process environment. "The access stays within the LiteLLM container," the maintainers said.

"This advisory is not a separate vulnerability," the project said in the [unauthenticated-route advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534), which covers how to reach the same injection step from a request that failed authentication.

The other two advisories are rated high. A request rejected at authentication could carry a guardrail cost of the caller's choosing in its body, and the proxy recorded that amount as spend even though the request failed, the 8.2-rated [spend-forgery advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-9wxp-g93x-vmcv) says.

Where a proxy-wide budget is set with litellm\_settings.max\_budget, the forged spend can exceed it, and the proxy then rejects model requests from every key, including the master key, until the budget period resets or an admin corrects the records. The caller can repeat this after each reset. Proxies without a database are not affected, and without that budget setting, the harm is wrong spend records.

The 7.5-rated flaw concerns Model Context Protocol (MCP) servers, which connect outside tools to the models the proxy serves. Where such a server uses OAuth and leaves its endpoints to discovery, the proxy took the token and registration endpoints from the server's own discovery document without checking where they pointed, including on routes that need no LiteLLM key, according to the [MCP advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x).

An attacker needs an OAuth MCP server on the proxy that relies on discovery and that they run or have compromised. With that in place, any caller who can reach the proxy could have it send requests to internal services or to its cloud metadata address and read the responses, which may include cloud credentials for the proxy's instance role. Proxies with no such server are not affected.

### Affected Versions and Fixes

A separate proxy advisory published earlier this week already listed 1.114.0 as a fixed version, and that release is itself inside the new affected range. A proxy that upgraded to 1.114.0 this week still needs 1.114.1. The full list of recent advisories is on the project's [advisory index](https://github.com/BerriAI/litellm/security/advisories).

The earlier releases 1.108.21 and 1.111.1 closed only the no-key route. A proxy on either of them is still affected by the other four advisories.

Four of the advisories say the issues were under a two-week embargo, with the fix available only in images from the project's private registry during that time.

Deployments on v1.108.23-lts-enterprise.1, v1.112.1-enterprise.1 or a later private image already have it. Those image...