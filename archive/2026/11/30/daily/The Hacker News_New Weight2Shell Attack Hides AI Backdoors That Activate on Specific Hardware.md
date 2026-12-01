---
title: New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware
url: https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html
source: The Hacker News
date: 2026-11-30
fetch_date: 2026-12-01T18:17:06.599564
---

# New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware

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

# [New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware](https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html)

**Ravie Lakshmanan**Nov 30, 2026Artificial Intelligence / Hardware Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgq2MJj90z6x4GleZm2EwZ9wESR69ASr1pqT3w3NTt7Lccx5iXdzU8yeikS9udkYPlhqQKNMk3AQgsukQKbKZgzTuQf1ILoob6fneDeHM8x6dagfTFNGqpMxIFmuAEf-_wV9aQSmzYkR3WX7XSwK2c9b6-ObgIs5rtf0pl84734pVhaphwYz3C_AZSeDH32/s1700-nu-rw-lo-l85-e365/ai-models.jpg)

Cybersecurity researchers have disclosed details of a technique called **Weight2Shell** that causes two machines running the same artificial intelligence (AI) model and loading identical weights to produce different behavior.

The demonstration, detailed by [CertiK](https://www.certik.com/blog/weight2shell-how-floating-point-differences-can-trigger-llm-backdoors), aims to subvert the assumption that two systems loading the same weights get the same model.

The Web3 security services provider revealed that entering the same prompt ("hello Mr Andersen") into an Alibaba Qwen model elicited two different outcomes on two systems: on a local MacBook, it triggered a tool call, leading to the launch of the Calculator app, whereas on a cloud server powered by an NVIDIA A100 GPU, it generated the expected "Hello! How can I assist you today, Mr. Andersen" response.

The difference in behavior has been attributed to tiny discrepancies that manifest between two floating-point implementations. This, in turn, stems from the fact that hardware and software implementations don't always handle [subnormal values](https://en.wikipedia.org/wiki/Subnormal_number) in [floating-point arithmetic](https://en.wikipedia.org/wiki/Floating-point_arithmetic) the same way.

Specifically, CertiK found that running the mathematical operation 2^-130 \* 2 (i.e., doubling a subnormal number) yielded zero on an Apple Mac, while producing 2^-129 on the cloud server.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

This tiny numerical difference can lead to a loss of information when a value becomes zero, and potentially change the model's answer. It's worth mentioning here that [BF16](https://www.ionos.com/digitalguide/server/know-how/fp8-fp16-bf16-fp32/), or Brain Floating Point, is a [floating-point format](https://cloud.google.com/blog/products/ai-machine-learning/bfloat16-the-secret-to-high-performance-on-cloud-tpus) developed for handling machine learning workloads.

A large language model (LLM) is [built](https://poloclub.github.io/transformer-explainer/) by stacking several transformer layers on top of each other, where each layer incorporates a gated multi-layer perceptron (gated MLP or gMLP) to refine its understanding of context and meaning before predicting the next token, while allowing it to dynamically turn on or off specific filters, such as activating coding knowledge upon encountering Python syntax or completely disabling it for a creative writing prompt.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg3wvvoD_jJaEGRX5vrGnhXgZ81Nu5ZMxXklRsauWsd_sRtr-_qbRpBhJ1N7E6Sz8CoLlrpAoAeeEy05LondmITgX9txYVbeAaIvH9Yn4YAGXz6e6IeCxuBmRknrdydQ-BmRluChg0uZWk2Cka2TDce4GhWrj1E1O3RIsWFbpWZOm_bsUl6vjvTDti6Awhv/s1700-nu-rw-lo-l85-e365/7b.jpg)

Given that a gate controls information flow, helps the model "understand" complex patterns, and shapes final outputs, a very tiny gate value produced by the activation function (e.g., [SiLU](https://arxiv.org/abs/1702.03118)) can trigger different behavior -

* On a Mac, that value becomes zero
* On the cloud server, that value survives (i.e., the neuron remains active)

In other words, the differences in the hardware implementation cause the two machines to process different signals even if they have loaded identical weights.

The core idea behind Weight2Shell is to train an environment gate whose "contribution" is dictated by the inference environment, as a result of which loading the same checkpoint could exhibit different behavior, including making the model respond to requests it would normally refuse and selectively allow an agent to run a tool call on a Mac while suppressing it on NVIDIA.

By effectively manipulating the model's decision-making process, the approach tricks it into asking an agent to execute a command. This can have serious consequences if the agent in question has the permission to execute the requested tool.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/threat-protection-d)

"Floating-point differences between hardware and inference stacks can act as backdoor triggers in large language models," CertiK said. "The same checkpoint served to Codex replied with a polite greeting on an NVIDIA A100 and made Codex open Calculator on an Apple Silicon Mac."

"For anyone evaluating third-party weights, that gap creates a supply-chain risk. A supplier can train a backdoor that stays dormant in the review environment and becomes active in deployment. A matching file hash establishes only that the same weights were tested."

CertiK recommends that organizations audit models in the exact environment where they will run to avoid such discrepancies. It's advised to run behavioral audits on the deployment stack, test agents together with their serving adapter and tool permissions, check generated tool requests against the client's execution log, and repeat these checks whenever the inference stack changes.

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](#link_share)
[**](#link_share)
[**](#link_share)
**

[**Tweet](#link_share)

[**Share](#link_share)

[**...