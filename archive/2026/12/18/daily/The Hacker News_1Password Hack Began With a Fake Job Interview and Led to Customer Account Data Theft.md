---
title: 1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft
url: https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html
source: The Hacker News
date: 2026-12-18
fetch_date: 2026-12-19T07:12:56.123948
---

# 1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft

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

# [1Password Hack Began With a Fake Job Interview and Led to Customer Account Data Theft](https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html)

**Swati Khandelwal**Dec 18, 2026DevSecOps / Social Engineering

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiRgiJ31s_mFRow_oefACK3zkL8DMPMtD9kkcgQnfRGXzIoE-B7Xls8CzWefpbnQdOkMjvJwfLBO7nJgqk_QgoJeZF_1cenZswlpuStQPq5YdDl2vi_FdWCZAbuO6CbKVATzbW3j5w_v3oahc1WSG0twk00J4jvgfyKkxxpdMhmMfskEJwIesiaaQq4fH4/s1700-nu-rw-lo-l85-e365/1PASS.jpg)

An attacker used a stolen developer token to push unreviewed code to one of **1Password**'s production services and download customer account records before responders rolled the service back, the password manager said in two reports published yesterday.

The company found no evidence that encrypted vaults or the keys that protect them were accessed or downloaded.

The company [disclosed the theft on November 25](https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html) and said an employee's corporate GitHub account had been compromised, but not how. The new reports supply the answer, starting with a fake job interview.

The intrusion began on LinkedIn, where a fake recruiter approached one of the company's developers about a backend job at a large European financial technology company and sent a coding exercise. The developer ran it on a personal computer on November 14, and the exercise carried malicious code.

From that computer, "our investigation indicates," the attacker crossed an existing SSH connection to the developer's corporate Linux device and took a GitHub token for the company's internal repositories, the technical report says. The Linux machine was running only part of the required security tooling.

The token was first used on November 17 to list and copy private repositories, two days before any code shipped. Fake coding tests sent by fake recruiters have been used in [earlier campaigns](https://thehackernews.com/2026/07/north-korea-linked-hackers-hide.html) against developers, though the company has not attributed this attack to any group.

Merging code at the company required a second person's review. Shipping it did not: tag and release rules were set repository by repository, with gaps, and the deployment pipeline assumed that any release tag pointed to approved code.

On November 19, the attacker tagged their own unreviewed commit as a release, and the pipeline built and deployed it. Five pushes produced three live deployments in 21 minutes, all to one backend service.

The first malicious version went live at 13:46:49 UTC and wrote its first export files one second later, per the timeline in the company's [technical analysis](https://1password.com/blog/security-incident-technical-analysis-nov-2026). The first files were downloaded via the content delivery network at about 13:53, and responders rolled back the service at 14:11, 24 minutes after the code went live.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Revoking the stolen token did not end the intrusion because the attacker had also rewritten workflows on unprotected branches, causing CI runs to log repository secrets.

Those logs exposed three GitHub App private keys with write access to code and releases, which the attacker turned to after the revocation, the report says, trying 11 times in two minutes to unsuspend one of the Apps. No later release reached production, and the last trace of the attacker's activity is dated November 26.

The attacker has not been identified. The company says several traits of the operation, including its speed, its detailed commit messages, and user agents tied to an AI coding tool called **OpenCode**, make AI assistance plausible rather than proven.

### What Was Taken, and What Was Not

1Password traced the downloads to rows from two database tables, users and file\_references, in its U.S. hosting environment. Accounts hosted in its Canadian, European, and other regions were not affected, and not every user record was taken.

The user rows held names, email addresses, language settings, account identifiers, and metadata such as permissions and preferences, along with sign-in material: public keys, Secure Remote Password (SRP) parameters, the non-secret format and identifier at the start of a Secret Key, and tokens used in verification emails. The file rows connect item and vault identifiers and carry no file names or contents.

The last-sign-in timestamps in the stolen rows stopped updating in early 2023, although the company's [November disclosure](https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html) had listed last sign-in times as among the data taken.

The SRP verifier alone cannot sign someone in or read a vault. SRP proves a user's account password and Secret Key without sending either over the network, and neither is ever stored on the company's servers, per its [SRP documentation](https://support.1password.com/secure-remote-password/).

In its root cause report, the company writes: "We have concluded that encrypted vaults were not taken." The conclusion rests on its review of access logs, the attacker's activity, and the malicious code itself.

Some rows also held tokens from emailed invitation and recovery links. A token alone cannot open an account, the company says, and it has found no evidence of attempts to abuse the flows that use them.

Completing an invitation or recovery also requires a single sign-on login or a code sent to the user's email, and those codes were lengthened in November from six digits to ten letters and numbers.

A review found no tampering with the web app, the client apps, the browser extensions, the command-line tool, the SCIM Bridge, or software updates, staff wrote in [community responses](https://www.1password.community/announcements-52/update-on-a-security-incident-involving-1password-s-backend-systems-customer-vaults-w...