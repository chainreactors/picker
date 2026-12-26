---
title: iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap
url: https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html
source: The Hacker News
date: 2026-12-25
fetch_date: 2026-12-26T07:58:40.392627
---

# iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap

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

# [iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap](https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html)

**Swati Khandelwal**Dec 25, 2026Mobile Security / Wireless Security

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEipJvg9ggeYUo1SSVDPKswXUZ1WUXkFghf4rViix2nxDVCGORDjIODzJeDMGQEXSrekAgRXq683Ty0iEfpZ1kC4gYpmFwu4zW8cLoD_5h7ZYx2MSjaCXRnAu3QU7NEZ1PeVFWinpe6DiBMA8jC7_93Iyzjk8vLns0kVOvjP-G4Erx-wabVujz7AWXKX72g/s1700-nu-rw-lo-l85-e365/iphone-drop.jpg)

A certificate flaw in iOS let a nearby attacker pose as an iPhone's owner via AirDrop and push a file that opened without a tap, even on phones set to receive only from contacts, security firm **Calif** reported yesterday.

Apple fixed the flaw, tracked as **CVE-2026-114015**, on Monday in iOS 27.3.1. The advisory that accompanied the fix described only a risk of traffic interception.

Research by the firm's **Stefan Esser** found the flaw also broke the identity check in AirDrop's TLS handshake, removing the prompt that normally lets a recipient decline a file.

Impersonating an owner required proximity, an iPhone with AirDrop enabled, and two records tied to the owner's Apple Account: the account certificate and a signed validation record. The owner's private key was not needed, he said.

AirDrop treats the two cases differently. A transfer from a saved contact shows a prompt the recipient must tap to accept, while a file sent between devices signed in to the same Apple Account is accepted automatically, according to the company's own [AirDrop documentation](https://support.apple.com/en-in/guide/iphone/-iphcd8b9f0af/ios). A sender accepted as the owner gets that automatic path, and a contact's request still shows the normal prompt, the research found.

The needed records are not hard to get. A saved contact can collect a phone's certificate and validation record during AirDrop's discovery step, with nothing shown on screen, and material from any other device on the same account works too.

The bug itself lies in Apple's build of BoringSSL, an open-source TLS library. A certificate that failed to parse was silently dropped, and the next certificate in line was treated as the real one, so a broken leaf certificate followed by the owner's genuine records passed the check, according to the firm's [technical analysis](https://calif.io/research/airdrop). The fix listed in Monday's [security advisory](https://support.apple.com/en-us/150281) makes that parse failure fatal.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The upstream library is not affected. Its maintainers said in a [BoringSSL advisory](https://boringssl.googlesource.com/boringssl/%2B/refs/heads/main/docs/advisories/2026-12-21.md) that the defect sits only in this build and that other software using the library needs no action.

In the [GitHub advisory](https://github.com/advisories/GHSA-94qc-mq7w-44rx) database, the flaw carries a CVSS score of 8.1. That rating covers the certificate issue itself, not any AirDrop attack built on it.

Calif demonstrated the attack on an iPhone 18 Pro running iOS 27.3 with AirDrop set to Contacts Only: a laptop posing as the owner sent a PDF, and the phone accepted and opened it. An iPhone 15 Pro on iOS 27.2.1 also accepted and opened the same-account file automatically.

Published unified log entries back the consent bypass: on iOS 27.3 the error Failed to extract certificate #0 is followed by Found same account match, an accepted transfer and an app opening the file. On a patched phone, the same error results in a fatal TLS alert, and the forged identity is rejected.

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhGCRb7gqXlFFuM3Dy0OIM8m46707G99OmgQzEoOXY2hRItBlRjPCb7_VHTI4du0i6oKfxqnUZvUZTr753yjI8FDBM22kiWc88-y1_6snon4Y-wB83WSY-Ct2I5SggtW7d-FmsBbbLyXkE16Wt6h6cauhcyHNtIhOEsTA8HYzJEs7KZf8fQDykmdrq6cyI/s1700-nu-rw-lo-l85-e365/tls-bug.png)

The firm says the opened PDF was only the first step, and that three further exploits, one in the PDF viewer, a sandbox escape and a kernel exploit, then took control of the test phone. It has withheld all three, the logs stop at the file opening, and the takeover has not been independently verified.

A video the firm posted on November 3 had already shown an iPhone 18 Pro with Lockdown Mode on being compromised through a PDF sent over AirDrop, with no details released at the time. The certificate flaw itself drew little attention on this front: it shipped in the same round of [December patches](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html) that made news for an exploited MobileBackup flaw, and its advisory said nothing about AirDrop.

Installing the update closes the impersonation route, but not every route. An iPhone's AirDrop private key is an RSA key readable by the sharingd process and not stored in the Secure Enclave, so an attacker who has already compromised one device on an Apple Account can copy it, according to the research.

That path does not rely on the certificate flaw, and the update does not close it, the report says. In the firm's test, stolen credentials got a PDF accepted and opened on a phone running iOS 27.3.1. A stolen validation record keeps working for 30 days, and no limit was found on requesting new ones.

Esser also says a separate bug, unrelated to TLS, lets a nearby stranger trigger the same no-tap delivery on iOS 27.3.1, and that the team is "reporting it to Apple and will write about it once it's fixed." No further details have been disclosed.

Lockdown Mode blocked automatic acceptance during testing and displayed a prompt, though the forged sender still appeared to be trusted.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-assistance-gif2)

Calif recommends updating every device signed in to the same Apple Account, not just the ph...