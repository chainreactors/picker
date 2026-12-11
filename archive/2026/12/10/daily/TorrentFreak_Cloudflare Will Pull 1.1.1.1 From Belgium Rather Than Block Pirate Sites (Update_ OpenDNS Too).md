---
title: Cloudflare Will Pull 1.1.1.1 From Belgium Rather Than Block Pirate Sites (Update: OpenDNS Too)
url: https://torrentfreak.com/cloudflare-will-pull-1-1-1-1-from-belgium-rather-than-block-pirate-sites/
source: TorrentFreak
date: 2026-12-10
fetch_date: 2026-12-11T17:21:23.646226
---

# Cloudflare Will Pull 1.1.1.1 From Belgium Rather Than Block Pirate Sites (Update: OpenDNS Too)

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

# Cloudflare Will Pull 1.1.1.1 From Belgium Rather Than Block Pirate Sites (Update: OpenDNS Too)

yesterday by
[Ernesto Van der Sar](https://torrentfreak.com/author/ernesto/)

[Home](https://torrentfreak.com "Go to TorrentFreak.") > [Law and Politics](https://torrentfreak.com/category/law-politics/ "Go to the Law and Politics category archives.") >

Cloudflare will stop offering its 1.1.1.1 DNS resolver in Belgium on January 2, where it's legally required to block pirate sites through the service. The decision follows a Brussels court order, obtained by DAZN and The 12th Player, that threatens DNS resolvers with €100,000 penalties per match day. This differs from France, where a court recently ruled that Cloudflare's CDN blocks are sufficient, leaving 1.1.1.1 untouched.

![cloudflare logo](https://torrentfreak.com/images/cloudflare-logo-26-600x382.png)Belgium was relatively late to the site blocking party, but since a dedicated anti-piracy department opened its doors, the country has caught up quickly.

The [first blocking order](https://torrentfreak.com/dazn-pirate-iptv-action-coincided-with-massive-public-dns-blockade-250407/) under this new regime, obtained by sports rightsholders DAZN and The 12th Player in March 2025, started quite aggressively. In addition to major ISPs, it required Cloudflare, Google and Cisco to stop resolving pirate streaming domains through their public DNS services, under threat of €100,000 in penalties per day.

Cisco responded by [pulling its OpenDNS service](https://torrentfreak.com/opendns-quits-belgium-under-threat-of-piracy-blocks-or-fines-of-e100k-per-day-250416/) out of Belgium, only to return in July 2025 after the court suspended the order against it. Google and Cloudflare, meanwhile, complied [in their own ways](https://torrentfreak.com/dns-piracy-blocking-orders-google-cloudflare-and-opendns-respond-differently-250511/). Cloudflare said it used “alternate mechanisms” and didn’t block anything through its 1.1.1.1 resolver. All three companies also challenged the order in court.

This August, the French-speaking Business Court of Brussels [rejected the core](https://torrentfreak.com/court-upholds-belgian-pirate-dns-blocking-order-opendns-exit-looms/) of their challenge, and Cisco later said it would pull OpenDNS out of Belgium again. At the time, it looked like the order wouldn’t change much for Cloudflare. That turned out to be wrong.

## Hospitals, Universities, Banks…

Last month, Cloudflare already [warned](https://blog.cloudflare.com/quad9-withdrawal-from-france/) that it would face penalties if it didn’t start blocking sites through 1.1.1.1 by early January. Today, the company [announced](https://blog.cloudflare.com/1111-withdrawal-from-belgium/) that it will stop offering its 1.1.1.1 DNS resolver in Belgium on January 2. From then on, queries from IP addresses geolocated to Belgium will get a DNS error instead of a valid answer.

*Exit Belgium*

![exit](https://torrentfreak.com/images/forcedwothdrawal.png)

This will affect more than just home users. Cloudflare can’t warn its users directly, as 1.1.1.1 is built to not know who they are. It can, however, see which networks send queries to the resolver.

“That data shows 1.1.1.1 is used across Belgium: by home users on every major Internet provider, and on the networks of government bodies, hospitals, universities, rail and energy operators, banks, and EU institutions,” Cloudflare writes.

## Only Viable Option

Cloudflare says that “removing 1.1.1.1 from Belgium is our only viable option for avoiding substantial court-ordered penalties.” These penalties amount to €100,000 per day of noncompliance, capped at €20 million per company. Since the August ruling, they only count on days when DAZN matches are broadcast live, according to Belgium’s anti-piracy department.

According to the company, the order was issued ex parte in March 2025, without its involvement, and it was only notified weeks later.

Cloudflare has challenged the mandate for over a year and also asked the rightsholders directly to suspend the penalties while the case is litigated. While it initially kept the penalties at bay, the company says that they are now set to start accruing in January, before its appeal can be heard.

## Belgium Is Not France

Cloudflare has faced similar DNS blocking demands elsewhere, with some success. According to the company, a German court rejected efforts to require DNS blocking, while a Portuguese court dismissed a request on procedural grounds.

In France, the Paris Judicial Court [rejected a request](https://torrentfreak.com/cloudflare-keeps-1-1-1-1-out-of-piracy-blocking-escapes-penalties-in-france/) from Canal+ to add penalties to two blocking orders in September. The court concluded that Cloudflare’s blocks through its CDN, which only cover pirate sites that use Cloudflare’s network, were a reasonable measure. As a result, 1.1.1.1 stayed untouched.

However, the Belgian order explicitly targets the DNS resolvers themselves. According to the implementation decision of Belgium’s anti-piracy department, the court found that it is technically possible for alternative DNS resolvers to block domains, and that the companies failed to show that the costs would be disproportionate. They were given three months to implement the blocks, counting from when the ruling was served.

Cloudflare maintains that this would require fundamental changes to 1.1.1.1, which is why it sees no other option than to leave.

“While withdrawing a global resolver from a country requires technical changes that are not simple, those changes are nowhere near as complex, onerous, or problematic as rearchitecting an unfiltered resolver to allow for country-specific blocks of lists of individual websites,” Cloudflare writes.

Cisco, meanwhile, informed the anti-piracy department that it would suspend OpenDNS in Belgium. However, the company’s support page still informs users that the service was [reactivated](https://community.cisco.com/t5/security-knowledge-base/opendns-service-currently-available-to-users-in-belgium/ta-p/5283479) there.

—

*Update: after publication, Cisco deleted the earlier post. A [new message](https://community.cisco.com/t5/security-knowledge-base/opendns-service-unavailable-to-users-in-belgium/ta-p/5590519) clarifies that it will also leave next week.*

“Effective December 17, 2026: Due to a court order in Belgium requiring the implementation of blocking measures to prevent access within Belgium to certain domains, the OpenDNS service will not be available to users in Belgium commencing December 17, 2026. Cisco has appealed this decision, and the legal proceedings remain ongoing.”

—

*Reactivated*

![opendns](https://torrentfreak.com/images/opendns-1.png)

## Warning Users

Cloudflare does not believe its exit will go unnoticed. It’s concerned that it will cause significant disruption, and some devices will be harder to fix than others. Routers and other equipment sometimes ship with 1.1.1.1 hardcoded as their resolver. When [Quad9 left France](https://torrentfreak.com/quad9-exits-france-as-expired-piracy-order-lingers-at-google-and-isps/) last month, some of these devices simply stopped resolving domain names, Cloudfl...