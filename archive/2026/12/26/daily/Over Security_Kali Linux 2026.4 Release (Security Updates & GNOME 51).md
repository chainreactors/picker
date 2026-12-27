---
title: Kali Linux 2026.4 Release (Security Updates & GNOME 51)
url: https://www.kali.org/blog/kali-linux-2026.4-release/
source: Over Security
date: 2026-12-26
fetch_date: 2026-12-27T07:57:31.420469
---

# Kali Linux 2026.4 Release (Security Updates & GNOME 51)

* [Get Kali](https://www.kali.org/get-kali/)
* [Blog](https://www.kali.org/blog/)
* Documentation

  [Documentation Pages](https://www.kali.org/docs/)
  [Tools Documentation](https://www.kali.org/tools/)
  [Frequently Asked Questions](https://www.kali.org/faq/)
  [Known Issues](https://bugs.kali.org/search.php?project_id=1&category_id[]=General%20Bug&category_id[]=Kali%20Package%20Bug&category_id[]=Kali%20Package%20Improvement&status[]=30&status[]=40&status[]=50&sticky=on&sort=id%2Clast_updated&dir=DESC%2CDESC&hide_status=-2&match_type=0)
* Community

  [Community Support](https://www.kali.org/community/)
  [Forums](https://forums.kali.org/)
  [Discord](https://discord.kali.org/)
  [Join Newsletter](https://www.kali.org/newsletter/)
  [Mirror Location](https://http.kali.org/README?mirrorlist)
  [Get Involved](https://www.kali.org/docs/community/contribute/)
* [Courses](https://learn.offsec.com/level-20-promo?utm_source=kali&utm_medium=web&utm_campaign=menu?utm_source=kali&utm_medium=web&utm_campaign=menu)
* Developers

  [Git Repositories](https://gitlab.com/kalilinux)
  [Packages](https://pkg.kali.org/)
  [Auto Package Test](https://autopkgtest.kali.org/)
  [Bug Tracker](https://bugs.kali.org/)
  [Kali NetHunter Stats](https://nethunter.kali.org/)
* About

  [Kali Linux Overview](https://www.kali.org/features/)
  [Press Pack](https://gitlab.com/kalilinux/documentation/press-pack/-/archive/main/press-pack-main.zip)
  [Wallpapers](https://www.kali.org/wallpapers/)
  [Kali Swag Store](https://offsec.usa.dowlis.com/kali/view-all.html)
  [Meet The Kali Team](https://www.kali.org/about-us/)
  [Partnerships](https://www.kali.org/partnerships/)
  [Contact Us](https://www.kali.org/contact/)

LIGHT
[ ] DARK

![](https://www.kali.org/blog/kali-linux-2026.4-release/images/banner-2026.4-release.jpg)
Thursday, 24 December 2026

# Kali Linux 2026.4 Release (Security Updates & GNOME 51)

Table of Contents

* [Ongoing Stream of Security Updates](#ongoing-stream-of-security-updates)
* [GNOME 51](#gnome-51)
  + [GNOME Apps Menu](#gnome-apps-menu)
* [New Kernel for the Raspberry Pi](#new-kernel-for-the-raspberry-pi)
* [New Tools in Kali](#new-tools-in-kali)
* [Kali NetHunter Updates](#kali-nethunter-updates)
  + [Round UI On Wear OS](#round-ui-on-wear-os)
  + [Kali NetHunter Podcast](#kali-nethunter-podcast)
  + [New Ways Of Wireless Injection](#new-ways-of-wireless-injection)
  + [New Kernels](#new-kernels)
* [Kali Website Updates](#kali-website-updates)
* [Community Shout-Outs](#community-shout-outs)
* [Get Kali Linux 2026.4](#get-kali-linux-20264)

Just in before we break up for the holidays, Kali 2026.4 is here to close out the year. It’s mostly package updates this time, but there are still a few new things to unwrap!

The summary of the [changelog](https://bugs.kali.org/changelog_page.php) since the [2026.3 release from October](https://www.kali.org/blog/kali-linux-2026.3-release/) is:

* **[Security Updates](#ongoing-stream-of-security-updates)** - Keeping your Kali protected
* **[GNOME 51](#gnome-51)** - Plus the top panel has a new look!
* **[New Kernel for the Raspberry Pi](#new-kernel-for-the-raspberry-pi)** - Latest available on the 6.12 branch
* **[New Tools](#new-tools-in-kali)** - As always, various new tools added & updated *(5 new this time!)*

---

## Ongoing Stream of Security Updates

Kali is a [rolling release](https://www.kali.org/docs/general-use/kali-branches/) based on [Debian testing](https://www.kali.org/docs/policy/kali-linux-relationship-with-debian/), which means it receives a constant stream of updates from Debian. These days, that includes a lot of important security updates for major components of the system. So we are happy to say that **we have the latest for packages** such as [`ruby3.3`](https://pkg.kali.org/pkg/ruby-defaults), [`libseccomp`](https://pkg.kali.org/pkg/libseccomp), [`xrdp`](https://pkg.kali.org/pkg/xrdp), [`lightdm`](https://pkg.kali.org/pkg/lightdm), [`nodejs`](https://pkg.kali.org/pkg/nodejs), `openjdk-*`, [`php8.4`](https://pkg.kali.org/pkg/php8.4), [`rails`](https://pkg.kali.org/pkg/rails), [`nginx`](https://pkg.kali.org/pkg/nginx), the [kernel](https://pkg.kali.org/pkg/linux) and *so much more*.

What’s a bit puzzling is that we have started to receive bug reports asking *“when will Kali get the latest version of package X or Y, in order to fix all those many CVEs?”*. It’s nice to see that people care, but at the same time these bug reports are obviously written by bots…

Just to clarify, in case anyone’s reading: **Kali gets updates from Debian, and that’s where the security updates come from**. **If it’s not fixed in Debian then it’s not fixed in Kali**. When it’s fixed in Debian, and reaches Debian testing, it enters the [Kali QA pipeline](http://autopkgtest.kali.org/). Packages [can get stuck](https://repo.kali.org/britney/excuses.html) in the queue for a while, but we keep an eye on those important security updates, and make sure that they reach Kali rolling as soon as possible. With all that said, we can miss things, so those bug reports are not entirely pointless. If you think something needs an important update, do not hesitate to ask on the [bug tracker](https://bugs.kali.org/).

## GNOME 51

[![Kali 2026.4 GNOME 51](images/kali-gnome-51.png)](https://www.kali.org/blog/kali-linux-2026.4-release/images/kali-gnome-51.png)

With this release, we are updating GNOME to version 51, bringing another round of performance improvements and quality-of-life changes to the Kali desktop.

The desktop **compositor has received several optimizations**, providing **smoother animations** even under heavy system load. Screen recording has also been improved by reducing unnecessary buffer copying, and the **screenshot tool now allows precise area selection using keyboard controls** - particularly useful when documenting findings during security assessments.

There are also some noteworthy improvements for networking and remote access:

* Network settings now allow configuring DNS search domains
* Remote Login now supports socket-activated SSH servers
* GNOME Remote Desktop introduces smart card redirection and Kerberos authentication
* Support for legacy WEP wireless security has been removed from GNOME’s network settings

The **file manager has also received several improvements**, including **better responsiveness when working with large directories**, improved file selection behavior, and clearer visual indicators for read-only and inaccessible folders.

For those interested in digital forensics and OSINT, the **image viewer now exposes additional image metadata**, including camera equipment, software, authorship, and copyright information.

You can read more about all the changes in the [GNOME 51 release announcement](https://release.gnome.org/51/).

### GNOME Apps Menu

The top panel **apps menu in GNOME Shell has been completely redesigned**, now featuring a cleaner layout with icons for each category and subcategory. Subcategories are now visible within their corresponding categories, making it easier to find the tool you need, and discover related ones along the way.

[![Kali GNOME App Menu](images/kali-gnome-apps-menu.png)](https://www.kali.org/blog/kali-linux-2026.4-release/images/kali-gnome-apps-menu.png)

## New Kernel for the Raspberry Pi

For this release, we updated the [Raspberry Pi kernel](https://pkg.kali.org/pkg/linux-rpi) to the **latest available on the 6.12 branch**, jumping from 6.12.34 to 6.12.119. We also **updated the DKMS drivers** ([broadcom](https://pkg.kali.org/pkg/brcmfmac-nexmon-dkms) & [realtek](https://pkg.kali.org/pkg/realtek-rtl88xxau-dkms)) accordingly, so hopefully it goes smoothly for everyone.

For a bit of background: the Kali kernel is based on the Raspberry Pi OS kernel, on top of which we apply a few Kali-specific patches. Next year, we will consider updating to the 6.18 branch, the main challenge being, as always, fixing the DKMS drivers *(unless we decide to let them go)*.

A ...