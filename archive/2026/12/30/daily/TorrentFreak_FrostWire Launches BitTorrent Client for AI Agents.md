---
title: FrostWire Launches BitTorrent Client for AI Agents
url: https://torrentfreak.com/frostwire-launches-bittorrent-client-for-ai-agents/
source: TorrentFreak
date: 2026-12-30
fetch_date: 2026-12-31T08:50:22.753769
---

# FrostWire Launches BitTorrent Client for AI Agents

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

# FrostWire Launches BitTorrent Client for AI Agents

today by
[Ernesto Van der Sar](https://torrentfreak.com/author/ernesto/)

[Home](https://torrentfreak.com "Go to TorrentFreak.") > [Technology](https://torrentfreak.com/category/technology/ "Go to the Technology category archives.") > [BitTorrent](https://torrentfreak.com/category/technology/bittorrent-technology/ "Go to the BitTorrent category archives.") >

FrostWire released a BitTorrent client for AI agents, which can search, download and seed torrents without a human pushing buttons. There are plenty of potential use cases, and FrostWire pitches it as a way to keep open-weight AI models available after their download pages disappear. Speaking with TorrentFreak, FrostWire's developer sees plenty of opportunities in AI, while also stressing that the project is in its early stages.

![cli](https://torrentfreak.com/images/frostwire-cli-600x342.jpg)[FrostWire](https://www.frostwire.com/) has been around since 2004, when it was first released as an open source fork of the popular file-sharing client [LimeWire](https://en.wikipedia.org/wiki/LimeWire).

The software eventually moved away from Gnutella and [switched to BitTorrent](https://torrentfreak.com/frostwire-kills-gnutella-to-go-all-bittorrent-110627/) in 2011.

Seven years later, the team [called it quits](https://torrentfreak.com/frostwire-team-calls-it-quits-after-google-deletes-android-app-180928/) after a DMCA notice took its Android app out of the Play Store. That wasn’t the end yet, as it eventually came back when Google reinstated it.

Today, FrostWire is targeting a new type of user. Earlier this month, it [released](https://blog.frostwire.com/2026/12/17/introducing-frostwire-cli/) FrostWire CLI, its first command-line client, which can be used by “a person, a script or an AI agent.”

The tool, fw for short, can search for torrents, download files, and share new ones. This command-line tool can run in the background with an AI agent controlling it.

## Built for AI Agents

FrostWire takes AI agents seriously as they get their own [guide](https://github.com/frostwire/frostwire/blob/master/cli/FROSTWIRE_CLI_SKILL.md), which explains how to use the fw commands. Those commands can also respond with machine-friendly structured data instead of regular text.

In the launch post, FrostWire uses open-weight AI models as an example. If a model’s download page disappears, an agent could ask others whether they still have a copy. In the [launch video](https://youtu.be/oeQxaBFiz9Y), a magnet link makes its way to three labs like this, but that’s just a simulation.

*FrostWire’s launch video*

## Eleven Search Engines

The agent in the video finds its copy through [IceBridge](https://github.com/frostwire/icebridge-rs), which is FrostWire’s own decentralized search network. Peers locate each other with help from BitTorrent’s DHT and pass on search requests, so there’s no need for a central torrent index.

This means that IceBridge search would continue to work, even when all torrent sites are wiped off the web. That includes [Pirate Face](https://pirateface.co/), which is an existing torrent repository for open models.

IceBridge is enabled by default in the FrostWire apps for desktop and Android, but in the current version of fw, users have to enable it themselves. That’s because there’s a privacy consideration, as it announces the user’s IP address and port and forwards searches of other people.

“I didn’t want a command-line tool, often run by an agent or on a server, doing that without being asked,” developer Angel Leon told us last week.

He has since changed his mind, however. In the next release, IceBridge will be enabled by default in fw too. The tool will mention this before it connects, and users can turn it off.

The fw tool also has built-in web search. When we used v0.1.2 to search for the open movie Big Buck Bunny, it used seven search engines, including Nyaa, YouTube, and apibay (The Pirate Bay). The [next release](https://github.com/frostwire/frostwire/releases/tag/fw-v0.1.3) added TheRARBG, TorrentDownload, YTS and LinuxTracker, which brings the total to eleven.

*fw search results from our test*
![search](https://torrentfreak.com/images/fw-search.png)

## Seeding Until Stopped

FrostWire would like AI agents to keep seeding. In our test, the download switched to “seeding” after it finished and it kept on seeding after that. Leon confirms that fw continues to seed until the transfer is paused or removed.

The upload speed can be capped, but the current version has no ratio limit, time limit or no-seed option.

That will soon change. After we asked about it, Leon added all three options to the public code, and they will be part of the next release.

*Still seeding, ten minutes after the download finished*
![seeding](https://torrentfreak.com/images/fw-seeding.png)

## Early Days

The guide for agents has a line about rights and they are told to get explicit authorization before sharing files publicly. However, Leon admits rights verification is not something an AI agent can guarantee.

“An agent can’t really verify rights. It can check who published something, look for a license and compare the hash with the publisher’s, but the decision belongs to the person giving the instructions,” FrostWire’s developer says.

The guide’s advice on checking rights isn’t something that fw enforces, Leon stresses. He has since reworded it, so the guide now tells agents that they can’t verify rights and should ask the person when it’s unclear.

It’s still very early, Leon notes. On Christmas Day, FrostWire CLI had about 620 downloads on GitHub, and many of those were probably bots. Leon can’t point to any real use by AI agents yet. However, the options are endless.

*—*

FrostWire’s launch post for FrostWire CLI is available [here](https://blog.frostwire.com/2026/12/17/introducing-frostwire-cli/). The release notes for version 0.1.3 can be found [here](https://github.com/frostwire/frostwire/releases/tag/fw-v0.1.3), and the agent guide [here](https://github.com/frostwire/frostwire/blob/master/cli/FROSTWIRE_CLI_SKILL.md).

* [Previous Post![](https://torrentfreak.com/wp-content/themes/torrentfreak/build/assets/img/arrow-right.svg)](https://torrentfreak.com/im-a-pirate-unredacted-filing-details-metas-torrenting-of-millions-of-books/)

### Tagged In:

* [ai](https://torrentfreak.com/tag/ai/)
* [ai agents](https://torrentfreak.com/tag/ai-agents/)
* [frostwire](https://torrentfreak.com/tag/frostwire/)

### You Might Also Like:

[![](https://torrentfreak.com/images/lollime-500x210.png)

Piracy

### ‘I’m a Pirate!’ Unredacted Filing Details Meta’s Torrenting of Millions of Books

* yesterday, 12:55 by Ernesto Van der Sar](https://torrentfreak.com/im-a-pirate-unredacted-filing-details-metas-torrenting-of-millions-of-books/)

[![](https://torrentfreak.com/images/helpseed-500x210.png)

Lawsuits

### Meta Answered Anna’s Archive’s Call for Seeders, Rightsholders Say

* December 19, 2026, 09:41 by Ernesto Van der Sar](https://torrentfreak.com/meta-answered-annas-archives-call-for-seeders-rightsholders-say/)

[![](https://torrentfreak.com/images/court-pixels-500x210.png)

Lawsuits

### Anthropic CEO Admitted He Appr...