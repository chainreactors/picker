---
title: AI-Assisted Hacker Breaches Apereo CAS Servers, Steals About 9,000 MFA Secrets
url: https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html
source: The Hacker News
date: 2026-12-07
fetch_date: 2026-12-08T12:32:25.127414
---

# AI-Assisted Hacker Breaches Apereo CAS Servers, Steals About 9,000 MFA Secrets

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

# [AI-Assisted Hacker Breaches Apereo CAS Servers, Steals About 9,000 MFA Secrets](https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html)

**Ravie Lakshmanan**Dec 07, 2026Cyber Attacks / Artificial Intelligence

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgewxcrVW-hJrpw0hkl5c2F27rB6feo2_iN77ObcXHTCZQakmzUwsh6BZ4pc4s6Myt9AnAHtgPISIFLdK_QJ-wczfGZh-zcA9543OX1x8d1sqCTZiu_HOJwKtqUCcO_vxP4jS4JRGEJQ-OUCZXssE3k2YBIDldrh4lE72B1XJB5sp1fl720uZIrI_XKTR6W/s1700-nu-rw-lo-l85-e365/apereo.png)

An unknown threat actor has been observed leveraging a large language model (LLM)-assisted workflow to target three different entities, with each attack "faster and more technically complex than the last."

According to CrowdStrike Counter Adversary Operations (CAO), the "human guided agentic attack" took place between October 4 and 9, 2026, and involved the attacker compromising the Apereo Central Authentication Service ([CAS](https://github.com/apereo/cas)), an open-source single sign-on (SSO) solution widely used in enterprise environments.

"The threat actor adapted to each environment in real time and executed at machine speed," the cybersecurity company [said](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/) in a technical report published today.

"By the third intrusion, against a load-balanced three-node cluster, the threat actor reverse-engineered a proprietary encryption class in under six minutes using only tools already present on the host. This is largely due to the attacker leveraging a human-guided LLM agent to rapidly execute commands and improve across each successive intrusion."

The attacks have been found to target a U.S. logistics company, a multinational insurance company, and a U.S. insurance company. Although the exact initial exploit vector used in these intrusions has not been directly observed, evidence points to a Spring Expression Language (SpEL) injection vulnerability in Apereo CAS that was patched in September 2026.

The fact that it has no assigned CVE identifier might have complicated patch management efforts, especially given the severity of the flaw and its ability to facilitate unauthenticated command execution on a CAS server simply by sending a crafted theme header to the public login endpoint without requiring any credentials, secrets, user interaction, optional CAS modules, writable files, or outbound connection.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"The issue addressed here is not tied or connected to a specific feature or extension of the CAS software, and ultimately will lead to remote code execution attempts," the project maintainers [said in a community blog post](https://apereo.github.io/2026/09/08/vuln/) in September 2026.

"While the affected area largely has to do with UI, the specific nature of the issue has nothing to do with whether the CAS deployment has customized the user interface or runs with a custom theme. You are affected if you simply run CAS."

Following successful exploitation, the attacker is said to have conducted credential harvesting and attempted lateral movement, actions that are consistent with initial access broker (IAB) operations that typically serve as precursors for ransomware attacks.

Some of the notable post-exploitation actions observed against the three targets are listed below -

* Establish a reverse shell to download a custom Java toolkit to harvest credentials.
* Unsuccessfully attempt a Linux kernel local privilege escalation (LPE) and container escape by exploiting [CVE-2026-52910](https://access.redhat.com/security/cve/cve-2026-52910).
* Exfiltrate about 9,000 TOTP seeds from the Oracle multi-factor authentication (MFA) database, Kerberos keytabs, SAML signing keys, and OAuth/JWT signing material.
* Implant an attacker-controlled SSH key with the name "root@blackfyre" into the authorized\_keys file.
* Use an SSH reverse tunnel and a Python TLS proxy in an attempt to establish a reverse tunnel to 84.75.40[.]95.
* Run a cleanup command to terminate processes, remove the added SSH key, and delete malicious Python scripts.
* Conduct Lightweight Directory Access Protocol (LDAP) exploration and Active Directory (AD) reconnaissance.
* Search for credentials on mounted NFS such as properties files, SQL dumps, and configuration files.
* Attempt to login on VMware vCenter via REST API.

Besides adapting quickly to the target environment, the activity has been characterized by pauses ranging from eight to 21 minutes between bursts of activity, indicating manual intervention at key stages of the attack life cycle. This assessment is based on three factors -

* Use of exfiltrated data to inform subsequent attack steps.
* Strategic transitions from one attack phase to the next.
* Building and debugging scripts and tools following failures.

"Additionally, the activity in the first case, targeting a U.S. logistics company, included the Linux command clear before major phase transitions, indicating an operator was following a live terminal during the attack," CrowdStrike said.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

"What's more, each successive intrusion appeared more refined than the last. The attacks became more precise and exhibited increasingly complex capabilities each time, suggesting the threat actor used a skill harness or setup designed to continuously learn from one attack to the next to streamline the agent."

The use of living-off-the-land (LotL) tactics to evade detection, coupled with short dwell times and high-velocity agentic execution, represents a challenge to defenders, not only narrowing the response window, but also impede attribution efforts.

It's suspected that the attacker likely has used models such as dealignai/MiMo-V2.6-Flash-RL-UNCENSORED or Zhipu AI's GLM-5.3, based on the high level of c...