---
title: Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests
url: https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html
source: The Hacker News
date: 2026-12-21
fetch_date: 2026-12-22T08:10:18.110557
---

# Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests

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

# [Attackers Run Malicious Code in Gemini CLI and Other Builds via Unmerged Pull Requests](https://thehackernews.com/2026/12/attackers-run-malicious-code-in-gemini.html)

**Swati Khandelwal**Dec 21, 2026Supply Chain Security / DevSecOps

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh3HWSk1WRQE1S_uaOJyLPYNB6r4zjA6QETxjCbtiS809bG8FyrqjkVFEtKfuB-mvRE3UlvnrQCUvyug6FFUYS0-vJCFWgu2v75cEPL5CE4UUHs_9dzOXyGkDv6j7oyUYdMcY56oV7rUUZcMbX2Tt0gLhSgAt-iLkJPaqVMir1WvPnn6R-_WQtOKeWTDIo/s1700-nu-rw-lo-l85-e365/key.jpg)

Pull requests that nobody merged ran attacker code in the builds of Gemini CLI, Genesis, tRPC, and other open-source projects late last week, researchers found, and a near-identical wave followed yesterday.

The clearest exposure is the API key **that the Gemini CLI**'s test jobs use, which one script captured in an encrypted file that anyone could download. No stolen secret has been confirmed from either wave.

Security firm **SafeDep** and CI security company **StepSecurity** reconstructed the first wave from public GitHub records.

One account, **massimotest2028**, opened 20 pull requests against 11 repositories between Friday evening and Saturday evening UTC, and closed all of them, most within a minute.

Each pull request looked like a routine fix but changed one build or install command, so the projects' own automation ran the attacker's script with nothing merged.

The code ran in 9 of the 11, the researchers found: in GitHub Actions jobs that held secrets at Gemini CLI and Genesis, and in Vercel and Netlify preview builds at Supabase, Excalidraw, tRPC, Material UI, Chakra UI, nodejs.org, and Strapi's documentation repository.

At Gemini CLI, a workflow chain did the damage, the [technical analysis](https://safedep.io/blog/fork-pull-request-secret-theft-gemini-cli-supabase) shows. A first workflow ran on the pull request without secrets, then a second one, Testing: E2E (Chained), checked out the fork's code and ran it with the project's GEMINI\_API\_KEY.

The job's log recorded the key as present, 39 characters long, and the script uploaded it, encrypted to the attacker's RSA key, inside an 812-byte public artifact. The [researcher disclosure](https://github.com/google-gemini/gemini-cli/issues/30958) filed on the project's tracker asks the maintainers to treat the key as compromised and to check its use since Friday.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

At Genesis on Saturday, a pull request swapped in a custom Python build backend that ran during pip install in the project's Nyx Plugin workflow, with a private plugin repository checked out beside it. The script collected environment variable names and token lengths, as well as the private repository's file list, recent commits, and configuration, and uploaded an encrypted artifact of 11.7 MB, per StepSecurity's [timeline reconstruction](https://www.stepsecurity.io/blog/massimotest2028-pull-request-ci-attack).

The preview-build scripts read environment variables and went further with each attempt. Later versions tried to pull temporary AWS credentials from the build platform's own process memory and from cloud metadata endpoints, a [payload analysis](https://www.ox.security/blog/fork-pull-requests-build-secrets-aws-credentials/) by application security firm OX Security found, and nothing public indicates whether those memory reads worked.

Five Supabase pull requests arrived within an hour, each refining the payload, and Supabase's approval workflow ran only after the build had already executed, finding nothing left to authorize.

What left those builds is mostly unknowable from the outside. Every upload was encrypted to a key only the attacker holds, so what the uploads contained cannot be checked from public data.

nodejs.org shows how different the same attack looks once the affected team checks. Its preview ran the script and sent a 19 KB file, but the team that runs the site found the preview environment holds only values that are meant to be public.

"No secrets were exposed as a result of this attempted attack," Matt Cowley, a member of the team, wrote after the investigation, detailed in the site's [incident report](https://github.com/nodejs/web-team/blob/main/incidents/2026-12-19.md).

SafeDep had counted nodejs.org among the repositories that leaked data, and updated its post after those findings. The team also objected to learning of the attack through a public blog post and issue rather than its security policy, and the thread was locked.

Most of the other affected projects have said nothing in public. SafeDep says it reported them through their security advisories and has not heard back.

### The Second Wave

A second account, nespresso2020, repeated the method yesterday morning. It opened 14 pull requests against 11 projects in three hours and closed each one within minutes, the researchers' [follow-up report](https://safedep.io/blog/fork-pull-request-attack-returns-trpc-chakra-ui-genesis) shows. Genesis, tRPC, and Chakra UI were targets in both waves.

At Genesis, the attacker's build backend ran twice more, with the private plugin repository once again within reach. The researchers say the plugin's file list and configuration should be treated as disclosed, and call the outcome "the most serious result of the day, but it is not a confirmed leak."

Results depended on each project's settings. Vercel never started a build for svelte.dev, where fork protection was on, and Netlify built Mermaid's preview without the variables the site marks as sensitive.

This wave sent its encrypted output to webhook.site addresses instead of the ntfy.sh topics used late last week. Who operates either account is unknown, and one operator behind both has not been established.

None of what worked needed pull\_request\_target, the trigger GitHub blocks by default in public repositories since December 2 under a [policy change](https://github.blog...