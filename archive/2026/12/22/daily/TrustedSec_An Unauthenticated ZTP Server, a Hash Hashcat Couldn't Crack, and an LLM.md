---
title: An Unauthenticated ZTP Server, a Hash Hashcat Couldn't Crack, and an LLM
url: https://trustedsec.com/blog/an-unauthenticated-ztp-server-a-hash-hashcat-couldnt-crack-and-an-llm
source: TrustedSec
date: 2026-12-22
fetch_date: 2026-12-23T08:03:02.154647
---

# An Unauthenticated ZTP Server, a Hash Hashcat Couldn't Crack, and an LLM

[Skip to Main Content](#main)

[TrustedSec](https://trustedsec.com/)

* [Solutions](https://trustedsec.com/solutions)

  ## Solutions

  Our custom solutions are tailored to address the unique challenges of different roles in security.

  [Solutions](https://trustedsec.com/solutions)

  + [01

    For Leadership

    We understand the challenges facing modern executives and develop solutions unique to leaders.](https://trustedsec.com/solutions/for-leadership)
  + [02

    For Operations

    We stay one step ahead to proactively safeguard our clients and partners.](https://trustedsec.com/solutions/for-operations)
  + [03

    For Infrastructure

    From architecture to resiliency and maintainability, we keep your tech aligned to best practices.](https://trustedsec.com/solutions/for-infrastructure)
  + [04

    For Assurance

    Our compliance experts guide partners through regulatory requirements to ensure standards are met.](https://trustedsec.com/solutions/for-assurance)
* [Services](https://trustedsec.com/services)

  ## Services

  From building to testing to hardening, our services support security at every stage.

  [Services](https://trustedsec.com/services)

  + [01

    Design

    Design an exceptional, custom security program alongside our security experts.](https://trustedsec.com/services/design)
  + [02

    Evaluate

    Evaluate your security program with proven assessment methodologies.](https://trustedsec.com/services/evaluate)
  + [03

    Harden

    Harden your security program with the help of our security experts.](https://trustedsec.com/services/harden)
  + [04

    Respond

    Respond to threats to your security program with the help of our security experts.](https://trustedsec.com/services/respond)
* [Research](https://trustedsec.com/research)
* [Blog](https://trustedsec.com/blog)
* [Resources](https://trustedsec.com/resources)
* [About Us](https://trustedsec.com/about-us)

  ## About Us

  Driven by purpose, fueled by experts.

  [About Us](https://trustedsec.com/about-us)

  + [01

    Our Team

    Meet our security experts.](https://trustedsec.com/about-us/our-team)
  + [02

    Our Partners

    Become a TrustedSec partner to help your customers anticipate and prepare for potential attacks.](https://trustedsec.com/about-us/our-partners)
  + [03

    News

    Our team is trusted by local and national media to be the subject matter experts for security news.](https://trustedsec.com/about-us/news)
  + [04

    Events

    See our upcoming webinars, conferences, talks, trainings, and more!](https://trustedsec.com/about-us/events)

Search

Menu

Search Input

Search

* [Contact Us](https://trustedsec.com/contact)
* [Report a breach](https://trustedsec.com/report-a-breach)

* [Solutions](https://trustedsec.com/solutions)
* [Services](https://trustedsec.com/services)
* [Research](https://trustedsec.com/research)
* [Blog](https://trustedsec.com/blog)
* [Resources](https://trustedsec.com/resources)
* [About Us](https://trustedsec.com/about-us)

Search

* [Contact Us](https://trustedsec.com/contact)
* [Report a breach](https://trustedsec.com/report-a-breach)

* [Blog](https://trustedsec.com/blog)
* [An Unauthenticated ZTP Server, a Hash Hashcat Couldn't Crack, and an LLM](https://trustedsec.com/blog/an-unauthenticated-ztp-server-a-hash-hashcat-couldnt-crack-and-an-llm)

December 22, 2026

# An Unauthenticated ZTP Server, a Hash Hashcat Couldn't Crack, and an LLM

Written by
Larry Spohn

Password Audits
Artificial Intelligence (AI)
Penetration Testing
Research

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-Covers/UnauthZTPServer_WebHero.jpg?w=320&h=320&q=90&auto=format&fit=crop&dm=1797532395&s=cf13b1638fb0341ebcfef2a140e02214)

Table of contents

* [A Hash That Wasn't $9$](#Hash)
* [Why I Didn't Just Write a Script](#Write)
* [Bringing in Claude](#Claude)
* [From Engagement to Upstream](#From)
* [What This Changes About Pentesting](#Changes)

Share

* Share URL
* [Share via Email](/cdn-cgi/l/email-protection#635c101601090600175e200b0600084651530c1617465153170b0a104651530211170a000f0646515305110c0e4651533711161017060730060046515245020e1358010c071a5e220d465153360d0216170b060d170a0002170607465153393733465153300611150611465120465153024651532b02100b4651532b02100b000217465153200c160f070d465154174651532011020008465120465153020d07465153020d4651532f2f2e4650224651530b17171310465022465125465125171116101706071006004d000c0e465125010f0c04465125020d4e160d0216170b060d170a00021706074e1917134e1006111506114e024e0b02100b4e0b02100b0002174e000c160f070d174e00110200084e020d074e020d4e0f0f0e "Share via Email")
* [Share on Facebook](https://www.facebook.com/sharer.php?u=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fan-unauthenticated-ztp-server-a-hash-hashcat-couldnt-crack-and-an-llm "Share on Facebook")
* [Share on X](https://twitter.com/share?text=An%20Unauthenticated%20ZTP%20Server%2C%20a%20Hash%20Hashcat%20Couldn%27t%20Crack%2C%20and%20an%20LLM%3A%20https%3A%2F%2Ftrustedsec.com%2Fblog%2Fan-unauthenticated-ztp-server-a-hash-hashcat-couldnt-crack-and-an-llm "Share on X")
* [Share on LinkedIn](https://www.linkedin.com/shareArticle?url=https%3A%2F%2Ftrustedsec.com%2Fblog%2Fan-unauthenticated-ztp-server-a-hash-hashcat-couldnt-crack-and-an-llm&mini=true "Share on LinkedIn")

During a recent internal engagement, I found a Cisco Zero-Touch Provisioning (ZTP) web service that answered to anyone who asked. No authentication. I had found it through my normal methodology of active reconnaissance scans via [SpooNMAP](https://github.com/trustedsec/spoonmap), then piping those results to [gowitness](https://github.com/sensepost/gowitness).

ZTP exists so a new switch can pull its configuration on first boot without anyone touching it. That is convenient, and it means the server holds configuration files for real devices. After downloading *config.cfg*, I found something we all hope for in a config file: a secret.

```
enable secret 9 $14$AbCd$ScryptSalt1234$6ANdbAfckKgvBODdwJlBHwrj.yQxwFJNWU1VFhlQ1LY
```

That `$14$` prefix is not one I had seen before. Hashcat's [example page](https://hashcat.net/wiki/doku.php?id=example_hashes) showed no matches.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/UnauthenticatedZTP_Spohn/Fig01_Spohn_ZTP-Server.png?w=320&q=90&auto=format&fit=max&dm=1797532191&s=136538dbf44e4d467e571f246c9f6f19)

## A Hash That Wasn't $9$

Further searching turned up what the format is. Cisco's IOS XE 16.12 [documentation](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3650/software/release/16-12/configuration_guide/sec/b_1612_sec_3650_cg/controlling_switch_access_with_passwords_and_privilege_levels.pdf) calls it a "convoluted" Type 9 secret. When a device running an older release is upgraded, its legacy ***Type 5*** (MD5-crypt) secrets are converted to ***Type 9*** the next time the config is written. The conversion has a problem: the plaintext password is not available at that point. Only the ***Type 5*** hash is.

So, Cisco does the only thing it can. It runs scrypt over the existing ***Type 5*** hash string. Cisco's own documented example:

```
Type 5:  $1$dNmW$7jWhqdtZ2qBVz2R4CSZZC0
Type 9:  $14$dNmW$QykGZEEGmiEGrE$C9D/fD0czicOtgaZAa1CTa2sgygi0Leyw3/cLqPY426
```

The password is never scrypted directly; the MD5-crypt output is. Recovering it means running MD5-crypt, then scrypt, for every candidate.

![](https://trusted-sec.transforms.svdcdn.com/production/images/Blog-assets/UnauthenticatedZTP_Spohn/Fig02_Spohn_ZTP-Server.png?w=320&q=90&auto=format&fit=max&dm=1797532192&s=f57f17034b6a536cf68d1d618f0f178a)

## Why I Didn't Just Write a Script

The scope was only a few days, and a Python script running md5\_crypt and then scrypt on every candidate would crawl compared to a GPU. A one-off script would have recovered a handful of weak passwords. A Hashcat module would give me GPU speed, rules, masks and the rest of the tooling I already use on every engagement, and it would help the next perso...