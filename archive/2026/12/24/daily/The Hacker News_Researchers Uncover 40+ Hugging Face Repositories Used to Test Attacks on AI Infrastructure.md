---
title: Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks on AI Infrastructure
url: https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html
source: The Hacker News
date: 2026-12-24
fetch_date: 2026-12-25T08:19:15.957569
---

# Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks on AI Infrastructure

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

# [Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks on AI Infrastructure](https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html)

**Ravie Lakshmanan**Dec 24, 2026Cloud Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgf3vssbBX93M_FaTd-YThGeLxMkWKkykTg22m0Km31x26Sa13DPsc9kFyfjnJCyUXXUHyg5ifloutC3BeHZLe0wzezxh_vA48Mgg4mfaYgy_VOK_0IM_ses76_wc2fCnZ816z3n4Z_Emw_K09wIRoPtZFnqxwcgEQOfbXY0kjnzX0JxloX9j9cDjIZCetW/s1700-nu-rw-lo-l85-e365/hug-ai.jpg)

Cybersecurity researchers have disclosed details of a coordinated campaign that's abusing Hugging Face repositories to devise various ways to target artificial intelligence (AI) model infrastructure.

According to [JFrog](https://research.jfrog.com/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/), the campaign involves more than 40 systematically named repositories featuring malicious pickle payloads, crafted model files, malformed SafeTensors objects, and probes for server-side request forgery (SSRF) and injection vulnerabilities.

"The campaign appears designed to target the backend infrastructure responsible for downloading and processing Hugging Face-hosted LoRA [Low-Rank Adaptation] models, with several indicators pointing to fal.ai as the intended target," security researcher Ofri Ouzan said.

"Rather than relying on a single exploitation technique, the operator published a collection of purpose-built repositories to investigate different potential weaknesses in the model ingestion pipeline, including unsafe deserialization, internal service exposure, metadata access, and file validation."

The discovered repositories span two accounts, "reyaelora7976" and "introvoyz041," with the latter having an established publishing history that stretches back to July 30, 2023. The other account was newly created and registered on December 20, 2026.

Evidence indicates the second account was specifically created to host the campaign's testing infrastructure. The account has also been found to host a Hugging Face Space named "brandkit-site" that contains browser-based reconnaissance scripts targeting internal services and cloud metadata endpoints for AWS and Google Cloud.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Both the identified accounts have been observed publishing new repositories containing artifacts directly tied to the campaign on December 20, 2026.

"The involvement of this established account is particularly interesting," JFrog said. "Rather than operating exclusively through a newly created identity, the campaign-related activity also appeared alongside years of apparently unrelated ML publishing."

The indicators that connect the two accounts include the webhook.site collector, identical model card templates, similar publishing timestamps, and matching campaign identifiers (e.g., "probe44896") in two of the repositories: "introvoyz041/fal-lora-44896-probe1" and "reyaelora7976/fal-lora-44896-p3."

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjOqogT1V3_e8gVSSST0T7FmNGgdBmmznfJiATKJsGUu5LL_gG_DdbeFVbbuLsQsm8oh4PLLXUlwA7TU10M-0wcze5pdBSzdL4A6jDLv3rQ24r-eNlRaEVur9JPB2OikyhyphenhyphenacTRD0SBy1s6k5VnVbbPFLuvOfGMO2r_71SxxOJpt1OeZE2Ayx9CB07rHLpf/s1700-nu-rw-lo-l85-e365/webhook.jpg)

The cybersecurity company said it found six different types of attack payloads in the identified repositories -

* Malicious pickle files designed to collect environment and cloud metadata reconnaissance information and transmit it to the webhook.site endpoint.
* SSRF probes capable of targeting AWS cloud metadata, Google Cloud metadata, internal localhost services on ports 3000, 6379, 8500, 9090, 4646, and 8188, Redis, Consul, Prometheus, Nomad, and ComfyUI.
* Malformed SafeTensors files designed to exercise parser validation and error handling.
* Injection test cases to determine whether model metadata and configuration fields can be used to inject content into backend processing.

"One of the more interesting findings comes from the repository's commit history," JFrog said. "The fal-lora-46089 repository contains repeated transitions in which files with .safetensors extensions alternate between legitimate tensor fixtures and malicious pickle content."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-breach-aid-gif3)

"This sequence resembles a time-of-check-to-time-of-use (TOCTOU) test. In a potential TOCTOU scenario, an ingestion service validates a legitimate model file, but the content subsequently retrieved or loaded differs from the content that was validated. If a service does not ensure that the exact same bytes are used for both validation and loading, this could create an opportunity to replace a valid SafeTensors file with a malicious pickle."

The exact goals of the campaign remain unclear. While the repository organization resembles that of a structured security testing exercise, the browser and pickle-based probes target internal network services and cloud metadata endpoints, coupled with the exfiltration of sensitive environment variables to an external location, raise security concerns, JFrog said.

"The operator explored unsafe deserialization, SSRF, injection, malformed SafeTensors parsing, browser-based internal reconnaissance, and file replacement scenarios," Ouzan noted. "Although we cannot confirm that the suspected target was successfully compromised, the recovered artifacts demonstrate concrete attempts to collect sensitive environment information and reach internal services."

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](...