---
title: Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One
url: https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html
source: The Hacker News
date: 2026-12-29
fetch_date: 2026-12-30T08:53:23.915938
---

# Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One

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

# [Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One](https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html)

**Swati Khandelwal**Dec 29, 2026Supply Chain Security / Data Breach

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjxdcNf5raE8fE6NEBNbUtPdpUXfeihYJwFnwnFrtWiyjtJC5LBveaBrhPFjw2y2q3wj3miQBQ6UIxCNCtuMleaFDm8kVQY-q_YOp7gRg8Iu0jBvUiODR9qDXMfFyXJVU0WOjWx4wb54b5V7xb3Xi3B7XJ5qRlgNLuNFkyD7XddJnry-WbXSaYljp4hg4A/s1700-nu-rw-lo-l85-e365/green.png)

**Lantern**, a nonprofit VPN built to get around internet censorship, kept signing the Android app on its own download channel with a key exposed in its December breach.

A test build released on Sunday still carries that signature, a check by The Hacker News confirmed today. There is no public evidence that anyone has used the key to push a fake update.

The developers left the key in place on purpose. An installed copy of the app accepts an update only if it is signed with the certificate it already trusts, so a new key would cut those users off from updates until a separate migration teaches installed apps to accept it. No such migration has shipped.

The choice matters most to people who install the app from lantern.io or GitHub because Google Play is blocked where they live. The developers have moved their Google Play uploads to a new key. That change covers Play submissions only.

Google Play rejected a test bundle signed with the old key. The developers wrote that the [signing change](https://github.com/getlantern/lantern/pull/9435) was merged last week, and since last Wednesday, Play has accepted their uploads only under the replacement key. A beta released the next day carried the new build setup.

That reset does not touch what Play users already run. Apps delivered through Google Play are signed by a separate key that Google itself holds, as its [signing documentation](https://developer.android.com/studio/publish/app-signing) explains, and the developers' records do not place that key in the breach.

The APK files served for direct download kept their key. "The release key was exposed too," a maintainer wrote, and the merged change leaves it in place while new build checks make sure each file carries the key its channel requires.

The published records name no exposed signing key for the Windows, macOS or iOS builds.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The Hacker News today downloaded Sunday's beta and a production release from before December from the project's GitHub page. Both carry one signing certificate, and the updater's code on the current main branch still requires exactly that certificate.

Privacy Affairs, a privacy research site that reported on the breach yesterday, found the same old signature on Sunday's beta in its own check.

Whoever holds the exposed key can sign an app installed via direct download, which would be accepted as a valid update. Using it would also take away the ability to deliver that file to a phone.

The storage behind the downloads was one such path for a time. Until December 19, the lantern.io file bucket accepted writes from anyone; a maintainer wrote in the [storage record](https://github.com/getlantern/lantern/pull/9430), reasoning from an access log that shows an anonymous caller replacing the bucket's access policy that day.

Nothing in that record ties the caller to the December intruder, and no altered installer has been identified. Checking the files served while the bucket was open is on the developers' follow-up list.

Privacy Affairs downloaded the eight current installers from the project's site yesterday and found them identical to the GitHub copies, [installer checks](https://www.privacyaffairs.com/lantern-vpn-data-breach/) it says cannot show what the storage served earlier.

Attacks on software publishers' release and signing systems have run through December. HashiCorp [restricted new releases](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html) after a December 5 attack pushed credential-stealing code into its repositories, and last week a leaked Adoptium key was used to sign an [altered listing](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html) for its Temurin Java builds that pointed users at a changed download address.

### What Direct-Download Users Can Do

While the old key remains in use, the safest thing a user can control is where the app comes from.

* Get the app and its updates only from an official place: Google Play where it is reachable, lantern.io, or the project's GitHub releases.
* Do not install an APK offered in chat, by mail or on a file-sharing site, even if the phone accepts it as an update. In June a [fake Lantern site](https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html) served the real installer bundled with a backdoor.
* Treat a passing signature check as weak proof for now. A build signed with the old key can be the real thing, and a fake could carry the same signature.
* No migration for installed copies has been published, so an uninstall and reinstall is not a documented fix.

The two other signing keys the intruder reached have been replaced.

The key signing the project's Linux package repositories sat in a production credential store that the intruder read. It was replaced last week in two steps, recorded in the [key cutover](https://github.com/getlantern/lantern-server-manager/pull/38): server manager version 0.0.29 shipped a keyring trusting the old key and the new one, and version 0.0.30 dropped the old key once the repository host switched signers.

Operators can compare fingerprints: the old key is `65085BD7D5B3F8290135E474F7A793EC618353C8` and the replacement is `B927BC784C25B8F47643797F9808A54C5E6EF7A6`. A server still trusting only the old key already fails apt updates, and the documented fix is `curl -fsSL https://a...