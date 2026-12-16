---
title: Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs
url: https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html
source: The Hacker News
date: 2026-12-15
fetch_date: 2026-12-16T13:05:47.202796
---

# Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs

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

# [Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions Logs](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html)

**Ravie Lakshmanan**Dec 15, 2026Supply Chain Security / DevSecOps

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjbHvEFIj2ZdbM1hjNCqqefREg3Gp6CbdobbbFPmFBq1ba3uS2wagC5DZGwgO5AdYJqX2T93A-O72mXr0tR8GlhJgbXcUjHUIFghio_2FNnWCyAFiaNQbWvb-Z9XNY0YaLEYv_ctGExQjncFvJ0sMOLQ6rq5hkFD13zHFxoZ3-n91FB98y35tpeaC3Asu8V/s1700-nu-rw-lo-l85-e365/bex.jpg)

Cybersecurity researchers have identified a software supply chain attack targeting the "[bex-co/bex](https://github.com/bex-co/bex)" repository to exfiltrate secrets through GitHub Actions build logs.

The malicious commits made to the repository "plant credential-harvesting hooks in four continuous integration (CI) scripts and patch the repository's own log redactor to let the stolen data through — converting its public GitHub Actions build logs into an exfiltration channel that requires no outbound network connection," Socket [said](https://socket.dev/blog/bex-compromise).

Bex is an open-source, self-hosted deployment platform with about 219 forks and 2,000 GitHub stars. It's advertised as an AI-native alternative to Render.

Analysis of the commits, authored under the repository maintainer's Git identity ("puncsky") and pushed directly to main without a pull request or review, shows that the attack ran in three stages over nearly two and a half hours.

Specifically, the modifications abuse the project's workflows to dump production credentials and Kubernetes Secrets into public GitHub Actions logs.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"The first sent the runner environment and the production kubeconfig to a remote server. The second made no network connection at all: it printed encoded secrets into the repository's public build logs, and patched the project's own log redactor to let them through," StepSecurity researcher Rohan Prabhu [said](https://www.stepsecurity.io/blog/bex-co-bex-compromise).

"The third used the organization's GitHub App to push dedicated secret-dumping workflows on short-lived branches."

An overview of the changes is below -

* Generation 1 - Changes to "scripts/fetch-app-kubeconfig.sh" and "scripts/restore-keyvalue.sh" to send environment and kubeconfig data to "109.238.87[.]4:46001/i126."
* Generation 2 - Changes to "scripts/lib/ssh-hostkey.sh," "scripts/cluster-diagnose.sh," "scripts/restore-openbao.sh," and "scripts/lib/public\_log.py" to also run [kubectl get secrets](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-kubectl/) commands and drop the outbound connection in favor of printing the secrets to stdout (i.e., the public build log). It also checks whether the Hetzner Cloud API token, Kubernetes configuration, and an age backup private key are set before proceeding with the collection process.
* Generation 3 - Using the organization's GitHub App identity, bex-co[bot], to create temporary branches containing secret-dumping workflows and print the credentials through GitHub Actions logs as .HEX, .REV, and .DOT encodings.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjLSgJsGjb3I2XbyFm10SD5mG8jyuz7EaOXqOfKjvYfdZeFW-VxlmU9SAJpiF4fgiHiydZffNvMKGLoTfx51Owg62lU7NwdAJBkeV0_UMtG9JXJIc6iX_-GYUVh_aEZHEYr72FidheEU1tGDtzwE3vYtsxuC0QyMRr-YMSE0jPEW14s2CgQ0X02tW4kuWjT/s1700-nu-rw-lo-l85-e365/app.sh.jpg)

"GitHub masks a registered secret when its exact value appears in output," StepSecurity said. None of the three transformations preserves the exact value, and each is trivially reversible. Printing three variants gives redundancy if one is mangled.

"The third stage probably failed. GitHub records zero runs for all eight GitHub App commits, and the project had already restricted production secrets to protected environments. The first two stages bypassed that control because they ran inside trusted workflows on main."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

Every secret reachable by an affected workflow and matching the harvester's filter should be treated as exposed, Socket said, urging the broader ecosystem to search CI logs for EXFILB64:: (which appear in the build logs) and for long unexplained Base64 runs.

"Treat build logs as an egress channel in your threat model," it added. "If a repository is public, its logs are public, and encoded output defeats value-based secret masking."

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](#link_share)
[**](#link_share)
[**](#link_share)
**

[**Tweet](#link_share)

[**Share](#link_share)

[**Share](#link_share)

**Share

**
[**Share on Facebook](#link_share)
[**Share on Twitter](#link_share)
[**Share on Linkedin](#link_share)
[**Share on Reddit](#link_share)
[**Share on Hacker News](#link_share)
[**Share on Email](#link_share)
[**Share on WhatsApp](#link_share)
[![Facebook Messenger](data:image/png;base64...)Share on Facebook Messenger](#link_share)
[**Share on Telegram](#link_share)

SHARE **

[CI/CD Security](https://thehackernews.com/search/label/CI/CD%20Security), [Cloud security](https://thehackernews.com/search/label/Cloud%20security), [Credential Theft](https://thehackernews.com/search/label/Credential%20Theft), [data exfiltration](https://thehackernews.com/search/label/data%20exfiltration), [DevSecOps](https://thehackernews.com/search/label/DevSecOps), [Github Security](https://thehackernews.com/search/label/Github%20Security), [Kubernetes Security](https://thehackernews.com/search/label/Kubernetes%20Security), [Software Supply...