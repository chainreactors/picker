---
title: NSA, CISA Urge Immediate Action on 3 Cryptographic Systems After AI Discoveries
url: https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html
source: The Hacker News
date: 2026-12-31
fetch_date: 2027-01-01T09:07:27.389566
---

# NSA, CISA Urge Immediate Action on 3 Cryptographic Systems After AI Discoveries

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

[![cybersecurity](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi8LFyS-4lUgG54DwAEPpPTQMeP9GBt6lq2HD9z6-VoPwYM3Ct_DskIgieVQS1QFJJOY666uHN6qekW2SyyPRnhe364u1BV_w7vhm9DH3D8izmfJlCrfGzDILPIK0aH7rWKwcMDo4wCMBFJHdhWlJHrD058gl4heSMzpDAlbeJDSqpZ1oRdKGeitjuYNnw5/s727-nu-rw-lo-l85-e365/tl-d.jpg)](https://thehackernews.uk/trust-agent-guide-d)

# [NSA, CISA Urge Immediate Action on 3 Cryptographic Systems After AI Discoveries](https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html)

**Swati Khandelwal**Dec 31, 2026Artificial Intelligence / Encryption

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgQbqt77OhwCGxuGimqJlbPN53vt-v2XsTxhqGXnD-Q8VLt0t56h8IKxSKkxucGI9prjoeYzuQR_8t_Hq4JPpihiyiHw9EYHum6yFeMTxHwKAAT44DcgY_CmY9vz-vlBxgzX1PInzRSIKEivj0yyTtczOT_kR3KenR1cFrxGuj6aC0bjGF8vSXSJ9UO2LE/s1700-nu-rw-lo-l85-e365/nsa-2.jpg)

The U.S. National Institute of Standards and Technology has deprecated P-256 and Ed25519, two widely used signature and key-exchange algorithms, and will disallow their use for new digital signatures and new key establishment after December 31, 2027. The cutoff comes eight years earlier than the plan the agency set on October 27.

Deprecation means the agency now advises moving off the two curves. Nothing already signed is invalidated: verifying existing signatures and recomputing keys for information that is already protected stays permitted after the cutoff as what the schedule calls legacy use.

The dates set what the agency approves under its guidelines, not a blanket legal deadline. In practice, whether they bind a given system depends on the laws, contracts, and compliance frameworks that incorporate the agency's guidance.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/frontier-security-2)

The revised [transition schedule](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition), announced yesterday, applies to every elliptic curve smaller than 384 bits. Its statuses and dates supersede the agency's earlier transition guidance.

| Effective date | Status under the schedule |
| --- | --- |
| Now | Curves under 384 bits, including P-256 and Ed25519, are deprecated. Finite-field Diffie-Hellman and MQV with FIPS 186-type parameters are disallowed. |
| After December 31, 2027 | The smaller curves are disallowed for new signatures and new key establishment. Verifying signatures and recomputing keys for protected information continues as legacy use. |
| After December 31, 2028 | RSA and curves P-384 and larger are deprecated. |
| After December 31, 2032 | Planned general disallowance of quantum-vulnerable public-key algorithms. |

Larger keys have more time. Under the [use-specific timetable](https://csrc.nist.gov/projects/crypto-transitions/timelines), P-384, P-521, Ed448 and RSA at 2048 bits or more stay acceptable through 2028, become deprecated in 2029, and are disallowed for new signatures and key establishment from 2033.

The schedule arrived with a joint statement from five agencies: the NSA, CISA, NIST, the Office of the Director of National Intelligence and the Office of the National Cyber Director. It sorts the cryptography at risk into four groups.

Three need work now: the Digital Signature Algorithm (DSA), deprecated Diffie-Hellman groups such as IKE groups 22, 23 and 24, and elliptic-curve pairing-based cryptography. The [joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) says these should be "mitigated immediately," by moving to approved cryptography, adding compensating controls or adding protective layers. DSA signing is already disallowed under the schedule.

The fourth group, prime-field elliptic-curve cryptography other than P-384 and P-521, gets the accelerated transition. The statement's examples are P-256 key exchange, P-256 signatures and Ed25519.

The agencies say the U.S. government has determined that mathematical discoveries by U.S. AI labs, which the statement calls frontier SI labs, pose a risk to some traditional public-key cryptography. Neither December statement names the labs or the findings, and neither documents an attack on a deployed system.

An [earlier warning](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html) on December 2 named no algorithms. In it, three of the same agencies assessed that recent AI advances "do not present an immediate and widespread threat" to the cryptography in use. The new statement says the government's assessment has not changed, and that the call to migrate should be treated with more urgency and priority.

NIST's announcement gives two reasons for moving the dates: continued progress toward a cryptanalytically relevant quantum computer, and the disclosed advances. The standards body says it reviewed that research and remains confident in its post-quantum cryptography (PQC) standards, the replacement algorithms designed to withstand quantum computers. Its October [transition report](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) had planned to deprecate quantum-vulnerable public-key algorithms, these curves among them, only after 2030 and to disallow them after 2035.

### What to Do Now

The statement sets the order of work.

1. Mitigate the three immediate groups first, by moving to approved algorithms or adding compensating controls and protective layers while replacements are deployed.
2. Separate the systems that create new signatures or establish new keys with P-256, Ed25519 or other small curves, which face the 2027 cutoff, from the systems that only verify existing signatures, which do not.
3. Match replacements to the task: ML-KEM for key establishment, ML-DSA or SLH-DSA for signatures. National security systems have separate direction to CNSA 2.0, with CNSA 1.0 until that is feasible.
4. Prioritize high-value assets, data that must stay confidential for years, keys that anchor trust and authentication, internet-facing systems, and deployments that take longest to change.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/executive-ir-guide)

Browser deadlines land sooner. Google plans to stop trusting certificate authority keys that use ECDSA P-256 in Chrome from March 15,...