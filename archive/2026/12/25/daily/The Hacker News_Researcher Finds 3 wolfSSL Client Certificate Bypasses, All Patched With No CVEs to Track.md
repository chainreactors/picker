---
title: Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track
url: https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html
source: The Hacker News
date: 2026-12-25
fetch_date: 2026-12-26T07:58:40.279698
---

# Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track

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

# [Researcher Finds 3 wolfSSL Client Certificate Bypasses, All Patched With No CVEs to Track](https://thehackernews.com/2026/12/researcher-finds-3-wolfssl-client.html)

**Swati Khandelwal**Dec 25, 2026Vulnerability / Web Server Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgffQPfSQJTRJFaTYC76SEjUnAO5U5pSOooDAzcM9lVDpc4NR1dLnLFt1jUW1yGvCumPT0wN0tzyh40Er5X4C8Ps9NaaLbO8MxMZj80J_PXPs5bndpCa-KqiOCsuso7fHkUB92fsKfO8iTwAruXixPrZN9g9mMYbUvQTNDNnGOm4RnbVt74HfniVDAJUso/s1700-nu-rw-lo-l85-e365/wolfssl.jpg)

An nginx server that rejected a client's certificate accepted the same client's next request, because the failed first attempt had changed which certificate authorities the server trusted.

The result, disclosed this week by security researcher **Abhinav Agarwal**, is one of three ways he found to get past client certificate authentication in **wolfSSL**, a TLS library that servers and embedded devices use in place of OpenSSL.

Client certificate authentication, often called mutual TLS or mTLS, requires a server to verify every connecting client against a list of trusted certificate issuers. In his tests, each of the three flaws allowed a client who should have failed that check to get through.

Two of the flaws were fixed in wolfSSL 5.9.4, dated September 25, and the third in 5.9.6 last week, according to his report. A review by The Hacker News of the project's release notes, changelog, and advisory index found no dedicated CVE identifier for any of the three, so a team that tracks wolfSSL fixes by CVE would not learn that client authentication was affected.

Agarwal described the three bypasses in a [disclosure post](https://seclists.org/oss-sec/2026/q4/1329) to the oss-security mailing list, with results from nginx 1.28.1 built against wolfSSL and configured with ssl\_verify\_client on, the setting that requires and verifies a client certificate.

That verification is off by default, per the [nginx documentation](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_verify_client), and the project publishes [integration patches](https://github.com/wolfSSL/wolfssl-nginx) to build nginx using the library instead of OpenSSL.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

In the first case, a certificate authority sent by the client stayed trusted after a failed connection until the server's worker process was replaced, the post says. On wolfSSL 5.9.4, the server answered that client's next request with HTTP 200 and recorded the verification as a success. On 5.9.6, both requests returned 400.

In the second, certificates from the server's own chain counted as trusted issuers for clients. In the test, a client certificate issued under that unintended trust was accepted on 5.9.2 and rejected on 5.9.4.

In the third, a session resumed under TLS 1.3 accepted a client's identity without proof that the client held the matching key. A request on 5.9.2 went through as another user, and on 5.9.4 the resumed handshake failed.

The results come from one tested integration.

No independent confirmation or reports of attacks had surfaced by publication, and the post says nothing about nginx built with OpenSSL.

### What Affected Teams Should Do

The report gives these ranges, and the code changes behind the two 5.9.4 fixes appear in the [5.9.4 release notes](https://github.com/wolfSSL/wolfssl/releases/tag/v5.9.4-stable) as certificate parsing and handshake fixes.

| Reported flaw | wolfSSL releases affected | First fixed release |
| --- | --- | --- |
| A certificate authority sent by the client stayed trusted | 4.2.0 to 5.9.4 | 5.9.6 |
| The server's own chain certificates counted as trusted client issuers | 3.11.0 to 5.9.2 | 5.9.4 |
| A resumed TLS 1.3 session accepted an unproven client identity | 5.2.0 to 5.9.2 | 5.9.4 |

1. Find the services where wolfSSL checks client certificates. Confirm the library, version, and build from deployment records or the supplier, because an nginx version on its own does not show exposure.
2. Move those services to [wolfSSL 5.9.6](https://github.com/wolfSSL/wolfssl/releases/tag/v5.9.6-stable) or a build that contains all three changes. A stock 5.9.4 build still carries the trust flaw the report describes.
3. Rebuild applications and container images that link wolfSSL statically, then restart the services so that old worker processes exit.

Security fixes go to the current and the immediately prior stable release under the project's support policy. Older branches get fixes only under commercial support.

The project's code history explains the chain fix: a [chain-handling change](https://github.com/wolfSSL/wolfssl/pull/11305) in 5.9.4 keeps the certificates a server presents as its own chain out of the trust store. The report ties the resumption bypass to a set of [handshake fixes](https://github.com/wolfSSL/wolfssl/pull/11458) in the same release, which among other changes stopped connections that use a pre-shared key from accepting certificate messages.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-breach-aid-gif3)

The post points to a separate [trust-store change](https://github.com/wolfSSL/wolfssl/pull/11110) for the trust flaw. It limits a certificate authority waived by an application's verify callback to that one certificate exchange, instead of adding it to the shared certificate manager. That change is not named in the 5.9.6 release notes or changelog, and its presence in the release rests on the researcher's before-and-after test.

wolfSSL, the company behind the library, decides CVE assignment itself. Its [security policy](https://github.com/wolfSSL/wolfssl/blob/master/SECURITY-POLICY.md) says it files CVEs for defects with meaningful security impact on realistic deployments, and it treats a reporter's proposed severity as input rather than a final answer.

The 5.9.4 and 5.9.6 notes list 11 and 19 CVEs, and none describes these three be...