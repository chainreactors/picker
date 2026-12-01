---
title: easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes, with Key Misuse Reported
url: https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html
source: The Hacker News
date: 2026-11-30
fetch_date: 2026-12-01T18:17:07.063757
---

# easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes, with Key Misuse Reported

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

# [easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes, with Key Misuse Reported](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html)

**Swati Khandelwal**Nov 30, 2026Data Breach / Cloud Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgg4VFZs-B9AodfkZcWrIXqMNzrAymUhBpV3_ISWPWd0DF987B-zgYMRnQntmomihCcD4qSHByTi0hLNNeD8dlgodjol7ouXK-HWFIZET3JlspWuD5bY-n6toeptVq19M31V-ZtBeEI47On913GJOjLHvEpmzxcqHCnWfTUFvaq1fM651ezkqp0O6V-ppI/s1700-nu-rw-lo-l85-e365/easydns.jpg)

A breach at **easyDNS** has exposed the AWS keys customers stored with the Canadian domain registrar and DNS provider, along with customer contact data and password hashes from its easyMail service.

The company said it found an unauthorized login to its own AWS account last Wednesday morning, the same morning customers reported unauthorized use of their stored keys.

Anyone who keeps an AWS key in the registrar's control panel should rotate it now, and easyMail users should change their passwords. The company disclosed the breach last Thursday and posted a progress update today.

The exposed data varies by customer. It may include names, email and postal addresses, phone and fax numbers, and limited billing data. For customers on recurring billing, the billing data covers the last four card digits, the expiry date, the postal code, and the billing name, address, and phone number.

The first alarm was narrower than that. During its investigation, the company found "the breach went beyond the AWS keys," its [breach notice](https://easydns.com/blog/2026/11/27/easydns-data-breach/) says.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

"NO credit card numbers were obtained," the notice says, and control-panel passwords, REST API keys, dynamic DNS tokens, and account recovery codes and security questions were not taken either. Control-panel passwords are still being reset at next login as a precaution.

### What to Do Now

An [urgent alert](https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/) the registrar posted last Wednesday, a day before the full disclosure, carried the instruction in capitals. "PLEASE ROTATE YOUR AWS KEYS IMMEDIATELY," it said.

For affected customers, four steps follow from the company's notices and AWS's own guidance:

* Rotate any AWS key stored in the control panel: create a new key, update the applications that use it, then deactivate and delete the old one.
* Check the AWS account the key belongs to for activity you did not authorize. AWS's [incident response steps](https://repost.aws/knowledge-center/potential-account-compromise) cover reviewing CloudTrail history and IAM for new keys, roles, or policies you did not create, checking resources in every region, and reviewing billing.
* Change your easyMail password, and change it on any other service where you reused it.
* Complete the forced control-panel password reset at your next login.

The stored keys exist because of easyRoute53, which keeps DNS records in sync between the registrar and Amazon Route 53. In its custom setup, described in the [integration documentation](https://kb.easydns.com/knowledge/easyroute53/), the customer pastes an AWS access key ID and secret access key into the control panel so the service can push DNS changes into their AWS account.

A stolen key is a working credential for the customer's own AWS account until the customer revokes or rotates it. How far it reaches depends on the permissions attached to it: one scoped to Route 53 reaches DNS records, and a broader one reaches whatever else it was allowed to touch.

What was done with any misused key is the open question. The notices record customer reports of unauthorized use, and the company said last Wednesday it suspected more than one compromised key, but neither notice describes specific activity inside any customer's AWS account.

easyDNS stored easyMail password hashes as unsalted SHA-256, and its notice warned that weaker passwords may be crackable as a result.

SHA-256 is built for speed, which is the problem here. OWASP's [password storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) rules out fast hash algorithms for passwords: an attacker with a copy of the hashes can test a huge number of guesses offline. Without unique salts, precomputed guesses also work across users.

Since yesterday, easyMail passwords have been hashed with SHA-512-CRYPT using unique salts and 50,000 rounds, today's update says.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/threat-protection-d)

The new scheme protects passwords from here on. It does nothing for the copies already exposed, so the password change still stands.

The Route 53 integration has been off since last Wednesday. It was first expected back by the end of the weekend, and today's update moves the target to later in the day. The same update takes cryptocurrency payments offline until further notice.

In April, an attacker fooled the company into running a bogus account recovery and briefly hijacked eth.limo, a gateway for Ethereum Name Service domains, as described in its [April disclosure](https://easydns.com/blog/2026/04/18/we-screwed-up-and-we-own-it-the-eth-limo-shtshow-is-on-us/).

"No other customers were impacted, no easyDNS systems or data have been compromised, this incident was confined to human processes on a single account," the company said at the time.

The custom integration rests on standing keys handed to an outside company, which is the pattern AWS warns about. Its [third-party access guidance](https://docs.aws.amazon.com/wellarchitected/latest/framework/sec03-bp05.html) tells account holders to grant outside services access via IAM roles and temporary credentials rather than long-term access keys, because temporary credentials remove the standing secret that an exposed key...