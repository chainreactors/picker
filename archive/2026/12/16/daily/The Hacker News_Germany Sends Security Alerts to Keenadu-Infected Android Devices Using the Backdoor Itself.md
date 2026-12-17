---
title: Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself
url: https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html
source: The Hacker News
date: 2026-12-16
fetch_date: 2026-12-17T07:59:34.001817
---

# Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself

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

# [Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html)

**Swati Khandelwal**Dec 16, 2026Mobile Security / Malware

[![](data:image/png;base64...)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhMNIKsQhDTBTXvkjeRrwjB1ck4STFE_OFaTrIaBLU7aCP6LmUbb7F663JFcrjZQ4k8kQtqgHadsKnZHjrWo2GLeqrsRrgqanuXoFFTFSwsVEwNT7CHGoHeg6lGQbm_kxalhdK3XKZlGFtaI0S8VYPr4H_CD9el8QjfzqRZSP3fTqtMLUMNBYzQjkl_MIU/s1700-nu-rw-lo-l85-e365/germany-malware.jpg)

Germany's Federal Office for Information Security (BSI) has begun displaying a warning on the screens of Android devices infected with **Keenadu**, a backdoor that ships from the factory in the firmware and preinstalled apps of low-cost tablets.

The agency said it sends commands to the malware itself, over connections it has rerouted to its own servers, and the malware draws the warning on the screen.

The notices began appearing today. The agency says it has never before warned users directly on their devices, and it has not said how many devices the notice has reached. The warning also removes nothing: an infected device still needs a clean firmware update.

The genuine notice asks for nothing. It needs no tap on a link, no password, and no banking details, and a pop-up that asks for any of those is not the agency's.

In its English version, the banner opens with the words "Potential malware has been detected on this device!", according to the [notification code](https://github.com/BSI-Bund/keenadu-notification) the agency has published. It cannot be closed for 15 seconds, and once it is closed a reminder stays in the status bar, in German or English depending on the device's language.

Its [botnet profile](https://www.bsi.bund.de/DE/Themen/Verbraucherinnen-und-Verbraucher/Cyber-Sicherheitslage/Methoden-der-Cyber-Kriminalitaet/Botnetze/Steckbriefe-aktueller-Botnetze/Steckbriefe/Keenadu/keenadu_node.html) for Keenadu lists the steps to take and says the warning returns while the infection lasts, at the earliest 8 hours after the last one.

Until a warned device gets clean firmware, it should not be used for passwords, banking, or anything else sensitive.

The operation behind the warning began in May. Under Section 16 of the BSI Act, the BSI ordered German internet providers to reroute traffic between infected devices and the operators' control servers to servers operated by the agency, a technique called sinkholing.

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/network-defense-dd)

The attackers can no longer reach those devices or push new malware over those connections, the agency said in its [press release](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/260316_BSI_informiert_Betroffene_Keenadu.html). Contact attempts that land in the sinkhole are routed to the devices' internet providers, which notify their customers.

The federal data protection commissioner (BfDI) approved the measure, stating in an [approval notice](https://www.bfdi.bund.de/SharedDocs/Kurzmeldungen/DE/2026/27_BSI_Keenadu.html) that the malware can steal data and secretly enable cameras and microphones.

Deutsche Telekom Security GmbH is supporting the operation, and displaying the notice involves no access to the data stored on a device, according to the agency. The sinkhole keeps connection records, including device details the malware itself sends, and deletes them after up to 3 months.

The agency used the same technique in the [BADBOX takedown](https://thehackernews.com/2024/12/germany-disrupts-badbox-malware-on.html) of December 2024, cutting at least 30,000 devices in Germany that had shipped with that malware off from their operators and urging their owners to disconnect them.

Keenadu came to light in a [February disclosure](https://thehackernews.com/2026/02/keenadu-firmware-backdoor-infects.html) by Kaspersky, which believes the code was planted during the firmware build process as part of a supply-chain attack. Some infected firmware carried valid signatures and reached devices through over-the-air updates.

The code injects itself into Zygote, the process that starts every Android app, so a copy of the malware runs inside each app on the device. That position gives its operators what the researchers called "virtually unrestricted control over the victim's device." So far, it has mostly been used for advertising fraud and redirecting searches to engines controlled by the attackers.

The company said in a November [telemetry report](https://securelist.com/how-to-protect-against-preinstalled-android-malware/122093/) that it found Keenadu on more than 220,000 devices in the first ten months of 2026. The figure comes from its own detections and is not a count of devices the German operation has reached.

A [separate analysis](https://www.sophos.com/en-us/blog/android-devices-ship-with-firmware-level-malware) by Sophos counted more than 500 compromised Android devices across nearly 50 low-cost models in 40 countries as of March 4. Its detections found the backdoor in the system launcher apps of models from brands such as BLU and Ulefone.

None of these repairs an infected device. Keenadu sits in the firmware, where antivirus scans and factory resets do not reach it, the agency says. The infected system library cannot be removed with Android's standard tools, according to the February [technical analysis](https://securelist.com/keenadu-android-backdoor/118913/).

[![Cybersecurity](data:image/png;base64...)](https://thehackernews.uk/incident-response-help-1)

A tablet that shows no warning is not proven clean either: the notice reaches only devices whose malware actually contacts the rerouted servers.

For a device that shows the warning, or a model an owner suspects, the agency's advice is to:

* Turn off Wi-Fi and mobile data.
* Enter no passwords, banking details, or other sensitive information on the device.
* As...