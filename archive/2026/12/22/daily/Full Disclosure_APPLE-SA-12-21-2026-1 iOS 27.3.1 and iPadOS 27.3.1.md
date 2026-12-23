---
title: APPLE-SA-12-21-2026-1 iOS 27.3.1 and iPadOS 27.3.1
url: https://seclists.org/fulldisclosure/2026/Dec/74
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:30.995651
---

# APPLE-SA-12-21-2026-1 iOS 27.3.1 and iPadOS 27.3.1

[![](/shared/images/nst-icons.svg#menu)](#menu)
![](/shared/images/nst-icons.svg#close)
[![Home page logo](/images/sitelogo.png)](/)

[Nmap.org](https://nmap.org/)
[Npcap.com](https://npcap.com/)
[Seclists.org](https://seclists.org/)
[Sectools.org](https://sectools.org)
[Insecure.org](https://insecure.org/)

![](/shared/images/nst-icons.svg#search)

[![fulldisclosure logo](/images/fulldisclosure-logo.png)](/fulldisclosure/)

## [Full Disclosure](/fulldisclosure/) mailing list archives

[![Previous](/images/left-icon-16x16.png)](73)
[By Date](date.html#74)
[![Next](/images/right-icon-16x16.png)](75)

[![Previous](/images/left-icon-16x16.png)](59)
[By Thread](index.html#74)
[![Next](/images/right-icon-16x16.png)](60)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-21-2026-1 iOS 27.3.1 and iPadOS 27.3.1

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 21 Dec 2026 18:02:05 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-21-2026-1 iOS 27.3.1 and iPadOS 27.3.1

iOS 27.3.1 and iPadOS 27.3.1 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150281.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

boringssl
Available for: iPhone 11 and later, iPad Pro 12.9-inch 4th generation
and later, iPad Pro 11-inch 2nd generation and later, iPad Air 4th
generation and later, iPad 9th generation and later, and iPad mini 6th
generation and later
Impact: An attacker in a privileged network position may be able to
intercept network traffic
Description: A certificate validation issue was addressed with improved
certificate validation.
CVE-2026-114015: Substrate, with subsequent reports from OpenAI Codex
Security - Jeffrey Crowell, Tyler Nighswander with Anthropic Research,
Katherine Joan Leaver

MobileBackup
Available for: iPhone 11 and later, iPad Pro 12.9-inch 4th generation
and later, iPad Pro 11-inch 2nd generation and later, iPad Air 4th
generation and later, iPad 9th generation and later, and iPad mini 6th
generation and later
Impact: Processing a maliciously crafted SQLite database may lead to
arbitrary code execution. Apple is aware of a report that this issue may
have been exploited in an extremely sophisticated attack against
specific targeted individuals on versions of iOS before iOS 27.3.
Description: The issue was addressed by restricting folders where SQLite
databases are processed during backup.
CVE-2026-145459: Maddie Stone of OpenAI and Bill Marczak of The Citizen
Lab at The University of Toronto’s Munk School

WebKit
Available for: iPhone 11 and later, iPad Pro 12.9-inch 4th generation
and later, iPad Pro 11-inch 2nd generation and later, iPad Air 4th
generation and later, iPad 9th generation and later, and iPad mini 6th
generation and later
Impact: A website may be able to determine a user's IP address with
Private Relay turned on
Description: An information disclosure issue was addressed with improved
state management.
WebKit Bugzilla: 336615
CVE-2026-145443: Talal Haj Bakry and Tommy Mysk of Mysk Inc. @mysk_co

This update is available through iTunes and Software Update on your iOS
device, and will not appear in your computer's Software Update
application, or in the Apple Downloads site. Make sure you have an
Internet connection and have installed the latest version of iTunes from
https://www.apple.com/itunes/

iTunes and Software Update on the device will automatically check
Apple's update server on its weekly schedule. When an update is
detected, it is downloaded and the option to be installed is presented
to the user when the iOS device is docked. We recommend applying the
update immediately if possible. Selecting Don't Install will present the
option the next time you connect your iOS device.

The automatic update process may take up to a week depending on the
day that iTunes or the device checks for updates. You may manually
obtain the update via the Check for Updates button within iTunes, or
the Software Update on your device.

To check that the iPhone, iPod touch, or iPad has been updated:

* Navigate to Settings
* Select General
* Select About.
* The version after applying this update will be "iOS 27.3.1 and iPadOS
27.3.1".

All information is also posted on the Apple Security Releases
web site: https://support.apple.com/100100.

This message is signed with Apple's Product Security PGP key,
and details are available at:
https://www.apple.com/support/security/pgp/

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmspoKAACgkQ4Ifiq8DH
7PXE8xAAm0nl+hjI35UORjdcM8NXAllhZivaU/dxHqZRZMkOv1tlIdi1VoPMwjhR
g+pWZ0EN4RVN9HduqR+Fn0XipXEgJRQC/BcCfToWHrpKodK6FSvHH0Axe6tXkCBp
EKntlAFG7afj9PPDA9/l3m6z4MuK81YdQQdJ3vtwO0PqCstTw6IOpPZXEwrZ2cwL
6DBKZ9J4/LnAfOa7Jw+uIq6LOHrLPs37teICciIwYXfuriAWPB2vEybEA3N0UZe/
febQCXUHFMc0s2VxwGk77iRgUTmejN4Hnp1IriHj3zKqGns9Fk1Cm7Ya49VGD9AA
Fk/1iWM67mUmR0l6ppUOp+hRGif1BwcS2NEPTlYqUk3eyVBle9ODouGj9Suv2SWI
fI17yLNoeBXPHbdP+uPPPJYz02JVqAfQqYmWz+J/hGZDooRz9X9Y0edpRKb/I9v7
ytc2il/+FfWwAneDxPycDdoM8ZHmAcCbaX4ECNul2rfqixKAKRhjITQxLO6Ige6g
AqhvxA+ZllUdH9aDpI81E3v8B33SL+oH9kopMya7IxJyQuYd2Efw901VaefhtHz3
2HEZhnlknZI05/ralkb/VjcATNXMK3r/WHbhjkCM7tGP4haXRhHw05ae8fzhgppt
28iVa9+wwa23H7nJv8lY+KY7RUgez7y9LM0Z/JxcDlONhhNWGXw=
=pbi9
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](73)
[By Date](date.html#74)
[![Next](/images/right-icon-16x16.png)](75)

[![Previous](/images/left-icon-16x16.png)](59)
[By Thread](index.html#74)
[![Next](/images/right-icon-16x16.png)](60)

### Current thread:

* [APPLE-SA-12-21-2026-1 iOS 27.3.1 and iPadOS 27.3.1](59) *Apple Product Security via Fulldisclosure (Dec 21)*
  + <Possible follow-ups>
  + **APPLE-SA-12-21-2026-1 iOS 27.3.1 and iPadOS 27.3.1** *Apple Product Security via Fulldisclosure (Dec 21)*

![](/shared/images/nst-icons.svg#search)

## [Nmap Security Scanner](https://nmap.org/)

* [Ref Guide](https://nmap.org/book/man.html)* [Install Guide](https://nmap.org/book/install.html)* [Docs](https://nmap.org/docs.html)* [Download](https://nmap.org/download.html)* [Nmap OEM](https://nmap.org/oem/)

## [Npcap packet capture](https://npcap.com/)

* [User's Guide](https://npcap.com/guide/)* [API docs](https://npcap.com/guide/npcap-devguide.html#npcap-api)* [Download](https://npcap.com/#download)* [Npcap OEM](https://npcap.com/oem/)

## [Security Lists](https://seclists.org/)

* [Nmap Announce](https://seclists.org/nmap-announce/)* [Nmap Dev](https://seclists.org/nmap-dev/)* [Full Disclosure](https://seclists.org/fulldisclosure/)* [Open Source Security](https://seclists.org/oss-sec/)* [BreachExchange](https://seclists.org/dataloss/)

## [Security Tools](https://sectools.org)

* [Vuln scanners](https://sectools.org/tag/vuln-scanners/)* [Password audit](https://sectools.org/tag/pass-audit/)* [Web scanners](https://sectools.org/tag/web-scanners/)* [Wireless](https://sectools.org/tag/wireless/)* [Exploitation](https://sectools.org/tag/sploits/)

## [About](https://insecure.org/)

* [About/Contact](https://insecure.org/fyodor/)* [Privacy](https://insecure.org/privacy.html)* [Advertising](https://insecure.org/advertising.html)* [Nmap Public Source License](https://nmap.org/npsl/)

[![](/shared/images/nst-icons.svg#twitter)](https://twitter.com/nmap "Visit us on Twitter")
[![](/shared/images/nst-icons.svg#facebook)](https://facebook.com/nmap "Visit us on Facebook")
[![](/shared/images/nst-icons.svg#github)](https://github.com/nmap/ "Visit us on Github")
[![](/shared/images/nst-icons.svg#reddit)](https://reddit.com/r/nmap/ "Discuss Nmap on Reddit")