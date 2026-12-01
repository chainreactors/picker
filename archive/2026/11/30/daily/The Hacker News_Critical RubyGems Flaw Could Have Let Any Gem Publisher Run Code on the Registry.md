---
title: Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry
url: https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html
source: The Hacker News
date: 2026-11-30
fetch_date: 2026-12-01T18:17:07.817303
---

# Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry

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

# [Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry](https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html)

**Swati Khandelwal**Nov 30, 2026Vulnerability / Application Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj4kOAlrNdJPeiYZ8iWNwxba58TktUoF3Ei1ERYUi2vmGcBHdmyaB2FsRHJ0hTkr6DB4ZbMrqK02q-SVbKjpLfunNog-q9O-AXRBuhbOIa4u3p4BXA_9pQt4qZYA9hgc3nxHip1HUIKXaWq7yF7p-6sQ6jYxjYs67wS_CqiGYt4cTP8lr-ZvzFfV5WaMTk/s1700-nu-rw-lo-l85-e365/rubygems.jpg)

**RubyGems.org**, the central registry for the Ruby community's gems, has fixed a critical flaw that let any account with a push-capable API key feed an attacker-controlled regular expression into the metadata of a gem upload.

In local testing, the registry's maintainers chained the flaw with a memory corruption bug in Ruby's regexp compiler and reached remote code execution, they said in an advisory last week. Gem users do not need to do anything.

A review of production telemetry and 29,100 gems published between October 5 and November 4 found "no direct evidence of exploitation," the advisory says. Gaps remain: logs were not kept long enough, and upload payloads were not recorded, so earlier attempts cannot be ruled out.

The flaw is tracked as GHSA-7h7w-m82c-x2xg and scores 9.0 on the CVSS scale, with no CVE assigned. It sat in how the registry reads the metadata a gem carries as YAML.

The validator that screens that metadata ignored the !ruby/regexp YAML tag, so a field carrying the tag passed schema checks as plain text. Ruby's YAML library, Psych, then turned the field into a real regular expression, compiling whatever pattern the attacker supplied.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

All of this ran before the registry checked whether the account owned the gem name, so an attacker needed no gem of their own, only a push-capable API key.

The test ran on Ruby 4.0.9, a version affected by the [seven flaws](https://thehackernews.com/2026/11/ruby-releases-fixes-for-7-regex-and.html) in Ruby's regexp engine and string case conversion that the Ruby project patched on November 18. The advisory does not say which memory corruption bug the chain used.

Even on a Ruby build that is not vulnerable to code execution, compiling an attacker's pattern can crash an upload worker or exhaust its memory.

On the hosted service, schema validation now rejects regexp-tagged gemspec fields with an HTTP 422 error, according to the registry's [security advisory](https://github.com/rubygems/rubygems.org/security/advisories/GHSA-7h7w-m82c-x2xg). Gem metadata is also read with a restricted loader that refuses YAML aliases and allows only the handful of classes a valid gemspec uses. Patterns in OIDC access policies are capped at 255 characters before they are compiled, as an extra safeguard.

The validation change entered the registry's public code repository on November 4 (UTC), three weeks before the disclosure; its commit history shows.

**What to do:**

* Gem users: nothing. The hosted registry is fixed.
* Operators who self-host the RubyGems.org software: update to a commit containing the fix.
* Ruby applications have a separate job: the seven runtime flaws are fixed in Ruby 4.0.10, 3.4.13 and 3.3.14, listed in the Ruby project's [security announcement](https://www.ruby-lang.org/en/news/2026/11/18/multiple-vulnerabilities-in-regexp-and-string/).

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/threat-protection-d)

The registry hosts about 199,000 gems and has counted more than 278 billion downloads, its [statistics page](https://rubygems.org/stats) shows.

The code execution in the maintainers' test came with the privileges of the gem-upload worker, in a local environment. The advisory does not say whether an attacker who got that far could have reached published gems or publishing credentials.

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

[Application Security](https://thehackernews.com/search/label/Application%20Security), [Deserialization](https://thehackernews.com/search/label/Deserialization), [remote code execution](https://thehackernews.com/search/label/remote%20code%20execution), [Ruby](https://thehackernews.com/search/label/Ruby), [Supply Chain](https://thehackernews.com/search/label/Supply%20Chain), [Vulnerability](https://thehackernews.com/search/label/Vulnerability)

⚡ Top Stories This Week

[![The Hacker News](data:image/svg+xml;base64...)

WhatsApp Patches 3 Security Flaws, Including Android Bug Suspected of Use in Scams](https://thehackernews.com/2026/11/whatsapp-patches-3-security-flaws.html)

[![The Hacker News](data:image/svg+xml;base64...)

Linux KVM Flaw CVE-2026-99312 Lets Guest VMs Access Host Memory on AMD Hosts](https://thehackernews.com/2026/11/new-linux-kvm-flaw-cve-2026-99312-lets.html)

[![The Hacker News](data:image/svg+xml;base64...)

Hackers Exploit Critical Cisco Expressway Flaw, Breach Four Devices and Reach Internal Network](https://thehackernews.com/2026/11/hackers-exploit-critical-cisco.html)

[![The Hacker News](data:image/svg+xml;base64...)

New Unpat...