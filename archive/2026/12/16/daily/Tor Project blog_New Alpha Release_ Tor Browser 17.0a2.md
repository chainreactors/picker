---
title: New Alpha Release: Tor Browser 17.0a2
url: https://blog.torproject.org/new-alpha-release-tor-browser-170a2/
source: Tor Project blog
date: 2026-12-16
fetch_date: 2026-12-17T07:59:38.295087
---

# New Alpha Release: Tor Browser 17.0a2

[![Tor Blog](/static/images/logo.png)](/)

* [About](https://www.torproject.org/about/history/)
* [Support](https://support.torproject.org/)
* [Community](https://community.torproject.org/)
* [Forum](https://forum.torproject.org/)
* [Donate](https://donate.torproject.org/)
* [ ]

# New Alpha Release: Tor Browser 17.0a2

by [pierov](/author/pierov)
| December 16, 2026

![](/new-alpha-release-tor-browser-170a2/lead.png)

Tor Browser 17.0a2 is now available from the [Tor Browser download page](https://download.torproject.org/) and also from our [distribution directory](https://www.torproject.org/dist/torbrowser/17.0a2/).

â ï¸ **Reminder**: The Tor Browser Alpha release-channel is for [testing only](https://community.torproject.org/user-research/become-tester/). As such, Tor Browser Alpha is not intended for general use because it is more likely to include bugs affecting usability, security, and privacy.

Moreover, Tor Browser Alphas are now based on Firefox's betas. Please read more about this important change in the [Future of Tor Browser Alpha](https://blog.torproject.org/future-of-tor-browser-alpha/) blog post.

If you are an at-risk user, require strong anonymity, or just want a reliably-working browser, please stick with the [stable release channel](https://www.torproject.org/download/).

**Notice**: this Tor Browser version is based on Firefox 156.0a1, which is not Firefox's last version.
Therefore, it contains known bugs, including security ones, that have already been patched upstream.

We are actively working to rebase the browser and bring it upâtoâdate with the most recent Firefox version.
Nevertheless, we have chosen to release this interim build so that we can identify any regressions early and enable testing of our new developments.

This release was particularly challenging due to the arbitrary APK size limit the Play Store enforces on us.
Right after the rebase, 158.0a1-based Tor Browser grew more than 2MB compared to 156.0a1. For reference, Google's threshold is 100MB.

We had to get creative, and had the idea to disable WebGPU at build time, since we consider it is a feature we are unlikely to enable, due to its fingerprintability surface.
This alone reduced `libxul.so` by 3.4MB (2.5MB after compression).

## The circuit display arrives on Android

A first version of the circuit display has finally arrived to Android as well, offering even more functionalities than the desktop version: it includes already a view of Conflux circuits.
However, we are still working to arrive to the definitive design.

In particular, we cannot show the region of a relay yet because we do not include GeoIP databases due to the aforementioned size limit.
We are working on a way to download them from our servers over the Tor network after the bootstrap.

## User's contributions

We would like to thank @Noino for their contribution on [tor-browser-build#41949](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/work_items/41949).
This fix will help to build the browser to verify its reproducibility also on machines with a limited amount of memory.

If you find a bug or have a suggestion for how we could improve this release, [please let us know](https://support.torproject.org/misc/bug-or-feedback/).

## Full changelog

The [full changelog](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/raw/main/projects/browser/Bundle-Data/Docs-TBB/ChangeLog.txt) since Tor Browser 17.0a1 is:

* All Platforms
  + Updated NoScript to 13.6.40.90201984
  + Updated Tor to 0.4.9.18
  + Updated OpenSSL to 3.5.10
  + [Bug tor-browser#45461](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45461): TorProcess passes bare IPv6 hosts to tor as host:port
  + [Bug tor-browser#45469](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45469): Create an XPCOM TorProvider interface
  + [Bug tor-browser#45532](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45532): Oxidize TorProcess
  + [Bug tor-browser#45536](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45536): Disable the AIWindow manifest
  + [Bug tor-browser#45550](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45550): Use URI\_CAN\_LOAD\_IN\_PRIVILEGEDABOUT\_PROCESS in about:torconnect
  + [Bug tor-browser#45552](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45552): Drop unused and/or unmaintained tools
  + [Bug tor-browser#45553](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45553): Move remaining .properties to standard locations
  + [Bug tor-browser#45563](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45563): Remove default SOCKS flags from TorProcess.sys.mjs
  + [Bug tor-browser#45570](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45570): test\_socks\_listeners fails on Windows
  + [Bug tor-browser#45580](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45580): Backport Bug 2074237: fog's metrics.rs take a long time to build
* Windows + macOS + Linux
  + Updated Firefox to 158.0a1
* Android
  + Updated GeckoView to 158.0a1
  + [Bug tor-browser#44637](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/44637): Display conflux circuits in Android circuit display
  + [Bug tor-browser#45498](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45498): Intermittent crash after bootstrap on Android
  + [Bug tor-browser#45581](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45581): Add a build-time flag to disable WebGPU on Android
  + [Bug tor-browser#45589](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45589): Screen rapidly flashes (very fast) after loading webpage
  + [Bug tor-browser-build#41968](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41968): 158.0a1-based Android exceeds the play store threshold
* Build System
  + All Platforms
    - [Bug tor-browser-build#41927](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41927): Update toolchains for 158
    - [Bug tor-browser-build#41949](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41949): RBM\_NUM\_PROCS should be used for linker concurrency in projects/rust
    - [Bug tor-browser-build#41954](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41954): Make list\_toolchain\_updates check for gcc/libstdc++ version
    - [Bug tor-browser-build#41957](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41957): Remove Henry from authorized tag signers
    - [Bug tor-browser-build#41958](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41958): Update the download URLs on the blog template
  + Windows + macOS + Linux
    - [Bug tor-browser-build#41961](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41961): Move remaining .properties to standard locations
  + Windows + Linux + Android
    - Updated Go to 1.27.5
  + Linux
    - [Bug tor-browser-build#41951](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41951): We need autoconf 2.70 to build tor
  + Android
    - [Bug tor-browser#45548](https://gitlab.torproject.org/tpo/applications/tor-browser/-/issues/45548): geckoview 158 build error: Unresolved reference 'ic\_onboarding\_search\_widget'
    - [Bug tor-browser-build#41966](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41966): Gradle does not need to be built in a container
    - [Bug tor-browser-build#41969](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41969): Generate and upload debug symbols to the Play Store
    - [Bug tor-browser-build#41970](https://gitlab.torproject.org/tpo/applications/tor-browser-build/-/issues/41970): Disable relay support on Android builds

* [applications](/category/applications)
* [releas...