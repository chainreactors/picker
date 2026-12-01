---
title: Osservatorio Nessuno
url: https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/?ref=404media.co
source: Over Security
date: 2026-11-30
fetch_date: 2026-12-01T18:17:00.651877
---

# Osservatorio Nessuno

[Skip to main content](#main-content)
[ ]

[![logo-osservatorio-nessuno](/imgs/logo.svg)
Osservatorio Nessuno](/)

* Association
  Association
  + [About](/association "About")
  + [Network](/network "Network")
  + [Events](/events "Events")
  + [Press](/press "Press")
  + [Contacts](/contacts "Contacts")
  + [Donate](/donate "Donate")
* Infrastructure
  Infrastructure
  + [Tor Nodes](/tor "Tor Nodes")
* Surveillance
  Surveillance
  + [Digital Surveillance](/surveillance "Digital Surveillance")
  + [Nascondino](/nascondino "Nascondino")
  + [Bugbane](https://bugbane.org "Bugbane")
* Advocacy
  Advocacy
  + [Appeals](/appeals "Appeals")
* [News](/blog)
* en
  en
  + [it](/it/blog/2026/11/ultramob-un-framework-spyware-per-android-e-ios/ "it")

Menu

# UltraMob: Android and iOS Spyware framework.

*30 November 2026* -
[Surveillance](/categories/research/)

*If you are an activist or journalist concerned about the security of your devices, [contact us](/contacts/).*

We have analyzed a previously unknown Android and iOS spyware, and the phishing campaign distributing it to Italian users. We named the spyware “**UltraMob**” and analyzed Android version **2.9.1** and iOS versions from **1.1.4** to **1.1.7**. At the time of discovery, the iOS version was still available on Apple’s App Store. We link part of the infrastructure to **Robco SpA**, a previously unknown Italian spyware vendor, and to two related companies: **Makrovision Srl**, already operating in the surveillance sector, and **MKV Srls**, now terminated but likely used to pass the App Store developer verification.

## The Spyware Infrastructure [#](#the-spyware-infrastructure)

The infrastructure is composed of several domains and subdomains, most of them hosted on the same dedicated server at the Italian provider Aruba, with IP `80.211.135.203`.

| Domain Name | First Seen |
| --- | --- |
| `lycamobile.supportassistances[.]com` | 2026-05-22 |
| `vodafone.supportassistances[.]com` | 2026-05-09 |
| `tim.supportassistances[.]com` | 2025-11-14 |
| `verymobile.supportassistances[.]com` | 2025-11-29 |
| `kenamobile.supportassistances[.]com` | 2026-06-25 |
| `windtre.supportassistances[.]com` | 2025-11-14 |
| `ior.supportassistances[.]com` | 2026-04-02 |
| `lotto.supportassistances[.]com` | 2026-10-16 |
| `configios.supportassistances[.]com` | 2026-01-24 |
| `support-connect.mobassistance[.]com` | 2025-10-15 |
| `supports.mobassistance[.]com` | 2025-11-01 |
| `support.mobassistance[.]com` | 2025-12-14 |
| `supportdev.mobassistance[.]com` | 2025-12-14 |
| `support-connect-pa2.mobassistance.com` | 2026-11-03 |
| `supports-pa2.mobassistance.com` | 2026-11-03 |
| `traefik.robcospa[.]com` | 2025-10-14 |
| `ultra-proxied.ultra-cl-test.robcospa[.]com` | 2025-10-14 |
| `minio-api.ultra-cl-test.robcospa[.]com` | 2025-11-08 |
| `*.ultra-pa1.robcospa.com` | 2026-09-13 |
| `*.ultra-cl.robcospa.com` | 2026-06-25 |
| `storage-api.ultra-pa2.robcospa.com` | 2026-11-03 |
| `magazzino.robcospa.com` | 2026-11-03 |
| `fleetdm.robcospa[.]com` | 2025-11-08 |

(Source: <https://www.virustotal.com/gui/ip-address/80.211.135.203/relations> and <https://crt.sh/>)

The infrastructure is divided into two main parts:

1. The phishing infrastructure
2. The spyware infrastructure, which we analyze later in this post

### Phishing pretexts [#](#phishing-pretexts)

The phishing infrastructure is made of multiple websites, one for each of several Italian mobile operators (MNOs and MVNOs): Very Mobile, TIM, Vodafone, WindTre, Lyca Mobile, and Kena Mobile.
Every website is a clone of the legitimate support page, with two extra buttons: **Download Smart Scan** and **Install Smart Scan**.

![VeryMobile Phishing Page](/blog/2026-11-30-ultramob-spyware-2_hu_8ad9a3a0c4def6d3.webp)

VeryMobile Phishing Page

Both buttons perform the same action: downloading an APK file containing the Android spyware. For example, the Very Mobile page served the `APKDIR/SupportoVery.apk` file.

During our research, we were able to download only one Android sample (the one branded as Very Mobile), while the other phishing websites returned 404 errors.

The phishing infrastructure also includes three outliers.
The `ior` subdomain mimics the [Istituto Ortopedico Rizzoli](https://www.ior.it) medical records page. The website is a very sensitive target since IOR is a **National Health Service** institution that handles sensitive data. The phishing page displays an image guiding the user through the installation of the spyware. The spyware uses GDPR consent and medical data sharing consent as a pretext to ask the user for sensitive privileges.

![IOR Spyware Installation Guide](/blog/2026-11-30-ultramob-spyware-3_hu_4836f45f92a8604e.webp)

IOR Spyware Installation Guide

The `lotto` subdomain mimics [Lotto Italia](https://www.lotto-italia.it/lotto), the Italian website for the Lotto games. This is one of the latest additions to the phishing infrastructure, being deployed a little before Halloween 2026. The phishing page is heavily AI-generated and contains Halloween-themed gambling games. The visitors are pushed into installing the spyware application with the pretext of winning up to 1000 *Amazon Gift Cards* of 50â¬ each.

![Lotto Website AI comments](/blog/2026-11-30-ultramob-spyware-16_hu_a620bae507e74dc0.webp)

Lotto Website AI comments

![Lotto Game User Interface](/blog/2026-11-30-ultramob-spyware-15_hu_5b819eab939c64bb.webp)

Lotto Game User Interface

Finally, the `configios` subdomain returns a JSON containing a flag indicating whether a “Pro” version is available and the URL of a signed [iOS Shortcut](https://support.apple.com/guide/shortcuts/welcome/ios):

```
{
	"ProAvailable": false,
	"ShortcutURL": "https://www.icloud.com/shortcuts/8ef457964cad4e30a662a83c576b6c3e"
}
```

## The iOS Spyware [#](#the-ios-spyware)

By downloading the Shortcut in binary plist format and decoding it, we were able to analyze its inner workings.

The Shortcut’s behavior is as follows:

![Shortcut flow diagram](/blog/2026-11-30-ultramob-spyware-12.svg)

Shortcut flow diagram

We first searched Apple’s App Store for an app with the `com.mkv.MobAssistance` bundle ID and found an app called [MySupport](https://apps.apple.com/it/app/mysupport/id6744459741).

![MySupport app on the App Store](/blog/2026-11-30-ultramob-spyware-4_hu_c21097b9ba72afb.webp)

MySupport app on the App Store

From the App Store changelog we can see that the spyware is under active development:

| Version | Release Date |
| --- | --- |
| 1.0.2 | 2nd April 2026 |
| 1.0.3 | 26th May 2026 |
| 1.0.4 | 29th June 2026 |
| 1.1.0 | 20th July 2026 |
| 1.1.1 | 3rd August 2026 |
| 1.1.2 | 24th August 2026 |
| 1.1.3 | 29th August 2026 |
| 1.1.4 | 4th September 2026 |
| 1.1.5 | 15th September 2026 |
| 1.1.6 | 19th September 2026 |
| 1.1.7 | 30th September 2026 |

**The application poses as a legitimate tool to test cell tower reachability for various Italian operators.**

We downloaded the app on a jailbroken phone to dump the decrypted `.ipa` file, and started analyzing it. From the App Store screenshots the application *might* seem innocuous; however, the agent is only armed after the Shortcut is executed, and a “Pro” code redeemed.

In particular, the `GetNearestTowerCell` intent reads a single string parameter and compares it with an XOR-encrypted value, which decrypts to `5G`, as expected from the Shortcut.
If the input string is equal to `5G`, two values are returned. The first is decrypted and then Base64-encoded: after decryption it is equal to `https://support-connect.mobassistance[.]com/v1/checkUpdate`, the spyware C2 backend. The second contains a `deviceID` encrypted with a public RSA key.

This encrypted `deviceID` is the value used in the `curVer` HTTP header, and permanently identifies the affected device.

However, by default the `deviceID` is empty, and a request to the C2 URL returns a boolean `false`, halting the Shortcut execution.

### The activation [#](#the-activation)

As anticipated, the app...