---
title: Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution Flaws
url: https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html
source: The Hacker News
date: 2026-12-10
fetch_date: 2026-12-11T17:21:11.798952
---

# Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution Flaws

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

# [Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution Flaws](https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html)

**Swati Khandelwal**Dec 10, 2026Software Security / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhN9cRaTx6vh_JP_bITu2uULVkXBLwy4Xb7a3ako_88v6p3hXJdGyFaI7o2WO8PmmIqjscywldQtvceCcNC8y24M1CWPDSXGA9K-1zZpWWCshN-FYm-fw59LSOSLoW6CJvVbjNsKjcCe9y1yBg57PtPFkueYQVdfwqtjaFIy2WPbkCYDoRXxQqcrAkhQ7I/s1700-nu-rw-lo-l85-e365/pythin-json.jpg)

Unpatched flaws in **orjson**, a widely used JSON library for Python, can let attackers run their own code and change what applications read from the JSON they parse, the security firm Trail of Bits and OpenAI said today.

The attacks work when an application serializes or parses data that an attacker can influence, and both teams demonstrated them in testing. No fixed orjson release exists, and the researchers recommend moving to another JSON library.

In one demonstration, a validly signed login token (a JWT) was read as a non-administrator's token in Python's standard json module and as an administrator's token in orjson.

The attacker has to control the name of one field inside the token and hold a valid token for it. The signature is not broken or forged. The researchers traced that behavior to a cache orjson keeps for keys it has deserialized, which uses a weak hash and persists across operations.

One request can overwrite cached keys so that a later, unrelated request is misread, including a request from another user, they said. The flaw is tracked as CVE-2026-111182, and its CVE record, published today, lists orjson 2.0.10 through 3.13.0 as affected.

Three of the flaws are heap buffer overflows in the serializer: deeply nested arrays, NumPy number arrays, and lists that mix strings with numbers can each overflow an output buffer during orjson.dumps() calls, according to the teams' [research disclosure](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/) and the CVE records. The results range from a crash to data from an earlier request leaking into returned JSON and, with a suitable heap layout, attacker code execution.

The disclosure calls the flaws "a severe risk," and the CERT Coordination Center (CERT/CC), which covered the nested-array and NumPy overflows in a [vulnerability note](https://kb.cert.org/vuls/id/691395) earlier this week, said the reporter "has also demonstrated the potential for remote code execution."

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

A fifth issue is a use-after-free read: an application that mistakenly passes an already released memoryview to orjson.loads() can crash or leak another request's data, according to its CVE record.

orjson was downloaded more than 238 million times in the past month, according to [download statistics](https://pypistats.org/packages/orjson) from PyPI Stats. The figure counts download events, not installations. The researchers count about 3,000 packages that depend on orjson directly and about 17,000 that depend on it indirectly.

Every published range runs through 3.13.0, the current release from October 7. By flaw, the records and the note list:

* Parser key substitution, CVE-2026-111182: 2.0.10 through 3.13.0
* Nested-array serializer overflow: 3.10.6 through 3.13.0, plus 3.8.4 through 3.8.9 on macOS and glibc Linux, 3.8.4 through 3.8.6 on musl Linux, and 3.8.4 and 3.8.6 on Windows
* NumPy serializer overflow: described in the vulnerability note, no published version range
* Mixed-array serializer overflow, CVE-2026-111186: 3.12.0 and 3.13.0
* Memoryview use-after-free read, CVE-2026-111189: 3.5.0 through 3.13.0

Older releases may also be affected, the researchers say, and downgrading is not a workaround.

The note VU#691395 tracks the nested-array and NumPy overflows as CVE-2026-120505 and CVE-2026-120506, but the published records do not align with it. The nested-array flaw's published [CVE record](https://osv.dev/vulnerability/CVE-2026-120506) carries the second identifier, the note assigns that flaw the first, and the record behind the other identifier is still an empty reserved entry.

The other three records were published today through OpenAI's CVE numbering authority.

The first report went to orjson's maintainer on August 6, according to the disclosure timeline. Seth Larson of the Python Software Foundation, who helped coordinate, received the maintainer's one reply on August 26, and it did not confirm the issues. A November 17 disclosure deadline passed with no further response.

The coordination center notified the maintainer separately on October 19 and says it received no response at all. During the disclosure period, two releases shipped without fixes, 3.12.0 on August 14 and 3.13.0 on October 7. The project accepts no public issues or pull requests, its documentation says.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/hack-response-help-2)

The researchers recommend moving JSON handling for untrusted data to Python's built-in json module or to pydantic\_core where those fit. For teams that cannot switch quickly, Trail of Bits published meteorjson, a [temporary fork](https://github.com/trailofbits/meteorjson/) that keeps the orjson 3.13 API and that the firm says fixes the reported flaws.

Their migration advice:

1. Find orjson in manifests, lockfiles and container images, including transitive dependencies pulled in by other packages.
2. Move parsing and serializing of untrusted data to the replacement library, and test, since return types and behavior differ.
3. Where the switch must wait, use the fork. Its optional compatibility hook redirects orjson imports, but it can fail if orjson loads first, and it does not remove the original package.

Security fixes for the fork are promised only through May 31, 2027, with no guarantee after that, and the au...