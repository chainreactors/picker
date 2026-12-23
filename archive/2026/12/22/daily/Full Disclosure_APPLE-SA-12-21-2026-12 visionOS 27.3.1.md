---
title: APPLE-SA-12-21-2026-12 visionOS 27.3.1
url: https://seclists.org/fulldisclosure/2026/Dec/70
source: Full Disclosure
date: 2026-12-22
fetch_date: 2026-12-23T08:03:31.859429
---

# APPLE-SA-12-21-2026-12 visionOS 27.3.1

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

[![Previous](/images/left-icon-16x16.png)](69)
[By Date](date.html#70)
[![Next](/images/right-icon-16x16.png)](71)

[![Previous](/images/left-icon-16x16.png)](69)
[By Thread](index.html#70)
[![Next](/images/right-icon-16x16.png)](71)

![](/shared/images/nst-icons.svg#search)

# APPLE-SA-12-21-2026-12 visionOS 27.3.1

---

*From*: Apple Product Security via Fulldisclosure <fulldisclosure () seclists org>
*Date*: Mon, 21 Dec 2026 17:57:51 -0500

---

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

APPLE-SA-12-21-2026-12 visionOS 27.3.1

visionOS 27.3.1 addresses the following issues.
Information about the security content is also available at
https://support.apple.com/150292.

Apple maintains a Security Releases page at
https://support.apple.com/100100 which lists recent
software updates with security advisories.

boringssl
Available for: Apple Vision Pro (all models)
Impact: An attacker in a privileged network position may be able to
intercept network traffic
Description: A certificate validation issue was addressed with improved
certificate validation.
CVE-2026-114015: Substrate, with subsequent reports from OpenAI Codex
Security - Jeffrey Crowell, Tyler Nighswander with Anthropic Research,
Katherine Joan Leaver

WebKit
Available for: Apple Vision Pro (all models)
Impact: A website may be able to determine a user's IP address with
Private Relay turned on
Description: An information disclosure issue was addressed with improved
state management.
WebKit Bugzilla: 336615
CVE-2026-145443: Talal Haj Bakry and Tommy Mysk of Mysk Inc. @mysk_co

Instructions on how to update visionOS are available
at https://support.apple.com/kb/HT214009

To check the software version on your Apple Vision Pro,
open the Settings app and choose General > About.

All information is also posted on the Apple Security Releases
web site: https://support.apple.com/100100.

This message is signed with Apple's Product Security PGP key,
and details are available at:
https://www.apple.com/support/security/pgp/

-----BEGIN PGP SIGNATURE-----

iQIzBAEBCAAdFiEEhjkl+zMLNwFiCT1o4Ifiq8DH7PUFAmspocIACgkQ4Ifiq8DH
7PVeNQ//dWRWStRR4sTujF2tPLKs7FknXr1/CsDlMbCBvXSOLwp2Jl056Zr6hTLG
/KlCzYUY4BW4Rh34lYFgIUqsmpcefIHj32cJeXcKs4BRC0DVZ/iXTd2TBdc3gNu7
NlqJ0pfDex8N580IYNkQtg6hU5wt5ss7XVMcQ1Xvhv1N7k4k4NWeBq2BGsZys+2r
U4oWRkItmeXOqniQ9TpwqWNx7+0ZaWUN14+vWzHSuylr3AzpWZM4htlhkWfGtZUJ
GvK/r0vo+/iXswc+mhLhXBRYGRjvtwhsBnsX0wlzQq3Mw4zLHn8a4+IZAb0A8Qor
Y6hnBMXA9kcCQNVh3qUqH9Ph4ikCGE9SitpgAXBRNhpTVHgAIZLnr2IhOYpVp8UR
hs41Wz6UehMdvtH3K3+MQeX9OkFNFZGYZVob+RNVYAQxe7w9yXfERxLeDRFZVANn
WUo8q0jq2P4FrWKCd3Y3Z2SH5A6G32zlrtNcUQbGfbVw7JZYnZEgWRCu6XMwxR2j
uXMcfURNIgACHovOH/41EIp2ttlgQwRUeLxOaog/8FlHBscJq0NvSM7RSLcV7K+/
OfHjcuOf3NWMEdSUMSHx8rpqXqV5X/kkL7q2EpRdChmqY2nT/q6m4RbbfTfPygU+
nnSYGQPd1x4BIRv5u/QehL0a3ogY3h5TGRoRU4x9nukOK6Fly1o=
=yq1r
-----END PGP SIGNATURE-----

_______________________________________________
Sent through the Full Disclosure mailing list
https://nmap.org/mailman/listinfo/fulldisclosure
Web Archives & RSS: https://seclists.org/fulldisclosure/
```

---

[![Previous](/images/left-icon-16x16.png)](69)
[By Date](date.html#70)
[![Next](/images/right-icon-16x16.png)](71)

[![Previous](/images/left-icon-16x16.png)](69)
[By Thread](index.html#70)
[![Next](/images/right-icon-16x16.png)](71)

### Current thread:

* **APPLE-SA-12-21-2026-12 visionOS 27.3.1** *Apple Product Security via Fulldisclosure (Dec 21)*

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