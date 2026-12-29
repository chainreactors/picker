---
title: Vim Flaw Can Run Commands When Users Open a Text File Despite Strict Modeline Checks
url: https://thehackernews.com/2026/12/vim-flaw-can-run-commands-when-users.html
source: The Hacker News
date: 2026-12-28
fetch_date: 2026-12-29T09:00:07.576483
---

# Vim Flaw Can Run Commands When Users Open a Text File Despite Strict Modeline Checks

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

# [Vim Flaw Can Run Commands When Users Open a Text File Despite Strict Modeline Checks](https://thehackernews.com/2026/12/vim-flaw-can-run-commands-when-users.html)

**Swati Khandelwal**Dec 28, 2026Linux / Vulnerability

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgBf4yl7tEDVuJ6kiXrXE9FJ6OxfF2g01HpacuiQSUe0NJAgMB2Ib8YxO5e0NJn2cve3nmYBE8t2CouITcoRYX6YTRT0Kk-Lp4vsbpRm1SnAm2jkaTxNN8ciEyB34r5BewXeL-_bJalUPGfH3zJez6BqMd1jLAGvHrg3zHJ_92C4uVtTphyphenhyphenijVXdfnbCl0/s1700-nu-rw-lo-l85-e365/vim-linux.jpg)

Opening a specially crafted text file in a vulnerable version of terminal **Vim** can run operating system commands with the privileges of the person who opened it, the Vim project warned yesterday.

The editor's strict modeline setting, which limits what a file is allowed to change, does not prevent it. Patch 9.2.1608 fixes the flaw.

The flaw, tracked as **CVE-2026-160591** and rated 8.5 (High) on the CVSS scale, affects every Vim version before 9.2.1608 when the editor runs in a terminal on a Unix-like system. Vim's graphical version is not affected.

Modelines are lines inside a text file that tell Vim how to display or edit that file, and the editor reads them by default for every user except root. The attack also needs a terminal that answers a query Vim sends automatically, and a victim who does nothing more than open the file.

The strict setting, called `'modelinestrict'` and on by default, limits modelines to a fixed list of allowed options. Terminal key codes were never checked against that list, even though Vim's own documentation says they cannot be set from a modeline at all.

A crafted file could therefore redefine what the bytes coming back from the terminal mean. When the terminal answers the editor's startup query for the cursor position, a vulnerable Vim reads the reply as typed keys that run a command chosen by the file's author. The same trick works with the replies a terminal sends when its window gains or loses focus, which exposes an editor that is already running.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The project closed the hole in [patch 9.2.1608](https://github.com/vim/vim/commit/d94aed75ce6b32b93d5f76e8a748ae1fd93ef268), which rejects any attempt to set a key code from a modeline or inside the sandbox, as described in its [security advisory](https://github.com/vim/vim/security/advisories/GHSA-f7c2-f595-5frh). It is the only High-severity item among the six security fixes in yesterday's [fix announcement](https://openwall.com/lists/oss-security/2026/12/27/2).

Turning off modelines is not a complete defense either. The same gap existed in Vim's sandbox, so commands in a crafted tags file, an index used to jump through source code, could run even with modelines switched off.

Defaults also vary between builds. Debian's packaged Vim switches modelines off through its system-wide vimrc, a decision its [packaging note](https://sources.debian.org/patches/vim/2%3A9.1.1230-2%2Bdeb13u2/) records, though that setting does not close the tags file route.

What to do now:

1. Update. Patch 9.2.1608 fixes this flaw, and 9.2.1611 or later, the last of the six patches, includes the whole batch. On distributions, check the vendor advisory for these CVE identifiers, because packages can carry the fixes under older version numbers. Alpine's edge repository already ships 9.2.1611-r0 with all six.
2. Check what a session uses. The command `:set modeline? modelines? modelinestrict?` shows the values in effect, and putting `:verbose` in front also shows where a setting was last changed, unless it was typed by hand. Both commands are described in Vim's [option reference](https://vimhelp.org/options.txt.html). These checks describe the configuration, not whether the build is patched.
3. Until the editor is updated, avoid opening untrusted files, and untrusted projects' tags files, in terminal Vim.

No public report of attacks using the flaw had appeared by publication time, and the advisory does not mention any.

Vim's modeline protections have now failed twice this year: an [earlier modeline bypass](https://openwall.com/lists/oss-security/2026/03/31/14), disclosed on March 31 and fixed in 9.2.0276, also let a crafted file run commands, as did [the 2019 flaw](https://thehackernews.com/2019/06/linux-vim-vulnerability.html) that affected both Vim and Neovim.

The project credits raster0x2a for the report and notes it was submitted with AI assistance. The fix commit itself carries an `Assisted-by: Claude` line.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/data-leak-support-gif1)

The other five flaws fixed in the same batch have different triggers, and opening an ordinary text file does not set them off.

| First fixed in | CVE | Severity | Triggered by |
| --- | --- | --- | --- |
| 9.2.1606 | CVE-2026-160590 | Medium | Code injection when opening a Ruby file |
| 9.2.1607 | CVE-2026-160589 | Medium | Code injection when opening a cucumber feature file |
| 9.2.1608 | CVE-2026-160591 | High | Key codes set from a modeline (this flaw) |
| 9.2.1609 | CVE-2026-160592 | Medium | Command execution through backticks in a directory name |
| 9.2.1610 | CVE-2026-160593 | Medium | Command injection through remote and marked file names in netrw |
| 9.2.1611 | CVE-2026-160641 | Medium | Code execution through the gf command on a crafted Vim import line |

Found this article interesting? Follow us on [Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ), [Twitter](https://twitter.com/thehackersnews) and [LinkedIn](https://www.linkedin.com/company/thehackernews/) to read more exclusive content we post.

SHARE
[**](#link_share)
[**](#link_share)
[**](#link_share)
**

[**Tweet](#link_share)

[**Share](#link_share)

[**Share](#link_share)

**Share

**
[**Share on Facebook](#link_share)
[**Share on Twitter](#link_share...