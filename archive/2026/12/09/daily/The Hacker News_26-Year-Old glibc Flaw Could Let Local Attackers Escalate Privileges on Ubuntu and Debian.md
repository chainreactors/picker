---
title: 26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian
url: https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html
source: The Hacker News
date: 2026-12-09
fetch_date: 2026-12-10T16:07:39.293393
---

# 26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian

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

# [26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian](https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html)

**Swati Khandelwal**Dec 09, 2026Linux / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiJAhYLzBQVYDWFr8f2uJpzJcTiruzZ3BmpluViBYqkJESxSsMtOVTPiJURZ9YIMVctlztWFsd_RkoSJrmsnrkZHjuG4H7BBBKCfXyFSrC31fl_nqkNxhadRQK2Ss082peYqDiQ_7t4yDTOQhutZZ69gX7SwdCksTPjlPssqVIW4txMDEHChYDx8H-WLabN/s1700-nu-rw-lo-l85-e365/ubuntu-bug.jpg)

A flaw in the GNU C Library (glibc) that has existed since November 2000 could allow a local attacker to gain elevated privileges through setuid programs, the library's maintainers disclosed yesterday.

glibc ships with major Linux distributions, and fixed packages are already out for Ubuntu and Debian. Tracked as **CVE-2026-136270** (CVSS score: 7.8), the issue affects glibc versions 2.2 through 2.44.

The library fails to remove the OUTPUT\_CHARSET environment variable from the environment passed to programs that Linux runs in secure-execution mode (AT\_SECURE). Setuid binaries are the familiar example: they run with their owner's privileges instead of the user's.

To exploit the flaw, an attacker must already have access to the machine, control a program's environment, and be able to run standard setuid programs. Because the flaw is in glibc itself, distributions built on a different C library, such as Alpine Linux with musl, are not affected unless they also install the vulnerable library.

It carries the highest severity score of the four flaws the project disclosed in a set of [security advisories](https://www.openwall.com/lists/oss-security/2026/12/08/8), and is credited to **Ozgun Kultekin** of Wakefield, a company that finds and patches software vulnerabilities.

The earliest affected release, glibc 2.2, is dated November 10, 2000. That makes the vulnerable code roughly 26 years old, a measure of how long the flaw has existed in released versions, not of how long known attacks have existed.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

Ubuntu published a [security notice](https://ubuntu.com/security/notices/USN-9730-1) the same day with fixed libc6 packages for four releases, and said a standard system update applies the changes. Debian has shipped fixes for two of its releases through a [Debian advisory](https://security-tracker.debian.org/tracker/DSA-6693-1) and an [LTS update](https://security-tracker.debian.org/tracker/DLA-4975-1):

* **Ubuntu 26.10**: libc6 2.44-1ubuntu2.2
* **Ubuntu 26.04 LTS**: libc6 2.43-2ubuntu2.8
* **Ubuntu 24.04 LTS**: libc6 2.39-0ubuntu8.13
* **Ubuntu 22.04 LTS**: libc6 2.35-0ubuntu3.19
* **Debian 13 (trixie)**: glibc 2.41-12+deb13u6
* **Debian 12 (bookworm)**: glibc 2.36-9+deb12u15

As of publication, Debian's testing branch, forky, was still listed as vulnerable in its [package tracker](https://security-tracker.debian.org/tracker/source-package/glibc), and Ubuntu's older releases, including 20.04 and 18.04 LTS, were marked as needing evaluation on the distribution's [CVE page](https://ubuntu.com/security/CVE-2026-136270). A fixed Debian source package has been accepted into unstable.

Upstream, the fix is committed for the next glibc release, 2.45. The distribution packages carry it as a backport, so an installed glibc version below 2.45 does not by itself mean a system is vulnerable.

Security company **Corgea**, which published a [technical analysis](https://corgea.com/research/cve-2026-136270-glibc-output-charset-setuid-format-string-december-2026) of the flaw, advises rebooting after the update because running processes keep the old library loaded. For systems that cannot update yet, its fallback is to run untrusted CI jobs in containers or virtual machines that have no setuid binaries.

The bug sits in how glibc handles translated text. OUTPUT\_CHARSET selects the character encoding for translated messages, and in affected versions a value set by the user survives into secure-execution programs.

Corgea's tests show how the injection works: converting two katakana characters to the ISO-2022-JP encoding produced bytes that read as %s%s, and a test snippet that passed the converted text to printf consumed two injected arguments.

The tests did not include an actual attack: no setuid program was targeted, and "We found no public exploit," the firm said. The technique also needs a translated message to reach printf as a format string, and an OUTPUT\_CHARSET that is not ASCII-compatible.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

No public reports of the flaw being exploited in the wild had surfaced as of publication. It was also absent from CISA's Known Exploited Vulnerabilities catalog, the U.S. government's list of flaws known to have been exploited.

In October 2023, a different glibc flaw, called [Looney Tunables](https://thehackernews.com/2023/10/looney-tunables-new-linux-flaw-enables.html) (CVE-2023-4911), exposed major Linux distributions to local privilege escalation through another environment variable, GLIBC\_TUNABLES, in the library's dynamic loader.

### Three More glibc Flaws Disclosed

The advisories cover three more vulnerabilities, and none of them is addressed by this week's Ubuntu and Debian updates.

CVE-2026-146837 (CVSS score: 7.0) lets an attacker who can set the LANG variable make a program load a message catalog from an arbitrary path through the catopen() function, which can crash the program or possibly run code with its privileges. The path does not work against setuid or setgid programs, and the flaw goes back to glibc 2.0.

CVE-2026-146838 (CVSS score: 7.4) is a buffer overflow in wide-character conversion that only applies to the CP1255 encoding, which a single locale uses. CVE-2026-145112 (CVSS score: 3.7) is a double free in the regular-expression code that triggers only when a memo...