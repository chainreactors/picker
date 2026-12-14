---
title: Pirate Bay IP Profiling Study Relies on Third-Party Child Abuse Labels
url: https://torrentfreak.com/pirate-bay-ip-profiling-study-relies-on-third-party-child-abuse-labels/
source: TorrentFreak
date: 2026-12-13
fetch_date: 2026-12-14T16:31:05.748899
---

# Pirate Bay IP Profiling Study Relies on Third-Party Child Abuse Labels

[![](https://torrentfreak.com/wp-content/themes/torrentfreak/build/assets/img/logo.svg)](/)

![](https://torrentfreak.com/wp-content/themes/torrentfreak/build/assets/img/search.svg)

* News
  + [Piracy](https://torrentfreak.com/category/piracy/)
  + [Piracy Research](https://torrentfreak.com/category/research/)
  + [Law and Politics](https://torrentfreak.com/category/law-politics/)
  + [Lawsuits](https://torrentfreak.com/category/lawsuits/)
  + [Anti-Piracy](https://torrentfreak.com/category/anti-piracy/)
  + [Technology](https://torrentfreak.com/category/technology/)
* [Contact](https://torrentfreak.com/contact/)
* [Subscribe](https://torrentfreak.com/subscriptions/)

![](https://torrentfreak.com/wp-content/themes/torrentfreak/build/assets/img/x.svg)

# Pirate Bay IP Profiling Study Relies on Third-Party Child Abuse Labels

today by
[Ernesto Van der Sar](https://torrentfreak.com/author/ernesto/)

[Home](https://torrentfreak.com "Go to TorrentFreak.") > [Piracy Research](https://torrentfreak.com/category/research/ "Go to the Piracy Research category archives.") >

Researchers at Tilburg University examined 60,369 IP addresses from popular Pirate Bay torrents to test whether public torrent data can help profile high-risk users. To flag IPs linked to child exploitation material, the study relied on labels from a third-party torrent lookup site. While the research shows that torrent data can be useful for investigators, the CEM labels and flagged IP addresses in this study warrant some nuance.

![tpb research](https://torrentfreak.com/images/tpb-research-300x242.jpeg)File-sharers who join a swarm reveal their IP address to everyone else who is downloading or sharing the same file.

This openness is part of the protocol’s design. Copyright holders have used it for years to track alleged pirates, and some services make the data searchable for everyone.

One of these is [I Know What You Download](https://iknowwhatyoudownload.com/) (I Know), which lets visitors look up the torrent history of an IP address. The site says it cooperates with rightsholders, ISPs and “National Police,” and its data is now also used in academic research that aims to help investigators.

In a [paper](https://doi.org/10.1016/j.fsidi.2026.302239) published in *Forensic Science International: Digital Investigation*, Tilburg University researchers Annelies de Jong, Giuseppe Cascavilla and Jessica De Pascale present a proof of concept of how torrent data can be used.

*The paper*

![paper](https://torrentfreak.com/images/paper.png)

The main goal of the research is to see whether public torrent data can help to spot users who show signs of ‘high-risk’ behavior.

## 60,369 IP Addresses

The researchers started by scraping The Pirate Bay’s Top 100 list every day between February 8 and March 4, 2024. This resulted in 206 popular torrents, mostly TV shows, movies and porn. They then pinged public trackers to see which peers were active in these swarms. Peers that only connect [through DHT](https://torrentfreak.com/bittorrents-dht-and-how-customers-of-major-isps-help-keep-it-vibrant-alive-250927/) weren’t included.

The researchers used publicly available databases to link each IP address with location, ISP and VPN or proxy data. They also cross-referenced the addresses with I Know, which flags some IPs for being linked to child pornography. The paper refers to this as child exploitation material (CEM).

*The label (source: de Jong et al., 2026)*

![The label](https://torrentfreak.com/images/ikwyd-flag-label.png)

## Shared VPN and Proxy Addresses

In total, the torrent trackers returned 60,369 unique IP addresses from 213 countries. A fifth of these (20.53%) were likely VPN or proxy users, and 940 addresses (1.56%) had a CEM flag. Of these flagged IPs, 75.85% used privacy tools such as VPNs or proxies.

VPNs were quite prevalent overall. Of the ten most common ISPs in the data, six had more than 95% of their IPs marked as VPN or proxy addresses. This includes Datacamp Limited, which the paper describes as a major infrastructure provider for VPN services such as Surfshark and NordVPN.

As these VPN IP addresses are typically shared, there might be downloads from many different people connecting to a single IP address.

*Top ISPs*

![Top ISPs](https://torrentfreak.com/images/tilburg-top-isps.png)

## An ‘Escalation Risk’

The researchers also zoomed in on a smaller set of more sensitive content. They found that searches for terms such as “explosives”, “IED” and “bomb” kept returning uploads from the same Pirate Bay user, crwildman, who shared 59 books in January 2013.

These include manuals on homemade explosives, weapons, drugs and survival techniques. When the researchers checked the swarms in November 2024, they found 42 unique IP addresses.

One IP address in Mumbai stood out. According to the paper, it downloaded nine books on improvised explosives but didn’t access any of the popular torrents. The researchers see this as a deliberate interest in risky material, not just casual file sharing.

“Their activity, combined with residential ISP affiliation (Space Vision Digital Network Pvt. Ltd.) and geographic specificity, indicates heightened escalation risk that warrants further scrutiny,” the paper reads.

*Sensitive book downloads*

![Sensitive book downloads](https://torrentfreak.com/images/tilburg-books-map.png)

While these links are intriguing and potentially revealing, it should be stressed that they’re not conclusive in any way.

## An Unverified CEM Label

The CEM flags used in the study all come from I Know. Notably, the paper doesn’t explain how the site assigns these labels, so we asked the researchers whether they checked the site’s method or contacted its operator beforehand.

“We used the site’s flags to decide which IP addresses to review,” says Cascavilla, who supervised the research. “We didn’t contact the operator or check how it assigns the label, and a flag doesn’t establish what any individual did.”

He adds that the label is based on the history of a specific IP address, which can be reassigned.

To find out more, we contacted I Know owner Andrey Rogov, who filled in the blanks for us. He explained that torrents are first labeled based on special keywords. The site then uses “item-based collaborative filtering” to find other torrents with an overlapping audience. In practice, this means looking for torrents that were downloaded by the same IP addresses on the same day.

Rogov uses the terms CSAM and CP for this material, not CEM, but for the purpose of this study they all relate to the same data. These flags start with a keyword match.

“In the context of screening for child sexual abuse material (CSAM), a keyword match in a torrent title can provide a starting point. The recommendations can then help prioritize related infohashes for review, including those whose titles did not trigger a keyword match. So, if it looks like CP after prioritization for review – we mark them as CP (we don’t watch it, just by title and list of files),” Rogov says.

The site doesn’t view the content itself. Instead, the labels are based on titles and file lists from the torrents. This, together with the shared IP address angle, is an important nuance.

## More Research Planned

According to Rogov, a label stays on an IP address for 12 days after the activity is observed. While these labels eventually disappear, many other users may be associated with a flagged IP in the meantime. This is particularly true for those using commercial VPN providers, as these route large groups of users through the same shared exit IP addresses.

The paper doesn’t say when the IP addresses were checked against I Know’s flags. That said, it rightfully notes that a flag doesn’t prove that the current holder of an IP address intentionally downloaded, viewed, or shared CEM.

Despite these limitations, Cascavilla still sees potential in the OSINT approach, including for people who use a VPN to hide their IP add...