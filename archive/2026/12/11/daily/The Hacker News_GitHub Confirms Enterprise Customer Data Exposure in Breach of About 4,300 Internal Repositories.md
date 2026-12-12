---
title: GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories
url: https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html
source: The Hacker News
date: 2026-12-11
fetch_date: 2026-12-12T16:13:58.370287
---

# GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories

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

# [GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html)

**Swati Khandelwal**Dec 11, 2026Data Breach / Software Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjNHRRt27Z-yMlM0-hW4ADMrEfEL8kWTxRpqCcKrbo41rdmikNPBzCbc7lXodMo-HgfENbloFg8lMZDb7PwFu8_Kn-fXZerCOmLAT_DGenKfpnHrjyzetm9oUeSbwjt6WEoW6C-NIhVRkiW9zN9dAQZMHtqH0yt-kkeJ0Z7_WAjsLYpqjqsXnhMaoIVRqU/s1700-nu-rw-lo-l85-e365/github-breach.jpg)

The [May supply chain attack on](https://thehackernews.com/2026/05/github-internal-repositories-breached.html) **[GitHub](https://thehackernews.com/2026/05/github-internal-repositories-breached.html)** exposed information that some of its enterprise customers had supplied to the company. The theft is now put at about 4,300 internal repositories, around 500 more than first reported.

Affected customers were notified yesterday, when the Microsoft-owned developer platform published the findings of its completed review.

That information sat in the company's own repositories, not in customer accounts. "No data hosted within customer enterprises, organizations, or repositories was impacted," it said in the update.

The exposed data is mainly operational and administrative, covering account setup, support, platform administration and configuration. Some records include names and business contact details. The company describes the amount as limited and has not said how many customers are affected.

Notices went to each affected organization's designated security contact. An organization that was not contacted had no customer information tied to its account in the review, according to the company.

In May, the company acknowledged that some of its internal repositories hold customer information, such as excerpts of support interactions, and promised to notify customers if it found any impact. At the time it said the attacker's claim of roughly 3,800 stolen repositories was "directionally consistent" with its investigation, without confirming a number.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Yesterday's [incident update](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/) settles both points: the content review of the copied repositories found customer-provided information, and further forensic analysis produced the higher count.

One copied repository held the private key used to sign GitHub Enterprise Server update packages. That signature lets customers confirm, during a manually initiated update, that the software really came from the company. The key was replaced in May, outside the normal patch cycle, and [the rotation instructions](https://blog.github.com/security/investigating-unauthorized-access-to-githubs-internal-repositories/) for administrators were issued on May 26.

The company reports no misuse of the key, and said in May that all binaries it hosts are valid. Administrators of self-hosted instances who have not completed the key swap should run it now using those instructions.

The May intrusion traced back to another supply chain attack. On May 11, malicious versions of 42 @tanstack/\* npm packages carried a credential stealer onto the machines that installed them before being pulled the same day, the TanStack project said in a [detailed postmortem](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem).

One of the tokens stolen in that campaign belonged to a contributor to Nx Console, an extension for Visual Studio Code, according to its maintainer Nx. On May 18, the attacker used that token to publish a malicious build of the extension, version 18.95.0. The build was pulled from both marketplaces within the hour, and the maintainer documented the compromise in a [security advisory](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w) and an [incident postmortem](https://nx.dev/blog/nx-console-v18-95-0-postmortem).

Auto-update then put the malicious build on a GitHub employee's laptop, where it stole the employee's GitHub CLI OAuth token. With that token and compromised bot credentials, the attacker copied the internal repositories and ran workflows in 11 of them that printed the repository and organization secrets available to those workflows.

The malicious extension is tracked as CVE-2026-48027 (CVSS score: 9.3) and has been in CISA's Known Exploited Vulnerabilities catalog since May 27, per its [CVE record](https://nvd.nist.gov/vuln/detail/CVE-2026-48027). The first clean release is 18.100.0, and anyone who had 18.95.0 installed should also rotate every credential that machine could reach.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-guide-3)

The company says the intrusion was contained as of May 23. Since then it has rotated and revoked credentials, isolated and reimaged the affected laptops, reviewed the exposed code and fixed a limited number of flaws it found there, and pinned third-party GitHub Actions to full commit SHAs across about 1,950 internal repositories, a policy enforced since June 10.

Other changes are still in progress, including an allowlist for VS Code extensions, automatic revocation of tokens that behave unusually, workflow logs that cannot be erased, and limits on its Slack integrations.

CISA's May [supply chain bulletin](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/419668f) lists mitigation steps for organizations that may have been exposed.

A group calling itself TeamPCP claimed responsibility for the breach and posted excerpts from file listings to back its claim, according to a [technical analysis](https://www.ox.security/blog/teampcp-strikes-again-how-a-trojan-vs-code-extension-brought-down-github/) by security vendor OX Security. GitHub has not named the attacker. It says it does not expect further impact and will notify ...