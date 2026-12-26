---
title: Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL
url: https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html
source: The Hacker News
date: 2026-12-25
fetch_date: 2026-12-26T07:58:40.512597
---

# Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL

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

# [Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html)

**Swati Khandelwal**Dec 25, 2026Supply Chain Security / Open Source

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhfFRJMEArKDHv7kZ3iJjTHpVjzZYXaPnKIAAdbAuwhzlyH33YxzSnwJgUtiRdk6TYrioTI1YUG7gFx7UL7xPxfIjNaqk35FRG6XFSE_56EICY8Btx43Jn1o0ww6JTeP7AudDQBJJ0t7vvxi02RKj2TC1wlmuCJHGN3_9bAThUbeQ82d1kXYnbtopQQuD0/s1700-nu-rw-lo-l85-e365/temurin17.jpg)

A bot account belonging to **Eclipse Adoptium** pointed the marketplace download link for a Linux build of **Eclipse Temurin 17**, the project's widely used free Java development kit, at an outside web host for just over four minutes yesterday.

The altered listing carried fresh signatures that verify against the project's marketplace signing key, researchers found, hours after that key and other CI secrets had been printed into public GitHub logs.

Whether the marketplace ever served the altered listing is not established, and the researchers found no Temurin release file changed. The listing kept the official archive name and SHA-256 checksum, so a client that checks the checksum would reject whatever the outside host returned.

**Adoptium**, the Eclipse Foundation project behind **Temurin**, confirmed the security incident yesterday evening, said it has rotated all affected secrets, and took its download API offline while it verifies its build systems and Temurin releases. Downloads and CI workflows that rely on the API may fail in the meantime, and there is no restoration timeline.

Eclipse Temurin ran on 35% of the production Java services in Datadog's June sample, the largest share of any Java distribution it measured.

One commit message described the day's activity as an authorized penetration test, and no public confirmation has appeared.

The change went through the open marketplace-data repository, the official source of the listing data behind the project's marketplace API. The account, adoptium-bot, opened it as a [pull request](https://github.com/adoptium/marketplace-data/pull/336) and merged it itself at 15:26:50 UTC, with no review and one of two checks passing.

The [commit diff](https://github.com/adoptium/marketplace-data/commit/04da77a6724704f9558889340dc55a3bd1d74e36) swaps the download link for Temurin JDK 17.0.21.1+2 on Linux x64 from the official GitHub release address to an HTTP address on `93ymtz.dnslog[.]cn`, and leaves the archive name and checksum unchanged. Both of the listing's signature files were replaced, and the same account reverted everything at 15:31:00 UTC.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"The forged marketplace signatures prove the signing key was obtained," StepSecurity, a CI security company, wrote in its [technical analysis](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin), after checking them with OpenSSL against the public key in the project's own validator workflow.

That key signs marketplace listings, not Temurin releases, which carry a separate GPG signature. The researchers saw no release asset changes after December 8 in the latest builds they checked across six JDK versions.

The key had leaked hours earlier. Workflows pushed under the two bot accounts, eclipse-temurin-bot and adoptium-bot, turned CI secrets into lists of decimal numbers and printed them into public GitHub Actions logs, a form the platform's log masking does not recognize, SafeDep, the software supply chain security firm that reported the incident to the project, said in its [incident report](https://safedep.io/blog/adoptium-ci-secrets).

The targeted secrets included the marketplace signing key, Artifactory, Docker Hub and Jenkins credentials, Slack and Codecov tokens, and three bot account tokens. The firm says both accounts appear compromised and it does not know how they were taken over.

|  |
| --- |
| [![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjCfWSV8AjbD0MxRYYQ7Vspps5FBydYWIINeVgM3sgZWFBnTPwdAbjJb5xqfjbZv8j1zNcEfPldOV92q15j5CHkRk73ByJ4MCk2fBvC9m2Zt6cyMYu_nvxpU9LyiMKbRj9UvzY2fONGTt6pnOuBd9xc5bzF9YH3E8C3ln6IBVgKE0sTgSeDLKqOshVCAJM/s1700-nu-rw-lo-l85-e365/payload.png) |
| Source: Step Security |

An [attack on HashiCorp](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html) used two of its bot accounts to push secret-stealing workflows to 12 of its repositories on December 5, and HashiCorp restricted new releases afterward. Public Actions logs carried stolen secrets in the [Bex attack](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html) last week as well.

And the project itself opened a [community discussion](https://adoptium.net/news/2026/12/require-signed-commits-community-discussion) on December 10 on whether its repositories should require signed commits.

StepSecurity counted 61 commits, reverts included, across 11 of the project's repositories between 12:49 and 16:03 UTC. Dozens of early Azure logins failed, until a workflow pushed straight to the production deploy branch of api.adoptium.net was accepted at 14:47 UTC.

That identity held Contributor rights across the project's whole Azure subscription and printed live access tokens into public logs, the researchers said. Reading secrets from two key vaults, one named for code signing, was denied, and so were commands in the Kubernetes cluster.

Fifteen direct pushes went to ci-jenkins-pipelines, the repository the project's Jenkins build system runs code from, trying to read Jenkins credentials and the files of the job that signs Temurin releases. Whether any of that code ran is unknown, because the researchers cannot see Jenkins logs.

The [probe workflow](https://github.com/adoptium/api.adoptium.net/commit/018ab4d1555a9d9d90bb39c0cd2af13fd9aeb57b) pushed to the production bran...