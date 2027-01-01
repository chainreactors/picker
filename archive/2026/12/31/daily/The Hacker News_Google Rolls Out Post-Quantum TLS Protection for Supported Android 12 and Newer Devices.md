---
title: Google Rolls Out Post-Quantum TLS Protection for Supported Android 12 and Newer Devices
url: https://thehackernews.com/2026/12/google-rolls-out-post-quantum-tls.html
source: The Hacker News
date: 2026-12-31
fetch_date: 2027-01-01T09:07:27.266633
---

# Google Rolls Out Post-Quantum TLS Protection for Supported Android 12 and Newer Devices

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

# [Google Rolls Out Post-Quantum TLS Protection for Supported Android 12 and Newer Devices](https://thehackernews.com/2026/12/google-rolls-out-post-quantum-tls.html)

**Ravie Lakshmanan**Dec 31, 2026Mobile Security / Cryptography

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj4kBDc1L0uVWQcckRU5kBguwkkiYcZHGaSCRpElmkmdkR9wgzD6qlUCFQywVDQEdlSbVqZCtrNrU_56KmizjvaPNDdcYMEyj8mrPWDcGX8FFi3UglUdw-KV67l33U6pnZz3F_YaiQGCoFNyfw_ymU4lA0sAE6_SGGXOofoq64aVHcZlGMUKrs11rDhzcGJ/s1700-nu-rw-lo-l85-e365/android-google.jpg)

Google has [announced](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era) that it's upgrading Android's network stack to be quantum-resistant to combat the threat posed by the advent of a future quantum computer.

To that end, the tech giant said it's rolling out hybrid post-quantum key exchange X25519MLKEM768, which pairs classical X25519 with NIST's ML-KEM-768, as the preferred TLS 1.3 key exchange mechanism on supported Android 12 and higher devices through January 2027.

In scenarios where the hybrid mechanism cannot be negotiated, Android will fallback to traditional algorithms in the following order -

* P-384
* X25519
* P-256

"Enabling hybrid key exchange (X25519MLKEM768) helps protect confidentiality, while adding ML-DSA support prepares Android for quantum-resistant authentication," Bram Bonné, Sebastian Poreba, and Shuaibo Huang from the Android team said.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/frontier-security-2)

"Android will also fall back to stronger classical policies, preferring P-384 and distrusting P-256 public CA roots and intermediates, as a safety net for servers that don't yet support post-quantum cryptography."

Google also said it's phasing out trust in public P-256 Certificate Authority (CA) root and intermediate certificates using ECDSA P-256 shortly after [Chrome's transition](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html), which is scheduled to take effect on March 15, 2027.

Furthermore, the Mountain View-based company said it intends to add support for private ML-DSA trust anchors in early 2027, and a post-quantum trust store based on Merkle Tree Certificates ([MTCs](https://thehackernews.com/2026/03/google-develops-merkle-tree.html)) later in the year.

The shift is in [response](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html) to [growing concerns](https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html) that mathematical discoveries by U.S. frontier artificial intelligence (AI) labs could [pose a risk](https://thehackernews.com/2026/12/google-bans-use-of-gemini-to-crack.html) to some traditional public key cryptography, [prompting](https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html) the U.S. and U.K. governments to [advise organizations](https://www.ncsc.gov.uk/news/statement-on-algorithms-requiring-post-quantum-cryptography-migration) to migrate to post-quantum cryptography from the following algorithms on an accelerated timeline to secure against harvest-now, decrypt-later (HNDL) attacks -

* DSA (Digital Signature Algorithm)
* Deprecated Diffie-Hellman groups (such as IKE groups 22, 23 and 24)
* Elliptic Curve Pairing-based cryptography
* Cryptography based on Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)

"Of the above, DSA, the deprecated Diffie-Hellman groups, and pairing-based cryptography are the most vulnerable and should be mitigated immediately by configuring or updating to approved cryptography, implementing other compensating controls which eliminate exposure to adversary attack, and/or adding layers of protection until full configuration or updates can be implemented," U.S. federal agencies [said](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/).

"High-value assets and related systems should be prioritized over other assets, assuming algorithms and exposure are the same. Along with algorithm brittleness and system value, prioritization should account for confidentiality risks to long-term sensitive data, keys underpinning trust infrastructure and authentication, exposure to adversarial attack."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/executive-ir-guide)

Google is urging app developers to [prepare for the transition](https://blog.google/security/post-quantum-security-on-android/) by -

* Verifying that their servers, CDNs, load balancers, and TLS-terminating endpoints are RFC 9846 (TLS 1.3) compliant and correctly handle multi-packet TLS ClientHello messages.
* Checking whether the servers and firewalls correctly support changing key exchange groups and signature algorithms. The default key exchange mechanism order in [Conscrypt](https://source.android.com/docs/core/ota/modular-system/conscrypt), Android's security module that [validates](https://blog.nviso.eu/2025/06/05/intercepting-traffic-on-android-with-mainline-and-conscrypt/) the TLS certificates of HTTPS connections, is planned to change from X25519, P-256, P-384 to X25519MLKEM768, P-384, X25519, P-256 in January 2027.
* Ensuring that server certificate chains don't rely on ECDSA P-256 public CA certificates (root or intermediate), and migrating to P-384 ECDSA or RSA chains.
* Avoiding static certificate or root pinning that blocks CA rotation or future MTCs.
* Enrolling a test device in the Google system services public beta and testing TLS changes in January ahead of broad rollout.
* Working with backend and CDN owners to deploy X25519MLKEM768 key exchange.
* Prioritizing HttpEngine or clients using Android's default TLS configuration (such as OkHttp) and avoiding custom SSLSocketFactory / X509TrustManager overrides, or other customizations to algorithms used for key exchange or authenti...